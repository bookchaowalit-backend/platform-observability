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

## เกณฑ์ตรวจ รับมอบ และส่งต่อของ Observability Platform

ใช้เมื่อออกแบบ change, ตรวจ candidate หรือเตรียมส่งผลให้ Observability library owner กับผู้ดูแล sink ซอร์สที่ใช้ตรวจ `5e02c441b986` วันที่ 2 ธันวาคม 2026

| รายการ | ใช้เป็นเกณฑ์ของโปรเจกต์ |
|---|---|
| หน่วยตรวจ | หนึ่ง telemetry event ต่อ producer และ policy version |
| หลักฐานตั้งต้น | redaction fixture, retention decision และ topology ของ library consumer |
| หลักฐาน QA ที่ต้องเตรียม | เก็บ redaction assertion, producer revision และ retention owner ตรงตาม library boundary |
| เหตุให้พักการรับ | library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ |
| วิธีเตรียมถอยกลับ | คง consumer pin ก่อนหน้าไว้และปิดใช้ข้อมูลที่ออกนอกนโยบายจนผู้ดูแลรับหลักฐาน |
| ผู้รับมติ | Observability library owner กับผู้ดูแล sink |

ผลในเครื่องอ้างกับ `854aaeb0eb5e` โปรเจกต์เป็น library และ policy ผล test ของ library ใช้พิสูจน์การรับข้อมูลของ sink ได้ตาม fixture เท่านั้น

แนบ revision, ขอบเขตที่ตรวจได้, ผลที่เห็น, ข้อจำกัด, ผู้ตรวจ และคำตัดสินกับ artifact ใน repo เจ้าของ ถ้าชุดตรวจหรือ approval ของ target ยังไม่ถึงเกณฑ์ ให้บันทึกผลที่มีและเลือก hold

อ้างอิง [01-business-process.md](../../docs/diagrams/01-business-process.md) · [PRODUCT.md](../../PRODUCT.md) · [BOO-160-telemetry-redaction-retention.md](../../docs/gates/BOO-160-telemetry-redaction-retention.md) · [test_telemetry_policy.py](../../tests/test_telemetry_policy.py) · [DECISION-2026-11-04-library-not-service.md](../../docs/DECISION-2026-11-04-library-not-service.md) · [telemetry_policy.py](../../scripts/telemetry_policy.py)

<a id="engineering-design"></a>

### ออกแบบงานและผลรับมอบ

เริ่มเมื่อ มีความต้องการและข้อยกเว้นที่ต้องพิสูจน์

| ขั้นและบทบาท | วิธีทำใน repo นี้ | ผลที่ผู้ตรวจต้องได้รับ |
|---|---|---|
| `book-dev:engineering:design@product-manager` | กำหนดขอบเขตที่เสนอให้ Observability library owner กับผู้ดูแล sink รับสำหรับ หนึ่ง telemetry event ต่อ producer และ policy version และขอให้ตัดสินเงื่อนไขก่อนขยาย scope | prioritised scope และ acceptance criteria |
| `book-dev:engineering:design@business-analyst` | ลาก trace จาก redaction fixture, retention decision และ topology ของ library consumer ไปยังผลยอมรับ แยกกรณีผ่าน ปฏิเสธ และ library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ พร้อมข้อที่ต้องถามเจ้าของ | process map, traceability matrix และ acceptance criteria |
| `book-dev:engineering:design@ux-ui-designer` | วาง flow ของ telemetry policy library และ fixture export ให้คนอ่านเห็นผลปกติ ข้อมูลขาด และวิธีส่งต่อเมื่อผิด หาก UI อยู่ฝั่ง consumer ให้ส่งตัวอย่าง output แทน | wireflow, UI states และ accessibility acceptance |
| `book-dev:engineering:design@solution-architect` | กำหนด boundary และ dependency ของ `scripts/telemetry_policy.py` โดยบันทึก test data, revision และ compatibility ที่ผู้รับต้องพิสูจน์ | architecture decision record และ interface contract |
| `book-dev:engineering:design@frontend-engineer` | จัด use case แสดงผลของ telemetry policy library และ fixture export และตัวอย่าง error/empty จาก contract ถ้า repo มีเพียง API หรือ library ให้ระบุผู้รับช่วงของ consumer | component/state contract และ UI integration notes |
| `book-dev:engineering:design@backend-engineer` | กำหนด validation, states และ error สำหรับ หนึ่ง telemetry event ต่อ producer และ policy version จาก `scripts/telemetry_policy.py` แล้วให้ reviewer ตัดสินก่อนเปลี่ยน contract | API/schema decision และ error contract |
| `book-dev:engineering:design@qa-test-engineer` | ทำ test plan ที่ให้ผลตรวจตรงกับเกณฑ์ของโครงการ ตรวจว่า export เหลือ field ที่อนุญาต และตัดข้อมูลก่อนส่งไป sink ตาม BOO-160 แยก local จากกรณี target และระบุชนิดหลักฐานที่ยังขาด | test plan, fixture contract และ coverage matrix |
| `book-dev:engineering:design@security-privacy-engineer` | ระบุขอบเขตของ owner และสิทธิ์ผู้รับของแต่ละ artifact พร้อมเกณฑ์การแบ่งปัน เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier | security/privacy decision และ control plan |
| `book-dev:engineering:design@devops-sre-platform` | ทำแผนตรวจ candidate และ recovery ที่นำ revision เดิมกลับมาทวนได้ ระบุ dependency ที่ไม่ได้อยู่ในชุด local | delivery/recovery design และ environment contract |
| `book-dev:engineering:design@technical-writer` | ทำดัชนีให้เจอ requirement, acceptance, test ของ telemetry policy library และ fixture export และชื่อคนรับเมื่อข้อจำกัดเปลี่ยน | document map และ template selection |

