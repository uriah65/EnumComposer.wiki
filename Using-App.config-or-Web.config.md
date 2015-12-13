Connection string to the data source can also be defined in the App.config or Web.config files located in the solution or project folders. 

By default, connection string name is the 'EnumComposer', but other names can be used too. Here is an example of configuration file with 3 connection strings.

```XML
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <connectionStrings>
    <add name="EnumComposer" providerName="System.Data.SqlClient" connectionString="server=(local);Initial Catalog=AdventureWorks2014;Integrated Security = true;" />
    <add name="Access" providerName="System.Data.OleDb" connectionString="Provider=Microsoft.ACE.OLEDB.12.0;Data Source=c:\temp\database.accdb;Persist Security Info=False" />
    <add name="Text" providerName="System.Data.Odbc" connectionString="Driver={Microsoft Text Driver (*.txt; *.csv)};Dbq=c:\temp\;Extensions=asc,csv,tab,txt;Persist Security Info=False" />
  </connectionStrings>
...
```  
And here, is the C# code referencing the above connections
```C#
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
The first enumeration AddressTypeEnum will be using default connection string with the name 'EnumComposer'.

The next two enumerations will be using connection strings with the names "Access" and "Text".
