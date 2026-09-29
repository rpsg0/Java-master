Absolutely. **Stage 3 — Java 8+** is especially important for a **3-year Java/Spring Boot interview** because interviewers often expect you to actually *write* Java 8 code, not just define its features.

We'll focus heavily on **Lambda + Functional Interface + Streams + Optional + Collectors**, because these are the areas most likely to appear in coding and follow-up questions.

# 🚀 Stage 3 — Java 8+ Interview Preparation

## Roadmap

1. Why Java 8 was important
2. Lambda expressions
3. Functional interfaces
4. Built-in functional interfaces
5. Method references
6. Stream API
7. `filter()`
8. `map()`
9. `flatMap()`
10. `sorted()`
11. `distinct()`
12. `limit()` / `skip()`
13. `forEach()`
14. `reduce()`
15. `collect()`
16. Intermediate vs terminal operations
17. Lazy evaluation
18. Stream vs Collection
19. `Collectors.toList()`
20. `groupingBy()`
21. `partitioningBy()`
22. `joining()`
23. `counting()`, `mapping()`, `summarizingInt()`
24. Optional
25. `map()` vs `flatMap()` with Optional
26. Common Optional mistakes
27. Parallel streams
28. Common Java 8 interview coding problems
29. Java 8 interview traps

---

# 1. Why Was Java 8 Important?

Java 8 introduced several major features:

```text
Lambda Expressions
Functional Interfaces
Stream API
Optional
Default Methods
Method References
New Date/Time API
```

Before Java 8, code often looked more verbose.

### Before

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

for (Integer number : numbers) {
    if (number % 2 == 0) {
        System.out.println(number);
    }
}
```

Java 8:

```java
numbers.stream()
       .filter(n -> n % 2 == 0)
       .forEach(System.out::println);
```

The important change isn't simply "less code."

Java 8 introduced a more **declarative programming style**.

Instead of saying:

> "How exactly should I iterate?"

you describe:

> "I want the elements that satisfy this condition."

---

# 2. Lambda Expressions ⭐⭐⭐⭐⭐

A lambda is an **anonymous function-like expression** that can be passed around as a value.

Syntax:

```java
(parameters) -> expression
```

Example:

```java
(int a, int b) -> a + b
```

or:

```java
a -> a * 2
```

or:

```java
() -> System.out.println("Hello")
```

### Example

```java
List<String> names =
        Arrays.asList("Ravi", "Amit", "Raj");

names.forEach(name -> System.out.println(name));
```

Instead of:

```java
for (String name : names) {
    System.out.println(name);
}
```

### Multiple statements

```java
name -> {
    System.out.println("Name: " + name);
    return name.length();
}
```

---

# 3. Functional Interfaces ⭐⭐⭐⭐⭐

A functional interface has **exactly one abstract method**.

Example:

```java
@FunctionalInterface
interface Calculator {

    int calculate(int a, int b);
}
```

Now:

```java
Calculator addition =
        (a, b) -> a + b;

System.out.println(
        addition.calculate(10, 20)
);
```

Output:

```text
30
```

### Why are functional interfaces important?

Because **lambdas need a target functional interface type**.

This:

```java
(a, b) -> a + b
```

isn't itself a standalone object with a declared interface type.

It gets its meaning from the target type:

```java
Calculator calculator =
        (a, b) -> a + b;
```

### Interview question

**Can a functional interface have default and static methods?**

Yes.

It must have exactly **one abstract method**, but it can have multiple default/static methods.

---

# 4. Built-in Functional Interfaces ⭐⭐⭐⭐⭐

You should know these extremely well.

## Predicate

Takes input and returns boolean.

```java
Predicate<Integer> isEven =
        n -> n % 2 == 0;

System.out.println(isEven.test(10));
```

Output:

```text
true
```

Think:

```text
T → boolean
```

---

## Function

Takes input and produces output.

```java
Function<String, Integer> length =
        s -> s.length();

System.out.println(length.apply("Java"));
```

```text
T → R
```

---

## Consumer

Takes input and returns nothing.

```java
Consumer<String> print =
        s -> System.out.println(s);

print.accept("Java");
```

```text
T → void
```

---

## Supplier

Takes no input and supplies a value.

```java
Supplier<Double> random =
        () -> Math.random();

