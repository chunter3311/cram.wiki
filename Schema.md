# Schema



## Users

| column name  | data type  | details  |
|:-:|:-:|:-:|
|id   | integer  | primary key, not null  |
| username  | string  | not null  |
| email  |  string | not null, unique  |
| password  | binary  | not null  |

## Flashcards

| column name  | data type  | details  |
|:-:|:-:|:-:|
|id   | integer  | primary key, not null  |
| question | string  | nullable  |
| answer | string  | nullable  |
| confidence | integer  | nullable  |
| deckId  | integer  | foreign key: Decks, nullable  |

## Decks

| column name  | data type  | details  |
|:-:|:-:|:-:|
|id   | integer  | primary key, not null  |
| title  | string  | not null  |
| timeStudied | integer | not null  |
| isMastered | boolean  | not null  |
| userId  | integer  | foreign key: Users, not null  |