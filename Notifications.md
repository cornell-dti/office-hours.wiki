# Notifications
The QueueMeIn platform uses browser, text, and in-platform notifications to keep users up to date on the various changes with respect to their interactions on the platform. Its primary components are the backend notificationTracker, firebase functions that update the notificationWrapper state, and front end for sending and updating the client-side notifications.

## notificationTracker
The notificationTracker is the back end representation of all the data necessary to store and communicate notifications on the client side. For each user, identified by their email, five pieces of data are stored.   
- Id: the email that matches the user to whom the notifications belong   
- lastSent: the timestamp for the last time the client side sent browser notifications to the user so that new notifications can be calculated from created time   
- notificationList: the firebase list (javascript array) of notifications containing the following fields   
-- createdAt: the timestamp when the notification was created   
-- message: the text of the notification   
-- subtitle: the subtitle of the notification   
-- title: the title of the notification   
- notifications: the timestamp of the last time the user checked notifications so that unread notifications can be marked   
- productUpdates: the timestamp of the last time the user checked product updates so that unread product updates can be marked   

## Firebase functions
Three of five firebase functions in use at the time of writing this are either entirely or partially composed of notification updating logic. By checking and updating notifications in the back end, the client does not have to be responsible for pulling and comparing data. Because firebase functions do not take traditional parameters (they depend on the type of function, but these are either create or update event handlers that thus, for the former, take a snapshot of the data at creation or, for the latter, a snapshot of before the change and after. Thus, I will only provide an estimate of the run time, and because this is notification-focused I will only be evaluating the parts of the firebase functions relevant to notification updating.

#### onSessionUpdate
This firebase function first obtains all questions belonging to the session that is updated that are assigned or unresolved and sorts them by time entered. If the user who asked the question was not yet notified, it adds the “Your question is up!” notification to their notificationTracker, and updates the question to change the “wasNotified” flag to true. 
Time Complexity: The two most expensive portions of this function are the finding of all questions belonging to the session and sorting the questions found. The former should be more costly (there are many more questions than just belonging to the user), however firebase uses its own distributed indexing that reduces the cost. The sorting is O(mlogm) such that m is the number of active questions belonging to the session. Nonetheless, this is technically O(n) where n is the number of questions in the database because n >> m. 

#### onQuestionCreate
This function is responsible for adding “new question added” notifications to TAs and professors attached to a specific session. It retrieves the course and session to which the question belongs, then for each professor and TA belonging to the course, adds the new question notification to their notification tracker.
Time complexity: The most expensive part of this function is retrieving the session, course, users, and notificationTrackers, which according to firebase indexing should be O(logn) because of very efficient binary searching.

#### onQuestionUpdate
This function is responsible for by far the most notifications. Ignoring its other functions, it sends comment notifications, assignment notifications, unassignment, done, and no-show notifications. It does this by retrieving the before and after state and the relevant users (asker/answerer if necessary), then checks for specific conditions, such as the student comment or TA comment changing, or the status of a question changing, and then updates the requisite user who is intended to receive the notification (if a new student comment is added, notify the TA assigned, and vice versa).
Time complexity: Similar to onQuestionCreate, all the comparisons of fields between the before and after questions are O(1), whereas the indexing of documents like the asker are O(logn), thus the overall complexity is O(logn).

## Client-Side Notifications
After the notifications were migrated to the back end, the notificationList can no longer be added to or updated from the client side. The only performable client-side notificationList operation is clearing the list. Notifications are pulled with a firebase hook, and individual notificationTracker fields are updated through client side firebasefunctions (client side, this refers to functions that update database documents, like CRUD api calls).

#### Clearing Notifications
One occurs in TopBarNotifications, which clears all notifications over 24 hours old when the useEffect runs using the periodicClearNotifications firebasefunction that filters all notifications not within the past 24 hours. The other occurs in LoginView, and unequivocally clears all notifications because if the user is logging back in using clearNotifications, as it is assumed that any notifications from a previous login session are no longer relevant.   

#### Receiving Notifications
All browser/text notifications are sent through a useEffect in TopBar.tsx dependent on the notificationTracker and user. In this useEffect, we iterate through every notification in the notificationList (assuming the notificationTracker is not undefined) until the first notification is found that was created before notifications were last sent. For every notification after notifications were last sent (according to the lastSent field), a browser notification is added, and the lastSent field is updated with the current client-side timestamp using the updateLastSent firebasefunction.    
There are two small hacky adjustments currently to prevent notification spam. Firstly, 1000 milliseconds are added to the notificationTracker.lastSent time because there is a discrepancy between client side times and server times that is evident even after the database is updated with the most recent lastSent time. Secondly, a 100ms timeout is added after a notification is sent so that the firebase has time to update and retrieve the most recent value of lastSent. All notifications are sent from this singular location, rather than the many dispersed locations of the previous client-side notification comparisons.

#### Viewing Notifications
Notifications are displayed in the TopBar in descending order of time created. Every time the notification bell is clicked such that the dropdown appears, the viewedTrackable function is called with viewedNotifs = true to signify that the notificationTracker.notifications field should be updated with the current timestamp. When there are notifications such that the notificationTracker.notifications field is less than the createdAt date, a red notification dot appears on the bell and unread notifications are highlighted blue. 

