# Ex02 Django ORM Web Application
## Date: 26/11/2026

## AIM
To develop a Django Application to store and retrieve data from a E-Commerce Website Database for Amazon or Flipkart using Object Relational Mapping(ORM).


## ENTITY RELATIONSHIP DIAGRAM
┌──────────────────────────────┐
│           PRODUCT            │
├──────────────────────────────┤
│ Product_ID (Primary Key)    │
│ Product_Name                 │
│ Category                    │
│ Price                       │
│ Stock                       │
│ Description                 │
└──────────────────────────────┘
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
admin.py
from django.contrib import admin
from .models import Product

@admin.register(Product)
class ProductAdmin(admin.ModelAdmin):
    list_display = ('id', 'product_name', 'category', 'price', 'stock')
    search_fields = ('product_name', 'category')
    list_filter = ('category',)

models.py
from django.db import models

class Product(models.Model):
    product_name = models.CharField(max_length=100)
    category = models.CharField(max_length=50)
    price = models.FloatField()
    stock = models.IntegerField()
    description = models.TextField()

    def __str__(self):
        return self.product_name
```


## OUTPUT

<img width="1917" height="902" alt="Screenshot 2026-11-26 145451" src="https://github.com/user-attachments/assets/c2395420-0be9-4e63-931b-22a8aac91cbb" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
