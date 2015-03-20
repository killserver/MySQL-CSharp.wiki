# MySqli::Delete

## Описание:
***

```csharp
bool Delete ( string table, List<string> where = null] )
```
Удаляет данные в Базе данных по указанному критерию>

## Список параметров
***

### table
> Название таблицы в Базе Данных

### where

> **Не обязательно к заполнению**

> Переменная в которой хранятся подготовленные [условия](../MySqli::PrepareWhere) выбора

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
            List&lt;string&gt; wher = Test.ReturnWhere("test", 11);
            bool vals = Test.Delete("test", wher);
            if(vals) {
                Console.WriteLine("Выбранные данные в таблице test успешно удаленны");
            } else {
                Console.WriteLine("При попытке удалить выбранные данные в таблице test произошла поломка. Обратитесь в файл-лог за дополнительной информацией.");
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
            Test.PrepareWhere("test", 11);
            bool vals = Test.Delete("test");
            if(vals) {
                Console.WriteLine("Выбранные данные в таблице test успешно удаленны");
            } else {
                Console.WriteLine("При попытке удалить выбранные данные в таблице test произошла поломка. Обратитесь в файл-лог за дополнительной информацией.");
            }
            Console.ReadLine();
        }
    }
}
```