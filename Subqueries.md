### Subqueries
- It is a SELECT statment within anyother query.
    ```sql
    SELECT *
    FROM employees
    WHERE salary > (
    	SELECT AVG(salary)
        FROM employees
    )
- This is **first syntax** of writing subquery.
### Subquery with IN operator
- ```sql
    SELECT *
    FROM clients
    WHERE client_id NOT IN(
    	SELECT DISTINCT client_id 
        FROM invoices
    )
### Subquery vs Joins
- With subquery
    ```sql
    SELECT customer_id, first_name, last_name
    FROM customers
    WHERE customer_id IN(
    	SELECT DISTINCT customer_id
    	FROM orders
    	WHERE order_id IN (
    		SELECT order_id
    		FROM order_items
    		WHERE product_id = 3
    	)
    )
- With joins
    ```sql
    SELECT DISTINCT customer_id, first_name, last_name 
    FROM customers c
    JOIN orders o
    		USING (customer_id)
    JOIN order_items oi
    		USING (order_id)
    WHERE product_id=3
### ALL clause
-   ```sql
    SELECT * 
    FROM invoices
    WHERE invoice_total > ALL (
    		SELECT invoice_total
    		FROM invoices
    		WHERE client_id = 3
    )
### ANY clause
- ```sql
    SELECT *
    FROM clients
    WHERE client_id = ANY (      -- in place of = ANY, IN operator can all be used
    		SELECT client_id
    		FROM invoices
    		GROUP BY client_id
    		HAVING COUNT(*) >= 2
    )
### Correlated Subquery
- In correlated subquery, the subquery is executed for each record of the outer query.
    ```sql
    SELECT *
    FROM employees e
    WHERE salary >(
    		SELECT AVG(salary)
    		FROM employees
            WHERE office_id = e.office_id
    )