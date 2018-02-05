
``` python
import pyodbc
cnxn = pyodbc.connect(r'DSN=Funnel;UID=ashadka;PWD=gobaba@@9')
cur = cnxn.cursor()
```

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