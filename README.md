# Top 50 C# / .NET Coding Interview Questions with Solutions

**Audience:** .NET Developer, Senior .NET Developer, SDE-2, SDE-3, and
Full Stack .NET Developer\
**Baseline:** C# 12 / .NET 8+\
**Structure:** 25 Basic, 15 Intermediate, 10 Advanced

> These are representative high-frequency interview patterns, not a
> claim that every company asks the exact same questions. Practise
> explaining the approach, edge cases, and complexity---not just
> memorising code.

## How to use this workbook

For each problem: 1. Clarify input, output, and constraints. 2. Describe
a straightforward approach. 3. Explain why the chosen data structure or
algorithm works. 4. Write clean C# code. 5. Dry-run a sample and test
edge cases. 6. State time and space complexity.

Unless otherwise stated, snippets can be placed inside a console app
with `using System;`, `using System.Collections.Generic;`,
`using System.Linq;`, `using System.Threading;`, and
`using System.Threading.Tasks;`. Some advanced examples need additional
namespaces, which are noted.

------------------------------------------------------------------------

# Part 1 --- Basic C# Coding (1--25)

## 1. Reverse a string without using `Reverse()`

**Problem:** Return a string with characters in reverse order.

``` csharp
static string ReverseString(string input)
{
    char[] chars = input.ToCharArray();
    int left = 0, right = chars.Length - 1;

    while (left < right)
    {
        (chars[left], chars[right]) = (chars[right], chars[left]);
        left++;
        right--;
    }

    return new string(chars);
}

Console.WriteLine(ReverseString("hello")); // olleh
```

**Flow / explanation:** Convert the string to a character array because
strings are immutable. Keep pointers at the beginning and end, swap
those characters, and move both pointers toward the centre.

**Complexity:** O(n) time and O(n) space for the character array.

**Interview follow-up:** Discuss Unicode: a C# `char` is a UTF-16 code
unit, so swapping chars can break surrogate pairs. For full Unicode
text, work with `Rune` values.

## 2. Check whether a string is a palindrome

``` csharp
static bool IsPalindrome(string input)
{
    string value = new string(input
        .Where(char.IsLetterOrDigit)
        .Select(char.ToLowerInvariant)
        .ToArray());

    int left = 0, right = value.Length - 1;

    while (left < right)
    {
        if (value[left] != value[right])
            return false;

        left++;
        right--;
    }

    return true;
}

Console.WriteLine(IsPalindrome("A man, a plan, a canal: Panama")); // True
```

**Flow / explanation:** Normalize the text by removing punctuation and
spaces and converting letters to lowercase. Compare characters from both
ends and stop on the first mismatch.

**Complexity:** O(n) time and O(n) space.

## 3. Find the largest and smallest number in an array

``` csharp
static (int Min, int Max) FindMinMax(int[] numbers)
{
    if (numbers.Length == 0)
        throw new ArgumentException("Array cannot be empty.");

    int min = numbers[0];
    int max = numbers[0];

    foreach (int number in numbers)
    {
        if (number < min) min = number;
        if (number > max) max = number;
    }

    return (min, max);
}

var result = FindMinMax(new[] { 4, 9, -2, 15, 7 });
Console.WriteLine($"{result.Min}, {result.Max}"); // -2, 15
```

**Flow / explanation:** Initialise both answers from the first element.
Scan once, updating the minimum and maximum whenever a smaller or larger
value is found.

**Complexity:** O(n) time and O(1) extra space.

## 4. Find the second-largest distinct number

``` csharp
static int SecondLargest(int[] numbers)
{
    int largest = int.MinValue;
    int second = int.MinValue;

    foreach (int number in numbers)
    {
        if (number > largest)
        {
            second = largest;
            largest = number;
        }
        else if (number < largest && number > second)
        {
            second = number;
        }
    }

    if (second == int.MinValue)
        throw new InvalidOperationException(
            "A second distinct largest value does not exist.");

    return second;
}

Console.WriteLine(SecondLargest(new[] { 10, 5, 10, 8 })); // 8
```

**Flow / explanation:** Track the largest and second-largest distinct
values. When a new maximum appears, move the old maximum into second
place. Ignore values equal to the maximum.

**Complexity:** O(n) time and O(1) space.

**Edge-case note:** This sentinel approach has an ambiguity if
`int.MinValue` is a legitimate second-largest value. A production-safe
alternative uses nullable integers (`int?`) to represent "not found".

## 5. Remove duplicate elements from an array

``` csharp
static int[] RemoveDuplicates(int[] numbers)
{
    return numbers.Distinct().ToArray();
}

Console.WriteLine(string.Join(", ",
    RemoveDuplicates(new[] { 1, 2, 2, 3, 1 }))); // 1, 2, 3
```

**Flow / explanation:** LINQ `Distinct()` returns unique values. It uses
equality semantics and preserves the first-seen order for LINQ to
Objects.

**Complexity:** Average O(n) time and O(n) space.

**Without LINQ:** Use a `HashSet<int>` and append a value only when
`set.Add(value)` returns true.

## 6. Find duplicate elements in an array

``` csharp
static int[] FindDuplicates(int[] numbers)
{
    var seen = new HashSet<int>();
    var duplicates = new HashSet<int>();

    foreach (int number in numbers)
    {
        if (!seen.Add(number))
            duplicates.Add(number);
    }

    return duplicates.ToArray();
}

Console.WriteLine(string.Join(", ",
    FindDuplicates(new[] { 1, 2, 3, 2, 4, 1, 1 }))); // 2, 1
```

**Flow / explanation:** `seen.Add` returns false when the value was
already present. Store repeated values in a second set so each duplicate
is returned once.

**Complexity:** Average O(n) time and O(n) space.

## 7. Count the frequency of each character in a string

``` csharp
static Dictionary<char, int> CharacterFrequency(string input)
{
    var frequency = new Dictionary<char, int>();

    foreach (char character in input)
    {
        frequency[character] = frequency.GetValueOrDefault(character) + 1;
    }

    return frequency;
}

var counts = CharacterFrequency("banana");
Console.WriteLine(counts['a']); // 3
```

**Flow / explanation:** Use a dictionary where the character is the key
and its count is the value. Increment the count for every character.

**Complexity:** O(n) average time and O(k) space, where k is the number
of distinct characters.

## 8. Find the first non-repeating character

``` csharp
static char? FirstNonRepeatingCharacter(string input)
{
    var counts = new Dictionary<char, int>();

    foreach (char character in input)
        counts[character] = counts.GetValueOrDefault(character) + 1;

    foreach (char character in input)
    {
        if (counts[character] == 1)
            return character;
    }

    return null;
}

Console.WriteLine(FirstNonRepeatingCharacter("swiss")); // w
```

