## Minimal demo program

Here is a simple C# application that can be used to experience EnumComposer installed as Visual Studio extension. It is a console application that contains enumeration 'Weekdays' and definition of the required attributes. 


```
using System;
namespace ConsoleApplication1
{
    class Program
    {
        [EnumSqlCnn("FakeSqlServer", "FakeDb")]
        [EnumSqlSelect("SELECT id, name FROM T_Weekdays")]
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

        [EnumSqlCnn("FakeSqlServer", "FakeDb")]
        [EnumSqlSelect("SELECT id, name FROM T_Weekdays")]
        public enum Weekdays
        {
		//Sunday=1,
		//Monday=2,
		//Tuesday=3,
		//Vacation=4,
		//Wednesday=5,
		//Thursday=6,
		//Friday=7,
         }

Of course, in the real application EnumSqlCnn and EnumSqlSelect attributes should be defined in a separate infrastructure classes. Attributes need to be defined only once.

In this demo, a fake 'database' that build-in the composer is used. You can immediately change values of FakeSqlServer and FakeDb to the SQL server of your choice, and update enumeration with your data.