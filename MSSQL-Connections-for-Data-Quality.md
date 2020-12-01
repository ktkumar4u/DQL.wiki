To connect with the MSSQL data source, the user needs to fill in the following parameters
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20fig-1.JPG
* Authentication Type 
# 
Window Authentication and SQL Server Authentication
# 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20fig-2.JPG
* Database Name
* Username
* Server
* Port
* Password as shown on the screen.
After filling in the parameters and clicking the validate button, the User will find the screen as shown.

### Load Type  
* Full Load defines loading of the Dataset before alteration fully from the source.
* Incremental Load defines the dataset loaded after alteration in the Dataset.
# 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-3%20JPG.png
In the Water Mark column there will be a dropdown from which the user can choose, in which column the addition of data is made.
# 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-4%20JPG.png
# 
By clicking the connect button user will find the screen showing
# Overview 
* Data source Type, 
* Dataset
* Total Attributes in the file, 
* Total record,
* Data Size. 
On the right corner, user can find 
## Audit Logs
Time and date of creation and any modification (Profiling and Curating) done on the dataset. 
## Governance
* Restricted (Level 3) which provides access to data that is classified as Restricted when the unauthorized disclosure, alteration, or destruction of that Data could cause a significant level of risk to the Organization or its affiliates.
* Private (Level 2) which provides access to data that is classified as Private when the unauthorized disclosure, alteration, or destruction of that data could result in a moderate level of risk to the Organization or its affiliates.
* Public (Level1) which provides access to data that is classified as Public when the unauthorized disclosure, alteration, or destruction of that data could result in little or no risk to the Organization or its affiliates.
* And all these three levels of users can Add or Invite users by clicking the icon at the left corner of the respective levels.
* User Terms where users can enter their terms.
* Platform Use which defines the level of use in Data Platform. Validate means the source will be used only for checks while Append for Data Output and Report for consolidation of Data with other sources.
# 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-6%20overview%20JPG.png
By clicking Schedule Profile at the right corner user can schedule to Profile and Curate a dataset and upon clicking the Run Profile icon user can run the profile and Curate process manually, and by clicking Delete Dataset user can delete a dataset.
# 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-7schedule%20profile.JPG
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-8%20run%20profile%20.JPG
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-9%20DELETE%20DATA.%20JPG.png
By clicking on 
# Datasets 
user will find the below screen which shows 
* Dataset
* Total attributes 
* Total Records
* Upload Time 
* Load Type
* Total DQ Score
* Impact Score 
* Actions
### 
which include the options such as 
* Edit
* Schedule 
* Profile 
### 
On clicking the icons at the right corner user can 
* Search Dataset Name
* Add Dataset 
* Delete a Dataset 
### 
Below to this user will find a Tabular Column listing 
* Attribute, 
* Business Name 
* Description 
* Data Type
* Individual DQ Scores 
* Impact Scores.
# 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-10%20DATASET.%20JPG.png
### DQ score 
79.2% is the percentage score of the quality of the data after profiling and curating. 
### Impact score 
24.7% is the percentage score of the data that has been profiled and curated.
### 
To schedule profiling and curating click the Schedule icon at the right corner and set time, date, and month followed by clicking submit.
#  
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-11%20schedule%20icon%20JPG.png 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-12%20sp.%20JPG.png
### 
To start profiling manually click Start Profile at the right corner.
# 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-13%20start%20profile.%20JPG.png
# Attribute
Upon clicking the attribute ID user will find the screen showing all the attributes and data and bar graph evaluation in the respective attribute in a tabular column.
#  
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-14%20attribute%20.%20JPG.png
# Properties
* Property 
* value
* Rule
* Curate
* Learning.
# 
## Property
#  
user will find the screen showing 
# 
* Attribute Business Name which is the shortest possible clear definition of a field that clearly defines the business context.
* Null / Blank / Unique which shows the metadata definition for field-level profiling to decide whether it can be Nullable or Blank or Unique
* Primary Key which is a dataset attribute, or combination of columns, to uniquely identify dataset records.
* Attribute Description which is the detailed information about the field that shall help other users of the platform understand its purpose, use, business context.
* Sensitivity Level which defines the degree of sensitivity related to indicate whether an asset contains personally identifiable information. Level 3 is Restricted, Level 2 is Private, Level is Public.
* Master which indicates ON and OFF, of the Master Data. ON if it is a master data attribute as defined in the MDM model. Details of the related MDM model and its relevant attribute should be defined if selected ON.
* Report which can be Set to Dimension / Measure depending on the type of field. The measure is a field that is a dependent variable; that is, its value is a function of one or more dimensions while Di¬¬mension is a field that can be considered an independent variable.
# 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-15%20properties%201%20.%20JPG.png
# 
By clicking the grid view icon at the right corner user will the find the screen with information in a tabular column.
# 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-16%20properties%202%20.%20JPG.png
## Values
* Pattern in which user can click + icon to write the expressions to create more flexible definitions for things like view filters, goals, segments, audiences, content groups, and channel groupings so as to use in profiling data quality like With Number and With Special Characters and it shows its count. 
* Length in which user can specify the Minimum and Maximum length for Data Quality Profiling if not identified automatically by the platform.
* Range in which user can specify the Minimum and Maximum range for Data Quality Profiling if not identified automatically by the platform.
* Enumeration in which user can specify valid values for Data Quality Profiling if not identified automatically by the platform by clicking the + icon.
# 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-17%20values%201.%20JPG.png
# 
By clicking the grid view icon at the right corner and values user will the find the screen with information in the tabular column.
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-18%20values%202.%20JPG.png
#
 
