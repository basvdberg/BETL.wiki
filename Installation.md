# Prerequisits

1. SQL Server database on premise or in Azure. 
2. Visual studio 2019 with the following extensions:
  2.1

# Installation

1. Clone the betl solution from Github using Visual studio. 

the latest BETL.sql source file. (i.e. https://github.com/basvdberg/BETL/blob/master/BETL.sql )

2. Create a database called BETL. Make sure that the collation is identical to the database default.  (this is the default setting). 

3. Run BETL.sql inside this database. 
Note: it might give some dependency related errors caused by the order in which the DDL is generated. please ignore them. 

    The module xxxx depends on the missing object yyy. The module will still be created; however, it cannot run successfully 
    until the object exists.

4. Continue with the [Getting started](https://github.com/basvdberg/BETL/wiki/2.-Getting-started) to see BETL in action. 