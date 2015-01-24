Here is a C# console application that can be used to experience EnumComposer installed as Visual Studio extension. It is a console application that contains enumeration 'Weekdays' and well as definition of the required attributes. 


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

In this demo "FakeSqlServer", "FakeDb" are used to invoke build-in demo data source in the composer. You can immediately change values to the SQL Server of your choice, and populate enumeration with your own data.

Remove comments from some options and delete other options completely from the enumeration. Run composer again, as note, that removed options get restored, and you comments stays unchanged.

        [EnumSqlCnn("FakeSqlServer", "FakeDb")]
        [EnumSqlSelect("SELECT id, name FROM T_Weekdays")]
        public enum Weekdays
        {
		//Sunday=1,
		//Monday=2,
		Tuesday=3,
		Vacation=4,
         }
Of course, in the real application EnumSqlCnn and EnumSqlSelect attributes should be defined in a separate infrastructure classes. They need to be defined only once.

