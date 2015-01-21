# Welcome to the EnumComposer !

This is a small console application that allows to update enum definitions in C# code by query SQL server database.

## Preparing C# code
Using a simple custom attribute, enums can be marked up with a select statement which fetch enumeration options values and names.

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