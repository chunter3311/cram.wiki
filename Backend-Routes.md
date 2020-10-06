# Backend Routes

## Session

* POST api/session
  * Logs in a user
* DELETE api/session
  * Logs out user

## Users

* GET api/users/{id}
  * Returns a user and their decks based on id
* POST api/users
  * Signs up a new user

## Flashcards

* POST api/flashcards
  * Creates a new flashcard
* PUT api/flashcards/{id}
  * Edit a particular flashcard
* DELETE api/flashcards/{id}
  * Deletes a particular flashcard based on an id

## Decks

* GET api/decks
  * Returns all of the decks associated with a particular user
* GET api/decks/{id}
  * Returns a particular deck and its flashcards based on id
* POST api/decks
  * Creates a new deck
* DELETE api/decks/{id}
  * Deletes a deck based on id