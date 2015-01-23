Visual Studio Package

Installation / Removal

Minimal test program

Minimal

`{`
`using System;`
`namespace ConsoleApplication1`
`{`
    `class Program`
    `{`
        `[EnumSqlCnn("FakeSqlServer", "FakeDb")]`
        `[EnumSqlSelect("SELECT id, name FROM T_Weekdays")]`
        `public enum Weekdays`
        `{`
        `}`
        `static void Main(string[] args)`
        `{`

        `}`

        `[AttributeUsage(AttributeTargets.Enum)]`
        `public class EnumSqlCnnAttribute : Attribute`
        `{`
            `public EnumSqlCnnAttribute(string sqlServer, string sqlDatabase) { }`
        `}`

        `[System.AttributeUsage(AttributeTargets.Enum)]`
        `public class EnumSqlSelectAttribute : Attribute`
        `{`
            `public EnumSqlSelectAttribute(string selectSQL) { }`
        `}`

    `}`
`}`
`}`





....


