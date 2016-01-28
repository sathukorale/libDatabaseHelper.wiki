#Getting to Know libDatabaseHelper

###Introduction

Have ever felt the need for data storing, hence databases, when developing a small scale application, but did not want to, just because developing a database driven application is tedious, time consuming and difficult. This library was designed with the intent of making, the manipulation of databases and records, much easier. No one should have to writer the same or similar code over an over again, even for different entity types within the database. So we have put that tedious task of handling different types and fields and how they map into a database table, into the library. All you have to do is write a class that is extended by _DatabaseEntity_ and another couple of lines, and voila you have a table to store and retrieve data. 

Getting data from the database could not be much easier. You do not have to deal with DataReaders anymore. Ask from the _DatabaseManager_ or _UniversalDataModel_ for an entity with filters of your choosing, and you shall receive (everything in the form of objects - _DatabaseEntities_). You could do the same with filling into a DataGridView, DataTable or even a Form/Control.

Speaking of Windows Forms, now with libDatbaseHelper, you do not have to go around creating windows forms from scratch (even though you could), for editing _DatabaseEntities_. That is what _DatabaseEntityFormGenerator_ executable is for. Let _DatabaseEntityFormGenerator_ generate all the forms you need for all the _DatabaseEntity_ types you have.

Like said before, the general idea is to make, dealing with databases much easier and friendlier. So with this library you can get a running, database driven application in minutes.

However there some limitations, and might even be more. So please go through the list I have identified and decide whether this is the best approach for your application.
* For the moment the only database supported is SQL CE. A MySQL compatible version is on the way and will be introduced in the next couple of weeks.
* As of the current implementation, all of the tables should have a primary key.
* The library depends heavy on .NET's reflection, so this is not going to be the most performance driven application.
* To provide maximum compatibility, the library is built on .NET 3.5.
* The current version or most likely all of the future versions will not support Mono, since the package _System.Data.SqlServerCe_, a vital part of the library, is unavailable under Mono.