# MySqli::Check_Connect

## Описание:
***

```csharp
bool Check_Connect ( void )
```

Возвращает состояние подключения к базе данных в [bool](https://msdn.microsoft.com/ru-ru/library/c8f5xwh7.aspx)-евом значении.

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
            Console.WriteLine("Подключение: " + Test.Check_Connect());
            Console.ReadLine();
        }
    }
}
```