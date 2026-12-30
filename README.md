## Day 1 - Meet Your Client
Date: 12 December 2026

### Tasks Completed :
- Logged in to Salesforce Developer Edition.
- Explored Salesforce Sales App and Object Manager.
- Checked Company Information and Organization Edition.
- Set Time Zone to India Standard Time.
- Created two Client Accounts: Nimbus Software and Orbit Fintech.

### What I Learned :
- Salesforce Navigation.
- Company Information and Organization Edition.
- Object Manager and Account Object.
- Creating Client Accounts.
- Setting Salesforce Time Zone.

### Project Status :

Day 1 practical tasks completed.

-----------------------------------------------------------------

## Day 2 - Job Openings

Date: 13 December 2026

### Tasks Completed :
- Created Job Opening Custom Object.
- Created Client, Status, and Min Experience fields.
- Configured Lookup Relationship and Picklist values.
- Created three Job Opening records.
- Created Open Jobs List View with filters.
- Verified related Job Openings under Nimbus Software Account.

### What I Learned :
- Custom Object and Custom Field Creation.
- Lookup Relationships.
- Picklist and Number Fields.
- List Views and Filters.
- Related Lists in Salesforce.

### Project Status :

Day 2 practical tasks completed.

------------------------------------------------------------------

## Day 3 - Candidates and Applications

Date: 16 December 2026

### Tasks Completed :
- Created Candidate and Application Custom Objects.
- Created Email, Phone, and Total Experience fields.
- Created two Master-Detail Relationships.
- Created Stage Picklist with Applied as default.
- Created Applicant Count Roll-Up Summary field.
- Created three Candidates and three Applications.
- Verified QA Engineer Applicant Count = 2.

### What I Learned :
- Junction Objects and Many-to-Many Relationships.
- Master-Detail Relationships.
- Auto Number and Picklist Fields.
- Roll-Up Summary and COUNT Function.
- Lookup vs Master-Detail Relationships.

### Project Status :

Day 3 practical tasks completed.

----------------------------------------

## Day 4 - Rules That Protect the Data

Date: 17 December 2026

### Tasks Completed :
- Created Candidate Validation Rule (Experience_Not_Negative).
- Prevented negative experience entries.
- Created Application Validation Rule (Job_Must_Be_Open).
- Prevented new applications for closed jobs.
- Created Meets Experience Checkbox Formula Field.
- Tested all three tasks successfully.
- Completed Bonus Challenge.

### What I Learned :
- Validation Rules and Error Messages.
- Error Condition Formula.
- ISNEW() and ISPICKVAL() Functions.
- Cross-Object Formula Fields.
- Checkbox Formula Return Type.
- Accessing related object fields using relationship names.

### Problem Faced :
- Faced an issue while creating the Meets Experience Formula Field.
- Fixed the formula issue and verified the results.

### Project Status :

Day 4 practical tasks completed.

--------------------------------------------------------------
## Day 5 - Recruiters and Hiring Managers

Date: 18 December 2026

### Tasks Completed :
- Created Hiring Manager User with Standard User Profile.
- Configured Field-Level Security for the Application Stage field.
- Created TB Hiring Manager Permission Set.
- Assigned Read Access to Job Opening, Candidate and Application objects.
- Assigned TB Hiring Manager Permission Set to the Hiring Manager User.
- Tested Hiring Manager access and verified that the Stage field was Read-Only.
- Created TB Recruiter Permission Set.
- Assigned Read, Create and Edit permissions to all three objects.
- Granted Read Access and Edit Access to the Application Stage field.
- Assigned TB Recruiter Permission Set and tested Stage editing.
- Removed TB Recruiter Permission Set after testing.
- Completed Bonus Challenge (Login Access Policies).

### What I Learned :
- Field-Level Security (FLS).
- Visible and Read-Only Field Permissions.
- Permission Sets and Object Permissions.
- Assigning Permission Sets to Users.
- Read, Create and Edit Access.
- Testing permissions using Login as User.
- Login Access Policies.
- Difference between Profiles and Permission Sets.

### Problem Faced :
- Could not find the Login option next to the Hiring Manager User.
- Enabled the Administrators Can Log in as Any User setting in Login Access Policies.
- Successfully accessed the org as the Hiring Manager and tested the permissions.

### Project Status :

Day 5 practical tasks completed.

--------------------------------------------------------

