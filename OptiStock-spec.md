# 👀 Problem

- Micro and small-sized F&B stores that operating at multiple locations or even at only outlet, face significant challenges in tracking inventory status in real-time due to high product turnover, a diverse range of products, and the need for efficient supply chain management. As items are sold, returned, or expire, the inventory status needs to be accurately updated to avoid issues like overstocking, understocking, and wastage of perishable goods. The lack of real-time inventory updates creates inefficiencies and increased operational costs, impacting profitability and customer satisfaction.
- Micro and small-sized F&B businesses face challenges with traditional inventory systems due to their complex interfaces and lack of mobile compatibility. This leads to inefficient operations and potential inventory errors. The goal is to create a user-friendly, mobile-compatible Inventory Management System for seamless real-time tracking and management, enhancing operational efficiency and profitability.
- Micro and small-sized F&B enterprises often struggle to manage and predict their inventory needs accurately, leading to costly overstock or stockout situations. This is exacerbated by the lack of efficient, automated systems to generate SKU-based reports, monitor product turnover rates, and manage stock thresholds. This Inventory Management System leverages SKU-based tracking, real-time reporting, and automated alerts for low stock thresholds, facilitating efficient inventory planning, reducing wastage, and maximizing profitability.

# Summary
Problem:

- Track in real-time
    - Sales on Point of Sale (POS) system → REST API → inventory system
- Error prone / human error
- SKU based report
    - Alerts / analytics
        - low stock
        - wastage ?
            - track person ?

Features:

- Dashboard
    - Analytics
    - Alerts
- Mobile?
- AI provide reports?
- track person use the product?
- *extra*
    - *Supplier upload DO*
    - *ML read DO?*

Roles

- Admin - business owner
- USER - App user

User stories

- *<Actor> can do <action> so that <result>*
- USER should be able to manage product
- USER should be able to see analytic
- USER can upload excel/csv to import product to the SYSTEM
- SYSTEM should be able to generate the SKU for each item after the csv imported
- SYSTEM can received n INSTRUCTION to manage the inventory/product based on SKU (REST ENDPOINT)
- SYSTEM should be able to send alerts of low stock in real time
    - Page of notification
    - Send email to add