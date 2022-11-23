# Object Relational Mapping

> The JDBC code involves both Java Objects (_Object Model_) and SQL queries (_Relational Model_). This makes it difficult to use because an _Object model_ needs to be converted to a _Relational Model_ and vice versa.   
> For example, when executing SQL select queries, the values present in Java Objects need to be copied into SQL queries, but this conversion is not easy because of paradigm mismatch between the two different types of Object models. This "paradigm mismatch" is called the _**Object-Relational Impedance Mismatch**_. 

## Object-Relational Impedance Mismatch

_**Object-Relational Impedance Mismatch**_ is really an umbrella term for a couple of problems that arise when dealing with interactions between Object and Relational Model Objects. 

### Problem of Granularity

### Problem of Inheritance 

### Problem of Identity

### Problem of Associations 

### Problem of Data Navigation

## Object-Relational Mapping (ORM)

_**Object-Relational Mapping**_ (or **_ORM_**) is a technique or design pattern which maps an object model with the relational model.  

ORM resolves Object-Relational Impedance Mismatch by mapping  
- Java Classes to tables in the database
- Instance variables to columns of a table 
- Objects to rows in a database table  

ORM is database independent; all database vendors support ORM.  

To use ORM in Java applications, we can use the **_Java Persistence API_** (or **_JPA_**). 