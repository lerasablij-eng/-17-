using System;

// ==================== ЗАДАНИЕ №2 ====================
// Абстрактный базовый класс Number
public abstract class Number
{
    // Виртуальные арифметические методы
    public abstract Number Add(Number other);
    public abstract Number Subtract(Number other);
    public abstract Number Multiply(Number other);
    public abstract Number Divide(Number other);
    public abstract void Print();
}

// Производный класс Integer (целое число)
public class Integer : Number
{
    public int Value { get; set; }

    public Integer(int value)
    {
        Value = value;
    }

    public override Number Add(Number other)
    {
        // Проверка на null
        if (other == null)
        {
            throw new ArgumentNullException(nameof(other), "Число не может быть null");
        }

        if (other is Integer intOther)
        {
            return new Integer(Value + intOther.Value);
        }

        if (other is Real realOther)
        {
            return new Real(Value + realOther.Value);
        }

        throw new ArgumentException("Неизвестный тип числа");
    }

    public override Number Subtract(Number other)
    {
        if (other == null)
        {
            throw new ArgumentNullException(nameof(other), "Число не может быть null");
        }

        if (other is Integer intOther)
        {
            return new Integer(Value - intOther.Value);
        }

        if (other is Real realOther)
        {
            return new Real(Value - realOther.Value);
        }

        throw new ArgumentException("Неизвестный тип числа");
    }

    public override Number Multiply(Number other)
    {
        if (other == null)
        {
            throw new ArgumentNullException(nameof(other), "Число не может быть null");
        }

        if (other is Integer intOther)
        {
            return new Integer(Value * intOther.Value);
        }

        if (other is Real realOther)
        {
            return new Real(Value * realOther.Value);
        }

        throw new ArgumentException("Неизвестный тип числа");
    }

    public override Number Divide(Number other)
    {
        if (other == null)
        {
            throw new ArgumentNullException(nameof(other), "Число не может быть null");
        }

        if (other is Integer intOther)
        {
            if (intOther.Value == 0)
            {
                throw new DivideByZeroException("Деление на ноль!");
            }
            return new Integer(Value / intOther.Value);
        }

        if (other is Real realOther)
        {
            if (realOther.Value == 0)
            {
                throw new DivideByZeroException("Деление на ноль!");
            }
            return new Real(Value / realOther.Value);
        }

        throw new ArgumentException("Неизвестный тип числа");
    }

    public override void Print()
    {
        Console.Write($"{Value}");
    }
}

// Производный класс Real (действительное число)
public class Real : Number
{
    public double Value { get; set; }

    public Real(double value)
    {
        Value = value;
    }

    public override Number Add(Number other)
    {
        if (other == null)
        {
            throw new ArgumentNullException(nameof(other), "Число не может быть null");
        }

        if (other is Real realOther)
        {
            return new Real(Value + realOther.Value);
        }

        if (other is Integer intOther)
        {
            return new Real(Value + intOther.Value);
        }

        throw new ArgumentException("Неизвестный тип числа");
    }

    public override Number Subtract(Number other)
    {
        if (other == null)
        {
            throw new ArgumentNullException(nameof(other), "Число не может быть null");
        }

        if (other is Real realOther)
        {
            return new Real(Value - realOther.Value);
        }

        if (other is Integer intOther)
        {
            return new Real(Value - intOther.Value);
        }

        throw new ArgumentException("Неизвестный тип числа");
    }

    public override Number Multiply(Number other)
    {
        if (other == null)
        {
            throw new ArgumentNullException(nameof(other), "Число не может быть null");
        }

        if (other is Real realOther)
        {
            return new Real(Value * realOther.Value);
        }

        if (other is Integer intOther)
        {
            return new Real(Value * intOther.Value);
        }

        throw new ArgumentException("Неизвестный тип числа");
    }

    public override Number Divide(Number other)
    {
        if (other == null)
        {
            throw new ArgumentNullException(nameof(other), "Число не может быть null");
        }

        if (other is Real realOther)
        {
            if (realOther.Value == 0)
            {
                throw new DivideByZeroException("Деление на ноль!");
            }
            return new Real(Value / realOther.Value);
        }

        if (other is Integer intOther)
        {
            if (intOther.Value == 0)
            {
                throw new DivideByZeroException("Деление на ноль!");
            }
            return new Real(Value / intOther.Value);
        }

        throw new ArgumentException("Неизвестный тип числа");
    }

    public override void Print()
    {
        Console.Write($"{Value:F4}");
    }
}

