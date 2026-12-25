# PulseWatch: Product Requirements Document (MVP)

| | |
|---|---|
| **สถานะ** | Draft v0.5, รอ Review ยังไม่ได้รับการอนุมัติ |
| **วันที่** | 2026-12-24 |
| **ฉบับก่อนหน้า** | v0.4 ใน `PRD-v0.4.md` และ v0.3 ใน `PRD.md` (เก็บไว้โดยไม่แก้ไข) |
| **ขั้นถัดไป** | เติมการตัดสินใจที่ขาด ตอบ Open Questions, Review, Approval แล้วจึงเริ่ม System Design |

## 1. วิธีอ่านเอกสารนี้

> **ความครบถ้วนของแหล่งข้อมูล:** ผู้ใช้แจ้งว่า Product Discovery มีการตัดสินใจแล้วประมาณ 70 ข้อ
> แต่บันทึกฉบับเต็มไม่อยู่ในข้อมูลที่ใช้เขียนเอกสารนี้ และค้นไม่พบใน repository v0.5 จึงยืนยันได้เฉพาะรายการที่ผู้ใช้ระบุในข้อความสั่งงาน, `README.md` และ `CLAUDE.md`
> ข้อที่เป็น [R] หรือ [O] **อาจถูกตัดสินใจไปแล้ว** และต้องเทียบกับบันทึกฉบับเต็มก่อนอนุมัติ

| ป้าย | ความหมาย |
|---|---|
| **[C]** Confirmed | ผู้ใช้ระบุไว้เอง มีแหล่งอ้างอิงในหัวข้อ 3 |
| **[R]** Recommended Default | ข้อเสนอของ AI **ยังไม่อนุมัติ** แก้หรือปฏิเสธได้ |
| **[O]** Open Question | ต้องให้ผู้ใช้ตัดสินใจ ดูหัวข้อ 5 |

เอกสารนี้ไม่ใช้ป้าย [C/R] ข้อที่มีทั้งสองส่วนจะระบุแยกว่าส่วนใดเป็น [C] พร้อม ID อ้างอิง และส่วนใดเป็น [R]
Acceptance Criteria ทุกข้อเป็น [R] จนกว่าเอกสารนี้จะได้รับการอนุมัติ

## 2. ภาพรวมผลิตภัณฑ์

PulseWatch เป็นระบบ Uptime Monitoring และ Incident Management ที่ตรวจเว็บไซต์และ API, ตรวจจับการล่มและการกลับมา, จัดการ incident และแจ้งเตือนผู้ใช้ [C]

**เป้าหมายของโปรเจกต์** [C]
- สร้าง full-stack application ที่ production-minded และใช้เป็น portfolio ได้
- ฝึก software engineering workflow, system design, backend architecture และ distributed processing

**ขอบเขตบัญชี** [C]: มีผู้ใช้ได้หลายคน แต่ละคนมี Personal Account ของตัวเอง ไม่มี team หรือ workspace ใน MVP

**กลุ่มผู้ใช้เริ่มต้น** [C] (C-36, C-37): Developer โดยเปิดให้บุคคลทั่วไปสมัครได้

**สมมติฐานเรื่องปัญหา** [R]: เจ้าของระบบมักรู้ว่าระบบล่มจากลูกค้า ไม่ใช่จากเครื่องมือของตัวเอง สมมติฐานนี้ยังไม่มีหลักฐานจากผู้ใช้จริง

**ตัวชี้วัดความสำเร็จที่เสนอ** [R]
- ผู้ใช้ใหม่สร้าง monitor แรกได้ภายใน 5 นาทีหลังยืนยันอีเมล
- ตรวจพบการล่มได้ภายในเวลาที่กำหนดใน NFR-01
- การสะดุดเพียงครั้งเดียวไม่ทำให้เกิด incident

## 3. Confirmed Requirements

หลักฐานในตารางนี้คือข้อความของผู้ใช้และไฟล์ใน repository **ไม่ใช่บันทึก Product Discovery ต้นฉบับ** ข้อความใน CLAUDE.md ที่ขัดกับคำสั่งผู้ใช้ภายหลัง (ดู CF-02 และ CF-03) ไม่ถือเป็น Confirmed

| ID | สิ่งที่ยืนยันแล้ว | แหล่งอ้างอิง |
|---|---|---|
| C-01 | ตรวจ availability ของเว็บไซต์และ API | README, CLAUDE.md |
| C-02 | เก็บ response time และ check history | CLAUDE.md |
| C-03 | ตรวจจับ downtime และ recovery | README, CLAUDE.md |
| C-04 | สร้างและจัดการ incident | README, CLAUDE.md |
| C-05 | ส่ง notification เมื่อเกิด incident | README, CLAUDE.md |
| C-06 | มี dashboard และ public status page โดย **public status page อยู่ใน MVP** | CLAUDE.md, คำสั่งแก้ไข PRD |
| C-07 | อนุญาตเฉพาะ HTTP/HTTPS และมี SSRF protection ตามหัวข้อ 9.1 | CLAUDE.md |
| C-08 | ต้องยืนยันตัวตนและตรวจสิทธิ์ที่ backend ไม่พึ่ง frontend อย่างเดียว | CLAUDE.md |
| C-09 | งานเบื้องหลังที่ทำซ้ำต้องไม่ทำให้สถานะทางธุรกิจผิด | CLAUDE.md |
| C-10 | PRD ต้องครอบคลุม SSRF, DNS Rebinding, Credential Encryption และ Rate Limiting | คำสั่งผู้ใช้ |
| C-11 | Multi-user Personal Accounts ไม่มี team หรือ workspace ใน MVP | คำสั่งแก้ไข PRD |
| C-12 | BullMQ, Transactional Outbox และเทคโนโลยีอื่น **ยังไม่ใช่ข้อสรุปสุดท้าย** | คำสั่งผู้ใช้ |
| C-13 | ต้องอนุมัติ Product Requirements ก่อนเริ่ม System Design | คำสั่งผู้ใช้ |
| C-14 | จำกัด 10 monitors ต่อบัญชี | คำสั่งแก้ไข PRD |
| C-15 | ตรวจด้วย HTTP method GET เท่านั้น | คำสั่งแก้ไข PRD |
| C-16 | สำเร็จเมื่อได้ HTTP 2xx หลังตาม redirect แล้ว | คำสั่งแก้ไข PRD |
| C-17 | ยืนยัน Down เมื่อ check แรกและ recheck อีก 2 ครั้ง ห่างกัน 30 วินาที fail ทั้งหมด หาก recheck ใดสำเร็จให้ยกเลิกการยืนยัน | คำสั่งแก้ไข v0.3 |
| C-18 | Resolve incident เมื่อ check แรกและ recheck อีก 2 ครั้ง ห่างกัน 30 วินาที สำเร็จทั้งหมด หากมีครั้งใด fail incident ยังเปิดอยู่ | คำสั่งแก้ไข v0.3 |
| C-19 | Check interval 5 นาที | คำสั่งแก้ไข PRD |
| C-20 | แจ้งเตือนทาง email และมีการตั้งค่าสำหรับ Downtime และ Recovery | คำสั่งแก้ไข PRD |
| C-21 | Uptime: Operational และ Degraded นับเป็น uptime, Down นับเป็น downtime, Paused และ Monitoring System Error ไม่นำมาคำนวณ | คำสั่งแก้ไข PRD |
| C-22 | ลบ monitor: ลบ configuration และ credential ถาวร กู้คืนไม่ได้ แต่เก็บ Incident History และ Check History ห้ามแทนด้วย Archive | คำสั่งแก้ไข v0.3 และ v0.4 |
| C-23 | Response ช้าทำให้เกิด recheck หากกลับมาปกติให้บันทึก Warning ใน Check History โดยไม่สร้าง incident หากยังช้าให้ monitor เป็น Degraded | คำสั่งแก้ไข v0.3 |
| C-24 | ไม่มี Performance Incident และไม่มี email แจ้งเรื่อง performance | คำสั่งแก้ไข v0.3 |
| C-25 | Monitor รองรับ Bearer Token, API Key และ Custom Headers ที่มีข้อจำกัดด้านความปลอดภัย | คำสั่งแก้ไข v0.3 |
| C-26 | Credential ต้องเข้ารหัสขณะจัดเก็บ (encrypted at rest) | คำสั่งแก้ไข v0.3 |
| C-27 | เข้าสู่ระบบด้วย email และ password และมีการยืนยันอีเมล | คำสั่งแก้ไข v0.3 |
| C-28 | มี Rate Limiting (ตัวเลขเป็น [R]) | คำสั่งแก้ไข v0.3 |
| C-29 | มี worker recovery และการจัดการ Monitoring System Error (รายละเอียดใน C-48 ถึง C-50) | คำสั่งแก้ไข v0.3 |
| C-30 | Pause: incident ที่เปิดอยู่ยังเป็น Open และหยุด monitoring กับ notification ชั่วคราว | คำสั่งแก้ไข v0.4 |
| C-31 | Resume: ใช้ incident เดิม ไม่สร้างซ้ำ หากยัง Down ให้ตรวจต่อ หากกลับมาปกติให้ resolve และส่ง Recovery email ตามการตั้งค่า | คำสั่งแก้ไข v0.4 |
| C-32 | เก็บ Check History 90 วัน | คำสั่งแก้ไข v0.4 |
| C-33 | เก็บ Incident History 365 วัน | คำสั่งแก้ไข v0.4 |
| C-34 | ลบบัญชี: ลบข้อมูลทั้งหมดหลังครบ 30 วัน | คำสั่งแก้ไข v0.4 |
| C-35 | ห้ามเปิดเผย secret หรือ credential | CLAUDE.md |
| C-36 | กลุ่มผู้ใช้เริ่มต้นคือ Developer | คำสั่งแก้ไข v0.5 |
| C-37 | เปิดให้บุคคลทั่วไปสมัครได้ | คำสั่งแก้ไข v0.5 |
| C-38 | HTTP timeout 10 วินาที | คำสั่งแก้ไข v0.5 |
| C-39 | Response threshold ปรับได้ต่อ monitor ค่าเริ่มต้น 5 วินาที | คำสั่งแก้ไข v0.5 |
| C-40 | ตาม redirect ได้สูงสุด 5 ครั้ง | คำสั่งแก้ไข v0.5 |
| C-41 | Forgot Password ผ่าน email | คำสั่งแก้ไข v0.5 |
| C-42 | เปลี่ยน email ต้องยืนยัน email ใหม่ก่อน | คำสั่งแก้ไข v0.5 |
| C-43 | ส่ง email notification ถึง email ที่ลงทะเบียนและยืนยันแล้วเท่านั้น | คำสั่งแก้ไข v0.5 |
| C-44 | Downtime email มี URL, error message และจำนวนครั้งที่ตรวจพบ | คำสั่งแก้ไข v0.5 |
| C-45 | แยก Downtime email กับ Recovery email และไม่ส่งซ้ำ | คำสั่งแก้ไข v0.5 |
| C-46 | เมื่อขอลบบัญชี ต้อง deactivate และหยุด monitoring, public status page และ notification ทันที ก่อนลบถาวรหลัง 30 วัน | คำสั่งแก้ไข v0.5 |
| C-47 | Public status page แสดง current status, incident history และ uptime 24h, 7d, 30d โดยใช้การคำนวณตาม C-21 และมี overall status (เนื้อหากฎดู OQ-25) | คำสั่งแก้ไข v0.5 |
| C-48 | Self-monitoring ตรวจ API, Database, Redis และ Worker | คำสั่งแก้ไข v0.5 |
| C-49 | Worker recovery ต้อง enqueue fresh checks สำหรับ active monitors ไม่ backfill และป้องกัน duplicate jobs กับ burst overload | คำสั่งแก้ไข v0.5 |
| C-50 | เมื่อ worker หยุดทำงาน ให้คง last known status และแสดง Last Checked โดยไม่เปลี่ยน monitor เป็น Down | คำสั่งแก้ไข v0.5 |

