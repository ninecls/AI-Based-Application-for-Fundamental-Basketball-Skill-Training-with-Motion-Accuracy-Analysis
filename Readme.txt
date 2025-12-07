---- Folder Server ----

ประกอบด้วยไฟล์ server_conost ที่ใช้สำหรับการใช้งานแบบฝึก และ เปิดใช้งาน Server โดยวิธีการใช้งานโปรแกรมมีดังนี้
1.ดาวน์โหลดเครื่องมือต่าง ๆ ใน Python ที่ไฟล์ server_conost ใช้งานให้เรียบร้อย
2.ดาวน์โหลดไฟล์ แบบฝึกทั้ง 5 แบบฝึกจาก Folder Models และเก็บไว้ใน Folder เดียวกับไฟล์ server_conost ที่ดาวน์โหลดมา
3.ดาวน์โหลดไฟล์ best.pt จาก Folder Models 
4.Login Web Ngrok (https://ngrok.com)
5.ไปที่ Your Authtoken หลังจากนั้น คลิก Copy Authtoken 
6.เปลี่ยน Authtoken ในไฟล์ server_conost ในบรรทัดที่ 430 ของ Code server_conost (ตัวอย่าง NGROK_AUTH = "323506QfPGqLvDKJQTxdwPyv9Yp_5uzF4Ldp6QWeT3iVPRoHr")
7.เมื่อทำเรียบร้อยทุกขั้นตอน สามารถกดรันโปรแกรมได้เลย (จะได้ Ngrok URL Public มาเพื่อนำไปใช้งานต่อในส่วนของ Application)

---- Folder Models ----

ประกอบด้วยไฟล์ดังต่อไปนี้
1.ไฟล์ best.pt เป็นโมเดลที่ผ่านการฝึกฝนแล้ว ที่ใช้สำหรับการตรวจจับลูกบาสเกตบอล
2.ไฟล์ yolo11n.pt เป็นโมเดลสำเร็จรูป
3.ไฟล์แบบฝึกทั้ง 5 แบบฝึก
	3.1 ไฟล์ dribble_video.py สำหรับการวิเคราะห์การเลี้ยงลูก
	3.2 ไฟล์ passed_video.py สำหรับการวิเคราะห์การส่งลูก
	3.3 ไฟล์ shooted_video.py สำหรับการวิเคราะห์การชูตลูก
	3.4 ไฟล์ defense_video.py สำหรับการวิเคราะห์การป้องกัน
	3.5 ไฟล์ rebound_video.py สำหรับการวิเคราะห์การรีบาวด์

---- Folder Datasets ----

ประกอบด้วย Folders ย่อยดังต่อไปนี้
1.Folder train ประกอบด้วย Folders ย่อยและไฟล์ต่อไปนี้
	1.1 Folder labels ซึ่งมีไฟล์ป้ายกำกับหรือตำแหน่งระหว่างการฝึก
	1.2 Folder images ซึ่งมีไฟล์ภาพที่นำไปใช้ในการฝึก
	1.3 ไฟล์ labels.cache เพื่อบันทึกข้อมูลป้ายกำกับที่ถูกประมวลผลแล้ว
2.Folder test ประกอบด้วย Folders ย่อยและไฟล์ต่อไปนี้
	2.1 Folder labels ซึ่งมีไฟล์ป้ายกำกับหรือตำแหน่งระหว่างการทดสอบ
	2.2 Folder images ซึ่งมีไฟล์ภาพที่นำไปใช้ในการทดสอบ
	2.3 ไฟล์ labels.cache เพื่อบันทึกข้อมูลป้ายกำกับที่ถูกประมวลผลแล้ว
3.Folder valid ประกอบด้วย Folders ย่อยและไฟล์ต่อไปนี้
	3.1 Folder labels ซึ่งมีไฟล์ป้ายกำกับหรือตำแหน่งระหว่างการตรวจสอบความถูกต้อง
	3.2 Folder images ซึ่งมีไฟล์ภาพที่นำไปใช้ในการตรวจสอบความถูกต้อง
	3.3 ไฟล์ labels.cache เพื่อบันทึกข้อมูลป้ายกำกับที่ถูกประมวลผลแล้ว

----  Folder Application ----

ประกอบด้วยโปรแกรม Outsystem ชื่อ SkillSnap เอาไว้สร้างแอปพลิเคชัน โดยวิธีการใช้งานโปรแกรมมีดังนี้
1.Login โปรแกรม Outsystem ด้วย personal environment (ถ้าไม่มี ต้องสร้างบัญชีก่อน)
2.เปลี่ยน Ngrok URL ที่ได้จากการรัน Server (ตัวอย่าง https://7e32a5061825.ngrok-free.app) ที่ตำแหน่งต่อไปนี้
	2.1 ไปที่ Logic --> REST --> GetDrillsAPI ให้เปลี่ยนตรงหัวข้อ Base URL
	2.2 ไปที่ Interface หาชื่อ DribbleAnalysis ให้กดเปิดดรอปดาวน์ออกมา จากนั้นให้ดับเบิลคลิกที่ไฟล์ชื่อ CheckWebSocDb จากนั้นจะเห็น Logic Flow แล้วให้คลิกไปที่ไฟล์ JS ชื่อ ConnectWebSoc ให้เปลี่ยนตรงหัวข้อ ServerUrl
	2.3 ไปที่ Interface หาชื่อ PassAnalysis, ShootAnalysis, DefenseAnalysis, ReboundAnalysis และทำตามขั้นตอนเหมือนข้อ 2.2 ทุกอัน แล้วกด Publish
	2.4 กดไปที่หน้า Development - personal URL --> Distribute แล้วกดเลือก Generate Android/IOS app หลังจากนั้นจะปรากฏ QR code ขึ้นมาให้สแกนเพื่อดาวน์โหลด application
	2.5 ใช้โทรศัพท์มือถือสแกน QR code และติดตั้งแอปพลิเคชันให้สำเร็จ
	2.6 เข้าใช้งานแอปพลิเคชันได้ (ต้องรัน Server ก่อนทุกครั้งและต้องรันไว้ตลอดการใช้งานแอปพลิเคชัน)