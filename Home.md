# Welcome to the EnumComposer !

Enumeration Composer allows to generate and update enumeration definitions in C# files by query an external data, such as MS SQL Server, OleDb or ODBC sources. Enumerations are associated with SELECT statements to define enumeration values, names and descriptions.

To reduce pollution of the C# code with unnecessary definitions EnumComposer preserves commented enumeration values. Look-up tables could be large, and not all values can be used in the code at a moment. Commented options will be honored by EnumComposer in consecutive updates.

Composer can be executed as a [console application](https://github.com/uriah65/EnumComposerConsole) or can be installed as a [Visual Studio 2015 Extension](https://visualstudiogallery.msdn.microsoft.com/d73f4c8e-d1b6-4c76-a760-253e73315a47).
 
## Preparing C# code
Two 'empty' attributes has to be defined elsewhere in your C# code as follows:  
```    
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
```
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
```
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
EnumComposer can be installed as a Visual Studio 2015 extension. After installation EnumComposer command is shown in the Tools menu. Running this command will scan currently opened C# file and update enumerations according the the attributes.Visual Studio Output Window is used to log the progress and possible errors. 

Single file C# [demo application](https://github.com/uriah65/EnumComposer/wiki/Minimal-Demo) can be used as an immediate test and demo of the EnumComposer extension.


## Running EnumComposer as a console
Composer is called as below:




EnumComposerConsole.exe -i Enums.cs -o Enums.cs -s SqlServerName -d SqlServerDatabase




Where arguments are input file path (-i Enums.cs), output file path (-o Enums.cs), name of the SQL Server (-s SqlServerName) and name of the SQL Server Database (-d SqlServerDatabase). Composer will connect to sql server using integrated security and will execute queries defined by EnumSqlSelect attributes. (Watch for SQL injection)

##Modifications to C# file
As a result of Composer execution enumeration options would be auto filled. After the first run, options would be commented. 

    [EnumSqlSelect("SELECT lkc__id, lkc_name, lk_description FROM T_AwayType")]
    public enum AwayTypeEnum
    {
        //MediationFaceToFace = 2,
        //MediationPhone = 3,
        //Administrative = 4,
        //[Description("The best way to be away");
        //Vacation = 5,
        //WritingDay = 6,
        //Training = 22,
        //Seminar = 23,
        //NotAvailable = 24,
    }

Next, required comments can be removed, and subsequent composer executions will preserve that choice.  

    [EnumSqlSelect("SELECT lkc__id, lkc_name FROM T_AwayType")]
    public enum AwayTypeEnum
    {
        //MediationFaceToFace = 2,
        //MediationPhone = 3,
        //Administrative = 4,
        [Description("The best way to be away");
        Vacation = 5,
        //WritingDay = 6,
        //Training = 22,
        //Seminar = 23,
        //NotAvailable = 24,

    }