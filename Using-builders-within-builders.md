Imagine you want to use builders within other builders:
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
The above example is taken from Nat Pryce at http://www.natpryce.com/articles/000714.html.

### How to do this?
Create a Builder interface with a generic ```build()``` method:
```java
public interface Builder<P> {
  P build();
}
```

Then tell PB that the generated pojo builders should implement it, and that it should use it for building properties as well:
```java
@GeneratePojoBuilder(
  withBuilderInterface = Builder.class,
  withBuilderProperties = true)
public class Recipient {
  ...
```
See [Builder.java] (https://github.com/mkarneim/pojobuilder/blob/master/src/testdata/java/samples/Builder.java), [Recipient.java] (https://github.com/mkarneim/pojobuilder/blob/master/src/testdata/java/samples/Recipient.java), and [Address.java] (https://github.com/mkarneim/pojobuilder/blob/master/src/testdata/java/samples/Address.java) for more information.

Now you have the choice to define the pojo's properties using either
* the concrete values
* or by using builder instances.
