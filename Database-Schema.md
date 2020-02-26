# Database Schema (Work in Progress)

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

## Sets
**column name**|**data type**|**details**
-----|-----|-----
id|integer|not null, primary key
title|string|not null
description|string|not null
visibility|string|not null
editability|string|not null
view\_password\_digest|string| 
edit\_password\_digest|string| 
progress|integer|not null
created\_at|datetime|not null
updated\_at|datetime|not null

## Cards
**column name**|**data type**|**details**
-----|-----|-----
id|integer|not null, primary key
term|text|not null
definition|text|not null
order|integer|not null
starred|boolean|not null
correctness\_count|integer|not null
set\_id|integer|not null
created\_at|datetime|not null
updated\_at|datetime|not null