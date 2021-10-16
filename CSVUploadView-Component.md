# CSVUploadView Component

The CSVUploadView component is responsible for adding new professors/TAs to the course. This component can only be viewed by professors and TAs since they're the only users who can add instructors to the course.

## Overview 
The following diagram outlines the steps of entering TAs/Professors using the CSV Upload functionality. 
```
Select a Format (Enter Professor/TA email(s) OR Upload CSV File)
                           |                        |
                           |                        |
                           V                        V
                      Enter Emails               Upload CSV File
                           |                        |
                           |                        |
                           --------------------------
                                      |
                                      |
                                      V
                               View and Confirm

```

## Props 
* `onReturn`: A function that returns to the Manage Role Page. This function is used when the user clicks on finish or when they click on the cancel button when they're on the first step.
* `course`: This is the course that the TAs/Professors will be added to
* `getAddedUsersList`: This function takes a list of added users and displays them in a banner in the people view (parent component)
* `getMissingUsers`: This function takes a list of pending users and displays them in a banner in the people view (parent component)

## State
* `pageIndex`: keeps track of the page/step that the user is on in the process of adding new TAs/Professors.
* `uploadType`: keeps track of whether the user selected the manual addition or CSV upload option to add new professors/TAs.
* `selectedFile`: keeps track of the current CSV file that is selected. 
* `CSVErrorMessage`: stores the specific error message that arises from the CSV upload process (if any)
* `EnterErrorMessage`: stores the specific error message that arises from the manual addition upload process (if any)
* `TAEmailList`: stores the list of new TAs that were parsed from the CSV/manual addition.
* `professorEmailList`: stores the list of new professors that were parsed from the CSV/manual addition.
* `newUsers`: stores a list of pending users (users that were added but don't exist in the Firestore database). 

## Child Components 
None 

## Functions 
`processCSV` \
Parameters: None \
Runtime: O(n) (where n is the number of rows in the CSV) \
Returns: None \
This function is responsible for parsing the selected CSV. It checks to see if the header of the CSV contains more than two rows. If it does it sets an appropriate error message and returns. Then it checks to see if the emails are valid emails. If they are not, it sets an appropriate error message and returns. If any specific row has more than two columns, an error message will be set and the function will return. Then, a TA and professor list will be created by filtering the list of new users for all the rows where the second column is equal to either 'Professor' or 'TA'. If the length of the ta and professor lists are not equal to the list of all new users, this means that not all entered users have valid roles and therefore an error message should be shown. Finally, we update the professor and TA emails state value. 

`handleUpdateUsers` \
Parameters: event, key \
Runtime: O(1) \
Returns: None \
This function is responsible for adding new users (using the manual input option). It retrieves the new user's email and role from the HTML event and it appends the new user to the list of new users and it updates the state.

`processListOfUsers` \


`addNewCell`

`fileInput`

`isValidEmail`

`previous`

`next`

`addTAandProfessors`

`getProfOrTAEmailList`