<a id="engineering-verify"></a>

### ตรวจผลกับซอร์สและเกณฑ์รับงาน

เริ่มเมื่อ มี candidate, test fixture และ expected outcome ที่จับคู่ได้

| ขั้นและบทบาท | วิธีทำใน repo นี้ | ผลที่ผู้ตรวจต้องได้รับ |
|---|---|---|
| `book-dev:engineering:verify@product-manager` | เทียบ expected outcome กับผลที่ตรวจจริงของ หนึ่ง telemetry event ต่อ producer และ policy version ส่งรายการ accept, exception หรือ hold ให้ Observability library owner กับผู้ดูแล sink พร้อมเหตุผล | product acceptance record |
| `book-dev:engineering:verify@business-analyst` | ทวน trace และ test case ของ library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ แล้วเก็บผล observed คู่กับเกณฑ์ที่ผู้ใช้หรือเจ้าของยืนยัน | acceptance matrix พร้อมผลตรวจ |
| `book-dev:engineering:verify@ux-ui-designer` | ทำ walkthrough ของ telemetry policy library และ fixture export ด้วยข้อมูลปกติและเคสผิด แล้วส่ง defect ที่ทำให้คนอ่านผลสับสน | UI review result และ defect list |
| `book-dev:engineering:verify@solution-architect` | ทวน contract และ failure behavior ของ `scripts/telemetry_policy.py` กับข้อจำกัดในเอกสาร ติดป้าย dependency ที่ยังต้องมีผลใน target | contract/non-functional verification result |
| `book-dev:engineering:verify@frontend-engineer` | เก็บผลตรวจ output, state, source link และ defect disposition ของ surface ที่มี ระบุเงื่อนไขตรวจกับ UI ของ consumer หากเป็น API-only | frontend verification report และ defect disposition |
| `book-dev:engineering:verify@backend-engineer` | ตรวจผลรับ ปฏิเสธ และการทำซ้ำของ หนึ่ง telemetry event ต่อ producer และ policy version แล้วส่ง expected/observed กับ recovery evidence ที่มี | API verification report พร้อม actual response/result |
| `book-dev:engineering:verify@qa-test-engineer` | ใช้ `tests/test_telemetry_policy.py` และเกณฑ์ของโครงการ เก็บ redaction assertion, producer revision และ retention owner ตรงตาม library boundary บันทึก pass, skip, fail และสิ่งที่ต้องทวนเพิ่มก่อน acceptance | test run report, defect list และ acceptance recommendation |
| `book-dev:engineering:verify@security-privacy-engineer` | ทวนสิทธิ์และผลปฏิเสธใน fixture พร้อมบันทึก residual risk และเกณฑ์ต่อข้อมูล เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier | security/privacy test result และ residual risk |
| `book-dev:engineering:verify@devops-sre-platform` | เก็บ build, readiness และผล local ที่ผูกกับ revision แยกงาน recovery และ smoke ที่ต้องรอ environment | build/health/recovery run report |
| `book-dev:engineering:verify@technical-writer` | ให้ผู้ตรวจทำตามคำอธิบายของ telemetry policy library และ fixture export จาก revision เดียวกัน แล้วอัปเดตขั้นที่ผลจริงหรือ error ต่างจากคู่มือ | documentation verification result |

<a id="engineering-release-readiness"></a>

### ทบทวนก่อนรับรุ่น

เริ่มเมื่อ มี revision ที่จะรับ ผลตรวจตาม scope และผู้ที่มีอำนาจตัดสิน

| ขั้นและบทบาท | วิธีทำใน repo นี้ | ผลที่ผู้ตรวจต้องได้รับ |
|---|---|---|
| `book-dev:engineering:release-readiness@product-manager` | ขอคำตัดสินจาก Observability library owner กับผู้ดูแล sink ตามเงื่อนไขของโครงการ เจ้าของตัดสิน library-only กับ consumer policy G2/G3 และยืนยันก่อนรับใน dashboard บันทึกทางเลือก hold และผู้รับผลก่อนเปิดขอบเขตใหม่ | go/no-go decision และ outcome owner handoff |
| `book-dev:engineering:release-readiness@business-analyst` | จัดรายการข้อกำหนดกับผลรับมอบของ หนึ่ง telemetry event ต่อ producer และ policy version พร้อม unresolved decision จาก library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ และบุคคลที่ต้องรับ | requirements handoff และ unresolved decision list |
| `book-dev:engineering:release-readiness@ux-ui-designer` | ทวนขั้นก่อนและหลังใช้ telemetry policy library และ fixture export กับ reviewer จาก candidate เดียวกัน เก็บ known limitation ที่ผู้รับรุ่นต้องเห็น | approved design handoff และ known design limitations |
| `book-dev:engineering:release-readiness@solution-architect` | ผูก revision ของ `scripts/telemetry_policy.py` กับ dependency และข้อมูลรับรองการทำงานของ consumer จดสิ่งที่ต้องมีเพิ่มก่อนให้ Go | architecture readiness decision และ dependency handoff |
| `book-dev:engineering:release-readiness@frontend-engineer` | ทวน build และหน้าหรือ output ที่เปิดให้ผู้รับเห็นใน telemetry policy library และ fixture export ส่ง artifact, fixture และจุดที่ต้องทดสอบบน preview | frontend build evidence และ handoff notes |
| `book-dev:engineering:release-readiness@backend-engineer` | ตรวจ behavior ของ candidate ตาม ตรวจว่า export เหลือ field ที่อนุญาต และตัดข้อมูลก่อนส่งไป sink ตาม BOO-160 เก็บสถานะก่อนเปลี่ยนและขั้นยืนยันข้อมูลหรือ contract หลัง recovery | backend release checklist และ recovery evidence |
| `book-dev:engineering:release-readiness@qa-test-engineer` | รวบรวมข้อเท็จจริงจาก `tests/test_telemetry_policy.py` และรายการที่ต้องทวนก่อนปล่อยรุ่น เก็บ redaction assertion, producer revision และ retention owner ตรงตาม library boundary ออกคำแนะนำรับหรือ hold ตามขอบเขต | QA sign-off หรือ explicit hold recommendation |
| `book-dev:engineering:release-readiness@security-privacy-engineer` | ตรวจการเผยแพร่และสิทธิ์ โดยยึด เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier ส่งผล review หรือเหตุ hold ไปยังผู้อนุมัติ | security approval หรือ documented hold |
| `book-dev:engineering:release-readiness@devops-sre-platform` | เก็บ release candidate และ monitoring/checklist เสนอวิธีคืนสภาพให้เจ้าของรับ คง consumer pin ก่อนหน้าไว้และปิดใช้ข้อมูลที่ออกนอกนโยบายจนผู้ดูแลรับหลักฐาน | release checklist, monitoring handoff และ rollback rehearsal result |
| `book-dev:engineering:release-readiness@technical-writer` | จัด release notes, ข้อจำกัดและทางส่งต่อของ telemetry policy library และ fixture export พร้อม revision, evidence และผู้ถือมติ | release notes และ handoff documentation pack |