## Day 6 - Interview Reminders with Flow

Date: 19 December 2026

### Tasks Completed :
- Created a Record-Triggered Flow on the Application object.
- Configured the Flow to trigger when Stage changes to Interview.
- Automated Interview Reminder Task creation using Create Records.
- Set Task Subject, High Priority and Recruiter Assignment.
- Used Formula Resource `TODAY() + 2` for Due Date.
- Activated and tested the Flow successfully.
- Verified that a High-Priority Task was created with a Due Date of 21 December 2026.
- Completed Bonus Challenge using Flow Debug.

### What I Learned :
- Record-Triggered Flow and Start Conditions.
- Create Records Element.
- Formula Resources and TODAY() Function.
- Task Assignment and Automation.
- Flow Activation, Testing and Debugging.

### Problem Faced :
- Initially, I faced some difficulty while selecting field values in the Create Records element.
- I fixed the issue by configuring the correct values step by step.
- Successfully created and tested the Interview Reminder Task.

### Project Status :

Day 6 practical tasks completed successfully.

--------------------------------------
## Day 7 - Import Day: Your First Apex

Date: 20 December 2026

### Tasks Completed :
- Enabled Developer Console.
- Executed Apex code using Execute Anonymous Window.
- Inserted Candidate records using Apex Lists and DML.
- Tested Validation Rules using invalid data.
- Implemented Partial Save using `Database.insert(people, false)`.
- Used Database.SaveResult to handle errors.
- Retrieved Job Opening and Candidate records using SOQL.
- Created Application records automatically using Apex.
- Added Kiran Kumar manually with 1 year of experience.
- Verified Application records and Applicant Count.

### What I Learned :
- Apex: Salesforce programming language used to execute business logic.
- DML: Used to insert, update, delete and manage Salesforce records.
- Partial Save: Allows valid records to be saved even if some records fail during a DML operation.
- SOQL: Used to retrieve records from Salesforce objects.
- Database.SaveResult: Used to check successful and failed records.
- Debug Logs: Used to check code execution and errors.

### Example of Partial Save :
`Database.insert(people, false);`

Rahul and Anita records were saved successfully, while Kiran's record failed due to negative experience.

### Project Status :

Day 7 practical tasks completed successfully.

-----------------------------------------------
## Day 8 - Duplicate Candidates

Date: 20 December 2026

### Tasks Completed :
- Created a duplicate Candidate record (Priya S) using the same email in capital letters.
- Created an Apex class CandidateDuplicates.
- Used List, Set and Map collections.
- Created byEmail() method to group candidates by email.
- Used trim() and toLowerCase() to normalize email addresses.
- Created duplicateEmails() method to identify duplicate email addresses.
- Executed the Apex code using Execute Anonymous.
- Verified the duplicate email in Debug Logs.
- Deleted the temporary duplicate Candidate record.

### What I Learned :
- List, Set and Map in Apex.
- Map Key-Value pair structure.
- Email normalization using trim() and toLowerCase().
- Grouping records using Map.
- Identifying duplicate values using Set.
- Reusable Apex methods.

### Bonus Challenge :
- toLowerCase(): converts email addresses into lowercase for case-insensitive comparison.
- trim(): removes extra spaces from the beginning and end.
- Set stores only unique values and automatically avoids duplicates.

### Project Status :

Day 8 practical tasks completed successfully.

-----------------------------------------------
## Day 9 - Questions the Client Asks

Date: 21 December 2026

### Tasks Completed:
- Used SOQL WHERE clause to find Open Jobs with no applicants.
- Retrieved Candidate, Job Opening and Client details using Child-to-Parent relationship queries.
- Used Parent-to-Child Subquery to retrieve related Applications.
- Used Aggregate Query with COUNT() and GROUP BY to count Applications by Stage.
- Completed the Bonus Challenge using Bind Variables in Apex.
- Successfully retrieved Candidates with 2 or more years of experience.

### Key Learnings:
- SOQL Filters
- Child-to-Parent Relationships (`__r`)
- Parent-to-Child Subqueries
- Aggregate Functions (`COUNT()`, `GROUP BY`)
- Bind Variables and SOQL Injection Prevention

### Problem Faced:
Faced a few SOQL query errors, but fixed them by checking the object API name and child relationship name.

### Bonus Challenge:
Successfully Completed.

### Project Status :

Day 9 practical tasks completed successfully.