// ==================== ГЛАВНАЯ ПРОГРАММА ====================
class Program
{
    static void Main()
    {
        Console.WriteLine("╔════════════════════════════════════════════════════╗");
        Console.WriteLine("║     ЗАДАНИЕ №2                                     ║");
        Console.WriteLine("║     Number, Integer, Real                         ║");
        Console.WriteLine("╚════════════════════════════════════════════════════╝\n");

        // ========== РАБОТА С ЦЕЛЫМИ ЧИСЛАМИ ==========
        Console.WriteLine("──────────────────────────────────────────────────────");
        Console.WriteLine("РАБОТА С ЦЕЛЫМИ ЧИСЛАМИ (Integer)");
        Console.WriteLine("──────────────────────────────────────────────────────\n");

        Integer a = new Integer(10);
        Integer b = new Integer(3);

        Console.Write("a = "); a.Print(); Console.WriteLine();
        Console.Write("b = "); b.Print(); Console.WriteLine();
        Console.WriteLine();

        Console.Write("a + b = "); a.Add(b).Print(); Console.WriteLine();
        Console.Write("a - b = "); a.Subtract(b).Print(); Console.WriteLine();
        Console.Write("a * b = "); a.Multiply(b).Print(); Console.WriteLine();
        Console.Write("a / b = "); a.Divide(b).Print(); Console.WriteLine();

        // ========== РАБОТА С ДЕЙСТВИТЕЛЬНЫМИ ЧИСЛАМИ ==========
        Console.WriteLine("\n──────────────────────────────────────────────────────");
        Console.WriteLine("РАБОТА С ДЕЙСТВИТЕЛЬНЫМИ ЧИСЛАМИ (Real)");
        Console.WriteLine("──────────────────────────────────────────────────────\n");

        Real c = new Real(10.5);
        Real d = new Real(3.2);

        Console.Write("c = "); c.Print(); Console.WriteLine();
        Console.Write("d = "); d.Print(); Console.WriteLine();
        Console.WriteLine();

        Console.Write("c + d = "); c.Add(d).Print(); Console.WriteLine();
        Console.Write("c - d = "); c.Subtract(d).Print(); Console.WriteLine();
        Console.Write("c * d = "); c.Multiply(d).Print(); Console.WriteLine();
        Console.Write("c / d = "); c.Divide(d).Print(); Console.WriteLine();

        // ========== СМЕШАННЫЕ ОПЕРАЦИИ ==========
        Console.WriteLine("\n──────────────────────────────────────────────────────");
        Console.WriteLine("СМЕШАННЫЕ ОПЕРАЦИИ (Integer + Real)");
        Console.WriteLine("──────────────────────────────────────────────────────\n");

        Integer e = new Integer(7);
        Real f = new Real(2.5);

        Console.Write("e (Integer) = "); e.Print(); Console.WriteLine();
        Console.Write("f (Real) = "); f.Print(); Console.WriteLine();
        Console.WriteLine();

        Console.Write("e + f = "); e.Add(f).Print(); Console.WriteLine();
        Console.Write("e - f = "); e.Subtract(f).Print(); Console.WriteLine();
        Console.Write("e * f = "); e.Multiply(f).Print(); Console.WriteLine();
        Console.Write("e / f = "); e.Divide(f).Print(); Console.WriteLine();

        Console.Write("\nf + e = "); f.Add(e).Print(); Console.WriteLine();
        Console.Write("f - e = "); f.Subtract(e).Print(); Console.WriteLine();
        Console.Write("f * e = "); f.Multiply(e).Print(); Console.WriteLine();
        Console.Write("f / e = "); f.Divide(e).Print(); Console.WriteLine();

        // ========== ПОЛИМОРФИЗМ ==========
        Console.WriteLine("\n──────────────────────────────────────────────────────");
        Console.WriteLine("ДЕМОНСТРАЦИЯ ПОЛИМОРФИЗМА");
        Console.WriteLine("──────────────────────────────────────────────────────\n");

        Number[] numbers = new Number[]
        {
            new Integer(5),
            new Real(3.14),
            new Integer(12),
            new Real(7.5)
        };

        Console.WriteLine("Массив чисел:");
        for (int i = 0; i < numbers.Length; i++)
        {
            Console.Write($"numbers[{i}] = ");
            numbers[i].Print();
            Console.WriteLine();
        }

        Console.WriteLine("\nСумма первого и второго:");
        numbers[0]!.Add(numbers[1]!).Print();
        Console.WriteLine();

        Console.WriteLine("Произведение третьего и четвёртого:");
        numbers[2]!.Multiply(numbers[3]!).Print();
        Console.WriteLine();

        Console.WriteLine("\n══════════════════════════════════════════════════════");
        Console.WriteLine("ЗАДАНИЕ №2 ВЫПОЛНЕНО УСПЕШНО!");
        Console.WriteLine("══════════════════════════════════════════════════════");
    }
}
