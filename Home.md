# Welcome to the EnumComposer !

Enumeration Composer allows to generate and update enumeration definitions in C# source files by query external data, from MS SQL Server, OLEDB or ODBC data sources. Enumerations are associated with SELECT statements which define enumeration values, names and value descriptions.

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
Then, enumerations in any other source file can be decorated to define data source and source of the values in the enumeration list. 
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
Note, that the EnumSqlCnn attribute need to be defined only for the first enumeration and implicitly apply for the consecutive ones.
SELECT statement returns an integer and a string used to build enumeration values and names. If additional string is returned, it will define  [Description()] attributes for enumeration values.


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

When using EnumComposer as console, the name of the SQL server and the name of the database can be provided in the command line. Alternately, another simple attribute can be used to provide this information. 





## Running EnumComposer as a console
Composer is called as below:




EnumComposerConsole.exe -i Enums.cs -o Enums.cs -s SqlServerName -d SqlServerDatabase




Where arguments are input file path (-i Enums.cs), output file path (-o Enums.cs), name of the SQL Server (-s SqlServerName) and name of the SQL Server Database (-d SqlServerDatabase). Composer will connect to sql server using integrated security and will execute queries defined by EnumSqlSelect attributes. (Watch for SQL injection)

## Running EnumComposer from Visual Studio
EnumComposer can be installed as a Visual Studio extension. After installation EnumComposer command will be shown in the Tools menu. This command will scan currently opened C# file and update attributed enumerations. Output debug window will be used to log the progress. A simple [demo application](https://github.com/uriah65/EnumComposer/wiki/Minimal-Demo) can be use as an immediate test.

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