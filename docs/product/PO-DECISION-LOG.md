# PulseWatch: Product Owner Decision Log

เอกสารนี้บันทึกการตัดสินใจที่ Product Owner อนุมัติแล้ว ระหว่าง PRD v0.7 กับ PRD ฉบับถัดไป

- ข้อความ Decision ที่อนุมัติแล้ว รวมถึง Decision ทั้ง 14 ข้อของ HA-01 ห้ามแก้ไข หากเปลี่ยนการตัดสินใจ ให้เพิ่มบันทึกใหม่ที่อ้างถึงของเดิม
- Impact Analysis และ Acceptance Criteria แก้ไขได้เมื่อ Product Owner อนุมัติอย่างชัดเจนเท่านั้น
- ข้อความที่ถูกแทนที่ต้องเก็บไว้ในประวัติการแก้ไข
- การแก้ไขแต่ละครั้งต้องบันทึกวันที่ รายการเปลี่ยนแปลง และส่วนที่ได้รับผลกระทบ
- PRD v0.7 ยังเป็น draft และยังไม่ถูกแก้ตามบันทึกในเอกสารนี้

| Decision | เรื่อง | Open Question | สถานะ | วันที่ |
|---|---|---|---|---|
| HA-01 | ลบ monitor ขณะ incident เปิดอยู่ | OQ-21 | `APPROVED` | 2026-12-24 |
| HA-02 | แก้ URL ของ monitor ขณะ incident เปิดอยู่ | OQ-22 | `APPROVED` | 2026-12-24 |
| HA-05 | ยกเลิก Downtime email ที่ค้างเมื่อ incident recover จริง | ไม่มี OQ (ตอบ N-01) | `APPROVED` | 2026-12-24 |

---

## HA-01: ลบ monitor ขณะ incident เปิดอยู่

| | |
|---|---|
| **สถานะ** | `APPROVED` |
| **วันที่อนุมัติ** | 2026-12-24 |
| **ผู้อนุมัติ** | Product Owner |
| **Finding** | HA-01 ใน `PRD-HISTORICAL-AUDIT-v0.3-v0.7.md` |
| **Open Question** | OQ-21 ได้รับคำตอบจาก Product Owner แล้ว แต่ PRD v0.7 ยังไม่ถูกแก้ไข จึงยังแสดง OQ-21 เป็น Open |
| **ทางเลือกที่เลือก** | A (ลบได้และปิด incident) และ A2 (ส่ง notification ที่ค้างต่อ) |

### Decision ที่อนุมัติ

**การลบและปิด incident**

1. ผู้ใช้ลบ monitor ได้แม้มี incident ที่เป็น Open หรือ Acknowledged รวมถึงขณะ monitor ถูก pause
2. ก่อนลบ ต้องเตือนว่ามี incident ที่ยังไม่ Resolved และการลบจะปิด incident โดยไม่ยืนยันว่า target กลับมาปกติ
3. Incident ปิดด้วยเหตุผล `MONITOR_DELETED` และเวลาปิดคือเวลาที่ลบ monitor สำเร็จ หากลบไม่สำเร็จ incident ต้องไม่ถูกปิด
4. การปิดนี้ไม่นับเป็น recovery และไม่ส่ง Recovery email จากการปิดนี้
5. ใช้สถานะ Resolved เดิมพร้อมเหตุผล `MONITOR_DELETED` และแสดงว่า "ปิดเพราะลบ monitor" ไม่ใช่ "กลับมาปกติ"

**สถานะเปลี่ยนระหว่างยืนยันลบ**

6. หาก incident เพิ่งเปิดหลังแสดงหน้ายืนยัน ให้เตือนใหม่และขอยืนยันอีกครั้งก่อนลบ
7. หาก incident resolve ไปก่อนแล้ว ให้คงผล recovery เดิม และไม่เปลี่ยนเหตุผลเป็น `MONITOR_DELETED`

**Notification**

8. Notification event ที่เกิดก่อนลบต้องดำเนินการต่อจนจบ รวมถึง Recovery email จาก recovery จริงที่เกิดก่อนลบ Email จึงอาจมาถึงผู้ใช้หลังลบสำเร็จได้
9. การจัดการผลการส่ง Notification:
   - หากส่งสำเร็จแล้ว ห้ามส่งซ้ำ
   - หากส่งไม่สำเร็จและทราบผลแน่นอน ให้ใช้กฎ Retry เดียวกับ Notification อื่นตาม OQ-32 ซึ่งยังไม่ปิด
   - หากไม่ทราบผลการส่ง ให้ไม่ Retry ตาม C-45
   - Notification Event ที่เกิดก่อนลบ Monitor ยังคงอยู่และต้องดำเนินการตามกฎข้างต้น แม้ Monitor ถูกลบไปแล้ว
10. Downtime email ที่พักไว้เพราะ pause ให้ส่งหลังลบ monitor สำเร็จ โดยถือว่าการลบทำให้ช่วง pause สิ้นสุด
11. ใช้ Notification Snapshot ที่ไม่มี secret และไม่เก็บ monitor configuration หรือ credential ไว้เพื่อส่ง email
12. ผลตรวจที่มาถึงหลังลบต้องไม่เปิด incident หรือสร้าง email ใหม่
13. การขอลบบัญชีหยุดการส่ง notification ทั้งหมดทันทีตาม C-46 รวมถึง event ที่ค้างจาก monitor ที่ลบไปก่อน

**Retention**

14. เก็บ Incident History และ Check History ตามนโยบายเดียวกับ monitor และ incident อื่น โดยใช้เวลาปิดเป็นเวลาสิ้นสุดของ incident ส่วนจุดเริ่มนับ 365 วันยังขึ้นกับ OQ-19

### เหตุผล

**เหตุผลที่ Product Owner ให้ไว้ (การส่ง notification ต่อ)**

- การลบ monitor ไม่ควรทำให้ notification event ที่เกิดขึ้นและได้รับการยืนยันแล้วสูญหาย
- ต้องการให้ C-05 และ NFR-05 ยังคงมีผล
- ผู้ใช้ควรได้รับหลักฐานว่าเกิด incident แม้ monitor จะถูกลบไปแล้ว

**เหตุผลประกอบจากการวิเคราะห์ (การปิด incident)**

- หลังลบ monitor จะไม่มีการตรวจอีก incident จึงไม่มีทางครบเงื่อนไข C-18
- ผู้ใช้ต้องลบ monitor ของระบบที่เลิกใช้แล้วได้
- เหตุผล `MONITOR_DELETED` ทำให้ประวัติไม่อ้างว่าระบบกลับมาปกติ

### ทางเลือกที่พิจารณา

| ทางเลือก | ผล | ข้อแลกเปลี่ยนหลัก |
|---|---|---|
| A: ลบได้ และปิด incident | **เลือก** | ไม่มี incident ค้าง แต่ไม่รู้ว่า target กลับมาปกติเมื่อใด |
| B: ลบได้ แต่ incident ยัง Open | ไม่เลือก | Incident ค้างถาวรและไม่ถูกลบตาม retention (BR-25) |
| C: ห้ามลบจนกว่าจะ Resolved | ไม่เลือก | ลบ monitor ของระบบที่เลิกใช้แล้วไม่ได้ และเพิ่มเงื่อนไขให้ C-22 |
| A1: ยกเลิก Downtime email ที่ค้าง | ไม่เลือก | ไม่มี email หลังลบ แต่ incident อาจไม่เคยถูกแจ้ง และเป็นข้อยกเว้นของ C-05 |
| A2: ส่ง notification ที่ค้างต่อ | **เลือก** | รักษา event ไว้ แต่ผู้ใช้อาจได้รับ email หลังลบ |

### ผลกระทบ

**Confirmed Decisions:** ไม่มีข้อใดถูกเปลี่ยน

| ID | ผล |
|---|---|
| C-05 | ยังมีผล notification event ไม่ถูกยกเลิกเพราะลบ monitor |
| C-18 | ยังเป็นกฎการยืนยัน recovery ส่วน `MONITOR_DELETED` เป็นการปิดโดยไม่ยืนยัน recovery |
| C-22 | ยังลบ configuration และ credential ถาวร และเก็บประวัติไว้ |
| C-30 | ยังหยุด notification ระหว่าง pause และถือว่าการลบทำให้ช่วง pause สิ้นสุด |
| C-32, C-33 | ระยะเก็บ 90 และ 365 วันไม่เปลี่ยน |
| C-45 | ยังไม่ส่งซ้ำ ผู้ใช้จึงอาจไม่ได้รับ email เมื่อไม่ทราบผลการส่ง (HA-04) |
| C-46 | มีผลเหนือข้อ 8 ถึง 10 เมื่อขอลบบัญชี |

**สิ่งที่ต้องปรับใน PRD ฉบับถัดไป**

| ID | สิ่งที่ต้องปรับ |
|---|---|
| BR-02 | เพิ่มข้อยกเว้นของคำว่า "เท่านั้น" สำหรับการปิดด้วย `MONITOR_DELETED` |
| BR-23 | เพิ่มกรณีลบ monitor ขณะ pause ตามข้อ 10 |
| BR-28 | แทน [O] ด้วยกฎในบันทึกนี้ |
| OQ-21 | ย้ายไปรายการที่ปิดแล้ว โดยอ้างบันทึกนี้ |
| AC-G | เพิ่ม Acceptance Criteria ด้านล่าง ยกเว้น HA-01-AC-15 ซึ่งอยู่ใน AC-J, ให้ข้อ 7 ครอบคลุม incident ที่ปิดด้วย `MONITOR_DELETED`, ลบข้อความที่ระบุว่ากรณีนี้ยังไม่มี Acceptance Criteria และทำให้ข้อ 3 ชัดว่า "ไม่มี email" หมายถึง email จากผลตรวจที่มาช้า ไม่ใช่ notification event ที่เกิดก่อนลบ |
| AC-J | เพิ่ม HA-01-AC-15 ในกลุ่มการลบบัญชี |
| §7.1 ลบ monitor | แทนข้อ 2 ที่อ้าง OQ-21 ด้วยกฎในบันทึกนี้ |
| §7.2 Incident | ระบุว่า Resolved มีเหตุผลการปิด และ `MONITOR_DELETED` ไม่ใช่ recovery |
| §7.4 Notification event | ระบุว่าการปิดด้วย `MONITOR_DELETED` ไม่สร้าง Recovery notification event ใหม่ (ดูตารางด้านล่าง) |
| FR-04 | เพิ่มคำเตือนเมื่อมี incident ที่ยังไม่ Resolved |
| §11 traceability และ §12 Edge Cases | แทนส่วนที่รอ OQ-21 ด้วย Acceptance Criteria และกฎในบันทึกนี้ |
| BR-25 | ระบุว่าข้อ 14 ยืนยัน retention เฉพาะกรณีของ HA-01 คือลบ monitor ขณะมี incident ที่ยังไม่ Resolved ส่วน monitor ที่ลบในกรณีอื่นยังเป็น [R] และขึ้นกับ HA-14 |
| NFR-02 | ระบุว่าการปิดด้วย `MONITOR_DELETED` ไม่ถือเป็น incident ที่ resolve จาก recovery จริง จึงไม่ต้องเริ่มส่ง Recovery email |
| §14 ความพร้อม | ปรับการอ้าง OQ-21 เมื่อทำ PRD ฉบับถัดไป เพราะมีคำตอบในบันทึกนี้แล้ว แต่ใน PRD v0.7 OQ-21 ยังเป็น Open จนกว่าจะปรับ PRD อย่างเป็นทางการ |

