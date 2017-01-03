The way DreamSIS handles National Student Clearinghouse requests is by automating the process of generating the tab-separated file, uploading it via FTP to NSC, downloading it once it’s been processed, and parsing the results. Here is the process in a bit more detail:

# Generate the request

- We provide a UI for users to select which cohorts they want to send to NSC for processing.
- For those students, DreamSIS creates a tab-separated file to the specs from NSC. Users can also choose which NSC license they have (e.g., DA, CB, etc.) and the file is generated appropriately (although this is new and I haven’t fully tested all the different types).
- The internal DreamSIS ID number is included for each student in the Requester Return Field so we can match the results later.
- Before starting the process, the user also inputs their current NSC FTP password, which is encrypted and stored only for the duration of this current request.

# Upload/retrieve the file

- We use the standard FTP Ruby module to upload the file into the appropriate place on the NSC server (in the /submit folder).
- When NSC is done processing it, they put the results in the /receive folder. Unfortunately there’s no way to know which submission that relates to (in case there are multiple at the same time) so DreamSIS puts a fake “student” into the generated file that identifies which request this is. That way in the returned file, DreamSIS looks for that fake student and uses the ID to match it up internally.
- When NSC says they’re done, the user can click a button to trigger the retrieval. DreamSIS downloads all of the files relevant for that submission (the control report, the agg report, and the detail file) and stores them so that program staff can look at those files if needed.

# Process the results

- DreamSIS parses the detail report and uses the Requester Return Field to identify the student participant for each row in the CSV file from NSC.
- Depending on the results, DreamSIS will create either a Enrollment record or a Degree record for that college and detail from NSC. If a record already exists in the system we skip that row and don’t import it.
- We store the IPEDS table of institutions in DreamSIS so we can match on the OPEID from the NSC results. This helps provide additional context like college level and other attributes for reporting.
- After everything is processed, we show the results to the user and make the other NSC files available for download if needed.
- One thing to note is that we store a “source” parameter on every Enrollment and Degree record in DreamSIS and set the value to “clearinghouse” so we know that’s where it came from (we also store the actual Request ID so we know when the data came back, etc.). This allows users to add additional enrollment or degree records for students that might not have been found by NSC--a common occurrence as we all know. Together these manual records and the clearinghouse records combine to provide a fairly complete picture of enrolment and completion for all students in DreamSIS.
