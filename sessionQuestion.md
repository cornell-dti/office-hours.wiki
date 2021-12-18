This documents a lot of Firebase functions present in the file sessionQuestion.ts, which is a central place for a lot of functions that deal with Firebase related to the questions within a specific office hour session.

This file's functions are primarily imported for the **SessionQuestion.tsx component**, which is the component for each question within a session.

# Functions

## updateVirtualLocation
### Parameters
* db: firebase.firestore.Firestore -> The Firestore interface to interact with Firebase
* user: FireUser -> The user whose location is being updated (FireUser contains properties that match a user document in the users collection in the Firestore database)
* session: FireSession -> The office hours session
* virtualLocation -> The string containing at which link students can enter your office hour (e.g. your zoom link)
### Returns: a void promise (Promise<Void>)
### Runtime: O(1)
**What it does functionally**: This has to do do with Zoom zoom link section for a virtual office hour, and it is relevant for **TAs/professors**. When you add a link for your office hour for students to join at, this function is used to update your virtual location in Firebase so students can join the link on their side. 

**What it exactly does to the Firebase**: This adds or modifies to the profiles collection within the office hour session document by adding or modifying the profile document within this collection with the attribute virtualLocation containing the string of the URL of your office hours (e.g. your Zoom link).

