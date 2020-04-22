### 1/10/2020 (0.2 hours)
Created my Wiki page on GitHub.

### 1/14/2020 (1 hour)
Selected two ethical considerations and appended them to the Prospectus.
### 1/21/2020 (1.5 hour)
Set up Amazon Aurora RDS server.

### 1/25/2020 (1 hour)
Set up AWS web server and attempted to initiate a connection. More research needed here.

### 1/27/2020 (3 hours)
Created DB schema for feasibility presentation, worked on PowerPoint.

### 1/29/2020 (1 hour)
Created slides for the Feasibility Report.

### 2/07/2020 (1 hour)
Started developing classes corresponding with the database entities.

### 2/09/2020 (2.5 hours)
Finishing database classes on DatabaseClasses branch. 

### 2/10/2020 (1.5 hours)
Worked on the Sprint 1 report, group meeting.


### 2/23/2020 (2 hours)
Familiarized myself with FireStore, attempted to solve the asynchronous cardView issue. More work needed on that.

### 2/24/2020 (4 hours)
Finished DataAccess class, currently responsible for adding and deleting records in the Firestore DB. Still need to solve the aforementioned issue in order to implement querying in this class.

### 3/8/2020 (2 hours)
Researched the async issue.

### 3/9/2020 (10 hours)
Fixed async, created scheduler class, added (partial) functionality to the submit button on the scheduling page so that it schedules new sessions with the specified parameters, needs some more work but its about 80% done. I added a new spinner dropdown to select tutors in the relevant success center. It also monitors for scheduling conflicts, although currently the user is not alerted when no session is scheduled due to conflict. I also made some changes to Tutor and Student classes, removing the now unnecessary password fields. I also removed tutorID, as the email address is unique. I intend to also remove studentID for the same purpose. Finally, I rewrote all of the old database calls using the new solutions provided in the DataAccess class.

### 3/10/2020 (4 hours)
Removed StudentID field, (email is now used as the unique identifier),fixed login issues on my end. I also added functionality to grab the logged in user's email address upon scheduling sessions and store it in the DB, as well as the selected time.

### 3/21/2020 (2 hours)
Brainstormed and familiarized myself with good android studio GUI practices.

### 4/01/2020 (3 hours)
Researched the login issue we all appear to be having.

### 4/05/2020 (4 hours)
Built a sample application to experiment with the notification system. Although I was able to get notifications working, I am running into troubles translating that into our application's design. More work here is required, this will have to be pushed back until next sprint.

### 4/07/2020 (5 hours)
More work on the notifications, I am still stumped as to how we are supposed to trigger them. I first thought the solution was something along the lines of FireBase's onDataChange(). However, since the session is already stored the data doesn't change when the date is upcoming. I have tried spawning a separate thread that runs in the background, checking for upcoming appointments, but this seems wasteful. In the end, I decided this feature was too much hassle for what is was worth.

### 4/14/2020 (2 hours)
Worked on poster and had meetings to wrap up the project. Also set up the google meet.

###4/21/2020 (1 hour)
Final group meeting, worked together on the report.

### TOTAL: 53.7 hours