**Flow / explanation:** First build character counts. Then scan the
original string in order and return the first character whose count is
one.

**Complexity:** O(n) time and O(k) space.

## 9. Check whether two strings are anagrams

``` csharp
static bool AreAnagrams(string first, string second)
{
    string a = new string(first
        .Where(char.IsLetterOrDigit)
        .Select(char.ToLowerInvariant).ToArray());

    string b = new string(second
        .Where(char.IsLetterOrDigit)
        .Select(char.ToLowerInvariant).ToArray());

    if (a.Length != b.Length) return false;

    var counts = new Dictionary<char, int>();

    foreach (char c in a)
        counts[c] = counts.GetValueOrDefault(c) + 1;

    foreach (char c in b)
    {
        if (!counts.TryGetValue(c, out int count))
            return false;

        if (count == 1) counts.Remove(c);
        else counts[c] = count - 1;
    }

    return counts.Count == 0;
}

Console.WriteLine(AreAnagrams("Listen", "Silent")); // True
```

**Flow / explanation:** Normalize both strings, reject different
lengths, count characters in the first string, and decrement those
counts while scanning the second. Any missing character means the
strings are not anagrams.

**Complexity:** O(n) time and O(k) space.

## 10. Find the missing number from 1 to N

**Problem:** The array contains distinct values from 1 through N with
exactly one missing.

``` csharp
static int MissingNumber(int[] numbers, int n)
{
    long expected = (long)n * (n + 1) / 2;
    long actual = numbers.Sum(x => (long)x);
    return (int)(expected - actual);
}

Console.WriteLine(MissingNumber(new[] { 1, 2, 4, 5 }, 5)); // 3
```

**Flow / explanation:** Calculate the expected sum using N × (N + 1) /
2. Subtract the actual sum to get the missing value. `long` reduces
overflow risk during the calculation.

**Complexity:** O(n) time and O(1) extra space.

**Assumption:** Exactly one value is missing; no duplicates or
out-of-range values exist.

## 11. Find the factorial of a number

``` csharp
static long Factorial(int n)
{
    if (n < 0)
        throw new ArgumentOutOfRangeException(nameof(n));

    long result = 1;

    for (int i = 2; i <= n; i++)
        result = checked(result * i);

    return result;
}

Console.WriteLine(Factorial(5)); // 120
```

**Flow / explanation:** Factorial is the product of every integer from 1
through n. Start at one and multiply in a loop. The definition gives 0!
= 1.

**Complexity:** O(n) time and O(1) space.

**Interview follow-up:** `long` overflows for sufficiently large n. Use
`BigInteger` (`System.Numerics`) when arbitrary precision is required.

## 12. Generate the Fibonacci series

``` csharp
static int[] Fibonacci(int count)
{
    if (count < 0)
        throw new ArgumentOutOfRangeException(nameof(count));

    var result = new int[count];
    int a = 0, b = 1;

    for (int i = 0; i < count; i++)
    {
        result[i] = a;
        (a, b) = (b, a + b);
    }

    return result;
}

Console.WriteLine(string.Join(", ", Fibonacci(7))); // 0, 1, 1, 2, 3, 5, 8
```

**Flow / explanation:** Keep the previous two Fibonacci values. Store
the first, then shift the pair forward and calculate the next sum.

**Complexity:** O(n) time and O(n) output space. The `int` type will
overflow for larger sequence lengths; use `BigInteger` for larger
values.

## 13. Check whether a number is prime

``` csharp
static bool IsPrime(int number)
{
    if (number < 2) return false;
    if (number == 2) return true;
    if (number % 2 == 0) return false;

    for (int divisor = 3;
         divisor <= number / divisor;
         divisor += 2)
    {
        if (number % divisor == 0)
            return false;
    }

    return true;
}

Console.WriteLine(IsPrime(29)); // True
```

**Flow / explanation:** Values below two are not prime. Handle two,
reject other even numbers, and test odd divisors up to the square root.
If a factor exists, one factor must be no larger than the square root.

**Complexity:** O(√n) time and O(1) space.

## 14. Reverse a number

``` csharp
static int ReverseNumber(int number)
{
    long value = Math.Abs((long)number);
    long reversed = 0;
    int sign = Math.Sign(number);

    while (value > 0)
    {
        reversed = reversed * 10 + value % 10;
        value /= 10;
    }

    reversed *= sign;

    if (reversed < int.MinValue || reversed > int.MaxValue)
        throw new OverflowException();

    return (int)reversed;
}

Console.WriteLine(ReverseNumber(-1234)); // -4321
```

**Flow / explanation:** Extract the last digit using modulo 10, append
it to the reversed number, and remove it using integer division. Use
`long` internally to handle the absolute value of `int.MinValue` safely.

**Complexity:** O(d) time and O(1) space, where d is the number of
digits.

## 15. Find the sum of digits of a number

``` csharp
static int SumOfDigits(int number)
{
    long value = Math.Abs((long)number);
    int sum = 0;

    while (value > 0)
    {
        sum += (int)(value % 10);
        value /= 10;
    }

    return sum;
}

Console.WriteLine(SumOfDigits(-482)); // 14
```

**Flow / explanation:** Repeatedly extract the final digit and add it to
the sum. Convert to `long` before taking the absolute value to handle
`int.MinValue`.

**Complexity:** O(d) time and O(1) space.

## 16. Find GCD and LCM of two numbers

``` csharp
static long Gcd(long a, long b)
{
    a = Math.Abs(a);
    b = Math.Abs(b);

    while (b != 0)
        (a, b) = (b, a % b);

    return a;
}

static long Lcm(long a, long b)
{
    if (a == 0 || b == 0) return 0;
    return Math.Abs((a / Gcd(a, b)) * b);
}

Console.WriteLine(Gcd(12, 18)); // 6
Console.WriteLine(Lcm(12, 18)); // 36
```

**Flow / explanation:** Euclid's algorithm repeatedly replaces `(a, b)`
with `(b, a % b)`. When b is zero, a is the GCD. LCM is `|a × b| / GCD`.

**Complexity:** O(log(min(a,b))) time and O(1) space.

**Note:** Extremely large `long` inputs can overflow during absolute
value or LCM multiplication; production code should use checked
arithmetic or `BigInteger`.

## 17. Move all zeros to the end of an array

``` csharp
static void MoveZerosToEnd(int[] numbers)
{
    int write = 0;

    foreach (int number in numbers)
    {
        if (number != 0)
            numbers[write++] = number;
    }

    while (write < numbers.Length)
        numbers[write++] = 0;
}

int[] values = { 0, 1, 0, 3, 12 };
MoveZerosToEnd(values);
Console.WriteLine(string.Join(", ", values)); // 1, 3, 12, 0, 0
```

