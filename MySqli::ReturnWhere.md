# MySqli::ReturnWhere (+1 overload)

## Описание:
***

```csharp
List<string> ReturnWhere ( string col, int val )
List<string> ReturnWhere ( string col, string val )
```
Возвращает подготовленный к выбору из Базы данных <a href="https://msdn.microsoft.com/ru-ru/library/6sh2ey19(v=vs.110).aspx" target="_blank">список</a> необходимых условий выбора.

## Список параметров
***

### col
> Поле, согласно которому будет идти сравнение Базы Данных

### val
> <u>Согласно [перегрузке](https://msdn.microsoft.com/ru-ru/library/vstudio/ms229029%28v=vs.100%29.aspx) переменная может быть как **текстовой**, так и **числовой**.</u>

> Данная переменная указывает с какими данными будет происходить сравнение в Базе Данных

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
            List<string> = Test.ReturnWhere("test");
            Console.WriteLine(String.Join("\n", tests.ToArray()));
            Console.ReadLine();
        }
    }
}
```