<a id="analytics-validate"></a>

### ตรวจความน่าเชื่อถือของผล

เริ่มเมื่อ มีตัวหาร วิธีเก็บ และข้อที่ไม่ควรรวมเป็นผลผ่าน

| ขั้นและบทบาท | วิธีทำใน repo นี้ | ผลที่ผู้ตรวจต้องได้รับ |
|---|---|---|
| `book-dev:analytics:validate@product-manager` | ทวนว่า จำนวน producer ที่ผ่าน fixture redaction และมี owner ของ retention ใช้ตัดสินประเด็นของโครงการได้ จดผลกระทบและสิ่งที่ยังไม่รู้ก่อนให้เจ้าของรับผล | product impact ของ anomaly |
| `book-dev:analytics:validate@business-analyst` | เทียบความหมายของ input/output กับ หนึ่ง telemetry event ต่อ producer และ policy version ระบุว่าข้อแตกต่าง library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ เป็นผลจริงหรือข้อจำกัดของหลักฐาน | business validation disposition |
| `book-dev:analytics:validate@data-analyst-bi` | ตรวจ denominator, ช่วงเวลา และกลุ่ม pass/fail/skip ให้สอดคล้องกับ metric และเก็บ quality report แยกกลุ่มเทียบไม่ได้ | data quality report |
| `book-dev:analytics:validate@data-engineer` | ตรวจที่มาของ redaction fixture, retention decision และ topology ของ library consumer และ revision ให้ผู้ตรวจทำซ้ำได้ จากนั้นทวนกรณีเทียบกับ `scripts/telemetry_policy.py` | data quality control report |
| `book-dev:analytics:validate@qa-test-engineer` | เลือกรอบตัวแทนและทำซ้ำกรณีผิดที่ `tests/test_telemetry_policy.py` แนบ expected, observed และข้อยกเว้น | validation test report |
| `book-dev:analytics:validate@security-privacy-engineer` | ทวนหลักฐานตั้งแต่ขั้นรวบรวมจนส่งต่อว่าตรงขอบเขต เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier ถ้าขาดสิทธิ์ให้พักผลไว้ | privacy validation result |
| `book-dev:analytics:validate@project-delivery-manager` | ผูก anomaly กับผู้รับเรื่อง วันทบทวน และเงื่อนไขปิดก่อนให้ Observability library owner กับผู้ดูแล sink นำผลไปตัดสิน | issue ownership log |

<a id="analytics-analyze"></a>

### วิเคราะห์ข้อยกเว้นและผลกระทบ

เริ่มเมื่อ มีผลที่ผ่านตรวจเงื่อนไขเทียบชุดแล้ว

| ขั้นและบทบาท | วิธีทำใน repo นี้ | ผลที่ผู้ตรวจต้องได้รับ |
|---|---|---|
| `book-dev:analytics:analyze@product-manager` | ใช้ผล จำนวน producer ที่ผ่าน fixture redaction และมี owner ของ retention เพื่อตรวจความพร้อมของ หนึ่ง telemetry event ต่อ producer และ policy version ตาม scope ถ้าไม่พอให้บันทึกสมมติฐานและผู้ทวน | decision-focused insight |
| `book-dev:analytics:analyze@business-analyst` | โยงกรณี library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ กลับไปหา requirement และเหตุของข้อแตกต่าง จัดกลุ่มงานเพื่อส่งผู้รับผิดชอบ | assumption/interpretation note |
| `book-dev:analytics:analyze@data-analyst-bi` | เปรียบเทียบผลที่มีหน่วยและขอบเขตตรงกัน แยก fixture, ผลที่ใช้ไม่ได้ และสิ่งที่ยังรอหลักฐาน target | reproducible analysis artifact |
| `book-dev:analytics:analyze@data-engineer` | เทียบ redaction fixture, retention decision และ topology ของ library consumer ก่อนและหลัง แยกผลจาก source, transform, schema หรือสภาพแวดล้อม | dataset/query lineage pack |
| `book-dev:analytics:analyze@qa-test-engineer` | ทำซ้ำข้อผิดปกติที่ `tests/test_telemetry_policy.py` ครอบคลุม แล้วบันทึกหลักฐานที่ต้องสร้างใหม่สำหรับ library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ | reproduction check result |
| `book-dev:analytics:analyze@security-privacy-engineer` | ตรวจว่าการแยกรายงานยังคงขอบเขตข้อมูลของโครงการ เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier หากเสี่ยงให้ส่งรวมเฉพาะระดับที่อนุญาต | disclosure/redaction note |
| `book-dev:analytics:analyze@project-delivery-manager` | เก็บผลกระทบ ผู้รับ และเงื่อนไขทวนซ้ำลงรายการงานก่อนเอาผลไปใช้ตัดสิน release | analysis review agenda |

