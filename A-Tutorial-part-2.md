# Tutorial 2: Create Model for ledger
***
```
    ในบทที่สองนี้ หลังจากที่ผู้ใช้ได้ทำการสร้าง views.py แบบพิ้นฐาน และ ก็ได้ทดลองการ
link แต่ละไฟล์ด้วย urls.py แล้วเราก็จะมาลองในส่วนของการสร้าง Model ต่อกันเลย

    โดยอันดับแรกจะต้องไปทำการแก้ไขไฟล์ในส่วนของ models.py เสียก่อน โดยจะทำการ
เพิ่มโค้ดดังนี้ 
```
![](https://image.ibb.co/kKXY5a/1.png)

```
    หลังจากเพิ่มส่วนนี้ไปแล้ว ก็ให้ไปแก้ไขไฟล์ settings.py ในส่วนของ
INSTALLED_APPS ให้เพิ่มโค้ด 'ledger.apps.LedgerConfig',ใส่เข้าไป หน้าตาจะเป็นดังนี้
```
![](https://image.ibb.co/fyscWF/1.png)
```
    ต่อจากนั้น ก็ทำการ migrate โดย ใช้คำสั่ง python manage.py makemigrations ledger
เมื่อรันคำสั่งนั้นผ่าน ก็ใช้คำสั่ง python manage.py migrate ledger ต่อได้เลย
```
![](https://image.ibb.co/h1dqka/1.png)
```
    แต่การกระทำที่ผ่านมาเป็นเพียงการ migrate ตัว app เท่านั้น เราจะต้อง migrate ตัวของ
project ด้วยเช่นกัน วิธีก็คือ ใช้คำสั่ง python manage.py migrate 
```
![](https://image.ibb.co/bwpwQa/1.png)
```
    หลังจากนี้ Model ของ app ledger จะมี class Note โดยจะมี attributes ทั้งหมด 
4 ตัว ได้แก่
1) note_text ไว้เก็บข้อความพวกบันทึก
2) cost_value ไว้เก็บชนิดของเงิน
3) cost_total ไว้เก็บค่าของเงิน
4) pub_date ไว้เก้บวันที่
```
![](https://image.ibb.co/kw6bQa/1.png)
