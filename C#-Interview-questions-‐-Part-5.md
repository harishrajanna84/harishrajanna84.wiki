### .NET Framework vs .NET Core

**What**: 
.NET Framework and .NET Core are both software frameworks developed by Microsoft for building and running applications. 

**Why**: 
Understanding the differences helps developers choose an appropriate platform based on application requirements, performance, and deployment environments.

**How**: 
- **.NET Framework**: A mature, Windows-exclusive framework providing a wide range of services; it supports legacy systems and desktop applications.
- **.NET Core**: A cross-platform, open-source framework allowing for development on Windows, macOS, and Linux; it offers higher performance and is suitable for modern, scalable web applications and microservices.

### What is Middleware?

**What**: 
Middleware is software that bridges or connects different software components or applications.

**Why**: 
In a .NET Core application, middleware is used to handle requests and responses in the HTTP pipeline, providing services such as authentication, logging, and error handling.

**How**: 
In ASP.NET Core, middleware components are defined in the request pipeline in the `Startup` class using `IApplicationBuilder` interface methods, such as `UseMiddleware`.

### Explain Startup Class Uses

**What**: 
The `Startup` class configures services and the application's request pipeline.

**Why**: 
The organization of an application's request processing and service configuration is critical to performance and functionality.

**How**: 
In ASP.NET Core, the `Startup` class typically has two main methods: `ConfigureServices` to add services to the DI container, and `Configure` to define the middleware pipeline.

### How to Enable Session in .NET Core

**What**: 
Enabling session in .NET Core allows you to store user data persistently during user interactions.

**Why**: 
Maintaining session data helps in creating a more personalized user experience, especially in web applications.

**How**: 
- Add the package `Microsoft.AspNetCore.Session`.
- Configure services in `ConfigureServices` method: `services.AddSession()`.
- Use session middleware in the `Configure` method: `app.UseSession()`.
- Access session with `HttpContext.Session`.

### Explain Normalization in DB

**What**: 
Normalization is the process of organizing data in a database to reduce redundancy and improve data integrity.

**Why**: 
It ensures efficient storage and retrieval of data and minimizes anomalies.

**How**: 
Normalization involves splitting a database into tables and defining relationships between them, typically through normal forms (1NF, 2NF, 3NF, etc.).

### How to Handle State Maintenance in MVC

**What**: 
State maintenance involves preserving the state of a web application between requests.

**Why**: 
HTTP is stateless, so maintaining state is crucial for tasks like tracking user sessions, shopping carts, etc.

**How**: 
In ASP.NET MVC, state can be handled using:
- Sessions
- Cookies
- TempData
- ViewState (for WebForms)

### What are SonarQube Uses?

**What**: 
SonarQube is a tool for continuous inspection of code quality.

**Why**: 
It helps in identifying bugs, code smells, and security vulnerabilities in codebases, promoting high-quality maintainable code.

**How**: 
- It integrates with various CI/CD pipelines to analyze code for over 25 programming languages.
- Provides insightful dashboards and reports for developers to act upon.

### Explain CI/CD Pipeline Approach in .NET

**What**: 
CI/CD (Continuous Integration and Continuous Deployment) pipelines automate the deployment of applications.

**Why**: 
Automating application deployment increases efficiency, minimizes human error, and quickens delivery of features.

**How**: 
- **CI**: Develop, integrate code changes in source control repo, run build and tests.
- **CD**: Automate deployment to staging/production environments.
- Tools like Azure DevOps, Jenkins can be used to create pipelines.

### How to Get Duplicate Records?

**What**: 
Finding duplicate records involves identifying data entries that appear more than once in a dataset.

**Why**: 
Duplicates can lead to anomalies in data integrity and affect application logic and reports.

**How**: 
Using SQL:
```sql
SELECT ColumnName, COUNT(*)
FROM TableName
GROUP BY ColumnName
HAVING COUNT(*) > 1
```
This query identifies duplicate rows based on the column.

### Explain Differences Between RANK, DENSE_RANK, vs ROW_NUMBER

**What**: 
These are SQL window functions used for ordering data and assigning ranks to rows.

**Why**: 
They help in scenarios like pagination, top-N reporting, etc.

**How**: 
- **RANK()**: Assigns a rank to each row within a partition. Equal values receive the same rank, with a gap in ranks following duplicates.
- **DENSE_RANK()**: Similar to `RANK()` but without gaps between rank values after duplicate rankings.
- **ROW_NUMBER()**: Assigns a unique sequential integer to rows within a partition, irrespective of duplicated values.
