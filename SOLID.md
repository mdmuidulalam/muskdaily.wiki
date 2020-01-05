[[_TOC_]]

It is a combination of 5 design principles.

# Single Responsibility Principle (SRP)
Every class in a system should have only one responsibility and one purpose.

# Open/Close Principles
- "Open for extension and close for modification"
- New feature can be added without changing the existing code or with minimal changes.

# Liskov Substitution Principle
- Reference to the **base class** can be replaced with **derived class** without affecting the functionality. 

# Interface Segregation Principle
- A client **should never be forced** to implement an interface that it doesn't use.
- In other words, multiple different purpose interface is better that one big interface.
```CSharp
// Not Good
interface IUser
{
	bool LogIn(string userName, string password);
	bool Register(string userName, string password, string email);
	bool LogError(string error);
	bool SendEmail(string emailContent);
}

// Good Design with ISP
interface IUser
{
	bool LogIn(string userName, string password);
	bool Register(string userName, string password, string email);
}

interface ILogger
{
	bool LogError(string error);
}

interface IEmail
{
	bool SendEmail(string emailContent);
}

```

# Dependency Inversion principle
$ref [dependency-inversion-principle](https://stackify.com/dependency-inversion-principle/)
- High-level modules should not depend on low-level modules. Both should depend on abstractions
- Abstractions should not depend on details. Details should depend on abstractions