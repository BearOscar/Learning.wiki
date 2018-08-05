import re

audit_need='High (18 Months)'

search_result= re.compile(r'([^\d]+)(\d+)([^\d]+)').search(audit_need)

result=int(search_result.group(2)

