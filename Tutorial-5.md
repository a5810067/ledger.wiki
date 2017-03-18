# Tutorial 5: Delete and Verify pages
***

```
    หลังจากที่เราสามารถ add note ได้แล้ว เราก็ต้องสามารถ ที่จะแก้ไขลบ note ได้ด้วย

    ขั้นแรก ทำการสร้างไฟล์ templates ขึ้นมา 2 ไฟล์
```
**delete_page.html**
```
{% load humanize %}
<center><h1>Ledger</h1>
<br>

<html>
<head>
    <title>Delete Page</title>
</head>

<body bgcolor="#ddfdff">
{% if lists %}
<form action="{% url 'ledger:verify' %}" method="post">
{% csrf_token %}
<table bgcolor="white" style="width:80% ; text-align:center;">
    <th>Select</th>
    <th bgcolor="#8fe0fc">Date</th>
    <th bgcolor="#ffc691">Note</th>
    <th bgcolor="#8ffc98">Income</th>
    <th bgcolor="#fc8f8f">Expense</th>
    
{% for note in lists %}
<tr>
    <td><input type="radio" name="note_li" value={{note.id}} required>Delete</td>
    <td bgcolor="#c9f1ff">{{note.pub_date}}</td>
    <td>{{note.note_text}}</td>
    
    {% if note.cost_value < 0 %}
    <td bgcolor="#ccffc1"> - </td>
    <td bgcolor="#ffd1d1">{{note.cost_value|intcomma}} Bahts</td>
    {% else %}
    <td bgcolor="#ccffc1">{{note.cost_value|intcomma}} Bahts</td>
    <td bgcolor="#ffd1d1"> - </td>
    {% endif %}

</tr>

{% endfor %}

</table>
<br>
<input type="submit" value="Submit">
</form>
<a href="{% url 'ledger:index' %}">Back</a>
{% else %} Nothing to see here!
<a href="{% url 'ledger:index' %}">Get Back</a>
{% endif %}
</body>
</html>

```
**verify_page.html**
```

{% load humanize %}
<html>
<head>
    <title>Veriy Page</title>
</head>
<center>
<div>
<h1>Verify</h1>
</div>
<form action="{% url 'ledger:del_list' lists.id %}" method="post">
{% csrf_token %}
<table bgcolor="white" style="width:80% ; text-align:center;">
    <th bgcolor="#8fe0fc">Date</th>
    <th bgcolor="#ffc691">Note</th>
    <th bgcolor="#8ffc98">Income</th>
    <th bgcolor="#fc8f8f">Expense</th>
    

<tr>
    <td bgcolor="#c9f1ff">{{lists.pub_date}}</td>
    <td>{{lists.note_text}}</td>
    
    {% if note.cost_value < 0 %}
    <td bgcolor="#ccffc1"> - </td>
    <td bgcolor="#ffd1d1">{{lists.cost_value|intcomma}} Bahts</td>
    {% else %}
    <td bgcolor="#ccffc1">{{lists.cost_value|intcomma}} Bahts</td>
    <td bgcolor="#ffd1d1"> - </td>
    {% endif %}

</tr>

</table>
<br>
<div style="border: 3px solid black; width:20%; padding:10;"><b><p style="font-size:20px; ">Are you sure to <span style="color:red">DELETE</span> ?</style><b>
</div><br><br>
<input type="submit" value="Yes"><br><br>
</form>
<form action="{% url 'ledger:edit_list' %}">
    <input type="submit" value="No" />
</form>

</body>
</html>


    หลังจากนั้น ก็ไปเพิ่มในส่วนของไฟล์ urls.py

    url(r'^edit_list/$', views.edit_list, name='edit_list'),
    url(r'^del_list/(?P<note_id>[0-9]+)/$', views.del_list, name='del_list'),
    url(r'^verify/$', views.verify, name='verify'),

    ต่อไปในไฟล์ views.py เพิ่มฟังก์ชั่น edit_list(), del_list() และ verify()

def verify(request):
    q = request.POST['note_li']  # get list of selected note's id
    lists = Note.objects.get(pk=q)
    total_index = total_money()  # all money
    context = {'lists':lists,'total_index':total_index}
    return render(request,'ledger/verify_page.html',context)

def edit_list(request):  # use to view edit page
    lists = Note.objects.order_by('pub_date')  # get obj. and order by date
    total_index = total_money()  # all money
    context = {'lists':lists,'total_index':total_index}
    return render(request,'ledger/delete_page.html',context)

def del_list(request, note_id):  # delete note
    q = Note.objects.get(pk=note_id)
    q.delete()
    # redirect to edit page
    return HttpResponseRedirect(reverse('ledger:edit_list'))

    หลังจากนั้นทำการเพิ่มปุ่มให้กับการกดลบใน templates index.html

<div class="delete_block">
<center>
<b>Delete Note</b><br><br>
<form action="{% url 'ledger:edit_list' %}">
<input type="submit" value="Click">
</form>
</div>

    ถ้าหากไม่มีข้อผิดพลาดผลที่ได้ก็จะเป็นดังนี้
```
![](https://image.ibb.co/eDfd5a/1.png)

![](https://image.ibb.co/gkd9BF/1.png)