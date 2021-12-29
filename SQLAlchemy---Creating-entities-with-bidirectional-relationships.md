## SQLAlchemy - Creating entities with bidirectional relationships
In this post I am going to show how to add tables with bidirectional relationships to your database using SQLAlchemy. 
I will be showing cases of a one-to-many relationship and a one-to-one relationship.

### 1. One-to-Many
Firstly we will create two tables. A ‘team’ table and a ‘meeting’ table.  As we can imagine ourselves a group can have multiple meetings during a projects runtime. I am going to create a one-to-many relationship from the ‘team’ table to the ‘meeting’ table.
 

We are placing a foreign key from the ‘Team’ table onto our ‘meeting’ table.  Normally a single ‘relationship()’ referencing the  ‘meeting’ table on the ‘team’ table would suffice, but as we want a bidirectional relationship we need also to put another ‘relationship()’ on our ‘meeting’ table that references our ‘team’ table. We also need to connect these two using the ‘back_populates’ parameter.


### 2. One-to-One
When it comes to one-to-one relationships, the code looks a bit different. For the purpose of this example I added two tables: ‘project’ and ‘closure’.  
 
As one may notice the relationship seems to be very similar to the one in the example before, but there is a key difference. While adding the ‘relationship()’ to the project table, we are using the ‘uselist’ parameter, and by setting it to ‘False’ we achieve a one-to-one relationship.
