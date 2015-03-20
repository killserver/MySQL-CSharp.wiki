# MySqli::Version

## Описание:
***

```csharp
string Version ( void )
```
Возвращает версию Базы данных с которой установлено соединение.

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
            Console.WriteLine("Версия Базы данных: " + Test.Version());
            Console.ReadLine();
        }
    }
}
```