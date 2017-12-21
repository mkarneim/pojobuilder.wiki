I often hear and sometimes read that PojoBuilder is not that great for generating test data because it seemingly pollutes production code.

The following reasons are given:
1.  PB requires modification of production code because of the ```@GeneratePojoBuilder``` annotation, which has to be placed on the production classes.
2.  PB stores the generated builder classes into the production class tree, hence they are accessibly not only by test code but also by production code.

While it can be discussed if it really is that bad that test code has influence on production code, those specific reasons are not compelling.

1. Actually the [```@GeneratePojoBuilder```](https://github.com/mkarneim/pojobuilder/blob/master/src/main/java/net/karneim/pojobuilder/GeneratePojoBuilder.java) annotation is only visible at _compile-time_ since its [retention policy is CLASS](https://docs.oracle.com/javase/8/docs/api/java/lang/annotation/RetentionPolicy.html#CLASS). During runtime, e.g. by using reflection like [```myPojoClass.getAnnotations()```](https://docs.oracle.com/javase/8/docs/api/java/lang/Class.html#getAnnotations--), it's completely invisible. More particularly, the PB library is not required to be part of your runtime classpath at all.
2. To ensure that the generated builders are part of the test scope only, you can refrain from annotating the pojo class itself. Instead you might want to create a factory class _as part of your test class tree_ and provide an [annotated factory method](https://github.com/mkarneim/pojobuilder#annotating-a-factory-method) for each of your pojos, like in the following example:

```java
public class PojoFactory {
  @GeneratePojoBuilder
  public static Order newOrder() {
    return new Order();
  }

  @GeneratePojoBuilder
  public static Customer newCustomer(String name, String address) {
    // this is an example with mandatory constructor parameters
    return new Customer(name, address);
  }
}
```
While maintaining such a class is a small overhead, this ensures that the generated builders become part of your test class tree only and therefore are not visible to nor accessible by production code by any means.