System.out.println(random.get());
```

```text
() → T
```

---

## UnaryOperator

Input and output are the same type.

```java
UnaryOperator<Integer> square =
        n -> n * n;
```

```text
T → T
```

---

## BinaryOperator

Two inputs of the same type and returns the same type.

```java
BinaryOperator<Integer> add =
        (a, b) -> a + b;
```

```text
(T, T) → T
```

---

# 5. Method References

Method references provide a shorter syntax for certain lambdas.

Instead of:

```java
name -> System.out.println(name)
```

you can write:

```java
System.out::println
```

Example:

```java
names.forEach(System.out::println);
```

### Types of method references

Common forms:

```text
Class::staticMethod
object::instanceMethod
Class::instanceMethod
Class::new
```

Constructor reference:

```java
Supplier<List<String>> supplier =
        ArrayList::new;
```

---

# 6. Stream API ⭐⭐⭐⭐⭐

A Stream is a sequence of elements supporting functional-style operations.

Example:

```java
List<Integer> numbers =
        Arrays.asList(1, 2, 3, 4, 5);
```

Create stream:

```java
numbers.stream()
```

Then operations:

```java
numbers.stream()
       .filter(n -> n % 2 == 0)
       .forEach(System.out::println);
```

Output:

```text
2
4
```

### Important interview point

A Stream is **not a data structure**.

It doesn't store data.

It processes data from a source such as:

```text
Collection
Array
I/O source
generated values
```

---

# 7. `filter()` ⭐⭐⭐⭐⭐

Used to select elements based on a condition.

```java
List<Integer> numbers =
        Arrays.asList(1, 2, 3, 4, 5, 6);

List<Integer> evenNumbers =
        numbers.stream()
               .filter(n -> n % 2 == 0)
               .collect(Collectors.toList());
```

Result:

```text
[2, 4, 6]
```

Think:

```text
filter → keep/remove elements
```

---

# 8. `map()` ⭐⭐⭐⭐⭐

Used to **transform each element**.

```java
List<String> names =
        Arrays.asList("Ravi", "Amit", "Raj");

List<Integer> lengths =
        names.stream()
             .map(String::length)
             .collect(Collectors.toList());
```

Result:

```text
[4, 4, 3]
```

Think:

```text
map → one element becomes another element
```

For example:

```text
Employee → Employee name
String → length
Product → price
```

---

# 9. `flatMap()` ⭐⭐⭐⭐⭐

One of the most important follow-up questions.

Suppose:

```java
List<List<Integer>> numbers =
        Arrays.asList(
            Arrays.asList(1, 2),
            Arrays.asList(3, 4),
            Arrays.asList(5, 6)
        );
```

Using `map()`:

```java
numbers.stream()
       .map(List::stream)
```

gives a:

```text
Stream<Stream<Integer>>
```

We want:

```text
Stream<Integer>
```

So:

```java
List<Integer> result =
        numbers.stream()
               .flatMap(List::stream)
               .collect(Collectors.toList());
```

Result:

```text
[1, 2, 3, 4, 5, 6]
```

### Easy way to remember

```text
map     → transform
flatMap → transform + flatten
```

---

# 10. `sorted()`

```java
List<Integer> numbers =
        Arrays.asList(5, 2, 8, 1, 3);

List<Integer> sorted =
        numbers.stream()
               .sorted()
               .collect(Collectors.toList());
```

Result:

```text
[1, 2, 3, 5, 8]
```

Descending:

```java
numbers.stream()
       .sorted(Comparator.reverseOrder())
       .forEach(System.out::println);
```

For objects:

```java
employees.stream()
         .sorted(
             Comparator.comparing(Employee::getSalary)
                       .reversed()
         )
         .forEach(System.out::println);
```

---

# 11. `distinct()`

Removes duplicates.

```java
List<Integer> numbers =
        Arrays.asList(1, 2, 2, 3, 3, 3);

List<Integer> result =
        numbers.stream()
               .distinct()
               .collect(Collectors.toList());
```

Result:

```text
[1, 2, 3]
```

For custom objects, uniqueness depends on the object's `equals()`/`hashCode()` behavior.

---

# 12. `limit()` and `skip()`

### limit

```java
numbers.stream()
       .limit(3)
       .forEach(System.out::println);
