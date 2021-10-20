Database Schema

## Users
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| first_name      	| string(50)  	| not null         	|
| last_name       	| string(50)  	| not null         	|
| email          	| string(150) 	| not null, unique 	|
| hashed_password 	| string(255) 	| not null         	|
| bio                   | text          | not null              |
| martial_art_id        | integer       |                       |
| rank_id               | integer       |                       |
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

<br>
<be>

## UserPhotos
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| photo_url             | text          | not null              |


<br>
<be>

## StudioJoin

| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| user_id               | integer       | not null              |
| studio_id             | integer       | not null              |

<br>
<be>

## FollowJoin
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| studio_id             | integer       | not null              |
| studio_id             | integer       | not null              |


<br>
<be>

## MartialArts
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| name                  | varchar(100)  | not null              |
| art_type              | varchar(100)  | not null              |
| bio                   | text          | not null              |
| region                | varchar(100)  | not null              |

<br>
<be>

## MartialArtRankJoin
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| martail_art_id        | integer       | not null              |
| rank_id               | integer       | not null              |

<br>
<be>

## MartialArtRanks
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| name                  | varchar(30)   | not null              |
| rank_number           | int           | not null              |

<br>
<be>


## Studios
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| martial_art_id        | integer       | not null              |
| federation_name       | varchar(60)   |                       |
| federation_id         | int           |                       |
| address               | text          | not null              |
| owner_id              | int           | not null              |
| phone_contact         | int           | not null              |
| email_contact         | varchar       | not null              |

<br>
<be>

## StudioPhotos
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| studio_id             | integer       | not null              |
| photo_url             | text          | not null              |


<br>
<be>

## StudioReviews
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| studio_id             | integer       | not null              |
| title                 | varchar(100)  | not null              |
| content               | text          | not null              |
| rating                | integer       | not null              |

<br>
<be>

## StudioEvents
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| title                 | varchar(100)  | not null              |
| description           | text          | not null              |
| event_date            | datetime      | not null              |
| location              | text          | not null              |

<br>
<be>

## StudioSchedule
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| studio_id             | integer       | not null              |
| class_name            | varchar(256)  | not null              |
| description           | text          | not null              |
| start_time            | datetime      | not null              |
| end_time              | datetime      | not null              |
 ![Database Diagram visual](https://github.com/goldeneye5671/MAcenter/blob/main/Screen%20Shot%202021-10-20%20at%205.51.23%20AM.png)