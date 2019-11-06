**Users**


| Users          	|           	|                          	|
|-------------------	|-----------	|--------------------------	|
| **Column Name**       | **Data Type** | **Details**                 	|
| `email`           	| string    	| not null, unique 	        |
| `password_digest` 	| string    	| not null, indexed,unique 	|
| `session_token`   	| string    	| not null, indexed,unique 	|
| `id`              	| integer   	| not null, primary key    	|
| `username`            | string        | not null, indexed,unique      |



**Restaurant**

| Restaurant  	        |           	        |                 	|
|-------------	        |-----------	        |-----------------	|
| **Column Name** 	| **Data Type** 	| **Details**       	|
| `overview`  	        | body      	        | not null        	|
| `menu`      	        | string    	        | not null        	|
| `twitter`   	        | string    	        | not null,unique 	|


**Reservations**

| Column name   	| Data type 	| Details                      	|
|---------------	|-----------	|------------------------------	|
| `id`            	| integer   	| not null,primary key         	|
| `restaurant_id` 	| integer   	| not null,indexed,foreign key 	|
| `user_id`       	| integer   	| not null,indexed,foreign key 	|
| `party_size`    	| integer   	| not null                     	|
| `date`          	| datetime  	| not null                     	|
| `created_at`    	| datetime  	| not null                     	|
| `updated_at`    	| datetime  	| not null                     	|

* `restaurant_id` references restaurants
* `user_id` references users
* index on `user_id`
* index on `restaurant_id`
* `belongs_to` restaurant
* `belongs_to` user


**Reviews**

| Reviews         	|           	|          	|
|-----------------	|-----------	|----------	|
| **Column Name**     	| **Data Type** | **Details**  	|
| `comment`       	| body      	| not null 	|
| `user_id`       	| integer   	| not null 	|
| `restaurant_id` 	| integer   	| not null 	|