**แยก event ใหม่ออกจาก event เดิม**

PRD §7.4 นิยาม notification event ว่าเป็นการเปิดหรือ resolve incident และข้อ 5 ใช้สถานะ Resolved เดิม จึงต้องแยกสองเรื่องนี้ให้ชัด

| เรื่อง | กฎ | Decision |
|---|---|---|
| การปิดด้วย `MONITOR_DELETED` | ไม่สร้าง Recovery notification event ใหม่ | 4 |
| Event ที่เกิดก่อนลบ ทั้ง Downtime และ Recovery จาก recovery จริง | ไม่ถูกยกเลิกเพราะการลบ และดำเนินการต่อตามกฎผลการส่ง | 8, 9 |

ตารางนี้ไม่ได้ตอบ **N-01** (Downtime email ที่ยังไม่ได้ส่งเมื่อ incident recover จริงก่อนลบ) ซึ่งได้คำตอบแล้วในบันทึก HA-05 และ **N-05** (Recovery email ที่ค้างอยู่ตอน pause) ซึ่งยังรอ Product Owner ตัดสินใจ

NFR-05 ไม่ต้องเปลี่ยน แต่ข้อนี้กล่าวถึงกรณี worker หยุดเท่านั้น การรักษา event หลังลบ monitor จึงเป็นกฎใหม่จากบันทึกนี้

### Acceptance Criteria ที่ต้องเพิ่มใน PRD ฉบับถัดไป

**ผลการส่ง 3 แบบ** ใช้ความหมายตาม PRD §7.4 ซึ่งยังเป็น [R]

| ผล | ความหมาย | สิ่งที่ระบบทำ | AC |
|---|---|---|---|
| Successful Delivery ("ส่งสำเร็จ") | ผู้ให้บริการ email รับ email แล้ว **ไม่ได้ยืนยันว่าถึง inbox ของผู้รับ** | ไม่ส่งซ้ำ | HA-01-AC-11 |
| Known Failure | ทราบแน่ว่าผู้ให้บริการไม่ได้รับ email | ใช้กฎ retry เดียวกับ notification อื่น (OQ-32) | HA-01-AC-10 |
| Unknown Outcome | ส่งคำขอแล้วแต่ไม่ทราบว่าผู้ให้บริการรับหรือไม่ | ไม่ retry | HA-01-AC-18 |

การส่ง email ในทุกข้อเป็นไปตามการตั้งค่า Downtime และ Recovery ใน C-20 ส่วนการใช้ค่าขณะใดยังไม่ได้ตัดสินใจ (N-02)

ร่างนี้แปลงจาก Decision ข้างต้น ถ้อยคำและเลขข้อสุดท้ายให้ตรวจเมื่อทำ PRD ฉบับถัดไป

| รหัสร่าง | Acceptance Criteria | Decision และแหล่งเดิม |
|---|---|---|
| HA-01-AC-01 | Given monitor มี incident ที่เป็น Open หรือ Acknowledged, When ผู้ใช้สั่งลบ, Then เห็นคำเตือนว่ามี incident ที่ยังไม่ Resolved และการลบจะปิด incident โดยไม่ยืนยันว่า target กลับมาปกติ ก่อนยืนยัน | 1, 2 |
| HA-01-AC-02 | Given ผู้ใช้ยืนยันแล้ว, When ลบสำเร็จ, Then incident เป็น Resolved ด้วยเหตุผล `MONITOR_DELETED` และเวลาปิดตรงกับเวลาที่ลบสำเร็จ | 1, 3, 5 |
| HA-01-AC-03 | Given monitor ถูก pause และมี incident ที่ยังไม่ Resolved, When ลบสำเร็จ, Then ได้ผลเหมือน HA-01-AC-02 | 1, 3, 5 |
| HA-01-AC-04 | Given มี incident ที่ยังไม่ Resolved, When การลบล้มเหลว, Then incident ไม่ถูกปิด และหากมี Downtime email ที่พักไว้เพราะ pause, email นั้นยังถูกพักไว้ตามเดิมและไม่ถูกส่งเพราะการลบที่ล้มเหลว | 3, 10 |
| HA-01-AC-05 | Given Recovery email เปิดอยู่, When incident ปิดด้วย `MONITOR_DELETED`, Then ไม่มี Recovery notification event ใหม่จากการปิดนี้, ไม่มี Recovery email จากการปิดนี้ และเหตุผลการปิดเป็น `MONITOR_DELETED` | 3, 4 |
| HA-01-AC-06 | Given incident ปิดด้วย `MONITOR_DELETED`, When แสดง incident นั้น, Then แสดงว่า "ปิดเพราะลบ monitor" ไม่ใช่ "กลับมาปกติ" | 5 |
| HA-01-AC-07 | Given หน้ายืนยันแสดงอยู่ โดยตอนแรกไม่มี incident หรือมี incident เดิมที่ resolve ไปแล้วระหว่างนั้น, When incident ใหม่เปิดก่อนลบสำเร็จ, Then ยังไม่ลบ แสดงคำเตือนอีกครั้ง และขอยืนยันใหม่ | 6 |
| HA-01-AC-08 | Given หน้ายืนยันแสดงขณะมี incident, When incident resolve ตาม C-18 ก่อนลบสำเร็จ, Then คงผล recovery เดิม และเหตุผลไม่เป็น `MONITOR_DELETED` | 7 |
| HA-01-AC-09 | **(Downtime)** Given Downtime email เปิดใช้งาน, incident ยังไม่ Resolved และ Downtime email ยังไม่ได้ส่ง, When ลบ monitor สำเร็จ, Then ระบบดำเนินการส่ง Downtime email ต่อ และไม่สร้าง Recovery notification event ใหม่ | 4, 8, 9 |
| HA-01-AC-10 | **(Known Failure)** Given attempt เป็น known failure, When monitor ถูกลบแล้ว, Then ใช้กฎ retry เดียวกับ notification อื่น (จำนวนขึ้นกับ OQ-32) | 9 |
| HA-01-AC-11 | **(Successful Delivery)** Given ผู้ให้บริการรับ email แล้ว ไม่ว่าก่อนหรือหลังลบ monitor, When ระบบประมวลผล event อีกครั้ง, Then ไม่ส่งซ้ำ และบันทึกว่าผู้ให้บริการรับแล้ว โดยไม่อ้างว่าถึง inbox | 9, แหล่งเดิมของการบันทึกผล: [R] BR-42, FR-12 |
| HA-01-AC-12 | Given Downtime email ถูกพักไว้เพราะ pause, When ลบ monitor สำเร็จ, Then ระบบดำเนินการส่ง email นั้น | 10 |
| HA-01-AC-13 | Given monitor มี credential, URL มีค่าใน query string และ error message มี secret, When ส่ง Downtime email หลังลบ, Then email มี URL ที่ปิดบังค่าแล้ว, error message ที่กรองแล้ว และจำนวนครั้งที่ตรวจพบ โดยไม่ใช้ configuration หรือ credential และไม่พบ secret ใน snapshot หรือ email | 11, แหล่งเดิมของการปิดบัง URL: [R] BR-31, CF-22 |
| HA-01-AC-14 | Given มี check หรือ recheck ค้างขณะลบ, When ผลมาถึงหลังลบ, Then ไม่มี incident หรือ email ใหม่จากผลนั้น (ขยาย AC-G ข้อ 3) | 12 |
| HA-01-AC-15 | Given มี notification event ค้าง ทั้งจาก monitor ที่ยังอยู่และที่ลบไปก่อน รวมถึงที่รอ retry, When ผู้ใช้ขอลบบัญชี, Then ระบบไม่เริ่มส่งหรือ retry event ใดอีก | 13 |
| HA-01-AC-16 | Given incident ปิดด้วย `MONITOR_DELETED`, When ระบบใช้ retention, Then ใช้นโยบายเดียวกับ incident อื่น และใช้เวลาปิดเป็นเวลาสิ้นสุด (จุดเริ่มนับขึ้นกับ OQ-19) | 14 |
| HA-01-AC-17 | Given monitor ถูกลบพร้อม incident ที่ยังไม่ Resolved, When ระบบใช้ retention, Then Check History ใช้นโยบายเดียวกับ monitor อื่น | 14 |
| HA-01-AC-18 | **(Unknown Outcome)** Given ส่งคำขอแล้วแต่ไม่ทราบผล ไม่ว่าก่อนหรือหลังลบ monitor, When ระบบประมวลผล event อีกครั้ง, Then ไม่ retry และบันทึกว่าไม่ทราบผล ไม่ใช่ส่งสำเร็จหรือล้มเหลว | 9, แหล่งเดิมของการบันทึกผล: [R] BR-42, FR-12 |
| HA-01-AC-19 | **(Recovery)** Given monitor ไม่ได้ถูก pause, Recovery email เปิดใช้งาน, incident resolve ตาม C-18 ก่อนลบ และ Recovery email ยังไม่ได้ส่ง, When ลบ monitor สำเร็จ, Then ระบบดำเนินการส่ง Recovery email นั้นต่อ | 8, 9 |
| HA-01-AC-20 | **(Recovery)** Given monitor ไม่ได้ถูก pause, Recovery email เปิดใช้งาน, monitor มี credential, URL มีค่าใน query string และ Recovery notification event เกิดจาก recovery จริงก่อนลบ, When ระบบประมวลผล email นั้นหลังลบสำเร็จ, Then ไม่ใช้ configuration หรือ credential ของ monitor, ไม่พบ secret จาก credential หรือค่าใน query string ใน snapshot หรือ email และไม่มี Recovery notification event ใหม่จากการลบ | 4, 8, 11, แหล่งเดิมของการปิดบัง URL: [R] CF-22 |

**หมายเหตุ**

- **HA-01-AC-15:** email ที่ส่งออกไปแล้วก่อนขอลบบัญชีเรียกคืนไม่ได้ และอาจมาถึงภายหลัง
- **แหล่งเดิมที่เป็น [R]:** ระบุไว้เพื่อ traceability เท่านั้น บันทึกนี้ไม่ได้ทำให้ requirement เหล่านั้นเป็น Decision ที่อนุมัติ
- **HA-01-AC-07:** ใช้เฉพาะเมื่อมี incident ใหม่เปิด ส่วนกรณีที่ incident เดิม resolve โดยไม่มี incident ใหม่ยังขึ้นกับ N-04

**ข้อจำกัดในการทดสอบ**

Acceptance Criteria เหล่านี้ยังทดสอบได้ไม่ครบ เพราะเรื่องที่เกี่ยวข้องยังไม่มีคำตอบ

