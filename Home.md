# Welcome to the EnumComposer !

This is a small console application that allows to update enum definitions in C# code by query a SQL Server table. Developer can specify and associate an SQL Query with an enumeration.

Commented options in the enumeration are preserved. If developer commented an option if will left commented by Composer. New options from the database will be added as commented. That reduces pollution of C# code with unnecessary options. 
 

## Preparing C# code
With a custom attribute, enums can be marked up with a select statement, that allows fetch enumeration options values and names. SELECT should return two fields, - integer and a string, - that will be used to fill up enumeration body. Note, that SELECT statement can have WHERE clause that can be used to control scope.

    [EnumSqlSelect("SELECT lkc__id, lkc_name FROM T_MeetingType")]
    public enum MeetingTypeEnum
    {
        PreHearing = 7,
        Hearing = 8,
        SD = 5,
    }

By calling EnumComposer from command line

EnumComposerConsole.exe -i Enums.cs -o Enums.cs -s SqlServerName -d SqlServerDatabase

enumeration definitions can be updated.