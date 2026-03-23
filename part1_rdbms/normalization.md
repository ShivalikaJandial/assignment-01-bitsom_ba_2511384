## Anomaly Analysis

### Insert Anomaly
A new product cannot be added to the database unless it is linked to an existing order.

Example:
There is no record where a product exists independently without an order_id. This implies that if a new product is introduced but has not yet been ordered, it cannot be recorded in the system.

Columns involved: product_id, product_name, order_id
Issue: Product information is dependent on the existence of an order, which restricts flexibility in data entry.
---

### Update Anomaly
Customer details are stored in multiple rows.

Example:
Customer with customer_id appears in multiple rows (e.g., rows 2, 5, 8). If the customer_city or customer_email changes, all rows must be updated. Missing even one row will lead to inconsistent data.

Columns involved: customer_id, customer_city, customer_email  
Issue: Repeated data increases the chances of inconsistency.

---

### Delete Anomaly
Deleting a row could lead to loss of important information.

Example:
If a product appears in only one order and that row is deleted, all information about that product is lost.

Columns involved: order_id, product_id  
Issue: Deleting one record removes unrelated data.


## Normalization Justification

Keeping all data in a single table may appear convenient initially, but it introduces multiple issues, as evident from the dataset.

Customer details such as customer_name, customer_city, and customer_email are repeated across several rows. For example, the same customer_id occurs multiple times, leading to redundant data. If a customer updates their city or email, the modification must be applied in multiple places, increasing the chances of inconsistency and errors.

Similarly, product-related information like product_name, category, and unit_price is duplicated for every order entry. This not only consumes extra storage but also complicates updates. For instance, when a product’s price changes, it has to be revised in every relevant row, and missing even one update can result in inaccurate data.

Sales representative details, including sales_rep_name and office_address, are also repeatedly stored across records. This further adds to redundancy and raises the likelihood of data inconsistencies.

Normalization resolves these challenges by organizing the data into separate tables such as customers, products, orders, and sales representatives. Each entity is stored only once, and relationships between them are maintained using foreign keys.

This method minimizes duplication, maintains consistency, and enhances overall data accuracy. Hence, normalization is not an unnecessary complication but an essential practice for building efficient and dependable database systems.