| Acceptance Criteria | รอ | ส่วนที่ยังทดสอบไม่ได้ |
|---|---|---|
| HA-01-AC-08 | N-04 | การลบดำเนินต่อเลยหรือต้องยืนยันใหม่ |
| HA-01-AC-09, HA-01-AC-12, HA-01-AC-19, HA-01-AC-20 | OQ-14 (รวม N-02) | การตั้งค่า email ที่นำมาใช้หลังลบ หากการตั้งค่าอยู่ระดับ monitor |
| HA-01-AC-10 | OQ-32 | จำนวนหรือระยะเวลา retry |
| HA-01-AC-16 | OQ-19 | จุดเริ่มนับ 365 วัน |

### เรื่องที่ยังเปิดอยู่

| ID | เรื่อง | สถานะ |
|---|---|---|
| OQ-19 | 365 วันของ incident นับจากเวลาเปิดหรือเวลา resolve | เปิด |
| OQ-32 | จำนวน retry และ email ที่พักไว้หลัง resume | เปิด |
| OQ-18 | การดูประวัติของ monitor ที่ลบแล้ว | เปิด |
| HA-04 | Email อาจหายเมื่อไม่ทราบผลการส่ง | เปิด |
| HA-14 | Retention ของ monitor ที่ลบแล้ว | เปิด |
| HA-05 | Downtime email เมื่อ recover ก่อนส่งสำเร็จ | **ได้คำตอบแล้ว** (2026-12-24) ดูบันทึก HA-05 |
| OQ-14 | ระดับและค่าเริ่มต้นของการตั้งค่า email | เปิด |

### ประเด็นที่รอ Product Owner ตัดสินใจ

พบจากการตรวจบันทึกนี้ N-01 และ N-03 ได้คำตอบแล้ว ส่วน N-02, N-04 และ N-05 ยังไม่มีคำตอบ และ Acceptance Criteria ข้างต้นไม่ได้ตอบแทน

| รหัส | ประเด็น | เกี่ยวข้องกับ | สถานะ |
|---|---|---|---|
| N-01 | Incident recover จริงก่อนลบ แต่ Downtime email ยังไม่ได้ส่ง: ข้อ 8 ให้ดำเนินการต่อทุก event แต่ Edge Case [R] ใน PRD §12 ไม่ส่ง Downtime email ที่ล้าสมัย | HA-05 | **ได้คำตอบแล้ว** (2026-12-24) ดูบันทึก HA-05 |
| N-02 | หากการตั้งค่า email อยู่ระดับ monitor การตั้งค่าจะหายไปพร้อมการลบ ควรยึดค่าขณะเกิด event หรือไม่ | OQ-14 | รอตัดสินใจ |
| N-03 | ข้อ 14 ใช้เฉพาะกรณีลบขณะมี incident หรือใช้กับทุก monitor ที่ลบ | HA-14 | **ได้คำตอบแล้ว** (2026-12-24) |
| N-04 | หาก incident resolve ระหว่างยืนยันตามข้อ 7 การลบดำเนินต่อเลยหรือต้องยืนยันใหม่ | ข้อ 7, HA-01-AC-08 | รอตัดสินใจ |
| N-05 | Recovery email ที่ค้างอยู่ตอน pause ใช้ข้อ 8 หรือไม่ เพราะข้อ 10 กล่าวถึงเฉพาะ Downtime email | ข้อ 8, 10 | รอตัดสินใจ |

**คำตอบของ N-03 ที่ Product Owner อนุมัติ (2026-12-24)**

> Decision 14 applies only to deleting a Monitor while it has an Incident that is not yet Resolved (Open or Acknowledged), within the scope of HA-01. It does not establish the retention policy for Monitors deleted in other circumstances.

คำตอบนี้ระบุขอบเขตของข้อ 14 โดยไม่เปลี่ยนข้อความของข้อ 14 ส่วน HA-14, OQ-18 และ OQ-19 ยังเปิดอยู่

### ประวัติการแก้ไขบันทึก

| ครั้งที่ | วันที่ | รายการ | อนุมัติโดย |
|---|---|---|---|
| 1 | 2026-12-24 | สร้างบันทึก HA-01 | Product Owner |
| 2 | 2026-12-24 | แก้ Impact Analysis, Acceptance Criteria และเรื่องที่ยังเปิดอยู่ ตามผลตรวจ M-01 ถึง M-05 และ I-01 ถึง I-03 โดย Decision ทั้ง 14 ข้อไม่เปลี่ยน | Product Owner |
| 3 | 2026-12-24 | แก้กฎการดูแลเอกสาร, Impact Analysis, Acceptance Criteria และข้อจำกัดในการทดสอบ ตามผลตรวจ F-01 ถึง F-09 โดย Decision ทั้ง 14 ข้อไม่เปลี่ยน | Product Owner |
| 4 | 2026-12-24 | บันทึกคำตอบของ N-03 และเพิ่ม HA-01-AC-20 ในข้อจำกัดในการทดสอบ โดย Decision ทั้ง 14 ข้อและเนื้อหา Acceptance Criteria ทั้ง 20 ข้อไม่เปลี่ยน | Product Owner |

**รายละเอียดครั้งที่ 2**

| ผลตรวจ | การเปลี่ยนแปลง |
|---|---|
| M-01 | เพิ่มจุดที่ต้องปรับใน PRD 5 รายการ และแยก Recovery event ใหม่ออกจาก event ที่เกิดก่อนลบ |
| M-02 | เพิ่ม HA-05 และ OQ-14 ในเรื่องที่ยังเปิดอยู่ และบันทึก N-01 ถึง N-05 |
| M-03 | แก้ HA-01-AC-13 |
| M-04 | แก้ HA-01-AC-15 |
| M-05 | เพิ่ม HA-01-AC-17 |
| I-01 | เพิ่มตารางผลการส่ง 3 แบบ, ใส่ป้ายใน HA-01-AC-10, แก้ HA-01-AC-11 และเพิ่ม HA-01-AC-18 |
| I-02 | แก้ HA-01-AC-09, เพิ่ม HA-01-AC-19 และหมายเหตุเรื่อง C-20 |
| I-03 | แก้ HA-01-AC-07 |

**ข้อความเดิมของ Acceptance Criteria ที่ถูกแก้**

| รหัส | ข้อความในครั้งที่ 1 |
|---|---|
| HA-01-AC-07 | Given หน้ายืนยันแสดงขณะไม่มี incident, When incident เปิดก่อนผู้ใช้ยืนยัน, Then ยังไม่ลบ และแสดงคำเตือนให้ยืนยันอีกครั้ง |
| HA-01-AC-09 | Given Downtime email หรือ Recovery email จาก recovery จริงยังไม่ได้ส่งก่อนลบ, When ลบ monitor สำเร็จ, Then ระบบยังดำเนินการส่ง event นั้นต่อ |
| HA-01-AC-11 | Given email ส่งสำเร็จแล้วหรือไม่ทราบผล, When ลบ monitor, Then ไม่ส่งซ้ำ |
| HA-01-AC-13 | Given monitor มี credential และ URL มีค่าใน query string, When ส่ง email หลังลบ, Then ส่งได้โดยไม่ใช้ configuration หรือ credential และไม่พบ secret ใน snapshot หรือ email |
| HA-01-AC-15 | Given มี event ค้างจาก monitor ที่ลบไปก่อน, When ผู้ใช้ขอลบบัญชี, Then ระบบหยุดการส่ง event นั้นทันที |

**รายละเอียดครั้งที่ 3**

| ผลตรวจ | ส่วนที่แก้ | การเปลี่ยนแปลง |
|---|---|---|
| F-01 | Acceptance Criteria | เพิ่ม HA-01-AC-20 |
| F-02 | Impact Analysis, Acceptance Criteria | ระบุว่า N-01 และ N-05 ยังไม่ได้ตัดสินใจ และเพิ่มเงื่อนไข "monitor ไม่ได้ถูก pause" ใน HA-01-AC-19 |
| F-03 | Impact Analysis | เพิ่ม BR-25, NFR-02, AC-J และ §14 และแก้แถว AC-G |
| F-04 | Acceptance Criteria | แก้ HA-01-AC-05 ให้ทดสอบได้ และเพิ่มการอ้าง Decision 3 |
| F-05 | Acceptance Criteria | เพิ่มกรณีลบล้มเหลวใน HA-01-AC-04 และกรณี incident ใหม่ใน HA-01-AC-07 |
| F-06 | Acceptance Criteria | เพิ่มการอ้างใน HA-01-AC-03, 11, 13 และ 18 และเปลี่ยนชื่อคอลัมน์ "Decision" เป็น "Decision และแหล่งเดิม" |
| F-07 | Acceptance Criteria | ย้ายคำอธิบายใน HA-01-AC-15 ไปเป็นหมายเหตุ |
| F-08 | ข้อจำกัดในการทดสอบ | ระบุ Acceptance Criteria และเรื่องที่รอให้ครบ |
| F-09 | กฎต้นเอกสาร | แยกส่วนที่ห้ามแก้ออกจากส่วนที่แก้ได้เมื่อได้รับอนุมัติ |

**ข้อความเดิมที่ถูกแทนที่ในครั้งที่ 3**

| ตำแหน่ง | ข้อความในครั้งที่ 2 |
|---|---|
| กฎต้นเอกสาร | เพิ่มบันทึกใหม่ต่อท้ายเท่านั้น ห้ามเขียนทับบันทึกที่อนุมัติแล้ว หากเปลี่ยนการตัดสินใจ ให้เพิ่มบันทึกใหม่ที่อ้างถึงของเดิม |
| Impact Analysis: AC-G | เพิ่ม Acceptance Criteria ด้านล่าง และให้ข้อ 7 ครอบคลุม incident ที่ปิดด้วย `MONITOR_DELETED` |
| HA-01-AC-04 | Given มี incident ที่ยังไม่ Resolved, When การลบล้มเหลว, Then incident ไม่ถูกปิด |
| HA-01-AC-05 | Given Recovery email เปิดอยู่, When incident ปิดด้วย `MONITOR_DELETED`, Then ไม่มี Recovery email จากการปิดนี้ และไม่นับเป็น recovery |
| HA-01-AC-07 | Given หน้ายืนยันแสดงขณะไม่มี incident, When incident เปิดก่อนลบสำเร็จ, Then ยังไม่ลบ และแสดงคำเตือนให้ยืนยันอีกครั้ง |
| HA-01-AC-15 | Given มี notification event ค้าง ทั้งจาก monitor ที่ยังอยู่และที่ลบไปก่อน รวมถึงที่รอ retry, When ผู้ใช้ขอลบบัญชี, Then ระบบไม่เริ่มส่งหรือ retry event ใดอีก ส่วน email ที่ส่งออกไปแล้วเรียกคืนไม่ได้และอาจมาถึงภายหลัง |
| HA-01-AC-19 | **(Recovery)** Given Recovery email เปิดใช้งาน, incident resolve ตาม C-18 ก่อนลบ และ Recovery email ยังไม่ได้ส่ง, When ลบ monitor สำเร็จ, Then ระบบดำเนินการส่ง Recovery email นั้นต่อ |
| ข้อจำกัดในการทดสอบ | HA-01-AC-10 และ HA-01-AC-16 ยังทดสอบได้ไม่ครบจนกว่า OQ-32 และ OQ-19 จะได้คำตอบ |

