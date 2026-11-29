# 01 — Business process (As-Is / To-Be)

content-talks-web คือเว็บเดโมหน้าเดียว (Next.js) ที่แสดงดัชนีงานพูด (talks) 2 รายการที่เขียนมือในโค้ด ผู้เยี่ยมชม portfolio เห็นรายการแบ่งเป็นกลุ่ม Upcoming และ Past (หน้าเว็บไม่มีช่องค้นหาหรือตัวกรอง) และสคริปต์หรือ client ที่เรียก JSON-RPC แบบกำหนดเองได้ข้อมูลชุดเดียวกันผ่าน endpoint `/api/mcp` (MCP แบบย่อย ไม่ใช่ MCP เต็มรูปแบบ) ที่ไม่มี state ไม่มี backend หรือที่เก็บข้อมูล

Last reviewed: 2026-11-28 · commit `ea896d7`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  V["Visitor browser"] --> PAGE["GET / (ISR, revalidate 86400 s)"]
  PAGE --> LIST["lib/talks.ts TALKS (2 hard-coded records)"]
  PAGE --> HTML["HTML built with server day (isoDay)"]
  HTML --> HYD["TalksToday hydrates, uses visitor day"]
  HYD --> TICK["re-group every 60 s and on tab visible"]
  TICK --> VIEW["TalksView: group Upcoming / Past (no search or filter UI)"]
  HTML -->|"JS off or before hydration"| STALE["status uses build day (may be older than 1 day)"]
  V --> MCPP["GET /mcp (docs page from lib/mcp-tools.ts)"]
  AGENT["Script / custom JSON-RPC client"] --> RPC["POST /api/mcp JSON-RPC"]
  RPC --> M{"method"}
  M -->|"initialize, tools/list"| META["server info, TOOLS"]
  M -->|"tools/call get_all, get_by_id, search (filterTalks)"| LIST
  M -->|"unknown method, tool or id, bad JSON"| ERR["POST: HTTP 400 JSON-RPC error"]
  V -->|"/more-projects"| REDIR["308 redirect to bookchaowalit.com"]
  PAGE -.->|"errors only, if DSN set"| SENTRY["Sentry (PII scrubbed)"]
  RPC -.-> SENTRY
  PUSH["push or PR to main"] --> CI["GitHub CI: lint, typecheck, tests 88% gate, build, security scan (no deploy job)"]
  PUSH -.->|"separate path"| VDEP["Vercel deploy: Vercel Git link builds each push to main, production updates when the build succeeds (verified 2026-11-28)"]
```

Sources: `lib/talks.ts`, `app/page.tsx`, `components/talks-today.tsx`, `app/api/mcp/route.ts`, `lib/mcp-tools.ts`, `app/mcp/page.tsx`, `next.config.ts`, `lib/sentry.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

ข้อเท็จจริงสำคัญจากโค้ด:

- ตัวกรอง All/Upcoming/Past และการค้นหามีเฉพาะใน `filterTalks` ที่เครื่องมือ MCP `search` เรียก (ค้นหาอย่างเดียว) หน้าเว็บแสดงแค่สองกลุ่ม
- Upcoming/Past ไม่ถูกเก็บ แต่คำนวณจากวันที่ของ talk เทียบกับวันนี้ (talk ที่วันนี้ยังนับเป็น Upcoming); ทั้งสองรายการเป็น Past
- HTML ที่ cache จัดกลุ่มด้วยวัน build (ISR `revalidate = 86400` คือเวลาก่อนเริ่มสร้างใหม่ ไม่ใช่อายุสูงสุดของ HTML ที่เสิร์ฟ จึงอาจเก่ากว่า 1 วันก่อน hydration หรือเมื่อปิด JS)
- ข้อผิดพลาดของ `POST /api/mcp` ทุกชนิดตอบ HTTP 400 (รวม parse error); `GET` ตอบ 405 ไม่มี auth ไม่เก็บข้อมูล
- `/api/mcp` เป็น JSON-RPC แบบย่อย (`initialize`, `tools/list`, `tools/call`) `tools/call` คืนข้อมูลใน `result.talks`/`result.talk` ไม่ใช่ `content` ที่ client MCP มาตรฐานคาดไว้ จึงอาจถูกปฏิเสธ (ตาม `components/mcp-docs.tsx`)
- Sentry เปิดเฉพาะเมื่อมี `NEXT_PUBLIC_SENTRY_DSN` (`enabled: Boolean(dsn)`) `beforeSend` (`lib/sentry.ts`) ลบ request, user, breadcrumbs, extra, contexts นอก os/runtime/browser/device/app, ตัด query/hash ใน URL และข้อความ error, ลบ frame vars ค่าที่ตั้งบน Vercel: [ต้องยืนยัน] (PRODUCT.md ระบุว่าตั้งแล้ว)
- ขั้นตอน deploy: GitHub CI กับ deploy เป็นคนละเส้นทาง ไม่มี workflow deploy และไม่มี `vercel.json` ใน repo; Vercel Git link ของโปรเจกต์ `bookchaowalit-talks-frontend` deploy push ไป `main` (ตรวจผ่าน Vercel API 2026-11-28); production รันตรงกับ `main` HEAD ab36e0b (deploy ผ่าน Vercel Git, ตรวจ 2026-11-28)

## To-Be (จาก PRODUCT.md §Live URL and deploy state, §Known limits)

```mermaid
flowchart LR
  V["Visitor browser"] --> PAGE["GET / (ISR)"]
  PAGE --> NEUTRAL["HTML: status-neutral list"]
  NEUTRAL --> HYD["TalksToday: group once visitor day is known"]
  HYD --> VIEW["TalksView: group Upcoming / Past"]
  AGENT["Script / custom JSON-RPC client"] --> RPC["POST /api/mcp JSON-RPC"]
  PUSH["push to main"] --> CI["GitHub CI (checks only)"]
  PUSH --> DEPLOY["Vercel Git link to content-talks-web deploys (not gated by CI unless Deployment Checks are set [ต้องยืนยัน])"]
  DEPLOY --> PAGE
```

Sources: `PRODUCT.md` (owner action D9; "Full fix" in Known limits, Codex review 2026-11-20)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | HTML ที่ cache ใช้วัน build จัดกลุ่ม Upcoming/Past (อาจผิดเกิน 1 วันก่อน JS ทำงานหรือเมื่อปิด JS) → HTML เป็น status-neutral แล้วจัดกลุ่มเมื่อรู้วันของผู้เยี่ยมชม | todo | claude | `PRODUCT.md` §Known limits; `components/talks-today.tsx` |
| G2 | Vercel Git link ชี้ repo เก่า push ไม่ deploy (ตาม PRODUCT.md 2026-10-23) → เชื่อม Vercel Git กับ `content-talks-web` | done | owner | `PRODUCT.md` owner action D9; Vercel API 2026-11-28: project `bookchaowalit-talks-frontend` Git link → `bookchaowalit-website/content-talks-web`, production branch `main` |

## Open questions

- `NEXT_PUBLIC_SENTRY_DSN` ตั้งบน production อยู่หรือไม่ (ยืนยันจากโค้ดไม่ได้)
