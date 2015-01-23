# Welcome to the EnumComposer !

Enumeration Composer allows to update enums definitions in C# code files by query a SQL Server tables. An enumeration can be associated with a SQL SELECT statement which will define enumeration options.

To reduce pollution of the C# code with unnecessary definitions EnumComposer preserves commented enumeration options. Look-up tables could be large, and not all options are used in the code at the moment. Commented options will be honored by EnumComposer in consecutive updates.

Composer can be executes as a console application or can be installed as a Visual Studio Extension and run from the Tools menu, - executables can be downloaded from EnumComposerConsole and EnumComposerVSP repositories.
 
## Preparing C# code
You have to define simple 'empty' EnumSqlSelect attribute elsewhere in your C# code. 
 

    
    [System.AttributeUsage(AttributeTargets.Enum)]
    public class EnumSqlSelectAttribute : Attribute
    {
        public EnumSqlSelectAttribute(string selectSQL)
        {
        }
    }





Using this attribute, enums can be marked up with a SELECT statement, that will fetch enumeration values and names. SELECT should return two fields, - integer and a string.
   

    [EnumSqlSelect("SELECT lkc__id, lkc_name FROM T_AwayType")]
    public enum AwayTypeEnum
    {
  
    }

Note, that SELECT statement may have WHERE clause that can be used to control values scope.

When using EnumComposer as console, the name of the SQL server and the name of the database can be provided in the command line. Alternately, another simple attribute can be used to provide this information. Only the first enumeration need to have EmunSqlCnn attribute, so the connection information will apply to all following enumerations until that attribute will be redefined.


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


When EnumComposer is used as Visual Studio Package, EnumSqlCnn attribute must be used on the first enumeration.

## Running EnumComposer as a console
Composer is called as below:




EnumComposerConsole.exe -i Enums.cs -o Enums.cs -s SqlServerName -d SqlServerDatabase




Where arguments are input file path (-i Enums.cs), output file path (-o Enums.cs), name of the SQL Server (-s SqlServerName) and name of the SQL Server Database (-d SqlServerDatabase). Composer will connect to sql server using integrated security and will execute queries defined by EnumSqlSelect attributes. (Watch for SQL injection)

## Running EnumComposer from Visual Studio
After installing EnumComposerVSP.vsix package EnumComposer command will be shown in the Tools menu. When selected, EmunComposer command will scan currently opened C# file and update attributed enumerations. Output debug window will be used to log progress.

Installation package can be found here [https://github.com/uriah65/EumComposerVSP](https://github.com/uriah65/EumComposerVSP). To install click on EnumComposerVSP.vsix file, to uninstall use Visual Studio's "Tools\Extensions and Updates..." menu. 

##Modifications to C# file
As a result of Composer execution enumeration options would be auto filled. After the first run, options would be commented. 

    [EnumSqlSelect("SELECT lkc__id, lkc_name FROM T_AwayType")]
    public enum AwayTypeEnum
    {
        //MediationFaceToFace = 2,
        //MediationPhone = 3,
        //Administrative = 4,
        //Vacation = 5,
        //WritingDay = 6,
        //Training = 22,
        //Seminar = 23,
        //NotAvailable = 24,
        //SickDays = 39,
        //Holiday = 42,
        //ExternalEvent = 43,
        //OldHoliday = 41,
        //ReligiousHoliday = 46
    }

Next, required comments can be removed, and subsequent composer executions will preserve that choice.  

    [EnumSqlSelect("SELECT lkc__id, lkc_name FROM T_AwayType")]
    public enum AwayTypeEnum
    {
        //MediationFaceToFace = 2,
        //MediationPhone = 3,
        //Administrative = 4,
        Vacation = 5,
        //WritingDay = 6,
        //Training = 22,
        //Seminar = 23,
        //NotAvailable = 24,
        //SickDays = 39,
        Holiday = 42,
        //ExternalEvent = 43,
        //OldHoliday = 41,
        //ReligiousHoliday = 46
    }