------------------------------------------
## Day 10 – The Client Sends the Sheet Again

Date: 22 December 2026

### Tasks Completed:

- Enabled External ID on the Candidate Email field.
- Used Apex `Database.upsert()` to update existing candidates and insert new candidates.
- Updated 2 Applied Applications to Screening for QA Engineer using SOQL, For Loop and DML Update.
- Deleted Meena Iyer using Apex `delete`.
- Restored Meena Iyer using Apex `undelete` and `ALL ROWS`.
- Completed the Bonus Challenge by testing Duplicate External ID error with duplicate candidate emails.
- Deleted Priya S again after completing the Bonus Challenge.

### Apex Concepts Learned:

- Insert:Creates new records in Salesforce.
- Update: Modifies existing records.
- Upsert: Updates an existing record or inserts a new record based on a matching field.
- Delete: Deletes records from Salesforce.
- Undelete: Restores deleted records from the Recycle Bin.
- External ID:Helps identify and match records using an external field value.

### Problems Faced:
- In the Bonus Challenge, Upsert was successful instead of showing a Duplicate External ID error because the two candidates had different email addresses.

### How I Solved Them:

- Practiced and executed Apex code step by step.
- Checked both candidate records and identified the email mismatch.
- Updated Priya S's email to match Priya Sharma's email.
- Executed Upsert again and successfully received the Duplicate External ID error.

### Key Learnings:

- Understood the difference between Insert, Update and Upsert.
- Learned how to use External ID for matching records.
- Practiced updating multiple records using SOQL, For Loop and DML.
- Learned how to delete and restore records using Apex.
- Understood why duplicate External ID errors occur.

### Result:

Successfully completed Day 10 of the PermiesIntelli Salesforce 30-Day Challenge.

### Project Status :
Day 10 practical tasks completed successfully

------------------------------------------------------------

## Day 11 – Hitting the Limits

Date: 23 December 2026

### Tasks Completed:
- Created 150 Candidate records using Apex.
- Created 150 Application records using bulk DML.
- Tested SOQL query inside a For Loop.
- Reproduced the `Too many SOQL queries: 101` Governor Limit error.
- Fixed the issue using a Relationship Query.
- Checked SOQL usage using `Limits.getQueries()` and `Limits.getLimitQueries()`.
- Completed the Bonus Challenge using Set and Map.

### Apex Concepts Learned:
- Governor Limits: Restrictions that control resource usage in Salesforce.
- Bulkification: Processing multiple records efficiently.
- SOQL: Used to retrieve records from Salesforce.
- Relationship Query: Retrieves related records and their fields.
- Set: Stores unique values.
- Map: Stores records as key-value pairs.
- Limits.getQueries(): Returns the number of SOQL queries used.
- Limits.getLimitQueries(): Returns the maximum allowed SOQL queries.

### Problems Faced:
- In the Bonus Challenge, the `Queries Used: 3` output was not clearly visible in the Debug Log.

### How I Solved It:
- Updated the debug statement using `LoggingLevel.ERROR`.
- Executed the code again and verified the query count in the Debug Log.

### Key Learnings:
- Understood Salesforce Governor Limits.
- Learned why SOQL should not be written inside loops.
- Understood the importance of Bulkification.
- Practiced Relationship Queries.
- Learned how to use Set and Map in Apex.
- Understood how to check SOQL query limits.

### Result:
Successfully completed Day 11 of the PermiesIntelli Salesforce 30-Day Challenge.

### Project Status:
Day 11 practical tasks and Bonus Challenge completed successfully. 

-------------------------------------
## Day 12 – Your First Trigger

## What I Built
Created an Apex Trigger and Handler Class to automate Application management.

### Key Implementations
- Created ApplicationTriggerHandler Apex Class.
- Created blockDuplicates() method to prevent duplicate Applications for the same Candidate and Job Opening.
- Used addError() to display an error message when a duplicate Application is found.
- Created closeFilledJobs() method to automatically close a Job Opening when an Application Stage changes to Hired.
- Created ApplicationTrigger on Application__c.

### Trigger Events
- Before Insert:* Checks and blocks duplicate Applications.
- After Update: Automatically closes the related Job Opening when the Stage changes to Hired.

### Concepts Learned
- Apex Trigger
- Trigger.new
- Trigger.oldMap
- Set and List
- addError()
- Handler Class
- Bulk-safe Apex
- Separation of Business Logic