<a id="knowledge-synthesize"></a>

### สรุปวิธีใช้และข้อจำกัด

เริ่มเมื่อ มี source และผลที่ตรวจซ้ำได้

| ขั้นและบทบาท | วิธีทำใน repo นี้ | ผลที่ผู้ตรวจต้องได้รับ |
|---|---|---|
| `book-dev:knowledge:synthesize@product-manager` | สรุปผลที่หลักฐานรองรับต่อ หนึ่ง telemetry event ต่อ producer และ policy version และเงื่อนไขที่ Observability library owner กับผู้ดูแล sink ยังต้องตัดสิน | decision-ready synthesis |
| `book-dev:knowledge:synthesize@business-analyst` | แปลง library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ เป็นข้อถามหรือข้อยกเว้นในคู่มือด้วยผลสังเกตและขั้นตรวจซ้ำ | traceable process explanation |
| `book-dev:knowledge:synthesize@knowledge-manager` | ทำดัชนีจาก source revision ไป `scripts/telemetry_policy.py`, fixture และมติเจ้าของที่อนุญาตให้คนอื่นอ้าง | source map และ synthesis draft |
| `book-dev:knowledge:synthesize@technical-writer` | จัดตัวอย่างสำหรับ telemetry policy library และ fixture export ที่ระบุ input ผลคาด ทางที่ผิด และใครรับช่วง | reviewable draft |
| `book-dev:knowledge:synthesize@security-privacy-engineer` | ทวนข้อมูลในสรุปและระดับผู้รับให้ตรงตาม เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier | redaction review note |
| `book-dev:knowledge:synthesize@qa-test-engineer` | ทวนตัวอย่างตาม `tests/test_telemetry_policy.py` และยืนยันว่าข้อสรุปไม่เกินขอบเขต fixture | claim review result |

<a id="knowledge-publish"></a>

### ทบทวนเอกสารที่จะส่งต่อ

เริ่มเมื่อ มีผู้รับ revision ขอบเขตข้อมูล และเกณฑ์ขออนุมัติ

| ขั้นและบทบาท | วิธีทำใน repo นี้ | ผลที่ผู้ตรวจต้องได้รับ |
|---|---|---|
| `book-dev:knowledge:publish@product-manager` | ขอให้ Observability library owner กับผู้ดูแล sink รับขอบเขตผู้รับและแหล่งหลักฐานก่อนส่งคู่มือหรือผลงานที่เกี่ยวกับ หนึ่ง telemetry event ต่อ producer และ policy version | approved knowledge handoff |
| `book-dev:knowledge:publish@business-analyst` | แนบข้อกำหนดและข้อจำกัดของ telemetry policy library และ fixture export ให้ผู้รับรู้ว่าหลักฐานไหนใช้ได้และเมื่อไรต้องส่งกลับ | process handoff note |
| `book-dev:knowledge:publish@knowledge-manager` | ระบุ revision, artifact, audience, owner และ approval ของฉบับที่จะให้เข้าถึง | versioned approved artifact |
| `book-dev:knowledge:publish@technical-writer` | เตรียมคู่มือทำซ้ำและข้อผิดพลาดที่เกี่ยวกับ library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ ตัดลิงก์ที่ผู้รับเปิดไม่ได้ | published guide/runbook |
| `book-dev:knowledge:publish@security-privacy-engineer` | ตรวจสำเนาที่เสนอให้แชร์ตาม เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier และคงขั้นไว้เปิดหากหาเจ้าของอนุมัติไม่ได้ | disclosure approval |
| `book-dev:knowledge:publish@qa-test-engineer` | ลองเปิดเอกสารและตรวจผลตัวอย่างจาก `tests/test_telemetry_policy.py` ในบริบทของผู้รับที่ได้รับอนุญาต | publication test report |

<a id="knowledge-review"></a>

### ทวนหลักฐานและขั้นตอนเมื่อเปลี่ยนรุ่น

เริ่มเมื่อ มีการเปลี่ยน contract, dependency, scope หรือผลทดสอบ

