# Postgres Database Schema

## `users`
| column name     	| data type 	| details                    	 |
|-----------------	|-----------	|--------------------------- 	 |
| id              	| integer   	| not null, primary key      	 |
| email           	| string    	| not null, indexed, unique 	 |
| username        	| string    	| not null, indexed, unique 	 |
| displayed_name  	| string    	| indexed                   	 |
| image_url      	| string    	| not null                   	 |
| password_digest 	| string    	| not null                  	 |
| session_token   	| string    	| not null, indexed, unique      |
| created_at      	| datetime  	| not null                  	 |
| updated_at      	| datetime  	| not null                  	 |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `channels`
note: channels are for channel messages
| column name   	| data type 	| details                        	|
|---------------	|-----------	|--------------------------------	|
| id            	| integer   	| not null, primary key          	|
| channel_name          | text      	| not null                       	|
| message_id     	| integer   	| not null, indexed, foreign key, maybe[]| 
| member_id        	| integer   	| not null, indexed, foreign key 	|
| created_at    	| datetime  	| not null                       	|
| updated_at    	| datetime  	| not null                       	|
* `member_id` references `users`

## `channel_messages`
note: messages among users
| column name   	| data type 	| details                        	|
|---------------	|-----------	|--------------------------------	|
| id            	| integer   	| not null, primary key, indexed        |
| body          	| text      	| not null                       	|
| author_id     	| integer   	| not null, indexed, foreign key 	| 
| created_at    	| datetime  	| not null                       	|
| updated_at    	| datetime  	| not null                       	|
* index on `author_id` 
* `author_id` references `users`


## `direct_messages`
note: messages among users
| column name   	| data type 	| details                        	|
|---------------	|-----------	|--------------------------------	|
| id            	| integer   	| not null, primary key          	|
| body          	| text      	| not null                       	|
| author_id     	| integer   	| not null, indexed, foreign key 	| 
| receiver_id     	| integer   	| not null, indexed, foreign keys, [] 	| 
| created_at    	| datetime  	| not null                       	|
| updated_at    	| datetime  	| not null                       	|
* index on `author_id` and `receiver_id`
* `author_id` and `receiver_id` refer to `users`