```

Only first 3 elements.

### skip

```java
numbers.stream()
       .skip(3)
       .forEach(System.out::println);
```

Skips first 3.

Useful for things like:

```text
pagination
top N
ignoring first N records
```

---

# 13. `forEach()`

Terminal operation used to consume elements.

```java
numbers.stream()
       .filter(n -> n > 3)
       .forEach(System.out::println);
```

### Interview warning

Don't use `forEach()` when you actually need to **transform** or **collect** data.

Bad style:

```java
List<String> result = new ArrayList<>();

names.stream()
     .forEach(name -> result.add(name.toUpperCase()));
```

Prefer:

```java
List<String> result =
        names.stream()
             .map(String::toUpperCase)
             .collect(Collectors.toList());
```

---

# 14. `reduce()` ⭐⭐⭐⭐

Used to combine stream elements into a single result.

Sum:

```java
List<Integer> numbers =
        Arrays.asList(1, 2, 3, 4, 5);

int sum =
        numbers.stream()
               .reduce(0, (a, b) -> a + b);
```

Result:

```text
15
```

Can be shortened:

```java
int sum =
        numbers.stream()
               .reduce(0, Integer::sum);
```

Conceptually:

```text
1 + 2 → 3
3 + 3 → 6
6 + 4 → 10
10 + 5 → 15
```

### Interview question

**`reduce()` vs `collect()`?**

`reduce()` is generally used to combine elements into a single value.

`collect()` is designed for **mutable reduction into a result container**, such as a List, Set, or Map.

---

# 15. `collect()`

Very commonly used.

```java
List<String> result =
        names.stream()
             .filter(name -> name.startsWith("R"))
             .collect(Collectors.toList());
```

You can collect into:

```text
List
Set
Map
String
custom result
```

---

# 16. Intermediate vs Terminal Operations ⭐⭐⭐⭐⭐

This is an important conceptual question.

### Intermediate operations

Return another Stream.

Examples:

```text
filter()
map()
flatMap()
sorted()
distinct()
limit()
skip()
```

Example:

```java
stream.filter(...).map(...).sorted(...)
```

### Terminal operations

Produce the final result or side effect.

Examples:

```text
forEach()
collect()
reduce()
count()
min()
max()
findFirst()
findAny()
anyMatch()
allMatch()
noneMatch()
```

### Key rule

A Stream pipeline generally needs a **terminal operation** to trigger processing.

---

# 17. Lazy Evaluation ⭐⭐⭐⭐⭐

Streams use lazy evaluation for intermediate operations.

Example:

```java
List<Integer> numbers =
        Arrays.asList(1, 2, 3, 4, 5);

numbers.stream()
       .filter(n -> {
           System.out.println("filter: " + n);
           return n > 3;
       })
       .map(n -> {
           System.out.println("map: " + n);
           return n * 2;
       })
       .collect(Collectors.toList());
```

The intermediate operations don't execute when the pipeline is merely constructed.

They execute when:

```java
collect()
```

runs.

### Why is laziness useful?

It allows the Stream implementation to:

* avoid unnecessary work
* combine operations
* short-circuit certain pipelines

For example:

```java
numbers.stream()
       .filter(n -> n > 3)
       .findFirst();
```

doesn't necessarily process every element.

---

# 18. Stream vs Collection ⭐⭐⭐

This is a very common interview question.

| Collection                                 | Stream                                                |
| ------------------------------------------ | ----------------------------------------------------- |
| Stores data                                | Processes data                                        |
| Data structure                             | Processing abstraction                                |
| Can be traversed repeatedly                | A stream is generally single-use                      |
| Eager                                      | Intermediate operations are lazy                      |
| Supports adding/removing depending on type | Doesn't modify the source by normal stream operations |

Example:

```java
List<Integer> numbers =
        Arrays.asList(1, 2, 3);
```

Collection stores:

```text
1, 2, 3
```

Stream processes:

```text
filter → map → sort → collect
```

### Important

A Stream generally does **not modify the source collection**.

```java
List<Integer> numbers =
        new ArrayList<>(Arrays.asList(1, 2, 3));

