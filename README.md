# Design Basics 

## Design Principles

### Implement Design Patterns Using Java Enums

Java enums natively support several classic _Gang of Four_ design patterns, providing built-in thread safety, serialization protection, and clean polymorphism with minimal boilerplate.

**Singleton Pattern:** A single-element enum is the safest way to implement a Singleton in Java. Since the enum class implements the `Serializable` interface under the hood, the class is guaranteed to be a singleton by the JVM. JVM guarantees that enum constants are instantiated once in a thread-safe manner when the enum class loads. Unlike traditional class-based singletons, an enum singleton is automatically immune to reflection attacks (`Constructor.newInstance()` throws an exception for enums) and serialization pitfalls (deserializing an enum never creates a duplicate instance).

```java
public enum DatabasePool {
    INSTANCE;

    private final String connectionUrl = "jdbc:postgresql://localhost:5432/app";

    public void executeQuery(String sql) {
        System.out.println("Executing [" + sql + "] on " + connectionUrl);
    }
}

// Usage:
// DatabasePool.INSTANCE.executeQuery("SELECT * FROM users");
```
