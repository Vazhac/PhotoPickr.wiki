## Users
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| first_name      	| string(50)  	| not null         	|
| last_name       	| string(50)  	| not null         	|
| email          	| string(150) 	| not null, unique 	|
| hashed_password 	| string(255) 	| not null         	|
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

<br>
<br>

## Albums
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| user_id       	| integer  	| foreign key        	|
| album_name       	| string(50)  	| not null         	|
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

- user_id references Users(id)

<br>
<br>

## Photos
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| user_id       	| integer  	| foreign key        	|
| album_id       	| integer  	| foreign key        	|
| filename        	| string(80)  	| not null         	|
| description        	| string(255)  	| not null         	|
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

- album_id references Albums(id)


<br>
<br>

## Favorites
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| album_name          	| String(50)  	| not null              |
| photo_id         	| integer  	| not null         	|
| album_id              | integer       | not null              |
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|


<br>
<br>

## Comments
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| album_id       	| integer  	| foreign key        	|
| photo_id        	| string(50)  	| not null         	|
| content               | string (255)  | not null              |
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|