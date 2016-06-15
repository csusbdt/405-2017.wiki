## Instructions

If you don't already have one, create a free account on [Code School](https://www.codeschool.com/).

Complete the [Try SQL tutorial at Code School](https://www.codeschool.com/courses/try-sql).

Once you have finished, make your Code School profile page public so we can verify that you completed the work. There is a button near the upper right hand side of the report card page that lets you set your report card to public.  If we can not view your report card, you will not receive credit for this part of the assignment so make sure that you make it public.  To check that your report card is public, log out of Code School and see if you can view your report card by following the link that you plan to send me.  Here is [my Code School report card](http://www.codeschool.com/users/csusbdt) for example.

Read the [documentation on how to create and use a MySQL database on Cloud9](https://docs.c9.io/docs/setup-a-database).  Create a sample database named _store_ that is modeled after the idea of a store that has to keep track of an inventory and its employees.  Create this database so that it contains 2 tables with the following structures.

_employees table_

| name          | salary |
| --------------|--------|
| Mick Jagg     | 32000  |
| Seth Mitts    | 24000  |
| Unpaid Intern | NULL   |

_inventory table_

| id   | name           | quantity |
|------|----------------|----------|
|    1 | Beds           |        3 |
|    2 | Chairs         |        0 |
|    3 | Tables         |       12 |

This example was contributed by Mark Martinez.

## Command Line Notes

To start and stop the MySQL server:

    mysql-ctl start
    mysql-ctl stop

To open the MySQL command line interface:

    mysql-ctl cli

Other useful information about managing your Cloud9 MySQL server can be found in [Setting Up MySQL](https://docs.c9.io/docs/setting-up-mysql).

## Submission

To complete this assignment, email the teaching assistant a link to your public Code School report card and a link to your Cloud9 workspace so the assistant can check that you created the database with the structure given above.

## Additional

The Code School tutorial is just an introduction to get you started.  Other SQL capabilities that you should learn about at an early stage include the following.

* primary keys
* foreign keys

The following are also important topics to learn about but we will not use these in this course.

* SQL join clause
* transactions

There are a number of other important topics not covered in this course that you should be aware of.  Here are a few I can think of.

* _Redundancy_ is an important topic when systems require high availability.
* _Crash recovery_ is important if preservation of the data is essential.  
* For systems with large tables, you might need to look at _sharding_. 

If you want to work with databases, you need to do a lot of research to build your knowledge and do experiments to attain full mastery.
