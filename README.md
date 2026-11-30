# Ex02 Django ORM Web Application
## Date: 

## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).



## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
```
models.py
from django.db import models
from django.contrib import admin
class zepto(models.Model):
    Name=models.CharField(max_length=10)
    DoO=models.DateField(primary_key=True)
    Email=models.EmailField()
    Address=models.TextField()
    ordernumber=models.IntegerField()
    phonenumber=models.IntegerField()
    productreview=models.CharField(max_length=10)
    productnumber=models.IntegerField()
class zeptoAdmin(admin.ModelAdmin):
    list_display=["Name","DoO","Email","Address","ordernumber","phonenumber","productreview","productnumber"]

admin.py
from django.contrib import admin
from .models import zepto,zeptoAdmin
admin.site.register(zepto,zeptoAdmin)
```

## OUTPUT
<img width="1913" height="1078" alt="Screenshot 2026-11-30 194622" src="https://github.com/user-attachments/assets/1ff9f08c-5983-43f0-9ebb-833d8d75ea90" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
