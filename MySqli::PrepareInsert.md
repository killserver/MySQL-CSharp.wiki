# MySqli::PrepareInsert (+1 overload)

## Описание:
***

```csharp
void PrepareInsert ( string col, int val )
void PrepareInsert ( string col, string val )
```
Подготавливает добавление данных в Базу данных введённым значением.

## Список параметров
***

### col
> Поле данные которого будут добавленны в Базы Данных

### val

> <u>Согласно [перегрузке](https://msdn.microsoft.com/ru-ru/library/vstudio/ms229029%28v=vs.100%29.aspx) переменная может быть как **текстовой**, так и **числовой**.</u>

> Данная переменная указывает какими с данными будет добавленна запись в Базу Данных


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
            Test.PrepareInsert("test", 11);
            bool view = Test.Insert("test");
            if(view) {
                Console.WriteLine("Данные в Базе данных успешно добавленны");
            } else {
                Console.WriteLine("При добавлении данных в Базе Данных произошла поломка. За дополнительной информацией - обратитесь в файл-лог.");
            }
            Console.ReadLine();
        }
    }
}
```