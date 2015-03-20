# MySqli::PrepareGroup

## Описание:
***

```csharp
void PrepareGroup ( string groups )
```
Подготавливает группировку данных в Базе данных по-определённому значению.

> **ВНИМАНИЕ!!!** Группировка работает только для выбора данных из базы данных и применяется только при подготовке выборки данных и внешне вмешаться не получится!


## Список параметров
***

### groups

> Поле по-которому будет произведена группировка данных в Базе Данных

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
            Test.PrepareSelect("test");
            Test.PrepareGroup("uid");
            Dictionary<int, Dictionary<string, string>> vals = Test.Select("test");
            for(int i=0;i&lt;vals.Count;i++) {
                 foreach(KeyValuePair<string, string> data in vals[i]) {
                     Console.WriteLine(data.Key + " = " + data.Value);
                 }
            }
            Console.ReadLine();
        }
    }
}
```