### Testing Results
- Duplicate Application for Arjun on QA Engineer – Successfully blocked.
- Priya's Salesforce Developer Application updated to Hired.
- Related Job Opening Status automatically changed to Closed.

### Bonus Learning
1. Handler Class separates business logic from the trigger, making code reusable and maintainable.
2. oldMap helps compare old and new values to detect when an Application becomes Hired.

**Key Learning:** One Trigger per Object, Logic in Handler Class, and Bulk-safe Code.

### Project Status :
Day 12 practical tasks completed successfully.

-------------------------------------------------------
# Day 13 – Prove It Works: Test Classes

Date: 25 December 2026

## Objective
To create an Apex Test Class and verify the functionality of the Application Trigger.

## Steps Completed

1. Opened Developer Console and created an Apex Test Class named `ApplicationTriggerTest`.
2. Used @IsTest annotation to identify the test class.
3. Used @TestSetup to create reusable test data.
4. Created test records for Account, Job Opening, Candidate and Application.
5. Created the first test method to check duplicate Application prevention.
6. Created the second test method to check whether the Job Opening closes when Application Stage changes to Hired.
7. Created the third test method to test bulk processing with 200 Applications.
8. Used Test.startTest() and Test.stopTest() to execute the test operations.
9. Used Assert methods to verify the expected results.
10. Saved and executed the test class.
11. Verified that all three test methods passed successfully.

## Problems Faced and Solutions

1. SOQL Syntax Error:
   
- Initially, an extra comma was present after the field name in the SELECT query.
- Salesforce displayed a syntax error.
- Removed the extra comma and saved the class successfully.

2. DML Error:
   
- Faced an error related to inaccessible fields while updating the Application record.
- Resolved it by creating a separate Application record instance with only the required fields: Id and Stage.
- The test method executed successfully after this change.

## Bonus Challenge

- Changed the Application Stage from Hired to Offered.
- Executed the test class.
- Observed that hiringClosesTheJob() failed.
- Understood that the trigger handler closes the Job Opening only when the Application Stage changes to Hired.
- Restored the original Stage value to Hired.

## Key Learnings

- Apex Test Classes
- @IsTest and @TestSetup
- Test data creation
- Duplicate record testing
- Trigger functionality testing
- Bulk testing with 200 records
- Assert methods
- Test execution and Code Coverage

## Final Result

- All three test methods passed successfully after restoring the original code.
- Achieved 96% Code Coverage.
 
### Project Status :
Day 13 practical tasks completed successfully.

--------------------------------------
# Day 14 – Break-Fix Lab: The Bulk Hire

**Date:** 26 December 2026

## Objective
To identify and fix governor limit issues in Apex Trigger code and verify bulk processing with 150 Applications.

## Steps Completed

1. Opened Developer Console and accessed the `ApplicationTriggerHandler` Apex Class.
2. Replaced the original bulkified `closeFilledJobs()` method with non-bulkified code provided in the challenge.
3. Saved the modified Apex Class.
4. Opened Execute Anonymous Window.
5. Queried Applications where Candidate Name starts with `Load Test`.
6. Changed the Stage of all queried Applications to Hired.
7. Executed the bulk update operation.
8. Reproduced the error: `Too many SOQL queries: 101`.
9. Identified the two problems in the code:
   - SOQL query inside the loop.
   - DML update statement inside the loop.
10. Restored the original bulkified `closeFilledJobs()` method.
11. Saved the updated Apex Class successfully.
12. Added a new test method named `hiring150AtOnceClosesTheJob()` in `ApplicationTriggerTest`.
13. Created 150 Candidate records and 150 related Application records.
14. Updated all 150 Applications to Hired in a single DML operation.
15. Verified that the related Job Opening Status changed to Closed.
16. Saved and executed the test class.
17. Verified that all test methods passed successfully.

## Problems Faced and Solutions

### 1. Too Many SOQL Queries Error

- Reproduced the error by executing the non-bulkified code.
- Encountered `System.LimitException: Too many SOQL queries: 101`.
- Identified that SOQL query and DML update statements were placed inside the loop.
- Restored the bulkified code using a Set, List, and a single DML update outside the loop.

### 2. Inaccessible Fields Error

- Faced an error while updating multiple Application records in the test method.
- Resolved it by creating separate Application record instances containing only the required fields: `Id` and `Stage__c`.
- Executed the test class successfully after this change.
  
