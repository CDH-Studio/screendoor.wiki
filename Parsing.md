## PARSING

Due to the constraints of the project, most of input data consists of PDF files which cannot be easily parsed due to no underlying data structure. To account for this, parsing scripts had to be written for three main types of input being:

* Job Posters
* Sensitive Applications
* Redacted Applications

### Job Posters

Job posters contain information of the job position and the requirements that each applicant are expected to meet. They are what Screendoor uses to create job positions that users can use to upload applications and share with other users.

#### Importing job posters


#### Breaking down job posters

Government job posters are uniform in overall appearance, but have very loose restrictions on the type of content that can be found within each poster. Through leveraging the python PDF-To-Text library called tika, The poster can be converted into a string. This string contains all of the text on the PDF read from left to right, top to bottom and can be compared with other poster strings to identify similarities. 

Some identified similarities was how each poster had a header containing all of the single field details such as salary, reference number, etc. Under each header the types of qualifications such as essential and assets were specified in strictly formatted questions. These similarities can be used to split the string into smaller strings such as header, experience, educations, and assets.

### Sensitive Applications

### Redacted Applications