## 4. Recommended Defaults ที่สำคัญ

ทุกข้อในหัวข้อนี้เป็น [R] ส่วน RD-01 ถึง RD-05 ถูกแทนด้วย C-19, C-38, C-17, C-18 และ C-16 ตามลำดับแล้ว

| ID | ข้อเสนอ | เหตุผล | สิ่งที่ต้องแลก |
|---|---|---|---|
| RD-06 | Monitor ที่ pause นับในโควตา 10 รายการ ส่วนที่ลบแล้วไม่นับ | โควตาสะท้อน monitor ที่พร้อมกลับมาตรวจ | การสร้างและลบซ้ำทำให้ประวัติสะสมได้ จึงต้องจำกัดอัตราการสร้าง |
| RD-07 | ตรวจจากตำแหน่งเดียว | multi-region เพิ่มความซับซ้อนมาก | แยก network ของเราเสียกับเป้าหมายล่มได้ไม่สมบูรณ์ |
| RD-08 | Recheck ของ response ที่ช้ามี 1 ครั้ง ห่าง 30 วินาที | ใช้จังหวะเดียวกับ C-17 | ยืนยัน Degraded ช้าลงราว 30 วินาที |
| RD-09 | ระยะ 30 วินาทีนับจาก check ก่อนหน้าจบ | ไม่ให้ check ของ monitor เดียวกันซ้อนกัน | เวลารวมขึ้นกับ timeout |
| RD-10 | Response threshold ตั้งได้ 1 ถึง 9 วินาที | ค่าที่เท่ากับหรือเกิน timeout 10 วินาที (C-38) จะไม่มีทางทำงาน | ผู้ใช้ตั้งค่านอกช่วงนี้ไม่ได้ |
| RD-11 | Timeout และ response time นับรวมทั้ง check ตั้งแต่เริ่มจนได้ response สุดท้าย รวม redirect | ใช้ความหมายเดียวกันทั้งสองค่า | URL ที่ redirect หลายครั้งดูช้ากว่า |

### 4.1 Feature ที่ AI เสนอเพิ่ม

รายการต่อไปนี้ไม่มีหลักฐานว่าผู้ใช้ตกลงแล้ว และตัดออกได้โดยไม่กระทบ Confirmed Requirements

| Feature | อ้างอิง |
|---|---|
| Acknowledge incident และเพิ่มบันทึก | FR-09 |
| Retry email และแสดงผลการส่ง | FR-12 |
| ส่ง notification ทดสอบ | FR-17 |
| เลือก monitor ที่แสดง และปิด status page เป็นค่าเริ่มต้น | FR-18 |
| ดูประวัติของ monitor ที่ลบแล้ว | FR-20 |

## 5. Open Questions

### 5.1 ยังไม่มีคำตอบที่ยืนยันได้

หากข้อใดเคยตัดสินใจไปแล้ว ให้แทนด้วยคำตอบเดิม ไม่จำเป็นต้องตัดสินใจใหม่

| ID | คำถาม | ทำไมสำคัญ | ข้อเสนอของ AI (ยังไม่อนุมัติ) |
|---|---|---|---|
| **OQ-21** | ลบ monitor ขณะ incident ยัง Open แล้ว incident ควรเป็นอย่างไร: (A) ปิดด้วยเหตุผล "monitor deleted" (B) คงเป็น Open (C) ไม่ให้ลบจนกว่าจะ resolved | หลังลบไม่มี check ที่จะ resolve ได้อีก แบบ B จึงค้าง Open ตลอดและอาจไม่เริ่มนับ retention ส่วน C ทำให้ลบ monitor ของระบบที่เลิกใช้แล้วไม่ได้ | A โดยไม่ถือเป็น recovery และไม่ส่ง Recovery email |
| **OQ-22** | แก้ URL ขณะ incident ยัง Open แล้ว incident ควรเป็นอย่างไร | v0.3 เสนอให้ปิดเอง ซึ่งเป็นการปิดนอกเงื่อนไข C-18 | คง incident เดิมไว้ และให้ URL ใหม่ผ่านการยืนยัน recovery ตาม C-18 |
| **OQ-25** | กฎ overall status ของ public status page คืออะไร | ผู้ใช้แจ้งว่าเคยตกลงแล้ว แต่**ไม่พบเนื้อหากฎ** จึงต้องการคำตอบเดิม ไม่ใช่การตัดสินใจใหม่ | หากหากฎเดิมไม่พบ: มี Down = "Major Outage" เมื่อล่มทุก monitor หรือ "Partial Outage" เมื่อล่มบางส่วน, ไม่มี Down แต่มี Degraded = "Degraded", นอกนั้น = "Operational" โดยไม่นับ Paused |
| **OQ-23** | รายละเอียดที่เหลือของ status page: จำนวนหน้าต่อบัญชีและลิงก์, การเลือก monitor, การแสดง URL กับสาเหตุของ incident, การแสดง Paused และช่วงที่ระบบตรวจไม่ได้ | เนื้อหาหลักยืนยันแล้ว (C-47) แต่ข้อมูลเหล่านี้กำหนดว่าอะไรเปิดเผยต่อสาธารณะ | หนึ่งหน้าต่อบัญชี, ผู้ใช้เลือก monitor, แสดงเวลาและสถานะของ incident แต่ไม่แสดง URL หรือ error |
| **OQ-24** | รายละเอียดที่เหลือของ self-monitoring: เกณฑ์ที่ถือว่าผิดปกติ, ผู้รับแจ้งและช่องทาง | สิ่งที่ตรวจยืนยันแล้ว (C-48) แต่หากไม่มีผู้รับแจ้ง การตรวจก็ไม่ช่วย | แจ้งผู้ดูแลระบบผ่านช่องทางที่ไม่พึ่งส่วนที่ล่ม |
| **OQ-20** | ระหว่าง 30 วันหลัง deactivate ผู้ใช้ยกเลิกการลบได้หรือไม่ และใช้ email เดิมสมัครใหม่ได้หรือไม่ | C-46 ยืนยันการหยุดทันทีแล้ว แต่ไม่ได้ระบุว่า 30 วันมีไว้ให้กู้คืนบัญชีหรือไม่ | ยกเลิกได้หลังยืนยันตัวตน และ email เดิมสมัครใหม่ได้หลังลบถาวร |
| **OQ-19** | 365 วันของ incident นับจากเวลาเปิดหรือเวลา resolve | นับจากเวลาเปิดอาจลบ incident ที่ยังไม่จบ | นับจากเวลา resolve |
| **OQ-16** | Monitor ออกจาก Degraded กลับเป็น Operational เมื่อใด | C-23 ระบุเฉพาะขาเข้า | เมื่อ check ปกติและ recheck 1 ครั้งปกติด้วย |
| **OQ-17** | อนุญาตให้ใช้ credential กับ URL แบบ HTTP หรือไม่ | HTTP ไม่เข้ารหัส credential ระหว่างส่ง ดู CF-13 | ไม่อนุญาต ต้องใช้ HTTPS เมื่อมี credential หรือ custom header |
| **OQ-18** | ผู้ใช้ดูประวัติของ monitor ที่ลบแล้วได้หรือไม่ | C-22 บอกให้เก็บ แต่ไม่ได้ระบุการเข้าถึง หากดูไม่ได้ การเก็บก็ไม่มีประโยชน์ต่อผู้ใช้ | ดูได้แบบอ่านอย่างเดียวภายในช่วง retention |
| **OQ-13** | ช่วงยืนยันก่อนครบ 3 ครั้ง (ไม่เกิน 90 วินาที) นับเป็น uptime หรือ downtime เมื่อยืนยัน Down แล้ว | ทำให้ตัวเลข uptime และเวลาเริ่ม incident ต่างกัน | นับย้อนไปถึง check แรกของชุด (BR-03) |
| **OQ-14** | การตั้งค่า email Downtime และ Recovery อยู่ระดับบัญชีหรือ monitor และค่าเริ่มต้นคืออะไร | กำหนดว่าใครได้รับอะไร | แยกเปิดปิดสองประเภทต่อ monitor และเปิดทั้งคู่เป็นค่าเริ่มต้น |
| **OQ-15** | เป้าหมายที่ถูก SSRF policy บล็อกระหว่างใช้งานจัดเป็นสถานะใด | ไม่ใช่ความผิดพลาดของ PulseWatch และไม่ใช่หลักฐานว่าเว็บล่ม | แสดงเหตุผล "blocked by security policy" และไม่นำมาคำนวณ uptime |
| **OQ-07** | ผู้ใช้สร้างหรือ resolve incident เองได้หรือไม่ | "Create and manage incidents" ใน CLAUDE.md ไม่ได้ระบุว่าใครทำ | ระบบทำเท่านั้น |

### 5.2 ปิดแล้ว

| ID | คำตอบ | อ้างอิง |
|---|---|---|
| OQ-01 | Developer | C-36 |
| OQ-02 | Personal Accounts หลายผู้ใช้ ไม่มี team หรือ workspace | C-11 |
| OQ-03 | ลบ configuration ถาวร กู้คืนไม่ได้ และเก็บประวัติ | C-22 |
| OQ-04 | Public status page อยู่ใน MVP | C-06 |
| OQ-05 | แจ้งเตือนทาง email | C-20 |
| OQ-06 | รองรับ Bearer Token, API Key และ Custom Headers | C-25, C-26 |
| OQ-08 | Check History 90 วัน และ Incident History 365 วัน | C-32, C-33 |
| OQ-09 | Email และ password พร้อมยืนยันอีเมล | C-27 |
| OQ-10 | เปิดให้บุคคลทั่วไปสมัคร | C-37 |
| OQ-11 | ปรับได้ต่อ monitor ค่าเริ่มต้น 5 วินาที | C-39 |
| OQ-12 | Recheck ห่างกัน 30 วินาที | C-17, C-18 |
| OQ-20 (บางส่วน) | Deactivate และหยุดทุกอย่างทันที แล้วลบถาวรหลัง 30 วัน | C-34, C-46 |
| OQ-23 (บางส่วน) | เนื้อหาหลักและช่วง uptime ของ status page | C-47 |
| OQ-24 (บางส่วน) | สิ่งที่ตรวจ, worker recovery และการแสดงผลเมื่อ worker หยุด | C-48, C-49, C-50 |

## 6. ความขัดแย้งที่ตรวจพบ

