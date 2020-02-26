# Database Schema (Work in Progress)

## `users`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`username`|string|not null, indexed, unique
`email`|string|not null, indexed, unique
`password\_digest`|string|not null
`session\_token`|string|not null, indexed, unique
`account\_type`|string|not null
`status\_level`|string| 
`night\_mode`|boolean|not null
`school\_id`|integer| 
`created\_at`|datetime|not null
`updated\_at`|datetime|not null

## `sets`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`title`|string|not null
`description`|string|not null
`visibility`|string|not null
`editability`|string|not null
`view`\_password\_digest|string| 
`edit`\_password\_digest|string| 
`progress`|integer|not null
`created\_at`|datetime|not null
`updated\_at`|datetime|not null

## `ratings`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`rater\_id`|integer|not null, indexed unique with set\_id
`set\_id`|integer|not null, indexed unique with rater\_id
`value`|integer|not null

## `cards`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`term`|text|not null
`definition`|text|not null
`order`|integer|not null
`starred`|boolean|not null
`correctness\_count`|integer|not null
`set\_id`|integer|not null
`created\_at`|datetime|not null
`updated\_at`|datetime|not null

## `folders`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`name`|string|not null, indexed with owner\_id unique
`description`|text| 
`owner\_id`|integer|not null, indexed wih name unique, indexed
`created\_at`|datetime|not null
`updated\_at`|datetime|not null

## `folder_sets`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`set\_id`|integer|not null, indexed unique with folder\_id
`folder\_id`|integer|not null, indexed unique with set\_id

## `classes`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`name`|string|not null, indexed, unique
`description`|text| 
`member\_moderation`|boolean|not null
`owner\_id`|integer|not null, indexed
`join\_link`|string|not null
`created\_at`|datetime|not null
`updated\_at`|datetime|not null

## `class_members`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`member\_id`|integer|not null, indexed unique with class\_id
`class\_id`|integer|not null, indexed unique with user\_id

## `schools`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`name`|string|not null
`city`|string|not null
`state`|string|not null
`country`|string|not null