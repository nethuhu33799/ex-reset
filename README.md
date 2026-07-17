# example-reset

### เลข has อาจไม่เหมือนกัน เนื่องจากความแตกต่างของเครื่อง
### กดขวาบนของ VS code เพื่อเข้าหน้า preview เพื่ออ่านสะดวก
---

1. ทำการ ใช้ git Clone `https://github.com/nethuhu33799/ex-reset.git` repository ใน cmd หน้า desktop
    ```bash
    $ git clone https://github.com/nethuhu33799/ex-reset.git
    ```
    เข้าไปหา โฟรเดอร์ที่เรา clone มา
    ```bash
    $ cd ex-reset
    ```
2. ใช้ ``` git log --all --oneline --graph```
    ```bash
    * 7c696f2 (HEAD -> main, origin/main, origin/HEAD) commit-4
    * c10331e commit-3
    | * b9bbcbc (origin/from_commit-2) commit-2.1
    |/  
    * 63b6475 commit-2
    * e3b708e commit-1
    * 084f40e Initial commit
    ```


3. ทำการตั้งค่า Configure 
    ```bash
    $ git config --global user.name "<ชื่อน้องไงก็ได้>" 
    $ git config --global user.email "<xxx+nethuhu33799@users.noreply.github.com.>"
    ```
4. การใช้คำสั่ง `git reset --hard <เลข has>` เพื่อทำการ ` ย้อนเวลากลับไปจุดเดิมแบบถาวร งานที่แก้ไขมาจะหายไปทั้งหมด`

**ทำไร** : โหมดนี้จะล้างข้อมูลทุกอย่างทิ้ง ไม่ว่าจะเป็นประวัติ Commit, Staging Area หรือไฟล์ใน Working Directory จะถูกย้อนกลับไปเหมือนจุดที่ Commit นั้นๆ โดยสมบูรณ์

**ใช้เพื่อ** : ต้องการลบทิ้งทั้งดุ้นและเริ่มต้นใหม่ เช่น ทดสอบโค้ดแล้วเละเทะ ไม่ต้องการเก็บงานส่วนนั้นไว้แล้ว

 * ก่อนทำ

    ```bash
    $ git log --oneline --graph --all
    * 7c696f2 (HEAD -> main, origin/main, origin/HEAD) commit-4
    * c10331e commit-3
    | * b9bbcbc (origin/from_commit-2) commit-2.1
    |/  
    * 63b6475 commit-2
    * e3b708e commit-1
    * 084f40e Initial commit
    ```
    ให้น้องใช้คำสั่ง `git reset --hard <เลข has>` 
    
    เช่น พี่บอกว่า `commit-4 มันพัง ไม่เอาละ` พี่ก็จะย้อยไป commit-3 พี่ก็จะใช้ `has ของ commit-3` ของพี่คือ c10331e

    *เครื่องทุกคน เลข has ต่างกัน*

    ```bash
    git reset --hard c10331e
    ```

    * หลังทำ มันจะขึ้นว่า
    ```bash
    $ git reset --hard c10331e
    HEAD is now at c10331e commit-3
    ```
    * เมื่อทำการ `git log --oneline --graph --all` น้องเห็นหมดเลย
    ```bash
    $ git log --oneline --graph --all
    * 7c696f2 (origin/main, origin/HEAD) commit-4
    * c10331e (HEAD -> main) commit-3                <<<----ตรงนี้
    | * b9bbcbc (origin/from_commit-2) commit-2.1
    |/  
    * 63b6475 commit-2
    * e3b708e commit-1
    * 084f40e Initial commit   
    ```
    - น้องจะเห็นว่า ทั้ง branch main และ HEAD มันมาชี้ที่ตรง commit-3 เพราะว่าเราใช้คำสั้่งแสดงแบบ `--all`

5. แต่พี่จะให้ใช้ `git log --oneline --graph`
    ```bash
    $ git log --oneline --graph 
    * c10331e (HEAD -> main) commit-3
    * 63b6475 commit-2
    * e3b708e commit-1
    * 084f40e Initial commit
    ```
 * ตอนนี้น้องจะสังเกตุว่า `commit-4` ที่พี่ไม่อยากได้หายไปเลย ในทางเทคนิค


4. ทำการ `push` remote repository.
    ```bash
    $ git push -u origin main
    ```
ถ้าทำการ push ครั้งแรก จะใช้แบบ `$ git push -u origin main` เพื่อทำหมด เส้นทางครั้งแรกที่จะส่งไป ครั้งต่อไปทำแค่ `git push`

*** สิ่งที่พี่ต้องการให้เห็นคือ เมื่อน้องทำการ `reset --hard commit 4` พี่อยากให้น้อง สังเกตุว่า `commit-4` มันหายไปได้อย่างไร ที่พี่เคยบอกว่า มันจะต้องชี้ไปที่ ต้นทาง คือ บรรพบุรุษ คืออะไร ***

* `git reset --soft <has>` มันทำงานอย่าไร 
    * ส่วนอีกสองตัวคือ --soft เวลาใช้คือ `git reset --hard <has>` น้องสามารถลองทำที่ `commit-3` ต่อได้ มันจะย้อย สถาณะไป ก่อนน้องใช้ 
    ```bash
    git commit -m "commit-3"
    ```
    * ก่อนทำ
    ```bash
    $ git log --oneline --graph 
    * c10331e (HEAD -> main) commit-3
    * 63b6475 commit-2
    * e3b708e commit-1
    * 084f40e Initial commit
    ```
    * หลังทำ
    ```bash
    VICTUS@LAPTOP-F1DVEPJK MINGW64 ~/Desktop/reset/ex-revert (main)
    $ git reset --soft 63b6475

    VICTUS@LAPTOP-F1DVEPJK MINGW64 ~/Desktop/reset/ex-revert (main)
    $ git status
    On branch main
    Your branch is behind 'origin/main' by 2 commits, and can be fast-forwarded.
    (use "git pull" to update your local branch)

    Changes to be committed:
    (use "git restore --staged <file>..." to unstage)
            new file:   text3.txt

    ```
    * น้องจะเห็นว่ามี ` new file:   text3.txt` เป็นสีเขียน ตอนนี้คือ รอ commit ละ

    ```bash
    VICTUS@LAPTOP-F1DVEPJK MINGW64 ~/Desktop/reset/ex-revert (main)
    $ git commit -m "หิวข้าวจัง"   <--- พี่ทำ commit ใหม่
    [main b39e93d] หิวข้าวจัง
    1 file changed, 1 insertion(+)
    create mode 100644 text3.txt

    VICTUS@LAPTOP-F1DVEPJK MINGW64 ~/Desktop/reset/ex-revert (main)
    $ git log --oneline --graph 
    * b39e93d (HEAD -> main) หิวข้าวจัง  <--- มันมาแทน commit--3 ละ
    * 63b6475 commit-2
    * e3b708e commit-1
    * 084f40e Initial commit
    ```

    **ส่วน --mix  
    `git reset --mix <has>`
    
    ไปก่อนทำ ` git add .` ทำให้เราเลือกไฟล์เองใหม่ได้