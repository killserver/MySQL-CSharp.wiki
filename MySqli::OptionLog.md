# MySqli::OptionLog

## Описание:
***

```csharp
void OptionLog ( bool zpath )
```
Переключает систему логирования.

true - включение логирования

false - отключает логирование, **при этом:** в случаи ошибки в запросе - запрос не будет выполнен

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
            Test.OptionLog(false);
            Console.WriteLine("Логирование DB отключено");
            Console.ReadLine();
        }
    }
}
```