## Key Learnings

- Salesforce Governor Limits
- SOQL queries inside loops
- DML statements inside loops
- Bulkification in Apex
- Using Set to store unique record IDs
- Using List for bulk DML operations
- Testing with 150 records
- Bulk Trigger execution
- Apex Test Classes and Assertions

## Final Result

- Successfully reproduced the SOQL governor limit error.
- Identified and fixed the non-bulkified code.
- Restored the bulkified trigger handler.
- Successfully tested 150 Applications in one transaction.
- All test methods passed successfully.

### Project Status:
Day 14 practical tasks completed successfully.

---------------------------------------------------------
# Day 15 – Each Client Sees Only Its Own Jobs

**Date:** 27 December 2026

## Objective
To implement Apex Managed Sharing so that each Hiring Manager can access only the Job Openings belonging to their assigned Client Account.

## Steps Completed

1. Opened Setup → Sharing Settings.
2. Changed Job Opening Organization-Wide Default (OWD) to Private.
3. Verified that Application access is Controlled by Parent.
4. Opened Salesforce Classic Setup to access Apex Sharing Reasons.
5. Created an Apex Sharing Reason:
   - Label: Hiring Manager
   - Name: Hiring_Manager
6. Created a Hiring Manager Lookup Relationship field on Account, related to User.
7. Assigned the Day 5 Hiring Manager user to the Nimbus Software Account.
8. Kept the Hiring Manager field blank for Orbit Fintech.
9. Created the `JobSharing` Apex class.
10. Used a Set to collect Client Account IDs.
11. Retrieved Hiring Manager details from Account records.
12. Created Job Opening sharing records with Read access.
13. Used the Hiring Manager Apex Sharing Reason.
14. Executed the Apex sharing method for all Job Opening records.
15. Queried and verified the sharing records.
16. Logged in as the Hiring Manager user to test record visibility.
17. Verified that Nimbus Software jobs were visible.
18. Verified that the Orbit Fintech Bulk Test Job was not visible.

## Problems Faced and Solutions

### 1. Apex Sharing Reasons Not Visible

- Could not find Apex Sharing Reasons in Lightning Object Manager.
- Switched to Salesforce Classic Setup.
- Opened Job Opening Object settings.
- Created the Apex Sharing Reason successfully.

### 2. Bulk Test Job Visibility Confusion

- Initially checked Job Opening records while logged in as the Admin user.
- Understood that record visibility needed to be tested using the Hiring Manager login.
- Logged in as the Hiring Manager user.
- Verified that Bulk Test Job from Orbit Fintech was not visible.

## Key Learnings

- Organization-Wide Defaults (OWD)
- Private Sharing Model
- Apex Managed Sharing
- Apex Sharing Reasons
- Lookup Relationship to User
- Job Opening Share Object
- Read Access
- Record-Level Security
- Set and Map in Apex
- Testing Record Visibility with Different Users

## Final Result

- Successfully changed Job Opening OWD to Private.
- Created Apex Managed Sharing using the JobSharing class.
- Shared Nimbus Software Job Openings with its assigned Hiring Manager.
- Kept Orbit Fintech Hiring Manager field blank.
- Verified that Bulk Test Job was not visible to the Hiring Manager.
- Successfully completed all main Day 15 practical tasks.

### Project Status:
Day 15 main practical tasks completed successfully.

------------------------------------------------------
# Day 16 – When Things Go Wrong

Date: 28 December 2026

## Objective
To implement Custom Exception Handling and Error Logging in Salesforce to manage errors and store detailed error information.

## Steps Completed

1. Created Error Log custom object with Auto Number (LOG-{00000}).
2. Created Source, Severity, and Message fields.
3. Created the Error Logs custom tab.
4. Created three Apex classes: ApplicationException, Logger, and StageService.
5. Tested an invalid stage (Interviewing) using Try-Catch.
6. Verified the custom exception message in Debug Logs.
7. Identified and deleted a Load Test Application record (APP-0179) using SOQL.
8. Tested a failed update using the deleted Application record ID.
9. Verified that the method returned 0.
10. Queried and verified the new Error Log record in the Error Logs tab.

## Problems Faced and Solutions

### 1. Load Test Application Record Not Found