List<Integer> doubled =
        numbers.stream()
               .map(n -> n * 2)
               .collect(Collectors.toList());
```

Original:

```text
[1, 2, 3]
```

Result:

```text
[2, 4, 6]
```

---

# 19. `Collectors.toList()`

Classic:

```java
List<Integer> result =
        numbers.stream()
               .filter(n -> n % 2 == 0)
               .collect(Collectors.toList());
```

Modern Java also has:

```java
List<Integer> result =
        numbers.stream()
               .filter(n -> n % 2 == 0)
               .toList();
```

Be aware of the mutability characteristics of the returned list when choosing between APIs; don't blindly assume every collected list is freely mutable.

---

# 20. `groupingBy()` ⭐⭐⭐⭐⭐

This is **very important for interviews**.

Suppose:

```java
class Employee {
    String name;
    String department;
}
```

We want:

```text
IT → [Ravi, Amit]
HR → [Raj, Neha]
```

Use:

```java
Map<String, List<Employee>> result =
        employees.stream()
                 .collect(
                     Collectors.groupingBy(
                         Employee::getDepartment
                     )
                 );
```

### Another example

Group employees by department and count them:

```java
Map<String, Long> count =
        employees.stream()
                 .collect(
                     Collectors.groupingBy(
                         Employee::getDepartment,
                         Collectors.counting()
                     )
                 );
```

Result conceptually:

```text
IT → 5
HR → 3
Finance → 7
```

---

# 21. `partitioningBy()`

Partitions data into exactly **two groups** based on a boolean condition.

```java
Map<Boolean, List<Integer>> result =
        numbers.stream()
               .collect(
                   Collectors.partitioningBy(
                       n -> n % 2 == 0
                   )
               );
```

Conceptually:

```text
true  → even numbers
false → odd numbers
```

### Difference

```text
groupingBy     → potentially many groups
partitioningBy → exactly two groups
```

---

# 22. `joining()`

Useful for combining Strings.

```java
List<String> names =
        Arrays.asList("Ravi", "Amit", "Raj");

String result =
        names.stream()
             .collect(Collectors.joining(", "));
```

Result:

```text
Ravi, Amit, Raj
```

Can also provide prefix/suffix:

```java
String result =
        names.stream()
             .collect(
                 Collectors.joining(
                     ", ",
                     "[",
                     "]"
                 )
             );
```

Result:

```text
[Ravi, Amit, Raj]
```

---

# 23. Other Important Collectors

### Counting

```java
long count =
        employees.stream()
                 .collect(Collectors.counting());
```

Usually you'd simply use:

```java
long count = employees.stream().count();
```

But `counting()` becomes useful inside collectors such as `groupingBy()`.

---

### `mapping()`

Example:

```java
Map<String, List<String>> namesByDepartment =
        employees.stream()
                 .collect(
                     Collectors.groupingBy(
                         Employee::getDepartment,
                         Collectors.mapping(
                             Employee::getName,
                             Collectors.toList()
                         )
                     )
                 );
```

Result:

```text
IT → [Ravi, Amit]
HR → [Raj, Neha]
```

---

### `summarizingInt()`

```java
IntSummaryStatistics stats =
        employees.stream()
                 .collect(
                     Collectors.summarizingInt(
                         Employee::getSalary
                     )
                 );
```

You can obtain:

```java
stats.getCount();
stats.getSum();
stats.getMin();
stats.getMax();
stats.getAverage();
```

Very useful when an interviewer asks for multiple aggregate statistics.

---

# 24. Optional ⭐⭐⭐⭐⭐

`Optional` represents a value that **may or may not be present**.

Instead of:

```java
Employee employee = findEmployee(id);

if (employee != null) {
    System.out.println(employee.getName());
}
```

you can expose:

```java
Optional<Employee> employee =
        findEmployee(id);
```

Then:

```java
employee.ifPresent(
        e -> System.out.println(e.getName())
);
```

### Creating Optional

```java
Optional<String> value =
        Optional.of("Java");
```

For possibly-null value:

```java
Optional<String> value =
        Optional.ofNullable(name);
```

Empty:

```java
Optional<String> value =
        Optional.empty();
