
``` python
import pyodbc
cnxn = pyodbc.connect(r'DSN=Funnel;UID=ashadka;PWD=gobaba@@9')
cur = cnxn.cursor()
```
one example for reading database all in one
``` python
cur.execute(querystring)
results = cur.fetchall()
columns = [column[0] for column in cur.description]
cur.close()
```
``` python
dom_dtl = []
MDS_CD = []
for v1,v2 in results:
    dom_dtl.append(v1)
    MDS_CD.append(v2) 
```
Second examplr for reading the database line-by-line:
``` python
from symp_clean import clean_symp, to_str_udf
output_file = open('output_database.txt','w')

for i in range(10):
    row = cur.fetchone()
    if row == None:
        break
    SVC_REQ_str = to_str_udf(row[1])
    try:
        SVC_REQ_cleaned = clean_symp(SVC_REQ_str)
        output_file.write("\""+row[0]+"\",\""+SVC_REQ_cleaned+"\",\""+str(row[2])+"\",\""+str(row[3])+"\",\""+str(row[4])+"\",\""+str(row[5])+"\"\n")
    except: 
        print("string has invalid characters" + SVC_REQ_str)
        output_file.close()
output_file.close()    
```