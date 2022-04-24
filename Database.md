# Database

Django is a full stack environment that allows for database creation and management. Django allows use of external DBMS such as postgres, mySQL, mangoDB, and itself runs on SQLite. 
SQLite is the underlying database system that was chosen due to its ease of use especially in development. Django has what is called an object-relational mapper which enables interaction with the database. Django uses Models to model tables and relations in a database. And ORM is used to query said models and allows for sql like queries using python functionality. Eventually once deployment occurs a move to a a more powerful database might be required which shouldn't be a difficult task as the schema and models and well-defined.

## Schema

For the EPAS system the database starts of with a schema that outlines all the needed tables for a system that deals with many kinds. An UML class diagram was used to model the diagram. The schema went through various changes since the start. The main priority was modelling the user types, the project, the application and linking them together. 

###### Schema Diagram V.1 


<a href="https://ibb.co/chHp06t"><img src="https://i.ibb.co/Jj4bVv2/er-diagram-v1.jpg" alt="er-diagram-v1" border="10" /></a>


###### Schema Diagram V.2


<a href="https://ibb.co/6XZDTmw"><img src="https://i.ibb.co/J3drGKt/newumlv2.jpg" alt="newumlv2" border="10" /></a>



## Models & Migrations

In Django, the models contain the essential field, relations, and behaviours for the data. With each field there are strict types that must be defined much like any other DBMS. And with each change of the database such as the creation or amendment of a table, a migration must occur. Am example of our Project/Post model which shows some of the fields in the Django format. 



```
class Post(models.Model):
    courses = (
    ('CSI4900', 'CSI4900'),
    )
    title = models.CharField(max_length=100, verbose_name='Project name:')
    description = models.TextField(verbose_name='Project description:')
    date_posted = models.DateField(default=timezone.now)
    professor = models.ForeignKey(User, on_delete=models.CASCADE)
    student = models.ForeignKey(User, null=True, on_delete=models.CASCADE, related_name='student')
    desiredNumStudents = models.IntegerField(verbose_name='Ideal number of students')
    maxNumStudents = models.IntegerField(verbose_name='Max number of students:')
    minTermLength = models.IntegerField(verbose_name='Min number of months:')
    maxTermLength = models.IntegerField(verbose_name='Max number of months:')
    relatedProgram = models.CharField(max_length=100, verbose_name='Program:')
    course = models.CharField(
                max_length=100,
                choices=courses,
                blank=True,
                default="null",
                verbose_name='Course:')
    active = models.BooleanField(default=False, verbose_name='Active')
    isApproved = models.BooleanField(default=False, verbose_name='Approve?')
    completed = models.BooleanField(default=False, verbose_name='Mark as complete?')


```

As is shown in the Post table example, which is the main table we use for the project form, each field has rigid types that allow for database safety. With each change to the table such as adding an attribute or deleting migration must occur afterwards. Migration are Django’s way of propagating the changes made to the models.

There are several commands to be aware of after changes :
 
* migrate: responsible for applying and 
* makemigrations: responsible for creating new migrations based on changes already made
* sqlmigrate: shows the SQL statements for the migration


##### The process of migration:

After a change to model:
```
    $ python manage.py makemigrations
```
Read the output to show what had changed in your model. Once its all up to date apply the changes by:
```   
 $ python manage.py migrate
```


Once done changes are made and committed to a migration file which are easily accessible and be compared to previous migrations through the Django generated names. 
	
