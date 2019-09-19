The database back end is detached from our REST API through interfaces. Their reference implementation uses [JPA](https://en.wikipedia.org/wiki/Java_Persistence_API) with [Hibernate](https://www.hibernate.org/).

# JPA Configuration
All JPA Configuration is located in the `./src/main/resources/META-INF/persistence.xml`-File. It contains configuration for persistence units to be bootstrapped and used by JPA. You can add and edit persistence units here.
With those units you can switch the database back ends used by JPA.

## Persistence Units
### General
Persistence units contain are writtin in xml within the already mentioned persistence.xml. You may provide an a description of your persistence unit with 'persistence'-tags if you like, although it is highly recommended. Depending on your backend you need to define a provider within 'provider'-tags, e.g. 'org.hibernate.jpa.HibernatePersistenceProvider' for a Hibernate backend. At last you need to define all properties you want to use with your backend.
### Properties
Properties are defined within 'properties'-tags as follows:
    
    <property name="fancy.property.name" value="fancyvalue" />
    
Here is a list of important properties:

* javax.persistence.jdbc.url: The url to your database.
* javax.persistence.jdbc.user: The database user. Make sure this user has full privileges on your database
* javax.persistence.jdbc.password: Your password. Caution: This is in plaintext!

Further a list of Hibernate specific properties:

* hibernate.dialect: This depends on your database and its version. Make sure to use the correct dialect!
* hibernate.show.sql: If true, hibernate logs all database statements for debugging.
* hibernate.hbm2ddl.auto: This value decides general usage of database. Not all dialects support all hbm2ddl values. The value "update" should work with most to all dialects.

## EntityManagerFactory
Note that JPA uses EntityManager-Objects to communicate with the database. Those are provided from an EntityManagerFactory which needs to be initialized with a persistence unit (see above). Note that choice of persistence units happens while initializing the EntityManagerFactory.

In our reference implementation you can find it in the `de.tudarmstadt.informatik.ukp.athenakp.database.jpa.PersistenceManager` class.

# Other Database Back Ends
Switching from JPA to other database back ends involves a lot more work than just switching the bootstrapped persistence unit of JPA. It requires initialization of the new back end and implementation of all interfaces located in the `de.tudarmstadt.informatik.ukp.athenakp.database.access` package.
