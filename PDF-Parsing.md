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

### Populating the database

Once all relevant data is extracted from the poster, its fields populate Position and Requirement tables in the database using Django's ORM.

## File Structure

The redacting script requires a folder called sensitive to be present and expects all sensitive files to be placed in this folder. It will then create a folder name redacted and as it redacts documents in the sensitive folder it will recreate the corresponding file structure within the redacted folder.

# Processing applications

## Personal information

For privacy reasons, ScreenDoor has been developed and tested using data stripped of all personal or identifying information.

## Converting to dataframes

Completed applications are filled out via web forms on jobs.gc.ca, and are transmitted to hiring managers in PDF format comprised of tables with a key column and a value column. These tables are read using `tabula-py`, a Python wrapper for the Tabula Java library that reads in table data from PDF files and translates them into DataFrames, a `pandas` data structure.

## Cleaning the dataframes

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

