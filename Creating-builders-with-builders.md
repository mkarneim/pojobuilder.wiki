Imagine you want to use builders within other builders:
```java
Invoice invoice = new InvoiceBuilder()
    .withRecipient(new RecipientBuilder()
        .withName("Sherlock Holmes")
        .withAddress(new AddressBuilder()
            .withStreet("221b Baker Street")
            .withCity("London")
            .withPostCode("NW1 3RX")
            .build())
        .build())
    .build();
```
The above example is taken from Nat Pryce at http://www.natpryce.com/articles/000714.html.

### How to do this?

Instead of annotating the pojo classes with ``@GeneratePojoBuilder`` you can annotate **factory methods**, and add builder instances as property parameters:
```java
public class PojoFactory {
    
    @GeneratePojoBuilder
    public static Address createAddress() {
        return new Address();
    }   
    
    @GeneratePojoBuilder
    public static Recipient createRecipient( AddressBuilder address) {
        Recipient result = new Recipient();
        if ( address != null) {
            result.address = address.build();
        }
        return result;
    }
    
    @GeneratePojoBuilder
    public static Invoice createInvoice( RecipientBuilder recipient) {
        Invoice result = new Invoice();
        if ( recipient != null) {
            result.recipient = recipient.build();
        }
        return result ;
    }
}
```
Now you have the choice to define the pojo's properties using
* the concrete values
* or by using builder instances.
 