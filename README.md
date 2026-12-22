# ฝนจะตกไหมชาเย็น

หน้าเว็บหน้าเดียวสำหรับดูว่าพิกัดหนึ่งจะมีฝนในอีก 0–4 ชั่วโมงหรือไม่ ค่าเริ่มต้นคือพิกัดสวนที่ อ.คีรีรัฐนิคม จ.สุราษฎร์ธานี (9.032760, 98.944311)

## ข้อมูลที่ใช้

| แหล่ง | ใช้ทำอะไร |
|---|---|
| RainViewer (ภาพเรดาร์ย้อนหลัง 2 ชม. ทุก 10 นาที) | หาตำแหน่ง ความเร็ว และทิศของกลุ่มฝน แล้วเลื่อนไปข้างหน้า (0–2 ชม.) |
| Open-Meteo Ensemble API (ECMWF, GFS, ICON) | สัดส่วนสมาชิก ensemble ที่ให้ฝน ≥0.1 มม./ชม. |
| Open-Meteo Forecast API (ECMWF, GFS, ICON, JMA, GEM, CMA) | ปริมาณฝนรายชั่วโมงและ precipitation probability, ลมระดับ 700 hPa ใช้แทนความเร็วกลุ่มฝนเมื่อเรดาร์เห็นฝนน้อยเกิน |
| OpenStreetMap | แผนที่พื้นหลังของภาพเรดาร์ |

ไม่ต้องใช้ API key ทุกอย่างดึงในเบราว์เซอร์ของผู้เปิดหน้าเว็บ และรีเฟรชเองทุก 10 นาที

## วิธีรวมตัวเลข

โอกาสฝนต่อช่วง 15 นาที = w·(เรดาร์) + (1−w)·(แบบจำลอง × ความน่าเชื่อ) ค่าทั้งหมดจูนจาก log 28 พ.ย.–22 ธ.ค. 2026 (`Core.mix`)

- **w** = 0.7 ถึง 105 นาที แล้วลดเหลือ 0 ที่ 150 นาที (`Core.radarWeight`)
- **เรดาร์** อ่านล่วงหน้าจากต้นช่วงอีก 12 นาที (`Core.RADAR_AHEAD`): 7.5 นาทีให้ถึงกลางช่วง และราว 5 นาทีเพราะเวลาบนภาพ RainViewer คือเวลาที่ประกอบภาพ ไม่ใช่เวลาที่เรดาร์สแกน
- **ความน่าเชื่อของแบบจำลอง** = 0.15 + 0.25·e^(−ระยะฝนที่ใกล้สุด/25 กม.) + 0.5·(สัดส่วนที่รอบสวน 5 กม. มีฝนใน 2 ชม. ที่ผ่านมา) (`Core.modelTrust`) วันปกติแบบจำลองบอกฝนเกินจริงมาก แต่แม่นช่วงมรสุมเข้า เรดาร์เป็นตัวแยกสองแบบนี้ ถ้าไม่มีเรดาร์ใช้ 0.3
- **โอกาสรายชั่วโมงและ 4 ชั่วโมง** คือโอกาสที่ฝนจะมา "สักครั้ง" ในช่วงนั้น (`Core.anyRain`) ไม่ใช่ค่าของช่วง 15 นาทีที่สูงสุด

ฝนพาความร้อนที่ก่อตัวใหม่เรดาร์จะยังไม่เห็น ตัวเลขช่วงบ่ายจึงพึ่งแบบจำลองเป็นหลัก

## เปลี่ยนพิกัด

ต่อท้ายลิงก์ด้วย `?lat=...&lon=...` เช่น

```
https://shelbyplayro.github.io/weatheringwithchayen/?lat=9.0328&lon=98.9443
```

## เปิดใช้ GitHub Pages

Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save รอสักครู่จะได้ลิงก์ `https://shelbyplayro.github.io/weatheringwithchayen/`

## เครดิตข้อมูล