**การอ้าง Decision ที่เปลี่ยนในครั้งที่ 3**

| รหัส | เดิม | ใหม่ |
|---|---|---|
| HA-01-AC-03 | 1 | 1, 3, 5 |
| HA-01-AC-04 | 3 | 3, 10 |
| HA-01-AC-05 | 4 | 3, 4 |
| HA-01-AC-11 | 9 | 9, แหล่งเดิมของการบันทึกผล: [R] BR-42, FR-12 |
| HA-01-AC-13 | 11 | 11, แหล่งเดิมของการปิดบัง URL: [R] BR-31, CF-22 |
| HA-01-AC-18 | 9 | 9, แหล่งเดิมของการบันทึกผล: [R] BR-42, FR-12 |

**รายละเอียดครั้งที่ 4**

| เรื่อง | ส่วนที่แก้ | การเปลี่ยนแปลง |
|---|---|---|
| N-03 | ประเด็นที่รอ Product Owner ตัดสินใจ | เปลี่ยนสถานะเป็นได้คำตอบแล้ว และบันทึกคำตอบที่อนุมัติ |
| HA-01-AC-20 | ข้อจำกัดในการทดสอบ | เพิ่มการขึ้นกับ OQ-14 (รวม N-02) เช่นเดียวกับ HA-01-AC-19 |

**ข้อความเดิมที่ถูกแทนที่ในครั้งที่ 4**

| ตำแหน่ง | ข้อความในครั้งที่ 3 |
|---|---|
| ประเด็นที่รอ Product Owner ตัดสินใจ: คำนำ | พบจากการตรวจบันทึกนี้ ทุกข้อยังไม่มีคำตอบ และ Acceptance Criteria ข้างต้นไม่ได้ตอบแทน |
| N-03: สถานะ | รอตัดสินใจ |
| ข้อจำกัดในการทดสอบ: แถว OQ-14 | HA-01-AC-09, HA-01-AC-12, HA-01-AC-19 |

---

## HA-02: แก้ URL ของ monitor ขณะ incident เปิดอยู่

| | |
|---|---|
| **สถานะ** | `APPROVED` |
| **วันที่อนุมัติ** | 2026-12-24 |
| **ผู้อนุมัติ** | Product Owner |
| **Finding** | HA-02 ใน `PRD-HISTORICAL-AUDIT-v0.3-v0.7.md` |
| **Open Question** | OQ-22 ได้รับคำตอบจาก Product Owner แล้ว แต่ PRD v0.7 ยังไม่ถูกแก้ไข จึงยังแสดง OQ-22 เป็น Open |
| **ขอบเขต** | การแก้ URL ของ monitor ที่ยังอยู่ ข้อ 1 ถึง 13 เน้นกรณีมี incident หรือ notification event ก่อนแก้ ส่วนข้อ 2, 7, 14, 15 และ 16 ใช้ได้แม้ไม่มี incident บันทึกนี้ไม่เปลี่ยนหรือขยายขอบเขตของ HA-01 |

### Decision ที่อนุมัติ (HA-02)

**การแก้ URL และ Incident**

1. ผู้ใช้แก้ URL ของ Monitor ได้ แม้มี Incident ที่เป็น Open หรือ Acknowledged
2. URL ถือว่าเปลี่ยนเมื่อ URL ที่บันทึกแตกต่างจากเดิม ไม่ว่าจะเป็น protocol, host, path หรือ query การบันทึก URL เดิม หรือแก้เฉพาะชื่อ, header หรือ credential ไม่อยู่ในกฎนี้
3. เมื่อ URL เปลี่ยน ให้ปิด Incident เดิมด้วย reason `URL_CHANGED` เวลาปิดคือเวลาที่บันทึก URL ใหม่สำเร็จ หากบันทึกไม่สำเร็จ URL และ Incident ต้องไม่เปลี่ยน
4. การปิดนี้ไม่นับเป็น Recovery และไม่สร้าง Recovery Notification Event หรือ Recovery Email
5. ใช้สถานะ Resolved เดิม พร้อม reason และแสดงว่า "ปิดเพราะเปลี่ยน URL" ไม่ใช่ "กลับมาปกติ"
6. บันทึกและประวัติการ Acknowledge ยังคงอยู่กับ Incident เดิม
7. URL ใหม่เริ่มที่ Pending และเริ่มกระบวนการยืนยันใหม่ตั้งแต่ต้น หาก Fail ครบตาม C-17 ให้เปิด Incident ใหม่ที่แจ้งเตือนแยกจาก Incident เดิม

**คำเตือนก่อนแก้**

8. หากมี Incident ที่ยังไม่ Resolved ต้องเตือนและให้ยืนยันว่า Incident จะถูกปิดโดยไม่ยืนยันว่า URL เดิมกลับมาปกติ หากไม่มี Incident ไม่ต้องให้ยืนยัน
9. หาก Incident เพิ่งเปิดก่อนบันทึก URL ใหม่สำเร็จ ต้องเตือนและขอยืนยันอีกครั้ง
10. หาก Incident Resolved ไปก่อนแล้ว ให้คงผล Recovery เดิม และบันทึก URL ใหม่ต่อได้โดยไม่ต้องยืนยันซ้ำ

**Pause**

11. แก้ URL ขณะ Monitor ถูก Pause ใช้กฎเดียวกัน Incident เดิมปิดทันที Monitor ยังคง Pause และเริ่มตรวจ URL ใหม่หลัง Resume

**Notification**

12. Notification Event ที่เกิดก่อนแก้ URL ให้ส่งต่อด้วยข้อมูลของ URL เดิม ตามการตั้งค่า C-20 โดยไม่ส่งซ้ำตาม C-45 ใช้กฎ Retry เดียวกับ Email อื่นตาม OQ-32 และข้อมูลที่เก็บไว้ส่งต้องไม่มี Secret
13. Downtime Email ที่พักไว้เพราะ Pause ให้พักต่อ แล้วส่งหลัง Resume ไม่ว่า URL ใหม่จะปกติหรือล่ม

**ผลตรวจและประวัติ**

14. ผลตรวจของ URL เดิมที่มาหลังแก้ URL ให้เก็บใน Check History โดยระบุว่าเป็นของ URL เดิม ไม่คิดใน Uptime และต้องไม่เปลี่ยนสถานะ ไม่เปิดหรือปิด Incident และไม่สร้าง Email
15. ประวัติและ Uptime อยู่ใน Monitor เดิมต่อเนื่อง พร้อมแสดงจุดที่เปลี่ยน URL ใช้กับการแก้ URL ทุกครั้ง แม้ไม่มี Incident

**การป้องกัน Abuse**

16. ต้องจำกัดความถี่ในการแก้ URL โดยกำหนดตัวเลขผ่าน OQ-33

**Recovery Email ที่ค้างระหว่าง Pause (เพิ่มในครั้งที่ 7)**

17. Recovery Email จาก Recovery จริงตาม C-18 ที่เกิดก่อน Monitor ถูก Pause และยังรอส่งอยู่ เมื่อผู้ใช้แก้ URL สำเร็จระหว่าง Pause ให้พักการส่งต่อไป และส่งหลัง Resume โดยใช้ข้อมูล URL เดิมจาก Notification Snapshot (ข้อมูลที่เก็บไว้ส่งตามข้อ 12) ไม่ว่า URL ใหม่จะปกติหรือล่ม โดยใช้ Notification Event เดิม

    URL เดิมในข้อนี้หมายถึง URL ของ Monitor ขณะเกิด Recovery นั้น การแก้ URL ไม่ว่ากี่ครั้งระหว่าง Pause ไม่เปลี่ยนข้อมูล URL ของ Event เดิม และไม่สร้าง Recovery Event ใหม่

    การตั้งค่า Email, การไม่ส่งซ้ำ, Retry และการห้ามมี Secret เป็นไปตามข้อ 12 ข้อนี้ไม่ครอบคลุมการ Resume โดยไม่ได้แก้ URL ระหว่าง Pause

**เวลาเริ่มตรวจ URL ใหม่ (เพิ่มในครั้งที่ 8)**

18. เมื่อผู้ใช้แก้ URL สำเร็จขณะ Monitor ไม่ได้ถูก Pause ให้ตรวจ URL ใหม่ทันทีโดยไม่รอรอบเดิม และต้องมีผลตรวจแรกภายใน 60 วินาทีหลังแก้สำเร็จ หากแก้ URL อีกครั้งก่อนได้ผล ให้นับเวลาใหม่จากการแก้ครั้งล่าสุด เวลานี้ใช้เมื่อระบบตรวจทำงานปกติ ไม่รวมช่วงที่ Worker หยุด และไม่ใช่เวลายืนยัน Down ซึ่งยังเป็นไปตาม C-17
19. รอบตรวจปกติ 5 นาทีถัดไปให้นับใหม่จากเวลาเริ่ม Check แรกของ URL ใหม่ และไม่ใช้รอบเดิม
20. หากแก้ URL ระหว่าง Pause ให้ใช้ข้อ 18 และ 19 กับ URL ล่าสุดโดยนับจากเวลา Resume และต้องไม่มีการตรวจระหว่าง Pause ข้อนี้ไม่ครอบคลุมการ Resume โดยไม่ได้แก้ URL ระหว่าง Pause

### เหตุผล (HA-02)

Product Owner เลือกคำตอบทีละข้อโดยไม่ได้ระบุเหตุผลเพิ่ม เหตุผลต่อไปนี้มาจากการวิเคราะห์ที่เสนอก่อนการเลือก

- PulseWatch ไม่มีทางรู้ว่า URL ใหม่คือบริการเดิมหรือไม่ การปิด incident โดยไม่อ้างว่า recover จึงเลี่ยง recovery เท็จ
- การห้ามแก้ URL ทำให้ URL ที่พิมพ์ผิดไม่มีวันกลับมาปกติ และต้องลบ monitor แล้วสร้างใหม่
- Incident เกิดขึ้นจริงก่อนแก้ URL จึงต้องแจ้งตาม C-05 ด้วย URL ที่ตรงกับ error ตาม C-44
- การแก้ URL ไม่ทำให้ pause สิ้นสุด การพัก email ต่อจึงตรงกับ C-30
- หากแยก uptime ตาม URL การแก้ query เพียงเล็กน้อยจะล้างตัวเลขทั้งหมด
- การแก้ URL โดยไม่จำกัดความถี่ใช้เลี่ยง SEC-34 ที่เสนอให้จำกัดเฉพาะการสร้าง monitor ได้

### ทางเลือกที่พิจารณา (HA-02)

