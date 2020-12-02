# Postgres Database Schema

## `users`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| email           	| string    	| not null, indexed, unique 	|
| username        	| string    	| not null, indexed, unique 	|
| displayed_name  	| string    	| indexed                   	|
| password_digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, indexed, unique 	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `channels`
note: channels are for channel messages
| column name   	| data type 	| details                        	|
|---------------	|-----------	|--------------------------------	|
| id            	| integer   	| not null, primary key          	|
| channel_name          	| text      	| not null                       	|
| user_id        	| integer   	| not null, indexed, foreign key 	|
| created_at    	| datetime  	| not null                       	|
| updated_at    	| datetime  	| not null                       	|

* index on `author_id` references `users`
* index on `author_id`

## `directmessages`
note: messages among users
| column name   	| data type 	| details                        	|
|---------------	|-----------	|--------------------------------	|
| id            	| integer   	| not null, primary key          	|
| body          	| text      	| not null                       	|
| chatter_ids     	| integer   	| not null, indexed, foreign keys 	|     not sure?
| created_at    	| datetime  	| not null                       	|
| updated_at    	| datetime  	| not null                       	|