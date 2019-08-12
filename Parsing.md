# PARSING

Due to the constraints of the project, most of input data consists of PDF files which cannot be easily parsed due to no underlying data structure. To account for this, parsing scripts had to be written for three main types of input being:

* Job Posters
* Sensitive Applications (Requires Redacting)
* Redacted Applications

## Job Posters

Job posters contain information of the job position and the requirements that each applicant are expected to meet. They are what Screendoor uses to create job positions that users can use to upload applications and share with other users.

### Importing job posters

There are two ways to import a job poster into Screendoor, URL or by file upload.

#### file upload

If a user selected file upload, the file will be read into a string using a python PDF-To-Text library called tika. The string is cleaned of any footers or headers that were read in by mistake before being processed.

#### url upload

If a user selected url upload, the user can input a URL to a job poster found on government job search website. However, since the government website renders pages using javascript, a python library called Selenium can emulate a user and load up the contents behind the javascript. Selenium then returns the html of the job poster which is read into a temporary PDf using the python library called Weasyprint. The PDF then undergoes the same cleaning and processing as it would through file upload.

### Processing the Job Poster

Government job posters are uniform in overall appearance, but have very loose restrictions on the type of content that can be found within each poster. The main structure of every job poster can be classified into two sections: 
* Detail Fields
* Education, Experience, and Assets

### Identify subsections

Some identified similarities was how each poster had a header containing all of the detail fields such as salary, reference number, etc. Under each header the types of qualifications such as essential and assets were specified in strictly formatted questions. These similarities can be used to split the string into smaller strings such as header, experience, educations, and assets. 

### Parsing Detail Fields

Using Fuzzywuzzy, the python library that handles fuzzy logic, matching fields such as salary and reference number requires a conditional statement that checks if the ratio of similarity is higher than the set threshold which is 80% for detail fields.

### Parsing Education, Experience, and Assets

Larger text blocks such as education, experience and assets varies significantly between posters, to the point that any general sentence-splitter function would not be enough to extract the requirements. To address this problem, regex rules were written to identify headers in the text block such as "EDUCATION" or "NOTE:". These headers were used to separate the text further into smaller text blocks that can be filtered out based on an array of ignored sections. Once the sections of relevant requirement are left, more regex laws are written to separate the sentences and these sentences are considered as requirements. Some sentences are definitions or extra information, and are cleaned out using another array of excluded sentences. Through trial and error, this parsing cycle has been improved based of the results of 100 job posters.

### Add data to position and return model to Django

Once all the data is extracted from the poster, it can be added to a database model called Position and is returned to django to be saved once the user selects save.

## Sensitive Applications

Due to the time constraints for developing Screendoor, a request for testing data such as applications would raise concerns about personal data usage and would result in many wasted cycles waiting for date. Instead, Screendoor has used redacted data that has been produced by a redacting script that reads in sensitive data on premises. This data is then considered safe to use for testing purpose.

### File structure

The redacting script requires a folder called sensitive to be present and expects all sensitive files to be placed in this folder. It will then create a folder name redacted and as it redacts documents in the sensitive folder it will recreate the corresponding file structure within the redacted folder.

### Extracting the application data as a table

A government standard application form is very tabular in nature and python libraries such as tabula can extract the tables from a PDF file into a pandas dataframe. This dataframe can be traversed using rows, columns, and indexes.

## Redacted Applications

