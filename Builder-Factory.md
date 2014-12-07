A Builder Factory is a method for **creating a pojobuilder** instance **with default values**.

For example, given the pojo class ```Order.java``` looks like this:
```java
@GeneratePojoBuilder
public class Order {
  public Date date;
  public long id;
  public List<Item> items;
}
```

If you want to build an instance of 'Order' with default values for 'date' and 'items', add the following factory method to some application utility class: 
```java
/**
* This is a builder factory that creates a new OrderBuilder
* with some default values.
*/
public static OrderBuilder $Order() {
  return new OrderBuilder()
    .withDate( new Date())
    .withItems( new ArrayList<Item>());
}
```
The '$'-Sign is just a handy naming convention to distinguish builder related methods and instances.

From your application code you could use the factory method like this:
```java
  Order anOrder = $Order().withId( 100).build();
```
As result you will get 'anOrder' with id:=100, date:=(today) and items:=(an empty list).
