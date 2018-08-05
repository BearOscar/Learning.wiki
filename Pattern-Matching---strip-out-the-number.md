import re \n
audit_need='High (18 Months)' \n
search_result= re.compile(r'([^\d]+)(\d+)([^\d]+)').search(audit_need) \n
result=int(search_result.group(2) \n