| ID | ความขัดแย้ง | ทางเลือกและข้อเสนอ | สถานะ |
|---|---|---|---|
| **CF-01** | **Monitor Deletion กับ Incident History Retention:** configuration หายถาวร แต่ประวัติต้องยังเข้าใจได้ว่าเป็นของอะไร | ใช้ C-22 โดยประวัติอยู่ตาม C-32 และ C-33 ผลกระทบต่อข้อมูลอยู่ใน DC-01 | กฎปิดแล้ว, DC-01 และ OQ-21 ยังเปิด |
| **CF-02** | CLAUDE.md กำหนด workspace isolation แต่ C-11 ไม่มี workspace ใน MVP | PRD ใช้ C-11 และบังคับ isolation ระดับ **บัญชี** เสนอให้ปรับ CLAUDE.md ให้ตรงกัน | ต้องอนุมัติการแก้ CLAUDE.md |
| **CF-03** | CLAUDE.md ระบุ BullMQ และ Outbox แต่ผู้ใช้บอกว่ายังไม่สรุป | PRD ระบุเฉพาะผลลัพธ์ที่ต้องการ เช่น "ไม่สูญหาย" และควรปรับ CLAUDE.md หลัง System Design | รอ System Design |
| **CF-04** | ต้องครบ 3 ครั้ง แต่ interval 5 นาที | Recheck ห่างกัน 30 วินาทีตาม C-17 และ C-18 | ปิดแล้ว |
| **CF-05** | Check History อยู่ 90 วัน จึงคำนวณ uptime ย้อนหลังนานกว่านั้นไม่ได้ | ช่วง uptime ยาวสุด 30 วัน (C-47, FR-13) จึงไม่ต้องมีสรุปรายวันตามที่ v0.3 เสนอ | ปิดแล้ว |
| **CF-06** | Status page เป็นสาธารณะ (C-06) แต่ URL และ error ของ monitor เป็นข้อมูลภายใน | เสนอให้แสดงเฉพาะชื่อสาธารณะ สถานะ และ uptime ไม่แสดง URL หรือ error | OQ-23 |
| **CF-07** | Block private IP ทำให้ตรวจระบบภายในองค์กรไม่ได้ | ยอมรับเป็นข้อจำกัด เพราะ SSRF protection ได้รับการยืนยันแล้ว | จาก C-07 |
| **CF-08** | C-45 ห้ามส่งซ้ำ แต่หากผู้ให้บริการ email รับแล้วและตอบกลับไม่ถึงเรา ระบบไม่มีทางรู้แน่ว่าควร retry หรือไม่ | PulseWatch ต้องไม่สั่งส่งซ้ำจาก retry, restart หรืองานซ้ำของตัวเอง กรณีผลไม่แน่ชัดต้องเลือกว่ายอมหายหรือยอมซ้ำ เสนอให้ไม่ส่งซ้ำตาม C-45 และแสดงว่า "ไม่ทราบผลการส่ง" | [R] |
| **CF-09** | Degraded มีเงื่อนไขขาเข้าและ threshold แล้ว (C-23, C-39) แต่ยังไม่มีเงื่อนไขขาออก | ดูข้อเสนอใน OQ-16 | OQ-16 |
| **CF-10** | การนับเวลาล่มย้อนไปถึง fail แรก (BR-03) ขัดกับการแสดงสถานะเดิมก่อนยืนยัน ตัวเลข uptime จึงเปลี่ยนย้อนหลังได้ไม่เกิน 90 วินาที | นับย้อนหลังแล้วปรับตัวเลข หรือเริ่มนับเมื่อยืนยัน | OQ-13 |
| **CF-11** | v0.1 รวมเป้าหมายที่ถูก SSRF บล็อกไว้กับความผิดพลาดของระบบ แต่ชื่อ Monitoring System Error สื่อเฉพาะอย่างหลัง | แยกเหตุผลให้ผู้ใช้เห็น | OQ-15 |
| **CF-12** | v0.4 เสนอ email สรุปการล่มและ recovery ฉบับเดียว ซึ่งขัดกับการแยก email (C-45) | ถอนข้อเสนอ และใช้ email แยกประเภทเสมอ | ปิดแล้ว |
| **CF-13** | รองรับ URL แบบ HTTP (C-07) และ credential (C-25) พร้อมกัน ทำให้ credential ถูกส่งแบบไม่เข้ารหัส ซึ่ง encryption at rest (C-26) ไม่ช่วย | บังคับ HTTPS เมื่อมี credential หรือยอมรับพร้อมคำเตือน | OQ-17 |
| **CF-14** | ตาม redirect (C-16) แต่ไม่ควรส่ง credential ข้าม origin (SEC-19) endpoint ที่ redirect ข้าม origin อาจตอบ 401 และถูกนับเป็น fail | ให้ความปลอดภัยมาก่อน และแสดงสาเหตุให้ผู้ใช้แก้ URL | [R] |
| **CF-15** | การยกเลิกเมื่อ recheck ใดสำเร็จ (C-17) ลด false alarm แต่ระบบที่ล่มเป็นช่วง ๆ อาจไม่เกิด incident เลย | ยอมรับตาม C-17 โดย Check History ยังแสดง fail ทุกครั้ง | ข้อจำกัดที่ยอมรับจาก C-17 |
| **CF-16** | Pause ทำให้ incident เป็น Open (C-30) แต่ช่วง Paused ไม่นับใน uptime (C-21) ระยะเวลา incident จึงยาวกว่าเวลา Down ใน uptime ได้ | แสดงช่วง pause ใน timeline เพื่ออธิบายส่วนต่าง (BR-27) | [R] |
| **CF-17** | Incident อยู่ 365 วัน แต่ Check History อยู่ 90 วัน incident เก่าจึงไม่มี check เป็นหลักฐาน | Incident ต้องมีเวลาและสาเหตุสรุปในตัวเอง (BR-25) | [R] |
| **CF-18** | เก็บประวัติหลังลบ monitor (C-22) แต่ลบบัญชีต้องลบทุกอย่าง (C-34) | การลบบัญชีมีผลเหนือ retention ทุกแบบ เพราะ C-34 ระบุ "ข้อมูลทั้งหมด" | ปิดแล้ว |
| **CF-19** | Pause ที่ไม่ resume ทำให้ incident ค้าง Open ไม่มีกำหนด | ไม่ลบ incident ที่ Open ตาม retention และแสดงให้ชัดว่า monitor ถูก pause | [R] |
| **CF-20** | C-48 ระบุ Redis แต่ C-12 ยังไม่สรุปเทคโนโลยี | คง C-48 ตามที่ยืนยัน โดย PRD ไม่ถือว่านี่คือการเลือก BullMQ หรือ architecture หาก System Design ไม่ใช้ Redis ต้องกลับมาแก้ C-48 | ต้องยืนยันใน System Design |
| **CF-21** | ตอน worker หยุด ต้องแสดง last known status (C-50) แต่ uptime ต้องไม่นับช่วง Monitoring System Error (C-21) | แยกสองเรื่อง: **สถานะที่แสดง** คงค่าเดิมพร้อม Last Checked ส่วน **ช่วงเวลา** ที่ไม่มีผลตรวจจัดเป็น Monitoring System Error และไม่นำไปคำนวณ | [R] การตีความ |
| **CF-22** | Downtime email ต้องมี URL และ error message (C-44) แต่ query string อาจมี secret (C-35) | แสดง URL โดยปิดบังค่าใน query string และกรอง credential ออกจาก error message | [R] |
| **CF-23** | เปิดให้ทุกคนสมัคร (C-37) พร้อมให้ตั้ง URL และ header เอง (C-25) ทำให้ใช้ PulseWatch ยิงเว็บผู้อื่นได้ | ยืนยัน email ก่อนสร้าง monitor และจำกัดตาม SEC-21, SEC-23, SEC-34 | [R] |

### 6.1 Design Concerns ที่ยังไม่แก้

หัวข้อนี้ระบุปัญหาให้ System Design ตัดสินใจ ไม่ได้เสนอ database schema

| ID | ประเด็น | สิ่งที่ design ต้องตอบ |
|---|---|---|
| **DC-01** | ประวัติต้องอยู่ต่อหลัง configuration ถูกลบ (C-22) | ประวัติอ้างอิง monitor ที่ไม่มีแล้วอย่างไรโดยไม่ถูกลบตาม, ต้องเก็บข้อมูลใด เช่น ชื่อหรือ URL ณ เวลานั้น, และตรวจความเป็นเจ้าของจากอะไร |
| **DC-02** | URL ที่เก็บในประวัติอาจมีข้อมูลลับใน query string | เก็บ URL ทั้งหมด บางส่วน หรือเฉพาะ host |
| **DC-03** | การลบเกิดพร้อมกับ check, recheck หรือ email ที่ค้างอยู่ | ป้องกันผลที่มาช้าไม่ให้สร้าง incident หรือข้อมูลของ monitor ที่ลบแล้ว |
| **DC-04** | Credential ต้องหายไปพร้อม configuration | การลบครอบคลุมสำเนาในงานที่ค้างและ backup อย่างไร |
| **DC-05** | ชุด recheck ข้ามช่วงที่ worker หยุดทำงานได้ | จดจำความคืบหน้าและตัดสินว่าชุดเดิมเก่าเกินไปเมื่อใด (BR-12) |
| **DC-06** | ลบข้อมูลทั้งหมดหลัง 30 วัน (C-34) | ครอบคลุมประวัติของ monitor ที่ลบไปก่อน, log, งานที่ค้าง และ backup อย่างไร |
| **DC-07** | Pause และ resume เกิดพร้อมกับ check, การยืนยัน หรือ email ที่ค้าง | ป้องกันผลเก่าไม่ให้ resolve incident หรือส่ง email ผิดจังหวะ |
| **DC-08** | Self-monitoring ต้องแจ้งได้แม้ Database, Redis หรือ worker ล่ม (C-48) | ส่วนที่ตรวจต้องไม่พึ่งส่วนที่ถูกตรวจอย่างไร |
| **DC-09** | Fresh checks หลัง worker recovery (C-49) | รับรู้ว่า worker กลับมาแล้วอย่างไร, ป้องกัน job ซ้ำจากหลาย worker และกระจายภาระอย่างไร |
| **DC-10** | ไม่ส่ง email ซ้ำ (C-45) | จดจำการส่งต่อ incident และประเภทอย่างไรเมื่อ process หยุดกลางคัน |

### 6.2 ความครบถ้วนของ Public Status Page และ Self-Monitoring

คอลัมน์ "ไม่พบหลักฐาน" คือสิ่งที่อาจตัดสินใจแล้วใน Product Discovery แต่ยืนยันไม่ได้

| หัวข้อ | Confirmed | Recommended | ไม่พบหลักฐาน |
|---|---|---|---|
| **Public Status Page** | อยู่ใน MVP (C-06), current status, incident history, uptime 24h/7d/30d (C-47), สูตร uptime (C-21), หยุดเมื่อ deactivate บัญชี (C-46) | FR-18, BR-19, CF-06 | เนื้อหากฎ overall status (OQ-25) และรายละเอียดใน OQ-23 |
| **Self-Monitoring** | ตรวจ API, Database, Redis, Worker (C-48), fresh checks (C-49), last known status และ Last Checked (C-50) | BR-12, NFR-05, NFR-07, NFR-10 | เกณฑ์ผิดปกติ ผู้รับแจ้งและช่องทาง (OQ-24) |

