Question #31: What gets printed?
import re
sum = 0

pattern = 'back'
if re.match(pattern, 'backup.txt'):
    sum += 1
if re.match(pattern, 'text.back'):
    sum += 2
if re.search(pattern, 'backup.txt'):
    sum += 4
if re.search(pattern, 'text.back'):
    sum += 8

print(sum)
3
7
13 - correct
14
15
description: 
 search will see if the pattern exists anywhere in the string, while match will only check if the pattern exists in the beginning of the string.