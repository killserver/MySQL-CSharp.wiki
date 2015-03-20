# MySqli::PrepareOrders

## Описание:
***

```csharp
void PrepareOrders ( string order_by, Orders order_sort )
```
Подготавливает сортировку данных в Базе данных по-определённому значению.

> **!!!ВНИМАНИЕ!!!** Сортировка работает только для выбора данных из базы данных и применяется только при подготовке выборки данных и внешне вмешаться не получится!


## Список параметров
***

### order_by
> Поле по-которому будет отсортированны данные в Базе Данных

### MySqli.Orders
> MySqli.Orders.ORDER_ASC - Сортировка от меньшего к большему

> MySqli.Orders.ORDER_DESC - Сортировка от большего к меньшему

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
            Test.PrepareOrders("uid", MySqli.Orders.ORDER_DESC);
            Dictionary<int, Dictionary<string, string>> vals = Test.Select("test");
            for(int i=0;i<vals.Count;i++) {
                 foreach(KeyValuePair<string, string> data in vals[i]) {
                     Console.WriteLine(data.Key + " = " + data.Value);
                 }
            }
            Console.ReadLine();
        }
    }
}
```