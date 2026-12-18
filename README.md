# ![JOJO DEV TV](docs/neon/cover.svg?v=action1)

[Watch live](https://jojo-dev-tv.vercel.app) · [Browse channels](https://jojo-dev-tv.vercel.app/browse) · [Catalog](src/lib/catalog.ts) · [Player](src/components/player.tsx)

A Thai-language TV guide and streaming player built with **Next.js, TypeScript and hls.js**. Search by channel, country or category, then open a stream. Favorites and watch history stay in the browser.

## From catalog to playback

![Browse a channel, sign media URLs and play the stream in the HLS player.](docs/neon/flow.svg)

1. **Discover** — The server combines channel metadata, logos and stream sources from [iptv-org](https://github.com/iptv-org/api). A 45-minute memory cache reduces upstream requests and retains the last successful result if a refresh fails.
2. **Play** — The media proxy rewrites HLS playlist links. [Signed requests](src/lib/signing.ts) include an expiry time. The browser player can try a backup source when one is available.
3. **Recover** — Some broadcasts may be offline or region-restricted. To explore the interface independently of stream availability, open [the country list](https://jojo-dev-tv.vercel.app/countries) and filter the catalog.

## Local development

Use Node.js 20 or later. Run `npm install`, then `npm run dev`. Visit [localhost:43180](http://127.0.0.1:43180). Set a private `MEDIA_SIGNING_SECRET` for deployment. Keep the built-in fallback for local development only.

<details>
<summary><strong>คู่มือภาษาไทย · ฟีเจอร์ การติดตั้ง และสถาปัตยกรรม</strong></summary>

เว็บ full-stack สำหรับดู **ทีวีสดจากทั่วโลก** แคตตาล็อกมาจาก [iptv-org](https://github.com/iptv-org/api) เล่นผ่านเครื่องเล่น HLS และมีพร็อกซีมีเดียที่ลงลายเซ็นฝั่งเซิร์ฟเวอร์

### ฟีเจอร์

- ช่องนับพันจากหลายสิบประเทศ กรองตามประเทศ หมวดหมู่ และการค้นหา
- เครื่องเล่นสด (HLS) พร้อมสลับไปสัญญาณสำรอง
- หน้าแรกพร้อมแถวแนะนำ (ทีวีไทย ข่าว กีฬา ญี่ปุ่น เกาหลี และอื่น ๆ)
- รายการโปรดและประวัติการรับชมเก็บในเบราว์เซอร์
- UI มืดสไตล์โรงภาพยนตร์ ใช้ได้ทั้งเดสก์ท็อปและมือถือ
- ภาษาอินเทอร์เฟซ: ไทย

### รันบนเครื่องคุณ

ต้องมี Node.js 20+

```bash
npm install
npm run dev
```

เปิด [http://127.0.0.1:43180](http://127.0.0.1:43180)

โปรดักชัน:

```bash
npm run build
npm start
```

### ตัวแปรสภาพแวดล้อม

คัดลอก `.env.example` เป็น `.env.local` ถ้าต้องการเปลี่ยนคีย์ลงลายเซ็นพร็อกซี:

```
MEDIA_SIGNING_SECRET=ใส่รหัสลับแบบสุ่ม
```

ถ้าไม่มีไฟล์นี้ แอปยังทำงานได้ด้วยคีย์สำหรับพัฒนา

### สถาปัตยกรรม

- **Next.js App Router** — หน้า SSR + Route Handlers
- **แคตตาล็อกเซิร์ฟเวอร์** — รวมช่อง สตรีม โลโก้ ประเทศ หมวดหมู่ (แคชในหน่วยความจำ 45 นาที)
- **`/api/play/[id]`** — ดึงเพลย์ลิสต์ของช่องจากแคตตาล็อก
- **`/api/media`** — พร็อกซีเซ็กเมนต์/เพลย์ลิสต์ HLS ด้วย HMAC และเขียน URL ใหม่
- **โลโก้ช่อง** — โหลดตรงจาก CDN ที่เร็ว (เช่น Wikimedia) ใช้ตัวอักษรย่อเป็นภาพสำรองทันที และพร็อกซี `/api/logo` เฉพาะโฮสต์ที่บล็อก hotlink เช่น imgur
- **hls.js** — เล่นในเบราว์เซอร์

สัญญาณออกอากาศเป็นสาธารณะ อาจขาด ถูกจำกัดพื้นที่ หรือเข้ากันไม่ได้กับ CORS JOJO DEV TV ไม่สังกัดสถานีใด

### สคริปต์

| คำสั่ง | หน้าที่ |
| --- | --- |
| `npm run dev` | เซิร์ฟเวอร์พัฒนาที่พอร์ต 43180 |
| `npm run build` | สร้างเวอร์ชันโปรดักชัน |
| `npm start` | รันผลบิลด์ |
| `npm run lint` | ESLint |

</details>

---

[← jonatsoku3](https://github.com/jonatsoku3) &nbsp; · &nbsp; **01 / 06** &nbsp; · &nbsp; [Next project — AI Quality Inspection →](https://github.com/jonatsoku3/AI-Quality-Inspection)
