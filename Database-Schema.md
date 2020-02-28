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
`school_id`|integer|foreign key, indexed
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `school_id` references `schools`
* index on `username, unique true`
* index on `email, unique true`
* index on `session_token, unique true`
* index on `school_id`

## `sets`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`title`|string|not null
`description`|string|not null
`visibility`|string|not null
`editability`|string|not null
`view_password_digest`|string|allows users with password to view set
`edit_password_digest`|string|allows users with password to edit set
`progress`|integer|not null
`owner_id`|integer|not null, indexed, foreign key
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `owner_id` references `users`
* index on `owner_id`

## `set_studies`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`progress`|integer|not null
`set_id`|integer|not null, indexed unique with `studier_id`, foreign key
`studier_id`|integer|not null, indexed unique with `set_id`, foreign key
* `set_id` references `sets`
* `studier_id` references `users`
* index on `[:set_id, :studier_id], unique: true`

## `ratings`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`value`|integer|not null
`set_id`|integer|not null, indexed unique with `rater_id`, foreign key
`rater_id`|integer|not null, indexed unique with `set_id`, foreign key
* `set_id` references `sets`
* `rater_id` references `users`
* index on `[:set_id, :rater_id], unique: true`

## `cards`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`term`|text|not null
`definition`|text|not null
`order`|integer|not null
`set_id`|integer|not null, indexed, foreign key
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `set_id` references `sets`
* index on `set_id`

## `card_studies`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`correctness_count`|integer|not null
`mastery_count`|integer|not null
`card_id`|integer|not null, indexed unique with `studier_id`, foreign key
`studier_id`|integer|not null, indexed unique with `set_id`, foreign key
* `card_id` references `cards`
* `studier_id` references `users`
* index on `[:card_id, :studier_id], unique: true`

## `card_stars`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`starred`|boolean|not null
`card_id`|integer|not null, indexed unique with `studier_id`, foreign key
`studier_id`|integer|not null, indexed unique with `set_id`, foreign key
* `card_id` references `cards`
* `studier_id` references `users`
* index on `[:card_id, :studier_id], unique: true`

## `folders`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`name`|string|not null, indexed unique with `owner_id`
`description`|text| 
`owner_id`|integer|not null, indexed unique with `name`, foreign key
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `owner_id` references `users`
* index on `[:name, :owner_id], unique: true`

## `folder_sets`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`set_id`|integer|not null, indexed unique with `folder_id`, foreign key
`folder_id`|integer|not null, indexed unique with `set_id`, foreign key
* `set_id` references `sets`
* `folder_id` references `folders`
* index on `[:set_id, :folder_id], unique: true`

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
* `owner_id` references `users`
* index on `owner_id`

## `class_memberships`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`member_id`|integer|not null, indexed unique with `class_id`, foreign key
`class_id`|integer|not null, indexed unique with `user_id`, foreign key
* `member_id` references `users`
* `class_id` references `classes`
* index on `[:member_id, :class_id], unique: true`

## `schools`
**column name**|**data type**|**details**
-----|-----|-----
`id`|integer|not null, primary key
`name`|string|not null
`city`|string|not null
`state`|string|
`country`|string|not null