## 7. Workflows และ Business Rules

### 7.1 Workflow หลัก

ขั้นตอนที่มี C-xx เป็น [C] ส่วนที่เหลือเป็น [R]

1. ผู้ใช้สมัคร ยืนยันอีเมล และสร้าง monitor
2. ระบบตรวจตาม interval และบันทึกผล
3. เมื่อ fail ระบบ recheck อีก 2 ครั้ง ห่างกัน 30 วินาที หาก fail ทั้งหมดจะเปิด incident และส่ง Downtime email ตามการตั้งค่า หากครั้งใดสำเร็จจะยกเลิกการยืนยัน (C-17, C-20)
4. ผู้ใช้ acknowledge และเพิ่มบันทึกได้
5. ขณะ Down เมื่อ check สำเร็จ ระบบ recheck อีก 2 ครั้ง ห่างกัน 30 วินาที หากสำเร็จทั้งหมดจะ resolve incident และส่ง Recovery email ตามการตั้งค่า หากครั้งใด fail incident ยัง Open และรอ check รอบถัดไป (C-18, C-20)
6. เมื่อสำเร็จแต่ช้า ระบบ recheck แล้วบันทึก Warning หรือเปลี่ยนเป็น Degraded โดยไม่เปิด incident และไม่ส่ง email (C-23, C-24)

**Pause และ Resume ขณะมี incident**

1. ผู้ใช้ pause: หยุด monitoring และ notification โดย incident ยัง Open (C-30)
2. ผู้ใช้ resume: ใช้ incident เดิม และตรวจทันทีโดยไม่รอรอบ 5 นาที (C-31, การตรวจทันทีเป็น [R])
3. ถ้ายัง fail: ตรวจต่อตามปกติ ไม่สร้าง incident ใหม่ (C-31)
4. ถ้าสำเร็จ: ยืนยัน recovery ตาม C-18 แล้ว resolve และส่ง Recovery email ตามการตั้งค่า (C-31)

**ลบ monitor**

1. ผู้ใช้ยืนยันการลบหลังเห็นว่ากู้คืนไม่ได้
2. หากมี incident ที่ Open พฤติกรรมขึ้นกับ OQ-21
3. ลบ configuration และ credential ถาวร โดยเก็บ Incident History และ Check History (C-22)

**ลบบัญชี**

1. ผู้ใช้ขอลบบัญชี ระบบ deactivate และหยุด monitoring, public status page และ notification ทันที (C-46)
2. หลังครบ 30 วัน ลบข้อมูลทั้งหมด (C-34) การยกเลิกระหว่างรอขึ้นกับ OQ-20

**Worker หยุดและกลับมา**

1. Worker หยุด: คง last known status แสดง Last Checked และไม่เปลี่ยนเป็น Down (C-50)
2. Self-monitoring ตรวจพบความผิดปกติ (C-48) การแจ้งขึ้นกับ OQ-24
3. Worker กลับมา: enqueue fresh check หนึ่งครั้งต่อ active monitor โดยไม่ backfill และกระจายภาระ (C-49)

### 7.2 สถานะ

ชื่อ Operational, Degraded, Down, Paused และ Monitoring System Error มาจาก C-21 ส่วน Pending และพฤติกรรมที่ไม่ได้ระบุใน C-17, C-18 หรือ C-23 เป็น [R] **Warning เป็นผลใน Check History ไม่ใช่สถานะของ monitor**

**Monitor**

| สถานะ | ความหมาย |
|---|---|
| Pending | ยังไม่มีผลตรวจที่สรุปได้ |
| Operational | ใช้งานได้ รวมถึงช่วงที่กำลังยืนยันว่าล่มหรือช้า (การนับเวลาช่วงยืนยันว่าล่มขึ้นกับ OQ-13) |
| Degraded | ใช้งานได้ แต่ response ยังช้ากว่า threshold ของ monitor หลัง recheck (C-23, C-39) |
| Down | Fail ครบทั้ง check แรกและ recheck 2 ครั้ง และยังไม่ผ่านการยืนยัน recovery |
| Monitoring System Error | ช่วงที่ PulseWatch ตรวจไม่ได้เพราะปัญหาของระบบเอง ใช้แยกเวลาออกจาก uptime ส่วนสถานะที่แสดงยังเป็น last known status พร้อม Last Checked (C-21, C-50, CF-21) |
| Paused | ผู้ใช้หยุดการตรวจ incident ที่เปิดอยู่ยังเป็น Open (C-30) |

**Incident** [R]: Open → Acknowledged → Resolved หรือ Open → Resolved โดยตรง Resolved เป็นสถานะสุดท้าย การล่มครั้งใหม่เปิด incident ใหม่

### 7.3 Business Rules

| ID | กฎ | ป้าย |
|---|---|---|
| BR-01 | หนึ่ง monitor มี incident ที่ยังไม่ resolved ได้ไม่เกินหนึ่งรายการ | [R] |
| BR-02 | เปิด incident เมื่อครบเงื่อนไข C-17 และระบบ resolve อัตโนมัติเมื่อครบเงื่อนไข C-18 เท่านั้น | [C] C-17, C-18 (OQ-21 และ OQ-22 อาจเพิ่มข้อยกเว้น) |
| BR-03 | เวลาเริ่มล่มคือเวลาของ check แรกที่ fail ในชุดที่ยืนยัน และเวลาสิ้นสุดคือเวลาของ check แรกที่สำเร็จในชุดที่ยืนยัน recovery | [R], OQ-13 |
| BR-04 | Acknowledge ไม่ทำให้ incident ถูก resolve และไม่หยุดการตรวจ | [R] |
| BR-05 | Pause ขณะมี incident เปิดอยู่: incident ยังเป็น Open และหยุด monitoring กับ notification ชั่วคราว | [C] C-30 |
| BR-06 | Uptime % = (Operational + Degraded) ÷ (Operational + Degraded + Down) คิดตามเวลา โดยไม่รวม Paused และ Monitoring System Error | [C] C-21, [R] การคิดตามเวลา |
| BR-07 | Monitoring System Error ต้องไม่ถูกนับเป็น downtime | [C] C-21 |
| BR-08 | ผลตรวจที่มาช้าหรือซ้ำต้องไม่ย้อนสถานะหรือสร้าง incident ซ้ำ | [C] C-09 |
| BR-09 | แก้ URL ของ monitor แล้วให้เริ่มยืนยันใหม่ และผลของ URL เดิมที่ยังค้างต้องไม่มีผล ส่วน incident ที่เปิดอยู่ขึ้นกับ OQ-22 | [R] |
| BR-10 | เวลาทั้งหมดอ้างอิง UTC และแสดงตาม timezone ของผู้ใช้ | [R] |
| BR-11 | Pending ไม่นำมาคำนวณ uptime และหากไม่มีข้อมูลให้แสดง "ไม่มีข้อมูล" ไม่ใช่ 100% | [R] |
| BR-12 | Monitoring System Error ไม่นับเป็น fail หรือสำเร็จ ชุดยืนยันที่ค้างตอน worker หยุดให้ทิ้ง และ fresh check เป็น check แรกของชุดใหม่ | [R], DC-05 |
| BR-13 | Check ที่ได้ 2xx แต่ช้า นับเป็นสำเร็จ จึงยกเลิกการยืนยันว่าล่มและใช้ resolve incident ได้ จากนั้นประเมินความช้าตาม C-23 | [R] |
| BR-14 | การปิด email ไม่กระทบการสร้างหรือ resolve incident | [R] |
| BR-15 | Response ช้า → recheck: ปกติ = บันทึก Warning และสถานะไม่เปลี่ยน, ยังช้า = Degraded ทั้งสองกรณีไม่มี incident และ email | [C] C-23, C-24 |
| BR-16 | หาก recheck ของ response ที่ช้า fail ให้ถือเป็น check แรกของการยืนยันว่าล่ม | [R] |
| BR-17 | การลบ monitor ลบ configuration และ credential ถาวร หยุดการตรวจ และกู้คืนไม่ได้ แต่ Incident History และ Check History ยังอยู่ | [C] C-22 |
| BR-18 | สร้าง monitor ใหม่ด้วย URL เดิมไม่เชื่อมกับประวัติของ monitor ที่ลบ | [R] |
| BR-19 | Monitor ที่ลบแล้วหายจาก dashboard และ public status page ทันที | [R] |
| BR-20 | 401 หรือ 403 จาก credential ที่ผิดหรือหมดอายุนับเป็น fail และแสดงสาเหตุที่อาจเกี่ยวกับ credential | [C] นับเป็น fail ตาม C-16, [R] การแสดงสาเหตุ |
| BR-21 | Resume ขณะมี incident เปิดอยู่: ใช้ incident เดิม ไม่สร้างซ้ำ หากยัง Down ให้ตรวจต่อ หากกลับมาปกติให้ resolve และส่ง Recovery email ตามการตั้งค่า | [C] C-31 |
| BR-22 | หลัง resume monitor เป็น Pending จนได้ผลแรก หากมี incident เปิดอยู่และผลแรก fail ให้กลับเป็น Down ทันทีโดยไม่ส่ง Downtime email ซ้ำ หากสำเร็จให้เป็น Down จนยืนยันครบตาม C-18 | [R] |
| BR-23 | Pause ยกเลิกชุดยืนยันที่ค้างอยู่ ส่วน email ที่ยังไม่ได้ส่งให้พักไว้และประเมินใหม่หลัง resume | [R] |
| BR-24 | เก็บ Check History 90 วัน และ Incident History 365 วัน | [C] C-32, C-33, จุดเริ่มนับของ incident ดู OQ-19 |
| BR-25 | Retention ใช้เกณฑ์เดียวกันกับ monitor ที่ลบแล้ว ไม่ลบ incident ที่ยัง Open และ incident ต้องมีเวลากับสาเหตุสรุปในตัวเอง | [R] |
| BR-26 | หลังครบ 30 วันจากการขอลบบัญชี ให้ลบข้อมูลทั้งหมด รวมถึงประวัติที่ยังไม่ครบ retention | [C] C-34, [R] เริ่มนับจากวันที่ขอ |
| BR-27 | ระยะเวลา incident นับต่อเนื่องระหว่าง pause และ timeline แสดงเวลาที่ pause กับ resume | [R] |
| BR-28 | ลบ monitor ขณะมี incident เปิดอยู่ | [O] OQ-21 |
| BR-29 | ส่ง notification ถึง email ที่ลงทะเบียนและยืนยันแล้วเท่านั้น | [C] C-43 |
| BR-30 | Downtime และ Recovery เป็น email แยกกัน ไม่ส่งซ้ำ คือไม่เกินหนึ่งฉบับต่อประเภทต่อ incident | [C] C-20, C-45, กรณีผลการส่งไม่แน่ชัดดู CF-08 |
| BR-31 | Downtime email มี URL, error message และจำนวนครั้งที่ตรวจพบ ซึ่งเท่ากับ 3 ตอนยืนยัน Down ตาม C-17 | [C] C-44, [R] ชื่อ monitor, เวลาเริ่ม, ลิงก์ และการปิดบังค่า (CF-22) |
| BR-32 | Recovery email มีชื่อ monitor, URL, เวลาที่กลับมา และระยะเวลาที่ล่ม | [R] |
| BR-33 | ขอลบบัญชีแล้ว deactivate และหยุด monitoring, public status page และ notification ทันที | [C] C-46 |
| BR-34 | Public status page แสดง current status, incident history และ uptime 24h, 7d, 30d ตามสูตร BR-06 | [C] C-21, C-47 |
| BR-35 | กฎ overall status | [O] OQ-25 |
| BR-36 | Self-monitoring ตรวจ API, Database, Redis และ Worker | [C] C-48 |
| BR-37 | หลัง worker กลับมา enqueue fresh check หนึ่งครั้งต่อ active monitor ไม่ backfill ไม่มี job ซ้ำ และไม่เกิด burst overload | [C] C-49, [R] active หมายถึงไม่ถูก pause หรือลบ และบัญชีไม่ถูก deactivate |
| BR-38 | Worker หยุด: คง last known status และแสดง Last Checked ไม่เปลี่ยนเป็น Down และไม่เปิด incident จากการหยุดนั้น | [C] C-50 |
| BR-39 | Email ใหม่ใช้ได้หลังยืนยันแล้วเท่านั้น | [C] C-42, [R] ระหว่างรอใช้และแจ้งเตือนไปที่ email เดิม |
| BR-40 | Response ช้าหมายถึง response time เกิน threshold ของ monitor ซึ่งมีค่าเริ่มต้น 5 วินาที | [C] C-39, [R] ช่วงค่าตาม RD-10 |
| BR-41 | Check fail เมื่อเกิน 10 วินาที หรือ redirect เกิน 5 ครั้ง | [C] C-38, C-40, [R] การนับเวลาตาม RD-11 |

