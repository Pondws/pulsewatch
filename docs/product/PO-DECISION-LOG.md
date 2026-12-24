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

ตารางนี้ไม่ได้ตอบ **N-01** (Downtime email ที่ยังไม่ได้ส่งเมื่อ incident recover จริงก่อนลบ) และ **N-05** (Recovery email ที่ค้างอยู่ตอน pause) ทั้งสองข้อยังรอ Product Owner ตัดสินใจ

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
| HA-05 | Downtime email เมื่อ recover ก่อนส่งสำเร็จ | เปิด |
| OQ-14 | ระดับและค่าเริ่มต้นของการตั้งค่า email | เปิด |

### ประเด็นที่รอ Product Owner ตัดสินใจ

พบจากการตรวจบันทึกนี้ N-03 ได้คำตอบแล้ว ส่วน N-01, N-02, N-04 และ N-05 ยังไม่มีคำตอบ และ Acceptance Criteria ข้างต้นไม่ได้ตอบแทน

| รหัส | ประเด็น | เกี่ยวข้องกับ | สถานะ |
|---|---|---|---|
| N-01 | Incident recover จริงก่อนลบ แต่ Downtime email ยังไม่ได้ส่ง: ข้อ 8 ให้ดำเนินการต่อทุก event แต่ Edge Case [R] ใน PRD §12 ไม่ส่ง Downtime email ที่ล้าสมัย | HA-05 | รอตัดสินใจ |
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
