### Stored Procedures
- It is an database object that contains a block of SQL code. In application code, we simply call these procedure to get and set data.
    - Store and organize SQL
    - Faster execution
    - Data security
### Creating a stored Procedure
- Change of delimiter is only for MySQL.
    ```sql
    DELIMITER $$
    CREATE PROCEDURE get_invoices_with_balance()
    BEGIN
    	SELECT *,(invoice_total-payment_total) AS balance
    	FROM invoices
    	WHERE (invoice_total-payment_total) > 0;
    END$$
    DELIMITER ;
- CALLING of Stored Procedure
    ```sql
    CALL get_invoices_with_balance()
### Droping a Stored Procedure
-   ```sql
    DROP PROCRDURE IF EXISTS get_clients;
### Parameters in Stored Procedure
-   ```sql
    DROP PROCEDURE IF EXISTS get_invoices_by_client;
    DELIMITER $$
    CREATE PROCEDURE get_invoices_by_client
    (
    	client_id INT
    )
    BEGIN
    	SELECT * 
        FROM invoices i
        WHERE i.client_id = client_id; 
    END$$
    DELIMITER ;

### Parameters with default value
- ```sql
    DROP PROCEDURE IF EXISTS get_payments;
    
    DELIMITER $$
    CREATE PROCEDURE get_payments
    (
    	client_Id INT,
        payment_method_id TINYINT
    )
    BEGIN
    	SELECT *
        FROM payments p
        WHERE p.client_id = IFNULL(client_Id, p.client_id) AND p.payment_method = IFNULL(payment_method_id, p.payment_method);
    END $$
    DELIMITER ;

### Parameter Validation
-   ```sql
    DROP PROCEDURE IF EXISTS get_payments;
    
    DELIMITER $$
    CREATE PROCEDURE get_payments
    (
    	invoice_id INT,
        payment_amout DECIMAL(9,2),
        payment_date DATE
    )
    BEGIN
    	IF payment_amount <= 0 THEN
    		SIGNAL SQLSTATE '22003'
            SET MESSAGE_TEXT = 'Invalid payment amount';
    	END IF;
        
    	UPDATE invoices i
        SET
    		i.payment_total = payment_amount,
            i.payment_date = payment_date
         WHERE i.invoice_id = invoice_id;    
    END $$
    DELIMITER ;