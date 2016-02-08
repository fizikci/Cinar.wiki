# Cinar Technology

Cinar Technology is a group of frameworks and applications for dotNet developers. It is developed by a couple of seasoned developers and extensively used by them for their professional or personal projects.

## Cinar Database

- A data access layer framework with support for ORM.
- Provides a common interface for the following RDBMS:
    * MySQL
    * MS SQL Server
    * PostgreSQL
    * SQLite
- Provides database metadata (tables, columns, views, indexes, constraints, etc)
<code>
    // connect any database
    Database db = new Database(Provider.MySQL, host, dbName, userName, password, 30);
    // get a value from database
    int lastId = db.Get<int>("SELECT MAX(id) FROM product");
    // get a full DataTable from database
    DataTable dt = db.GetDataTable("SELECT id, name FROM contact");
    // list tables
    foreach(Table table in db.Tables)
        Console.WriteLine(table.Name);
</code>

## Cinar Database Tools

- It is an SQL client (to connect any database server and execute SQL code)
- Same interface with different RDBMS: Microsoft SQL, MySQL, PostgreSQL, SQLite
- Lists database objects like table, view, constraint, index, allows to manipulate them or add new ones
- Helps developer to list, edit, delete and update data
- Provides schema or data transfer from one db to another (for example: from MySQL to SQLite)
- Dump a database by using any database format.
- Contains an SQL editor with syntax highlighting and code completion
- Provides Cinar Script to let you create complex SQL scripts.
- Contains tools to explore an existing database.
- Lets you work with diagrams
- Checks the normalization of the database and lets you correct it easily.
- Creates tables easily by using class metadata in a dotNet dll.
- Allows you create scheduled tasks by using Cinar Script.
- Allows to diff two database to see differences
- Contains fully functional code generation framework