## Rule
Users can add rules to assess the data quality of a field and they allow users to verify whether the assets meet certain criteria. The rules editor allows the user to define groups of rules all under one or many. To add rules click the + icon and to search rules click on the search box after adding the rules.
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-19%20rules%201.%20JPG.png
# 
By clicking the grid view icon at the right corner and Rules user will the find the below screen.
# 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-20%20rules%202.%20JPG.png
## Curate
* Basic which refers to the simple rules that may involve formatting, normalization for data preparation. User can select the Basic rules by clicking the + icon such as Remove White Space Upper Case Conversion Date Curation SSN Curation Address Curation Driver License Curation Remove Escape Characters Remove Special Characters Zipcode Curation Remove Repeating Words Remove Stop Words Email Address Curation Integer Curation Diacritics Conversion Length Curation Phone Number Curation FirstName Curation Last Name Curation Location Curation.
# 
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-21%20CURATE%201.%20JPG.png
* Reference Dataset it validates against a dataset to check whether the data is valid/invalid and further curate the data to know the valid values. Users can set the reference dataset in the below Dataset box.
* Lookup Attribute defines the field that needs to be validated. Users can select the attribute in the bellow Attribute box.
* Resultant Attribute defines the output field value if the match happens against the Lookup attribute value.
* Advanced is the advanced algorithm application for data preparation. This uses a variety of statistical models, Deep Learning, and ML models depending upon the data and field type. Upon clicking the + icon user will find a dropdown showing Soundex Similarity, Nysiis Similarity, Metaphone Similarity, Levenshtein Distance, JaroWinkler Distance, Trigram Similarity. Users can also set values for Data preparation.
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-22%20CURATE%201CCC.%20JPG.png
# 
By clicking the grid view icon at the right corner and Curate user will the find the screen with information in the tabular column.

## Learning
Shows preview of simple known values, patterns, behaviors that shall be learned over time by user interaction with various data assets. This shall be used internally by the platform to understand more about the unique data culture that shall be specific to the individual organizations. Not all learnings shall be shown here as some are inbuilt within the internal assets of the model. 
* Accept shows User accepted valid values, patterns, behaviors, or asset definitions.
* Define shows User rejected or negated valid values, patterns, behaviors, or asset definitions.
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-24%20LEANING%201.%20JPG.png
# 
By clicking the grid view icon and learning at the right corner user will the find the screen with information in the tabular column.
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-25%20LEANING%202.%20JPG.png
## profile 
It provides the overall outcomes of the data for the user to understand each statistics of the field
# 
### Trending
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-26%20TRENDING.%20JPG.png
### Statistics, Quality statistics and Count statistics
It shows the percentage count of the Null, Blank, Digits, Distinct, Infinite, Duplicate, Missing, Unique, Characters, White space, Special characters. There is a filter option so that users can view any attribute.
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-27%20STATISTICS%20D%26C.%20JPG.png
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-28%20STATISTICS%20Q%26C.%20JPG.png
### Length statistics
It provides the minimum, average and Maximum length of computed for the user with edit option and filter to access.
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-29%20LENGTH%20STATISTICS%20Q%26C.%20JPG.png
### Pattern
It provides a percentage count for the valid and invalid patterns like, with special characters, initial, text only, with space, and with hyphens for the user analysis. Along with the edit option and filter to access for the user.
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-30%20PATTERN%20.%20JPG.png 
### Rules
It provides a clear status for the user about overall data and its statistics of the attributes with Description, Status, accepted count, unaccepted count, Total count, Accept percentage, and action for the rules.
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-31%20RULES.%20JPG.png
## Curate 
user find the screen which shows the percentage of curation done to this Dataset.
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-32%20BC.%20JPG.png
## Execution Logs
user will find the screen containing a tabular column which indicates Dataset Name and the Start Time, End Time for Curate, Profile and sense the Data, also the Duration for doing all the three process, the Status of all the process and an Action column where user can again Run the respective process of the respective Datasets.
https://github.com/ktkumar4u/DQL/blob/main/MSSQL%20%20Fig%20-33%20Execution%20logs.%20JPG.png

 

 