| ขั้นและบทบาท | วิธีทำใน repo นี้ | ผลที่ผู้ตรวจต้องได้รับ |
|---|---|---|
| `book-dev:knowledge:review@product-manager` | ทวนหน่วย หนึ่ง telemetry event ต่อ producer และ policy version กับมติและขอบเขตปัจจุบัน ขอให้ Observability library owner กับผู้ดูแล sink ยืนยันเมื่อถึงเงื่อนไขเปลี่ยน | knowledge outcome review |
| `book-dev:knowledge:review@business-analyst` | ตรวจ drift ระหว่าง redaction fixture, retention decision และ topology ของ library consumer กับผลที่ระบุ และแก้ acceptance เมื่อสถานการณ์ต่างไป | freshness/impact review |
| `book-dev:knowledge:review@knowledge-manager` | ตรวจ revision, owner และ audience ของผลอ้าง หลังเปลี่ยนหลักฐานให้ทบทวนฉบับที่ใช้ต่อ | freshness review record |
| `book-dev:knowledge:review@technical-writer` | ทวนคู่มือของ telemetry policy library และ fixture export กับ `scripts/telemetry_policy.py` และ `tests/test_telemetry_policy.py` ตรวจทางส่งกลับเมื่อพบผลผิด | freshness and usability result |
| `book-dev:knowledge:review@security-privacy-engineer` | ทบทวนขอบเขตอนุญาตใช้ตาม เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier พร้อมระบุว่าใครถอดหรือแก้ artifact ที่ใช้เกินสิทธิ์ | permission/freshness risk review |
| `book-dev:knowledge:review@qa-test-engineer` | ตรวจ sample ของ revision ใหม่และอัปเดต test disposition ก่อนยืนยันว่าคู่มือยังใช้ได้ | repeat-use acceptance result |

<a id="engineering-implement"></a>

## ลงมือแก้และส่งงานของ Observability Platform

เริ่มเมื่อมี scope ที่เจ้าของรับและวิธีตรวจของ หนึ่ง telemetry event ต่อ producer และ policy version patch ของ library ใช้ consumer pin และ policy fixture เป็นสิ่งส่งต่อ ตรวจผลการรับข้อมูลของ sink ในขอบเขต consumer

หลักฐาน local ที่ใช้เทียบกับงานใหม่อ้างซอร์ส `854aaeb0eb5e` สำหรับ revision ที่จะรับจริงให้บันทึกผลจาก fixture และ environment ที่มีอำนาจรับผลของรุ่นนั้น

อ้างอิง [PRODUCT.md](../../PRODUCT.md) · [01-business-process.md](../../docs/diagrams/01-business-process.md) · [telemetry_policy.py](../../scripts/telemetry_policy.py) · [test_telemetry_policy.py](../../tests/test_telemetry_policy.py) · [BOO-160-telemetry-redaction-retention.md](../../docs/gates/BOO-160-telemetry-redaction-retention.md)

| ขั้นและบทบาท | วิธีทำในโครงการนี้ | ผลที่ต้องส่งให้ผู้ตรวจ |
|---|---|---|
| `book-dev:engineering:implement@product-manager` | บันทึก scope ของ patch สำหรับ หนึ่ง telemetry event ต่อ producer และ policy version พร้อมสิ่งที่ยอมรับและเงื่อนไขพักตามเกณฑ์นี้ เจ้าของตัดสิน library-only กับ consumer policy G2/G3 และยืนยันก่อนรับใน dashboard ส่งเฉพาะขอบเขตที่ owner รับไปทำ | scope decision log และ accepted change list |
| `book-dev:engineering:implement@business-analyst` | ปรับ trace จาก redaction fixture, retention decision และ topology ของ library consumer ไปถึงผลที่เปลี่ยน ระบุ acceptance เดิมและใหม่ รวมถึงเคส library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ ที่ต้องทวน | clarification record และ updated traceability |
| `book-dev:engineering:implement@ux-ui-designer` | จัด input และตัวอย่างผลปกติ/ผิดของ telemetry policy library และ fixture export ที่ผู้พัฒนาทำตามได้ ถ้าเป็น CLI/API ให้ส่งตัวอย่าง output หรือ error ให้ผู้ดูแล consumer | implementation-ready design handoff |
| `book-dev:engineering:implement@solution-architect` | ทวน patch ที่ `scripts/telemetry_policy.py` กับ dependency และ contract ที่ระบุ เก็บส่วนที่เข้ากันได้และข้อเสนอที่ต้องให้เจ้าของรับก่อนย้าย boundary | architecture conformance note |
| `book-dev:engineering:implement@frontend-engineer` | แก้ส่วนที่ผู้ใช้เห็นของ telemetry policy library และ fixture export ตามถ้อยคำและ state ที่รับแล้ว ทวนผล fixture ถ้า repo เป็น backend/library ให้ส่ง integration note ให้เจ้าของ UI ก่อนเปลี่ยน contract | tested frontend change พร้อม actual test result |
| `book-dev:engineering:implement@backend-engineer` | แก้ logic ของ หนึ่ง telemetry event ต่อ producer และ policy version ที่ `scripts/telemetry_policy.py` ภายใต้กฎของโครงการ ตรวจว่า export เหลือ field ที่อนุญาต และตัดข้อมูลก่อนส่งไป sink ตาม BOO-160 แล้วแนบผลจาก fixture สำหรับเคสเดิมและเคสเปลี่ยนกับ migration note เมื่อ schema เปลี่ยน | tested backend change และ migration note |
| `book-dev:engineering:implement@qa-test-engineer` | จับ acceptance กับ `tests/test_telemetry_policy.py` และเพิ่มหรือขยายเคสของ library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ เมื่อผลที่มีอยู่ยังพิสูจน์ไม่ได้ เก็บ expected, observed, revision และ defect disposition | automated/manual test cases |
| `book-dev:engineering:implement@security-privacy-engineer` | ทวนสิทธิ์และผลของการเปลี่ยนแปลงตามขอบเขต เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier ตรวจตัวอย่าง log/fixture ก่อนส่งต่อและเก็บเหตุผลของข้อยกเว้น | control implementation note |
| `book-dev:engineering:implement@devops-sre-platform` | บันทึกรูปแบบ build/test ที่ทำซ้ำได้จาก lockfile และ revision เก็บ candidate กับวิธีกลับก่อนหน้าเมื่อเจอ library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ รับมติ target แยกก่อนใช้จริง | repeatable automation/config change |
| `book-dev:engineering:implement@technical-writer` | อัปเดตเส้นทางการใช้งานใน telemetry policy library และ fixture export ขั้นทดสอบและทางแก้เมื่อผิด แล้วเชื่อม source change, `tests/test_telemetry_policy.py`, และผู้รับช่วงในเอกสารของ revision เดียวกัน | updated guide/runbook พร้อม source links |