## 8. Functional Requirements

ลำดับ: **M** = ต้องมีใน MVP, **S** = ควรมี, **?** = ขึ้นกับ Open Question ลำดับทั้งหมดเป็น [R]

| ID | Requirement | ลำดับ | ป้าย |
|---|---|---|---|
| FR-01 | บุคคลทั่วไปสมัครและเข้าสู่ระบบด้วย email และ password, ยืนยัน email, Forgot Password ผ่าน email และออกจากระบบ | M | [C] C-27, C-37, C-41, [R] ออกจากระบบ |
| FR-02 | เข้าถึงข้อมูลได้เฉพาะใน Personal Account ของตน | M | [C] C-08, C-11 |
| FR-03 | สร้าง ดู และแก้ไข monitor ได้ไม่เกิน 10 monitors ต่อบัญชี | M | [C] C-14 สำหรับโควตา, [R] รายละเอียดการแก้ไข |
| FR-04 | ลบ monitor ถาวรหลังผู้ใช้ยืนยัน โดยแจ้งว่ากู้คืนไม่ได้และประวัติจะยังอยู่ | M | [C] C-22, [R] ขั้นตอนยืนยัน |
| FR-05 | ตรวจ HTTP/HTTPS ด้วย GET เท่านั้น ทุก 5 นาที ตาม redirect และถือว่า 2xx สุดท้ายคือสำเร็จ | M | [C] C-07, C-15, C-16, C-19, C-38, C-40 |
| FR-06 | บันทึกเวลา ผลลัพธ์ status code, response time และประเภท error ของทุก check โดยไม่เก็บ response body | M | [C] C-02 สำหรับ response time และประวัติ, [R] รายการข้อมูลและการไม่เก็บ body |
| FR-07 | ยืนยัน Down และ recovery ด้วย check แรกและ recheck 2 ครั้ง ห่างกัน 30 วินาที | M | [C] C-17, C-18 |
| FR-08 | เปิดและ resolve incident อัตโนมัติ | M | [C] C-04, C-17, C-18 |
| FR-09 | Acknowledge incident, เพิ่มบันทึก และดู timeline | M | [C] C-04 สำหรับการจัดการ incident, [R] acknowledge, บันทึก และ timeline |
| FR-10 | สร้าง incident ด้วยตนเอง | ? | OQ-07 |
| FR-11 | ส่ง Downtime email และ Recovery email แยกกันตามการตั้งค่า ถึง email ที่ยืนยันแล้ว มีเนื้อหาตาม BR-31 และไม่ส่งซ้ำ | M | [C] C-20, C-43, C-44, C-45, ระดับการตั้งค่า OQ-14 |
| FR-12 | Retry เมื่อทราบแน่ว่าส่งไม่สำเร็จ และแสดงผลการส่งใน incident timeline | M | [R] |
| FR-13 | Dashboard แสดงสถานะปัจจุบัน incident ที่เปิดอยู่ และ uptime 24 ชั่วโมง, 7 วัน และ 30 วัน | M | [C] C-06 สำหรับ dashboard, [R] ข้อมูลและช่วงเวลา |
| FR-14 | หน้า monitor แสดงกราฟ response time และ check history | M | [C] C-02 สำหรับข้อมูล, [R] รูปแบบหน้าจอ |
| FR-15 | Public status page แสดง overall status, current status, incident history และ uptime 24h, 7d, 30d | M | [C] C-06, C-47, กฎ OQ-25, รายละเอียด OQ-23 |
| FR-18 | Status page เป็นแบบอ่านอย่างเดียว ปิดเป็นค่าเริ่มต้น และผู้ใช้เลือก monitor ที่แสดง | M | [R] |
| FR-16 | ตั้งค่า Bearer Token, API Key และ Custom Headers ให้ monitor ตามข้อจำกัดในหัวข้อ 9.2 | M | [C] C-25 |
| FR-17 | ส่ง notification ทดสอบ | S | [R] |
| FR-19 | ตั้ง response threshold ต่อ monitor (ค่าเริ่มต้น 5 วินาที) ตรวจจับ response ที่ช้า บันทึก Warning และตั้งสถานะ Degraded | M | [C] C-23, C-24, C-39 |
| FR-20 | ดูประวัติของ monitor ที่ลบแล้ว | ? | OQ-18 |
| FR-21 | คง last known status พร้อม Last Checked เมื่อ worker หยุด และสร้าง fresh checks เมื่อกลับมา | M | [C] C-49, C-50 |
| FR-22 | Pause และ resume monitor โดยรักษา incident เดิม | M | [C] C-30, C-31 |
| FR-23 | ลบ Check History และ Incident History ที่ครบ retention | M | [C] C-32, C-33 |
| FR-24 | ขอลบบัญชี: deactivate และหยุดทุกอย่างทันที แล้วลบข้อมูลทั้งหมดหลังครบ 30 วัน | M | [C] C-34, C-46, การยกเลิก OQ-20 |
| FR-25 | เปลี่ยน email โดยยืนยัน email ใหม่ก่อน | M | [C] C-42 |
| FR-26 | Self-monitoring สำหรับ API, Database, Redis และ Worker | M | [C] C-48, การแจ้ง OQ-24 |

**ไม่อยู่ใน MVP** [C] (C-07, C-11, C-15, C-22, C-24): team, workspace, การกู้คืน monitor ที่ลบ, Performance Incident, email แจ้งเรื่อง performance, HTTP method อื่นนอกจาก GET และ protocol อื่นนอกจาก HTTP/HTTPS

**ข้อเสนอสิ่งที่ไม่อยู่ใน MVP** [R]: billing, multi-region checks, browser checks, SMS และโทรศัพท์, on-call schedule และ escalation, maintenance window, custom domain สำหรับ status page, public API, mobile app, การตรวจระบบใน private network

## 9. Security Requirements

### 9.1 SSRF และ DNS Rebinding

ใช้กับ monitor URL, ทุก redirect และ outbound webhook ที่ผู้ใช้กำหนด หากมีในอนาคต

| ID | Requirement | ป้าย |
|---|---|---|
| SEC-01 | อนุญาตเฉพาะ `http` และ `https` | [C] C-07 |
| SEC-02 | ปฏิเสธ URL ที่มี username หรือ password และอนุญาตเฉพาะ port 80, 443, 8080 และ 8443 | [R] |
| SEC-03 | Block localhost, loopback, private, link-local, reserved และ cloud metadata endpoints | [C] C-07 |
| SEC-04 | SEC-03 ต้องครอบคลุม IPv4, IPv6, IPv4-mapped IPv6 และการเขียน IP รูปแบบอื่น เช่น เลขฐานสิบ รวมถึงที่อยู่ภายในของ PulseWatch | [R] |
| SEC-05 | ตรวจผล DNS ก่อนเชื่อมต่อ | [C] C-07 |
| SEC-06 | หากมี address ใดในผล DNS ถูกห้าม ให้ปฏิเสธทั้งหมด | [R] |
| SEC-07 | ป้องกัน DNS rebinding: IP ที่เชื่อมต่อจริงต้องเป็น IP ที่ผ่านการตรวจใน check ครั้งนั้น ห้าม resolve ใหม่ระหว่างตรวจกับเชื่อมต่อ | [C] C-07 สำหรับการป้องกัน DNS rebinding, [R] วิธีตรวจ IP |
| SEC-08 | ตรวจทุก redirect ใหม่ด้วยกฎเดียวกัน และตามได้ไม่เกิน 5 ครั้ง | [C] C-07, C-16, C-40 |
| SEC-09 | ตรวจทั้งตอนบันทึก monitor และตอน check ทุกครั้ง เพราะ DNS เปลี่ยนได้ | [R] |
| SEC-10 | จำกัดเวลาและขนาด response ไม่เกิน 1 MB โดยนับหลัง decompress | [C] C-07, [R] 1 MB และวิธีนับ |
| SEC-11 | จำกัด outbound network ของส่วนที่ตรวจ URL เมื่อ environment รองรับ เป็นการป้องกันชั้นที่สอง | [C] C-07 |
| SEC-12 | ตรวจ TLS certificate เสมอ และไม่มีตัวเลือกปิดการตรวจใน MVP | [R] |
| SEC-13 | ข้อความ error ต้องไม่เปิดเผย internal IP หรือช่วยสำรวจ network | [R] |

เป้าหมายที่ถูกบล็อกตอน check ต้องแสดงเหตุผล แจ้งเจ้าของหนึ่งครั้ง และไม่เปิด downtime incident [R] ส่วนสถานะที่ใช้ขึ้นกับ OQ-15

### 9.2 Credential Encryption

