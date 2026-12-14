WANGCHANG CUSTOM PWA - GOOGLE APPS SCRIPT

เว็บแอปปลายทาง:
https://script.google.com/macros/s/AKfycbzvmACVkvIxghk42IUoG84BXqDu32kVHlvy-Z6DtESn1wuLNk9hiGca2SrO3XVJiQq70g/exec

ไฟล์ในชุด:
- index.html                 หน้าเริ่มต้น/ปุ่มเปิดเว็บแอป
- manifest.webmanifest       ชื่อแอปและการตั้งค่าไอคอน
- service-worker.js          แคชไฟล์หน้า PWA
- icons/icon-192.png         ไอคอน 192x192
- icons/icon-512.png         ไอคอน 512x512
- QR-GAS-ปลายทาง.png         QR เปิด Google Apps Script โดยตรง (ยังไม่ใช่ QR ติดตั้ง PWA)

วิธีเผยแพร่ด้วย GitHub Pages:
1. สร้าง repository ใหม่ใน GitHub เช่น wangchang-school-pwa
2. แตก ZIP แล้วอัปโหลดไฟล์และโฟลเดอร์ทั้งหมดภายในโฟลเดอร์ WANGCHANG-PWA-GAS ไปไว้ที่ root ของ repository
3. ไปที่ Settings > Pages
4. เลือก Deploy from a branch
5. เลือก branch main และ folder /(root) แล้ว Save
6. รอ GitHub Pages เผยแพร่ จะได้ URL รูปแบบ https://ชื่อผู้ใช้.github.io/wangchang-school-pwa/
7. เปิด URL นั้นบนโทรศัพท์เพื่อทดสอบ และสร้าง QR Code ใหม่จาก URL นี้เพื่อใช้เป็น QR สำหรับติดตั้ง

การติดตั้ง:
- Android: เปิด URL PWA ด้วย Chrome > เมนู > Install app หรือ Add to Home screen
- iPhone: เปิด URL PWA ด้วย Safari > Share > Add to Home Screen

หมายเหตุสำคัญ:
- ชุดไฟล์นี้ยังไม่ได้เผยแพร่ขึ้นอินเทอร์เน็ต จึงยังไม่มีลิงก์ติดตั้ง PWA ที่ใช้งานได้จริง
- QR ที่ให้มาเป็น QR สำหรับเปิดเว็บแอป Google Apps Script โดยตรง ไม่ใช่ QR สำหรับติดตั้ง PWA
- Google Apps Script ต้องตั้งค่า Deploy > Manage deployments ให้ผู้ใช้เป้าหมายมีสิทธิ์เข้าถึงเว็บแอปด้วย
- หากต้องการ QR ติดตั้ง ให้สร้าง QR จาก URL GitHub Pages หลังเผยแพร่สำเร็จ
- PWA เป็นตัวเปิดทางเข้าสู่ GAS ไม่ได้ทำให้ GAS ทำงานออฟไลน์
