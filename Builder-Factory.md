A Builder Factory is a method for creating a pojobuilder instance with default values.

For example, the following method creates some 'default' builder instance for [Order](http://github.com/mkarneim/pojobuilder/blob/master/samples/src/main/java/samples/bestpractice/Order.java):
```java
/**
* This is a builder factory that creates a new OrderBuilder with some default values.
*/
public static OrderBuilder $Order() {
    return new OrderBuilder().withDate( new Date()).withItems( new ArrayList<Item>());
}
```
The '$'-Sign is just a handy naming convention to distinguish builder related methods and instances.

From your application code you could use the factory method like this:
```java
    Order anOrder = $Order().withId( 100).build();
```
As result you will get 'anOrder' with id:=100, date:=(today) and items:=(an empty list).
