# MySqli::Truncate

## Описание:
***

```csharp
bool Truncate ( string table )
```
Возвращает данные полученные из Базы данных в [Ассоциативном массиве](https://msdn.microsoft.com/ru-ru/library/xfhwa508%28v=vs.110%29.aspx).

## Список параметров
***

### table
> Название таблицы в Базе Данных

## Примеры:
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
            bool vals = Test.Truncate("test");
            if(vals) {
                Console.WriteLine("Все данные в таблице test успешно удаленны");
            } else {
                Console.WriteLine("При попытке удалить все данные в таблице test произошла поломка. Обратитесь в файл-лог за дополнительной информацией.");
            }
            Console.ReadLine();
        }
    }
}
```