เมื่อส่ง patch ให้ระบุ scope, revision, ผลตรวจ, ข้อจำกัดและคนรับงาน รอคำตัดสินก่อนย้ายข้อมูลหรือเปลี่ยนขอบเขตที่ต้องอนุมัติ

## สำรวจ เก็บหลักฐาน และใช้ผลของ Observability Platform

หน่วยงานในส่วนนี้คือ หนึ่ง telemetry event ต่อ producer และ policy version ซอร์สที่ใช้อ้าง `f7173c28d70d` และผล local ก่อนหน้าอ้าง `854aaeb0eb5e` ตรวจแล้วว่าความเปลี่ยนแปลงระหว่าง revision เป็นเอกสาร ผู้รับผลคือ Observability library owner กับผู้ดูแล sink

เริ่มจาก redaction fixture, retention decision และ topology ของ library consumer เมื่อพบ library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ ให้แยกเหตุ ผลที่ยืนยันได้ และผู้รับผิดชอบก่อนขยาย scope

อ้างอิง [PRODUCT.md](../../PRODUCT.md) · [01-business-process.md](../../docs/diagrams/01-business-process.md) · [telemetry_policy.py](../../scripts/telemetry_policy.py) · [test_telemetry_policy.py](../../tests/test_telemetry_policy.py) · [BOO-160-telemetry-redaction-retention.md](../../docs/gates/BOO-160-telemetry-redaction-retention.md)

<a id="role-metric-01"></a>

### ตัววัดสำหรับทบทวนหลักฐาน ROLE-METRIC-01

| รายการ | ขอบเขตที่ต้องยืนยันก่อนใช้ |
|---|---|
| ตัวนับ | producer-policy cases ที่ field output ผ่าน redaction พร้อม retention owner |
| ตัวหาร | cases ที่ระบุ producer pin และ policy revision ก่อนตรวจ |
| แยกออกจากผลผ่าน | แยก raw event, ข้อมูล user และ integration ของ sink ยังไม่รับ |
| ใช้ประกอบการตัดสิน | ใช้ตัดสิน library boundary กับ sink owner ตาม BOO-160 |
| รอบที่ทวน | ต่อ revision, fixture set หรือ run scope ที่ประกาศและตรวจซ้ำได้ |
| ผู้รับหลักฐาน | Observability library owner กับผู้ดูแล sink |

ตัววัดนี้เป็นข้อเสนอสำหรับทวน fixture และ artifact ให้รายงานจำนวนผ่านและจำนวนที่เลือกตรวจคู่กัน หากตัวหารเป็นศูนย์ให้บันทึกว่าไม่มีข้อมูลสำหรับคำนวณ ให้เก็บผลที่ยังไม่ทราบและผลอยู่นอก scope แยกจากผ่าน ก่อนใช้เป็น KPI ของระบบ เจ้าของต้องยืนยัน baseline, target, รอบเก็บ และสิทธิ์แหล่งข้อมูล

<a id="engineering-discover"></a>

### สำรวจโจทย์และขอบเขต

เริ่มเมื่อ ผู้ใช้หรือผู้ดูแลต้องตัดสินว่าจะแก้อะไรในขอบเขตโครงการ

| ขั้นและบทบาท | วิธีทำในโครงการนี้ | ผลที่ต้องส่งให้ผู้ตรวจ |
|---|---|---|
| `book-dev:engineering:discover@product-manager` | ถามผู้ใช้ว่าจะตัดสินอะไรจาก หนึ่ง telemetry event ต่อ producer และ policy version และบันทึก outcome, scope และข้อที่จะพัก ให้ Observability library owner กับผู้ดูแล sink รับก่อนเริ่มเปลี่ยน | product problem brief และ outcome hypothesis |
| `book-dev:engineering:discover@business-analyst` | ลากทางเดินจาก redaction fixture, retention decision และ topology ของ library consumer สู่ผลที่ผู้รับต้องใช้ แยกคำถามที่ต้องพิสูจน์จาก library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ ไว้ใน discovery brief | discovery brief และ stakeholder requirement log |
| `book-dev:engineering:discover@ux-ui-designer` | ให้ผู้รับลองอ่าน telemetry policy library และ fixture export เมื่อมีข้อมูล ไม่มีข้อมูล หรือพบ library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ จดงานที่ยังทำต่อไม่ได้และข้อมูลที่เขาต้องการ | user task map และ experience constraints |
| `book-dev:engineering:discover@solution-architect` | วางแผนที่ของ `scripts/telemetry_policy.py`, dependency และผู้ถือข้อมูล แยก fixture local จากงานที่ต้องขอมติตามขอบเขต | context map และ boundary constraints |
| `book-dev:engineering:discover@frontend-engineer` | ทำบัญชีหน้าหรือ output ที่ checkout มี และบันทึก state/error ที่ผู้ใช้เห็น ถ้าส่วนแสดงผลอยู่ฝั่ง consumer ให้ระบุผู้รับ integration note | client surface inventory และ state questions |
| `book-dev:engineering:discover@backend-engineer` | ตรวจ input/output และ error classes ใน `scripts/telemetry_policy.py` ระบุสัญญาที่กระทบ หนึ่ง telemetry event ต่อ producer และ policy version และผู้มีสิทธิ์รับการเปลี่ยน | service boundary และ data rule inventory |
| `book-dev:engineering:discover@qa-test-engineer` | เลือกเคสจาก `tests/test_telemetry_policy.py` เป็นฐาน และเพิ่มคำถามตรวจรับสำหรับ library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ ที่ยังไม่มีผลพิสูจน์ | risk-based acceptance question list |
| `book-dev:engineering:discover@security-privacy-engineer` | จำแนก input, fixture และ log ตามขอบเขต เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier ระบุผู้รับผิดชอบที่ตัดสินการเปิดใช้ข้อมูล | data classification และ threat inventory |
| `book-dev:engineering:discover@devops-sre-platform` | จด toolchain, dependency, local artifact และขอบเขตการใช้ target ที่จำเป็นต่อการตรวจซ้ำ | runtime dependency map และ SLO questions |
| `book-dev:engineering:discover@technical-writer` | ระบุคนอ่านของ telemetry policy library และ fixture export และเอกสารที่ใช้ตรวจ หนึ่ง telemetry event ต่อ producer และ policy version ผูกคำถามที่ยังไม่ทราบกับคนรับเรื่อง | documentation audience/boundary brief |

