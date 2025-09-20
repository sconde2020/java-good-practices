# 20 Best Java Development Practices for Clean Code

Writing clean code is essential for maintainability, readability, and scalability.   
Here are 20 best practices for Java developers, each explained with good and bad examples.

---

## 1. **Use Meaningful Names**
**Bad:**
```java
int x = 5;
```
**Good:**
```java
int maxRetries = 5;
```
*Choose descriptive names that reveal intent and domain meaning.*  
*Names should tell the reader what the variable or method represents without needing extra comments.*

## 2. **Keep Methods Short**
**Bad:**
```java
void processOrder() {
    // 100+ lines of code
}
```
**Good:**
```java
void validateOrder() { /* ... */ }
void chargeCustomer() { /* ... */ }
void sendConfirmation() { /* ... */ }
```
*Short methods are easier to read, test, and reuse.*    
*Each method should do one clear action and fit comfortably on a single screen.*

## 3. **Single Responsibility Principle**
**Bad:**
```java
class UserManager {
    void saveUser() { /* ... */ }
    void sendEmail() { /* ... */ }
}
```
**Good:**
```java
class UserRepository { /* Handles user data */ }
class EmailService { /* Handles email sending */ }
```
*Each class should have **one reason to change**.*  
*Splitting responsibilities makes code easier to maintain and extend.*

## 4. **Avoid Magic Numbers**
**Bad:**
```java
if (score > 42) { /* ... */ }
```
**Good:**
```java
final int PASSING_SCORE = 42;
if (score > PASSING_SCORE) { /* ... */ }
```
*Use **named constants** to express meaning and avoid confusion when the value changes later.*

## 5. **Use Proper Indentation**
**Bad:**
```java
if (isValid) {
process();
}
```
**Good:**
```java
if (isValid) {
    process();
}
```
*Consistent indentation and spacing improve readability and reduce errors when nesting conditions or stream operations.*  

## 6. **Limit Line Length**
**Bad:**
```java
String result = someService.processRequest(request, user, config, logger, retryCount, timeout, callback, errorHandler, metricsCollector);
```
**Good:**
```java
String result = someService.processRequest(
    request, user, config, logger, retryCount, timeout, callback, errorHandler, metricsCollector
);
```
*Keep lines under ~120 characters.*  
*Break long method calls or stream chains into multiple lines for easier diffing and review.*

## 7. **Comment Wisely**
**Bad:**
```java
// increment i
i++;
```
**Good:**
```java
// Retry sending email in case of network failure
```
*Explain **why** the code exists, not what it literally does.*
*Good comments give context, assumptions, or reasoning that the code itself cannot express.*

## 8. **Use Standard Naming Conventions**
**Bad:**
```java
class orderservice { }
void Calculate_total() { }
```
**Good:**
```java
class OrderService { }
void calculateTotal() { }
```
*Follow Java conventions (PascalCase for classes, camelCase for methods/variables).*  
*Consistent naming helps other developers navigate the code quickly.*  

## 9. **Prefer Interfaces Over Abstract Classes**
**Bad:**
```java
abstract class PaymentProcessor { abstract void process(); }
```
**Good:**
```java
interface PaymentProcessor { void process(); }
```
*Interfaces allow multiple inheritance of behavior and encourage loose coupling.*  
*Use them for contracts and inject implementations where needed.*

## 10. **Handle Exceptions Properly**
**Bad:**
```java
try {
    // code
} catch (Exception e) {
    // ignore
}
```
**Good:**
```java
try {
    // code
} catch (IOException e) {
    logger.error("Failed to read file", e);
}
```
*Catch s**pecific exceptions** and handle or log them meaningfully.*  
*Ignoring exceptions hides bugs and complicates debugging.*

## 11. **Avoid Deep Nesting**
**Bad:**
```java
if (a) {
    if (b) {
        if (c) {
            // ...
        }
    }
}
```
**Good:**
```java
if (!a || !b || !c) return;
// ...
```
*Use guard clauses or extract methods to avoid “arrow-shaped” code.*  
*Flatter structures improve clarity and testability.*

## 12. **Write Unit Tests**
**Bad:**
```java
// No tests
```
**Good:**
```java
@Test
void testCalculateTotal() { /* ... */ }
```
*Automated tests ensure correctness, prevent regressions, and document expected behavior.*  
*Frameworks like JUnit and Mockito make testing fast and reliable.*

## 13. **Use Immutable Objects Where Possible**
**Bad:**
```java
class Address {
    String city;
    void setCity(String city) { this.city = city; }
}
```
**Good:**
```java
final class Address {
    private final String city;
    Address(String city) { this.city = city; }
    String getCity() { return city; }
}
```
*mmutable objects are thread-safe and easier to reason about because their state never changes after creation.*

## 14. **Minimize Use of Static Methods**
**Bad:**
```java
class Utils {
    static void process() { /* ... */ }
}
```
**Good:**
```java
class Processor {
    void process() { /* ... */ }
}
```
*Prefer **instance methods** when behavior might need to change, be overridden, or mocked in tests.*  
*Static utility methods are fine for pure, stateless helpers, but overusing them creates rigid, hard-to-test code.*

## 15. **Favor Composition Over Inheritance**
**Bad:**
```java
class Car extends Engine { }
```
**Good:**
```java
class Engine { }
class Car { private Engine engine; }
```
*Composition allows reusing behavior by assembling objects rather than forcing a parent-child relationship.*  
*It reduces tight coupling and increases flexibility.*

## 16. **Use Streams and Lambdas Wisely**
**Bad:**
```java
List<Integer> result = list.stream()
    .map(x -> {
        if (x > 10) return Optional.of(x);
        else return Optional.empty();
    })
    .filter(Optional::isPresent)
    .map(Optional::get)
    .collect(Collectors.toList());
```
**Good:**
```java
List<Integer> result = list.stream()
    .filter(x -> x > 10)
    .collect(Collectors.toList());
```
*Streams and lambdas provide concise, functional-style operations (filtering, mapping, reducing).*  
*Use them to express what to do instead of how, but avoid overly complex pipelines that hurt readability.*

## 17. **Avoid Side Effects**
**Bad:**
```java
int increment(int x) {
    globalCounter++;
    return x + 1;
}
```
**Good:**
```java
int increment(int x) {
    return x + 1;
}
```
*Methods should be predictable and not modify external state unexpectedly.*  
*Pure functions are easier to test and parallelize (important when using streams).*

## 18. **Document Public APIs**
**Bad:**
```java
double calculateTotal() { /* ... */ }
```
**Good:**
```java
/**
 * Calculates the total price of all items in the cart.
 * @return total price
 */
double calculateTotal();
```
*Public classes and methods form a contract with users of your API.*  
*Use Javadoc to describe parameters, return values, and side effects.*  

## 19. **Remove Dead Code**
**Bad:**
```java
void unusedMethod() { /* ... */ }
```
**Good:**
```java
// Remove unusedMethod
```
*Delete unused variables, methods, and classes.*  
*Dead code increases maintenance costs and confuses readers.*

## 20. **Refactor Regularly**
**Bad:**
```java
// Leave code unchanged even as requirements evolve
```
**Good:**
```java
// Continuously improve code structure for clarity and maintainability
```
*Regular refactoring keeps code healthy.*  
*Replace old loops with streams, extract reusable methods, and simplify logic as you learn more about the problem domain.*

---

Following these practices will help you write **clean, maintainable, and robust Java code** that remains easy to evolve as your project grows.


