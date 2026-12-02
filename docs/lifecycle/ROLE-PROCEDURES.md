# ขั้นตอนรายบทบาทของ Observability Platform

ตัดสิน library boundary กับผู้ดูแล consumer จาก policy fixture และ retention decision ตาม BOO-160

ซอร์สที่ใช้ตรวจ `854aaeb0eb5e` วันที่ 2 ธันวาคม 2026

| รายการ | วิธีใช้ในการทบทวน |
|---|---|
| หน่วยที่จะตรวจ | หนึ่ง telemetry event ต่อ producer และ policy version |
| ใช้ input จาก | redaction fixture, retention decision และ topology ของ library consumer |
| วิธีตรวจ | ตรวจว่า export เหลือ field ที่อนุญาต และตัดข้อมูลก่อนส่งไป sink ตาม BOO-160 |
| ส่งกลับเมื่อ | library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ |
| เกณฑ์ที่ต้องขอมติ | เจ้าของตัดสิน library-only กับ consumer policy G2/G3 และยืนยันก่อนรับใน dashboard |
| ขอบเขตข้อมูล | เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier |

ขั้นในตารางระบุบทบาทที่รับงานตามขอบเขต เจ้าของโครงการต้องยืนยันผู้รับและผู้ตรวจจริง หากผลถูกจำกัดด้วย fixture, ข้อมูลไม่ครบ หรือ gate ของ environment ยังเปิด ให้บันทึกข้อจำกัดและส่งกลับผู้รับผิดชอบพร้อม revision

อ้างอิง [README.md](../../README.md), [PRODUCT.md](../../PRODUCT.md), [01-business-process.md](../../docs/diagrams/01-business-process.md), [telemetry_policy.py](../../scripts/telemetry_policy.py), [test_telemetry_policy.py](../../tests/test_telemetry_policy.py), [BOO-160-telemetry-redaction-retention.md](../../docs/gates/BOO-160-telemetry-redaction-retention.md)

<a id="analytics-decide"></a>

## ลงมติจากหลักฐาน

เริ่มเมื่อ มีตัวเลือก ผลที่ทวนซ้ำได้ และผู้มีอำนาจตัดสิน

| ขั้นและบทบาท | วิธีทำในโครงการนี้ | ผลที่ต้องส่งให้ผู้ตรวจ |
|---|---|---|
| `book-dev:analytics:decide@business-analyst` | บันทึกทางเลือกและหลักฐาน วิธีตีความ library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ และข้อยกเว้นที่ยังต้องยอมรับ | decision rationale และ follow-up criteria |
| `book-dev:analytics:decide@data-analyst-bi` | แนบตัวหาร ช่วงเวลา และรายการที่ยังขาดของ จำนวน producer ที่ผ่าน fixture redaction และมี owner ของ retention ให้ owner ตรวจความน่าเชื่อถือก่อนตัดสิน | insight pack และ measurement follow-up |
| `book-dev:analytics:decide@data-engineer` | ตรึง redaction fixture, retention decision และ topology ของ library consumer และ revision ที่ใช้ตัดสิน ระบุวิธี rerun หรือเปรียบเทียบผลในสัญญารุ่นถัดไป | measurement handoff contract |
| `book-dev:analytics:decide@product-manager` | พิจารณาผล จำนวน producer ที่ผ่าน fixture redaction และมี owner ของ retention และเลือกเดินต่อ จำกัดขอบเขต หรือพักงานตามเกณฑ์นี้ เจ้าของตัดสิน library-only กับ consumer policy G2/G3 และยืนยันก่อนรับใน dashboard | owned product decision record |
| `book-dev:analytics:decide@project-delivery-manager` | บันทึกมติ ผู้รับช่วง และวันที่ติดตาม กำหนดผลที่ต้องใช้ก่อนย้ายงานหรือปิด gate | decision handoff และ follow-up plan |
| `book-dev:analytics:decide@qa-test-engineer` | แยกผล fixture ใน `tests/test_telemetry_policy.py` จากหลักฐาน target แล้วกำหนดข้อที่ต้องตรวจซ้ำถ้ารับการเปลี่ยน | outcome verification checklist |
| `book-dev:analytics:decide@security-privacy-engineer` | ตรวจว่า decision ใช้หลักฐานตาม เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier และมีคนรับผิดชอบขอบเขตหากเปิดขั้นต่อไป | residual risk handoff |

## ผู้รับช่วงและหลักฐานปิดงาน

ส่งผลตรวจและข้อยกเว้นให้คนที่ตัดสินได้ เก็บ revision, run/fixture, ผู้ตรวจและคำตัดสินใน repo เจ้าของ ถ้าขั้นอยู่นอก scope ให้บันทึกเหตุผลและ trigger ที่จะเปิดใหม่ เมื่อผลยังไม่ครบให้คงขั้นไว้เปิด