| เรื่อง | ทางเลือกที่เลือก | ทางเลือกที่ไม่เลือก | ข้อแลกเปลี่ยนที่ยอมรับ |
|---|---|---|---|
| แก้ URL ขณะมี incident | แก้ได้ | ห้ามแก้จนกว่าจะ Resolved | ต้องมีกฎจัดการ incident เดิม |
| Incident เดิม | ปิดด้วยเหตุผลพิเศษ | คง incident เดิมให้ URL ใหม่ยืนยัน recovery (ข้อเสนอเดิมใน OQ-22), ให้ผู้ใช้เลือก, คงเปิดไว้สำหรับ URL เดิม | แก้เพียงคำผิดก็ปิด incident |
| เส้นแบ่งของการเปลี่ยน URL | ทุกส่วนของ URL | เฉพาะ origin, เฉพาะ origin หรือ path | แก้เฉพาะ query ก็ปิด incident |
| Incident ที่ Acknowledged | ใช้กฎเดียวกับ Open | คง incident ไว้ | หาก URL ใหม่ล่ม ต้อง acknowledge ใหม่ |
| Email ที่เกิดก่อนแก้ | ส่งต่อด้วยข้อมูลของ URL เดิม | ยกเลิก | ผู้ใช้อาจได้ email ของ URL ที่เลิกใช้แล้ว |
| ประวัติและ uptime | รวมและแสดงจุดเปลี่ยน | แยกตาม URL, รวมโดยไม่แสดงจุดเปลี่ยน | Uptime รวมผลของทั้งสอง URL |
| ผลของ URL เดิมที่มาช้า | เก็บใน Check History | ทิ้งผล | มีรายการที่ไม่คิดใน uptime จึงต้องระบุให้ชัด |
| แก้ขณะ pause | ใช้กฎเดียวกัน | รอปิดตอน resume, ห้ามแก้ขณะ pause | Incident ปิดขณะ monitor ยัง pause |
| Downtime email ที่พักไว้ | พักต่อแล้วส่งหลัง resume | ส่งทันทีที่แก้, ยกเลิก | Email อาจมาช้า หรือไม่ถูกส่งหากไม่ resume |
| คำเตือนก่อนแก้ | เฉพาะเมื่อมี incident ที่ยังไม่ Resolved | เตือนทุกครั้ง, ไม่เตือน | ไม่มีคำเตือนเรื่องประวัติที่รวมกันเมื่อไม่มี incident |
| ความถี่ในการแก้ | จำกัด โดยกำหนดตัวเลขผ่าน OQ-33 | กำหนดตัวเลขทันที, ไม่จำกัดเพิ่ม | ยังทดสอบไม่ได้จนกว่าจะมีตัวเลข |

### ผลกระทบ (HA-02)

**Confirmed Decisions:** ไม่มีข้อใดถูกเปลี่ยน

| ID | ผล |
|---|---|
| C-05, C-44 | ยังมีผล event ที่เกิดก่อนแก้ URL ไม่ถูกยกเลิก และใช้ข้อมูลของ URL เดิม |
| C-17 | ใช้กับ URL ใหม่ตั้งแต่ต้น |
| C-18 | ยังเป็นกฎการยืนยัน recovery ส่วน `URL_CHANGED` เป็นการปิดโดยไม่ยืนยัน recovery |
| C-20, C-45 | ยังใช้การตั้งค่า email และการไม่ส่งซ้ำตามเดิม |
| C-21 | สูตร uptime ไม่เปลี่ยน |
| C-30 | การ pause ไม่ปิด incident แต่การแก้ URL ปิดได้ และ notification ยังหยุดระหว่าง pause ตามการตีความที่ Product Owner ยืนยัน |
| C-31, C-64 | ไม่ใช้กับ incident ที่ปิดด้วย `URL_CHANGED` เพราะไม่มี incident นั้นเปิดอยู่ตอน resume |
| C-32, C-33 | ระยะเก็บ 90 และ 365 วันไม่เปลี่ยน |

**สิ่งที่ต้องปรับใน PRD ฉบับถัดไป**

| ID | สิ่งที่ต้องปรับ |
|---|---|
| BR-02 | เพิ่มข้อยกเว้นของคำว่า "เท่านั้น" สำหรับการปิดด้วย `URL_CHANGED` |
| BR-09 | แทนส่วนที่รอ OQ-22 และระบุว่าผลที่มาช้ายังเก็บใน Check History ตามข้อ 14 |
| BR-23 | เพิ่มกรณีแก้ URL ขณะ pause ตามข้อ 11 และ 13 |
| BR-06 | ระบุว่าผลของ URL เดิมที่มาช้าไม่คิดใน uptime และการเปลี่ยน URL ไม่เริ่มนับ uptime ใหม่ |
| FR-03 | เพิ่มกฎการแก้ URL และคำเตือนตามข้อ 1, 2 และ 8 ถึง 10 |
| FR-06, FR-13, FR-14 | ระบุ URL ของผลที่มาช้า และแสดงจุดที่เปลี่ยน URL |
| NFR-02 | ระบุว่าการปิดด้วย `URL_CHANGED` ไม่ใช่ recovery จึงไม่ต้องเริ่มส่ง Recovery email |
| SEC-34 | เพิ่มการจำกัดความถี่ในการแก้ URL หรือแยกเป็น requirement ใหม่ |
| OQ-22 | ย้ายไปรายการที่ปิดแล้ว โดยอ้างบันทึกนี้ |
| OQ-33 | เพิ่มเพดานการแก้ URL ในคำถาม โดยยังคงเปิดไว้ |
| AC-B, AC-C, AC-D | เพิ่ม Acceptance Criteria ด้านล่าง และแก้ขอบเขตของ AC-B ข้อ 6 |
| §7.1, §7.2, §7.4 | เพิ่ม workflow การแก้ URL, เหตุผลการปิด `URL_CHANGED` และระบุว่าการปิดนี้ไม่สร้าง Recovery notification event |
| §11 traceability, §12 Edge Cases, §14 ความพร้อม | แทนส่วนที่รอ OQ-22 เมื่อทำ PRD ฉบับถัดไป |

**สิ่งที่ต้องปรับเพิ่มสำหรับ Decision 17**

| ID | สิ่งที่ต้องปรับ |
|---|---|
| BR-23 | ระบุว่ากรณีตามข้อ 17 ส่งหลัง resume โดยไม่ขึ้นกับผลของ URL ใหม่ |
| BR-32 | ระบุว่าหาก Recovery email ตามข้อ 17 ระบุ URL ต้องเป็น URL ขณะเกิด recovery |
| NFR-02 | ระบุว่าเป้าหมาย 60 วินาทีนับเวลาที่พักเพราะ pause อย่างไร |
| AC-D | เพิ่ม HA-02-AC-27 ถึง HA-02-AC-34 |
| §12 Edge Cases | เพิ่มกรณีแก้ URL ระหว่าง pause ขณะ Recovery email ค้าง |

**สิ่งที่ต้องปรับเพิ่มสำหรับ Decision 18 ถึง 20**

รายการนี้เป็น Impact Analysis สำหรับ PRD ฉบับถัดไป PRD v0.7 ไม่ได้ถูกแก้

| ID | สิ่งที่ต้องปรับ |
|---|---|
| BR-09 หรือ BR ใหม่ | เพิ่มกฎเวลาเริ่มตรวจและการนับรอบใหม่หลังแก้ URL |
| FR-03 | ระบุว่าการแก้ URL สำเร็จทำให้เกิดการตรวจตามข้อ 18 หรือหลัง resume ตามข้อ 20 |
| FR-05 | ระบุว่าการตรวจทันทีเป็นการตรวจนอกรอบ และรอบ 5 นาทีถัดไปนับตามข้อ 19 |
| §7.1 | เพิ่มขั้นตอนตรวจหลังแก้ URL และหลัง resume เมื่อแก้ URL ระหว่าง pause |
| NFR-01, NFR-03 | ระบุความสัมพันธ์กับเวลา 60 วินาทีของผลตรวจแรก ซึ่งไม่ใช่เวลายืนยัน Down |
| AC-B | ระบุขอบเขตของข้อ 1 ให้แยกจากการแก้ URL และเพิ่ม HA-02-AC-35 ถึง HA-02-AC-40 |
| RD-09 | ตรวจความสอดคล้องกับ check ของ URL เดิมที่ยังทำงานอยู่ ซึ่งยังรอตัดสินใจ |
| SEC-23 | ระบุผลต่อเวลา 60 วินาทีเมื่อ check ถูกจำกัด ซึ่งยังขึ้นกับ OQ-33 |

OQ-31, OQ-33, HA-24 และ RD-09 ไม่ได้ถูกปิดหรืออนุมัติจาก Decision 18 ถึง 20

### Draft Acceptance Criteria (HA-02)

ร่างนี้แปลงจาก Decision ข้างต้น ถ้อยคำและเลขข้อสุดท้ายให้ตรวจเมื่อทำ PRD ฉบับถัดไป การส่ง email ทุกข้อเป็นไปตามการตั้งค่าใน C-20 และ "ผู้ให้บริการรับแล้ว" ไม่ได้ยืนยันว่าถึง inbox

