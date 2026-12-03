# ฝนจะตกไหมชาเย็น — บันทึกส่งต่องาน

เว็บแอปหน้าเดียว พยากรณ์ฝน 0–4 ชม. ที่สวนยาง/ปาล์ม อ.คีรีรัฐนิคม จ.สุราษฎร์ธานี (พิกัดตั้งต้น 9.032759575862215, 98.94431140668654)
- เว็บ: https://shelbyplayro.github.io/weatheringwithchayen/ (GitHub Pages จาก repo `shelbyplayro/weatheringwithchayen`, branch หลัก)
- ผู้ใช้คุยภาษาไทย ตอบภาษาไทย ใช้คำง่าย ไม่ใช้ศัพท์เทคนิคบนหน้าจอ
- เวอร์ชันปัจจุบัน: **2.4.1**
- มือถือ (iPhone) เป็นหลัก: ปุ่มแตะได้สูง ≥44px, ตัวหนังสือ ≥12px, สีตัวหนังสือผ่าน contrast 4.5:1 ทั้งโหมดสว่าง/มืด (สีส้มตัวอักษรใช้ `--orangefg`, ปุ่มส้มทึบใช้ `--tea-deep`) ดูบล็อก `iPhone pass` ท้าย CSS
- ตั้งแต่ 2026-11-14 โฟลเดอร์นี้เป็น git repo ผูกกับ `origin/main` ส่งงานด้วย `git push` ได้เลย (อย่า push branch `data` ที่ workflow เขียน)

## ไฟล์
- `index.html` (~1.6 MB) ทั้งแอปอยู่ไฟล์เดียว รูปสติกเกอร์ฝังเป็น data URI (webp) **อย่าเปิดอ่านทั้งไฟล์** ใช้ grep/sed เฉพาะช่วง
- Logger timer (2026-11-28): GitHub's schedule only fired every ~6 h, so cron-job.org calls `workflow_dispatch` every 15 min with a fine-grained token (Actions read/write, this repo only). Steps in README "Logger timer". `log.mjs` skips forecast/wind/trend/popup rows if the previous forecast is <5 min old; `verify.json` → `coverage` shows how complete the log is. Data before 2026-11-28 covers only ~1/3 of radar frames.
- `tools/log.mjs` ตัวเก็บ log รันโดย `.github/workflows/chayen-log.yml` ดึง Core จาก index.html โดยตัดข้อความระหว่าง `/* ===== Core` กับ `/* ===== App` แก้ Core แล้วมีผลกับ logger ด้วย
- `README.md` อธิบายไฟล์ข้อมูล (forecasts.csv, observed.csv, wind.csv, trend.csv, reports.csv, verify.json) และกติกาต่าง ๆ
- ไอคอน/manifest ยังเป็นชาเย็นเวกเตอร์รุ่นแรก

## โครงสร้างใน index.html
- `Core` (ฟังก์ชันล้วน): `estimateMotion`, `radarProb`, `rainTrend`, `growthFactor`, `rainApproach`, `motionAgreement`, `blend`, `popupCells`, `airReady`, `popupProb`, `addPopup` (ฝนก่อตัวเอง, แอปใช้ ส่วน logger เก็บแยกใน popup.csv), `verdict`, `windStory`, `windSlotStory`, `applyReport`, ค่า `P_MAYBE 0.3 / P_LIKELY 0.6 / P_SURE 0.8`
- `App`: `analyseRadar`, `buildSlots`, `recompute`, `renderVerdict/renderWind/renderHours/renderStrip`, `showOverview/showHour`, `setMood` (ชาเย็น), `setWind` (ชานม), `makeCard` (รูปแชร์ canvas 1080px), `report` (เปิดหน้า New issue), `checkUpdate`
- สติกเกอร์: `CHAIYEN_STICKERS` (array, index ผ่าน `CHAIYEN_POSE_INDEX`), หนังสือท่า `POSES` (กลางวัน) / `NPOSES` (กลางคืน), `CHAONM_STICKERS` (object ตามชื่อท่า), `NIGHT_WIND`
- แหล่งข้อมูล: RainViewer (เรดาร์ z7 ทุก 10 นาที), Open-Meteo forecast + ensemble
- โหมดตัวอย่าง: เปิด `?demo=dry|maybe|wet`

