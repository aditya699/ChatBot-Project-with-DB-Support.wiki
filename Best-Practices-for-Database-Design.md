# Database Best Practices

## Naming Conventions
- Use snake_case for table and column names
  ```sql
  -- Good
  customer_id, first_name, support_tickets
  -- Avoid
  CustomerID, firstName, SupportTickets
  ```
- Use singular form for table names (customer, not customers)
- Prefix primary keys with table name (customer_id in customer table)

## Data Integrity
- Always use PRIMARY KEY constraints
- Define FOREIGN KEY relationships explicitly
- Use appropriate data types (e.g., VARCHAR(255) for emails, not TEXT)
- Add NOT NULL constraint when field is required

## Indexing
- Create indexes for:
  - Frequently searched columns
  - Foreign key columns
  - Columns used in JOIN conditions
- Name indexes consistently:
  ```sql
  idx_[table]_[column]
  -- Example: idx_customer_email
  ```

## Query Practices
- Use parameterized queries to prevent SQL injection
  ```python
  # Good
  cursor.execute("SELECT * FROM customer WHERE email = ?", [email])
  
  # Avoid
  cursor.execute(f"SELECT * FROM customer WHERE email = '{email}'")
  ```
- Specify columns explicitly in SELECT statements
- Close connections and cursors properly

## Connection Management
- Use connection pooling for better performance
- Handle connection errors gracefully
- Set appropriate timeouts
- Use context managers when possible:
  ```python
  with create_connection() as conn:
      with conn.cursor() as cursor:
          cursor.execute(query)
  ```