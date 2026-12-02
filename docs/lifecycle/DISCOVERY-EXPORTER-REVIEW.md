# ตรวจ discovery และ exporter ก่อนส่งมอบ

ผู้ดูแล observability และผู้รับมอบใช้ขั้นนี้ทวน namespace, scrape target, trace และการเก็บข้อมูลของรุ่นที่ตกลง [คู่มือบทบาท](./APPLICATION-ROLE-ACTIONS.md)

| ผู้ทำ | ทำและเก็บหลักฐาน | เมื่อควรพัก |
|---|---|---|
| ผู้ดูแล namespace | ระบุ revision, context และ ServiceAccount ที่ Prometheus ใช้ เทียบ Role และ RoleBinding กับ namespace ใน config ใช้การตรวจสิทธิ์แบบอ่านที่เจ้าของ cluster อนุญาตเพื่อยืนยัน `get/list/watch` ของ pod, service และ EndpointSlice | หาก identity หรือ namespace ต่างจากที่อนุมัติ ให้ตรวจ config และ binding ก่อนทวนซ้ำ |
| ผู้ดูแล Prometheus | รัน `promtool check config <approved-config>` ตรวจ target ใน job `shared-infra` เทียบ label ของ service และชื่อพอร์ต `http` แล้วบันทึก `up` และ error category | ถ้า target หายให้ตรวจ selector กับ discovery ถ้า target อยู่แต่ขึ้น 401 ให้ตรวจ credential mount กับเจ้าของก่อนลองใหม่ |
| ผู้ดูแล exporter | ส่ง request สังเคราะห์หนึ่งครั้งผ่าน route ที่ได้รับอนุญาต ตรวจ metric และ trace ว่าใช้ route template และป้ายกำกับที่อนุมัติ | พักเมื่อพบ raw route, query value หรือฟิลด์เกินขอบเขตในผลที่ส่งออก |
| ผู้ดูแลข้อมูลและผู้รับมอบ | เทียบค่า retention ที่มีผลจริงกับเกณฑ์ของแต่ละสัญญาณ เก็บ revision, UTC, วิธีตรวจ และผลที่เห็นหลังเปลี่ยนรุ่น | หาก store หรือการหมดอายุยังขาดหลักฐาน ให้เก็บสถานะรอกับชื่อผู้ตรวจของแต่ละ store |

ขอบเขตของ job และ policy อยู่ใน [scrape config](../../config/prometheus.yaml), [RBAC](../../config/discovery-rbac.yaml) และ [retention gate](../gates/BOO-160-telemetry-redaction-retention.md)

## สิ่งที่ทวนในเครื่องแล้ว

- Prometheus 2.51.0 โหลด scrape config และกฎ 3 ข้อ รัน discovery กับ Kubernetes API จำลอง เลือก target ที่ label และพอร์ตตรงจากสามกรณี พร้อมยืนยันชื่อ instance จาก pod
- ส่ง request สังเคราะห์ผ่าน instrumentation ของ repo ผ่าน HTTP ตรวจว่า `/metrics` คืน 401 เมื่อขาด bearer จากนั้น query Prometheus และตรวจ trace ที่รับผ่าน OTLP loopback ทั้งสองใช้ route template และละค่าจาก URL จริง
- สลับ bearer ในไฟล์จำลองให้ผิดแล้ว target เปลี่ยนเป็น down พร้อม 401 เมื่อคืนค่าเดิม scrape กู้กลับมาได้ ตรวจ flags ของ Prometheus ในเครื่องว่าตั้ง retention ของ metrics ไว้ 30 วัน

ผลนี้ทวน config และการส่งสัญญาณระหว่าง process ในเครื่อง ขั้นรับมอบ target ยังต้องยืนยันสิทธิ์ cluster, collector, การเก็บรักษาจริง และช่วงเวลาลบของแต่ละ store ใช้ smoke สังเคราะห์เพื่อทวนเส้นทางและเก็บเฉพาะสถานะที่ส่งต่อได้
