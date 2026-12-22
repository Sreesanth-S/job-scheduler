# Spec Delta

## Purpose

Lets users submit compute jobs from approved templates and see the status of every job they have submitted.

## ADDED Requirements

### Requirement: List approved templates
The system SHALL provide the approved job templates, each with its name, description and accepted parameters.

#### Scenario: View templates
- **WHEN** a client requests the template list
- **THEN** the system returns every approved template with its name, description and parameters

### Requirement: Submit a valid job
The system SHALL store a valid job with status QUEUED and return it with a unique id.

#### Scenario: All fields given
- **WHEN** a user submits a job with a name, an approved template, valid parameters, CPU, memory and priority
- **THEN** the system responds with 201 and the stored job, including its id and status QUEUED

#### Scenario: Priority left out
- **WHEN** a user submits a valid job without a priority
- **THEN** the system stores the job with priority NORMAL

### Requirement: Reject an invalid job
The system MUST reject an invalid job with status 422, identify the invalid field, and store nothing.

#### Scenario: Resources out of range
- **WHEN** CPU is outside 100 to 4000 millicores, or memory is outside 64 to 4096 MB
- **THEN** the system responds with 422, names the field, and stores no job

#### Scenario: Unknown template
- **WHEN** the template is not on the approved list
- **THEN** the system responds with 422, names the template field, and stores no job

#### Scenario: Unknown or invalid parameter
- **WHEN** a parameter is not defined by the template, or its value is not allowed
- **THEN** the system responds with 422, names the parameter, and stores no job

#### Scenario: Missing parameter
- **WHEN** a job leaves out a parameter that its template defines
- **THEN** the system responds with 422, names the parameter, and stores no job

#### Scenario: Invalid name
- **WHEN** the name is empty, contains only spaces, or is longer than 100 characters
- **THEN** the system responds with 422, names the field, and stores no job

### Requirement: List jobs
The system SHALL list jobs newest first, in pages, with the total number of jobs.

#### Scenario: Default page
- **WHEN** a client lists jobs without paging options and 60 jobs exist
- **THEN** the system returns the 50 newest jobs and a total of 60

#### Scenario: Next page
- **WHEN** a client lists jobs with an offset of 50 and 60 jobs exist
- **THEN** the system returns the 10 oldest jobs and a total of 60

#### Scenario: Page too large
- **WHEN** a client asks for more than 200 jobs in one page
- **THEN** the system responds with 422

### Requirement: View one job
The system SHALL return the full details of a job by its id.

#### Scenario: Job exists
- **WHEN** a client requests an existing job id
- **THEN** the system returns that job's details and current status

#### Scenario: Job does not exist
- **WHEN** a client requests an id that no job has
- **THEN** the system responds with 404

### Requirement: Submit a job from the web app
The web app SHALL let a user submit a job and SHALL keep their input when submission fails.

#### Scenario: Successful submission
- **WHEN** a user completes the form and submits it
- **THEN** the job's detail page opens and shows the status Queued

#### Scenario: Validation error
- **WHEN** the system rejects a submitted value
- **THEN** the form shows the error beside that field and keeps everything the user entered

#### Scenario: Service unavailable
- **WHEN** a user submits the form and the system cannot be reached
- **THEN** the form says the job was not confirmed, tells the user to check the job list, and keeps their input

### Requirement: Follow jobs in the web app
The web app SHALL show the job list and update it without a page reload.

#### Scenario: New job appears
- **WHEN** the job list is open and another job is submitted
- **THEN** the new job appears within 5 seconds with its name, priority and status

#### Scenario: No jobs
- **WHEN** a user opens the job list and no jobs exist
- **THEN** the page says there are no jobs and offers a way to submit one

#### Scenario: Refresh fails
- **WHEN** jobs are on screen and an update fails
- **THEN** the jobs stay visible with a message that the list may be out of date
