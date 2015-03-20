# MySqli::Filename_Logs

## Описание:
***

```csharp
void Filename_Logs(string file)
```

Изменяет имя и расширение файла-лога работы компонента

## Список параметров
***

### file
> Переменная отвечающая за имя и тип файла-лога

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
			Test.Filename_Logs("logs.mysql.log");
        }
    }
}
```