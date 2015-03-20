# MySqli::Unixtime

## Описание:
***

```csharp
int Unixtime ( void )
```
Возвращает количество секунд, прошедших с начала Эпохи Unix (The Unix Epoch, 1 января 1970 00:00:00 GMT) до текущего времени.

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
            Console.WriteLine(Test.Unixtime());
            Console.ReadLine();
        }
    }
}
```