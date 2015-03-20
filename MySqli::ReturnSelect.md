# MySqli::ReturnSelect

## Описание:
***

```csharp
List<string> ReturnSelect ( string col, [ bool off = false ], [ string ass = null ] )
```
Возвращает подготовленный к выбору из Базы данных [список](https://msdn.microsoft.com/ru-ru/library/6sh2ey19(v=vs.110).aspx) необходимых полей.

## Список параметров
***

### col
> Поле из которого будут выбранны данные из Базы Данных

### off
> **!!!Не меняйте этот параметр, если не знаете, что делаете!!!**

> Отключение экранирования</span>

### ass
> **!!!Не меняйте этот параметр, если не знаете, что делаете!!!**

> Переменная в которую записывается значение "известен так-же"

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
            List&lt;string&gt; = Test.ReturnSelect("test");
            Console.WriteLine(String.Join("\n", tests.ToArray()));
            Console.ReadLine();
        }
    }
}
```