<a id="analytics-define-metric"></a>

### กำหนดตัววัดที่ตรวจซ้ำได้

เริ่มเมื่อ ตกลงหน่วยตรวจ แหล่งข้อมูล และคำถามที่ owner จะใช้ตัววัดตอบ

| ขั้นและบทบาท | วิธีทำในโครงการนี้ | ผลที่ต้องส่งให้ผู้ตรวจ |
|---|---|---|
| `book-dev:analytics:define-metric@product-manager` | ระบุว่าผล [ROLE-METRIC-01](#role-metric-01) จะช่วยตัดสินเรื่องใดจาก หนึ่ง telemetry event ต่อ producer และ policy version ให้ Observability library owner กับผู้ดูแล sink รับ scope และจดวันที่จะเริ่มเก็บ baseline | decision-ready metric brief |
| `book-dev:analytics:define-metric@business-analyst` | นิยามหนึ่งหน่วยที่จะนับ เกณฑ์ผ่าน และผลที่ยังไม่ทราบตามตาราง [ROLE-METRIC-01](#role-metric-01) พร้อมเหตุผลของข้อยกเว้น | metric requirement และ acceptance definition |
| `book-dev:analytics:define-metric@data-analyst-bi` | ทำแบบผลแยกตัวนับ ตัวหาร ผลที่เข้าเกณฑ์แต่ยังขาด และผลอยู่นอก scope ระบุช่วงเทียบกับ revision ก่อนเริ่มนับ | metric specification และ example query |
| `book-dev:analytics:define-metric@data-engineer` | ตรึง redaction fixture, retention decision และ topology ของ library consumer และ revision ของ `scripts/telemetry_policy.py` ให้ย้อนตรวจชุด input กับวิธีคำนวณได้ | source-field mapping |
| `book-dev:analytics:define-metric@qa-test-engineer` | ทวน `tests/test_telemetry_policy.py` กับตัวอย่าง expected ที่ผ่านและผิดเพื่อยืนยันว่าตัวนับตอบเกณฑ์ที่นิยาม | metric acceptance cases |
| `book-dev:analytics:define-metric@security-privacy-engineer` | ตรวจ granularity ของตัวนับและผู้รับตาม เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier เก็บตัวระบุเท่าที่ใช้ยืนยัน | data minimisation note |
| `book-dev:analytics:define-metric@project-delivery-manager` | จด owner ของนิยาม รอบทบทวน และสิ่งที่ยังขาดสำหรับ baseline และเป้าหมายที่เจ้าของจะรับ | measurement delivery plan |

<a id="analytics-collect"></a>

### รวบรวมผลตามรอบและแหล่งที่มา

เริ่มเมื่อ มี fixture หรือ run ที่ได้รับสิทธิ์และทราบ revision

| ขั้นและบทบาท | วิธีทำในโครงการนี้ | ผลที่ต้องส่งให้ผู้ตรวจ |
|---|---|---|
| `book-dev:analytics:collect@product-manager` | ระบุว่ารอบเก็บผลของ [ROLE-METRIC-01](#role-metric-01) ใช้ตัดสินอะไรและช่วงไหนตามขอบเขต หนึ่ง telemetry event ต่อ producer และ policy version ก่อนส่งให้ผู้รวบรวม | product source acceptance note |
| `book-dev:analytics:collect@business-analyst` | บันทึกแหล่งและเงื่อนไขของ redaction fixture, retention decision และ topology ของ library consumer พร้อมเหตุของ record ที่แยกไว้ตาม library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ | source-to-requirement mapping |
| `book-dev:analytics:collect@data-analyst-bi` | รวมตัวนับและตัวหารในรอบเดียวกัน แยกผ่าน ผิด ไม่ทราบ และอยู่นอก scope แล้วจดเงื่อนไขที่จะเทียบข้ามรอบ | coverage note และ source snapshot reference |
| `book-dev:analytics:collect@data-engineer` | ใช้ artifact ที่อนุญาตจาก `scripts/telemetry_policy.py` ตรึง revision, source scope และ run reference ของผลที่เรียกทวนได้ | versioned snapshot และ manifest |
| `book-dev:analytics:collect@qa-test-engineer` | สุ่มกระทบผลจาก `tests/test_telemetry_policy.py` กับตัวนับและข้อยกเว้นก่อนให้ใช้รายงานรวม | collection fixture check |
| `book-dev:analytics:collect@security-privacy-engineer` | ทวนผลที่รวบรวมตาม เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier ตัดค่าที่ระบุตัวตนหรือเกินสิทธิ์ก่อนส่ง | access/privacy disposition |
| `book-dev:analytics:collect@project-delivery-manager` | เก็บรายการ source ที่พร้อม ตรวจไม่ได้ และเจ้าของข้อขาด พร้อมกำหนดเวลาทบทวนผล | dependency/status record |

<a id="knowledge-capture"></a>

### เก็บวิธีทำและสิ่งที่เรียนรู้

เริ่มเมื่อ พบหลักฐานใหม่ เปลี่ยนข้อกำหนด หรือส่งงานจากรอบตรวจ

| ขั้นและบทบาท | วิธีทำในโครงการนี้ | ผลที่ต้องส่งให้ผู้ตรวจ |
|---|---|---|
| `book-dev:knowledge:capture@product-manager` | เก็บคำถามจากงาน หนึ่ง telemetry event ต่อ producer และ policy version กับผลที่ใช้ซ้ำได้ และระบุเรื่องที่ Observability library owner กับผู้ดูแล sink ยังไม่ตัดสิน | knowledge intent brief |
| `book-dev:knowledge:capture@business-analyst` | ผูก requirement, revision และข้อยกเว้น library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ กับหลักฐานที่ตรวจได้ พร้อมคนที่ต้องทวน | provenance note และ fact/assumption log |
| `book-dev:knowledge:capture@knowledge-manager` | ลง source owner, revision, audience และสถานะของหลักฐานใน repo เจ้าของ เชื่อมไป `scripts/telemetry_policy.py` และผลตรวจที่เปิดให้ใช้ได้ | registered source note |
| `book-dev:knowledge:capture@technical-writer` | บันทึกวิธีทำใน telemetry policy library และ fixture export พร้อม input ผลปกติ ผลที่ต้องแก้ และชื่อผู้รับช่วงเมื่อผิด | source-aware notes |
| `book-dev:knowledge:capture@security-privacy-engineer` | ทวนข้อมูลที่จะเก็บตาม เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier ปิดพาธและ payload ที่ผู้รับไม่มีสิทธิ์ก่อนส่ง | source permission disposition |
| `book-dev:knowledge:capture@qa-test-engineer` | ตรวจว่าหลักฐานหรือกรณีตัวอย่างอยู่ใน revision เดียวกับ `tests/test_telemetry_policy.py` และทำตามคำอธิบายแล้วแยกผลผ่าน ข้าม และรอได้ | source reference test |

<a id="knowledge-classify"></a>

### จัดหมวดหลักฐานตามวัตถุประสงค์และสิทธิ์

เริ่มเมื่อ รู้ผู้ถือ artifact กับ audience ที่ได้รับอนุญาต

| ขั้นและบทบาท | วิธีทำในโครงการนี้ | ผลที่ต้องส่งให้ผู้ตรวจ |
|---|---|---|
| `book-dev:knowledge:classify@product-manager` | จำแนกผลของ หนึ่ง telemetry event ต่อ producer และ policy version ว่าใช้สำหรับ discovery, fixture, demo หรือรอรับจริง พร้อมบันทึกเจตนาที่จะอ้างผล | audience metadata |
| `book-dev:knowledge:classify@business-analyst` | แยกข้อกำหนด เอกสารอ้างอิง ผลรัน และมติของ Observability library owner กับผู้ดูแล sink แล้วโยงข้อที่ค้างจาก library ถูกตีความว่ามี hosted collector หรือ producer ส่ง attrs/retention ที่ยังไม่รับ | process-linked metadata |
| `book-dev:knowledge:classify@knowledge-manager` | เก็บ artifact reference, revision, audience และสถานะทบทวนในดัชนีเจ้าของเพื่อให้เปิดถูกฉบับ | searchable classified record |
| `book-dev:knowledge:classify@technical-writer` | จัดหัวข้อ README และคู่มือ telemetry policy library และ fixture export ให้ผู้อ่านตามจากคำถามไปถึงผลที่พิสูจน์ได้และข้อยกเว้น | controlled document metadata |
| `book-dev:knowledge:classify@security-privacy-engineer` | ตัดสินขอบเขตผู้รับ artifact ตาม เก็บชื่อกฎและจำนวนกรณี งด raw logs และ subject identifier และบันทึกเหตุที่เก็บฉบับเต็มไว้ในพื้นที่จำกัด | security metadata record |
| `book-dev:knowledge:classify@qa-test-engineer` | สุ่มทวนว่าเอกสารอ้าง `tests/test_telemetry_policy.py` และ revision ที่ตรวจได้จริง แยกรายการที่ยังไม่มี proof หรือ owner | metadata validation result |

### ข้อมูลที่ต้องเก็บเมื่อส่งต่อ

เก็บ revision, source scope, input ที่เผยได้, วิธีนับ, expected/observed, ข้อที่ไม่ตรวจหรือที่รอ และผู้รับผิดชอบ ถ้าเปลี่ยนเงื่อนไขหรือใช้ผลเพื่อตัดสินงานจริง ให้แนบมติของเจ้าของพร้อมหลักฐานของรุ่นเป้าหมาย
