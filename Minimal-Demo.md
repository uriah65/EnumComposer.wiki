Here is a C# console application that can be used to experience EnumComposer installed as Visual Studio extension. It is a console application that contains enumeration 'Weekdays' and well as definition of the required attributes. 


```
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

After executing command from Tools\RunEnumComposer menu, the enumeration should be updated with the names of the week days as shown:

```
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
Remove comments from some options and delete other options completely. Run EmunComposer again, - deleted options should be restored, and comments remain unchanged.

```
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
In this demo "FakeSqlServer", "FakeDb" are used to invoke build-in demo data source in the composer. You can immediately change values to the SQL Server of your choice, and populate enumeration with your own data.

Of course, in the real application EnumSqlCnn and EnumSqlSelect attributes should be defined in a separate infrastructure classes. They need to be defined only once.

[EnumSqlSelect()] attribute, should be used for each enumeration you would like to update. However [EnumSqlCnn()] need to be defined only for the first enumeration.
