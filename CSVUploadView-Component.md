# CSVUploadView Component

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
* `onReturn`
* `course`
* `getAddedUsersList`
* `getMissingUsers`

## State
* `pageIndex`
* `uploadType`
* `selectedFile`
* `CSVErrorMessage`
* `EnterErrorMessage`
* `TAEmailList`
* `professorEmailList`
* `newUsers`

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