| รหัสร่าง | Acceptance Criteria | Decision และแหล่งเดิม |
|---|---|---|
| HA-02-AC-01 | Given monitor มี incident ที่เป็น Open หรือ Acknowledged, When ผู้ใช้แก้ URL ยืนยัน และบันทึกสำเร็จ, Then monitor ใช้ URL ใหม่ | 1, 8 |
| HA-02-AC-02 | Given มี incident ที่ยังไม่ Resolved, When URL ที่บันทึกสำเร็จต่างจากเดิมเพียงส่วนใดส่วนหนึ่งของ protocol, host, path หรือ query, Then incident เดิมถูกปิดด้วยเหตุผล `URL_CHANGED` เหมือนกันทุกกรณี (ข้อนี้ทดสอบเฉพาะผลต่อ incident ส่วนนิยามการเปลี่ยน URL ในข้อ 2 ใช้ได้แม้ไม่มี incident) | 2, 3 |
| HA-02-AC-03 | Given มี incident ที่ยังไม่ Resolved, When ผู้ใช้บันทึก URL เดิม หรือแก้เฉพาะชื่อ, header หรือ credential, Then incident ไม่ถูกปิดด้วย `URL_CHANGED` | 2 |
| HA-02-AC-04 | Given มี incident ที่ยังไม่ Resolved และผู้ใช้ยืนยันแล้ว, When บันทึก URL ใหม่สำเร็จ, Then incident เดิมเป็น Resolved ด้วยเหตุผล `URL_CHANGED` และเวลาปิดตรงกับเวลาที่บันทึกสำเร็จ | 3, 5 |
| HA-02-AC-05 | Given มี incident ที่ยังไม่ Resolved, When บันทึก URL ใหม่ไม่สำเร็จ, Then URL และ incident ไม่เปลี่ยน | 3 |
| HA-02-AC-06 | Given Recovery email เปิดใช้งาน, When incident ปิดด้วย `URL_CHANGED`, Then ไม่มี Recovery notification event และไม่มี Recovery email จากการปิดนี้ | 4 |
| HA-02-AC-07 | Given incident ปิดด้วย `URL_CHANGED`, When แสดง incident นั้น, Then แสดงว่า "ปิดเพราะเปลี่ยน URL" ไม่ใช่ "กลับมาปกติ" | 5 |
| HA-02-AC-08 | Given incident ที่ Acknowledged มีบันทึก, When incident ปิดด้วย `URL_CHANGED`, Then บันทึกและประวัติการ acknowledge ยังอยู่กับ incident เดิม | 6 |
| HA-02-AC-09 | Given monitor ไม่ได้ถูก pause, When URL เปลี่ยน, Then monitor เป็น Pending และผลของ URL เดิมไม่ถูกนับในการยืนยัน URL ใหม่ | 7 |
| HA-02-AC-10 | Given URL เปลี่ยนแล้วและ incident เดิมปิดด้วย `URL_CHANGED`, When URL ใหม่ fail ครบตาม C-17, Then เปิด incident ใหม่แยกจากเดิม และหาก Downtime email เปิดใช้งาน ให้มี Downtime email ของ incident ใหม่ | 7 |
| HA-02-AC-11 | Given มี incident ที่ยังไม่ Resolved, When ผู้ใช้จะบันทึก URL ใหม่, Then เห็นคำเตือนว่า incident จะถูกปิดโดยไม่ยืนยันว่า URL เดิมกลับมาปกติ และต้องยืนยันก่อนบันทึก | 8 |
| HA-02-AC-12 | Given ไม่มี incident ที่ยังไม่ Resolved, When ผู้ใช้บันทึก URL ใหม่, Then ไม่ต้องยืนยันตามข้อ 8 | 8 |
| HA-02-AC-13 | Given ผู้ใช้กำลังแก้ URL, When incident เปิดก่อนบันทึกสำเร็จ, Then ยังไม่บันทึก URL ใหม่ แสดงคำเตือน และขอยืนยันอีกครั้ง | 9 |
| HA-02-AC-14 | Given หน้ายืนยันแสดงขณะมี incident, When incident resolve ตาม C-18 ก่อนบันทึกสำเร็จ และไม่มี incident ใหม่, Then คงผล recovery เดิม เหตุผลไม่เป็น `URL_CHANGED` และบันทึก URL ใหม่ต่อได้โดยไม่ต้องยืนยันซ้ำ | 10 |
| HA-02-AC-15 | Given monitor ถูก pause และมี incident ที่ยังไม่ Resolved, When ผู้ใช้ยืนยันและบันทึก URL ใหม่สำเร็จ, Then incident ปิดด้วย `URL_CHANGED` ทันที monitor ยัง pause และไม่มีการตรวจ URL ใหม่จนกว่าจะ resume | 3, 11 |
| HA-02-AC-16 | **(Downtime)** Given monitor ไม่ได้ถูก pause, Downtime email เปิดใช้งาน และ Downtime email ของ incident ที่ยังไม่ Resolved ยังไม่ได้ส่ง, When URL เปลี่ยน, Then ระบบดำเนินการส่งต่อโดยใช้ข้อมูลของ URL เดิม | 12 |
| HA-02-AC-17 | **(Recovery)** Given monitor ไม่ได้ถูก pause, Recovery email เปิดใช้งาน และ Recovery email จาก recovery จริงก่อนแก้ยังไม่ได้ส่ง, When URL เปลี่ยน, Then ระบบดำเนินการส่งต่อโดยใช้ข้อมูลของ URL เดิม | 12 |
| HA-02-AC-18 | **(Successful Delivery)** Given ผู้ให้บริการรับ email แล้ว ไม่ว่าก่อนหรือหลังแก้ URL, When ระบบประมวลผล event อีกครั้ง, Then ไม่ส่งซ้ำ | 12 |
| HA-02-AC-19 | **(Known Failure)** Given attempt เป็น known failure, When URL เปลี่ยนแล้ว, Then ใช้กฎ retry เดียวกับ email อื่น | 12 |
| HA-02-AC-20 | **(Unknown Outcome)** Given ส่งคำขอแล้วแต่ไม่ทราบผล ไม่ว่าก่อนหรือหลังแก้ URL, When ระบบประมวลผล event อีกครั้ง, Then ไม่ส่งซ้ำ | 12, แหล่งเดิม: [C] C-45 ผ่าน BR-42 |
| HA-02-AC-21 | Given monitor มี credential และ URL เดิมมี secret, When ระบบเก็บข้อมูลไว้ส่งและส่ง email หลังแก้ URL, Then ไม่พบ secret ในข้อมูลที่เก็บไว้ส่งหรือใน email | 12, แหล่งเดิมของการป้องกันใน email: [C] C-35 |
| HA-02-AC-22 | Given Downtime email ถูกพักไว้เพราะ pause, When URL เปลี่ยนขณะยัง pause, Then email ยังถูกพักไว้ | 13 |
| HA-02-AC-23 | Given เงื่อนไขของ HA-02-AC-22, When ผู้ใช้ resume, Then ระบบดำเนินการส่ง email นั้นด้วยข้อมูลของ URL เดิม ไม่ว่า URL ใหม่จะปกติหรือล่ม | 12, 13 |
| HA-02-AC-24 | Given มี check หรือ recheck ของ URL เดิมค้างอยู่, When ผลมาถึงหลังแก้ URL, Then ผลอยู่ใน Check History โดยระบุว่าเป็นของ URL เดิม ไม่คิดใน uptime ไม่เปลี่ยนสถานะ ไม่เปิดหรือปิด incident และไม่สร้าง email | 14 |
| HA-02-AC-25 | Given monitor มีประวัติของ URL เดิม ไม่ว่าจะมี incident หรือไม่, When URL เปลี่ยน, Then ประวัติเดิมยังอยู่ใน monitor เดิม uptime คำนวณต่อเนื่อง และแสดงจุดที่เปลี่ยน URL | 15 |
| HA-02-AC-26 | Given ผู้ใช้แก้ URL ถี่เกินเพดาน, When แก้อีก, Then ระบบจำกัดการแก้ URL นั้น | 16 |

**หมายเหตุ**

- **แหล่งเดิม:** แหล่งเดิมที่ตารางนี้อ้างเป็น [C] ได้แก่ C-35 และ C-45 ส่วน BR-42 อ้างเฉพาะการไม่ส่งซ้ำซึ่งมาจาก C-45
- **HA-02-AC-16 และ HA-02-AC-17:** ไม่ได้ตอบกรณีที่ incident recover จริงก่อนที่ Downtime email จะส่งสำเร็จ ซึ่งใช้กฎในบันทึก HA-05
- **HA-02-AC-14:** ใช้เฉพาะการแก้ URL ไม่ได้ตอบ N-04 ซึ่งเป็นเรื่องการลบ monitor

**ข้อจำกัดในการทดสอบ**

| Acceptance Criteria | รอ | ส่วนที่ยังทดสอบไม่ได้ |
|---|---|---|
| HA-02-AC-19 | OQ-32 | จำนวนหรือระยะเวลา retry |
| HA-02-AC-26 | OQ-33 | ตัวเลขเพดาน |
| HA-02-AC-16, HA-02-AC-17, HA-02-AC-23 | OQ-14 | ระดับและค่าเริ่มต้นของการตั้งค่า email |
| HA-02-AC-07, HA-02-AC-25 | OQ-23 | การแสดงผลบน public status page |

**Acceptance Criteria ของ Decision 17 (เพิ่มในครั้งที่ 7)**

**เงื่อนไขร่วม (P):** Recovery email เปิดใช้งาน, incident resolve ตาม C-18 ก่อน pause และผู้ใช้แก้ URL สำเร็จระหว่าง pause อย่างน้อยหนึ่งครั้ง

| รหัสร่าง | Acceptance Criteria | Decision และแหล่งเดิม |
|---|---|---|
| HA-02-AC-27 | Given P และ Recovery email ยังรอส่ง, When ระบบประมวลผล event ขณะ monitor ยังถูก pause, Then ไม่มีการส่งหรือ retry email นั้น | 17, C-30 |
| HA-02-AC-28 | Given P, Recovery email ยังรอส่ง และผู้ใช้แก้ URL หนึ่งครั้งหรือหลายครั้ง, When ผู้ใช้ resume, Then ระบบดำเนินการส่ง Recovery email นั้น และหาก email ระบุ URL ต้องเป็น URL ขณะเกิด recovery | 12, 17 |
| HA-02-AC-29 | Given P, resume แล้ว และ Recovery email ยังรอส่ง, When ผลตรวจของ URL ใหม่สำเร็จหรือ fail, Then การส่งไม่ถูกยกเลิกเพราะผลนั้น | 17 |
| HA-02-AC-30 | Given incident เดิมมี Recovery event อยู่แล้วและ monitor ถูก pause, When ผู้ใช้แก้ URL สำเร็จหนึ่งครั้งหรือหลายครั้ง, Then การแก้ URL ไม่สร้าง Recovery event ใหม่ | 17 |
| HA-02-AC-31 | **(Known Success)** Given P และผู้ให้บริการรับ Recovery email แล้ว, When ผู้ใช้ resume, Then ไม่ส่งซ้ำ | 12, C-45 |
| HA-02-AC-32 | **(Known Failure)** Given P และ attempt ล่าสุดเป็น known failure ที่ยัง retry ได้, When ผู้ใช้ resume, Then ใช้กฎ retry เดียวกับ email อื่นตาม OQ-32 | 12, 17 |
| HA-02-AC-33 | Given P, monitor มี credential และ URL เดิมมีค่าที่เป็น secret, When เก็บข้อมูลไว้ส่งและส่ง Recovery email, Then ไม่พบค่า credential หรือ secret นั้นในข้อมูลที่เก็บไว้ส่งหรือใน email | 12, C-35 |
| HA-02-AC-34 | **(Unknown Outcome)** Given P และไม่ทราบผลการส่ง, When ผู้ใช้ resume, Then ไม่ retry | 12, C-45 |

**ข้อจำกัดในการทดสอบของ Decision 17**

| Acceptance Criteria | รอ | ส่วนที่ยังทดสอบไม่ได้ |
|---|---|---|
| HA-02-AC-32 | OQ-32 | จำนวนหรือระยะเวลา retry |
| HA-02-AC-27, HA-02-AC-28, HA-02-AC-29, HA-02-AC-32 | OQ-14 | ระดับของการตั้งค่า email |

**Acceptance Criteria ของ Decision 18 ถึง 20 (เพิ่มในครั้งที่ 8)**