**Flow / explanation:** Copy non-zero values toward the beginning in
their original order. Fill every remaining position with zero. This
modifies the original array.

**Complexity:** O(n) time and O(1) extra space.

## 18. Find the intersection of two arrays

``` csharp
static int[] Intersection(int[] first, int[] second)
{
    var secondSet = second.ToHashSet();
    return first.Distinct()
        .Where(value => secondSet.Contains(value))
        .ToArray();
}

Console.WriteLine(string.Join(", ",
    Intersection(new[] { 1, 2, 2, 3 }, new[] { 2, 3, 4 }))); // 2, 3
```

**Flow / explanation:** Build a hash set from the second array. Keep
distinct values from the first array that exist in the set.

**Complexity:** Average O(n + m) time and O(n + m) space.

## 19. Find the union of two arrays

``` csharp
static int[] Union(int[] first, int[] second)
{
    return first.Concat(second).Distinct().ToArray();
}

Console.WriteLine(string.Join(", ",
    Union(new[] { 1, 2, 2 }, new[] { 2, 3, 4 }))); // 1, 2, 3, 4
```

**Flow / explanation:** Concatenate both sequences and remove repeated
values using `Distinct`.

**Complexity:** Average O(n + m) time and O(n + m) space.

## 20. Sort an array without using built-in Sort()

**Problem:** Implement bubble sort.

``` csharp
static void BubbleSort(int[] numbers)
{
    for (int i = 0; i < numbers.Length - 1; i++)
    {
        bool swapped = false;

        for (int j = 0; j < numbers.Length - 1 - i; j++)
        {
            if (numbers[j] > numbers[j + 1])
            {
                (numbers[j], numbers[j + 1]) =
                    (numbers[j + 1], numbers[j]);
                swapped = true;
            }
        }

        if (!swapped) break;
    }
}

int[] values = { 5, 1, 4, 2, 8 };
BubbleSort(values);
Console.WriteLine(string.Join(", ", values)); // 1, 2, 4, 5, 8
```

**Flow / explanation:** Compare adjacent values and swap them when they
are in the wrong order. After each pass, the largest remaining value
reaches its final position. Stop early if a pass makes no swaps.

**Complexity:** Worst/average O(n²), best O(n) with the early-exit
check; O(1) extra space.

**Interview point:** Know when to use built-in `Array.Sort` in
production. Bubble sort is mainly an educational exercise.

## 21. Find the maximum occurring element in an array

``` csharp
static int MostFrequent(int[] numbers)
{
    if (numbers.Length == 0)
        throw new ArgumentException("Array cannot be empty.");

    var counts = new Dictionary<int, int>();
    int bestValue = numbers[0];
    int bestCount = 0;

    foreach (int number in numbers)
    {
        counts[number] = counts.GetValueOrDefault(number) + 1;

        if (counts[number] > bestCount)
        {
            bestCount = counts[number];
            bestValue = number;
        }
    }

    return bestValue;
}

Console.WriteLine(MostFrequent(new[] { 1, 3, 2, 3, 1, 3 })); // 3
```

**Flow / explanation:** Count values in a dictionary while scanning.
Whenever a count exceeds the best count, update the answer. Ties are
resolved by the value that first reaches the highest count.

**Complexity:** Average O(n) time and O(k) space.

## 22. Find even and odd numbers using LINQ

``` csharp
int[] numbers = { 1, 2, 3, 4, 5, 6 };

var even = numbers.Where(x => x % 2 == 0).ToArray();
var odd = numbers.Where(x => x % 2 != 0).ToArray();

Console.WriteLine(string.Join(", ", even)); // 2, 4, 6
Console.WriteLine(string.Join(", ", odd));  // 1, 3, 5
```

**Flow / explanation:** `Where` filters a sequence using a predicate.
The first query selects values divisible by two; the second selects the
remainder.

**Complexity:** Each query is O(n) time. Materialized arrays use O(n)
space.

**Interview point:** LINQ queries are often deferred until enumerated.
`ToArray()` executes and materializes the result.

## 23. Find employees whose salary is greater than 50,000 using LINQ

``` csharp
record Employee(int Id, string Name, decimal Salary, string Department);

var employees = new List<Employee>
{
    new(1, "Asha", 65000m, "IT"),
    new(2, "Ravi", 45000m, "HR"),
    new(3, "Neha", 80000m, "IT")
};

var highEarners = employees
    .Where(employee => employee.Salary > 50000m)
    .ToList();

foreach (var employee in highEarners)
    Console.WriteLine($"{employee.Name}: {employee.Salary}");
```

**Flow / explanation:** `Where` evaluates the salary predicate for each
employee. `ToList` executes the query and stores the matching employees.

**Complexity:** O(n) time and O(r) result space, where r is the number
of matching employees.

## 24. Group employees by department using LINQ

``` csharp
var groupedEmployees = employees
    .GroupBy(employee => employee.Department);

foreach (var group in groupedEmployees)
{
    Console.WriteLine(group.Key);

    foreach (var employee in group)
        Console.WriteLine($"  {employee.Name}");
}
```

**Flow / explanation:** `GroupBy` creates groups keyed by department.
Each group exposes its key and the employees belonging to it.

**Complexity:** O(n) average time and O(n) space for the groups.

## 25. Find the highest-paid employee in each department

``` csharp
var highestPaidByDepartment = employees
    .GroupBy(employee => employee.Department)
    .Select(group => group
        .OrderByDescending(employee => employee.Salary)
        .First())
    .ToList();

foreach (var employee in highestPaidByDepartment)
    Console.WriteLine($"{employee.Department}: {employee.Name} - {employee.Salary}");
```

**Flow / explanation:** Group employees by department, sort each group
by salary descending, and select the first employee from every group.

**Complexity:** Approximately O(n log n) overall in the worst case due
to sorting within groups. A single-pass maximum per group can achieve
O(n).

**Alternative:** Use `GroupBy` followed by `MaxBy(e => e.Salary)` on
modern .NET.

------------------------------------------------------------------------

# Part 2 --- Intermediate C# Coding (26--40)

## 26. Two Sum: find two numbers that add to a target

``` csharp
static int[] TwoSum(int[] numbers, int target)
{
    var seen = new Dictionary<int, int>();

    for (int i = 0; i < numbers.Length; i++)
    {
        int complement = target - numbers[i];

        if (seen.TryGetValue(complement, out int previousIndex))
            return new[] { previousIndex, i };

        seen[numbers[i]] = i;
    }

    return Array.Empty<int>();
}

Console.WriteLine(string.Join(", ", TwoSum(new[] { 2, 7, 11, 15 }, 9))); // 0, 1
```

