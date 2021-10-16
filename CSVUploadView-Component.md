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
* `processCSV`
* `handleUpdateUsers`
* `processListOfUsers`
* `addNewCell`
* `fileInput`
* `isValidEmail`
* `previous`
* `next`
* `addTAandProfessors`
* `getProfOrTAEmailList`