| รหัสร่าง | Acceptance Criteria | Decision และแหล่งเดิม |
|---|---|---|
| HA-02-AC-35 | Given monitor ไม่ได้ถูก pause และระบบตรวจทำงานปกติ, When ผู้ใช้แก้ URL สำเร็จ, Then มีผลตรวจแรกของ URL ใหม่ภายใน 60 วินาที ไม่ว่าสำเร็จหรือ fail | 18 |
| HA-02-AC-36 | Given เงื่อนไขของ AC-35 และยังไม่มีผลแรก, When ผู้ใช้แก้ URL สำเร็จอีกครั้ง, Then มีผลตรวจแรกของ URL ล่าสุดภายใน 60 วินาทีหลังการแก้ครั้งล่าสุด | 18 |
| HA-02-AC-37 | Given check แรกของ URL ใหม่เริ่มแล้ว, When ถึงเวลาของรอบเดิม, Then ไม่มีการตรวจเพราะรอบเดิม และรอบปกติถัดไปถึงกำหนด 5 นาทีหลังเวลาเริ่ม check แรก | 19, C-19 |
| HA-02-AC-38 | Given monitor ถูก pause ไม่ว่ามี incident หรือไม่, When ผู้ใช้แก้ URL สำเร็จ, Then ไม่มีการตรวจจนกว่าจะ resume | 11, 20, C-30 |
| HA-02-AC-39 | Given ผู้ใช้แก้ URL หนึ่งครั้งหรือหลายครั้งระหว่าง pause และระบบตรวจทำงานปกติ, When ผู้ใช้ resume, Then มีผลตรวจแรกของ URL ล่าสุดภายใน 60 วินาทีหลัง resume และรอบถัดไปเป็นไปตามข้อ 19 | 18, 19, 20 |
| HA-02-AC-40 | Given monitor ไม่ได้ถูก pause, When ผู้ใช้บันทึก URL เดิมหรือบันทึก URL ใหม่ไม่สำเร็จ, Then ไม่มีการตรวจทันทีตามข้อ 18 และรอบเดิมไม่เปลี่ยน | 2, 3, 18, 19 |

### เรื่องที่ยังเปิดอยู่ (HA-02)

การบันทึก HA-02 ไม่ได้ปิดรายการใดต่อไปนี้

| ID | เกี่ยวข้องกับ HA-02 อย่างไร | สถานะ |
|---|---|---|
| OQ-14 | ระดับและค่าเริ่มต้นของการตั้งค่า email | เปิด |
| OQ-19 | จุดเริ่มนับ 365 วันของ incident ที่ปิดด้วย `URL_CHANGED` | เปิด |
| OQ-23 | การแสดง URL, จุดเปลี่ยน และเหตุผลการปิดต่อสาธารณะ | เปิด |
| OQ-32 | จำนวน retry และ email ที่พักไว้เมื่อ resume โดยไม่ได้แก้ URL | เปิด |
| OQ-33 | ตัวเลขเพดานการแก้ URL | เปิด |
| HA-05 | Downtime email เมื่อ recover ก่อนส่งสำเร็จ | **ได้คำตอบแล้ว** (2026-12-24) ดูบันทึก HA-05 |
| HA-19 | ความหมายของ Open ในกฎ pause และ resume | เปิด |
| N-04 | การลบ monitor เมื่อ incident resolve ระหว่างยืนยัน | รอตัดสินใจ |
| N-05 | Recovery email ที่ค้างตอน pause เมื่อลบ monitor | รอตัดสินใจ |

**ประเด็นที่ยังไม่ได้ตัดสินใจ**

| ประเด็น | เกี่ยวข้องกับ | สถานะ |
|---|---|---|
| Recovery email ที่ค้างระหว่าง pause เมื่อแก้ URL ข้อ 13 กล่าวถึงเฉพาะ Downtime email | ข้อ 12, 13, N-05 | **ได้คำตอบแล้ว** (2026-12-24) ดูข้อ 17 |
| เวลาเริ่มตรวจ URL ใหม่ครั้งแรกหลังแก้ URL | ข้อ 7, 11, AC-B ข้อ 1 [R] | **ได้คำตอบแล้ว** (2026-12-24) ดูข้อ 18 ถึง 20 |
| การเปิดเผย URL ใน public status page | ข้อ 15, OQ-23 | รอตัดสินใจ |
| การเก็บ URL ที่อาจมี secret ในประวัติ | ข้อ 14, 15, DC-02 | รอตัดสินใจ |
| Resume โดยไม่ได้แก้ URL ขณะ Recovery email ค้าง | ข้อ 17, BR-23 [R] | เปิด (รอตัดสินใจ) |
| แก้ URL ก่อน pause ขณะ Recovery email ค้าง | ข้อ 12, 17 | เปิด (รอตัดสินใจ) |
| แก้ URL แล้ว pause ก่อนมีผลตรวจแรก เมื่อ resume ต้องตรวจภายในเวลาเท่าใด | ข้อ 18, 20 | เปิด (รอตัดสินใจ) |
| เวลาที่ต้องได้ผลตรวจแรก เมื่อ worker หยุดทำงานขณะแก้ URL | ข้อ 18, C-49 | เปิด (รอตัดสินใจ) |
| Check ของ URL เดิมที่ยังทำงานอยู่จะซ้อนกับ check ใหม่ได้หรือไม่ | ข้อ 14, 18, RD-09 [R] | เปิด (รอตัดสินใจ) |

### ประวัติการแก้ไขบันทึก (ต่อจากครั้งที่ 4)

| ครั้งที่ | วันที่ | รายการ | ส่วนที่ได้รับผลกระทบ | อนุมัติโดย |
|---|---|---|---|---|
| 5 | 2026-12-24 | เพิ่มบันทึก HA-02 พร้อม Decision 16 ข้อ และร่าง Acceptance Criteria 26 ข้อ โดยไม่แก้หรือแทนที่ข้อความเดิม | ตารางสรุปต้นเอกสาร (เพิ่มแถว HA-02) และหัวข้อ HA-02 | Product Owner |
| 6 | 2026-12-24 | แก้หมายเหตุ [R] ที่ไม่ตรงกับตารางแล้ว และทำให้ผลลัพธ์ของ HA-02-AC-02 ตรวจสอบได้ชัดเจน | Acceptance Criteria ของ HA-02 และประวัติการแก้ไขบันทึก | Product Owner |
| 7 | 2026-12-24 | เพิ่ม Decision 17 และ HA-02-AC-27 ถึง HA-02-AC-34 เรื่อง Recovery email ที่ค้างระหว่าง pause เมื่อแก้ URL โดย Decision ข้อ 1 ถึง 16 และ HA-02-AC-01 ถึง HA-02-AC-26 ไม่เปลี่ยน | Decision, ผลกระทบ, Acceptance Criteria, ประเด็นที่ยังไม่ได้ตัดสินใจ และประวัติการแก้ไขบันทึกของ HA-02 | Product Owner |
| 8 | 2026-12-24 | เพิ่ม Decision 18 ถึง 20 และ HA-02-AC-35 ถึง HA-02-AC-40 เรื่องเวลาเริ่มตรวจ URL ใหม่ โดย Decision ข้อ 1 ถึง 17 และ HA-02-AC-01 ถึง HA-02-AC-34 ไม่เปลี่ยน | Decision, ผลกระทบ, Acceptance Criteria, ประเด็นที่ยังไม่ได้ตัดสินใจ และประวัติการแก้ไขบันทึกของ HA-02 | Product Owner |

**ข้อความเดิมที่ถูกแทนที่ในครั้งที่ 6**

| ตำแหน่ง | ข้อความในครั้งที่ 5 |
|---|---|
| HA-02-AC-02 | Given มี incident ที่ยังไม่ Resolved, When URL ที่บันทึกสำเร็จต่างจากเดิมเพียงส่วนใดส่วนหนึ่งของ protocol, host, path หรือ query, Then ใช้กฎ URL เปลี่ยนเหมือนกันทุกกรณี |
| หมายเหตุของ Acceptance Criteria: แหล่งเดิม | **แหล่งเดิมที่เป็น [R]:** ระบุไว้เพื่อ traceability เท่านั้น บันทึกนี้ไม่ได้ทำให้ requirement เหล่านั้นเป็น Decision ที่อนุมัติ |

**รายละเอียดครั้งที่ 7**

| ส่วนที่แก้ | การเปลี่ยนแปลง |
|---|---|
| Decision ที่อนุมัติ | เพิ่มข้อ 17 |
| ผลกระทบ | เพิ่ม BR-23, BR-32, NFR-02, AC-D และ §12 สำหรับข้อ 17 |
| Acceptance Criteria | เพิ่ม HA-02-AC-27 ถึง HA-02-AC-34 และข้อจำกัดในการทดสอบ |
| ประเด็นที่ยังไม่ได้ตัดสินใจ | ปรับสถานะหนึ่งประเด็นเป็นได้คำตอบแล้ว และเพิ่มประเด็นที่ยังเปิดสองข้อ |

**ข้อความเดิมที่ถูกแทนที่ในครั้งที่ 7**

| ตำแหน่ง | ข้อความในครั้งที่ 6 |
|---|---|
| ประเด็นที่ยังไม่ได้ตัดสินใจ: Recovery email ที่ค้างระหว่าง pause เมื่อแก้ URL ข้อ 13 กล่าวถึงเฉพาะ Downtime email: สถานะ | รอตัดสินใจ |

**รายละเอียดครั้งที่ 8**

| ส่วนที่แก้ | การเปลี่ยนแปลง |
|---|---|
| Decision ที่อนุมัติ | เพิ่มข้อ 18 ถึง 20 |
| ผลกระทบ | เพิ่ม BR-09, FR-03, FR-05, §7.1, NFR-01, NFR-03, AC-B, RD-09 และ SEC-23 สำหรับข้อ 18 ถึง 20 |
| Acceptance Criteria | เพิ่ม HA-02-AC-35 ถึง HA-02-AC-40 |
| ประเด็นที่ยังไม่ได้ตัดสินใจ | ปรับสถานะหนึ่งประเด็นเป็นได้คำตอบแล้ว และเพิ่มประเด็นที่ยังเปิดสามข้อ |

**ข้อความเดิมที่ถูกแทนที่ในครั้งที่ 8**

| ตำแหน่ง | ข้อความในครั้งที่ 7 |
|---|---|
| ประเด็นที่ยังไม่ได้ตัดสินใจ: เวลาเริ่มตรวจ URL ใหม่ครั้งแรกหลังแก้ URL: สถานะ | รอตัดสินใจ |

---

## HA-05: Downtime email ที่ค้างเมื่อ incident recover จริง

| | |
|---|---|
| **สถานะ** | `APPROVED` |
| **วันที่อนุมัติ** | 2026-12-24 |
| **ผู้อนุมัติ** | Product Owner |
| **Finding** | HA-05 ใน `PRD-HISTORICAL-AUDIT-v0.3-v0.7.md` |
| **Open Question** | ไม่มี OQ ใน PRD บันทึกนี้ตอบ N-01 ของ HA-01 ส่วน PRD v0.7 ยังไม่ถูกแก้ไข |
| **ทางเลือกที่เลือก** | B (ยกเลิก Downtime email ที่ค้าง) พร้อมข้อยกเว้นเมื่อ Recovery email ปิดอยู่ |

### Decision ที่อนุมัติ (HA-05)