```

---

# 25. Optional `map()` vs `flatMap()` ⭐⭐⭐⭐

Suppose:

```java
Optional<Employee> employee;
```

and:

```java
employee.map(Employee::getName);
```

produces:

```text
Optional<String>
```

If the mapping function itself returns an Optional:

```java
Optional<Address> getAddress();
```

then:

```java
employee.flatMap(Employee::getAddress);
```

prevents nested:

```text
Optional<Optional<Address>>
```

Think:

```text
Optional.map     → transform
Optional.flatMap → transform + flatten Optional
```

Same fundamental idea as Stream `flatMap()`.

---

# 26. Common Optional Mistakes ⭐⭐⭐

### Don't do this:

```java
Optional<String> name =
        Optional.ofNullable(employee.getName());

if (name.isPresent()) {
    System.out.println(name.get());
}
```

It's not necessarily wrong, but often defeats the purpose of Optional's fluent APIs.

Better:

```java
name.ifPresent(System.out::println);
```

### Dangerous:

```java
optional.get();
```

without checking presence.

Prefer:

```java
optional.orElse("Unknown");
```

or:

```java
optional.orElseGet(() -> expensiveDefault());
```

or:

```java
optional.orElseThrow(
    () -> new RuntimeException("Not found")
);
```

### Very important: `orElse()` vs `orElseGet()`

```java
optional.orElse(createDefault());
```

The argument to `orElse()` is evaluated even if the Optional contains a value.

With:

```java
optional.orElseGet(() -> createDefault());
```

the supplier is invoked only when the Optional is empty.

This is a **good interview follow-up**.

---

# 27. Parallel Streams ⭐⭐⭐⭐

You can process a stream in parallel:

```java
numbers.parallelStream()
       .filter(n -> n % 2 == 0)
       .forEach(System.out::println);
```

But don't assume:

> "parallelStream() is always faster."

It depends on:

* dataset size
* CPU availability
* operation cost
* workload characteristics
* ordering requirements
* overhead of parallelization

### Danger

Avoid shared mutable state:

```java
List<Integer> result =
        new ArrayList<>();

numbers.parallelStream()
       .forEach(result::add);
```

This is unsafe because `ArrayList` isn't designed for concurrent mutation.

Prefer:

```java
List<Integer> result =
        numbers.parallelStream()
               .filter(n -> n % 2 == 0)
               .collect(Collectors.toList());
```

Even then, use parallel streams only when there's a real performance reason.

---

# 🔥 Common Java 8 Interview Coding Questions

These are the ones I'd particularly practice for your 3-year interview.

---

## 1. Find even numbers

```java
numbers.stream()
       .filter(n -> n % 2 == 0)
       .forEach(System.out::println);
```

---

## 2. Find numbers greater than 10

```java
numbers.stream()
       .filter(n -> n > 10)
       .collect(Collectors.toList());
```

---

## 3. Convert Strings to uppercase

```java
names.stream()
     .map(String::toUpperCase)
     .collect(Collectors.toList());
```

---

## 4. Find maximum number

```java
int max =
        numbers.stream()
               .max(Integer::compareTo)
               .orElseThrow();
```

---

## 5. Find minimum

```java
int min =
        numbers.stream()
               .min(Integer::compareTo)
               .orElseThrow();
```

---

## 6. Find sum

```java
int sum =
        numbers.stream()
               .mapToInt(Integer::intValue)
               .sum();
```

---

## 7. Count elements

```java
long count =
        numbers.stream()
               .count();
```

---

## 8. Find duplicate elements

```java
Set<Integer> seen = new HashSet<>();

Set<Integer> duplicates =
        numbers.stream()
               .filter(n -> !seen.add(n))
               .collect(Collectors.toSet());
```

---

## 9. Find first element

```java
Optional<Integer> first =
        numbers.stream()
               .findFirst();
```

---

## 10. Find first element greater than 10

```java
Optional<Integer> result =
        numbers.stream()
               .filter(n -> n > 10)
               .findFirst();
```

---

## 11. Check whether ANY element matches

```java
boolean exists =
        numbers.stream()
               .anyMatch(n -> n > 100);
```

---

## 12. Check whether ALL elements match

```java
boolean allPositive =
        numbers.stream()
               .allMatch(n -> n > 0);
