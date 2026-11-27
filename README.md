# Trade BT

เว็บแอปบันทึกเคส Backtest (XAUUSD / GBPUSD) ตามระบบ SMC แยกจาก Trade Stack
ตรวจ killzone และวันหยุดสหรัฐฯ จากเวลาของกราฟย้อนหลัง · มีเคส "ไม่เข้า" พร้อมผลสมมติ · ผลถ้า limit ที่ B · checkpoint ทุก 10 เคส · ข้อเสนอปรับกฎ

เว็บ: https://anonthawats.github.io/Trade-BT/

## เชื่อม Google Sheet
1. เปิด Sheet Backtest (เช่น "Backtest XAUUSD – Setup A") ไปที่ Extensions › Apps Script แล้ววางโค้ด `Code-backtest.gs` จากนั้นกด Save
2. Run ฟังก์ชัน `setup` (ระบบจะสร้างแท็บ BT_Cases และ BT_Proposals) แล้วคัดลอก API_TOKEN จาก Execution log
3. Deploy › New deployment › Web app · Execute as: Me · Who has access: Anyone แล้วคัดลอก URL (/exec)
4. ในแอป ไปที่ ตั้งค่า › ใส่ URL + Token › ทดสอบการเชื่อมต่อ

ติดตั้งบนมือถือ: iPhone เปิดใน Safari › แชร์ › เพิ่มไปยังหน้าจอโฮม · Android เปิดใน Chrome › ⋮ › ติดตั้งแอป