| ID | Requirement | ป้าย |
|---|---|---|
| SEC-14 | Credential ของ monitor (Bearer Token, API Key และค่าของ Custom Headers) ต้องเข้ารหัสขณะจัดเก็บ | [C] C-26 |
| SEC-15 | ใช้ authenticated encryption, เก็บ key แยกจากข้อมูล และรองรับ key rotation | [R] |
| SEC-16 | Credential เป็น write-only: หลังบันทึกแล้ว API และ UI แสดงเพียงค่าที่ปิดบัง | [R] |
| SEC-17 | Password ของผู้ใช้ต้อง hash ด้วย password hashing algorithm ที่ออกแบบมาเพื่อการนี้ ไม่ใช่เข้ารหัสแบบถอดได้ | [R] |
| SEC-18 | ห้ามมี credential ใน log, error, ประวัติ, email หรือ status page | [C] CLAUDE.md ห้ามเปิดเผย secret (C-35), [R] รายการจุดที่ห้าม |
| SEC-19 | ห้ามส่ง credential และ Custom Headers ต่อเมื่อ redirect ไปต่าง origin รวมถึงจาก HTTPS ไป HTTP | [R] |
| SEC-27 | Custom Headers ต้องมีข้อจำกัดด้านความปลอดภัย | [C] C-25 |
| SEC-28 | ห้ามกำหนด `Host`, `Content-Length`, `Transfer-Encoding`, `Connection`, `Upgrade`, `Proxy-*`, `Forwarded` และ `X-Forwarded-*` | [R] |
| SEC-29 | ปฏิเสธชื่อหรือค่าที่มี CR, LF หรือ NUL และจำกัดไม่เกิน 10 headers รวมไม่เกิน 8 KB | [R] |
| SEC-30 | ห้ามกำหนด header เดียวกันซ้ำ เช่น Bearer Token พร้อม `Authorization` ใน Custom Headers | [R] |
| SEC-31 | API Key ส่งผ่าน header ที่ผู้ใช้กำหนดชื่อได้เท่านั้น ไม่ส่งใน query string เพราะ URL มักถูกบันทึก | [R] |
| SEC-32 | เมื่อเปลี่ยน origin ของ URL ต้องกรอก credential ใหม่ เพื่อไม่ให้ค่าเดิมถูกส่งไปปลายทางอื่น | [R] |
| SEC-33 | หากถอดรหัส credential ไม่ได้ ให้เป็น Monitoring System Error และไม่ส่ง request โดยไม่มี credential | [R] |

การใช้ credential กับ HTTP ขึ้นกับ OQ-17

### 9.3 Rate Limiting และ Abuse Prevention

การครอบคลุมหัวข้อนี้เป็น [C] (C-10, C-28) ส่วนตัวเลขและรายละเอียดเป็น [R]

| ID | Requirement |
|---|---|
| SEC-20 | Login ผิดได้ไม่เกิน 5 ครั้งต่อ 15 นาที นับแยกตามบัญชีและตาม IP โดย IP มีเพดานสูงกว่าเพื่อไม่กระทบเครือข่ายที่ใช้ร่วมกัน |
| SEC-21 | จำกัดการสมัคร การกู้คืนบัญชี และการส่งอีเมลยืนยัน |
| SEC-22 | API ที่ login แล้วจำกัด 100 requests ต่อนาทีต่อผู้ใช้ และตอบ 429 พร้อมเวลาที่ลองใหม่ได้ |
| SEC-23 | จำกัดการตรวจ host ปลายทางเดียวกันรวมทุกบัญชี เพื่อไม่ให้ PulseWatch เป็นเครื่องมือยิงเว็บผู้อื่น |
| SEC-24 | จำกัดการสั่ง test notification และส่งได้เฉพาะปลายทางที่ยืนยันแล้ว |
| SEC-34 | จำกัดอัตราการสร้าง monitor เพื่อไม่ให้การสร้างและลบซ้ำเลี่ยงโควตา |

### 9.4 Authorization

| ID | Requirement | ป้าย |
|---|---|---|
| SEC-25 | ตรวจความเป็นเจ้าของระดับบัญชีที่ backend ทุก request | [C] C-08, C-11 |
| SEC-26 | การขอ resource ของบัญชีอื่นได้ผลเหมือน resource ไม่มีอยู่ | [R] |

## 10. Non-functional Requirements

ตัวเลขทั้งหมดเป็น [R]

| ID | Requirement |
|---|---|
| NFR-01 | เมื่อระบบทำงานปกติ ยืนยันการล่มได้ภายใน 6.5 นาที: รอบ 5 นาที [C] C-19 + รอ 30 วินาที × 2 [C] C-17 + timeout 10 วินาที × 3 [C] C-38 (การนับ 30 วินาทีตาม RD-09 เป็น [R]) |
| NFR-02 | เริ่มส่ง email ที่เปิดใช้งานภายใน 60 วินาทีหลัง incident เปิดหรือ resolve สำหรับ 95% ของกรณี |
| NFR-03 | รองรับ 1,000 active monitors โดย 95% ของ checks เริ่มช้ากว่ากำหนดไม่เกิน 15 วินาที |
| NFR-04 | API สำหรับอ่านตอบภายใน 500 ms ที่ p95 ณ ปริมาณตาม NFR-03 |
| NFR-05 | หาก worker หยุดกลางคัน งานต้องทำต่อได้หลัง restart โดย incident และ email ที่ค้างไม่หาย และไม่ประมวลผลซ้ำจนสถานะผิด การไม่ backfill เป็น [C] C-49 |
| NFR-06 | การตรวจที่ช้าของ monitor หนึ่งต้องไม่ทำให้ monitor อื่นหยุดตรวจ |
| NFR-07 | วัดได้ว่างานค้างเท่าไร check ล่าช้าแค่ไหน และ notification ล้มเหลวกี่รายการ และมีการแจ้งผู้ดูแลเมื่อการตรวจหยุดทั้งระบบ |
| NFR-08 | หน้าหลักใช้งานได้ด้วย keyboard และไม่ใช้สีเป็นตัวบอกสถานะเพียงอย่างเดียว |
| NFR-09 | Business rules มี automated tests รวมถึง SSRF, authorization และการประมวลผลซ้ำ |
| NFR-10 | กระจาย fresh checks หลัง worker กลับมาให้เสร็จภายใน 5 นาที โดยไม่เกินจำนวน checks พร้อมกันที่ใช้ในภาวะปกติ |

## 11. Acceptance Criteria

### AC-A: Account และ Authorization
1. Given ผู้ใช้ยังไม่ยืนยันอีเมล, When สร้าง monitor, Then ระบบปฏิเสธและบอกวิธียืนยัน
2. Given monitor เป็นของบัญชี B, When ผู้ใช้บัญชี A อ่าน แก้ หรือลบผ่าน API โดยตรง, Then ได้ผลเหมือนไม่มี monitor นั้น และข้อมูลไม่เปลี่ยน
3. Given บุคคลทั่วไปที่ยังไม่มีบัญชี, When สมัครด้วย email และ password, Then ได้บัญชีและ email สำหรับยืนยัน
4. Given ผู้ใช้ลืม password, When ขอ Forgot Password, Then ได้ลิงก์ทาง email ตั้ง password ใหม่ได้ และหน้าจอไม่เปิดเผยว่า email นั้นมีบัญชีหรือไม่
5. Given ผู้ใช้ขอเปลี่ยน email, When ยังไม่ยืนยัน email ใหม่, Then email เดิมยังใช้งานและรับ notification และ email ใหม่ยังไม่ได้รับ notification
6. Given ผู้ใช้ยืนยัน email ใหม่แล้ว, When incident เปิด, Then notification ส่งไป email ใหม่เท่านั้น

### AC-B: Monitor
1. Given URL สาธารณะที่ถูกต้อง, When บันทึก, Then monitor เป็น Pending และมีผลตรวจแรกภายใน 60 วินาที
2. Given มี 10 monitors, When สร้างเพิ่ม, Then ระบบปฏิเสธพร้อมแจ้งโควตา แม้ส่งหลาย request พร้อมกัน
3. Given monitor ถูก pause, When ถึงเวลาตรวจ, Then ไม่มี check ใหม่ ไม่มี email และช่วงนั้นไม่ถูกนับใน uptime
4. Given เป้าหมาย redirect แล้วจบที่ 200, When check, Then ผลเป็นสำเร็จ และหากจบที่ 404 ผลเป็น fail
5. Given monitor ใดก็ตาม, When check, Then request ใช้ GET เท่านั้น
6. Given ไม่มี incident เปิดอยู่และกำลังยืนยันว่าล่ม, When ผู้ใช้แก้ URL, Then ผลของ URL เดิมไม่ถูกนับ และเริ่มยืนยันใหม่กับ URL ใหม่
7. Given เป้าหมายไม่ตอบภายใน 10 วินาที, When check, Then หยุดรอและผลเป็น fail
8. Given เป้าหมาย redirect 5 ครั้งแล้วจบที่ 200, When check, Then ผลเป็นสำเร็จ แต่หาก redirect ครั้งที่ 6, Then ผลเป็น fail

### AC-C: Detection และ Incident
1. Given monitor เป็น Operational, When check แรก fail แต่ recheck ครั้งที่ 1 หรือ 2 สำเร็จ, Then ยกเลิกการยืนยัน ไม่มี incident และไม่มี email แต่ Check History แสดง fail
2. Given monitor เป็น Operational, When check แรกและ recheck 2 ครั้งที่ห่างกัน 30 วินาที fail ทั้งหมด, Then เป็น Down และมี incident หนึ่งรายการ (เวลาเริ่มขึ้นกับ OQ-13)
3. Given ผลตรวจเดียวกันถูกประมวลผลสองครั้ง, When ระบบอัปเดตสถานะ, Then ยังมี incident เดียว
4. Given incident เปิดอยู่, When check แรกและ recheck 2 ครั้งที่ห่างกัน 30 วินาที สำเร็จทั้งหมด, Then incident เป็น Resolved แต่หากครั้งใด fail, Then incident ยังเปิดอยู่
5. Given incident เปิดอยู่, When ผู้ใช้ acknowledge, Then บันทึกผู้ทำและเวลา และการตรวจดำเนินต่อ
6. Given worker หยุดทำงาน 10 นาทีขณะ monitor เป็น Operational, When ผู้ใช้เปิดดู, Then ยังแสดง Operational พร้อม Last Checked ไม่เปลี่ยนเป็น Down ไม่มี incident และช่วงนั้นไม่ถูกนำมาคำนวณ uptime
7. Given มี Operational 80 นาที Degraded 10 นาที Down 10 นาที และ Paused 60 นาที, When คำนวณ, Then uptime เป็น 90%
8. Given worker หยุดหลัง check แรก fail และกลับมาหลัง 10 นาที, When ตรวจต่อ, Then ไม่นำ fail เดิมมานับรวม และเริ่มการยืนยันใหม่
9. Given incident เปิดอยู่, When ผู้ใช้ pause, Then incident ยังเป็น Open ไม่มี check และไม่มี email
10. Given monitor ถูก pause พร้อม incident ที่ Open, When resume และผลยัง fail, Then ใช้ incident เดิม ไม่มี incident ใหม่ ไม่มี Downtime email ซ้ำ และตรวจต่อ
11. Given monitor ถูก pause พร้อม incident ที่ Open และ Recovery email เปิดใช้งาน, When resume และ check แรกกับ recheck 2 ครั้งสำเร็จทั้งหมด, Then incident เดิมเป็น Resolved และส่ง Recovery email หนึ่งครั้ง
12. Given เงื่อนไขเดียวกับข้อ 11 แต่ Recovery email ปิดอยู่, When ยืนยัน recovery, Then incident เป็น Resolved โดยไม่มี email
13. Given pause ระหว่างการยืนยันว่าล่มหรือ recovery, When ผลที่ค้างมาถึง, Then ไม่เปิดหรือ resolve incident และหลัง resume เริ่มยืนยันใหม่
14. Given incident ถูก pause 1 ชั่วโมง, When เปิดดูหลัง resume, Then timeline แสดงเวลาที่ pause และ resume และช่วงนั้นไม่อยู่ใน uptime
15. Given worker หยุด 30 นาที, When กลับมา, Then active monitor แต่ละรายการได้ fresh check หนึ่งครั้ง ไม่มีการตรวจย้อนหลัง และ monitor ที่ถูก pause ไม่ถูกตรวจ
16. Given กระบวนการ recovery ทำงานซ้ำหรือมีหลาย worker กลับมาพร้อมกัน, When สร้าง fresh checks, Then แต่ละ monitor ไม่มี job ซ้ำ
17. Given มี 1,000 active monitors, When worker กลับมา, Then checks ถูกกระจายตาม NFR-10