1. เมื่อ Incident ถูก Resolve จาก Recovery จริงตาม C-18 และ Recovery Email เปิดใช้งาน ให้ยกเลิก Downtime Email ของ Incident นั้นที่ยังไม่เริ่มส่ง รวมถึง Retry ที่เหลือทั้งหมด
2. หากส่งคำขอไปแล้วก่อน Recovery จะเรียกคืนหรือรับประกันการยกเลิกไม่ได้ หากผู้ให้บริการรับแล้วห้ามส่งซ้ำ หากไม่ทราบผลให้คงผลนั้นและไม่ Retry ตาม C-45 และหากทราบว่าส่งไม่สำเร็จห้าม Retry
3. หาก Recovery Email ปิดอยู่ ข้อ 1 และการห้าม Retry ในข้อ 2 ไม่มีผล ให้ส่ง Downtime Email ต่อตามกฎเดิม เพื่อให้ C-05 ยังมีผล
4. การยกเลิกไม่ลบ Notification Event, ผลการส่งเดิม หรือผล Recovery ของ Incident ต้องบันทึกว่ายกเลิกเพราะ Recovery และไม่สร้าง Downtime Event ใหม่
5. การปิดด้วย `MONITOR_DELETED` หรือ `URL_CHANGED` ไม่ใช่ Recovery จริง จึงไม่ทำให้เกิดการยกเลิก
6. กฎนี้ใช้กับ Recovery จริงทุกกรณี การ Pause, Resume, แก้ URL หรือลบ Monitor ภายหลังไม่ทำให้ Email ที่ยกเลิกแล้วกลับมาส่ง และมีผลเหนือ HA-01 ข้อ 8–10 กับ HA-02 ข้อ 12–13 เฉพาะ Downtime Email ที่ถูกยกเลิกตามข้อ 1 หรือห้าม Retry ตามข้อ 2 โดยไม่เปลี่ยนข้อความเดิมและไม่กระทบ Recovery Email

### เหตุผล (HA-05)

เหตุผลต่อไปนี้มาจากการวิเคราะห์ที่เสนอก่อนการอนุมัติ

- Downtime email ที่มาถึงหลัง recover ทำให้ผู้ใช้เข้าใจว่าระบบยังล่มอยู่
- หาก Recovery email ปิดอยู่ การยกเลิกจะทำให้ incident ไม่ถูกแจ้งเลย จึงต้องส่งต่อเพื่อรักษา C-05
- การยกเลิกเกิดตอน recover ซึ่งระบบยังไม่รู้ว่าผู้ใช้จะแก้ URL หรือลบ monitor ภายหลัง กฎจึงใช้กับ recovery จริงทุกกรณี
- การเก็บ event เป็นหลักฐานแยกจากการส่ง email ต่อ

### ทางเลือกที่พิจารณา (HA-05)

| ทางเลือก | ผล | ข้อแลกเปลี่ยนหลัก |
|---|---|---|
| A: ส่ง Downtime email ต่อหลัง recover | ไม่เลือก | Incident ถูกแจ้งเสมอ แต่ข้อความล้าสมัย |
| B: ยกเลิก Downtime email ที่ค้างทุกกรณี | ไม่เลือก | ไม่มีข้อความล้าสมัย แต่ขัดกับ C-05 เมื่อ Recovery email ปิดอยู่ |
| B พร้อมข้อยกเว้นเมื่อ Recovery email ปิดอยู่ | **เลือก** | รักษา C-05 แต่ผู้ใช้ที่ปิด Recovery email อาจได้ Downtime email ที่ล้าสมัย |
| C: ส่งทั้ง Downtime และ Recovery email | ไม่เลือก | แจ้งครบ แต่ฉบับแรกล้าสมัยและอาจมาถึงสลับลำดับ |

**ความเสี่ยงที่เหลือ:** หากยกเลิก Downtime email แล้ว Recovery email ส่งไม่สำเร็จหรือไม่ทราบผล ผู้ใช้อาจไม่ได้รับ email ของ incident นั้นเลย แต่ยังเห็น incident ในประวัติ

### ผลกระทบ (HA-05)

**Confirmed Decisions:** ไม่มีข้อใดถูกเปลี่ยน โดยข้อ 3 รักษา C-05 และข้อ 2 เป็นไปตาม C-45

**ความสัมพันธ์กับ Decision เดิม:** ข้อความเดิมของ HA-01 และ HA-02 ไม่เปลี่ยน

| Decision เดิม | ผลจากบันทึกนี้ |
|---|---|
| HA-01 ข้อ 8 ถึง 10, HA-02 ข้อ 12 และ 13 | ข้อ 6 มีผลเหนือเฉพาะ Downtime email ที่ถูกยกเลิกตามข้อ 1 หรือห้าม retry ตามข้อ 2 |
| HA-02 ข้อ 17 | ไม่กระทบ เพราะเป็น Recovery email |

**สิ่งที่ต้องปรับใน PRD ฉบับถัดไป**

| ID | สิ่งที่ต้องปรับ |
|---|---|
| §7.4 | เพิ่มความหมายของการยกเลิก แยกจาก known failure และ unknown outcome |
| §12 Edge Cases | ปรับแถว "Recover ก่อนส่ง Downtime email สำเร็จ" ให้ตรงกับข้อ 1 ถึง 3 |
| BR-42, FR-12 | หยุด retry เมื่อ recover ตามข้อ 1 และ 2 และแสดงการยกเลิกใน incident timeline |
| NFR-02 | ระบุว่า Downtime email ที่ถูกยกเลิกนับในเป้าหมายอย่างไร |
| NFR-05 | แยกการยกเลิกตามบันทึกนี้ออกจากการที่ event หาย |
| AC-D | เพิ่ม HA-05-AC-01 ถึง HA-05-AC-11 |

### Acceptance Criteria (HA-05)

ถ้อยคำและเลขข้อสุดท้ายให้ตรวจเมื่อทำ PRD ฉบับถัดไป

**เงื่อนไขร่วม (R):** Downtime และ Recovery email เปิดใช้งาน และ incident resolve ตาม C-18

| รหัสร่าง | Acceptance Criteria | Decision และแหล่งเดิม |
|---|---|---|
| HA-05-AC-01 | Given Downtime email ยังไม่เริ่มส่ง, When เกิด R, Then ไม่มีการส่ง email นั้น และประวัติแสดงว่ายกเลิกเพราะ recovery | 1, 4 |
| HA-05-AC-02 | Given attempt เป็น known failure และรอ retry, When เกิด R, Then ไม่มี retry อีก และประวัติแสดงทั้งความล้มเหลวเดิมและการยกเลิก | 1, 4 |
| HA-05-AC-03 | Given ผู้ให้บริการรับ Downtime email แล้ว, When เกิด R, Then ไม่ส่งซ้ำ และไม่แสดงว่ายกเลิก | 2 |
| HA-05-AC-04 | Given ไม่ทราบผลการส่ง, When เกิด R, Then ไม่ retry และแสดงว่าไม่ทราบผล ไม่ใช่ยกเลิก | 2, C-45 |
| HA-05-AC-05 | Given ส่งคำขอแล้วแต่ยังไม่ได้ผลตอนเกิด R, When ผลเป็น known failure, Then ไม่ retry | 2 |
| HA-05-AC-06 | Given Recovery email ปิดอยู่และ Downtime email ยังค้าง, When incident resolve ตาม C-18, Then ระบบดำเนินการส่ง Downtime email ต่อตามกฎเดิม | 3, C-05 |
| HA-05-AC-07 | Given Downtime email ถูกยกเลิก, When ดู incident, Then Downtime event ยังอยู่, incident ยังแสดง recovery จริง และไม่มี Downtime event ใหม่ | 4 |
| HA-05-AC-08 | Given incident ปิดด้วย `URL_CHANGED` หรือ `MONITOR_DELETED`, When Downtime email ยังค้าง, Then ไม่ถูกยกเลิกตามข้อ 1 | 5 |
| HA-05-AC-09 | Given Downtime email ถูกยกเลิกแล้ว, When ผู้ใช้ pause, resume, แก้ URL หรือลบ monitor, Then ไม่มีการส่งหรือ retry email นั้น | 6 |
| HA-05-AC-10 | Given Downtime email ถูกยกเลิกแล้ว, When แก้ URL สำเร็จ, Then URL ในข้อมูลของ event เดิมไม่เปลี่ยน | 4, 6 |
| HA-05-AC-11 | Given Downtime email ค้างและ monitor ถูก pause ขณะ incident ยังไม่ Resolved, When ยัง pause อยู่, Then ไม่มีการยกเลิกเพราะ recovery | 1, C-30 |

### เรื่องที่ยังเปิดอยู่ (HA-05)

การบันทึก HA-05 ไม่ได้ปิดรายการใดต่อไปนี้

| ID | เรื่อง | สถานะ |
|---|---|---|
| OQ-14, N-02 | ระดับการตั้งค่า email และใช้ค่า Recovery email ขณะใดในการตัดสินข้อ 1 และ 3 | เปิด |
| OQ-32 | จำนวน retry และ Downtime email หลัง resume เมื่อยืนยัน recovery ไม่ผ่าน | เปิด |
| HA-04 | การยอมรับความเสี่ยงที่ email หายเมื่อไม่ทราบผลการส่ง | เปิด |
| N-05 | Recovery email ที่ค้างตอน pause เมื่อลบ monitor | เปิด |
| BR-32 [R] | Recovery email ต้องบอกช่วงเวลาที่ล่มหรือไม่ เพราะอาจเป็นฉบับเดียวที่ผู้ใช้ได้รับ | เปิด |

### ประวัติการแก้ไขบันทึก (ต่อจากครั้งที่ 8)

| ครั้งที่ | วันที่ | รายการ | ส่วนที่ได้รับผลกระทบ | อนุมัติโดย |
|---|---|---|---|---|
| 9 | 2026-12-24 | เพิ่มบันทึก HA-05 พร้อม Decision 6 ข้อและ Acceptance Criteria 11 ข้อ และปรับสถานะของ N-01 กับ HA-05 โดย Decision และ Acceptance Criteria เดิมของ HA-01 และ HA-02 ไม่เปลี่ยน | ตารางสรุปต้นเอกสาร, หัวข้อ HA-05, ผลกระทบและรายการที่เปิดอยู่ของ HA-01 และหมายเหตุกับรายการที่เปิดอยู่ของ HA-02 | Product Owner |

**ข้อความเดิมที่ถูกแทนที่ในครั้งที่ 9**

| ตำแหน่ง | ข้อความในครั้งที่ 8 |
|---|---|
| HA-01, ผลกระทบ: ข้อความใต้ตาราง event | ตารางนี้ไม่ได้ตอบ **N-01** (Downtime email ที่ยังไม่ได้ส่งเมื่อ incident recover จริงก่อนลบ) และ **N-05** (Recovery email ที่ค้างอยู่ตอน pause) ทั้งสองข้อยังรอ Product Owner ตัดสินใจ |
| HA-01, ประเด็นที่รอ Product Owner ตัดสินใจ: คำนำ | พบจากการตรวจบันทึกนี้ N-03 ได้คำตอบแล้ว ส่วน N-01, N-02, N-04 และ N-05 ยังไม่มีคำตอบ และ Acceptance Criteria ข้างต้นไม่ได้ตอบแทน |
| HA-02, หมายเหตุของ HA-02-AC-16 และ HA-02-AC-17 | ไม่ได้ตอบกรณีที่ incident recover จริงก่อนที่ Downtime email จะส่งสำเร็จ ซึ่งยังขึ้นกับ HA-05 |
| HA-01, N-01: สถานะ | รอตัดสินใจ |
| HA-01, เรื่องที่ยังเปิดอยู่: สถานะของ HA-05 | เปิด |
| HA-02, เรื่องที่ยังเปิดอยู่: สถานะของ HA-05 | เปิด |
