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
- Could not directly access Job Opening OwnerId using Resource Picker.
- Used a Formula Resource with `$Record.Job_Opening__r.OwnerId` to assign the Task to the Recruiter.
- Used the Formula Resource to assign the Task to the Recruiter.
- Successfully configured and tested the Flow.
  
### Project Status :

Day 6 practical tasks completed successfully.

