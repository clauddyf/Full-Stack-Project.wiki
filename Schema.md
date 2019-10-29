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


**Reviews**

| Reviews         	|           	|          	|
|-----------------	|-----------	|----------	|
| **Column Name**     	| **Data Type** | **Details**  	|
| `comment`       	| body      	| not null 	|
| `user_id`       	| integer   	| not null 	|
| `restaurant_id` 	| integer   	| not null 	|


