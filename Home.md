![qual2db logo](https://calvin.edu/centers-institutes/center-for-social-research/images/qual2db+3+logo.png)

# Table of Contents
1. [Background](#background)
2. [Installation & Configuration](https://github.com/calvincsr/qual2db/wiki/Getting-Started#installation)

# Background
##What is qual2db?
qual2db is an python package that transforms Qualtrics survey data into multiple tables (Surveys, Blocks, Questions, Choices, Answers, Respondents, Responses) and uploads it into a MySQL [relational database.](http://en.wikipedia.org/wiki/Relational_database)(RDB)

qual2db was created by the [Center for Social Research](http://www.calvin.edu/admin/csr/) (CSR) at Calvin College. The multi-table data structure that qual2db provides is an important part of CSR's workflow.

##Why is qual2db useful?
There are many advantages to using a RDB for storing and managing Qualtrics survey data. A few of the biggest are:

**A master archive**

Have a lot of survey data? qual2db lets you stop worrying about spreadsheets, SPSS files, and folder paths, because all your survey data can be stored in one place in a standard format that includes useful metadata.

**Sharing data is easy** 

Need to share data across your research team? Using qual2db's master RDB means that everyone's reporting and analysis tools can point to one raw master MySQL dataset simultaneously.

**Powerful queries**

qual2db's RDB structure allows you to create powerful stacked queries for analysis and visualization. It is also easy to perform cross-survey analysis, since all your survey data is in the same place and the same format.

## How does qual2db work?
qual2db is composed of three main python objects (classes). The [qualInterface](https://github.com/calvincsr/qual2db/wiki/qualInterace-object) and the [sqlInterface](https://github.com/calvincsr/qual2db/wiki/sqlInterace-object) communicate with the Qualtrics API and a MySQL database respectively. The [survey](https://github.com/calvincsr/qual2db/wiki/survey-object) object uses both these objects to transfer and process data between systems.

###Folder structure
```
qual2db/
         __init__.py
         config.ini
         config.py
         qualInterface.py
         sqlInterface.py
         survey.py
         main.py
         setup.py
         thegui.py
         ToolTip.py
```
| File         | Description   
| :-------------|:------------- 
| config.ini      | configuration file
| config.py        | configuration file reader  
| qualInterface.py   | contains the qualInterface class and all the functions related to processing Qualtrics data
| sqlInterface.py       | contains the sqlInterface class and all the functions related to MySQL
| survey.py       | contains the survey object
| setup.py       | the setup gui
| thegui.py       | the user interface
| ToolTip.py       | contains the tooltip class used in the gui to assist users

###Database structure
When a Qualtrics survey is brought into the MySQL database it is stored in 5 related tables.

![table structure](http://calvin.edu/centers-institutes/center-for-social-research/images/table+structure.png?language_id=1)

| Table         | Description   
| :-------------|:------------- 
| surveys       | information about the survey
| blocks        | survey question blocks  
| questions     | questions and embedded data fields with detailed information
| choices       | question choices
| answers       | answers options for matrix and side-by-side questions
| respondents   | survey respondents with information
| responses     | every question response for every respondent