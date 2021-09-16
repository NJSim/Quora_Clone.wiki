# Database Schema
### database configuration
    * "database": "mora_development"
    * "username": "mora_development_app",
    * "password": "password",
### migration/seeding sequence
    * topics
    * users
    * questions
    * question_topics
    * answers
    * comments
## `users`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| user_name | varchar(50) | not null  |
| email | varchar(255) | not null, unique |
| occupation | varchar(100) |   |
| hashed_password | varchar(255) | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## `questions`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| user_id  | int  | fk, references users table(id), not null |
| title | text | not null, max length 500 |
| description | text | |
| votes | int | default 0, not negative |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* user_id is foreign key, references user table(id), relation is one to many 
  * One question belongs to one user
  * One user has many questions
* TBD : type of title is text or varchar? max length?
* TBD : description nullable?
## `answers`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
|id  | int  | pk, not null, unique  |
| user_id  | int  | fk, references users table(id), not null |
| question_id  | int  | fk, references questions table(id), not null |
| content | text  | not null  |
| votes | int | default 0, not negative |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* user_id is foreign key, references user table(id), relation is one to many 
  * One answer belongs to one user
  * One user has many answers
* question_id is foreign key, references question table(id), relation is one to many 
  * One answer belongs to one question
  * One question has many answers
## `comments`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
|id  | int  | pk, not null, unique  |
| answer_id  | int  | fk, references answers table(id), not null |
| user_id  | int  | fk, references users table(id), not null |
| content | text  | not null  |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* user_id is foreign key, references user table(id), relation is one to many 
  * One comments belongs to one user
  * One user has many comments
* answer_id is foreign key, references answers table(id), relation is one to many 
  * One comment belongs to one answer
  * One answer has many comments
## `topics`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
|id  | int  | pk, not null, unique  |
| name | enum  | not null  |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* [enum data type please reference here](https://www.postgresql.org/docs/9.1/datatype-enum.html) 
* TBD topic details
## `question_topics`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
|id  | int  | pk, not null, unique  |
| question_id  | int  | fk, references questions table(id), not null |
| topic_id  | int  | fk, references topics table(id), not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* This is a join table, define the relationship between questions and topics is many to many
  *  Question.belongsToMany(Topic, {
     through: "questions_topics",
     foreignKey: "question_id",
     otherKey: "topic_id"
     });
  *  Topic.belongsToMany(Question, {
     through: "questions_topics",
     foreignKey: "topic_id",
     otherKey: "question_id"
     });