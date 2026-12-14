# ครูสลากควอนตัม

เว็บแอปสาธิตการแปลงข้อมูลสุ่มควอนตัมเป็นเลข 6 หลัก ไม่ใช่เครื่องมือทำนายผลสลาก

## วิธีทำงาน

1. ขอข้อมูลสุ่ม 8 ไบต์จาก <https://api.trng.info/random/bytes?length=8>
2. อ่าน 4 ไบต์แรกเป็นจำนวนเต็มแบบ big-endian
3. หารเอาเศษด้วย 1,000,000 แล้วเติมศูนย์ด้านหน้าให้ครบ 6 หลัก

แหล่งข้อมูลสุ่มคือ [tRNG.info](https://trng.info/) โดย Emotion and Motivation Lab ที่ LMU Munich ดู [เอกสาร API](https://trng.info/api.html)

## วิธีรันเอง

เปิด `index.html` ในเบราว์เซอร์ แล้วกด **สุ่มเลขควอนตัม** ต้องเชื่อมต่ออินเทอร์เน็ตเพื่อเรียก API

## วิธีเปิด GitHub Pages

ใน repository สาธารณะ ไปที่ **Settings → Pages** เลือก **Deploy from a branch** แล้วเลือก `main` และ `/(root)` จากนั้นกด **Save**
