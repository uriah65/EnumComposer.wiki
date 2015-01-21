# Welcome to the EnumComposer !

This is a small console application that allows to update enums definitions in C# code by query a SQL Server tables. Any enumeration can be associated with a SQL SELECT statement which defines it's options.

Interesting feature of the Composer are commented options in the enumeration. Such options are preserved between updates. That reduces pollution of C# code with unnecessary definitions. Some lookup tables in a production applications are large, and not options are used in the code. Such options will stay commented out. When developer require to use that option, removing comment will allow it to stay in future updates. New options inserted in the database will be added as commented. 
 

## Preparing C# code
With a custom attribute, enums can be marked up with a select statement, that allows fetch enumeration options values and names. SELECT should return two fields, - integer and a string, - that will be used to fill up enumeration body. Note, that SELECT statement can have WHERE clause that can be used to control scope.

    [EnumSqlSelect("SELECT lkc__id, lkc_name FROM T_MeetingType")]
    public enum MeetingTypeEnum
    {
// options would be filled in the first update 
    }



## Calling EnumComposer from command line
Composer is called as a console application as shown below. Application will connect to sql server using integrated security.

EnumComposerConsole.exe -i Enums.cs -o Enums.cs -s SqlServerName -d SqlServerDatabase


## #Modifications to C# file
As a result of Composer run enumeration options would be filled. When coming first time, options would be commented. 

    [EnumSqlSelect("SELECT lkc__id, lkc_name FROM T_MeetingType")]
    public enum MeetingTypeEnum
    {
        //PreHearing = 7,
        //Hearing = 8,
        //SD = 5,
    }

Next, required comments can be removed, and subsequent runs will preserve that choice.  

    [EnumSqlSelect("SELECT lkc__id, lkc_name FROM T_MeetingType")]
    public enum MeetingTypeEnum
    {
        PreHearing = 7,
        Hearing = 8,
        //SD = 5,
    }