# List of fixes:
1. a
2. b
3. c
4. d

# Python Code

``` python
import re

def clean_symp(line):
    Cleaned_line = line.strip()
    Cleaned_line = Cleaned_line.upper()
    Cleaned_line = re.sub('^(DCS|NDCS|CWNT)','',Cleaned_line)
    Cleaned_line = Cleaned_line.replace('/',' ')
    Cleaned_line = Cleaned_line.replace('\\',' ')
    Cleaned_line = re.sub(r'(Â…|Â¢|Â)',' ',Cleaned_line) # remove 3 non-ascii characters
    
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
    regex1 = re.compile('^[\W]+')   # '\W' is the same as [^A-Za-z0-9_]
    Cleaned_line = regex1.sub('',Cleaned_line) 
    regex2 = re.compile('[\W]+$')
    Cleaned_line = regex2.sub('',Cleaned_line)
    Cleaned_line = Cleaned_line.strip()
    return Cleaned_line
```