Weather data by [RainViewer](https://www.rainviewer.com) · [Open-Meteo](https://open-meteo.com) (CC BY 4.0) · © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors

## บันทึกความแม่นยำอัตโนมัติ

`.github/workflows/chayen-log.yml` runs on GitHub Actions about every 15 min (started by an outside timer, see "Logger timer" below) and calls `tools/log.mjs` ซึ่งใช้สูตรเดียวกับหน้าเว็บ (อ่านจาก `index.html` โดยตรง) แล้วเขียนผลลง branch `data`:

| ไฟล์ | เนื้อหา |
|---|---|
| `forecasts.csv` | พยากรณ์ 16 ช่วง × 15 นาทีของแต่ละรอบ แยกค่ารวม ค่าเรดาร์ และค่าแบบจำลอง |
| `observed.csv` | ภาพเรดาร์ทุก 10 นาที: มีฝนบนจุดสวนหรือไม่ และสัดส่วนฝนในรัศมี 1 กม. และ 5 กม. |
| `wind.csv` | ลมที่สวน (10 ม., กระโชก), ความเร็วกลุ่มฝนจากเรดาร์เทียบกับลมระดับบน, ระยะ/ทิศ/ETA ของฝนที่ใกล้ที่สุด ใช้ตรวจภายหลังว่าพยากรณ์พลาดตอนลมแบบไหน |
| `popup.csv` | ฝนที่ก่อตัวขึ้นเองในรัศมี 40 กม. (จำนวนก้อน, สัดส่วนพื้นที่ที่เพิ่งเปียก, ระยะก้อนใกล้สุด) กับความพร้อมของอากาศ (CAPE, lifted index, อุณหภูมิ, จุดน้ำค้าง) และโอกาสที่แอปบวกเพิ่มให้ช่วง 1 ชม. ข้างหน้า (`p_popup_60`) |
| `app.csv` | สิ่งที่แอปแสดงจริงในแต่ละช่วง (`p_app`) และค่าที่ใช้คำนวณ (`p_radar_app`, `near_km`, `wet_2h`) เริ่มตั้งแต่ 2.6.0 ส่วน `p` และ `p_radar` ใน `forecasts.csv` ยังเป็นความหมายเดิม |
| `reports.csv` | รายงานจากปุ่ม "ฝนตกอยู่ / ไม่ตก" ในแอป เทียบกับพยากรณ์ล่าสุด พยากรณ์ล่วงหน้า 1–2 ชม. และเรดาร์ ±10 นาที |
| `verify.json` | Brier score, skill เทียบค่าเฉลี่ย, แยกตามระยะเวลาล่วงหน้า, ตาราง reliability และสรุปผลเทียบกับรายงานจริง (`reports`) |

ค่าจริงที่ใช้ตัดสินคือเรดาร์ตรงสวน: ช่วง 15 นาทีนับว่า "ฝนตก" ถ้ามีภาพเรดาร์อย่างน้อยหนึ่งภาพในช่วงนั้นเห็นฝน

`verify.json` also has `coverage` (runs and radar frames kept in the last 24 h and 7 days; `radar_share` should be close to 1) and `last_run.snapshot` (false when the run skipped the forecast rows because another run wrote them less than 5 min earlier).

Components in `verify.json`: `p` = the 2.4 blend; `p_app` = the current formula rebuilt for every logged row (part of it was tuned on these rows); `p_shown` = what the app showed at the time, so the fair score. `windows` scores the hour boxes and the 4-hour chance.

### Logger timer

GitHub's own `schedule` for this repo fires only every ~6 h in practice (Nov 2026: 108 runs in 26 days instead of ~1,900), so only about a third of radar frames got logged. An outside timer now calls the workflow every 15 min; the `schedule` stays as a backup.

Setup (once, by the repo owner):
1. GitHub → Settings → Developer settings → Fine-grained personal access tokens → Generate new token. Repository access: only `shelbyplayro/weatheringwithchayen`. Permissions: **Actions: Read and write** (nothing else). Pick an expiry and note it, the timer stops working when the token expires.
2. cron-job.org (free account) → Create cronjob:
   - URL: `https://api.github.com/repos/shelbyplayro/weatheringwithchayen/actions/workflows/chayen-log.yml/dispatches`
   - Schedule: every 15 minutes
   - Advanced → Request method: `POST`
   - Headers: `Accept: application/vnd.github+json`, `Authorization: Bearer <token>`, `X-GitHub-Api-Version: 2022-11-28`
   - Request body: `{"ref":"main"}`
3. Use "Test run": GitHub answers `204`, and a `workflow_dispatch` run shows up under Actions → chayen-log.

Check it is working: `coverage.last_24h.radar_share` in `verify.json` on the `data` branch should reach ~1 within a day.

## ปุ่มแจ้งสถานการณ์จริง

ปุ่ม "ไม่ตก / ฝนตกอยู่" ในการ์ดชาเย็น (กดฝนตกอยู่แล้วเลือกระดับ นิดเดียว / ธรรมดา / หนัก)เปิดหน้า New issue ของ repo นี้พร้อมข้อความกรอกไว้ให้ กด Submit แล้ว workflow จะรันทันทีและนับรายงานนั้นเข้า `reports.csv` (คอลัมน์ `intensity` = light / moderate / heavy เฉพาะตอนฝนตก) นับเฉพาะ issue ที่เจ้าของ repo ผู้ร่วมงาน หรือบัญชีใน `TRUSTED_REPORTERS` (`tools/log.mjs`) เปิด

## ชาเย็น กับ ชานม

หน้าหลักมีเพื่อนสองตัวขนาดเท่ากัน ชาเย็นดมกลิ่นฝน (โอกาสฝน) ชานมดูลม (ทิศ ความเร็ว กระโชก และฝนที่ใกล้ที่สุดกำลังเข้าใกล้หรือเคลื่อนออก พร้อมเวลาโดยประมาณ) ข้อมูลของชานมใช้แสดงผลและบันทึกลง `wind.csv` เท่านั้น ยังไม่ปรับตัวเลขโอกาสฝน

รูปชานมใส่ที่ `CHAONM_STICKERS` ใน `index.html` (คีย์ `calm, light, strong, gust, approach, leave, away, unsure`) เพิ่มท่า `run, sniff, pinwheel` สำหรับรายชั่วโมง ท่ากลางคืน `n_sleep, n_zz, n_wrap, n_rain` ท่าฝนตกที่สวน `shelter` และท่าไม่มีข้อมูล `nodata`

## รูปแชร์

ปุ่มกล้องสร้างรูป 1080 px: สรุปฝนกับลม เพื่อนสองตัว โอกาสฝนราย ชม. และภาพเรดาร์ล่าสุด (วง 10 / 25 / 50 กม.) ถ้าอ่านภาพเรดาร์ไม่ได้ รูปจะสั้นลงและไม่มีส่วนเรดาร์

## รายงานจากสวนปรับพยากรณ์บนหน้าจอ

หลังกดรายงาน แอปใช้รายงานนั้นแทนเรดาร์สำหรับ "ตอนนี้" ทันที (`Core.applyReport`): แจ้งฝนตก = ถือว่าฝนตกอยู่ และยกโอกาสฝน 1 ชม. ข้างหน้าตามระดับ (หนักค้างนานกว่าเบา) แจ้งไม่ตก = ถือว่าไม่ตก และลดโอกาส 30 นาทีแรก น้ำหนักเต็ม 15 นาที แล้วลดจนหมดที่ 45 นาที มีผลเฉพาะเครื่องที่กดรายงาน และไม่กระทบ `tools/log.mjs` กับค่า forecast ที่แนบไปใน issue (ใช้ค่าก่อนปรับเสมอ)

## สเกลคำพูด (ใช้ทุกจุด)

| โอกาสฝน | คำบนหน้าจอ | ท่าชาเย็น |
|---|---|---|
| ต่ำกว่า 30% | ฝนไม่น่ามา | ท่าแดด/งีบ |
| 30–59% | มีลุ้นฝนช่วง … (ไม่บอกเวลามาถึง) | เอียงคอ ฟุดฟิด |
| 60–79% | ฝนน่าจะมาในอีกราว … | หูตั้ง / กางร่มรอ |
| 80% ขึ้นไป | ฝนมาแน่ ในอีกราว … (ถ้าเรดาร์ไม่เห็นฝนและเกิน 1 ชม. จะใช้ "น่าจะมา") | หูตั้ง / กางร่มรอ |
| ฝนตกที่สวน | ฝนตกที่สวนแล้ว | ท่าเล่นน้ำ |

ค่าอยู่ที่ `Core.P_MAYBE / P_LIKELY / P_SURE`

## เวอร์ชันและป๊อปอัปอัปเดต

เลขเวอร์ชันอยู่ที่บรรทัดบนสุดของ `index.html`:

```html
<meta name="app-version" content="2.0.0">
<meta name="app-notes" content="สรุปสั้น ๆ ว่ารอบนี้เปลี่ยนอะไร">
```

ทุกครั้งที่อัป `index.html` ใหม่ให้เปลี่ยนเลขนี้ (เลขหลังสุด = แก้เล็กน้อย, เลขกลาง = เพิ่มความสามารถ, เลขหน้า = เปลี่ยนใหญ่) หน้าเว็บที่เปิดค้างอยู่จะเช็คกับไฟล์บนเซิร์ฟเวอร์ตอนเปิด ทุก 30 นาที และตอนสลับกลับมาที่แอป ถ้าเลขไม่ตรงจะขึ้นป๊อปอัป "มีเวอร์ชันใหม่" พร้อมข้อความใน `app-notes` เลขเวอร์ชันปัจจุบันแสดงที่ท้ายหน้า

## ฝนที่ก่อตัวขึ้นเอง

`Core.popupCells` เทียบภาพเรดาร์ล่าสุดกับภาพเมื่อ 20 นาทีก่อน (เลื่อนตามทิศที่ฝนเคลื่อน) หาฝนในรัศมี 40 กม. ที่เมื่อ 20 นาทีก่อนไม่มีฝนอยู่ใกล้ ๆ ในรัศมีราว 4 กม. นับเป็นก้อนที่ก่อตัวขึ้นเอง (ก้อนเล็กกว่าราว 6 ตร.กม. ไม่นับ) `Core.airReady` อ่าน CAPE กับ lifted index จาก Open-Meteo แล้วบอกว่าอากาศพร้อมก่อฝนน้อย/ปานกลาง/มาก `Core.popupProb` แปลงสองอย่างนี้เป็นโอกาสที่ฝนจะก่อตัวตรงสวน (สูงสุด 45% เต็มที่ช่วง 20–90 นาที หมดที่ 3 ชม.) แล้ว `Core.addPopup` รวมเข้าโอกาสฝนแบบ 1 − (1 − p)(1 − p_popup) เฉพาะในแอป ส่วน `forecasts.csv` ยังเก็บ `p` แบบไม่รวม และเก็บข้อมูลส่วนนี้แยกไว้ใน `popup.csv` ตัวเลขทั้งหมดเป็นค่าที่ตั้งเอง ต้องจูนจากข้อมูลจริง

## ก้อนฝนโตหรือเล็กลง

`Core.rainTrend` ตามก้อนฝนต้นทาง (วงรัศมีราว 85 กม. ที่จะมาถึงสวนใน 40 นาที) ย้อนไป 5 ภาพล่าสุด แล้วดูว่าพื้นที่ฝนเพิ่มหรือลด ใช้เป็นข้อความบนการ์ดเท่านั้น ตั้งแต่ 2.6.0 ไม่คูณกับโอกาสฝนแล้ว เพราะทดสอบกับ log แล้วไม่ช่วยให้แม่นขึ้น ยังเก็บใน `trend.csv`

## ธีมคริสต์มาส

15–31 ธ.ค. (เวลาไทย) เปิดและปิดเอง: ไฟประดับด้านบน หิมะบนป้าย หมวกบนหัวทั้งสองตัว แตะชาเย็นหรือชานมแล้วทักทาย และหิมะตกทั้งหน้า (ปิดเปิดด้วยปุ่มเกล็ดหิมะ เครื่องจำค่าไว้ใน `chayen-snow` รูปแชร์มีหิมะตามปุ่มนี้ ถ้าเครื่องตั้ง "ลดการเคลื่อนไหว" หิมะจะไม่ตก) ดูตัวอย่างนอกช่วงได้ด้วย `?xmas=1` ปิดด้วย `?xmas=0` ตำแหน่งหมวกของแต่ละท่าอยู่ใน `HATS_A`, `HATS_B` ปิดเฉพาะหมวกด้วย `?hats=0`
