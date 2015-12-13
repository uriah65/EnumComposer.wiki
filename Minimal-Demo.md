Here is a one-file console application that can be used to demo EnumComposer. It contains empty enumeration 'Weekends' which linked to the 'demo-database' build-in in the Enumeration Composer.  

```C#
using System;
namespace ConsoleApplication1
{
    class Program
    {
        [EnumSqlCnn("FakeSqlServer", "FakeDb")]
        [EnumSqlSelect("SELECT id, name, description FROM T_Weekdays")]
        public enum Weekdays
        {
        }

        static void Main(string[] args)
        {

        }

        [AttributeUsage(AttributeTargets.Enum)]
        public class EnumSqlCnnAttribute : Attribute
        {
            public EnumSqlCnnAttribute(string sqlServer, string sqlDatabase) { }
        }

        [System.AttributeUsage(AttributeTargets.Enum)]
        public class EnumSqlSelectAttribute : Attribute
        {
            public EnumSqlSelectAttribute(string selectSQL) { }
        }

    }
}
```
1). Using Visual Studio 2015, create a new Windows Console Application and replace Program.cs file with the code above. Install 'Enum Composer' Visual Studio extension.

2). From the Visual Studio Tools menu, execute 'Run EnumComposer' command. Enumeration will be updated as shown:
```C#
        [EnumSqlCnn("FakeSqlServer", "FakeDb")]
        [EnumSqlSelect("SELECT id, name, description FROM T_Weekdays")]
        public enum Weekdays
        {
         //[Description("Old English Sunnandæg ...")]
         //Sunday = 1,
         //[Description("Old English Mōnandæg ...")]
         //Monday = 2,
         //[Description("Old English Tīwesdæg ..")]
         //Tuesday = 3,
         //[Description("Old English Wōdnesdæg ...")]
         //Wednesday = 4,
         //[Description("Old English Þūnresdæg ...")]
         //Thursday = 5,
         //[Description("Old English Frīgedæg ..")]
         //Friday = 6,
         //[Description("The only day of the week ..")]
         //Saturday = 7,
         }
```
3). Remove comments from some values and delete other values completely. Execute RunEnumComposer command again. Deleted values would be restored and commented values remained unchanged.

```C#
        [EnumSqlCnn("FakeSqlServer", "FakeDb")]
        [EnumSqlSelect("SELECT id, name, description FROM T_Weekdays")]
        public enum Weekdays
        {
         //[Description("Old English Sunnandæg ...")]
         //Sunday = 1,
         //[Description("Old English Mōnandæg ...")]
         //Monday = 2,
         //[Description("Old English Tīwesdæg ..")]
         //Tuesday = 3,
         [Description("Old English Wōdnesdæg ...")]
         Wednesday = 4,
         //[Description("Old English Þūnresdæg ...")]
         //Thursday = 5,
         [Description("Old English Frīgedæg ..")]
         Friday = 6,
         [Description("The only day of the week ..")]
         Saturday = 7,
         }
```
4). Replace demo values "FakeSqlServer"/"FakeDb" to you local data source and modify SELECT statement to some data table. Execute RunEnumComposer and populate enumeration with your own data.

5). Create connection string to your local data source in the App.config (Web.config) file with the name 'EnumComposer'. Delete [EnumSqlCnn()] attribute, and run EnumComposer.

P.S.
In the real application EnumSqlCnn and EnumSqlSelect attributes can be defined in a separate C# classes. They need to be defined once in the solution.

