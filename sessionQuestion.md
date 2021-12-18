This documents a lot of Firebase functions present in the file sessionQuestion.ts, which is a central place for a lot of functions that deal with Firebase related to the questions within a specific office hour session.

This file's functions are primarily imported for the **SessionQuestion.tsx component**, which is the component for each question within a session.

# Functions

## updateVirtualLocation
### Parameters
* db: firebase.firestore.Firestore -> The Firestore interface to interact with Firebase
* user: FireUser -> The user whose location is being updated (FireUser contains properties that match a user document in the users collection in the Firestore database)
* session: FireSession -> The office hours session
* virtualLocation -> The string containing at which link students can enter your office hour (e.g. your zoom link)