**Flow / explanation:** For each number, calculate the complement needed
to reach the target. If it is already in the dictionary, return the
stored index and current index. Otherwise store the current value and
index.

**Complexity:** Average O(n) time and O(n) space.

## 27. Find the maximum subarray sum (Kadane's algorithm)

``` csharp
static int MaxSubarraySum(int[] numbers)
{
    if (numbers.Length == 0)
        throw new ArgumentException("Array cannot be empty.");

    int current = numbers[0];
    int best = numbers[0];

    for (int i = 1; i < numbers.Length; i++)
    {
        current = Math.Max(numbers[i], current + numbers[i]);
        best = Math.Max(best, current);
    }

    return best;
}

Console.WriteLine(MaxSubarraySum(
    new[] { -2, 1, -3, 4, -1, 2, 1, -5, 4 })); // 6
```

**Flow / explanation:** At each index, either extend the previous
subarray or start a new subarray at the current value. Keep the maximum
sum found so far. Initialising from the first element handles
all-negative arrays.

**Complexity:** O(n) time and O(1) space.

## 28. Find the longest substring without repeating characters

``` csharp
static int LongestUniqueSubstringLength(string input)
{
    var lastSeen = new Dictionary<char, int>();
    int left = 0;
    int best = 0;

    for (int right = 0; right < input.Length; right++)
    {
        char current = input[right];

        if (lastSeen.TryGetValue(current, out int previous))
            left = Math.Max(left, previous + 1);

        lastSeen[current] = right;
        best = Math.Max(best, right - left + 1);
    }

    return best;
}

Console.WriteLine(LongestUniqueSubstringLength("abcabcbb")); // 3
```

**Flow / explanation:** Maintain a sliding window with unique
characters. When a repeated character appears, move the left boundary
just past its previous index. Update the longest window length.

**Complexity:** O(n) time and O(k) space.

**Note:** This version counts UTF-16 `char` units. For full Unicode
scalar values, use `Rune` processing.

## 29. Merge two sorted arrays

``` csharp
static int[] MergeSortedArrays(int[] first, int[] second)
{
    var result = new List<int>(first.Length + second.Length);
    int i = 0, j = 0;

    while (i < first.Length && j < second.Length)
    {
        if (first[i] <= second[j])
            result.Add(first[i++]);
        else
            result.Add(second[j++]);
    }

    while (i < first.Length) result.Add(first[i++]);
    while (j < second.Length) result.Add(second[j++]);

    return result.ToArray();
}

Console.WriteLine(string.Join(", ",
    MergeSortedArrays(new[] { 1, 3, 5 }, new[] { 2, 4, 6 })));
```

**Flow / explanation:** Use one pointer per input. Append the smaller
current value and advance its pointer. Once one input ends, append the
other input's remaining values.

**Complexity:** O(n + m) time and O(n + m) output space.

## 30. Validate balanced parentheses

``` csharp
static bool IsBalanced(string input)
{
    var stack = new Stack<char>();
    var pairs = new Dictionary<char, char>
    {
        [')'] = '(',
        [']'] = '[',
        ['}'] = '{'
    };

    foreach (char character in input)
    {
        if (character is '(' or '[' or '{')
        {
            stack.Push(character);
        }
        else if (pairs.TryGetValue(character, out char expected))
        {
            if (stack.Count == 0 || stack.Pop() != expected)
                return false;
        }
    }

    return stack.Count == 0;
}

Console.WriteLine(IsBalanced("{[()]}")); // True
Console.WriteLine(IsBalanced("{[(])}")); // False
```

**Flow / explanation:** Push opening brackets. For each closing bracket,
the stack's top must be the matching opening bracket. The stack must be
empty at the end.

**Complexity:** O(n) time and O(n) space.

## 31. Implement a custom string extension method

``` csharp
public static class StringExtensions
{
    public static string ReverseText(this string input)
    {
        ArgumentNullException.ThrowIfNull(input);

        char[] chars = input.ToCharArray();
        Array.Reverse(chars);
        return new string(chars);
    }
}

// Usage:
Console.WriteLine("dotnet".ReverseText()); // tentod
```

**Flow / explanation:** An extension method is a static method in a
static class. The `this` modifier on its first parameter makes it
callable with instance-method syntax.

**Complexity:** O(n) time and O(n) space.

**Interview point:** Extension methods do not actually modify the
original type and do not override existing instance methods. Instance
methods take precedence in method resolution.

## 32. Implement a generic method to swap two values

``` csharp
static void Swap<T>(ref T first, ref T second)
{
    (first, second) = (second, first);
}

int a = 10, b = 20;
Swap(ref a, ref b);
Console.WriteLine($"{a}, {b}"); // 20, 10
```

**Flow / explanation:** The generic type parameter `T` allows the same
method to work with many types. `ref` passes variables by reference so
assignments update the caller's variables.

**Complexity:** O(1) time and O(1) extra space.

**Interview point:** Explain generic constraints such as
`where T : class`, `struct`, `notnull`, or an interface constraint.

## 33. Implement a custom LINQ-like `Where` method

``` csharp
static IEnumerable<T> MyWhere<T>(
    IEnumerable<T> source,
    Func<T, bool> predicate)
{
    ArgumentNullException.ThrowIfNull(source);
    ArgumentNullException.ThrowIfNull(predicate);

    foreach (T item in source)
    {
        if (predicate(item))
            yield return item;
    }
}

// Usage:
var result = MyWhere(new[] { 1, 2, 3, 4 }, x => x % 2 == 0);
Console.WriteLine(string.Join(", ", result)); // 2, 4
```

**Flow / explanation:** `Func<T, bool>` represents the filter predicate.
`yield return` produces matching items lazily, one at a time, as the
caller enumerates the result.

**Complexity:** O(n) time when fully enumerated and O(1) iterator state,
excluding source and consumer storage.

**Interview point:** Explain deferred execution, multiple enumeration,
and why query execution can happen later than query construction.

## 34. Sort employees by multiple properties using LINQ

``` csharp
var sortedEmployees = employees
    .OrderBy(employee => employee.Department)
    .ThenByDescending(employee => employee.Salary)
    .ThenBy(employee => employee.Name)
    .ToList();

foreach (var employee in sortedEmployees)
    Console.WriteLine($"{employee.Department} - {employee.Salary} - {employee.Name}");
```

**Flow / explanation:** `OrderBy` sets the primary sort key.
`ThenByDescending` adds a secondary descending key, and `ThenBy` adds a
final tie-breaker.

**Complexity:** O(n log n) time and O(n) space for LINQ to Objects
sorting.

## 35. Find the second-highest distinct salary using LINQ

