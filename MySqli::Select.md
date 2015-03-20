# MySqli::Select

## Описание:
***

```csharp
Dictionary<int, Dictionary<string, string>> Select ( string table, [List<string> cols, List<string> where] )
```
Возвращает данные полученные из Базы данных в [Ассоциативном массиве](https://msdn.microsoft.com/ru-ru/library/xfhwa508%28v=vs.110%29.aspx).

## Список параметров
***

### table
> Название таблицы в Базе Данных

### cols
> **Не обязательно к заполнению**

> Переменная в которой хранятся подготовленные к <a href="index.php?page=prepare-select">выборке</a> поля</span>

### where
> **Не обязательно к заполнению**

> Переменная в которой хранятся подготовленные [условия](./MySqli::PrepareWhere) выбора

## Примеры:
***

```csharp
using KilleR.MySqli;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            MySqli Test = new MySqli("127.0.0.1", "root", "", "mysql");
            List<string> cols = Test.ReturnSelect("test");
            List<string> wher = Test.ReturnWhere("test", 11);
            Dictionary<int, Dictionary<string, string>> vals = Test.Select("test", cols, wher);
            foreach (KeyValuePair<int, Dictionary<string, string>> datas in vals) {
                foreach (KeyValuePair<string, string> data in datas.Value) {
                    Console.WriteLine(data.Key + " = " + data.Value);
                }
            }
            Console.ReadLine();
        }
    }
}
```
***

```csharp
using KilleR.MySqli;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            MySqli Test = new MySqli("127.0.0.1", "root", "", "mysql");
            Test.PrepareSelect("test");
            Test.PrepareWhere("test", 11);
            Dictionary<int, Dictionary<string, string>> vals = Test.Select("test");
            foreach (KeyValuePair<int, Dictionary<string, string>> datas in vals) {
                foreach (KeyValuePair<string, string> data in datas.Value) {
                    Console.WriteLine(data.Key + " = " + data.Value);
                }
            }
            Console.ReadLine();
        }
    }
}
```