`Current underlying assumptions:`

* Storing files locally (waiting for Emme s3 Bucket)
* Renaming files during download (getting a prompt on where to save and what to name the file when you click the download file link)
* Will add file links to Hospital List Spreadsheet after uploading to Emme s3 Bucket


## 1.0 Start Here
1.1 Choose an available state to start with from [Data Extraction State List Assignments](https://docs.google.com/spreadsheets/d/1Aq_ymBY4T5nuLAl4rDQ01QDJVqmtgF74lYAUY53nRPQ/edit?usp=sharing) **TAB 2** 

**Please fill out the row highlighted below**
![Data Extraction State List|width=50](https://github.com/erynnp/project-saraswati-main/blob/main/assets/stateExtractionList.PNG)

1.2 Visit [Patient Rights Advocates site](https://hospitalpricingfiles.org/) - Navigate to Hospital Price Tools => Hospital Price Files Finder
![Hospital Price Files Finder Link](https://github.com/erynnp/project-saraswati-main/blob/main/assets/hospitalfiles.PNG)

1.3 Choose State

![Choose a state|width=50](https://github.com/erynnp/project-saraswati-main/blob/main/assets/selectState.PNG)

1.4 The state should be named in the search column (ie. IL) with the number of total files on the site for that state (ie. 208 results)
![State and Number of Files](https://github.com/erynnp/project-saraswati-main/blob/main/assets/stateNresults.PNG)


## 2.0 Downloading and Storing Files
2.1 Hospitals w/o Files - When there is no MRF (Machine Readable File), click details, go to the hospital site, and try to find the files manually
![Find Files](https://github.com/erynnp/project-saraswati-main/blob/main/assets/noMRF.PNG)

2.2 Hospitals w/ File & w/ CCN - Name file with CCN for now
![Name File with CCN](https://github.com/erynnp/project-saraswati-main/blob/main/assets/withCCN.PNG)

2.3 Hospitals w/ File & w/o CCN - Name file with hospital name and address to reference later
![Name File with Hospital Name and Address](https://github.com/erynnp/project-saraswati-main/blob/main/assets/noCCN.PNG)


## 3.0 Update US Hospitals Spreadsheet
`// Coming Soon - will add once we have the Emme S3`

`// Will update all of the file names with Unique ID before uploading`