- Used SOQL to find the Load Test Application.
- Identified APP-0179 (Candidate: Load Test 15, Job: Bulk Test Job).
- Retrieved and deleted record ID: a02bm00000jiJy7AAE.
- Used the deleted record ID in StageService.moveAll().
- Received `ENTITY_IS_DELETED` DML exception.
- Verified the method returned 0 and created an Error Log record.


## Key Learnings

- Custom Exception Handling
- Try-Catch and DML Exception Handling
- Error Logging
- Apex Classes
- SOQL Queries
- with sharing and without sharing
- Salesforce Error Management

## Final Result

- Successfully created the Error Log object and required fields.
- Implemented and tested all three Apex classes.
- Verified Custom Exception and Failed Save scenarios.
- Successfully created and verified an Error Log record.
- Completed the Bonus Challenge.

### Project Status:
Day 16 practical tasks and Bonus Challenge completed successfully.

---------------------------------------
# Day 17 – Settings the Client Can Change

Date: 29 December 2026

## Objective
To implement Custom Metadata Types in Salesforce to manage business rules dynamically without changing Apex code.

## Steps Completed

1. Created Custom Metadata Type Recruiting_Setting__mdt.
2. Created two Number Fields: Max Active Applications and Stale After Days.
3. Created a Default record with Max Active Applications = 1 and Stale After Days = 14.
4. Created RecruitingSettings Apex class to retrieve settings using getInstance().
5. Implemented safe default values if the Custom Metadata record is missing.
6. Added limitActiveApplications() method to ApplicationTriggerHandler.
7. Updated ApplicationTrigger to call the new method in the before-insert block.
8. Created an Admin Consultant Job Opening for Orbit Fintech.
9. Tested Arjun Reddy's application with the maximum limit set to 1.
10. Verified that Salesforce blocked the application because he already had one active application.
11. Changed the Custom Metadata limit from 1 to 2 without modifying Apex code.
12. Retested Arjun Reddy's application and verified that it was successfully saved.

## Key Learnings

- Custom Metadata Types
- Dynamic Business Rules
- Apex getInstance() Method
- Safe Default Values
- Aggregate SOQL Queries
- Apex Trigger Handler
- Before Insert Trigger
- Managing Settings Without Code Changes

## Final Result

- Successfully created and configured Custom Metadata Types.
- Implemented configurable application limits using Apex.
- Verified that applications were blocked when the limit was 1.
- Changed the limit to 2 without modifying Apex code.
- Successfully saved the application after changing the setting.
- Completed the practical challenge successfully.

### Project Status:
Day 17 practical tasks completed successfully.

-----------------------------------------------
# Day 18 – Work in the Background

Date: 30 December 2026

## Objective
To implement Queueable Apex to calculate Candidate Profile Scores asynchronously without slowing down the user.

## Steps Completed

1. Created Profile Score field on Candidate object (Number, 3 digits, 0 decimals).
2. Created `CandidateScoringJob` class implementing the Queueable interface.
3. Used SOQL to retrieve Candidate records and their related Applications.
4. Implemented scoring logic based on Email, Phone, Experience, and Applications.
5. Executed the Queueable Job manually using `System.enqueueJob()`.
6. Verified the Job Status as Completed in Apex Jobs.
7. Verified the calculated Profile Score on Candidate records.
8. Created `CandidateTrigger` on Candidate (after insert).
9. Used `Trigger.newMap.keySet()` to pass new Candidate IDs to the Queueable Job.
10. Created a new Candidate and verified automatic Profile Score calculation.
11.created CandidateScoringJob Apex Class using Developer Console.
12.Created CandidateTrigger using Developer Console.

## Testing Results

- Manually executed the Queueable Job successfully.
- Verified that the Apex Job completed successfully.
- Created a Candidate with only Name and Experience.
- Verified the automatically calculated Profile Score as 25.

## Key Learnings

- Queueable Apex
- Asynchronous Apex Processing
- Implementing the Queueable Interface
- `System.enqueueJob()`
- QueueableContext
- Trigger.newMap.keySet()
- Apex Jobs Monitoring
- SOQL Relationship Queries
- Automatic Candidate Scoring

## Final Result

- Successfully implemented Queueable Apex for Candidate Scoring.
- Executed and monitored the background job.
- Created an after insert Candidate Trigger.
- Verified automatic Profile Score calculation.
- Confirmed that the main Day 18 challenge works successfully.

### Project Status:
Day 18 main practical tasks completed successfully.







