# Database Schema

## Users
**column name**|**data type**|**details**
-----|-----|-----
id|integer|not null, primary key
username|string|not null, indexed, unique
email|string|not null, indexed, unique
password\_digest|string|not null
session\_token|string|not null, indexed, unique
account\_type|string|not null
status\_level|string| 
night\_mode|boolean|not null
school\_id|integer| 
created\_at|datetime|not null
updated\_at|datetime|not null