This is how it looks like to use builders within builders:
```java
Invoice invoice = new InvoiceBuilder()
    .withRecipient(new RecipientBuilder()
        .withName("Sherlock Holmes")
        .withAddress(new AddressBuilder()
            .withStreet("221b Baker Street")
            .withCity("London")
            .withPostCode("NW1 3RX")
        )
    ).build();
```
This example is taken from Nat Pryce at http://www.natpryce.com/articles/000714.html.

### How to do this?
Create a `Builder` interface with a generic `build()` method like this:
```java
public interface Builder<P> {
  P build();
}
```

Then add the following two directives to the `@GeneratePojoBuilder` annotation in your code:
```java
@GeneratePojoBuilder(
  withBuilderInterface = Builder.class,
  withBuilderProperties = true)
public class Recipient {
  ...
```
This tells PB that the generated `RecipientBuilder` should implement the `Builder` interface, and that it should add `with` methods for every property which accept `Builder` instances.

See [Builder.java] (https://github.com/mkarneim/pojobuilder/blob/master/src/testdata/java/samples/Builder.java), [Recipient.java] (https://github.com/mkarneim/pojobuilder/blob/master/src/testdata/java/samples/Recipient.java), and [Address.java] (https://github.com/mkarneim/pojobuilder/blob/master/src/testdata/java/samples/Address.java) for more information.

After that you have the choice to set the pojo's properties using either
* the concrete value objects
* or by using builder instances.

