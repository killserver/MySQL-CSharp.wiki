# MySqli::ReturnInsert (+1 overload)

## Описание:
***

```csharp
Dictionary<string, List<string>> ReturnInsert ( string col, int val )
Dictionary<string, List<string>> ReturnInsert ( string col, string val )
```
Возвращает подготовленный к добавлению в Базу данных [ассоциативный массив](https://msdn.microsoft.com/ru-ru/library/xfhwa508%28v=vs.110%29.aspx) необходимых данных.

## Список параметров
***

### col
> Поле, которому будет добавлены данные в Базе Данных

### val

> <u>Согласно [перегрузке](https://msdn.microsoft.com/ru-ru/library/vstudio/ms229029%28v=vs.100%29.aspx) переменная может быть как **текстовой**, так и **числовой**.</u>

> Данная переменная указывает какими данными будет заполнено соответствующее поле в Базе Данных

## Пример:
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
            Dictionary<string, Lis<string>> tests = Test.ReturnInsert("test", "tests");
            Console.WriteLine(String.Join("\n", tests["keys"].ToArray()));
            Console.ReadLine();
        }
    }
}
```