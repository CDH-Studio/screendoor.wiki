## PARSING

Due to the constraints of the project, most of input data consists of PDF files which cannot be easily parsed due to no underlying data structure. To account for this, parsing scripts had to be written for three main types of input being:

* Job Posters
* Sensitive Applications
* Redacted Applications

### Job Posters

Job posters contain information of the job position and the requirements that each applicant are expected to meet. They are what Screendoor uses to create job positions that users can use to upload applications and share with other users.

#### Importing job posters

There are two ways to import a job poster into Screendoor, URL or by file upload.

##### File upload

If a user selected file upload, the file will be read into a string using a python PDF-To-Text library called tika. The string is cleaned of any footers or headers that were read in by mistake before being processed.

##### URL upload

If a user selected url upload, the user can input a URL to a job poster found on government job search website. However, since the government website renders pages using javascript, a python library called Selenium can emulate a user and load up the contents behind the javascript. Selenium then returns the html of the job poster which is read into a temporary PDf using the python library called Weasyprint. The PDF then undergoes the same cleaning and processing as it would through file upload.

#### Processing the Job Poster

Government job posters are uniform in overall appearance, but have very loose restrictions on the type of content that can be found within each poster. The main structure of every job poster can be classified into two sections: 
* Detail Fields
* Education, Experience, and Assets

#### Identify similarities

Some identified similarities was how each poster had a header containing all of the detail fields such as salary, reference number, etc. Under each header the types of qualifications such as essential and assets were specified in strictly formatted questions. These similarities can be used to split the string into smaller strings such as header, experience, educations, and assets. 

#### Parsing Detail Fields

Using Fuzzywuzzy, the python library that handles fuzzy logic, matching fields such as salary and reference number was very straightforward.

#### Parsing Education, Experience, and Assets

Using Fuzzywuzzy, the python library that handles fuzzy logic, matching fields such as salary and reference number was very straightforward.

### Sensitive Applications

### Redacted Applications

