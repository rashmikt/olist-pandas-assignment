## Business Requirements

### There are two initial business requirements

**1. Business Problem 1 — Finance**

Finance wants to understand how sales performance changes over time and across product categories.

**Business question:** How is item sales value changing across product categories over time?

**The Finance data product must support analysis by:**\
Month\
Product Category\
Item Sales Value\
Distinct Orders 

**Metric Definitions:**\
Month - derived from order date\
Product category - category associated with each sold item\
Item Sales Value - SUM(order_item.price)\
Distinct Orders - COUNT(DISTINCT order_id)

**Grain:**\
Month + Product Category

---

**2. Business Problem  — Operations**

Operations wants to understand delivery performance.

**Business question:** How is delivery performance changing, and where are late deliveries occurring?

**The Operatiobns data product must support analysis by:**\
Reporting Period\
Location / Region\
Total Orders\
Delivered Orders\
Late Orders\
Late Delivery Rate

**Metric Definitions:**\
Reporting Period - derived from the relevant order date\
Location / Region - customer_state\
Total Orders - COUNT(DISTINCT order_id)\
Delivered Orders - COUNT(DISTINCT order_id) WHERE order_status = 'delivered'\
Late Orders - order_delivered_customer_date > order_estimated_delivery_date\
Late Delivery Rate - Late Orders / Delivered Orders

**Grain:**\
Reporting Period + Location / Region