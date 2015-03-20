# MySqli Constructor

## Описание:
***

```csharp
MySqli(string serverdb, string userdb, string passdb, string selectdbs)
```
Создаёт объект работы с базой данных

## Список параметров
***

### serverdb
> Переменная отвечающая за адрес сервера Базы Данных

### userdb
> Переменная отвечающая за имя пользователя сервера Базы Данных

### passdb
> Переменная отвечающая за пароль к серверу Базы Данных

### selectdbs
> Переменная отвечающая за имя базы данных внутри сервера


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
            Console.WriteLine(Test.Version());
            Console.ReadLine();
        }
    }
}
```