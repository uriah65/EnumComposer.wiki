EmunComposer can read data from any data sources that supports **OleDb**, **ODBC** or **SQL Server** connectivity, - MS Access, text file, MS Excel spreadsheet, legacy database. To achieve this use marker #OledDb, #ODBC or #SQL as the 1st parameter of the EnumSqlCnn attribute, and a full connection string as the 2nd parameter.
 
Using **OleDb** to read data from MS Access 2013 database
```C#
[EnumSqlCnn("#OleDb", @"Provider=Provider=Microsoft.ACE.OLEDB.12.0;Data Source=C:\Data\AccessTest.accdb;Persist Security Info=False")]
[EnumSqlSelect("SELECT ProductID, ProductName FROM products")]
public enum MyTableEnum
{
}
```

Example of **ODBC** connection to csv text file "C:\Temp\My.txt":
```C#
[EnumSqlCnn("#ODBC", @"Driver={Microsoft Text Driver (*.txt; *.csv)};Dbq=C:\Temp\";Extensions=asc,csv,tab,txt;Persist Security Info=False")]
[EnumSqlSelect("SELECT * FROM [MyText.txt]")]
public enum MyTextEnum
{
}

// MyText.txt
id, name, description
1, AliceBlue,  	#F0F8FF	 	Shades	Mix
2, AntiqueWhite,  	#FAEBD7	 	Shades	Mix
3, Aqua,  	#00FFFF	 	Shades	Mix
4, Aquamarine,  	#7FFFD4	 	Shades	Mix
5, Azure,  	#F0FFFF	 	Shades	Mix
```

Full connection string can be used to access **SQL Server**
```C#
[EnumSqlCnn("#SQL", "Server=MySqlServer;Database=MyDatabase;Trusted_Connection=True;")]
[EnumSqlSelect("SELECT id, name FROM T_MyTable")]
public enum MyTextEnum
{
}
```
or a shorter version, for integrated security
```C#
[EnumSqlCnn("MySqlServer", "MyDatabase")]
[EnumSqlSelect("SELECT id, name FROM T_MyTable")]
public enum MyTextEnum
{
}

```

If EnumComposer is used as console application same parameters can be specified as arguments, if EnumSqlCnn are not used in the code.

```
EnumComposerConsole.exe  -i code.cs -s ##OleDb -d "Provider=Microsoft.Jet.OLEDB.4.0;Data Source="C:\Data\Northwind.mdb;User Id=admin;Password=;"
```