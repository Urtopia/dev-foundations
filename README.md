# dev-foundations

ใช้สำหรับฝึก git ด้วยงานจริงที่ต้องแตก branch เปิด PR แก้ conflict และออก release ไม่ใช่ commit ไฟล์ทดลองเปล่าๆและใช้ CLI เป็นเครื่องมือที่ใช้ทุกวัน 
study-log คือ CLI หรือโปรแกรมที่รันผ่าน terminal สำหรับบันทึกเวลาเรียนประจำวัน แล้วดูสรุปว่าเรียนไปเท่าไหร่เรียนอะไรบ้าง

# Gitcommand

# ตั้งค่า git ครั้งแรก

git config --global user.name "name"            ตั้งค่าชื่อที่โชว์ในประวัติcommit
git config --global user.email "email"          ตั้งค่าอีเมลที่โชว์ในประวัติcommit
git config --global init.defaultBranch main     ตั้งค่าว่าต้อจากนี้ไม่ว่าจะเชื่อมrepoไหน ก็ตามให้เข้าที่ main

# เริ่มและเชื่อมต่อกับ github 

git init                                        เปลี่ยนโฟลเดอร์ธรรมดาให้เป็น Git Repository
git remote add origin git@github.com:<username>/dev-foundations.git    ผูกโฟลเดอร์ในเครื่องให้รู้จักกับ Repository ปลายทางบน GitHub
git push -u origin main                         ส่ง commit ทั้งหมดจากเครื่องขึ้นไปเก็บไว้บน GitHub

# วงจรงานประจำวัน 

git status                          ทำหน้าที่เช็คว่าเราอยู่ที่branch ไหน มีไฟล์ไหนถูกแก้ ไฟล์ไหนรอ commit หรือมีไฟล์แปลกปลอมค้างอยู่ไหม
git switch -c feat/add-command       ทำหน้าที่สร้างbranch ใหม่ โดย git switch หมายถึงการสลับ branch -c   คือการสร้าง branch ใหม่และเข้าไปทันที feat/add-command คือชื่อของbranch นิยมตั้งเป็น <ประเภท>/<ชื่องาน>
git add src/commands.js หมายถึง การเอาไฟล์ command.js ไปรอให้พื้นที่ Staging Area สำหรับรอ commit
git diff --staged โชว์ความเปลี่ยนแปลง บรรทัดไหนเพิ่มบรรทัดไหนลบเฉพาะทีี่อยู่ใน Staging Area
git commit -m "message" คือการcommit ไฟล์ที่อยู่ใน Staging Area 
git push -u origin feat/add-command คือการ push ขึ้นไปที่ origin ใน branch feat/add-command

# เปิด PR บน GitHub แล้ว merge จากนั้น
พอ push ขึ้นไปแล้ว GitHub จะมีปุ่มให้เปิด Pull Request (PR) จาก feat/add-command → main
เป็นจุดให้ รีวิวโค้ดตัวเอง อีกรอบ ก่อนกดปุ่ม Merge เพื่อรวมโค้ดเข้ากิ่งหลัก main

git switch main สลับตัวเรากลับมาที่ branch  main ในเครื่อง
git pull ดึงโค้ดล่าสุดจาก GitHub (ซึ่งตอนนี้มีฟีเจอร์ที่เพิ่ง Merge ไปแล้ว) ลงมาอัปเดตให้branch  main ในเครื่องตรงกัน
git branch -d feat/add-command ลบกิ่ง feat/add-command ในเครื่องทิ้ง เพราะงานจบและรวมเข้า main ไปแล้ว จะได้ไม่รก

# ดูประวัติ
git log --oneline --graph --decorate ใช้ดู แผนที่ประวัติ commit ทั้งหมด แบบย่อและอ่านง่ายที่สุด
git diff                             ใช้ดูว่า ไฟล์ในเครื่องถูกแก้ตรงไหนบ้าง
git show <commit>      ใช้ เปิดส่องไส้ในของ commit ใด commit หนึ่ง แบบละเอียดเอา <commit> มาจากรหัส hash สั้น ๆ ที่เห็นใน git log

# แก้สถานการณ์
git restore <file>  ใช้เมื่อ: แก้ไฟล์จนเละหรือทดลองอะไรบางอย่างแล้วไม่เวิร์ก แต่อยาก "รีเซ็ตไฟล์นี้กลับไปเป็นสภาพเดียวกับ commit ล่าสุด" (และยังไม่ได้ git add)
git restore --staged <file> ใช้เมื่อ: เผลอ git add ไฟล์ที่ไม่ต้องการเข้าไปในกล่องเตรียม commit

git stash ใช้เมื่อ: กำลังแก้โค้ดค้างอยู่ครึ่ง ๆ กลาง ๆ (ยังไม่พร้อม commit) แต่จำเป็นต้องสลับไป branch อื่นด่วน หรือต้อง git pull โค้ดใหม่ลงมาก่อน
การทำงาน: กวาดการเปลี่ยนแปลงทั้งหมดที่ยังไม่ commit ไป "เก็บในstash" ชั่วคราว ทำให้โฟลเดอร์กลับมาสะอาดเหมือน commit ล่าสุด
วิธีเอาคืน: เมื่อพร้อมทำต่อให้พิมพ์ git stash pop เพื่อหยิบงานจากลิ้นชักกลับมาวางไว้ที่เดิม

git revert <commit> # ย้อน commit ที่ push แล้ว โดยสร้าง commit ใหม่

git commit --amend 
ใช้เมื่อ: เพิ่งกด git commit เสร็จหมาด ๆ แต่ดัน พิมพ์ข้อความ commit ผิด หรือ ลืมใส่ไฟล์ไป 1 ไฟล์ (และต้อง ยังไม่ push ขึ้น remote)

วิธีใช้:

    ถ้าแก้แค่ข้อความ: พิมพ์ git commit --amend -m "ข้อความใหม่"

    ถ้าลืมไฟล์: ให้ git add <ไฟล์ที่ลืม> ก่อน แล้วค่อยพิมพ์ git commit --amend --no-edit (ใช้ข้อความเดิม)

ข้อควรระวังสำคัญ: --amend จะ เขียนทับ commit ล่าสุดและเปลี่ยนรหัส hash ดังนั้นห้ามใช้กับ commit ที่ push ขึ้น GitHub ไปแล้ว (ถ้าจำเป็นต้องแก้ของที่ push แล้วจริง ๆ ให้ใช้ git revert หรือสร้าง commit ใหม่แก้ตามไปจะปลอดภัยกว่าครับ)

# Release

git tag -a v0.1.0 -m "First release" 
หน้าที่: สร้างป้ายชื่อ v0.1.0 แปะไว้ที่ commit ล่าสุดที่คุณอยู่ตอนนี้ (เหมือนติดสติกเกอร์ที่คั่นหน้าว่า "จุดนี้คือเวอร์ชันแรกนะ" ต่อให้ในอนาคตคุณจะ commit แก้โค้ดไปอีกกี่ร้อยรอบ ป้ายนี้ก็ยังชี้กลับมาที่โค้ด ณ จุดนี้เสมอ)

git push origin v0.1.0 
หน้าที่: ส่งป้าย v0.1.0 ขึ้นไปที่ GitHub (origin)

ทำไมต้องพิมพ์แยก: เพราะคำสั่ง git push ปกติจะส่งแค่ branch กับ commit เท่านั้น ไม่ได้ส่ง tag ตามขึ้นไปด้วย ต้องสั่งระบุชื่อ tag แบบนี้ (หรือใช้ git push origin --tags ถ้ามีหลาย tag)


License (MIT)