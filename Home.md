# Welcome to the EnumComposer !

This is a console application that allows to update enums definitions in C# code by query a SQL Server tables. An enumeration can be associated with a SQL SELECT statement which will define it's options.

To reduces pollution of C# code with unnecessary definitions EnumComposer preserves commented options of the enumeration. Look-up tables could be large, and not all options are used in the code at the moment. Commented options will be honored by EnumComposer.
 
## Preparing C# code
With a custom attribute, enums can be marked up with a select statement, that allows fetch enumeration options values and names. SELECT should return two fields, - integer and a string, - that will be used to fill up enumeration body.
   

    [EnumSqlSelect("SELECT lkc__id, lkc_name FROM T_AwayType")]
    public enum AwayTypeEnum
    {
  
    }

Note, that SELECT statement can have WHERE clause that can be used to control scope.
You should also define simple EnumSqlSelect attribute elsewhere in your C# code. 
 

    [EnumSqlSelect("SELECT lkc__id, lkc_name FROM T_AwayType")]
    public enum AwayTypeEnum
    {
  
    }

    [System.AttributeUsage(AttributeTargets.Enum)]
    public class EnumSqlSelectAttribute : Attribute
    {
        private string _selectSQL;
        public EnumSqlSelectAttribute(string selectSQL)
        {
            _selectSQL = selectSQL;
        }
    }




## Calling EnumComposer from command line
Composer is called as a console application as shown below. 

EnumComposerConsole.exe -i Enums.cs -o Enums.cs -s SqlServerName -d SqlServerDatabase

Where arguments are input file path (-i Enums.cs), output file path (-o Enums.cs), name of the SQL Server (-s SqlServerName) and name of the SQL Server Database (-d SqlServerDatabase). Composer will connect to sql server using integrated security and will execute queries defined by EnumSqlSelect attributes. (Watch for SQL injection)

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

