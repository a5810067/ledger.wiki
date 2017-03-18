
# Tutorial 1: Create your project and app
***
```
    ในบทนี้จะขอกล่าวถึงการสร้าง Project Django โดยในตอนแรก ผู้ใช้จะต้อง
ทำการติดตั้ง Django และ Python ให้เสร็จเรียบร้อยก่อนที่จะเริ่มทำ ตาม Tutorial นี้ z

    ขั้นแรกให้เปิด Terminal ขึ้นมาก่อน จากนั้นทำการสร้าง Project โดยใช้คำสั่ง 
django-admin startproject (ชื่อ Project)

```
![p1](https://image.ibb.co/ne5mQa/1.png)

```
    ผลที่ได้ก็จะมีหน้าตาดังนี้
```
![p2](https://image.ibb.co/hSwbQa/1.png)
```
credit => https://docs.djangoproject.com/en/1.10/intro/tutorial01/
    เมื่อหลังจากที่ได้ทำการสร้าง Project เสร็จแล้ว ก็จะต้องทำการสร้าง app โดยวิธีก็คือ
ใช้คำสั่ง python manage.py startapp polls ผลที่ได้จะออกมาหน้าตาดังนี้

```
![p3](https://image.ibb.co/ge3O5a/1.png)
```
    โดยในโฟลเดอร์ ledger จะมีหน้าตาดังนี้
```
![p4](https://image.ibb.co/hEyqka/1.png)
```
    หลังจากที่เราได้ทำการสร้าง apps แล้วเราก็ต้องทำให้มันแสดงผลได้ โดยเริ่มต้น
ให้เข้าไปแก้ไขไฟล์ที่มีชื่อว่า views.py โดยใส่โค้ดดังนี้

```
![p5](https://image.ibb.co/kgtedv/1.png)
```
    โดยหลังจากนั้นก็จะต้องทำการ link url โดยสร้างไฟล์ขึ้นมาใหม่ชื่อว่า urls.py 
โดยข้างในจะมีโค้ดดังนี้
```
![](https://image.ibb.co/cBBAka/1.png)
```
    หลังจากนั้นก็ไปแก้ไขไฟล์ที่ mysite โดยจะมีไฟล์ urls.py อีกตัวให้ใส่โค้ดเพิ่มไปดังนี้
```
![](https://image.ibb.co/nBoUdv/1.png)
```
    และต่อไปใช้คำสั่ง python manage.py runserver เพื่อทำการเปิด server
```
![](https://image.ibb.co/jQ9fka/1.png)
```
    โดยหลังจากนั้นให้ผู้ใช้ลองเข้าไปดู ใน browser โดยใส่ url เป็น localhost:8000/ledger
ผลออกมาก็จะเป็นดังนี้
```
![](https://image.ibb.co/mCTUdv/1.png)
