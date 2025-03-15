-   **What is a Schema?**
    -      A schema is a collection of database objects (tables, views, stored procedures, etc.).
    -      It provides a logical grouping of related objects.
    -      Used for security and organization.
    -      In SQL Server, `dbo` is the default schema.
    -      Scenario: Separating application data from system data, or different modules' data from each other.
        -      Example: `CREATE SCHEMA Sales;`

-   **Examples of Joins:**
    -   **INNER JOIN:** Returns rows when there is a match in both tables.
        -   Scenario: Retrieving orders and customer details.
        ```sql
        SELECT Orders.OrderID, Customers.CustomerName
        FROM Orders
        INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID;
        ```
    -   **LEFT JOIN (LEFT OUTER JOIN):** Returns all rows from the left table and the matched rows from the right table.
        -   Scenario: Retrieving all customers and their orders (if any).
        ```sql
        SELECT Customers.CustomerName, Orders.OrderID
        FROM Customers
        LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID;
        ```
    -   **RIGHT JOIN (RIGHT OUTER JOIN):** Returns all rows from the right table and the matched rows from the left table.
        -   Scenario: Retrieving all orders and the associated customer details (if any).
        ```sql
        SELECT Customers.CustomerName, Orders.OrderID
        FROM Customers
        RIGHT JOIN Orders ON Customers.CustomerID = Orders.CustomerID;
        ```
    -   **FULL JOIN (FULL OUTER JOIN):** Returns rows when there is a match in either table.
        -   Scenario: Retrieving all customers and orders, regardless of matches.
        ```sql
        SELECT Customers.CustomerName, Orders.OrderID
        FROM Customers
        FULL JOIN Orders ON Customers.CustomerID = Orders.CustomerID;
        ```
    -   **CROSS JOIN:** Returns the Cartesian product of the rows from the tables in the join.
        -   Scenario: generating all possible combinations of items from two tables.
        ```sql
        SELECT Customers.CustomerName, Products.ProductName
        FROM Customers
        CROSS JOIN Products;
        ```

-   **What are Nested SQL Queries (Inner Queries)?**
    -      A query within another SQL query.
    -      Used to retrieve data based on the result of another query.
    -      Can be used in `SELECT`, `FROM`, `WHERE`, and `HAVING` clauses.
    -   Scenario: Retrieving customers who have placed orders with a specific product.
        ```sql
        SELECT CustomerName
        FROM Customers
        WHERE CustomerID IN (
            SELECT CustomerID
            FROM Orders
            WHERE ProductID IN (
                SELECT ProductID
                FROM Products
                WHERE ProductName = 'Laptop'
            )
        );
        ```

-   **What are Views (Dev Views)?**
    -      A virtual table based on the result-set of an SQL statement.
    -      Stored as a query in the database.
    -      Used to simplify complex queries, improve security, and provide a consistent interface.
    -   Scenario: Creating a view to display customer order summaries.
        ```sql
        CREATE VIEW CustomerOrderSummary AS
        SELECT Customers.CustomerName, COUNT(Orders.OrderID) AS OrderCount
        FROM Customers
        LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID
        GROUP BY Customers.CustomerName;

        SELECT * FROM CustomerOrderSummary;
        ```

-   **What are Triggers?**
    -      A stored procedure that automatically executes in response to certain events (INSERT, UPDATE, DELETE).
    -      Used for enforcing business rules, auditing, and maintaining data integrity.
    -   Scenario: Logging changes to a product table.
        ```sql
        CREATE TRIGGER ProductAudit
        ON Products
        AFTER UPDATE
        AS
        BEGIN
            INSERT INTO ProductAuditLog (ProductID, OldPrice, NewPrice, UpdatedAt)
            SELECT d.ProductID, d.Price, i.Price, GETDATE()
            FROM deleted d
            INNER JOIN inserted i ON d.ProductID = i.ProductID;
        END;
        ```

-   **What is a Partition?**
    -      Dividing a large table into smaller, more manageable pieces (partitions).
    -      Improves query performance, data management, and backup/restore operations.
    -      Partitions can be based on ranges, lists, or hash functions.
    -   Scenario: Partitioning sales data by year.
        ```sql
        CREATE PARTITION FUNCTION SalesPartitionFunction (DATE)
        AS RANGE RIGHT FOR VALUES ('2020-01-01', '2021-01-01', '2022-01-01');

        CREATE PARTITION SCHEME SalesPartitionScheme
        AS PARTITION SalesPartitionFunction
        ALL TO ([PRIMARY]);

        CREATE TABLE Sales (
            SaleID INT,
            SaleDate DATE,
            Amount DECIMAL(10, 2)
        ) ON SalesPartitionScheme (SaleDate);
        ```

-   **What is Caching and How is it Done?**
    -      Storing frequently accessed data in a temporary storage location (cache) for faster retrieval.
    -      Reduces database load and improves application performance.
    -   **Client-side Caching:**
        -      Browser caching (HTTP headers).
        -      Local storage.
        -   Scenario: Browser caching static assets (images, CSS, JavaScript).
    -   **Server-side Caching:**
        -      In-memory caching (e.g., Redis, Memcached).
        -      Object caching (e.g., storing frequently used objects in memory).
        -      Data caching (e.g., storing query results).
        -      Output caching (e.g., caching the output of a web page).
        -   Scenario (C# with Redis):
            ```csharp
            // Using StackExchange.Redis
            using StackExchange.Redis;

            ConnectionMultiplexer redis = ConnectionMultiplexer.Connect("localhost");
            IDatabase db = redis.GetDatabase();

            string cachedValue = db.StringGet("myKey");
            if (string.IsNullOrEmpty(cachedValue))
            {
                // Retrieve data from database
                cachedValue = GetDataFromDatabase();
                db.StringSet("myKey", cachedValue, TimeSpan.FromMinutes(10)); // Cache for 10 minutes
            }
            // Use cachedValue
            ```
        -   Scenario (ASP.NET Core in memory caching)
            ```csharp
            //in startup.cs or program.cs
            builder.Services.AddMemoryCache();

            //in a controller or service
            private readonly IMemoryCache _cache;
            public MyController(IMemoryCache cache)
            {
              _cache = cache;
            }

            public string GetCachedData(string key) {
                if(!_cache.TryGetValue(key, out string cachedData)){
                    cachedData = GetDataFromDatabase();
                    var cacheEntryOptions = new MemoryCacheEntryOptions()
                        .SetSlidingExpiration(TimeSpan.FromSeconds(3));
                    _cache.Set(key, cachedData, cacheEntryOptions);
                }
                return cachedData;
            }
            ```