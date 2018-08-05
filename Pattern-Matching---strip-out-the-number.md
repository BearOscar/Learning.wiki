Pattern Matching 方法1 - search

【1】基本search

import re

mystr='my name is maomao'

mysearch=re.compile(r'mao').search(mystr)

myresult=mysearch.group()

myresult -> 返回结果就是’mao’



import re

audit_need='High (18 Months)'

search_result= re.compile(r'([^\d]+)(\d+)([^\d]+)').search(audit_need)

result=int(search_result.group(2)

