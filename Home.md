Welcome to the EasyTriage wiki!

A triage age tool base on Lucene(http://lucene.apache.org/).

#The main steps are as follows:
1. Download the log of each test case from url, only download the testcase.log file. 
2. Create index for these logs. 
3. Do search according to the key word and ignore key word in config files. 
4. Put each of the triage result to dbc. 
5. Add the triage result url to json file to upload. 

#Class description:
#1. package com.easytriage.analysis 
  (1)CreateIndexAndSearch: create index according to the logs and search the result based on the key words. 
  (2)Doc: the description of the lucene index file, including the name, content, path. 
  (3)GetLogs: download the testcase.log from url. 
  (4)HttpsUtil: support https, for some testcase.log url is with https. 
  (5)Triage: the main method for triage, will call the method to do triage for dashboard. 
  (6)TriageHelper: support triage action.
#2. package com.easytriage.result 
  (1)LogHandler: help to upload the triage result to dbc. 
  (2)SSHHelper: contains ssh method to upload the result url to the json file on mc 