# MySqli::Update_If_Exists

## Описание:
***

```csharp
bool Update_If_Exists ( string table, [Dictionary<string, List<string>> cols = null, List<string> update] )
```
Добавляет данные в Базу данных возвращая только результат выполнения true - если обновление произошло успешно и false - если что-то пошло не так.

Главным отличием от [Update](./MySqli::Update) и [Insert](./MySqli::Insert) является то, что если запись в Базе Данных уже будет существовать, то вместо ошибки - будет выполнено обновление данных в уже существующей записи.

**<u>Примечание</u>**

Поле должно иметь ключ уникальности. За дополнительной информацией обращаемся к [документации по-ключам уникальности](http://dev.mysql.com/doc/refman/5.1/en/constraint-primary-key.html).

## Список параметров
***

### table
> Название таблицы в Базе Данных

### cols
> **Не обязательно к заполнению**

> Переменная <a href="https://msdn.microsoft.com/ru-ru/library/xfhwa508%28v=vs.110%29.aspx" target="_blank">ассоциативного массива</a> в которой хранятся подготовленные к <a href="index.php?page=prepare-insert">добавлению</a> данные

### where
> **Не обязательно к заполнению**

> Переменная в которой хранятся подготовленные к [обновлению](./MySqli::PrepareUpdate) данные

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
            Test.PrepareInsert("test", 11);
            Dictionary<string, List<string>> cols = Test.PrepareInsert("test");
            List<string> wher = Test.ReturnUpdate("test", 11);
            bool view = Test.Update_If_Exists("test", cols, wher);
            if(view) {
                Console.WriteLine("Данные в Базе данных успешно добавлены");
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
                Console.WriteLine("Данные в Базе данных успешно добавлены");
            } else {
                Console.WriteLine("При обновлении данных в Базе Данных произошла поломка. За дополнительной информацией - обратитесь в файл-лог.");
            }
            Console.ReadLine();
        }
    }
}
```