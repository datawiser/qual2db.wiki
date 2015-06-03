## Creation
```python

import qual2db
qualInterface = qual2db.qualInterface()

```

## Functions
### getSchema()
Gets XML survey schema from Qualtrics via a URL API call and processes it into a dictionary of lists.

**input:**
```python
qualInterface.getSchema()
```
**output:**
```python
qualInterface.getSchema()
```
Parameter     | Description
------------- | -------------
qid           | A Qualtrics survey id (required)
sqlid         | The SQL id of the survey (if it is already in MySQL). Using this will replace the qid throughout
the schema data.
enddate       | The latest response date to include. (optional)
respondent    | A qualtrics respondent id. If specified, only data for this respondent are returned. (optional)
 
### getData()
Gets XML survey data from Qualtrics via a URL API call. Date format:YYYY-MM-DD hh:mm:ss.
```python
qualInterface.getData()
```
Parameter     | Description
------------- | -------------
survey_object | A pre-created survey object. (required)
startdate     | The earliest response date to include. (optional)
enddate       | The latest response date to include. (optional)
respondent    | A qualtrics respondent id. If specified, only data for this respondent are returned. (optional)
limit         | Limits the number respondents' data returned (optional)
debug         | Exposes the API URL call sent to Qualtrics to access the raw XML data