## กติกาที่ตกลงกับผู้ใช้
- **เวอร์ชัน**: ทุกครั้งที่แก้ index.html ให้ขยับ `<meta name="app-version">` และเขียน `<meta name="app-notes">` (ข้อความในป๊อปอัปอัปเดต) แล้วบอกเลขเวอร์ชันในข้อความตอบ
- **สเกลคำพูด** ใช้ที่เดียวทุกจุด: <30% ฝนไม่น่ามา · 30–59% มีลุ้น (ไม่บอกเวลา) · 60–79% น่าจะมา · ≥80% มาแน่ (ถ้าเรดาร์โล่งและเกิน 1 ชม. ใช้ "น่าจะมา") · ท่าเล่นน้ำใช้เฉพาะตอนฝนตกจริงหรือ ≥80%
- **ชาเย็น (ดูฝน) กับชานม (ดูลม) เป็นเพื่อนเท่ากัน** ไม่มีตัวหลักตัวรอง เรื่องเดียวกันพูดที่เดียว ไม่ซ้ำกันระหว่างสองการ์ด
- **หน้าตา**: น่ารัก minimal อ่านง่าย สื่อด้วยรูป ข้อความสั้น ฟอนต์ตัวเลข Fredoka ภาษาไทย Mitr/Anuphan ป้ายตัวเลขกลม สีพาสเทลตามโอกาสฝน
- **รายงานจากสวน**: 2 ปุ่ม (ไม่ตก / ฝนตกอยู่ → นิดเดียว ธรรมดา หนัก) ปรับพยากรณ์บนเครื่องที่กดผ่าน `Core.applyReport` (เต็ม 15 นาที หมดที่ 45) ค่าที่แนบใน issue และที่ logger เก็บต้องเป็นค่าก่อนปรับเสมอ
- **logger**: อย่าเปลี่ยนความหมายคอลัมน์เดิมใน csv ระหว่างเก็บข้อมูล (`p_radar` ยังไม่คูณ growth) ของใหม่ให้เก็บไฟล์/คอลัมน์แยก
- รูปใหม่จากผู้ใช้: พื้นขาว ไม่มีตัวหนังสือ ตัดพื้นหลังด้วย rembg โมเดล `isnet-anime` (flood fill ใช้ไม่ได้ ขนขาวหาย) ย่อเป็น 360×360 webp q82 แล้วฝัง ชาเย็นใช้สีชุด 21 ท่าแรก (ส้มอ่อน)

## วิธีทดสอบที่ใช้มา
- ตรวจ syntax: ดึงทุก `<script>` มา `new Function()` ใน node และ `node --check tools/log.mjs`
- Playwright + Chrome headless ดัก request ทั้งหมด (RainViewer, Open-Meteo, แผนที่ OSM, ฟอนต์) แล้วป้อนข้อมูลจำลอง: ฝนเข้าใกล้, ฝนตกที่สวน, เรดาร์โล่ง, ดึงข้อมูลไม่ได้, กลางวัน/กลางคืน, ก้อนฝนโต/ฝ่อ ดู error หน้าเว็บ ข้อความ ท่า และเรนเดอร์ `window.__makeCard()`
- ยังไม่เคยทดสอบบน iPhone จริงโดยผม ผู้ใช้เป็นคนเช็ค

