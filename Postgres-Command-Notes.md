###Log in to databse
```bash
sudo su - postgres
psql
```
###Show databases
```mysql
\l
```

###Connect to a database
```mysql
\c [db name]
```

###View tables in database
```mysql
\dt
```

###Describe table in database
```mysql
\d+ [table name]
```

###Query rows in table
```mysql
SELECT * FROM [table] where [field] = [characteristic]
```

###Delete rows in table
```mysql
DELETE FROM [table] where [field] = [characteristic] and [another condition]
```