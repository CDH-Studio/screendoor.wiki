# Reliance on PDF as data source

Since this project was conceived as fitting in to an existing organizational process relying on PDF files, it relies on PDF files as its data source. Since PDF is not structured data, it presented a number of challenges, both for parsing job posters any applications.

# Job posters

Job posters contain information about a position to be hired for within the Government of Canada, and the requirements that each applicant is expected to meet. While they may be received by hiring managers or HR in PDF format, they are also available publicly from the federal government's hiring portal, jobs.gc.ca.

## Importing job posters

Job posters can be imported into Screendoor via URL or PDF file upload.

### File upload

Files are translated into a string using a Python wrapper for the Java library `Tika`. Our script then cleans the string of any footers or headers that were read in before being processed.

### URL upload

Since jobs.gc.ca renders job information using JavaScript, the information cannot be easily scraped. ScreenDoor utilizes `Selenium`, a framework for testing web applications, to return the HTML content of the job poster. To allow URL and file input to be processed using the same script, that HTML is rendered as a PDF file using the Python-based `Weasyprint`, and then processed.

## Processing job posters

While government job posters are relatively uniform, variation can exist to the extent that a "one size fits all" solution is difficult to execute. Each job poster can be divided into two sections: 
* Detail fields
* Education, experience, and assets

### Identifying subsections

A consistent feature of job posters is a header containing all of the detail fields such as salary, reference number, etc. A header is followed by a section outlining the qualifications and assets required for the position. Various patterns are used split the position string into smaller strings such as header, experience, educations, and assets. 

### Parsing detail fields

Due to small variations between job posters, fuzzy logic is used to match fields such as salary or referenced number. FuzzyWuzzy, a Python library, is used to identify a ratio of similarity between a predefined term such as "salary" and the fields of the job poster. For detail fields, a ratio of 80 per cent has been used.  

### Parsing education, experience, and asset criteria

Formatting of education, experience, and asset criteria varies significantly between job posters, to the point that any general sentence-splitting function would not suffice. To address this problem, regular expressions are used to identify headers in the text block such as "EDUCATION." These headers are then used to separate the text further into smaller text blocks that can be filtered out based on an array of text that can be ignored. Once the relevant requirement are left, more regular expressions are used to separate the sentences. The strings remaining are taken as requirements. Still, some sentences consist of definitions, or additional information, and are cleaned out using another array of excluded sentences. Through trial and error, this parsing cycle has been improved based on the results of 100+ job posters.

### Add Data to Database Model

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