## งานค้าง (เรียงตามที่คุยไว้)
1. **รูปคู่ในรูปแชร์** รอผู้ใช้ส่ง 6–9 รูป (ชาเย็นซ้าย ชานมขวา แนวนอน ~2:1): ฝนไม่มาลมเบา, ฝนไม่มาลมแรง, มีลุ้น, ฝนกำลังมา, ฝนตกที่สวน, ฝนตกลมแรงมาก, คืนฝนไม่มา, คืนมีลุ้น/ฝนกำลังมา, คืนฝนตก (+ งงทั้งคู่, หน้าคู่สำหรับไอคอน) ยังไม่มีรูปไหนให้ใช้รูปเดี่ยวสองตัวเหมือนเดิม
2. **การ์ด "คืนนี้กรีดยางได้ไหม"** ต้องถามผู้ใช้: เวลาเริ่มกรีด เวลาเก็บน้ำยาง และฝนหยุดแล้วรอกี่ชั่วโมงหน้ายางถึงแห้ง
3. **จูนจาก verify.json / reports.csv / wind.csv / trend.csv**
   - ทำแล้วใน 2.5.0 (2026-12-03) จากข้อมูล 28 พ.ย.–3 ธ.ค.: น้ำหนักเรดาร์ `RADAR_W` 0.7 คงที่ถึง 105 นาทีแล้วลดหมดที่ 150, `MODEL_SCALE` 0.75, ฝนก่อตัวเองเป็น floor `max(p, POPUP_W·pp)` (`POPUP_W` 0.5) skill ของ % ที่แอปแสดง 0.17 → 0.35 (leave-one-day-out 0.29)
   - logger ยังเขียน `p` ด้วย `blendV1` (สูตร 2.4) ส่วน verify.json มี component `p_app` = สูตรปัจจุบันที่คำนวณจากคอลัมน์เดิม ใช้ตัวนี้ติดตามผล
   - ยังเหลือ: จูนซ้ำเมื่อมีข้อมูลหนาแน่น ~2 สัปดาห์ (เช็คช่อง 60–80% ที่ยังสูงเกินจริงเล็กน้อย), ตัวคูณ growth, `REPORT_FLOOR`, เกณฑ์ CAPE ใน `airReady` และหาสาเหตุที่เรดาร์ตรงกับรายงานจากสวนแค่ 5/22 ก่อน (ตัวตัดสินอาจผิด)
4. เรดาร์: คิดทิศแยกแต่ละก้อน, นับฝนในรัศมี 3–5 กม. แทนจุดเดียว
5. แจ้งเตือนเข้ามือถือผ่าน GitHub Actions (ยังไม่ได้เลือกช่องทาง)
6. ~~ไอคอนแอปชุดใหม่ตามลายเส้นปัจจุบัน~~ ทำแล้วใน 2.5.1 (2026-12-03): ชาเย็นกับชานมนั่งใต้ใบบัว ต้นฉบับ 2048px และสคริปต์ทำทุกขนาดอยู่นอก repo ที่ `../icon-design/` (`deepseek/make_icons.py <master> <out> --favicon-box ...`, พรีวิว `deepseek/preview.html?set=<out>`) ลิงก์ไอคอนใน index.html และ manifest ต่อท้าย `?v=<เวอร์ชัน>` ไว้ล้างแคช ถ้าเปลี่ยนไอคอนอีกให้ขยับตามด้วย; ยังเหลือ: ทำใหม่ 3 ท่าชาเย็นที่สีเข้ม (`leafhide`, `rainup`, `nodata`), ไล่เช็คโหมดมืดหลังเปลี่ยนหน้าตา
7. ให้ทุกเครื่องเห็นรายงานล่าสุดตรงกัน (อ่านจาก GitHub issues) ถ้าผู้ใช้ต้องการ
8. ~~อัปโหลดขึ้น GitHub ไม่ได้~~ แก้แล้ว: Claude Code push เองได้ (2026-11-14)

## ข้อควรรู้
- RainViewer แบบฟรี (ตั้งแต่ 1 ม.ค. 2026): ซูมสูงสุด 7, ย้อนหลัง 2 ชม., ไม่มีภาพพยากรณ์
- Open-Meteo ราย 15 นาทีนอกอเมริกาเหนือ/ยุโรปกลางเป็นค่าเฉลี่ยจากรายชั่วโมง ไม่ช่วย
- ตัวคูณ growth, ค่า REPORT_FLOOR, เกณฑ์ลม และสูตรฝนก่อตัวเอง เป็นค่าที่ตั้งเอง ยังไม่ได้จูนจากข้อมูลจริง
- Open-Meteo ให้ `cape`, `lifted_index`, `temperature_2m`, `dew_point_2m` ที่พิกัดสวนได้ (เช็คแล้ว 2026-11-14)
