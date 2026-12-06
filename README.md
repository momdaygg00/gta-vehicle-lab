# GTA Vehicle Lab — GitHub Pages

เว็บต้นแบบสำหรับวิเคราะห์ไฟล์รถ GTA San Andreas และเตรียม pipeline สำหรับ GTA V DLC.

## สิ่งที่ทำได้ในรุ่นนี้
- นำเข้า `.dff`, `.txd`, `.zip`, `.glb`, `.gltf`
- อ่าน RenderWare chunk header เบื้องต้นจาก DFF/TXD
- แสดง chunk tree แบบ heuristic
- เปิด ZIP และแสดงรายชื่อไฟล์ รวมจำนวน DFF/TXD
- ทดลองแสดงโมเดล GLB/GLTF
- ส่งออกรายงาน JSON และ `mod.json` manifest
- ทำงานบนเบราว์เซอร์ ไม่ส่งไฟล์ขึ้นเซิร์ฟเวอร์

## ข้อจำกัด
รุ่นนี้ **ยังไม่แปลง DFF/TXD เป็น YFT/YTD และยังไม่สร้าง `dlc.rpf` ที่ติดตั้งใน GTA V ได้**. การอ่าน chunk header ไม่เท่ากับการถอด geometry, materials, UV, skinning, collision หรือ texture raster. ต้องพัฒนา parser/decoder และ exporter เพิ่ม รวมถึงทดสอบกับ GTA V Port จริง.

## Deploy ผ่าน GitHub Pages (iPhone)
1. ดาวน์โหลด ZIP แล้วแตกไฟล์ในแอป Files.
2. เปิด GitHub ใน Safari และสร้าง repository ใหม่ เช่น `gta-vehicle-lab`.
3. อัปโหลดไฟล์และโฟลเดอร์ทั้งหมดจาก ZIP เข้า repository ที่ branch `main` (รวมโฟลเดอร์ `.github`).
4. เข้า Settings → Pages.
5. เลือก **GitHub Actions** เป็น Build and deployment source.
6. เข้าแท็บ Actions รอ workflow `Deploy GitHub Pages` ทำงานจนสำเร็จ.
7. เปิด URL ที่ GitHub Pages แสดงให้.

## GitHub Actions
ทุกครั้งที่ push เข้า `main` จะ deploy เนื้อหาเว็บไป GitHub Pages โดยอัตโนมัติ.
