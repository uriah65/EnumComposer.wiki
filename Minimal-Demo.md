Here is a single file C# console application that can be used to demo EnumComposer. Using Visual Studio 2015, create a new Windows Console Application and replace all content of the Program.cs with the following: 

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
Then, from the Visual Studio Tools menu, execute RunEnumComposer command. Weekdays enumeration in your file should be updated as shown:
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
Values are populated from the database "FakeSqlServer"/"FakeDb" build in the EnumComposer for demo purposes.  

Now, remove comments from some values and delete other values completely. Re-run RunEnumComposer command and observe that deleted values has been restored but commented values remain unchanged.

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
Next, change demo values "FakeSqlServer", "FakeDb" to you local data source and populate enumeration with your own data.

[EnumSqlSelect()] attribute, should be used for each enumeration you would like to update. However [EnumSqlCnn()] need to be defined only for the first enumeration in a file.

Of course, in the real application EnumSqlCnn and EnumSqlSelect attributes can be defined in a separate infrastructure class. They need to be defined only once per solution.

