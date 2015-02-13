Connection string to the data source can also be defined in the App.config or Web.config files located at the project or solution folders. Here is an example of configuration file with 3 connection strings.

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <connectionStrings>
    <add name="EnumComposer" providerName="System.Data.SqlClient" connectionString="server=(local);Initial Catalog=AdventureWorks2014;Integrated Security = true;" />
    <add name="Access" providerName="System.Data.OleDb" connectionString="Provider=Microsoft.ACE.OLEDB.12.0;Data Source=c:\temp\database.accdb;Persist Security Info=False" />
    <add name="Text" providerName="System.Data.Odbc" connectionString="Driver={Microsoft Text Driver (*.txt; *.csv)};Dbq=c:\temp\;Extensions=asc,csv,tab,txt;Persist Security Info=False" />
  </connectionStrings>
...
```  
In this scenario C# code could look like
```
     [EnumSqlSelect("SELECT AddressTypeId, Name FROM Person.AddressType")]    
     public enum AddressTypeEnum
     {
     }
     
     [EnumSqlCnn("#CONFIG", @"Access")]
     [EnumSqlSelect("SELECT id, name, notes FROM T_Colors")]
     public enum AccessEnum
     {
     }

     [EnumSqlCnn("#CONFIG", @"Text")]
     [EnumSqlSelect(@"SELECT * FROM [data.csv]")]
     public enum OdbcEnum
     {
     }
```
Where AddressTypeEnum is using connection string with a default name=EnumComposer, and next enumerations are using connection strings with the names "Access" and "Text".
