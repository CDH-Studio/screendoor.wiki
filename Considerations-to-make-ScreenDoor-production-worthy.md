# Required
ScreenDoor was a 4 month endeavor to prototype a solution to the current screening process using modern NLP technologies. While it was designed with the intention of being production-level quality, the intent was not to produce a production-ready solution. If ScreenDoor was to be greenlit for production, these are the considerations that must be taken into account to bring the application to the next stage.

All of the following considerations only consider the existing functionality of the application, and do not include any overhauls of existing features or new functionality.

## Sensitive data
Due to the restrictions of using personal information, PDF files with all sensitive information redacted out were used for development. However, this means that the original, sensitive files are currently incompatible with ScreenDoor, in both the PDF parsing and the application's ability to store/display that information. As a result, using ScreenDoor for its intended purpose (screening applicants) is not possible, as there is no way to link an applicant with their answers shown in ScreenDoor.

This problem is twofold. First, the application must be updated to support pdfs with sensitive data (PDF parsing, data models, frontend). Secondly, the location that the application is hosted must meet Protected B standards, as personal information must be secure.

## Translation (NLP logic)
Any production level app used within the government must be fully usable in both English and French. However, due to the main facet of ScreenDoor being language analysis, the actual functionality of the application changes depending on the language being processed. While the NLP library used in ScreenDoor does provide a ready-to-use French model, our tests found it to be extremely lacking compared to the English model. Training a French mode (or retraining an existing French model), along with unique logic to handle French grammar, date formatting, sentence structure, etc., would be required before ScreenDoor could handle French answers.

## Accessibility
Any production level app used within the government must meet AA accessibility standards. Due to the way that ScreenDoor's frontend was designed, meeting that standard with the current design would be near impossible. Meeting accessibility standards would likely require a full UI redesign, starting with the goal of the app meeting accessibility standards, rather than being aesthetically pleasing (as was the goal for the 4 month term).

## Translation (Front End)
The framework that ScreenDoor uses makes translation easy, but any visible text still needs to be translated, and functionality to swap between the languages on the application must be created.

# Recommended
While achieving the above would create a version of ScreenDoor that would be ready for production, there are several improvements and missing features that are notably lacking from ScreenDoor's MVP. If the app was to go into production, these features, while not required, would be excellent additions to the product.

## Screening Assessment Board Report Generation
ScreenDoor currently generates Screening Evaluation Sheets for individual applicants and their answers. However, there also exists the SABR, which is an excel sheet tabulating the results of the screening process. Once sensitive data is accessible by ScreenDoor, this sheet can be generated, rather than requiring the manager to manually fill in the fields themselves.

## Machine learning PDF parsing
The PDF parsing that ScreenDoor relies upon is built on a complex suite of rules and logical relations. While effective, it is errorprone and fixing specific errors can have adverse effects on the whole of the process. An AI solution to parsing PDFs and retrieving the desired data would be significantly more successful in the long run, as it would be more readily able to handle slight differences in appearance and styling.

## Poster Generation Tools
The ability to create a poster directly in ScreenDoor (and, conversely, the ability to export a created poster following the defined template) would be a great help to hiring managers looking for the correct way to format their job position before giving them to HR.

## Earlier Data Retrieval
While importing applications as PDFs is unavoidable, barring some miracle that would allow integration with the PSRS's database, positions could be received and parsed before they get posted to jobs.gc.ca, as the manager handling the recruitment for that position should already have all the material that resulted in the poster's creation. Whether a .docx file or directly via ScreenDoor, posters should only be scraped from jobs.gc.ca in the worst case.


## Intregate NLP with SES
Currently, the Screening Evaluation Sheet that ScreenDoor generates only takes into consideration the applicant's yes/no response, along with any notes added to that answer. There is no integration of the NLP analysis, such as whether the applicant met the experience requirement laid out in the question. Expanding the SES template to include more pertinent information generated by ScreenDoor could provide a large amount of value to people looking to analyse the people applying to their position.

## Scramble personal data
While having identifying information of applicants (name, phone number, address, etc.) is a requirement for ScreenDoor to meet its goal, the lack of immediately visible personal information has been identified as a potential feature. Not having personal information immediately visible can serve to remove biases, while still allowing applicants to be identified after the screening concludes.