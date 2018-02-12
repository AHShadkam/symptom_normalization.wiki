# List of fixes:
(be careful some modules like .strip() does not work on float type. it is especially important for excel inputs)
1. strip the text. it needs to be repeated every time before removing sth from the beginning of a string.
2. Make string upper case.
3. Remove 'NDCS','DCS','CWNT' from the beginning of the string.
4. Replace forward and backward dashes with a whitespace.
5. Remove bad characters like Â…, Â¢, Â (another idea is to remove these in another function before passing here. if you have some float dtypes in the list you nay want to use sympstr(symp) to convert it to string. but bad characters like Â will return error when using str() )
6. Remove NDCS,CWNT,CNWT from anywhere in string.
7. convert all multi white spaces to single whitespace.
8. replace patterns like "DED $200.00" or "APV $80.00" with single whitespace. then remove multi whitespaces
9. replace words like " APV " or " DED " with whitespace, then replace the multi spaces. (sometimes the DED or APV happen without any number after it.)
10. replace patterns like "SO: 45674895" "SO#45674895" "SO 45674895" "SO# 45674895" with single whitespace. then remove multi whitespaces
11. remove any non-alphanumeric characters from head and tail of string.
12. strip before returning the value

## Travis recommendations
* Remove the apostrophe. replace it with ''
* Don’t clean up “ – “ dashes or “ & “Ampersand
* Do clean up other special characters such as ;:’”/\+=<>,.()*
* When removing special characters if there is not a space before or after add a space unless it is the first or last character
* substitute "RECAL" or "RE CALL" with "RECALL"
* MA CHECK, MPA CHECK
* "RE MORK" to "REWORK"
* remove all number that are 3+ digits up to 9 or 10 digits.




# Python Code

``` python
import re

def to_str_udf(mystr):
    """ convert the input to string, works on float and bad characters, useful specially for Excel file inputs """
    try:
        mystr_converted = str(mystr)
    except:
        # mystr = mystr.encode('utf-8')
        mystr = ''.join([x for x in mystr if ord(x) < 128])
        mystr_converted = str(mystr)

    return mystr_converted


def clean_symp(line):
    Cleaned_line = line.strip()
    Cleaned_line = Cleaned_line.upper()
    Cleaned_line = re.sub('^(DCS|NDCS|CWNT)','',Cleaned_line)
    Cleaned_line = Cleaned_line.replace('/',' ')
    Cleaned_line = Cleaned_line.replace('\\',' ')
    # Cleaned_line = re.sub(r'(Â…|Â¢|Â)',' ',Cleaned_line) # remove 3 non-ascii characters
    
    Cleaned_line = re.sub(r'NDCS','',Cleaned_line)
    Cleaned_line = re.sub(r'CWNT','',Cleaned_line)
    Cleaned_line = re.sub(r'CNWT','',Cleaned_line)

    Cleaned_line = re.sub('\s+',' ',Cleaned_line)   # convert all multi whitespaces to single whitespace
    Cleaned_line = re.sub(r'(DED|APV) \$(\d+)[.](\d+)',' ',Cleaned_line)
    Cleaned_line = re.sub('\s+',' ',Cleaned_line)
    Cleaned_line = re.sub(r'SO..?(\d+)',' ',Cleaned_line)
    Cleaned_line = re.sub('\s+',' ',Cleaned_line)
    
    # last modifications
    Cleaned_line = re.sub(r'\b(APV|DED)\b',' ',Cleaned_line)  # remove "APV" or "DED", not from a word
    Cleaned_line = re.sub('\s+',' ',Cleaned_line)
    regex1 = re.compile('^[^A-Z0-9]+')   # remove initial non-alphanumeric
    Cleaned_line = regex1.sub('',Cleaned_line) 
    regex2 = re.compile('[^A-Z0-9]+$')   # remove trailing non-alphanumeric
    Cleaned_line = regex2.sub('',Cleaned_line)
    Cleaned_line = Cleaned_line.strip()

    # Travis suggestions
    Cleaned_line = re.sub('[\']','',Cleaned_line) # remove apostrophe
    Cleaned_line = re.sub('[^\w\-&]',' ',Cleaned_line) # remove special chars except '-' '&'
    Cleaned_line = re.sub('(\d{3,30})',' ',Cleaned_line) # remove numbers with 3+ digits
    Cleaned_line = re.sub('\s+',' ',Cleaned_line)
    Cleaned_line = Cleaned_line.strip()

    return Cleaned_line
```
### sample use
``` python
output_file = open('output_symptom.txt','w')
for symp in symptoms:
    symp1 = to_str_udf(symp)
    symp2 = clean_symp(symp1)
    output_file.write(str(symp2)+'\n') 
output_file.close()
```

## Bad Characters
in order to find bad characters to remove in clean_symp function, use:
```
""" the str() function can't process the bad characters""""
for symp in symptoms:
    try:
        str(symp)
    except:
        print(symp)
```

## Error
if you see error ``` AttributeError: 'float' object has no attribute 'strip' ```  
while using the clean_symp function, then it is possible that the argument you passed to function is not string.
use the following code to convert it.
``` python
f =[]
for i in symptoms:
    try:
        f.append(str(i))
    except:
        mm= i.encode('utf-8')
        mm= re.sub('Â…',' ',mm)
        mm= re.sub(r'Â¢',' ',mm)
        mm= re.sub(r'Â',' ',mm)
        f.append(str(mm))
```