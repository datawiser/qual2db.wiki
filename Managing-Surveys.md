### 1. Create a new survey object

```python
s = survey('SV_3x6Wxona1Hnp2nz')
```

### 2. Get information about the survey
```python
s.describe()
```
```
name:           Python Qual to MySQL Testing
qid:            SV_3x6Wxona1Hnp2nz
owner:          UR_ebajx7Cp5sOagfz
status:         1
creation:       2014-10-28 14:40:36
sqlid:          False
last refresh:   False
qualtrics:      2
mysql:          0
```
### 3. Add survey schema and data to MySQL
```python
s.update_sql()
```
### 4. Overhaul survey schema if any questions are changed
```python
s.overhaul()
```