``` csharp
static decimal? SecondHighestSalary(IEnumerable<Employee> source)
{
    return source
        .Select(employee => employee.Salary)
        .Distinct()
        .OrderByDescending(salary => salary)
        .Skip(1)
        .Select(salary => (decimal?)salary)
        .FirstOrDefault();
}
```

**Flow / explanation:** Project salaries, remove duplicates, sort
descending, skip the highest, and select the next value. Nullable
decimal communicates that a second distinct salary may not exist.

**Complexity:** O(n log n) time and O(n) space.

**Interview follow-up:** A one-pass approach can find the top two
distinct values in O(n) time.

## 36. Convert a list of employees into a Dictionary using LINQ

``` csharp
var employeeById = employees.ToDictionary(
    employee => employee.Id,
    employee => employee);

if (employeeById.TryGetValue(2, out Employee? employee))
    Console.WriteLine(employee.Name);
```

**Flow / explanation:** `ToDictionary` uses the employee ID as the key
and employee object as the value. `TryGetValue` safely checks for a key
without throwing.

**Complexity:** Average O(n) construction time and O(n) space; average
O(1) lookup.

**Important:** `ToDictionary` throws if duplicate keys exist. Decide
whether duplicates should be rejected, grouped, or resolved before
creating the dictionary.

## 37. Implement a custom delegate and event notification system

``` csharp
public delegate void OrderPlacedHandler(string orderId);

public class OrderService
{
    public event OrderPlacedHandler? OrderPlaced;

    public void PlaceOrder(string orderId)
    {
        Console.WriteLine($"Order {orderId} placed.");
        OrderPlaced?.Invoke(orderId);
    }
}

// Usage:
var service = new OrderService();
service.OrderPlaced += id =>
    Console.WriteLine($"Notification sent for {id}");

service.PlaceOrder("ORD-101");
```

**Flow / explanation:** A delegate defines a method signature. An event
exposes controlled subscription and notification. Subscribers register
handlers using `+=`; the publisher invokes the event after the order is
placed.

**Complexity:** O(k) to notify k subscribed handlers.

**Interview point:** In real applications, unsubscribe when subscribers
no longer need notifications to avoid unintended object retention. .NET
events commonly use `EventHandler<TEventArgs>`.

## 38. Implement a thread-safe Singleton class

``` csharp
public sealed class AppSettings
{
    private static readonly Lazy<AppSettings> _instance =
        new(() => new AppSettings());

    public static AppSettings Instance => _instance.Value;

    private AppSettings() { }

    public string EnvironmentName { get; set; } = "Production";
}
```

**Flow / explanation:** A private constructor prevents external
construction. `Lazy<T>` creates the instance on first access and
provides thread-safe initialisation by default.

**Complexity:** O(1) access after initialisation.

**Interview point:** In ASP.NET Core, prefer dependency injection with a
singleton service lifetime for application services. A global Singleton
can make tests and dependencies harder to manage.

## 39. Execute multiple API calls concurrently using `Task.WhenAll`

``` csharp
static async Task<string[]> FetchAllAsync(
    HttpClient httpClient,
    CancellationToken cancellationToken)
{
    string[] urls =
    {
        "https://example.com",
        "https://example.org",
        "https://example.net"
    };

    Task<string>[] tasks = urls
        .Select(url => httpClient.GetStringAsync(url, cancellationToken))
        .ToArray();

    return await Task.WhenAll(tasks);
}
```

**Flow / explanation:** Start all HTTP operations before awaiting them.
`Task.WhenAll` completes when all tasks complete and returns results in
the same order as the input tasks.

**Complexity:** Total elapsed time is approximately the slowest request
plus overhead, rather than the sum of all request durations, subject to
network and server limits.

**Interview point:** Reuse `HttpClient` or use `IHttpClientFactory` in
ASP.NET Core. Pass cancellation tokens and handle failures.
`Task.WhenAll` does not itself limit concurrency.

## 40. Implement an asynchronous retry mechanism

``` csharp
static async Task<T> RetryAsync<T>(
    Func<CancellationToken, Task<T>> operation,
    int maxAttempts,
    TimeSpan delay,
    CancellationToken cancellationToken = default)
{
    if (maxAttempts < 1)
        throw new ArgumentOutOfRangeException(nameof(maxAttempts));

    Exception? lastException = null;

    for (int attempt = 1; attempt <= maxAttempts; attempt++)
    {
        cancellationToken.ThrowIfCancellationRequested();

        try
        {
            return await operation(cancellationToken);
        }
        catch (OperationCanceledException)
            when (cancellationToken.IsCancellationRequested)
        {
            throw;
        }
        catch (Exception ex)
        {
            lastException = ex;

            if (attempt < maxAttempts)
                await Task.Delay(delay, cancellationToken);
        }
    }

    throw new InvalidOperationException(
        "Operation failed after all retry attempts.", lastException);
}
```

**Flow / explanation:** Invoke the operation and return on success. On a
failure, retain the exception and wait before retrying. Stop after the
maximum number of attempts. Cancellation requested by the caller is not
retried.

**Complexity:** Up to O(maxAttempts) calls; elapsed time depends on
operation duration and delays.

**Production considerations:** Retry only transient failures. Add
exponential backoff and jitter, respect server retry guidance, and
ensure non-idempotent operations use idempotency protection. Consider
Polly / Microsoft.Extensions.Http.Resilience for production resilience
policies.

------------------------------------------------------------------------

# Part 3 --- Advanced C# / .NET Coding (41--50)

## 41. Implement a thread-safe LRU Cache

``` csharp
public sealed class LruCache<TKey, TValue>
    where TKey : notnull
{
    private readonly int _capacity;
    private readonly Dictionary<TKey, LinkedListNode<(TKey Key, TValue Value)>> _map = new();
    private readonly LinkedList<(TKey Key, TValue Value)> _items = new();
    private readonly object _gate = new();

    public LruCache(int capacity)
    {
        if (capacity <= 0) throw new ArgumentOutOfRangeException(nameof(capacity));
        _capacity = capacity;
    }

    public bool TryGet(TKey key, out TValue value)
    {
        lock (_gate)
        {
            if (!_map.TryGetValue(key, out var node))
            {
                value = default!;
                return false;
            }

            _items.Remove(node);
            _items.AddFirst(node);
            value = node.Value.Value;
            return true;
        }
    }

    public void Put(TKey key, TValue value)
    {
        lock (_gate)
        {
            if (_map.TryGetValue(key, out var existing))
            {
                existing.Value = (key, value);
                _items.Remove(existing);
                _items.AddFirst(existing);
                return;
            }

            var node = new LinkedListNode<(TKey, TValue)>((key, value));
            _items.AddFirst(node);
            _map[key] = node;

            if (_map.Count > _capacity)
            {
                var last = _items.Last!;
                _items.RemoveLast();
                _map.Remove(last.Value.Key);
            }
        }
    }
}
```

