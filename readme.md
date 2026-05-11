Экзамен МДК 01.04
Студент: Звягинцев Антон
Вариант: 3

## Задание
Монетки на сдачу Пользователь вводит сумму в копейках (целое число, например, 123). Вывести, сколько это рублей и сколько копеек. Использовать операторы / и %.
## Решение
```
using System;

class Program
{
    static void Main()
    {
        Console.OutputEncoding = System.Text.Encoding.UTF8;

        Console.WriteLine("===== КОНВЕРТЕР КОПЕЕК =====");
        Console.WriteLine("Перевод копеек в рубли и копейки\n");

        // Ввод суммы в копейках
        Console.Write("Введите сумму в копейках (целое число): ");

        int totalKopecks;

        // Проверка корректности ввода
        while (!int.TryParse(Console.ReadLine(), out totalKopecks) || totalKopecks < 0)
        {
            if (totalKopecks < 0)
                Console.Write("Сумма не может быть отрицательной! Введите ещё раз: ");
            else
                Console.Write("Ошибка! Введите целое число: ");
        }

        // Вычисление рублей и копеек
        int rubles = totalKopecks / 100;    // целая часть от деления на 100
        int kopecks = totalKopecks % 100;    // остаток от деления на 100

        // Вывод результата
        Console.WriteLine("\n====================");
        Console.WriteLine("   РЕЗУЛЬТАТ");
        Console.WriteLine("====================");
        Console.WriteLine($"Введено: {totalKopecks} коп.");
        Console.WriteLine($"Это: {rubles} руб. {kopecks} коп.");
        Console.WriteLine("====================");

        // Дополнительная информация
        Console.WriteLine("\nСхема расчёта:");
        Console.WriteLine($"  {totalKopecks} / 100 = {rubles} (рублей)");
        Console.WriteLine($"  {totalKopecks} % 100 = {kopecks} (копеек)");

        // Проверка: обратное вычисление для демонстрации
        int check = rubles * 100 + kopecks;
        Console.WriteLine($"\nПроверка: {rubles} × 100 + {kopecks} = {check} коп.");

        Console.WriteLine("\nНажми любую клавишу для выхода...");
        Console.ReadKey();
    }
}
```
## Скриншот работы
<img src="Снимок.JPG">