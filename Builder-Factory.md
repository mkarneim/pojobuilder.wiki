A Builder Factory is a method for creating a pojobuilder instance with default values.

```java
/**
* This is a builder factory that creates a new OrderBuilder with some default values.
*/
public static OrderBuilder $Order() {
    return new OrderBuilder().withId( 100L).withItems( new ArrayList<Item>());
}
```
From your application code you could use the factory method like this:
```java
    Customer aCustomer = ...
    Order order = $Order().withCustomer( aCustomer).build();
```