**Flow / explanation:** A dictionary provides fast key lookup; a doubly
linked list tracks usage order. The front is most recently used and the
tail is least recently used. A successful read moves its node to the
front. Inserting beyond capacity evicts the tail.

**Complexity:** Average O(1) for lookup, insertion, and eviction;
O(capacity) space.

**Thread-safety:** A single lock protects both data structures so their
state cannot become inconsistent. This is a simple correctness-first
implementation; high-throughput systems may need a more specialised
design.

## 42. Implement a Producer-Consumer pattern

**Namespaces:** `System.Collections.Concurrent`, `System.Threading`,
`System.Threading.Tasks`.

``` csharp
using System.Collections.Concurrent;

public sealed class WorkQueue<T>
{
    private readonly ConcurrentQueue<T> _queue = new();
    private readonly SemaphoreSlim _signal = new(0);

    public void Enqueue(T item)
    {
        _queue.Enqueue(item);
        _signal.Release();
    }

    public async Task<T> DequeueAsync(CancellationToken cancellationToken)
    {
        await _signal.WaitAsync(cancellationToken);

        if (_queue.TryDequeue(out T? item))
            return item;

        throw new InvalidOperationException("Queue signal without an item.");
    }
}
```

**Usage concept:**

``` csharp
var queue = new WorkQueue<string>();
queue.Enqueue("job-1");
string job = await queue.DequeueAsync(CancellationToken.None);
```

**Flow / explanation:** Producers add items to a concurrent queue and
release the semaphore. Consumers await the semaphore, then dequeue one
item. The semaphore represents available work and avoids busy-waiting.

**Complexity:** Queue operations are typically O(1); each item requires
one signal.

**Production considerations:** Add completion/shutdown semantics,
bounded capacity or backpressure, exception handling, and
multiple-consumer coordination. For many applications, `Channel<T>`
(`System.Threading.Channels`) is a better built-in producer-consumer
abstraction.

## 43. Implement a rate limiter for API requests

**Problem:** Allow at most a configured number of requests in a fixed
time window.

``` csharp
public sealed class FixedWindowRateLimiter
{
    private readonly int _limit;
    private readonly TimeSpan _window;
    private readonly object _gate = new();

    private DateTimeOffset _windowStart;
    private int _count;

    public FixedWindowRateLimiter(int limit, TimeSpan window)
    {
        if (limit <= 0) throw new ArgumentOutOfRangeException(nameof(limit));
        if (window <= TimeSpan.Zero) throw new ArgumentOutOfRangeException(nameof(window));

        _limit = limit;
        _window = window;
        _windowStart = DateTimeOffset.UtcNow;
    }

    public bool TryAcquire()
    {
        lock (_gate)
        {
            DateTimeOffset now = DateTimeOffset.UtcNow;

            if (now - _windowStart >= _window)
            {
                _windowStart = now;
                _count = 0;
            }

            if (_count >= _limit)
                return false;

            _count++;
            return true;
        }
    }
}
```

**Flow / explanation:** Maintain the start time and request count for
the current window. When a new window begins, reset the count. Reject
requests once the limit is reached.

**Complexity:** O(1) time and O(1) space per limiter instance.

**Limitations:** Fixed windows can allow bursts around window
boundaries. A distributed API needs shared state (for example Redis) or
a gateway-level policy. ASP.NET Core also provides rate-limiting
middleware with fixed-window, sliding-window, token-bucket, and
concurrency limiters.

## 44. Implement a bounded parallel task processor

``` csharp
static async Task ProcessAllAsync<T>(
    IEnumerable<T> items,
    int maxConcurrency,
    Func<T, CancellationToken, Task> process,
    CancellationToken cancellationToken = default)
{
    if (maxConcurrency <= 0)
        throw new ArgumentOutOfRangeException(nameof(maxConcurrency));

    using var semaphore = new SemaphoreSlim(maxConcurrency);

    Task[] tasks = items.Select(async item =>
    {
        await semaphore.WaitAsync(cancellationToken);

        try
        {
            await process(item, cancellationToken);
        }
        finally
        {
            semaphore.Release();
        }
    }).ToArray();

    await Task.WhenAll(tasks);
}
```

**Flow / explanation:** Each task must acquire a semaphore slot before
processing. At most `maxConcurrency` operations can run simultaneously.
The `finally` block releases the slot even when processing fails.

**Complexity:** O(n) task scheduling and O(n) task storage in this
simple version; active processing is bounded by the semaphore.

**Production note:** For very large or unbounded input streams, creating
one task per item is expensive. Use `Parallel.ForEachAsync` or a bounded
`Channel<T>` worker pool.

## 45. Implement a custom IDisposable class

``` csharp
public sealed class FileResource : IDisposable
{
    private FileStream? _stream;
    private bool _disposed;

    public FileResource(string path)
    {
        _stream = new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite);
    }

    public void Write(byte[] data)
    {
        ObjectDisposedException.ThrowIf(_disposed, this);
        _stream!.Write(data, 0, data.Length);
    }

    public void Dispose()
    {
        if (_disposed) return;

        _stream?.Dispose();
        _stream = null;
        _disposed = true;

        GC.SuppressFinalize(this);
    }
}
```

**Flow / explanation:** The class owns a disposable `FileStream`.
`Dispose` releases the resource deterministically and is safe to call
more than once. The public operation checks that the object has not been
disposed.

**Complexity:** O(1) bookkeeping, plus the underlying resource's
disposal cost.

**Interview point:** If a class owns only managed `IDisposable` objects,
a finalizer is generally unnecessary. If it owns unmanaged resources
directly, use the full dispose pattern or a `SafeHandle`. Use `using` /
`await using` at call sites where appropriate.

## 46. Implement a deep clone of an object

**Problem:** For simple serializable DTOs, demonstrate a JSON round-trip
clone.

``` csharp
using System.Text.Json;

static T DeepClone<T>(T value)
{
    if (value is null) return value!;

    string json = JsonSerializer.Serialize(value);
    return JsonSerializer.Deserialize<T>(json)
        ?? throw new InvalidOperationException("Clone failed.");
}

public sealed class Customer
{
    public string Name { get; set; } = "";
    public Address Address { get; set; } = new();
}

public sealed class Address
{
    public string City { get; set; } = "";
}

var original = new Customer
{
    Name = "Asha",
    Address = new Address { City = "Delhi" }
};

var clone = DeepClone(original);
clone.Address.City = "Mumbai";

Console.WriteLine(original.Address.City); // Delhi
```

**Flow / explanation:** Serialize the object graph into JSON and
deserialize it into a new instance. Nested DTOs are reconstructed, so
changing the clone's nested address does not change the original.

