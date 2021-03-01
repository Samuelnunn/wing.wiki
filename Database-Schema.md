Schema of the SQLAlchemy database


## `Users`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| username    | string    | not null, unique |
| email    | string    | not null, unique |
| firstName    | string    | not null |
| lastName     | string    | not null |
| age     | int    | not null |
| bio     | string    | not null |
| genderId    | string    | not null, foreign Key |
| zipCode    | int    | not null |
| hashedPassword | string | not null |
| profilePhotoUrl | string |  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* unique constraint on `username`
* unique constraint on `email`
* `genderId` references `Genders`
* SQLAlchemy `hasMany` `Photos` association
* SQLAlchemy `hasMany` `Messages` association
* SQLAlchemy `hasMany` `Likes` association
* SQLAlchemy `hasMany` `Matches` association
* SQLAlchemy `manyToMany` `Ganders` association


## `Genders`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| genderName      | string    | not null |
* JOIN TABLE*
* `postId` references `Posts` table
* `photoKey` references `Amazon S3`
* SQLAlchemy `belongsTo` `Posts` association

## `GenderPreferences`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| userId     | integer    | not null, foreign key |
| genderId   | integer    | not null, foreign key |
* `userId` references `Users` table
* `genderId` references `Genders`
* SQLAlchemy `belongsTo` `Posts` association


## `Photos`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| photoId      | integer    | not null, foreign key |
| photoKey     | string(S3)  | not null |
* `postId` references `Posts` table
* `photoKey` references `Amazon S3`
* SQLAlchemy `belongsTo` `Posts` association



## `Messages`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| read   | boolean    | not null |
| content  | string    | not null |
| userId      | integer    | not null, foreign key |
| messageSenderId   | integer    | not null, foreign key |
| content  | string    | not null |
* `userId` references `Users` table
 * SQLAlchemy `belongsTo` `Users` table 
* `messageSenderId` references `Users` table 
 * SQLAlchemy `belongsTo` `Users` table

## `Preferences`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| matcherId  | integer   | not null, foreign key |
| matchedId  | integer   | not null, foreign key |
* `matcherId` references `Users` table
* `matchedId` references `Users` table
* SQLAlchemy `belongsTo` `Users` association


## `Matches`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| matcherId  | integer   | not null, foreign key |
| matchedId  | integer   | not null, foreign key |
* `matcherId` references `Users` table
* `matchedId` references `Users` table
* SQLAlchemy `belongsTo` `Users` association
