# **Database Schema**

DB diagram link: [here]


## `Genres`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, unique          |


## `Platforms`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, unique          |


## `Images`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| URL         | string    | not null                  |


## `Users`
| column name   | data type | details                 |
|---------------|-----------|-------------------------|
| id            | integer   | not null, primary key   |
| username      | string    | not null, unique        |
| email         | string    | not null, unique        |
| hashedPassword| string    | not null                |
| imageId       | string    | fk                      |

* imageId references `Images` table


## `VideoGames`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null, unique               |
| description   | text      | not null                       |
| genreId       | integer   | not null, fk                   |
| platformId    | integer   | not null, fk                   |
| imageId       | integer   | fk                             |

* gameGenreId references `Genres` table
* gamePlatformId references `Platforms` table
* imageId references `Images` table


## `Parties`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null, unique               |
| description   | text      | not null                       |
| space         | integer   | not null                       |
| openStatus    | boolean   | not null                       |
| gameId        | integer   | not null, fk                   |
| ownerId       | integer   | not null, fk                   |
| imageId       | integer   | fk                             |

* gameId references `VideoGames` table
* OwnerId references `Users` table
* imageId references `Images` table


## `Requests`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| partyId       | integer   | not null, fk                   |
| userId        | integer   | not null, fk                   |

* partyId references `Parties` table
* userId references `Users` table


## `PartyUsers`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| partyId       | integer   | not null, fk                   |
| userId        | integer   | not null, fk                   |

* partyId references `Parties` table
* userId references `Users` table


## `PartyChat`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| partyId       | integer   | not null, fk                   |
| userId        | integer   | not null, fk                   |
| content       | text      | not null                       |

* partyId references `Parties` table
* userId references `Users` table


[here]: https://drawsql.app/meimei/diagrams/mei-aa-solo-project