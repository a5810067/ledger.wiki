# Tutorial 4: Add note 
***
```
    ในบทนี้หลังจากที่ได้ใช้ templates แสดงผลไปแล้วต่อไปจะเป็นการ เพิ่มข้อมูล
ลงไปใน database โดย

    ขั้นแรกนั้นจะทำการสร้างปุ่ม เพิ่มเข้าไปใน templates แสดงผล โดยใช้โค้ดดังนี้เข้าไป

<div class="add_note">
<b>Add note</b>
<br><br>
<form action="{% url 'ledger:add_list' %}" method="post">
{% csrf_token %}
Note : <input type="text" name="add_note" required/> Money : 
<input type="number" name="add_money" min="0" required/><br><br>
Date : <input type="text" name="date" id="datepicker" ><br><br>
<input type="radio" name="money_type" value="in" required/>Income
<input type="radio" name="money_type" value="ex" required/>Expense<br><br>
<input type="submit" value="Submit" />
</form>
</div><br><br>

    หลังจากนั้นไปแก้ไข เพิ่มโค้ดในไฟล์ urls.py เพิ่ม url(r'^add_list/$', views.add_list, name='add_list'),
ไว้ใน url patterns กับ app_name = 'ledger' ไว้บนด้านบนของโค้ด
และ ก็ไปเพิ่มโค้ดในไฟล์ views.py ดังนี้

def add_list(request):  # add note 
    # request all POST value
    new_note = request.POST['add_note']  # note's text 
    new_money = request.POST['add_money']  # money
    money_type = request.POST['money_type']  # money type (income,expense)
    date_note = request.POST['date']  # get date from input date
    time = date_note
    # if money_type is expense make it minus    
    if money_type == "ex":
        new_money = -int(new_money)
    total = total_money() + int(new_money)
    
   # re_balance(time)
    getnote = Note(note_text=new_note,cost_value=new_money,
                   cost_total=total,pub_date=time)
    getnote.save()
    return HttpResponseRedirect(reverse('ledger:index',))

    ถ้าหากไม่มีข้อผิดพลาดประการใด ก็จะมีหน้าตาดังนี้ และ สามารถ add note ได้
```
![](https://image.ibb.co/duPo5a/1.png)