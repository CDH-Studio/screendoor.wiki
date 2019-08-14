# PARSING IN SCREENDOOR

Due to the constraints of the project, most of input data consists of PDF files which cannot be easily parsed due to no underlying data structure. To account for this, parsing scripts had to be written for three main types of input being:

* Job Posters
* Sensitive Applications (Requires Redacting)
* Redacted Applications

# JOB POSTER

Job posters contain information of the job position and the requirements that each applicant are expected to meet. They are what Screendoor uses to create job positions that users can use to upload applications and share with other users.

## Importing Job Posters

There are two ways to import a job poster into Screendoor, URL or by file upload.

### File upload

If a user selected file upload, the file will be read into a string using a python PDF-To-Text library called tika. The string is cleaned of any footers or headers that were read in by mistake before being processed.

### URL upload

If a user selected url upload, the user can input a URL to a job poster found on government job search website. However, since the government website renders pages using javascript, a python library called Selenium can emulate a user and load up the contents behind the javascript. Selenium then returns the html of the job poster which is read into a temporary PDf using the python library called Weasyprint. The PDF then undergoes the same cleaning and processing as it would through file upload.

## Processing the Job Poster

Government job posters are uniform in overall appearance, but have very loose restrictions on the type of content that can be found within each poster. The main structure of every job poster can be classified into two sections: 
* Detail Fields
* Education, Experience, and Assets

## Identify Subsections

Some identified similarities was how each poster had a header containing all of the detail fields such as salary, reference number, etc. Under each header the types of qualifications such as essential and assets were specified in strictly formatted questions. These similarities can be used to split the string into smaller strings such as header, experience, educations, and assets. 

## Parsing Detail Fields

Using Fuzzywuzzy, the python library that handles fuzzy logic, matching fields such as salary and reference number requires a conditional statement that checks if the ratio of similarity is higher than the set threshold which is 80% for detail fields.

## Parsing Education, Experience, and Assets

Larger text blocks such as education, experience and assets varies significantly between posters, to the point that any general sentence-splitter function would not be enough to extract the requirements. To address this problem, regex rules were written to identify headers in the text block such as "EDUCATION" or "NOTE:". These headers were used to separate the text further into smaller text blocks that can be filtered out based on an array of ignored sections. Once the sections of relevant requirement are left, more regex laws are written to separate the sentences and these sentences are considered as requirements. Some sentences are definitions or extra information, and are cleaned out using another array of excluded sentences. Through trial and error, this parsing cycle has been improved based of the results of 100 job posters.

## Add Data to Database Model

Once all the data is extracted from the poster, it can be added to a database model called Position and is returned to django to be saved once the user selects save.

# REDACTING SENSITIVE APPLICATIONS

Due to the time constraints for developing Screendoor, a request for testing data such as applications would raise concerns about personal data usage and would result in many wasted cycles waiting for date. Instead, Screendoor has used redacted data that has been produced by a redacting script that reads in sensitive data on premises. This data is then considered safe to use for testing purpose.

## File Structure

The redacting script requires a folder called sensitive to be present and expects all sensitive files to be placed in this folder. It will then create a folder name redacted and as it redacts documents in the sensitive folder it will recreate the corresponding file structure within the redacted folder.

## Extracting The Application Data as a Table

A government standard application form is very tabular in nature and python libraries such as tabula can extract the tables from a PDF file into a pandas dataframes. These dataframes can be traversed using rows, columns, and indexes.

## Cleaning The Data

After Tabula reads in the data, there is a list of dataframes that contains the tabular data of every applicant in the batch. Some of these tables contain additional columns and rows of N/A values added in due to incorrect parsing. During the cleaning step, these N/A rows and columns are removed and the list of dataframes is split into many smaller lists of dataframes each representing individual applicants.

## Extracting Raw Text

Since Tabula does not keep track of headers or any text not part of a table, Tika must be used. Tika turns the PDF file into a raw text that is stored in a string for further use in the program. The string is also separated into an array where every index contains a separate application.

## Identify Resume

Certain tables such as resumes must be removed as they contain private details. By searching the raw text for every applicant for the resume header, the first 3-5 words of the resume can be found and stored in an array. This is so that during data extraction if a cell starts with the same 3-5 words, it is identified as a Resume and removed.

## Identify Complementary Answers

The problem with with Tabula library is that several newlines in a row are concatenated to a single newline. To overcome this issue, the complementary answers in the raw text are extracted with their original newlines. When these answers are identified during data extraction, the original text is subbed in with the newlines replaced by a special character string. This is so that the parsing script can identify the original document newlines from any that are inserted or removed by external libraries.

## Merge Split Tables

Some tables in the original PDF are split across tables but are recognized as separate tables by Tabula. These tables are identified and merged by taking advantage of the rigid formatting found in government application formats. For example, a question is always followed by an answer and so if there is no answer after a question, an assumption that this is a case of a split table can be made.

##  Redact Fields

If a private field such as Address is detected, the value is deleted and instead replaced with the value "REDACTED".

##  Render Tables Into HTML

The redacted tables are converted into HTML using Weasyprint and rendered using CSS to make the tables parse friendly. The pages are collected into a document and written into a final redacted document that is placed in the proper directory within the redacted folder.

# PARSING APPLICATIONS

The applications that were used to writhe the application parsing script were redacted files with slightly different format than the original file. The tables are read using the Tabula library much like how the redactor reads in sensitive files.

## Cleaning The Dataframes

The dataframes extracted by Tabula  are cleaned before any processing can occur. Each table's data is first converted into strings and any newlines stored as special characters by the redactor are converted back into newlines. N/A filled columns and rows are removed and the number of applicants in the batch of applications are counted. As every applicant is processed, the loading bar indicating total progress is updated.

## Merging Split Data

Any split dataframes are merged based of common structuring rules observed in government application forms. 

## The Data Extraction Cycle

For every dataframe, a general check if the dataframe contains values and is not None is made. If passed, multiple checks are performed checking to see if the Dataframe is:
* A question or an answer dataframe
* An education dataframe
* A stream dataframe
* If the dataframe contains a classification
* If the dataframe contains any single_line values Ex. Primary Language

Depending on the check, the subsequent data is extracted and inserted into it's corresponding model. For example, an answer's data would be inserted into a FormAnswer model.

## Applicant ID Generation and Model Saving

Once all of the data has been extracted, every generated model such as FormQuestions and FormAnswers are concatenated into a list. Every item in the list is saved and set to the parent applicant being processed at the time.

