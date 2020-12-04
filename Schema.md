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

| column name   	| data type 	| details                        	|
|---------------	|-----------	|--------------------------------	|
| id            	| integer   	| not null, primary key          	|
| channel_name          | text      	| not null                       	|
| public        	| boolean   	|                                	|
| created_at    	| datetime  	| not null                       	|
| updated_at    	| datetime  	| not null                       	|
* `member_id` references `users`

## `members`

| column name   	| data type 	| details                        	|
|---------------	|-----------	|--------------------------------	|
| id        	        | integer   	| not null, indexed, primary key	|
| channel_id        	| integer   	| not null, indexed, foreign key 	|
| member_id        	| integer   	| not null, indexed, foreign key 	|
* `member_id` references `users`
* `channel_id` references `channels`

## `messages`
note: single messages
| column name   	| data type 	| details                        	|
|---------------	|-----------	|--------------------------------	|
| id            	| integer   	| not null, primary key          	|
| body          	| text      	| not null                       	|
| author_id     	| integer   	| not null, indexed, foreign key 	| 
| channel_id     	| integer   	| not null, indexed, foreign key	| 
| created_at    	| datetime  	| not null                       	|
| updated_at    	| datetime  	| not null                       	|
* index on `author_id` and `channel_id`
* `author_id` refers to `users`
* `channel_id` refers to `channels`