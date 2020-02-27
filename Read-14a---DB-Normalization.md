## DB Normalization
 - DB normalization is a process used to organize a database into tables and columns. The main idea with this is that a table should be about a *specific* topic and only supporting topics included. 
- Limiting a table to one purpose reduces the number of duplicate data contained within your DB. This eliminates some issues stemming from DB modifications.
- There are three normal forms most databases adhere to using. As tables satisfy each successive database normalization form, they become less prone to database modification anomalies and more focused toward a sole purpose or topic.

### Reasons for DB normalization
- The first is to minimize duplicate data, the second is to minimize or avoid DB modification issues, and the third is to simplify queries. 

## Definition of DB normalization
- There are three common forms of DB normalization: 1st, 2nd, and 3rd normal form. They are abbreviated as 1NF, 2NF, and 3NF, respectively.
- The forms are progressive, meaning that to qualify for 3rd normal form a table must first satisfy the rules for 2nd normal form and 2nd normal form must adhere to those for 1st normal form.
      - First Normal Form - The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.
      - Second Normal Form - The table is in first normal form and all the columns depend on the table's primary key.
      - Third Normal Form - The table is in second normal form and all of its columns are not transitively dependent on the primary key.


