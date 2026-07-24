# RoundHouse

[English](README.md) | [ไทย](README.th.md)

RoundHouse หรือ รอบบ้าน คือ prototype เว็บแอปสำหรับจัดงานบ้านตามห้อง แต่ละงานมีรอบทำความสะอาดแบบรายวัน รายสัปดาห์ หรือรายฤดูกาล และแอปจะแสดงให้เห็นว่าห้องไหนยังสดใหม่ ห้องไหนถึงรอบแล้ว และห้องไหนเลยกำหนด

Repository: https://github.com/papayiw-git/round-house  
Release: https://github.com/papayiw-git/round-house/releases/tag/v0.1.0

> สถานะ: functional browser prototype พร้อมหน้า overview สำหรับรีวิวดีไซน์ ไฟล์ `RoundHouse.dc.html` คือแอปหลักที่ใช้งานได้ ส่วน `RoundHouse Overview.dc.html` นำแอปตัวเดียวกันไปแสดงหลาย state ในหน้าเดียว

## ภาพประกอบ

![RoundHouse design overview](screenshots/round-house-design-overview-th.png)

| หน้าหลัก | งานในห้อง | ประวัติ |
| --- | --- | --- |
| ![RoundHouse home](screenshots/round-house-home-th.png) | ![RoundHouse room tasks](screenshots/round-house-room-tasks-th.png) | ![RoundHouse history](screenshots/round-house-history-th.png) |

## ไฟล์ที่ส่งมอบ

| ไฟล์ | ใช้ทำอะไร | จำเป็นต่อการรัน |
| --- | --- | --- |
| `RoundHouse.dc.html` | prototype แอปหลัก มีรายการห้อง รอบงานบ้าน flow check in ประวัติ สถานะว่าง และสถานะ error | ใช่ |
| `RoundHouse Overview.dc.html` | หน้า design overview ที่ import แอปหลักมาแสดงหลายหน้าจอ | ไม่บังคับ |
| `support.js` | runtime ของ Design Component สำหรับเปิดไฟล์ `.dc.html` | ใช่ |
| `README.md` / `README.th.md` | เอกสารภาษาอังกฤษและภาษาไทย | ไม่ |

## ฟีเจอร์หลัก

- จัดงานบ้านตามห้อง เช่น ครัว ห้องนั่งเล่น ห้องนอน ห้องน้ำ ระเบียง และห้องเก็บของ
- ตั้งรอบงานบ้านเป็นรายวัน รายสัปดาห์ หรือรายฤดูกาล
- คำนวณสถานะ Fresh, Due now และ Overdue จากเวลาที่ check in ล่าสุด
- กด check in งานที่ทำเสร็จแล้ว ยืนยันเวลา แสดง success toast และ undo check in ล่าสุดได้
- มีประวัติพร้อมชื่องาน ห้อง รอบงาน เวลา และรหัสอ้างอิง `CHK`
- สลับภาษาไทยและอังกฤษ โดยจำภาษาที่เลือกไว้ใน `localStorage`
- มี demo สถานะว่างและหน้า error จากเมนู

## วิธีรัน

1. เก็บ `RoundHouse.dc.html`, `RoundHouse Overview.dc.html` และ `support.js` ไว้ในโฟลเดอร์เดียวกัน
2. เปิด `RoundHouse.dc.html` ด้วยเบราว์เซอร์รุ่นใหม่
3. ถ้าต้องการให้ font และ runtime โหลดนิ่งที่สุด ให้เปิดผ่าน static server

## ข้อมูลและส่วนที่จำลอง

prototype ทำงานในเบราว์เซอร์และเก็บข้อมูลใน localStorage:

| Key | ใช้ทำอะไร |
| --- | --- |
| `rh_lang` | ภาษาที่เลือก |
| `rh_done` | เวลา check in ล่าสุดของแต่ละ task id |
| `rh_hist` | ประวัติ check in |
| `rh_rec` | ตัวนับรหัสอ้างอิง |

เวอร์ชันนี้มีข้อมูลตัวอย่างของห้องและงานบ้านให้ทดลอง แต่ยังไม่ได้ wire การเพิ่มห้องและเพิ่มงานจริง ยังไม่มีบัญชีผู้ใช้ sync notification จริง หรือ service worker

## License

MIT License ดูรายละเอียดใน [LICENSE](LICENSE)
