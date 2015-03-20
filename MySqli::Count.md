# Count

## Описание:
***

```csharp
int Count ( [string table, [List<string> cols = null, List<string> where = null]] )
```

Возвращает количество записей из Базы данных

> <u>Согласно [перегрузке](https://msdn.microsoft.com/ru-ru/library/vstudio/ms229029%28v=vs.100%29.aspx) метод может и вовсе не содержать параметров. Тогда результатом - будет количество данных последней выборки</u>

## Список параметров
***

### table
> Название таблицы в Базе Данных
### cols
> **Не обязательно к заполнению**

> Переменная в которой хранятся подготовленные к <a href="index.php?page=prepare-select">выборке</a> поля

### where

> <font color="red"><b>Не обязательно к заполнению</b></font></span>

> Переменная в которой хранятся подготовленные <a href="index.php?page=prepare-where">условия</a> выбора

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
            List&lt;string&gt; cols = Test.ReturnSelect("test");
            List&lt;string&gt; wher = Test.ReturnWhere("test", 11);
            Console.WriteLine(Convert.ToInt32(Test.Count("test", cols, wher)));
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
            Test.PrepareSelect("test");
            Test.PrepareWhere("test", 11);
            Console.WriteLine(Convert.ToInt32(Test.Count("test", cols, wher)));
            Console.ReadLine();
        }
    }
}
```