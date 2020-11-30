
On the Catalog Screen, Click on Top Right  **+** as shown in fig. to add source
 
![Add_DS](https://github.com/ktkumar4u/DQL/blob/main/Add_DS.jpg)



By clicking SQL, user will configure SQL connection for the  SQL connection such as Authentication Type followed by a dropdown showing  

Window Authentication  and then  SQL Server Authentication, Database Name, Username, Server, Port, Password as shown below. 



![SQL Connection 2 ](https://github.com/ktkumar4u/DQL/blob/main/Configure_SQL_Connection_2.jpg)

There are 2 Types of Loading 

## **Full Load **
## **Incremental**

## **Full Load**

For Full Loads, User should chose the checkbox for the Table they will be Profiling and choose the Full option in the Load Type dropdown
 
Full Load allows Full Loading of the Dataset from the source as shown below : 

[https://github.com/ktkumar4u/DQL/blob/main/Configure_SQL_Connection_Full.jpg](Full_Load)

After this, the user should click the **Connect** Button highlighted in RED


## **Incremental**
Incremental Load allows the dataset loaded to be loaded after updation of any data in the source and this can be setup initially as below or scheduled for Loading  periodically  i.e. hourly/daily/weekly/monthly
![]( https://github.com/ktkumar4u/DQL/blob/main/Configure_SQL_Connection_incr_3.jpg)

In Water Mark column  user should choose the **Date** column which captures the updates






After this, the user should click the **Connect** Button highlighted in RED
