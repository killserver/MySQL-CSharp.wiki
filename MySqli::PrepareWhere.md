# MySqli::PrepareWhere (+1 overload)

## Описание:
***

```csharp
void PrepareWhere ( string col, int val )
void PrepareWhere ( string col, string val )
```
Подготавливает условие отбора данных в Базы данных согласно введённым значениям.

## Список параметров
***

### col
> Поле, согласно которому будет идти сравнение Базы Данных

### val

> <u>Согласно [перегрузке](https://msdn.microsoft.com/ru-ru/library/vstudio/ms229029%28v=vs.100%29.aspx) переменная может быть как **текстовой**, так и **числовой**.</u>

> Данная переменная указывает с какими данными будет происходить сравнение в Базы Данных

> **Примечание**  Если необходимо выполнить "неточное" сравнение, например, произвести поиск значения: Используется знаки процента(%)

## Не точный поиск
***

> Если искомая фраза в начале строки:

```csharp
    Test.PrepareWhere("test", "искомая_строка%");
```
> Если искомая фраза в конце строки:

```csharp
    Test.PrepareWhere("test", "%искомая_строка");
```
> Если искомая фраза где-то в строке:

```csharp
    Test.PrepareWhere("test", "%искомая_строка%");
```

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