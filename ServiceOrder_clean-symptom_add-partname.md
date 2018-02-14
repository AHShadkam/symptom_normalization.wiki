``` python
import re
import pandas as pd
import csv
from symp_clean import clean_symp, to_str_udf
SO_file = "C:\\Users\\ashadka\\Desktop\\Part predict\\IBM2018\\Washer_ServiceOrder_2017.txt"
PartName_file = "C:\\Users\\ashadka\\Desktop\\Part predict\\IBM2018\\Washer_PartName_02132018.txt"
SO_Wprtnm_file = "C:\\Users\\ashadka\\Desktop\\Part predict\\IBM2018\\Washer_ServiceOrder_withpartname.csv"

partname_df = pd.read_csv(PartName_file)

def attach_partname(part_inst):
    part_inst = str(part_inst)
    if (len(part_inst) == 0) or (part_inst in ['026-026-PGSAMPLE','026-026-TIDEPOD','026-026-UNSTOPABLES']):
        return 'NNN'
    else:
        partname_list = []
        part_list = part_inst.split(',')
        for part in part_list:
            if part in partname_df['prt_no_mix'].values:
                a=partname_df[partname_df['prt_no_mix']==part]['mst_prt_ds'].values[0]
                partname_list.append(a)
            elif part[:-1] in partname_df['prt_no_mix'].values:
                part_rebuilt = part[:-1]
                a=partname_df[partname_df['prt_no_mix']==part_rebuilt]['mst_prt_ds'].values[0]
                partname_list.append(a)
            else:    
                partname_list.append(part)
        return '||'.join(partname_list)
        

i = 0
for chunk in pd.read_csv(SO_file,chunksize = 20000):
    i += 1
    chunk['SVC_REQ'] = chunk['SVC_REQ'].apply(to_str_udf)
    chunk['SVC_REQ'] = chunk['SVC_REQ'].apply(clean_symp)
    chunk['parts_all_inst_lst_name'] = chunk['parts_all_inst_lst'].apply(attach_partname)
    
    if i ==1:
        chunk.to_csv(SO_Wprtnm_file,index=0,quoting=csv.QUOTE_NONNUMERIC,header=1)
    else:
        chunk.to_csv(SO_Wprtnm_file,index=0,quoting=csv.QUOTE_NONNUMERIC,header=0,mode = 'a')
```