**Complexity:** Depends on object graph size; typically O(n) time and
O(n) temporary/output memory.

**Limitations:** This is not a universal clone. It can lose private
state, reference identity, cycles, unsupported types, and custom runtime
behavior. For controlled DTOs it can be convenient; otherwise implement
domain-specific copying or use an appropriate serializer.

## 47. Implement a simple Dependency Injection container

``` csharp
public sealed class SimpleContainer
{
    private readonly Dictionary<Type, Func<SimpleContainer, object>> _factories = new();

    public void Register<TService>(Func<SimpleContainer, TService> factory)
        where TService : notnull
    {
        _factories[typeof(TService)] = container => factory(container);
    }

    public TService Resolve<TService>() where TService : notnull
    {
        if (!_factories.TryGetValue(typeof(TService), out var factory))
            throw new InvalidOperationException(
                $"Service {typeof(TService).Name} is not registered.");

        return (TService)factory(this);
    }
}

public interface IMessageService
{
    string GetMessage();
}

public sealed class MessageService : IMessageService
{
    public string GetMessage() => "Hello from DI";
}

// Usage:
var container = new SimpleContainer();
container.Register<IMessageService>(_ => new MessageService());

IMessageService service = container.Resolve<IMessageService>();
Console.WriteLine(service.GetMessage());
```

**Flow / explanation:** Register a factory for an abstraction. When a
consumer resolves that abstraction, the container executes the factory
and returns the implementation. Factories can resolve other services
from the container.

**Complexity:** Average O(1) registration lookup and resolution for this
simple dictionary-based version.

**Limitations:** This is an educational container, not a production DI
framework. It does not support lifetime scopes, singleton caching,
constructor selection, disposal tracking, circular dependency detection,
or thread-safe registration. ASP.NET Core's built-in DI container should
be preferred in real applications.

## 48. Implement an in-memory cache with expiration

``` csharp
public sealed class SimpleMemoryCache<TKey, TValue>
    where TKey : notnull
{
    private readonly Dictionary<TKey, (TValue Value, DateTimeOffset ExpiresAt)> _items = new();
    private readonly object _gate = new();

    public void Set(TKey key, TValue value, TimeSpan ttl)
    {
        if (ttl <= TimeSpan.Zero)
            throw new ArgumentOutOfRangeException(nameof(ttl));

        lock (_gate)
            _items[key] = (value, DateTimeOffset.UtcNow.Add(ttl));
    }

    public bool TryGet(TKey key, out TValue value)
    {
        lock (_gate)
        {
            if (_items.TryGetValue(key, out var entry))
            {
                if (entry.ExpiresAt > DateTimeOffset.UtcNow)
                {
                    value = entry.Value;
                    return true;
                }

                _items.Remove(key);
            }
        }

        value = default!;
        return false;
    }
}
```

**Flow / explanation:** Store each value with an expiration timestamp.
On retrieval, return the value only if it has not expired; otherwise
remove the expired entry and report a cache miss.

**Complexity:** Average O(1) set/get and O(n) worst-case memory usage
for n entries.

**Limitations:** Expired entries are removed only when accessed, so
unused expired keys can remain in memory. A production cache needs
eviction, size limits, expiration scanning, metrics, and concurrency
strategy. In ASP.NET Core, consider `IMemoryCache`; for shared
distributed cache, consider `IDistributedCache` with Redis or another
provider.

## 49. Implement an idempotent payment/order processing method

**Problem:** Repeated requests with the same idempotency key must not
create duplicate orders or charges.

``` csharp
public sealed class PaymentResult
{
    public required string IdempotencyKey { get; init; }
    public required string Status { get; init; }
    public required string PaymentId { get; init; }
}

public sealed class PaymentService
{
    private readonly Dictionary<string, PaymentResult> _results = new();
    private readonly object _gate = new();

    public PaymentResult Process(string idempotencyKey, decimal amount)
    {
        if (string.IsNullOrWhiteSpace(idempotencyKey))
            throw new ArgumentException("Idempotency key is required.");

        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount));

        lock (_gate)
        {
            if (_results.TryGetValue(idempotencyKey, out var existing))
                return existing;

            // Demo only: replace with a real payment-provider operation.
            var result = new PaymentResult
            {
                IdempotencyKey = idempotencyKey,
                Status = "Accepted",
                PaymentId = Guid.NewGuid().ToString("N")
            };

            _results.Add(idempotencyKey, result);
            return result;
        }
    }
}
```

**Flow / explanation:** Require a stable idempotency key. Before
processing, check whether a result already exists for that key. If so,
return the stored result; otherwise create and store one result.

**Complexity:** Average O(1) lookup and insertion; O(n) storage for n
keys.

**Critical production caveat:** An in-memory lock and dictionary do not
provide durability or multi-instance safety. Real payment processing
needs a database uniqueness constraint on the idempotency key, a
transaction, request-payload consistency checks, and careful integration
with the payment provider's idempotency support. Avoid holding a
database transaction open around a slow external call; use a robust
workflow/outbox strategy where appropriate.

## 50. Implement a background job processor with retry and cancellation

**Namespaces:** `Microsoft.Extensions.Hosting`,
`System.Threading.Channels`.

``` csharp
using System.Threading.Channels;
using Microsoft.Extensions.Hosting;

public sealed class JobQueue
{
    private readonly Channel<Func<CancellationToken, Task>> _channel =
        Channel.CreateBounded<Func<CancellationToken, Task>>(100);

    public ValueTask EnqueueAsync(
        Func<CancellationToken, Task> job,
        CancellationToken cancellationToken = default)
    {
        return _channel.Writer.WriteAsync(job, cancellationToken);
    }

    public IAsyncEnumerable<Func<CancellationToken, Task>> ReadAllAsync(
        CancellationToken cancellationToken)
    {
        return _channel.Reader.ReadAllAsync(cancellationToken);
    }
}

public sealed class JobWorker : BackgroundService
{
    private readonly JobQueue _queue;
    private readonly ILogger<JobWorker> _logger;

    public JobWorker(JobQueue queue, ILogger<JobWorker> logger)
    {
        _queue = queue;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var job in _queue.ReadAllAsync(stoppingToken))
        {
            const int maxAttempts = 3;

            for (int attempt = 1; attempt <= maxAttempts; attempt++)
            {
                try
                {
                    await job(stoppingToken);
                    break;
                }
                catch (OperationCanceledException)
                    when (stoppingToken.IsCancellationRequested)
                {
                    throw;
                }
                catch (Exception ex) when (attempt < maxAttempts)
                {
                    _logger.LogWarning(
                        ex, "Job failed on attempt {Attempt}; retrying.", attempt);

                    await Task.Delay(
                        TimeSpan.FromSeconds(attempt),
                        stoppingToken);
                }
                catch (Exception ex)
                {
                    _logger.LogError(ex, "Job failed after all retry attempts.");
                }
            }
        }
    }
}
```

