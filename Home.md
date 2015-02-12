# Welcome to the EnumComposer !

Enumeration Composer allows to update enums definitions in C# code files by query a SQL Server tables. An enumeration can be associated with a SQL SELECT statement which will define enumeration options and option descriptions.

To reduce pollution of the C# code with unnecessary definitions EnumComposer preserves commented enumeration options. Look-up tables could be large, and not all options are used in the code at the moment. Commented options will be honored by EnumComposer in consecutive updates.

Composer can be executes as a [console application](https://github.com/uriah65/EnumComposerConsole) or can be installed as a [Visual Studio 2015 Extension](https://visualstudiogallery.msdn.microsoft.com/d73f4c8e-d1b6-4c76-a760-253e73315a47).
 
## Preparing C# code
Two 'empty' attributes has to be defined elsewhere in your C# code.  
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
Then, enumerations in any other code files can be decorated to specify the data source and source of the constants in the enumeration list. EnumSqlCnn attribute can be defined only for the first enumeration in the file, and not need to be repeated for the following enumerations.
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

SELECT statement is used to fetch enumeration values and names. It should return an integer and a string or an integer and two strings. The 2nd string will be used to populate [Description()] for the enumeration value.
   

    [EnumSqlSelect("SELECT lkc__id, lkc_name, lkc_description FROM T_AwayType")]
    public enum AwayTypeEnum
    {
  
    }

Note, that SELECT statement may have WHERE clause that can be used to control values scope.

When using EnumComposer as console, the name of the SQL server and the name of the database can be provided in the command line. Alternately, another simple attribute can be used to provide this information. 


    [AttributeUsage(AttributeTargets.Enum)]
    public class EnumSqlCnnAttribute : Attribute
    {
        public EnumSqlCnnAttribute(string sqlServer, string sqlDatabase)
        {
        }
    }

    [EnumSqlCnn("SqlServer", "SqlDatabase")]
    [EnumSqlSelect("SELECT lkc__id, lkc_name FROM T_AwayType")]
    public enum AwayTypeEnum
    {
  
    }


Only the first enumeration need to have EmunSqlCnn attribute. Connection information will apply to all following enumerations until attribute will be redefined. When EnumComposer is used as Visual Studio Package, EnumSqlCnn attribute must be used on the first enumeration.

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