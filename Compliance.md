## **Introduction**



## **Background**

The electoral compliance process for Community Change Voters (CCV) tracks expenses made by CCV and its state-committee counterparts (collectively referred to as "the committees") in support of candidates running for state and federal office. The committees make expenditures through a variety of mediums (referred to as "cost categories"), most often in the forms of staff time spent in direct support of a candidate or payments to vendors that present messages in support of candidates. The Federal Elections Commission (FEC) and its state counterparts (collectively referred to as "election compliance bodies" ECBs) set reporting requirements centered on the entity of the candidate. Legal requirements to report spending are triggered when cumulative spending in support of a candidates passes a given threshold, and reports must be filed within a given time-frame to avoid sanctions.  

## **Functionality**

### **Process**
In order to support the Compliance team in their mission to meet all election finance requirements and avoid sanctions, the following body of code creates processes to ingest, standardize, aggregate, and present expenses from multiple cost categories at the candidate level. This section is organized by the order of the 4 steps listed above, the appendix presents the same pages organized specific to cost categories.

### **Anchoring Tools**
There are two absolutely essential, anchoring items in the Compliance reporting system as constructed.
1. **Compliance Eyes** is the name of a Google Sheet that Compliance team members use to organize and track the candidates that the committees spend in support of and the individual expenses supporting those candidates. This sheet contains a table naming all of the candidates that CCV is supporting and their corresponding reporting trigger threshold. This sheet also contains a table of records for the aggregate spending in each cost category in support of each candidate, which Compliance Team members can indicate use to indicate whether spending in a given cost category on a given day has been reported to the ECB. 
2. **Compliance Dashboard** is the name of a Sisense Periscope dashboard that presents aggregates of all un-reported spending in support of each candidate, and indicates whether un-reported spending in support of a candidate has surpassed the reporting trigger threshold for the candidate. This dashboard includes an alert function that runs every 12 hours to check whether any candidate has surpassed their reporting threshold and sends an email to Compliance Team members if any candidate has surpassed their threshold.

## **Ingest**

### *Candidates and Thresholds*