**Registration example:**

``` csharp
builder.Services.AddSingleton<JobQueue>();
builder.Services.AddHostedService<JobWorker>();
```

**Flow / explanation:** A bounded channel stores jobs and applies
backpressure when full. The hosted worker asynchronously reads jobs,
executes them, retries failures up to the configured limit, and observes
the host's shutdown cancellation token.

**Complexity:** Per-job scheduling is O(1) amortised; processing time
depends on the job. Queue capacity is bounded at 100 in this example.

**Production considerations:** Add dead-letter handling, structured job
state, persistence, retry backoff and jitter, idempotent job handlers,
metrics, and a deliberate policy for graceful shutdown. In-memory
channels lose queued work on process restart; use durable messaging when
jobs must survive failures.

------------------------------------------------------------------------

# Important .NET Interview Topics to Revise

## 1. C# language fundamentals

-   [ ] Value types vs reference types
-   [ ] Stack vs heap (and why the simple stack/heap explanation has
    caveats)
-   [ ] `class` vs `struct` vs `record`
-   [ ] `ref`, `out`, and `in`
-   [ ] Boxing and unboxing
-   [ ] Nullable value types and nullable reference types
-   [ ] `const` vs `readonly` vs `static readonly`
-   [ ] `var` vs `dynamic` vs `object`
-   [ ] `string` immutability and `StringBuilder`
-   [ ] Pattern matching and switch expressions

## 2. OOP and SOLID

-   [ ] Encapsulation, abstraction, inheritance, polymorphism
-   [ ] Abstract class vs interface
-   [ ] Method overloading vs overriding
-   [ ] Virtual, override, and new keywords
-   [ ] Composition vs inheritance
-   [ ] Single Responsibility Principle
-   [ ] Open/Closed Principle
-   [ ] Liskov Substitution Principle
-   [ ] Interface Segregation Principle
-   [ ] Dependency Inversion Principle

## 3. Collections and LINQ

-   [ ] Array vs List
-   [ ] Dictionary vs Hashtable
-   [ ] HashSet vs SortedSet
-   [ ] Stack vs Queue
-   [ ] ConcurrentDictionary and concurrent collections
-   [ ] IEnumerable vs IQueryable
-   [ ] Deferred vs immediate execution
-   [ ] Select vs SelectMany
-   [ ] First vs FirstOrDefault vs Single
-   [ ] Any vs All vs Contains
-   [ ] GroupBy, Join, ToLookup, ToDictionary
-   [ ] IEnumerable vs IAsyncEnumerable

## 4. Async programming and concurrency

-   [ ] Task vs Thread
-   [ ] async and await
-   [ ] Task.WhenAll vs Task.WhenAny
-   [ ] CancellationToken
-   [ ] ConfigureAwait and library code considerations
-   [ ] Deadlocks and sync-over-async
-   [ ] lock, Monitor, SemaphoreSlim
-   [ ] ConcurrentDictionary
-   [ ] Parallel.ForEach and Parallel.ForEachAsync
-   [ ] Race conditions and thread safety
-   [ ] Producer-Consumer and Channel`<T>`{=html}

## 5. .NET runtime and memory management

-   [ ] CLR, CTS, CLS, and JIT
-   [ ] Garbage collection generations
-   [ ] Large Object Heap
-   [ ] IDisposable and IAsyncDisposable
-   [ ] using statement and using declaration
-   [ ] Finalizers and SafeHandle
-   [ ] Memory leaks through event subscriptions and static references
-   [ ] Span`<T>`{=html}, Memory`<T>`{=html}, and allocation reduction
-   [ ] ValueTask and when not to use it

## 6. ASP.NET Core and backend development

-   [ ] Middleware pipeline and request lifecycle
-   [ ] Dependency Injection lifetimes: Transient, Scoped, Singleton
-   [ ] Configuration and Options pattern
-   [ ] Logging and structured logging
-   [ ] Exception-handling middleware
-   [ ] Authentication vs authorization
-   [ ] JWT and claims
-   [ ] REST API design and HTTP status codes
-   [ ] Model validation and filters
-   [ ] Rate limiting and caching
-   [ ] Health checks
-   [ ] BackgroundService and hosted services

## 7. Database and distributed systems

-   [ ] EF Core tracking vs AsNoTracking
-   [ ] IQueryable query translation
-   [ ] N+1 query problem
-   [ ] Eager, explicit, and lazy loading
-   [ ] Transactions and isolation levels
-   [ ] Optimistic concurrency
-   [ ] Indexes and query execution plans
-   [ ] Redis caching
-   [ ] RabbitMQ and Kafka fundamentals
-   [ ] Idempotency and retry
-   [ ] Outbox pattern
-   [ ] Saga pattern and eventual consistency

------------------------------------------------------------------------

# Recommended 25-Day Practice Schedule

  Days       Questions Focus
  -------- ----------- --------------------------------------------
  1--5           1--10 Strings, arrays, dictionaries
  6--10         11--20 Mathematics, loops, sorting, HashSet
  11--13        21--25 LINQ and employee-based problems
  14--18        26--35 DSA, sliding window, stacks, LINQ
  19--20        36--40 Collections, delegates, async/await
  21--25        41--50 Concurrency, caching, DI, backend patterns

## Interview solution explanation template

For each question, practise explaining in this order:

1.  **Problem understanding:** Confirm input, output, constraints, and
    edge cases.
2.  **Brute-force approach:** Explain the simple solution and its
    complexity.
3.  **Optimised approach:** Explain the data structure or algorithm and
    why it helps.
4.  **Code:** Write clean, readable C#.
5.  **Dry run:** Walk through a sample input.
6.  **Complexity:** State time and auxiliary-space complexity.
7.  **Production relevance:** Mention thread safety, cancellation,
    validation, resource disposal, or failure handling when applicable.

## Final preparation advice

For a .NET SDE-2 / SDE-3 interview, coding is only one part of the
assessment. Be ready to connect these exercises to real backend work:

-   Explain why a `Dictionary` or `HashSet` is suitable for a
    lookup-heavy problem.
-   Explain deferred LINQ execution and how EF Core translates queries.
-   Explain why `async/await` does not automatically mean a new thread.
-   Explain how cancellation and retries should work in a real service.
-   Explain how dependency injection lifetimes affect object lifetime
    and thread safety.
-   Explain how idempotency, transactions, and an outbox protect
    distributed workflows.

**Goal:** Be able to solve the problem, explain the trade-offs, and
describe how you would make the solution production-ready.
