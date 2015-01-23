# Visual Studio Extension 

## Minimal test program

Here is a simple C# application that can be used to demo EnumComposer. It contains enumeration 'Weekdays' and definition of required attributes. 


***



{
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
}


After executing EnumComposer, the enumeration should be updated as shown:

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

Of course, in the real application attributes definition should be defined in some separate infrastructure classes. A fake database, build in the composer is used in this example. You can change   [EnumSqlCnn("FakeSqlServer", "FakeDb")] to a your SQL server to your own data.




....