### AC-D: Notification
1. Given Downtime email เปิดใช้งาน, When incident เปิด, Then email ที่ลงทะเบียนและยืนยันแล้วได้รับ Downtime email ที่มี URL, error message และจำนวนครั้งที่ตรวจพบ
2. Given ผู้ให้บริการล้มเหลวชั่วคราว, When ระบบ retry แล้วสำเร็จ, Then timeline แสดงว่าส่งสำเร็จ
3. Given retry ครบแล้วยังล้มเหลว, When ผู้ใช้เปิด incident, Then เห็นว่าส่งไม่สำเร็จ
4. Given Recovery email ปิดอยู่, When incident ถูก resolve, Then ไม่มี Recovery email แต่ incident ยังเป็น Resolved
5. Given งานส่ง email ถูกประมวลผลซ้ำหรือ worker restart, When incident เดียวกันถูกจัดการอีกครั้ง, Then มี Downtime email และ Recovery email ไม่เกินประเภทละหนึ่งฉบับ
6. Given เปิดทั้งสองประเภท, When incident เปิดและ resolve, Then ได้ email แยกกันสองฉบับ ไม่รวมเป็นฉบับเดียว
7. Given URL มีค่าใน query string และ monitor มี token, When ส่ง Downtime email, Then ไม่พบค่าจริงของทั้งสองใน email

### AC-E: SSRF และ DNS Rebinding
1. Given URL ชี้ไป `127.0.0.1`, `10.0.0.1`, `169.254.169.254`, `[::1]`, `[::ffff:127.0.0.1]` หรือ `http://2130706433`, When บันทึก, Then ระบบปฏิเสธ
2. Given โดเมนเคยเป็น public แต่เปลี่ยนเป็น private IP, When check, Then ไม่มีการเชื่อมต่อไปยัง private IP ไม่มี downtime incident และผู้ใช้เห็นเหตุผล
3. Given DNS ตอบ public IP ครั้งแรกและ private IP ครั้งถัดไป, When check, Then เชื่อมต่อได้เฉพาะ IP ที่ผ่านการตรวจ
4. Given เว็บสาธารณะ redirect ไป metadata endpoint, When check, Then หยุดก่อนเชื่อมต่อปลายทางนั้น
5. Given response ไม่สิ้นสุดหรือใหญ่กว่า 1 MB, When check, Then หยุดอ่านที่เพดานขนาดหรือ timeout และ check อื่นทำงานต่อได้

### AC-F: Credential และ Rate Limiting
1. Given มี secret บันทึกไว้, When อ่านผ่าน API หรือค้นใน log, Then ไม่พบค่าจริง
2. Given ข้อมูลที่จัดเก็บรั่วโดยไม่มี key, When มีผู้พยายามอ่าน, Then ไม่ได้ค่า secret จริง
3. Given monitor มี Bearer Token, When เป้าหมาย redirect ไปต่าง origin, Then request ถัดไปไม่มี token หรือ Custom Headers
4. Given ผู้ใช้กำหนด `Host` หรือค่าที่มี CR/LF, When บันทึก, Then ระบบปฏิเสธ
5. Given login ผิดเกินเพดาน, When ลองอีก, Then ได้ 429 โดยไม่เปิดเผยว่าบัญชีมีอยู่หรือไม่
6. Given token หมดอายุและเป้าหมายตอบ 401, When check, Then ผลเป็น fail และผู้ใช้เห็นว่าอาจเกี่ยวกับ credential

### AC-G: Monitor Deletion และ Retention

กรณี incident ยัง Open ขณะลบไม่มี Acceptance Criteria จนกว่า OQ-21 จะได้คำตอบ

1. Given monitor ไม่มี incident ที่ Open และมี Incident History และ Check History, When ผู้ใช้ยืนยันการลบ, Then configuration และ credential หายถาวร การตรวจหยุด และประวัติทั้งสองยังอยู่
2. Given monitor ถูกลบแล้ว, When เรียก API หรือใช้ UI, Then ไม่มีวิธีกู้คืนหรือเปิดตรวจต่อ
3. Given มี check หรือ recheck ค้างขณะลบ, When ผลมาถึง, Then ไม่มี incident ใหม่ ไม่มี email และ monitor ไม่กลับมา
4. Given มี 10 monitors, When ลบหนึ่งรายการ, Then สร้างใหม่ได้หนึ่งรายการ และไม่มีประวัติเดิมปรากฏใน monitor ใหม่
5. Given check อายุเกิน 90 วัน, When ระบบลบตาม retention, Then check นั้นหายไป แต่ incident ที่ยังไม่ครบ 365 วันยังแสดงเวลาและสาเหตุได้
6. Given monitor อยู่บน status page, When ลบ monitor, Then ไม่ปรากฏบน dashboard หรือ status page
7. Given incident อายุครบ 365 วันและ resolved แล้ว, When ระบบลบตาม retention, Then incident หายไป (จุดเริ่มนับขึ้นกับ OQ-19)
8. Given incident ยัง Open, When ระบบลบตาม retention, Then incident ยังอยู่

### AC-H: Dashboard และ Status Page
1. Given monitor ใหม่ไม่มีข้อมูล, When เปิด dashboard, Then แสดง "ไม่มีข้อมูล" ไม่ใช่ 100%
2. Given status page เปิดเผยแพร่, When บุคคลทั่วไปเปิดหน้าและดู response, Then ไม่พบ URL, error, บันทึกภายใน หรือ monitor ที่ไม่ได้เลือก
3. Given status page ปิดอยู่, When เปิดลิงก์, Then ได้ผลเหมือนไม่มีหน้านั้น
4. Given ผู้ใช้ตั้ง timezone เป็นเวลาไทย, When ดู incident ที่เกิด 10:00 UTC, Then เห็นเวลา 17:00
5. Given status page เปิดเผยแพร่และมีข้อมูล, When บุคคลทั่วไปเปิดหน้า, Then เห็น current status, incident history และ uptime 24h, 7d, 30d ที่ตรงกับสูตร BR-06

Acceptance Criteria ของ overall status จะเขียนเมื่อ OQ-25 ได้คำตอบ

### AC-I: Degraded
1. Given monitor เป็น Operational, When check ช้าแต่ recheck ปกติ, Then Check History มี Warning และสถานะยังเป็น Operational
2. Given monitor เป็น Operational, When check และ recheck ช้าทั้งคู่, Then monitor เป็น Degraded
3. Given เกิด Warning หรือ Degraded, When ตรวจ incident และ email, Then ไม่มีรายการใหม่จากเหตุการณ์นี้
4. Given กำลังยืนยันว่าล่ม, When recheck ได้ 2xx แต่ช้า, Then ยกเลิกการยืนยันว่าล่ม และประเมินความช้าต่อ
5. Given check แรกช้า, When recheck fail, Then ถือเป็น check แรกของการยืนยันว่าล่ม
6. Given monitor ใช้ค่าเริ่มต้น, When response ใช้เวลา 4 วินาที, Then ถือว่าปกติ แต่หากใช้ 6 วินาที, Then ถือว่าช้าและเกิด recheck
7. Given monitor A ตั้ง threshold 2 วินาทีและ B ใช้ค่าเริ่มต้น, When ทั้งคู่ตอบใน 3 วินาที, Then เฉพาะ A ถือว่าช้า

### AC-J: Account Deletion (การยกเลิกระหว่าง 30 วันขึ้นกับ OQ-20)
1. Given ผู้ใช้ขอลบบัญชี, When ยังไม่ครบ 30 วัน, Then บัญชีถูก deactivate ทันที ไม่มี check ใหม่ ไม่มี notification status page เข้าถึงไม่ได้ และข้อมูลยังไม่ถูกลบถาวร
2. Given ครบ 30 วัน, When การลบเสร็จ, Then ไม่พบข้อมูลผู้ใช้, monitor, credential, Check History, Incident History และ status page ในระบบใช้งาน แม้ประวัติยังไม่ครบ retention

### AC-K: Self-Monitoring (การแจ้งขึ้นกับ OQ-24)
1. Given ระบบทำงานปกติ, When API, Database, Redis หรือ Worker ตัวใดตัวหนึ่งหยุด, Then self-monitoring แสดงว่าส่วนนั้นผิดปกติ
2. Given ส่วนที่หยุดกลับมาทำงาน, When ตรวจอีกครั้ง, Then แสดงว่าปกติ

### ความสอดคล้องระหว่าง Business Rules, Functional Requirements และ Acceptance Criteria

| Business Rule | Functional Requirement | Acceptance Criteria |
|---|---|---|
| BR-01, BR-08 | FR-08 | AC-C ข้อ 3, AC-G ข้อ 3 |
| BR-02, BR-03 | FR-07, FR-08 | AC-C ข้อ 1, 2, 4 (เวลาเริ่มขึ้นกับ OQ-13) |
| BR-04 | FR-09 | AC-C ข้อ 5 |
| BR-05, BR-21, BR-22, BR-23, BR-27 | FR-22 | AC-C ข้อ 9 ถึง 14 |
| BR-06, BR-07, BR-11 | FR-13, FR-15 | AC-C ข้อ 6, 7, AC-H ข้อ 1, 5 |
| BR-09 | FR-03 | AC-B ข้อ 6 (กรณีมี incident ขึ้นกับ OQ-22) |
| BR-10 | FR-13, FR-14 | AC-H ข้อ 4 |
| BR-12, BR-37, BR-38 | FR-21 | AC-C ข้อ 6, 8, 15, 16, 17 |
| BR-13, BR-15, BR-16, BR-40 | FR-19 | AC-I ข้อ 1 ถึง 7 |
| BR-14, BR-29, BR-30, BR-31 | FR-11, FR-12 | AC-A ข้อ 5, 6, AC-D ข้อ 1 ถึง 7 |
| BR-32 | FR-11 | AC-C ข้อ 11, AC-D ข้อ 6 (เนื้อหาเป็น [R]) |
| BR-17, BR-18, BR-19 | FR-04, FR-20 | AC-G ข้อ 1, 2, 4, 6 |
| BR-20 | FR-16 | AC-F ข้อ 6 |
| BR-24, BR-25 | FR-23 | AC-G ข้อ 5, 7, 8 |
| BR-26, BR-33 | FR-24 | AC-J ข้อ 1, 2 |
| BR-28 | FR-04 | ยังเขียนไม่ได้ รอ OQ-21 |
| BR-34 | FR-15, FR-18 | AC-H ข้อ 2, 3, 5 |
| BR-35 | FR-15 | ยังเขียนไม่ได้ รอ OQ-25 |
| BR-36 | FR-26 | AC-K ข้อ 1, 2 |
| BR-39 | FR-25 | AC-A ข้อ 5, 6 |
| BR-41 | FR-05 | AC-B ข้อ 7, 8 |

