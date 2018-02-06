### SourceCode Version Control
**1. File :** เก็บเป็นไฟล์ๆ ดูไม่ได้ว่ามีการแก้ไขจุดไหน<br>
**2. SVN Server :** เก็บไฟล์ไว้ที่ server เดียวกัน ถ้าServer ล่มจะใช้ ver เก่าไม่ได้เลยได้แต่ ver ปัจจุบัน ต้องต่อเน็ต<br>
**3. GIT :** ใช้ server เหมือนเดิม ใช้การ copy ทั้งหมด "gitclone" ถ้า server ล่มก็มีโค้ด ver เก่าๆอยู่ที่เครื่องคนที่ clone ไป จึงต้องมี master จะได้รู้ว่าCode ใคร ver ล่าสุด <br>
- gitclone = copy ทั้ง Repo ไว้ที่เครื่องเรา
- gitcommit = commit log ใส่รายละเอียดเพื่อให้รู้ว่าแก้อะไรไป ว่าเราถอยจะได้รู้ว่าถอยไปไหน
- gitpush = update ไปที่ server

เพื่อนคนอื่นๆ
- gitpull คนอื่นๆดึงลงมาเพื่อให้ได้ Code ล่าสุด