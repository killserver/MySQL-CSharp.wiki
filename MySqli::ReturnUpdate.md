# MySqli::ReturnUpdate (+1 overload)

## Описание:
***

```csharp
List<string> ReturnUpdate ( string col, int val )
List<string> ReturnUpdate ( string col, string val )
```
Возвращает подготовленный к выбору из Базы данных [список](https://msdn.microsoft.com/ru-ru/library/6sh2ey19(v=vs.110).aspx) необходимых условий выбора.

## Список параметров
***

### col
> Поле, которое будет обновлено Базы Данных

### val
> <u>Согласно [перегрузке](https://msdn.microsoft.com/ru-ru/library/vstudio/ms229029%28v=vs.100%29.aspx) переменная может быть как **текстовой**, так и **числовой**.</u>

> Данная переменная указывает какими данными будет обновленны данные в Базе Данных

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
            List<string> = Test.ReturnUpdate("test");
            Console.WriteLine(String.Join("\n", tests.ToArray()));
            Console.ReadLine();
        }
    }
}
```