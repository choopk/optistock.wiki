[Untitled_document.docx](https://github.com/choopk/optistock/files/11765760/Untitled_document.docx)

# Problem:

* Track in real-time
    * Sales on Point of Sale (POS) system → REST API → inventory system
* Error prone / human error
* SKU based report
    * Alerts / analytics
        * low stock
        * wastage ?
            * track person ?

# Features:

* Dashboard
    * Analytics
    * Alerts
* Mobile?
* AI provide reports?
* track person use the product?
* _extra_
    * _Supplier upload DO_
    * _ML read DO?_

# Roles

* Admin - business owner
* USER - App user

# User stories

* _<Actor> can do <action> so that <result>_
* USER should be able to manage product
* USER should be able to see analytic
* USER can upload excel/csv to import product to the SYSTEM
* SYSTEM should be able to generate the SKU for each item after the csv imported
* SYSTEM can received n INSTRUCTION to manage the inventory/product based on SKU (REST ENDPOINT)
* SYSTEM should be able to send alerts of low stock in real time
    * Page of notification
    * Send email to add
