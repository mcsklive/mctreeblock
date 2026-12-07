# mctreeblock — ASCII Christmas Tree

เว็บ static ไฟล์เดียว (`mza-tree-block.html`) สำหรับแสดงต้นคริสต์มาส ASCII แบบ animated

## โครงสร้าง

```
.
├── mza-tree-block.html   # ไฟล์ต้นฉบับ (แก้ไฟล์นี้)
├── public/
│   ├── index.html        # ไฟล์ที่ deploy (copy จากต้นฉบับ)
│   ├── mza-tree-block.html
│   └── _headers          # cache + security headers ของ Cloudflare Pages
├── wrangler.toml         # config สำหรับ Cloudflare Pages
└── package.json
```

> แก้ `mza-tree-block.html` แล้วรัน `npm run sync` เพื่อ copy ไป `public/` ก่อน deploy

## Deploy บน Cloudflare Pages

### วิธีที่ 1 — เชื่อม GitHub (แนะนำ, auto-deploy ทุกครั้งที่ push)

1. เปิด [Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git](https://dash.cloudflare.com/?to=/:account/pages)
2. เลือก repo `mcsklive/mctreeblock`
3. ตั้งค่า Build (Settings → Build & deployments):
   - **Build command:** `npm run build`
   - **Deploy command:** **เว้นว่างไว้** (ห้ามใส่ `npx wrangler preview` — นั่นเป็นคำสั่งของ Workers ไม่ใช่ Pages)
   - **Build output directory:** `public`
4. กด **Create project** — จะได้ URL แบบ `https://mctreeblock.pages.dev`

ทุกครั้งที่ push ขึ้น branch หลัก เว็บจะอัปเดตอัตโนมัติ

### วิธีที่ 2 — Deploy ด้วย Wrangler (CLI)

```bash
npm install
npx wrangler login          # ล็อกอินครั้งแรก (เปิดเบราว์เซอร์)
npm run deploy              # deploy ขึ้น Cloudflare Pages
```

ดูสถานะ / log:

```bash
npx wrangler pages deployment list --project-name=mctreeblock
```

### ทดสอบ local

```bash
npm run dev                 # http://localhost:8788
```

## URL Parameters

ไฟล์รองรับ query params เช่น `?preset=reels`, `?preset=youtube`, `?theme=gold`, `?bg=night`, `?name=Em.Sa`, `?setup=0` — ดูรายละเอียดใน comment ต้นไฟล์ `mza-tree-block.html`
