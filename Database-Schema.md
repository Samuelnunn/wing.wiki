Schema of the SQLAlchemy database


## `Users`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| username    | string    | not null, unique |
| firstName    | string    | not null |
| lastName     | string    | not null |
| age     | int    | not null |
| bio     | string    | not null |
| genderIdentity    | string    | not null |
| zipCode    | int    | not null |
| hashedPassword | string | not null |
| profilePhotoUrl | string |  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* unique constraint on `username`
* unique constraint on `email`
* SQLAlchemy `hasMany` `Posts` association
* SQLAlchemy `hasMany` `Comments` association
* SQLAlchemy `hasMany` `Likes` association
* SQLAlchemy `hasMany` `Follows` association


## `Photos`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| photoId      | integer    | not null, foreign key |
| photoKey     | string(S3)  | not null |
* `postId` references `Posts` table
* `photoKey` references `Amazon S3`
* SQLAlchemy `belongsTo` `Posts` association


## `Comments`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| postId      | integer    | not null, foreign key |
| userId      | integer    | not null, foreign key |
| content     | string       | not null |
* `userId` references `Users` table
* `postId` references `Posts` table
* SQLAlchemy `belongsTo` `Users` association
* SQLAlchemy `belongsTo` `Posts` association
* SQLAlchemy `hasMany` `Likes` association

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


## `Matches`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| matcherId  | integer   | not null, foreign key |
| matchedId  | integer   | not null, foreign key |
* `matcherId` references `Users` table
* `matchedId` references `Users` table
* SQLAlchemy `belongsTo` `Users` association
