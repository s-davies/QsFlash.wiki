# Database Schema

## `users`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`username`|string|not null, indexed, unique
`email`|string|not null, indexed, unique
`password_digest`|string|not null
`session_token`|string|not null, indexed, unique
`account_type`|string|not null
`status_level`|string| 
`night_mode`|boolean|not null
`school_id`|integer|foreign key
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `sets`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`title`|string|not null
`description`|string|not null
`visibility`|string|not null
`editability`|string|not null
`view_password_digest`|string| 
`edit_password_digest`|string| 
`progress`|integer|not null
`owner_id`|integer|not null, foreign key
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `ratings`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`rater_id`|integer|not null, indexed unique with `set_id`, foreign key
`set_id`|integer|not null, indexed unique with `rater_id`, foreign key
`value`|integer|not null

## `cards`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`term`|text|not null
`definition`|text|not null
`order`|integer|not null
`starred`|boolean|not null
`correctness_count`|integer|not null
`set_id`|integer|not null, foreign key
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `folders`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`name`|string|not null, indexed with `owner_id` unique
`description`|text| 
`owner_id`|integer|not null, indexed with `name` unique, indexed, foreign key
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `folder_sets`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`set_id`|integer|not null, indexed unique with `folder_id`, foreign key
`folder_id`|integer|not null, indexed unique with `set_id`, foreign key

## `classes`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`name`|string|not null, indexed, unique
`description`|text| 
`member_moderation`|boolean|not null
`owner_id`|integer|not null, indexed, foreign key
`join_link`|string|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `class_memberships`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`member_id`|integer|not null, indexed unique with `class_id`, foreign key
`class_id`|integer|not null, indexed unique with `user_id`, foreign key

## `schools`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`name`|string|not null
`city`|string|not null
`state`|string|not null
`country`|string|not null