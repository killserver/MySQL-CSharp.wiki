# MySqli::Path_Logs

## Описание:
***

```csharp
void Path_Logs(string paths)
```
Изменяет путь к логам работы компонента

## Список параметров
***

### paths
> Переменная отвечающая за путь к каталогу файла-лога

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
            Test.Path_Logs("D:\\test");
        }
    }
}
```