## Database Schema

### `users`

| column name       	| data type 	| details                   	|
|-------------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `username`        	| string    	| not null              	|
| `password`    	| string    	| not null                  	|

### `figure_handle`

| column name      	| data type 	| details               	|
|------------------	|-----------	|-----------------------	|
| `id`             	| integer   	| not null, primary key 	|
| `figure_handle` 	| string        | not null              	|


### `figure_tweets`

| column name      	| data type 	| details               	|
|------------------	|-----------	|-----------------------	|
| `id`             	| integer   	| not null, primary key 	|
| `figure_handle_id` 	| integer       | not null              	|
| `tweets`      	| string        | not null              	|


### `tweet_sentiment`

| column name      	| data type 	| details               	|
|------------------	|-----------	|-----------------------	|
| `id`             	| integer   	| not null, primary key 	|
| `figure_handle_id` 	| string        | not null              	|
| `combined_tweets`     | string        | not null              	|
| `sentiment_score`     | integer       | not null              	|

### `comments`

| column name      	| data type 	| details               	|
|------------------	|-----------	|-----------------------	|
| `id`             	| integer   	| not null, primary key 	|
| `body`             	| string        | not null               	|