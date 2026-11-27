# 01 — Business process (As-Is / To-Be)

content-talks-web คือเว็บเดโมหน้าเดียว (Next.js) ที่แสดงดัชนีงานพูด (talks) 2 รายการที่เขียนมือในโค้ด ผู้เยี่ยมชม portfolio ค้นหาและกรอง All / Upcoming / Past ได้ และเอเจนต์เรียกข้อมูลเดียวกันผ่าน endpoint MCP แบบ JSON-RPC ที่ไม่มี state ไม่มี backend หรือที่เก็บข้อมูล

Last reviewed: 2026-11-28 · commit `ea896d7`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  V["Visitor browser"] --> PAGE["GET / (ISR, revalidate 86400 s)"]
  PAGE --> LIST["lib/talks.ts TALKS (2 hard-coded records)"]
  PAGE --> HTML["HTML built with server day (isoDay)"]
  HTML --> HYD["TalksToday hydrates, uses visitor day"]
  HYD --> TICK["re-group every 60 s and on tab visible"]
  TICK --> VIEW["filterTalks: search + All/Upcoming/Past"]
  HTML -->|"JS off or before hydration"| STALE["status may use build day (up to 1 day old)"]
  V --> MCPP["GET /mcp (docs page from lib/mcp-tools.ts)"]
  AGENT["MCP client"] --> RPC["POST /api/mcp JSON-RPC"]
  RPC --> M{"method"}
  M -->|"initialize, tools/list"| META["server info, TOOLS"]
  M -->|"tools/call get_all, get_by_id, search"| LIST
  M -->|"unknown method, tool or id, bad JSON"| ERR["HTTP 400 JSON-RPC error"]
  V -->|"/more-projects"| REDIR["308 redirect to bookchaowalit.com"]
  PAGE -.->|"errors only, if DSN set"| SENTRY["Sentry (PII scrubbed)"]
  RPC -.-> SENTRY
  PUSH["push or PR to main"] --> CI["GitHub CI: lint, typecheck, tests 88% gate, build, security scan"]
```

Sources: `lib/talks.ts`, `app/page.tsx`, `components/talks-today.tsx`, `app/api/mcp/route.ts`, `lib/mcp-tools.ts`, `app/mcp/page.tsx`, `next.config.ts`, `lib/sentry.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

ข้อเท็จจริงสำคัญจากโค้ด:

- Upcoming/Past ไม่ถูกเก็บ แต่คำนวณจากวันที่ของ talk เทียบกับวันนี้ (talk ที่วันนี้ยังนับเป็น Upcoming); ทั้งสองรายการเป็น Past
- ตอน render ฝั่งเซิร์ฟเวอร์ที่ไม่มี "วันนี้" ของผู้เยี่ยมชม ตัวกรองสถานะใช้ได้เฉพาะเมื่อมี `today`
- ข้อผิดพลาดของ `/api/mcp` ทุกชนิดตอบ HTTP 400 (รวม parse error) ไม่มี auth ไม่เก็บข้อมูล
- Sentry เปิดเฉพาะเมื่อมี `NEXT_PUBLIC_SENTRY_DSN` (`enabled: Boolean(dsn)`) ค่าที่ตั้งบน Vercel: [ต้องยืนยัน] (PRODUCT.md ระบุว่าตั้งแล้ว)
- ขั้นตอน deploy: ไม่มี workflow deploy ใน repo; PRODUCT.md (2026-10-23) บอกว่า Vercel Git link ชี้ repo เก่า ทำให้ push ไม่ deploy [ต้องยืนยัน] ว่ายังเป็นจริงอยู่

## To-Be (จาก PRODUCT.md §Live URL and deploy state, §Known limits)

```mermaid
flowchart LR
  V["Visitor browser"] --> PAGE["GET / (ISR)"]
  PAGE --> NEUTRAL["HTML: status-neutral list"]
  NEUTRAL --> HYD["TalksToday: group once visitor day is known"]
  HYD --> VIEW["filterTalks: search + All/Upcoming/Past"]
  AGENT["MCP client"] --> RPC["POST /api/mcp JSON-RPC"]
  PUSH["push to main"] --> CI["GitHub CI"]
  CI --> DEPLOY["Vercel Git link to content-talks-web deploys"]
  DEPLOY --> PAGE
```

Sources: `PRODUCT.md` (owner action D9; "Full fix" in Known limits, Codex review 2026-11-20)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | HTML ที่ cache ใช้วัน build จัดกลุ่ม Upcoming/Past (ผิดได้ถึง 1 วันก่อน JS ทำงาน) → HTML เป็น status-neutral แล้วจัดกลุ่มเมื่อรู้วันของผู้เยี่ยมชม | todo | claude | `PRODUCT.md` §Known limits; `components/talks-today.tsx` |
| G2 | Vercel Git link ชี้ repo เก่า push ไม่ deploy (ตาม PRODUCT.md 2026-10-23) → เชื่อม Vercel Git กับ `content-talks-web` | decide | owner | `PRODUCT.md` owner action D9 [ต้องยืนยัน] สถานะปัจจุบัน |

## Open questions

- Vercel project ยังเชื่อม repo เก่าอยู่หรือไม่ (PRODUCT.md เขียนไว้ 2026-10-23; โค้ดใน repo ยืนยันไม่ได้)
- `NEXT_PUBLIC_SENTRY_DSN` ตั้งบน production อยู่หรือไม่ (ยืนยันจากโค้ดไม่ได้)
