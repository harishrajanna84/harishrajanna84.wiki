### Difference between String and StringBuilder in C#

**What:** String is an immutable sequence of characters, while StringBuilder is a mutable class designed for efficiently manipulating strings.

**Why:**
- String: Each modification creates a new instance, leading to potential memory overhead for extensive operations.
- StringBuilder: Allows changes like append, insert, or remove without needing to create new objects, improving performance with frequent modifications.

**How:** Use `StringBuilder` when dealing with dynamic string operations like loops or extensive concatenations to improve efficiency.

```csharp
// Example of String (Inefficient for frequent modifications)
string str = "Hello";
str += " World"; // Creates a new string object

// Example of StringBuilder (Efficient for frequent modifications)
StringBuilder sb = new StringBuilder("Hello");
sb.Append(" World");
```

### What is Render in React?

**What:** `render()` is a method in React components responsible for describing what the UI should look like for that component by returning React elements.

**Why:** It serves as an integral part of React’s component lifecycle, allowing the creation of a virtual representation of the UI.

**How:** Within a React component, override the `render()` method to return the desired JSX.

```jsx
class MyComponent extends React.Component {
  render() {
    return <h1>Hello, World!</h1>;
  }
}
```

### Why CI/CD is Required?

**What:** CI/CD stands for Continuous Integration and Continuous Deployment.

**Why:** It automates the integration and deployment processes to ensure reliable software releases and rapid iterations.

**How:** By automatically testing and deploying code changes, it minimizes manual errors, speeds up feedback loops, and allows for quick detection and fixing of defects.

### Explain Joins in SQL

**What:** Joins are SQL operations used to combine rows from two or more tables based on related columns.

**Why:** They allow retrieval of related data across multiple tables, crucial for creating complex queries.

**How:**
- **Inner Join**: Returns records with matching values in both tables.
- **Left Join**: Returns all records from the left table and matched records from the right.
- **Right Join**: Returns all records from the right table and matched records from the left.
- **Full Join**: Returns records when there is a match in one of the tables.

```sql
SELECT employees.name, departments.department_name
FROM employees
JOIN departments ON employees.department_id = departments.id;
```

### What are Keys in SQL?

**What:** Keys are attributes or sets of attributes that ensure the uniqueness and integrity of records in a database table.

**Why:** They help maintain database integrity by uniquely identifying each record.

**How:**
- **Primary Key**: Uniquely identifies each row.
- **Foreign Key**: Links records between tables.
- **Unique Key**: Ensures all values in a column are different.

### Explain Key Vault in Azure

**What:** Azure Key Vault is a cloud service for securely storing and accessing secrets, such as API keys, passwords, certificates, and cryptographic keys.

**Why:** It offers centralized management, enhances security through encryption, and simplifies secret management.

**How:** Key Vault provides secure access via the Azure platform, integrating seamlessly with other Azure services.

### What are Generics in C#?

**What:** Generics allow you to define class, method, delegate with a placeholder for data types that provide type safety without committing to actual data types until runtime.

**Why:** They increase the reusability, efficiency, and safety by catching type errors at compile time.

**How:** Create generic classes or methods using angle brackets `<>` with type parameters.

```csharp
public class GenericList<T>
{
    private T[] _items;
    public void Add(T item) { /*...*/ }
}
```

### What is a Constructor? Why do we need it?

**What:** A constructor is a special method in a class that is called when an instance of the class is created.

**Why:** It initializes object properties, sets up initial configurations, or performs setup tasks.

**How:** Define a constructor using the same name as the class.

```csharp
public class MyClass
{
    public int Value;
    public MyClass(int initialValue)
    {
        Value = initialValue;
    }
}
```

### Explain the Difference between DOM vs Shadow DOM vs Virtual DOM

**What:**
- **DOM**: A tree structure representing the structure of a web page.
- **Shadow DOM**: A separate, encapsulated DOM for web components, ensuring style and behavior isolation.
- **Virtual DOM**: An in-memory representation of the real DOM elements to ensure efficient UI updates.

**Why:** 
- **DOM**: Direct representation but inefficient for frequent updates.
- **Shadow DOM**: Encapsulation and isolation of custom web components.
- **Virtual DOM**: Efficiently batch updates and re-renders only needed parts.

**How:**
- Use **DOM** to manipulate web pages directly.
- Use **Shadow DOM** for building web components with reusable and isolated styles.
- Use **Virtual DOM** in frameworks like React for efficient updates.

### What is 2-Way Binding?

**What:** Two-way binding is a data binding model where changes in the UI component are automatically updated in the model and vice versa.

**Why:** This synchronizes the UI and model, reducing the need for excessive DOM manipulation ensuring data consistency.

**How:** Can be implemented in frameworks like Angular using `[(ngModel)]`.

```html
<input [(ngModel)]="userName" />
<p>Your name is: {{ userName }}</p>
```
