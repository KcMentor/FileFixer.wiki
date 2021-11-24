# Design
## Design Patterns Used

### Facade

This design pattern was used as it allowed us to abstract the wide array of complex logic and functionality from the user.

As seen in the image below, the class FileFixer is designed to be the facade in this instance. As it makes use of all the complex functionalities and other classes or methods from the project. This is seen amongst the various methods such as "fixFiles" which, uses the "readerCSV" class to read the information from the CSV file, in addition to this other methods and classes are also used within the FileFixer class to execute functionality such as reading the pdf file names, renaming the files, checking the existing format of files and adding a renamed file to the nested file directory.


### Strategy 

This design pattern was used as it provided the benefit of implementing multiple strategies that carry out similar but different roles to achieve a common task.

As seen in the code there are three different search strategies one that searches by name, another by the participant, and lastly a search that uses a student's ID. This was designed such that it would account for retrieving different identifiers of different types that can be used to identify a student's information in the CSV file in order to rename it correctly. 


## Class Diagram

# Implementation
How to run, Setup requirements

# Testing and Evaluation
Test Cases and Suites, Demo video link
