## 📚 Java Exception Handling Syllabus (End-to-End)

This syllabus covers all core and advanced concepts related to Exception Handling in Java, structured for a complete learning path, from fundamentals to advanced framework usage.

---

### I. Fundamentals and Core Concepts

1.  **Definition and Purpose**
    * What is an **Exception**?
    * What is **Error**?
    * Why is Exception Handling needed (preventing application crash, separating error-handling code from main logic).

2.  **The Java Exception Hierarchy**
    * The **`Throwable`** class (The root).
    * **`Error`** (Severe, non-recoverable problems, e.g., `OutOfMemoryError`, `StackOverflowError`).
    * **`Exception`** (Problems that can be handled, recoverable).
    * **Checked vs. Unchecked Exceptions** (The key distinction based on compile-time enforcement). 

3.  **Basic Exception Handling Constructs**
    * The **`try`** block (Code that might throw an exception).
    * The **`catch`** block (Handling the exception).
    * The **`finally`** block (Code that **always** executes, typically for cleanup).

4.  **Keyword Usage**
    * The **`throw`** keyword (Manually creating and throwing an exception instance).
    * The **`throws`** keyword (Declaring an exception a method might throw).

---

### II. Types of Exceptions and Best Practices

1.  **Checked Exceptions**
    * Definition and examples (`IOException`, `SQLException`).
    * Compiler enforcement (must be caught or declared using `throws`).
    * When to use them (for situations where the calling code can reasonably recover).

2.  **Unchecked Exceptions (Runtime Exceptions)**
    * Definition and examples (`NullPointerException`, `ArrayIndexOutOfBoundsException`).
    * No compiler enforcement (they often indicate programming bugs).
    * Why they generally should not be caught (unless absolutely necessary at the application boundary).

3.  **Exception Propagation (The Call Stack)**
    * Understanding how exceptions bubble up the method call stack if they are not caught locally.

4.  **Exception Best Practices**
    * **Catching Specific Exceptions:** Catching specific child exceptions before generic parent exceptions.
    * **Logging:** Using proper logging frameworks (e.g., Log4j, SLF4J) instead of `e.printStackTrace()`.
    * **The "Swallowing" Anti-Pattern:** Why catching an exception and logging nothing is destructive.

---

### III. Advanced Concepts and Modern Java Features

1.  **Multiple Catch Blocks and Java 7+ Features**
    * Handling different exceptions in separate `catch` blocks.
    * **Multi-catch:** Handling multiple, non-related exceptions in a single `catch` block (Java 7+).

2.  **`try-with-resources` (Automatic Resource Management - ARM)**
    * Definition and usage for any resource implementing **`AutoCloseable`** (e.g., database connections, file streams).
    * Guaranteed, clean resource closure, eliminating the need for a manual `finally` block for closing.

3.  **Creating Custom Exceptions**
    * Designing user-defined exceptions (`InvalidDataException`).
    * Guidance on whether to extend `Exception` (Checked) or `RuntimeException` (Unchecked).

4.  **Exception Chaining**
    * Wrapping a lower-level exception in a higher-level custom exception using the constructor that accepts a `Throwable cause`. The **`getCause()`** method.

---

### IV. Exceptions in Frameworks and Concurrent Contexts

1.  **Spring/Framework Exception Handling**
    * The role of **Unchecked Exceptions in Enterprise:** How frameworks like Spring use `RuntimeException` to trigger declarative transactional rollbacks.
    * **Centralized Web Exception Handling:** Using annotations like `@ControllerAdvice` and `@ExceptionHandler` in REST APIs.

2.  **Concurrency and Exceptions**
    * Handling exceptions in `Runnable` vs. `Callable`.
    * Using the **`Future`** object's `get()` method to retrieve exceptions thrown by asynchronously executed tasks.

3.  **Transactional Exceptions**
    * Understanding the distinction between exceptions that automatically trigger a database transaction **rollback** and those that allow a **commit**.
