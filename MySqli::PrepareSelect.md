# MySqli::PrepareSelect

## Описание:
***

```csharp
void PrepareSelect ( string col, [ bool off = false,] [string ass = null] )
```
Подготавливает выбор из Базы данных указанного поля.

## Список параметров
***

### col
> Поле из которого будут выбранны данные из Базы Данных

### off
> **!!!Не меняйте этот параметр, если не знаете, что делаете!!!**

> Отключение экранирования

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
            Test.PrepareSelect("test");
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