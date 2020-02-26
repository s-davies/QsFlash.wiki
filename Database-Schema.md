# Database Schema

**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
username|string|not null, indexed, unique
email|string|not null, indexed, unique
account\_type|string|not null
profile\_pic\_url|string|not null
status|string| 
night\_mode|boolean|not null
school\_id|integer| 
password\_digest|string|not null
session\_token|string|not null, indexed, unique
created\_at|datetime|not null
updated\_at|datetime|not null