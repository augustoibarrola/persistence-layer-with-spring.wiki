# Transaction Management with Spring Boot

> Transaction management is important while writing persistence layer code for maintaining database integrity and consistency. If transaction management is not done properly, the database may get corrupted and left in an inconsistent state. This can be done in one of the following two ways: 
> - **Programmatic Transaction Management**
>   - In Programmatic Transaction Management, the following code to manage transactions is written in each method which needs transactions:
> ```java
> Transaction transaction = entityManager.getTransaction();
> try {
>     transaction.begin();
>     // some business logic
>     transaction.commit();
> } catch (Exception exception) {
>     transaction.rollback();
>     throw exception;
> }
> ```