FR-01 ตรวจด้วย AC-A ข้อ 1, 3, 4 และ FR-02 ตรวจด้วย AC-A ข้อ 2 ส่วน FR-06, FR-10 และ FR-17 ยังไม่มี AC เฉพาะ

## 12. Edge Cases

| กรณี | พฤติกรรม ([R] เว้นแต่ระบุ C-xx หรือ [O]) |
|---|---|
| ผู้ใช้แก้ URL ระหว่างมี incident | **[O]** ขึ้นกับ OQ-22 |
| Pause ขณะกำลัง check หรือยืนยัน | ทิ้งผลที่มาถึงหลัง pause และยกเลิกชุดยืนยัน (BR-23) |
| Pause ก่อน Downtime email ถูกส่ง | พัก email ไว้ หลัง resume ส่งเฉพาะเมื่อผลแรกยัง fail |
| Pause แล้วไม่ resume เป็นเวลานาน | Incident ยัง Open (C-30) และไม่ถูกลบตาม retention (CF-19) |
| Pause และ resume สลับกันเร็ว | ใช้ incident เดิมเสมอ (C-31) และผลจากก่อน pause ไม่ถูกนับ |
| ระบบล่มเป็นช่วง ๆ | ยกเลิกการยืนยันเมื่อ recheck สำเร็จตาม C-17 จึงอาจไม่เกิด incident (CF-15) |
| DNS ล้มเหลวหรือ certificate หมดอายุ | นับเป็น fail พร้อมประเภท error ที่ชัดเจน |
| เว็บบล็อก PulseWatch ด้วย 403 หรือ 429 | นับเป็น fail และแสดง status code ให้ผู้ใช้วินิจฉัย |
| Monitor จำนวนมาก fail พร้อมกัน | บันทึกตามจริง และแจ้งผู้ดูแลให้ตรวจ network ของ PulseWatch |
| Recover ก่อนส่ง Downtime email สำเร็จ | ไม่ส่ง Downtime email ที่ล้าสมัย และส่ง Recovery email ตามการตั้งค่า |
| Resolve incident ด้วย check ที่ช้า | Resolve ตาม C-18 แล้วประเมิน Degraded ต่อ (BR-13) |
| ลบ monitor ขณะ incident เปิดอยู่ | **[O]** ขึ้นกับ OQ-21 รวมถึงกรณีที่ monitor ถูก pause |
| ลบบัญชีขณะมี incident เปิดอยู่ | หยุดทุกอย่างทันทีและไม่ส่ง Recovery email (C-46) แล้วลบ incident พร้อมข้อมูลทั้งหมดหลัง 30 วัน (C-34) |
| เว็บล่มระหว่างที่ worker หยุด | ไม่ทราบเวลาเริ่มจริง เริ่มยืนยันจาก fresh check หลัง worker กลับมา (C-49) |
| ขอเปลี่ยน email แต่ไม่ยืนยัน | ใช้ email เดิมต่อ (BR-39) |
| Credential หมดอายุ | นับเป็น fail และอาจเปิด incident ผู้ใช้เห็น 401 หรือ 403 (BR-20) |

## 13. Risks

| ID | ความเสี่ยง | ผลกระทบ | แนวทางลด |
|---|---|---|---|
| R-01 | สมมติฐานเรื่องปัญหาของ Developer ยังไม่ได้ตรวจสอบกับผู้ใช้จริง | สร้างสิ่งที่ไม่ตรงปัญหา | ให้ Developer กลุ่มเล็กทดลองใช้ |
| R-02 | Scope ใหญ่เกินกำลังคนเดียว | ไม่มีชิ้นใดเสร็จสมบูรณ์ | ทำวงจร check → incident → notification ให้จบก่อน |
| R-03 | SSRF bypass | เข้าถึงระบบภายใน | หัวข้อ 9.1, security tests และจำกัด network |
| R-04 | False alarm | ผู้ใช้เลิกเชื่อการแจ้งเตือน | C-17 และ BR-07 |
| R-05 | PulseWatch ล่มโดยไม่มีใครรู้ | ผู้ใช้เห็น last known status แล้วเข้าใจว่าทุกอย่างปกติ | แสดง Last Checked ให้เด่น (C-50), C-48 และตอบ OQ-24 |
| R-06 | การเปิดให้ทุกคนสมัครทำให้ถูกใช้โจมตีหรือสแปม | ค่าใช้จ่ายและชื่อเสียง | หัวข้อ 9.3 และ CF-23 |
| R-07 | เลือกเทคโนโลยีก่อนรู้ความต้องการ | ซับซ้อนเกินจำเป็น | ประเมินทางเลือกใน System Design |
| R-08 | การตัดสินใจจาก Discovery ตกหล่นจาก PRD | ออกแบบผิดจากที่ตกลงไว้ | เทียบกับบันทึกฉบับเต็มก่อนอนุมัติ |
| R-09 | Credential ของลูกค้ารั่ว | ผู้โจมตีเข้าถึง API ของลูกค้า | หัวข้อ 9.2, OQ-17 และแนะนำให้ใช้ credential แบบอ่านอย่างเดียว |
| R-10 | ผู้ใช้ pause แล้วลืม resume | ไม่มีใครรู้ว่าระบบล่ม และ incident ค้าง | แสดงสถานะ Paused พร้อม incident ที่ Open ให้เด่น |

**ข้อจำกัดของ MVP:** การล่มที่สั้นกว่า 5 นาทีหรือล่มเป็นช่วง ๆ อาจไม่เกิด incident (ผลจาก C-17 และ C-19), monitor ที่ลบแล้วกู้คืนไม่ได้ (C-22), ตรวจจากตำแหน่งเดียว [R], ตรวจได้แค่ status code ไม่ใช่ความถูกต้องของเนื้อหา, ไม่รองรับระบบภายใน และ notification อาจซ้ำได้ในกรณีหายาก

## 14. ความพร้อมสำหรับ System Architecture

**ผลประเมิน: ยังไม่พร้อม** ต้องตอบคำถามที่กระทบโครงสร้างก่อน

| หัวข้อ | สถานะ | สิ่งที่ขาด |
|---|---|---|
| Check, detection และ incident lifecycle | **ติดขัด** | OQ-21, OQ-22, OQ-07, OQ-13, OQ-16 |
| SSRF และ DNS rebinding | ละเอียดพอ | OQ-15 และอนุมัติรายละเอียด [R] |
| Identity และ authorization | ละเอียดพอ | OQ-20 และอนุมัติรายละเอียด [R] |
| Data lifecycle | ระยะเวลาชัดแล้ว | OQ-18, OQ-19, OQ-20 (DC-01 ถึง DC-04, DC-06 ตอบใน System Design) |
| Notification และ credential | กฎหลักชัดแล้ว | OQ-14, OQ-17 |
| Public status page | **ติดขัด** | OQ-25, OQ-23 |
| Self-monitoring | กฎหลักชัดแล้ว | OQ-24 |
| Capacity และ abuse | ขอบเขตชัดแล้ว | อนุมัติ NFR และตัวเลขในหัวข้อ 9.3 |

System Design ต้องเปรียบเทียบทางเลือกสำหรับการตั้งเวลา check, การประมวลผลเบื้องหลัง, การส่ง notification โดยไม่สูญหาย และการจัดเก็บประวัติ เอกสารนี้ไม่เลือกเทคโนโลยีให้

## 15. Approval

- [ ] เทียบ PRD กับบันทึก Product Discovery ฉบับเต็ม
- [ ] ตอบ Open Questions ที่เหลือในหัวข้อ 5.1
- [ ] อนุมัติหรือแก้ Recommended Defaults
- [ ] อนุมัติวิธีจัดการ CF-01 ถึง CF-23
- [ ] รับทราบ Design Concerns DC-01 ถึง DC-10
- [ ] อนุมัติ PRD และอนุญาตให้เริ่ม System Design

## 16. Revision History

| Version | วันที่ | การเปลี่ยนแปลง |
|---|---|---|
| v0.1 | 2026-12-24 | ร่างแรกจาก README.md และ CLAUDE.md |
| v0.2 | 2026-12-24 | เพิ่มการตัดสินใจที่ผู้ใช้ยืนยัน (C-06, C-11, C-14 ถึง C-21), ปิด OQ-02, OQ-04 และ OQ-05, เพิ่ม OQ-11 ถึง OQ-15 และ CF-09 ถึง CF-12 |
| v0.3 | 2026-12-24 | แก้ C-17 และ C-18, เพิ่ม C-22 ถึง C-29, ตัด Archive ออก, ปิด OQ-03, OQ-06, OQ-09 และ OQ-12, เพิ่ม OQ-16 ถึง OQ-18, CF-13 ถึง CF-15 และ DC-01 ถึง DC-05 |
| v0.4 | 2026-12-24 | แยก Pause, Resume และ Delete, เพิ่ม C-30 ถึง C-35, ปิด OQ-08, เพิ่ม OQ-19 ถึง OQ-24 รายละเอียดอยู่ใน `PRD-v0.4.md` |
| v0.5 | 2026-12-24 | นำการตัดสินใจที่ตกหล่นกลับมา (C-36 ถึง C-50), ปิด OQ-01, OQ-10 และ OQ-11, ลดขอบเขต OQ-20, OQ-23 และ OQ-24, เพิ่ม OQ-25 |

### สรุปการแก้ไขจาก v0.4

| เรื่อง | v0.4 | v0.5 |
|---|---|---|
| ผู้ใช้และการสมัคร | OQ-01, OQ-10 | Developer และเปิดให้ทุกคนสมัคร (C-36, C-37) |
| Timeout | เสนอ 10 วินาที (RD-02) | ยืนยันแล้ว (C-38) |
| Response threshold | OQ-11 เสนอ 3 วินาที ค่าเดียว | 5 วินาที ปรับได้ต่อ monitor (C-39) |
| Redirect 5 ครั้ง | เสนอ (SEC-08) | ยืนยันแล้ว (C-40) |
| Forgot Password | เสนอ (FR-01) | ยืนยันแล้ว (C-41) |
| เปลี่ยน email | ไม่มี | FR-25, BR-39 (C-42) |
| Notification | ไม่ได้ยืนยันผู้รับและเนื้อหา | ผู้รับ เนื้อหา การแยกประเภท และการไม่ส่งซ้ำ (C-43 ถึง C-45) |
| Email สรุปฉบับเดียว | เสนอให้มี | ถอนออก เพราะขัดกับ C-45 |
| ลบบัญชี | พฤติกรรมระหว่างรอเป็น OQ-20 | หยุดทุกอย่างทันที (C-46) เหลือเรื่องการยกเลิก |
| Status page | ยืนยันแค่ว่าอยู่ใน MVP | ยืนยันเนื้อหาหลัก (C-47) เหลือ OQ-23 และ OQ-25 |
| Self-monitoring และ worker | ยืนยันแค่หัวข้อ | C-48 ถึง C-50 เหลือ OQ-24 |
| อ้างอิง OQ-18 ในหัวข้อ 5.2 | ชี้ผิดไปที่การลบบัญชี | แก้เป็น OQ-20 ส่วน OQ-18 คือการดูประวัติของ monitor ที่ลบแล้ว |
| Pause, Resume และ Delete | แยกแล้ว | ไม่เปลี่ยน |
