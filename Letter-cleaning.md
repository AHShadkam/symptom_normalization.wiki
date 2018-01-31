# list of special character count 

``` python
import re
file_path = 'Washer_symp_sample.txt' 

letter_dict ={}
with open(file_path,'r') as f:
    letters = [letter for line in f for letter in line.upper() if re.match('[^0-9A-Z]',letter)]
    for letter in letters:
        if letter in letter_dict.keys():
            letter_dict[letter] +=1
        else:
            letter_dict[letter] =1
    print(letter_dict)
```
Result:
```
{'\x80': 130, '\x82': 138, '\t': 1, '\n': 67796, '\r': 90, '!': 1, ' ': 294961, '#': 2816, '\xa2': 7, '%': 47, '$': 7550, "'": 1137, '&': 447, ')': 273, '(': 306, '+': 369, '*': 162, '-': 5801, ',': 5247, '/': 22705, '.': 11131, '\\': 2822, '\xbb': 1, ':': 626, '=': 9, '<': 1, '\xbf': 1, '>': 28, '@': 19, '\xc3': 138, '\xc2': 7, '"': 174, ';': 774, '_': 3, '\xe2': 130, '\xa6': 130, '\xef': 1, '?': 109, '|': 8, '~': 2}
```

## working with Excel file:
In excel file we my have all digit rows, and it will be transferred to python as a float not string. 
the float does not have .upper() or .strip() methods. so for example line.upper() will not work. 
``` python
AttributeError: 'float' object has no attribute 'upper' 
```
ok, lets convert each line to string using str() function. but if there are bad characters in the line (like 'Â') then str() function does not work.

# find lines with the special character
```python
""" the str() function can't process the bad characters""""
for symp in symptoms:
    try:
        str(symp)
    except:
        print(symp)
```

``` python
file_path = 'Washer_symp_sample.txt' 

with open(file_path,'r') as f:
    line_counter = 0
    for line in f:
        line_counter +=1
        if re.search('\xbf',line):
            print('line#' + str(line_counter)+' => '+line)
```
Result
```
line#1 => ﻿SVC_REQ
```
