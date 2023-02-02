[What happens if one @Transactional annotated method is calling another @Transactional annotated method on the same object instance?](https://stackoverflow.com/questions/29230337/what-happens-if-one-transactional-annotated-method-is-calling-another-transact)

[@Transactional method calling another method without @Transactional anotation?](https://stackoverflow.com/questions/6222600/transactional-method-calling-another-method-without-transactional-anotation)

[Spring @Transactional Annotation : Self Invocation](https://stackoverflow.com/questions/23931698/spring-transactional-annotation-self-invocation)

[Transactions with Spring and JPA](https://www.baeldung.com/transaction-configuration-with-jpa-and-spring)

[Transaction Propagation and Isolation in Spring @Transactional](https://www.baeldung.com/spring-transactional-propagation-isolation)

1. Οnly public methods should be annotated with @Transactional <br>
2. If you call a method with a @Transactional annotation from a method with @Transactional belonging to the same Spring Bean, then the called methods transactional behavior will not have any impact on the transaction. But if you call a method with a transaction definition from another method with a transaction definition, and they belong to different Spring Beans, then the code in the called method will follow its own transaction definitions. <br>
3. Any self-invocation calls will not start any transaction even if the method has the @Transactional annotation. This means that only external method calls that come in through the proxy will be intercepted
4. Only run times exceptions (checked exceptions will be rolled back by default). So for unchecked exception we need: @Transactional(rollbackFor= Exception.class)