```

---

## 13. Check whether NONE match

```java
boolean noneNegative =
        numbers.stream()
               .noneMatch(n -> n < 0);
```

---

## 14. Sort employees by salary

```java
employees.stream()
         .sorted(
             Comparator.comparingInt(
                 Employee::getSalary
             )
         )
         .collect(Collectors.toList());
```

Descending:

```java
employees.stream()
         .sorted(
             Comparator.comparingInt(
                 Employee::getSalary
             ).reversed()
         )
         .collect(Collectors.toList());
```

---

## 15. Find the second-highest salary ⭐⭐⭐⭐⭐

```java
Optional<Integer> secondHighest =
        employees.stream()
                 .map(Employee::getSalary)
                 .distinct()
                 .sorted(Comparator.reverseOrder())
                 .skip(1)
                 .findFirst();
```

This is an excellent interview problem because it combines:

```text
map
distinct
sorted
skip
findFirst
Optional
```

---

# 🧠 Java 8 Interview Traps

### ❌ "Stream modifies the original collection."

Generally false.

Stream operations normally produce results without modifying the source.

---

### ❌ "A Stream can be reused."

No.

```java
Stream<Integer> stream =
        numbers.stream();

stream.count();

stream.forEach(System.out::println); // ❌
```

A stream is consumed after a terminal operation.

---

### ❌ "map() filters data."

No.

```text
filter → selects
map    → transforms
```

---

### ❌ "`flatMap()` is just another map."

No.

It is especially useful when each input produces multiple/nested values and you want to flatten them.

---

### ❌ "Parallel streams are always faster."

Definitely not.

---

### ❌ "Optional eliminates all nulls."

No.

It provides an API for explicitly representing potentially absent values. You can still have nulls elsewhere.

---

### ❌ "Functional interface cannot have any other methods."

It can have:

```text
1 abstract method
+ default methods
+ static methods
+ private methods
```

---

# 🎯 The 15 Questions I Would Expect You to Know

Before we move to Stage 4, make sure you can explain these:

1. **What is a lambda expression?**
2. **What is a functional interface?**
3. **Predicate vs Function vs Consumer vs Supplier?**
4. **What is a method reference?**
5. **What is Stream API?**
6. **Stream vs Collection?**
7. **map() vs filter()?**
8. **map() vs flatMap()?**
9. **Intermediate vs terminal operations?**
10. **What is lazy evaluation in Streams?**
11. **reduce() vs collect()?**
12. **groupingBy() vs partitioningBy()?**
13. **What is Optional and why is it used?**
14. **orElse() vs orElseGet()?**
15. **When should you NOT use parallelStream()?**

---

# ⭐ What matters most for your Infosys interview

I'd rank Stage 3 like this:

### 🔴 Master these

```text
Lambda expressions
Functional interfaces
Predicate / Function / Consumer / Supplier
Stream API
filter()
map()
flatMap()
sorted()
collect()
groupingBy()
Optional
map vs flatMap
orElse vs orElseGet
```

### 🟡 Be comfortable with

```text
reduce()
distinct()
limit/skip
findFirst/findAny
anyMatch/allMatch/noneMatch
partitioningBy()
joining()
method references
```

### 🟢 Know conceptually

```text
Parallel streams
Advanced collectors
Type-specific primitive streams
```

---

# 🔗 The big picture

At this point, your first three stages connect nicely:

```text
                    CORE JAVA
                        │
             Classes / Objects / OOP
                        │
                        ▼
                  COLLECTIONS
                        │
              List / Set / Map
                        │
                        ▼
                    JAVA 8
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
          Lambda                Streams
             │                     │
             ▼                     ▼
    Functional Interfaces    map/filter/etc.
                                   │
                                   ▼
                              Collectors
                                   │
                         ┌─────────┴─────────┐
                         ▼                   ▼
                    groupingBy()         Optional
```

And this is particularly relevant to Spring Boot because you'll constantly encounter code that combines **interfaces + dependency injection + collections + lambdas + streams + Optional**.

**Stage 4 will be Memory Management & JVM internals** — Stack vs Heap, JVM memory areas, object lifecycle, references, Garbage Collection, memory leaks, and the kinds of JVM questions a 3-year Java developer should actually be prepared to answer.
