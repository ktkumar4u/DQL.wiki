To get a Snowflake connection, the user should fill following parameters, 
   * Account name
   * URL for Snowflake Database 
   * Username
   * Password
   * Database
   * Schema Name 
   * Warehouse details.

Upon clicking validate, the user can find a tabular column showing 
   1. Table Name
   2. Rows count 
   3. Total size 
   4. Load Type 
   * Full Load defines loading of the Dataset before alteration fully loaded from the source.
   * Incremental Load defines the dataset loaded after the addition of any data in the Dataset.
   6. Water Mark Column
   7. Action. 
   Users can also search the required file in the search box.

In the Fingerprint column, the user can choose in which column the addition of data is made.

After selecting the required file and clicking connect user will find the screen showing the
##  Overview
   * Data source Type 
   * Dataset
   * Total Attributes in the file 
   * Total record
   * Data Size. 

On the right corner, the user can find,
### Audit Logs 
   Shows created, Uploaded Dataset's, and Changed Data source name's time and data.

Below there will be,
### Governance
   * Restricted (Level 3) which provides access to data that is classified as Restricted when the unauthorized disclosure, alteration, or destruction of that Data could cause a significant level of risk to the Organization or its affiliates.
   * Private (Level 2) which provides access to data that is classified as Private when the unauthorized disclosure, alteration, or destruction of that data could result in a moderate level of risk to the Organization or its affiliates.
   * Public (Level1) which provides access to data that is classified as Public when the unauthorized disclosure, alteration, or destruction of that data could result in little or no risk to the Organization or its affiliates. And all these three levels of users can Add or Invite users by clicking the icon at the left corner of the respective levels.
   * User Terms where users can enter their terms.
   * Platform Use which defines the level of use in Data Platform. Validate means the source will be used only for checks while Append for Data Output and Report for consolidation of Data with other sources.

## Datasets  
   * Dataset
   * Total attributes 
   * Total Records 
   * Upload Time 
   * Load Type
   * Total DQ Score 
   * Impact Score 
   * Action which include the options such as Edit, Schedule and Profile. 

On clicking the icons at the right corner user can Search Dataset Name, Add Dataset and Delete a Dataset.

Upon clicking the attribute ID user will find the screen showing all the attributes and data and bar graph evaluation in the respective attribute in a tabular column.

## Properties
   * Property
   * value
   * Rule
   * Curate 
   * Learning.
### Property
   * Attribute Business Name which is the shortest possible clear definition of a field that clearly defines the business context.
   * Null / Blank / Unique which shows the metadata definition for field-level profiling to decide whether it can be Nullable or Blank or Unique
   * Primary Key which is a dataset attribute, or combination of columns, to uniquely identify dataset records.
   * Attribute Description which is the detailed information about the field that shall help other users of the platform understand its purpose, use, business context.
   * Sensitivity Level which defines the degree of sensitivity related to indicate whether an asset contains personally identifiable information. Level 3 is Restricted, Level 2 is Private, Level is Public.
   * Master which indicates ON and OFF, of the Master Data. ON if it is a master data attribute as defined in the MDM model. Details of the related MDM model and its relevant attribute should be defined if selected ON.
   * Report which can be Set to Dimension / Measure depending on the type of field. The measure is a field that is a dependent variable; that is, its value is a function of one or more dimensions while Dimension is a field that can be considered an independent variable.



