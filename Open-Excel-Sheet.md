``` python
import pandas as pd

xlsx = pd.ExcelFile('Copy of IW_PA Service Order Creates_Wk 52 - Symptom _ Error Review.xlsx')

sheet1 = xlsx.parse(0)

symptoms = sheet1.loc[:,'SVC_REQ']

```