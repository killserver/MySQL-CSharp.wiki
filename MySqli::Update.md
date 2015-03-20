# MySqli::Update

## Описание:
***

```csharp
bool Update ( string table, [List<string> cols, List<string> where] )
```
Обновляет данные в Базе данных возвращая только результат выполнения true - если обновление произошло успешно и false - если что-то пошло не так.

## Список параметров
***

### table
> Название таблицы в Базе Данных

### cols
> **Не обязательно к заполнению**

> Переменная в которой хранятся подготовленные к [обновлению](./MySqli::PrepareUpdate) поля

### where
> **Не обязательно к заполнению**

> Переменная в которой хранятся подготовленные [условия](./MySqli::PrepareWhere) обновления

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
            Test.PrepareUpdate("test", 11);
            List<string> cols = Test.ReturnUpdate("test");
            List<string> wher = Test.ReturnWhere("test", 11);
            bool view = Test.Update("test", cols, wher);
            if(view) {
                Console.WriteLine("Данные в Базе данных успешно добавленны");
            } else {
                Console.WriteLine("При обновлении данных в Базе Данных произошла поломка. За дополнительной информацией - обратитесь в файл-лог.");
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
            Test.PrepareUpdate("test", 11);
            Test.PrepareUpdate("tests", "test");
            List<string> wher = Test.ReturnWhere("test", 11);
            bool view = Test.Update("test");
            if(view) {
                Console.WriteLine("Данные в Базе данных успешно добавленны");
            } else {
                Console.WriteLine("При обновлении данных в Базе Данных произошла поломка. За дополнительной информацией - обратитесь в файл-лог.");
            }
            Console.ReadLine();
        }
    }
}
```