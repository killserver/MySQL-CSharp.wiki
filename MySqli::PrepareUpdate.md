# MySqli::PrepareUpdate (+1 overload)

## Описание:
***
```csharp
void PrepareUpdate ( string col, int val )
void PrepareUpdate ( string col, string val )
```
Подготавливает обновление данных в Базы данных введённым значением.

## Список параметров
***

### col
> Поле данные которого будут обновленны в Базы Данных

### val
> <u>Согласно [перегрузке](https://msdn.microsoft.com/ru-ru/library/vstudio/ms229029%28v=vs.100%29.aspx) переменная может быть как **текстовой**, так и **числовой**.</u>

> Данная переменная указывает какими данными будет обновленно поле в Базы Данных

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
            Test.PrepareUpdate("test", 11);
            bool view = Test.Update("test");
            if(view) {
                Console.WriteLine("Данные в Базе данных успешно обновлены");
            } else {
                Console.WriteLine("При обновлении данных в Базе Данных произошла поломка. За дополнительной информацией - обратитесь в файл-лог.");
            }
            Console.ReadLine();
        }
    }
}
```