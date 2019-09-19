The whole database structure is defined by the model classes. You can find these under `de.tudarmstadt.informatik.ukp.athena.knowledgebase.database.models`
If you want to extend/change the database, you probably want to do one of the following:
- Add new fields to an existing table
- Add a new table
- Create a new reference/change between two tables

## Adding a new field
To add a new field to an existing table you simply have to add a field and the corresponding getter and setter to the class which represents the table (they are usually named similar to the table). Additionally, you have to add the annotation `@Column(name = "string")` from `javax.persistence` to said field, where `string` is the name of the field in the database. After restarting the database you should have your new column in place. We recommend to only use simple the simple Java data-types, which are described [here](https://www.objectdb.com/java/jpa/entity/types#Simple_Java_Data_Types_). This helps to maintain a clean database.
If you want to know more about the possibilities to specify what should be possible in the column, take a look [here](https://javaee.github.io/javaee-spec/javadocs/javax/persistence/Column.html)

## Adding a new table
To add a new table to the database you have to do multiple steps.
The first step is to create a new model class. This class needs the annotations `@Entity` and `@Table(name = "string")`, where `string` is the name of the table in the database. This name should be similar to the name of the class. While this is not necessary, it helps with organisation and debugging. Also not necessary, but helpful, is letting the model class be a child of the `Model` class found in the package described above. It contains multiple helpful functions, like methods to compare the values of model objects between multiple objects.  
Now you can add all the wanted fields to the table, like described above.  
To finish the class of the model you now have to designate a primary key (PK). You can do this by adding `@Id` to a field. This PK should have a unique value for each entry of the table.  
Alternatively you can create a new field with the type `long` and add the annotations `@Id` and `@GeneratedValue(strategy = GenerationType.AUTO)`.  
We recommend to mark the PK with an ID-suffix as naming convention to help identify these fields faster.  
In order for the API to detect your new model, you have to add its class to the class array in the static initializer of `de.tudarmstadt.informatik.ukp.athena.knowledgebase.api.RequestVerifier`. The rest is done by the API automagically.
For enum fields to be accessible by the database they also have to be added in the initialisier.     
To finalise the table you have to create an access-class. This can be similar to the existing access-classes, except you have to change the parameter-types and return-types to your model-class. Now the table should be generated when you add your first entry.

## Adding/Changing a reference between two tables
To link between two tables you have to first decided if it's a one-to-one, one-to-many, or many-to-many relation.  
If it's a one-to-one relation, create a field in each model and add the annotation `@OneToOne`. 
If it's a one-to-many relation, create a set of referenced models in the lone standing model and annotate it with `@OneToMany`. The multiply referenced model needs a field which references the lone object. This field also needs an `@JoinColumn(name = "string")` annotation, where `string` is the PK of the lone model.  
If it's a many-tomany relation, a join-table has to be defined. You can define this if you annotate one of the fields as shown in the following example between author and paper when annotating the `papers` field in the person model:
```
@JoinTable(
	name = "author_paper",
	joinColumns = { @JoinColumn(name = "authorID") },
	inverseJoinColumns = { @JoinColumn(name = "paperID") }
	)
```
Furthermore, you have to add the annotation `@Hierarchy(entityName = "string")` to the field, where `string` is the _lowercase_ name of the _other_ entity (in the example above, this would be `paper`). This annotation assures that the hierarchy between two models is correctly detected by our API.\
(Note: It is recommended to give object relationships a `@JsonIgnore` annotation. This prevents stack overflows while scraping big amounts of data.)