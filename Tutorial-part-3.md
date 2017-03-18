# Tutorial 3: Template
***
```
    ในบทนี้หลังจากที่เราได้สร้าง Model ไว้สำหรับการรองรับข้อมูลแล้ว ต่อไปสิ่งที่จะทำก็คือ
การทำให้มันสามารถเพิ่มข้อมูลลงไปใน database ได้ แต่ก่อนอื่นเราจะทำการสร้าง Template ไว้ใช้
ในการแสดงผลก่อน

    ขั้นแรกทำการสร้างโฟลเดอร์ templates แล้วก็สร้างโฟลเดอร์ ledger ซ้อนเข้าไปอีกที
หลังจากนั้นเราก็ สร้างไฟล์ html แล้วก็ใส่โค้ดตามด้านล่างดังนี้

<html>
<head>
    <title>Ledger</title>
</head>
<link rel="stylesheet" href="//code.jquery.com/ui/1.12.1/themes/base/jquery-ui.css">
  <link rel="stylesheet" href="/resources/demos/style.css">
  <script src="https://code.jquery.com/jquery-1.12.4.js"></script>
  <script src="https://code.jquery.com/ui/1.12.1/jquery-ui.js"></script>
  <script>
jQuery(function($){
    $( "#datepicker" ).datepicker({
    dateFormat : 'yy-mm-dd'
  });
});
  </script>
<body>
<center>
<div>
<center><h1><u>Ledger</u></h1>
</div><br><br>
<br>
<table bgcolor="white" style="width:90%; text-align:center;">
    <th bgcolor="#8fe0fc">Date</th>
    <th bgcolor="#ffc691">Note</th>
    <th bgcolor="#8ffc98">Income</th>
    <th bgcolor="#fc8f8f">Expense</th>
    <th bgcolor="#ffc691">Total</th>
{% if lists %}
{% for note in lists %}
<tr>
    <td bgcolor="#c9f1ff">{{note.pub_date}}</td>
    <td>{{note.note_text}}</td>
    
    {% if note.cost_value < 0 %}
    <td bgcolor="#ccffc1"> - </td>
    <td bgcolor="#ffd1d1">{{note.cost_value|intcomma}} Bahts</td>
    {% else %}
    <td bgcolor="#ccffc1">{{note.cost_value|intcomma}} Bahts</td>
    <td bgcolor="#ffd1d1"> - </td>
    {% endif %}
    
    <td style="border: 0px ; background-color:#fffdaf ;"></td>
</tr>

{% endfor %}
<tr>
    <td bgcolor="#8fe0fc" colspan="2">รวม</td>
    <td bgcolor="#8ffc98">{{income|intcomma}} Bahts</td>
    <td bgcolor="#fc8f8f">{{expense|intcomma}} Bahts</td>
    <td bgcolor="#ffc691">{{balance|intcomma}} Bahts</td>
</tr>
{% else %}
<tr>
    <td colspan="5"><b>NOTHING TO SEE , ADD NOTE !!</b></td>
   
</tr>

{% endif %}
</table>

</body>
</html>

    หลังจากนั้นก็ไปแก้ไขเพิ่มเติมในไฟล์ views.py ดังนี้

from django.shortcuts import get_object_or_404, render
from django.http import HttpResponseRedirect,HttpResponse
from django.urls import reverse
from django.views import generic
from django.utils import timezone
from .models import Note

def index(request):
    # get object
    lists = Note.objects.order_by('pub_date')
    balance = total_money()  # total money to show in index
    total = total_in_and_ex()
    income = total[0]  # income to show in table
    expense = -total[1]  # expense to show in table
    context = {'lists':lists,'balance':balance,
               'income':income,'expense':expense}
    return render(request, 'ledger/index.html',context)


    แต่ว่าต้องเพิ่ม function ที่ใช้ในการคำนวณอีกสองฟังก์ชั่นก็คือ ฟังก์ชั่น total_money() กับ 
total_in_and_ex() เพื่อคำนวณ ค่าแล้วส่งไปให้กับ templates ดังนี้

def total_money():  # all money 
    total = 0  # set default to 0
    n = Note.objects.all()  # get obj.
    for note in n:  # use for loop for all note in Model
        get_money = Note.objects.get(pk=note.id)
        total += get_money.cost_value  # calculate all money
    return total 

# this function use to calculate all income and expense
def total_in_and_ex():  # all income
    total_income = 0  # set default to 0
    total_expense = 0
    n = Note.objects.all()
    for note in n:
        get_money = Note.objects.get(pk=note.id)
        if get_money.cost_value > 0:  # if variable get_money is +
            total_income += get_money.cost_value  # increase total value
        else :
            total_expense += get_money.cost_value
    total = [total_income,total_expense]
    return total  # return total   
     
    อีกอย่างนึง เราจะใช้ตัวช่วยของ django ในเรื่องของการแสดงผลเป็นแบบ มี , คั่นตัวเลข
ระหว่างหลัก โดยใช้ templates ให้ใส่โค้ด {% load humanize %} เข้าไป และ ใน INSTALLED_APPS 
ให้ใส่ 'django.contrib.humanize' , ไปด้วย

    โดยผลที่ได้จะมีหน้าตาดังนี้
```
![](https://image.ibb.co/gBJgQa/1.png)
