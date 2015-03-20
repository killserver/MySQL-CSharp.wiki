# MySqli::Insert

## Описание:
***

```csharp
bool Insert ( string table, Dictionary<string, List<string>> cols = null )
```
Возвращает количество записей из Базы данных

## Список параметров
***

### table
> Название таблицы в Базе Данных

### cols
> **Не обязательно к заполнению**

> Переменная в которой хранятся подготовленные к [добавлению](./MySqli::PrepareInsert) данные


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
            Dictionary<string, List<string>> cols = Test.ReturnInsert("test");
            bool vals = Test.Insert("test", cols);
            if(vals) {
                Console.WriteLine("Данные в таблицу test успешно добавленны");
            } else {
                Console.WriteLine("При попытке добавить данные в таблицу test произошла поломка. Обратитесь в файл-лог за дополнительной информацией.");
            }
            Console.ReadLine();
        }
    }
}
```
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
            Test.PrepareInsert("test");
            bool vals = Test.Insert("test");
            if(vals) {
                Console.WriteLine("Данные в таблицу test успешно добавленны");
            } else {
                Console.WriteLine("При попытке добавить данные в таблицу test произошла поломка. Обратитесь в файл-лог за дополнительной информацией.");
            }
            Console.ReadLine();
        }
    }
}
```