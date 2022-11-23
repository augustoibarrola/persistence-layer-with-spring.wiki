# Persistence Context and `EntityManager`

An _Entity_ object represents a single row in a database column. One should be able to perform database operations usiny only the entity object to modify its respective row in the database table. To do this JPA provides the `EntityManager` interface.  

Methods of the `EntityManager` interface can be used to interact with the database using only entity objects.  

When a group of Entity objects are managed by an `EntityManager`, we call this the **_Persistence Context_**. Every instance of an `EntityManager` has its own **_Persistence Context_**.  

## Entity Life-Cycle within the `EntityManager`'s Persistence Context

> Every entity object has a state in relation to both persistence context and the database. Every entity object has differnt states depending on its relationship with the persistence context. This defines the life cycle of an entity object.

| State                | Description                                                                                                                                                                                                                       |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| New / Transient      | A newly created entity object which has no persistence context associated with it and having no row associated with it in a database table                                                                                        |
| Managed / Persistent | An entity object which has a persistence context and an identifier value associated with it. It may or may not have a row associated with it in a table                                                                           |
| Removed              | An entity object which has a row associated with it in a table and associated with a persistence context, but marked for deletion from the database                                                                               |
| Detached             | An entity object which is no longer associated with a persistence context with which it was previously associated with. This usually happens when the session gets closed or the object was evicted from the persistence context. |

## `EntityManager` Methods 

| Method                                             | Description                                                                                                                                                                                                                                  |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `void persist(Object entityObject)`                | Begins to manage a new Entity Object. When the transaction is commited, a new row representing the Entity Object will be inserted into the database                                                                                          |
| `find(Class entityObjectClass, Object primaryKey)` | Searches the database table based on the `primaryKey` and returns the row as an object of the `entityObjectClass` class. It returns `null` if no row is found in the database. The returned Entity Object will be in the **_Managed_** state |
| `void remove(Object entityObject)`                 | Changes the state of an Entity Object from **_Managed_** to **_Removed_**, and deletes the corresponding database row when the transaction is commited                                                                                      |
| `void detach(Object entityObject)`                 | Detaches the given Entity Object from the Persistence Context it is associated with and changes its state to **_Detached_**                                                                                                                  |