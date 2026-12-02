# ระบบความรู้ดิน–พืช–ปุ๋ย ตามหลักปรัชญาของเศรษฐกิจพอเพียง (LDD Soil–Crop–Fertilizer)

เว็บแอปพลิเคชันแบบ Static Site พร้อมใช้งานบน **GitHub** และ **Vercel** รวบรวม:
- **ปฏิทินเพาะปลูก ปุ๋ย และการตรวจดิน** ของพืชเศรษฐกิจ 9 ชนิด (`img/*.jpg`)
- **แผนที่ชุดดินจริง 77 จังหวัด** และภาพรวมความอุดมสมบูรณ์ทั้งประเทศ มาตราส่วน 1:25,000 จากกรมพัฒนาที่ดิน (`geojson/*.json`)
- **คลังความรู้ชุดดินไทย** สรุปเชิงลึก 13 ชุดดิน พร้อมระบบค้นหาและเปิดบัตรชุดดิน 346 ชุด
- **ตารางข้อมูลสรุประดับประเทศและรายจังหวัด** ให้ดาวน์โหลดเป็นไฟล์ CSV (`data/*.csv`)

## โครงสร้างโฟลเดอร์

```text
ldd-soil-crop-web/
├── index.html          # หน้าเว็บหลัก (Leaflet 1.9.4 + ข้อมูลชุดดิน + ตารางสรุป)
├── vercel.json         # ตั้งค่า Cache-Control และ Security Headers สำหรับ Vercel
├── package.json        # สคริปต์สำหรับทดสอบรันในเครื่อง
├── .gitignore          # ละเว้นไฟล์ระบบและ .vercel
├── .gitattributes      # มาตรฐานการขึ้นบรรทัดใหม่ (LF) และไฟล์ไบนารี
├── img/                # ปฏิทินพืชเศรษฐกิจ 9 ชนิด (.jpg)
├── geojson/            # แผนที่ชุดดิน 77 จังหวัด + national_fertility.json (78 ไฟล์)
└── data/               # ตารางสรุป CSV สำหรับดาวน์โหลด (4 ไฟล์ + national_summary.json)
```

## การทดสอบบนเครื่อง (Local Preview)

> เนื่องจากเว็บโหลดไฟล์แผนที่ `geojson/*.json` ผ่าน `fetch()` ควรเปิดผ่าน HTTP Server (ไม่ควรดับเบิลคลิกเปิดเป็น `file://`)

```bash
# วิธีที่ 1: ใช้ Node.js
npm run dev
# หรือ npx serve . -l 3000

# วิธีที่ 2: ใช้ Python 3
python -m http.server 3000
```

จากนั้นเปิดเบราว์เซอร์ไปที่ `http://localhost:3000`

## การนำขึ้น GitHub

```bash
cd ldd-soil-crop-web
git remote add origin https://github.com/<USERNAME>/<REPO_NAME>.git
git branch -M main
git push -u origin main
```

## การ Deploy ขึ้น Vercel

### วิธีที่ 1: ผ่านหน้าเว็บ Vercel (แนะนำ)
1. เข้า [vercel.com/new](https://vercel.com/new) และเชื่อมต่อบัญชี GitHub
2. เลือก Repository ที่เพิ่ง Push ขึ้นไป
3. ตั้งค่า **Framework Preset** เป็น `Other` (ไม่ต้องใส่ Build Command และปล่อย Output Directory เป็นค่าว่าง)
4. กด **Deploy** — เสร็จสิ้นพร้อมใช้งานทันที

### วิธีที่ 2: ผ่าน Vercel CLI
```bash
npx vercel --prod
```

## แหล่งข้อมูลและเงื่อนไขการใช้งาน
- ข้อมูลแผนที่ชุดดิน 1:25,000 (ปี 2561) และบัตรชุดดิน: กรมพัฒนาที่ดิน ([tswc.ldd.go.th](https://tswc.ldd.go.th/DownloadGIS/Index_Soil.html), [iddindee.ldd.go.th](https://iddindee.ldd.go.th/SoilSeries/home.html)) — สัญญาอนุญาต CC BY-NC-ND
- คำแนะนำปุ๋ย: กรมการข้าว และกรมวิชาการเกษตร (ควรปรับตามผลวิเคราะห์ดินของแปลงจริง)
- ระดับความเหมาะสมของพืชต่อชุดดินที่แสดงบนเว็บเป็นค่าตัวอย่างเพื่อประกอบการสาธิต ไม่ใช่ค่าทางการ
