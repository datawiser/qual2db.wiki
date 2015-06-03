## Creation
```python

import qual2db
qualInterface = qual2db.qualInterface()

```

## Functions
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


