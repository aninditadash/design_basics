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

**State Machine Pattern:** Enums combined with abstract methods make lightweight, self-contained state machines where every state controls its own valid transitions. Enum constants are singletons, so they work best when state transitions depend on passed-in context rather than mutable fields stored on the state itself.

```java
public enum OrderState {
    NEW {
        @Override
        public OrderState next() {
            return PAID;
        }
    },
    PAID {
        @Override
        public OrderState next() {
            return SHIPPED;
        }
    },
    SHIPPED {
        @Override
        public OrderState next() {
            return DELIVERED;
        }
    },
    DELIVERED {
        @Override
        public OrderState next() {
            throw new IllegalStateException("Order is already delivered.");
        }
    };

    public abstract OrderState next();
}

// Usage:
// OrderState current = OrderState.NEW;
// current = current.next(); // Transitions cleanly to PAID
```

**Strategy Pattern:** When we have a fixed, known set of algorithms or business rules, an enum can encapsulate each strategy cleanly without creating dozens of separate classes. Every constant implements a shared contract (either via an abstract method or a functional interface field), allowing callers to select and execute strategies dynamically.

```java
import java.util.function.UnaryOperator;

public enum DiscountStrategy {
    NONE(price -> price),
    SEASONAL(price -> price * 0.90),
    VIP(price -> price * 0.75);

    private final UnaryOperator<Double> calculator;

    DiscountStrategy(UnaryOperator<Double> calculator) {
        this.calculator = calculator;
    }

    public double apply(double price) {
        return calculator.apply(price);
    }
}

// Usage:
// double finalPrice = DiscountStrategy.VIP.apply(100.0); // 75.0
```

**Chain of Responsibility Pattern:** We can link enum constants in declaration order using values() and ordinal() to pass a request through a fixed sequence of handlers until one processes it.

```java
public enum SupportLevel {
    TIER_1_BOT {
        @Override
        public boolean canHandle(int severity) { return severity <= 1; }
    },
    TIER_2_AGENT {
        @Override
        public boolean canHandle(int severity) { return severity <= 3; }
    },
    TIER_3_ENGINEER {
        @Override
        public boolean canHandle(int severity) { return true; }
    };

    public abstract boolean canHandle(int severity);

    public static SupportLevel routeTicket(int severity) {
        for (SupportLevel level : values()) {
            if (level.canHandle(severity)) {
                return level;
            }
        }
        throw new IllegalArgumentException("Unhandled severity: " + severity);
    }
}
```





