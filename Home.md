# Welcome to the EnumComposer !

Enumeration Composer allows to generate and update enumeration definitions in C# files by query an external data, such as MS SQL Server, OleDb or ODBC sources. Enumerations are associated with SELECT statements to define enumeration values, names and descriptions. Connections to the data source can be defined in [*.config file](https://github.com/uriah65/EnumComposer/wiki/Using-App.config-or-Web.config) or directly in C# code.

To reduce pollution of the C# code with unnecessary definitions EnumComposer preserves commented enumeration values. Look-up tables could be large, and not all values can be used in the code at a moment. Commented options will be honored by EnumComposer in consecutive updates.

Composer can be executed as a [console application](https://github.com/uriah65/EnumComposerConsole) or can be installed as a [Visual Studio 2015 Extension](https://visualstudiogallery.msdn.microsoft.com/d73f4c8e-d1b6-4c76-a760-253e73315a47).
 
## Preparing C# code
Two 'empty' attributes has to be defined elsewhere in your C# code as follows:  
```C#    
    [AttributeUsage(AttributeTargets.Enum)]
    public class EnumSqlCnnAttribute : Attribute
    {
        public EnumSqlCnnAttribute(string sqlServer, string sqlDatabase) {}
    }

    [System.AttributeUsage(AttributeTargets.Enum)]
    public class EnumSqlSelectAttribute : Attribute
    {
        public EnumSqlSelectAttribute(string selectSQL) {}
    }
```
Using attributes, enumerations in other source files can be decorated to define data source and source of the values in the enumeration lists. 
```C#
     [EnumSqlCnn("(local)", "AdventureWorks2014")]
     [EnumSqlSelect("SELECT AddressTypeId, Name FROM Person.AddressType")]    
     public enum AddressTypeEnum
     {
     }

     [EnumSqlSelect("SELECT ContactTypeID, Name FROM Person.ContactType")]
     public enum ContactTypeEnum
     {      
     }

     [EnumSqlSelect("SELECT ContactTypeID, Name, Name FROM Person.ContactType")]
     public enum ContactType2Enum
     {      
     }
```
EnumSqlCnn attribute need to be defined only once a file, for the first enumeration and implicitly apply for the consecutive ones.
SELECT statement has to return an integer and a string used to build enumeration values and names. If additional string is returned, it will define [Description()] attributes for enumeration values.


After execution of the EnumComposer the code above will look like this:
```C#
     [EnumSqlCnn("(local)", "AdventureWorks2014")]
     [EnumSqlSelect("SELECT AddressTypeId, Name FROM Person.AddressType")]    
     public enum AddressTypeEnum
     {
        Billing = 1,
        Home = 2,
        MainOffice = 3,
        Primary = 4,
        Shipping = 5,
        Archive = 6,
     }

     [EnumSqlSelect("SELECT ContactTypeID, Name FROM Person.ContactType")]
     public enum ContactTypeEnum
     {      
        AccountingManager = 1,
        AssistantSalesAgent = 2,
        AssistantSalesRepresentative = 3,
        CoordinatorForeignMarkets = 4,
        ....
     }

     [EnumSqlSelect("SELECT ContactTypeID, Name, Name FROM Person.ContactType")]
     public enum ContactType2Enum
     {   
        [Description("Accounting Manager")]
        AccountingManager = 1,
        [Description("Assistant Sales Agent")]
        AssistantSalesAgent = 2,
        [Description("Assistant Sales Representative")]
        AssistantSalesRepresentative = 3,
        [Description("Coordinator Foreign Markets")]
        CoordinatorForeignMarkets = 4,   
        ...
     }
``` 

Note, that SELECT statement may have WHERE clause that can be used to control values scope.

When using EnumComposer as console, the EnumSqlCnn is not required, and the data source can be provided in the command line. 


## Running EnumComposer from Visual Studio
EnumComposer can be installed as a Visual Studio 2015 extension. After installation EnumComposer command will be shown in the Tools menu. Running this command will scan currently opened C# file and update enumerations according the the attributes.Visual Studio Output Window is used to log the progress and possible errors. 

Single file C# [demo application](https://github.com/uriah65/EnumComposer/wiki/Minimal-Demo) can be used as an immediate test and a demo of the EnumComposer.


## Running EnumComposer as a console
EnumComposer can be executed outside Visual Studio as a Windows console application. Composer is called as below:

```
EnumComposerConsole.exe -i Enums.cs -o Enums.cs -s SqlServerName -d SqlServerDatabase

where
-i source C# file
-o output C# file
-s, -d arguments as in EnumSqlCnn attribute
```
To get detailed description of all arguments call
```
EnumComposerConsole.exe --help
```
You can download EnumComposerConsole.exe, as well as some immediately ready to run examples from [console application](https://github.com/uriah65/EnumComposerConsole).

##Commented Options
After the first EnumComposer execution generated values will be commented. 
```C#
     [EnumSqlCnn("(local)", "AdventureWorks2014")]
     [EnumSqlSelect("SELECT AddressTypeId, Name FROM Person.AddressType")]    
     public enum AddressTypeEnum
     {
        //Billing = 1,
        //Home = 2,
        //MainOffice = 3,
        //Primary = 4,
        //Shipping = 5,
        //Archive = 6,
     }
```
You can remove comments from all or some values, and subsequent EnumComposer updates will preserve your choice.  
```C#
     [EnumSqlCnn("(local)", "AdventureWorks2014")]
     [EnumSqlSelect("SELECT AddressTypeId, Name FROM Person.AddressType")]    
     public enum AddressTypeEnum
     {
        Billing = 1,
        //Home = 2,
        MainOffice = 3,
        //Primary = 4,
        //Shipping = 5,
        Archive = 6,
     }
```