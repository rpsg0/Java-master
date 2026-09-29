Absolutely. Let's do **Stage 2 — Java Collections Framework** the same way we did Stage 1, but with a stronger **3-year-experience interview focus**.

The goal isn't to memorize 50 definitions. You should be able to answer:

> **"Which collection would you choose here, why, how does it work internally, and what are its trade-offs?"**

---

# 🚀 Stage 2 — Java Collections Framework

## 1. What is the Collections Framework?

The Java Collections Framework is a set of **interfaces, classes, and algorithms** used to store and manipulate groups of objects.

The core hierarchy looks roughly like this:

```text
                    Iterable
                       |
                   Collection
                  /    |     \
                 /     |      \
              List     Set    Queue
               |        |       |
          ArrayList   HashSet   PriorityQueue
          LinkedList  TreeSet   Deque
          Vector      LinkedHashSet
```

`Map` is separate:

```text
Map
 |
 +-- HashMap
 +-- LinkedHashMap
 +-- TreeMap
 +-- Hashtable
 +-- ConcurrentHashMap
```

### Interview point ⭐

A common mistake is saying:

> "Map is a Collection."

It isn't.

`Map` is part of the Collections Framework, but it **does not extend `Collection`**.

---

# 2. `Collection` vs `Collections` vs `Map`

These names confuse candidates.

### `Collection`

An interface.

```java
Collection<String> names = new ArrayList<>();
```

### `Collections`

A utility class containing static methods.

```java
Collections.sort(names);
Collections.reverse(names);
Collections.shuffle(names);
```

### `Map`

Stores key-value pairs.

```java
Map<Integer, String> employees = new HashMap<>();

employees.put(101, "Ravi");
employees.put(102, "Amit");
```

Think:

```text
Collection → interface
Collections → utility class
Map        → key-value data structure/interface
```

---

# 3. Iterable and Iterator

## Iterable

`Iterable` allows an object to be traversed.

That's why you can write:

```java
List<String> names = List.of("Ravi", "Amit", "Raj");

for (String name : names) {
    System.out.println(name);
}
```

The enhanced `for` loop works with objects implementing `Iterable`.

---

## Iterator

You can explicitly iterate:

```java
Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {
    String name = iterator.next();
    System.out.println(name);
}
```

### Removing safely

```java
Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {
    String name = iterator.next();

    if (name.equals("Amit")) {
        iterator.remove();
    }
}
```

This is important because directly modifying a collection while iterating can cause:

```text
ConcurrentModificationException
```

We'll come back to this.

---

# 4. List vs Set vs Map ⭐⭐⭐

This is fundamental.

| Feature    | List                      | Set                       | Map                       |
| ---------- | ------------------------- | ------------------------- | ------------------------- |
| Stores     | Elements                  | Unique elements           | Key-value pairs           |
| Duplicates | Allowed                   | Generally not             | Keys unique               |
| Ordering   | Depends on implementation | Depends on implementation | Depends on implementation |
| Access     | Index-based               | Usually no index          | Key-based                 |
| Example    | ArrayList                 | HashSet                   | HashMap                   |

### List

```java
List<String> names = new ArrayList<>();

names.add("Ravi");
names.add("Ravi");
names.add("Amit");
```

Result:

```text
[Ravi, Ravi, Amit]
```

Duplicates allowed.

### Set

```java
Set<String> names = new HashSet<>();

names.add("Ravi");
names.add("Ravi");
names.add("Amit");
```

Result conceptually:

```text
[Ravi, Amit]
```

### Map

```java
Map<Integer, String> employees = new HashMap<>();

employees.put(101, "Ravi");
employees.put(102, "Amit");
```

---

# 5. When to use List, Set and Map?

Interview scenario:

> "I need to store customer IDs and duplicates aren't allowed."

Use:

```java
Set<Long> customerIds = new HashSet<>();
```

---

> "I need to preserve the order in which customer IDs were added."

Use:

```java
Set<Long> customerIds = new LinkedHashSet<>();
```

---

> "I need to quickly find a customer by customer ID."

Use:

```java
Map<Long, Customer> customers = new HashMap<>();
```

---

> "I need elements in sorted order."

Potentially:

```java
Set<Integer> numbers = new TreeSet<>();
```

or a suitable sorted `List`.

The important interview skill is **choosing based on requirements**, not memorizing one collection.

---

# 6. ArrayList ⭐⭐⭐

`ArrayList` is one of the most frequently used Java collections.

```java
List<String> names = new ArrayList<>();

names.add("Ravi");
names.add("Amit");
names.add("Raj");

System.out.println(names.get(1));
```

Output:

```text
Amit
```

Internally, `ArrayList` uses a **resizable array**.

Conceptually:

```text
ArrayList
    |
    v
[10][20][30][40][  ][  ][  ]
```

When capacity becomes insufficient, it creates a larger array and copies elements.

### Complexity

| Operation     | Typical complexity |
| ------------- | -----------------: |
| `get(index)`  |               O(1) |
| `set(index)`  |               O(1) |
| Add at end    |     Amortized O(1) |
| Insert middle |               O(n) |
| Remove middle |               O(n) |
| Search        |               O(n) |

### Why is `get()` O(1)?

Because arrays support direct index access.

```java
list.get(500);
```

doesn't require walking through 500 elements.

---

# 7. ArrayList Internal Working

Consider:

```java
List<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);
```

Conceptually:

```text
Internal array

index
 0     1     2
[10]  [20]  [30]
```

Now:

```java
numbers.add(1, 15);
```

Elements need to shift:

```text
Before:
[10] [20] [30]

After:
[10] [15] [20] [30]
       ↑
     inserted
```

Therefore insertion in the middle is O(n).

### Interview question

**Why is ArrayList generally preferred over LinkedList?**

For many general-purpose use cases, `ArrayList` has better cache locality, O(1) random access, and lower per-element memory overhead. `LinkedList` only has an advantage for certain insertion/removal patterns when you already have the relevant node/iterator position.

---

# 8. LinkedList

`LinkedList` implements both:

```text
List
Deque
```

Internally, it is a **doubly linked list**.

Conceptually:

```text
null
 ↓
[10] ⇄ [20] ⇄ [30]
                  ↓
                 null
```

Each node contains:

```text
previous
value
next
```

Example:

```java
LinkedList<String> list = new LinkedList<>();

list.add("A");
list.add("B");
list.addFirst("Start");
list.addLast("End");
```

---

# 9. ArrayList vs LinkedList ⭐⭐⭐

| Feature              | ArrayList      | LinkedList                                       |
| -------------------- | -------------- | ------------------------------------------------ |
| Internal structure   | Dynamic array  | Doubly linked list                               |
| Random access        | O(1)           | O(n)                                             |
| Add at end           | Amortized O(1) | O(1)                                             |
| Insert/remove middle | O(n)           | O(n) to locate position; O(1) once node is known |
| Memory               | Lower          | Higher                                           |
| Cache locality       | Better         | Worse                                            |

### Interview trap

Don't say:

> "LinkedList insertion is always O(1)."

That's incomplete.

If you have to first find position 5000:

```java
list.add(5000, value);
```

finding the position takes O(n).

Only the actual link modification is O(1) once the node is known.

---

# 10. Vector and Stack

`Vector` is an older synchronized dynamic-array implementation.

```java
Vector<Integer> numbers = new Vector<>();
```

It is generally not preferred for new code.

### Stack

```java
Stack<Integer> stack = new Stack<>();

stack.push(10);
stack.push(20);

System.out.println(stack.pop());
```

Output:

```text
20
```

For modern Java, `Deque`/`ArrayDeque` is generally preferred for stack behavior:

```java
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);
stack.push(20);

System.out.println(stack.pop());
```

---

# 11. CopyOnWriteArrayList

This is a specialized thread-safe List.

```java
List<String> names = new CopyOnWriteArrayList<>();
```

When modifying the list, a new underlying array is created.

Conceptually:

```text
Read → existing array

Write → copy array → modify copy → replace reference
```

Excellent when:

```text
Reads >> Writes
```

For example, a collection of listeners/subscribers that is read frequently but rarely modified.

### Interview question

> Why would you use CopyOnWriteArrayList?

Because it provides safe iteration without requiring conventional synchronization for readers, making it useful for **read-heavy, write-light workloads**.

We'll revisit this when discussing concurrency.

---

# 12. HashSet ⭐⭐⭐

`HashSet` stores unique elements.

```java
Set<String> names = new HashSet<>();

names.add("Ravi");
names.add("Amit");
names.add("Ravi");

System.out.println(names.size());
```

Output:

```text
2
```

Internally, `HashSet` is implemented using a `HashMap`.

Conceptually:

```text
HashSet
   ↓
HashMap
   ↓
key = element
value = dummy object
```

That's a very useful interview fact.

---

# 13. HashSet Internal Working

When you do:

```java
set.add(employee);
```

Java uses the object's:

```java
hashCode()
```

and then:

```java
equals()
```

to determine uniqueness.

Suppose:

```java
Employee e1 = new Employee(101);
Employee e2 = new Employee(101);
```

If:

```java
e1.equals(e2) == true
```

and their hash codes are equal, the Set treats them as duplicates.

### Interview connection

```text
HashSet
   ↓
hashCode()
   ↓
bucket
   ↓
equals()
   ↓
uniqueness
```

---

# 14. LinkedHashSet

`LinkedHashSet` provides:

**uniqueness + insertion order**

```java
Set<String> names = new LinkedHashSet<>();

names.add("Ravi");
names.add("Amit");
names.add("Raj");

System.out.println(names);
```

Output order:

```text
[Ravi, Amit, Raj]
```

Useful when you want Set semantics but need predictable insertion-order iteration.

---

# 15. TreeSet

`TreeSet` maintains elements in sorted order.

```java
Set<Integer> numbers = new TreeSet<>();

numbers.add(50);
numbers.add(10);
numbers.add(30);

System.out.println(numbers);
```

Output:

```text
[10, 30, 50]
```

Typical operations are O(log n).

It uses a tree-based structure, specifically a balanced search tree implementation.

### Important

Elements must have an ordering, either through:

```java
Comparable
```

or:

```java
Comparator
```

---

# 16. HashSet vs LinkedHashSet vs TreeSet ⭐⭐⭐

|                    | HashSet                       | LinkedHashSet                | TreeSet                                             |
| ------------------ | ----------------------------- | ---------------------------- | --------------------------------------------------- |
| Duplicates         | No                            | No                           | No                                                  |
| Order              | No guaranteed encounter order | Insertion order              | Sorted                                              |
| Typical add/search | O(1)                          | O(1)                         | O(log n)                                            |
| Null               | Allows one null               | Allows one null              | Generally doesn't allow null in natural-order usage |
| Use when           | Uniqueness                    | Uniqueness + insertion order | Uniqueness + sorting                                |

---

# 17. HashMap ⭐⭐⭐⭐⭐

This is probably the **single most important Collection topic** for your interview.

```java
Map<Integer, String> employees = new HashMap<>();

employees.put(101, "Ravi");
employees.put(102, "Amit");

System.out.println(employees.get(101));
```

Output:

```text
Ravi
```

A Map stores:

```text
Key → Value
```

Keys are unique.

```java
map.put(101, "Ravi");
map.put(101, "Amit");
```

The second `put()` replaces the value associated with key `101`.

---

# 18. HashMap Internal Working ⭐⭐⭐⭐⭐

Suppose:

```java
map.put("Ravi", 100);
```

Conceptually:

```text
"Ravi"
   ↓
hashCode()
   ↓
hash calculation
   ↓
bucket index
   ↓
store key-value node
```

A simplified bucket structure:

```text
Bucket 0 → null

Bucket 1 → [key,value]

Bucket 2 → [key,value] → [key,value]

Bucket 3 → null
```

If two keys map to the same bucket, that's a **collision**.

Java handles collisions using nodes, and in sufficiently large collision chains Java can treeify a bucket under the relevant conditions.

### Getting a value

```java
map.get("Ravi");
```

Conceptually:

```text
Ravi
 ↓
hashCode()
 ↓
bucket
 ↓
compare hash/key
 ↓
equals()
 ↓
value
```

---

# 19. HashMap Collision

Two different keys can have the same hash code or map to the same bucket.

```text
Key A ──hash──→ Bucket 5
Key B ──hash──→ Bucket 5
```

They can coexist.

Java then uses equality checks to distinguish the keys.

### Important interview distinction

**Same hash code does NOT mean objects are equal.**

It is perfectly valid for:

```text
a.hashCode() == b.hashCode()
```

while:

```text
!a.equals(b)
```

But if:

```text
a.equals(b) == true
```

then they **must** have the same hash code.

---

# 20. equals() + hashCode() + HashMap ⭐⭐⭐⭐⭐

This is a classic interview scenario.

```java
class Employee {

    private int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;

        if (!(obj instanceof Employee)) return false;

        Employee other = (Employee) obj;

        return id == other.id;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(id);
    }
}
```

Now:

```java
Map<Employee, String> map = new HashMap<>();

map.put(new Employee(101), "Ravi");

System.out.println(
    map.get(new Employee(101))
);
```

This can return:

```text
Ravi
```

because the two Employee objects are logically equal and have consistent hash codes.

### What if you override `equals()` but not `hashCode()`?

You can get surprising behavior because logically equal objects may end up in different hash buckets.

**Interview answer:**

> Whenever we override `equals()`, we must maintain the hashCode contract: equal objects must have equal hash codes.

---

# 21. HashMap Capacity, Load Factor & Resizing

Important terms:

### Capacity

Number of buckets available internally.

### Load factor

Controls when the map should resize.

The commonly used default load factor is:

```text
0.75
```

Conceptually:

```text
threshold = capacity × load factor
```

Once the threshold is crossed, the HashMap resizes.

Example:

```text
capacity = 16
load factor = 0.75

threshold = 12
```

When resizing occurs, the table grows and entries are redistributed according to the new table size.

### Interview question

> Why not use load factor 1.0?

A higher load factor can reduce memory overhead but generally increases collision likelihood and can hurt lookup performance. A lower one can improve distribution at the cost of more memory.

---

# 22. LinkedHashMap

`LinkedHashMap` maintains predictable iteration order.

```java
Map<Integer, String> map = new LinkedHashMap<>();

map.put(3, "C");
map.put(1, "A");
map.put(2, "B");

System.out.println(map);
```

Insertion-order iteration gives:

```text
{3=C, 1=A, 2=B}
```

### Special feature

It can also maintain **access order**.

This makes it useful for implementing an LRU-style cache.

Example:

```java
LinkedHashMap<Integer, String> cache =
        new LinkedHashMap<>(16, 0.75f, true);
```

The third argument:

```java
true
```

means access-order mode.

---

# 23. TreeMap

`TreeMap` maintains keys in sorted order.

```java
Map<Integer, String> employees = new TreeMap<>();

employees.put(103, "Raj");
employees.put(101, "Ravi");
employees.put(102, "Amit");

System.out.println(employees);
```

Output:

```text
{101=Ravi, 102=Amit, 103=Raj}
```

Typical operations:

```text
put     → O(log n)
get     → O(log n)
remove  → O(log n)
```

Useful when you need **sorted keys or range/navigation operations**.

---

# 24. HashMap vs LinkedHashMap vs TreeMap ⭐⭐⭐

|             | HashMap                       | LinkedHashMap                  | TreeMap                                        |
| ----------- | ----------------------------- | ------------------------------ | ---------------------------------------------- |
| Ordering    | No guaranteed encounter order | Insertion/access order         | Sorted by key                                  |
| Typical get | O(1)                          | O(1)                           | O(log n)                                       |
| Null key    | One null key                  | One null key                   | Natural ordering generally doesn't permit null |
| Use case    | Fast lookup                   | Lookup + predictable order/LRU | Sorted/range-based access                      |

### Interview scenario

> "I need employee records sorted by employee ID."

Potential answer:

```java
TreeMap<Integer, Employee>
```

> "I need fast lookup by ID."

```java
HashMap<Integer, Employee>
```

> "I need insertion order."

```java
LinkedHashMap<Integer, Employee>
```

---

# 25. Hashtable

`Hashtable` is an old synchronized Map implementation.

```java
Hashtable<Integer, String> table = new Hashtable<>();

table.put(1, "Ravi");
```

Important differences:

* Synchronized
* Legacy class
* Doesn't allow null keys or values
* Usually not preferred for modern concurrent applications

For modern concurrency, `ConcurrentHashMap` is generally more appropriate.

---

# 26. ConcurrentHashMap ⭐⭐⭐⭐

Used when multiple threads access and modify a Map concurrently.

```java
Map<Integer, String> map = new ConcurrentHashMap<>();

map.put(101, "Ravi");
```

It is designed for concurrent access without synchronizing the entire map for ordinary operations.

### Important

Unlike `HashMap`:

```java
ConcurrentHashMap
```

does **not permit null keys or null values**.

### Interview question

> Why not simply use `Collections.synchronizedMap()`?

A synchronized wrapper serializes access through a common lock, whereas `ConcurrentHashMap` is designed specifically for concurrent workloads and can provide substantially better scalability for concurrent access.

---

# 27. Iterator

Basic:

```java
Iterator<String> iterator = list.iterator();

while (iterator.hasNext()) {
    String value = iterator.next();
    System.out.println(value);
}
```

### Why Iterator?

It provides a standard way to traverse collections without exposing their internal representation.

---

# 28. ListIterator

`ListIterator` is specific to Lists and provides more functionality.

```java
List<String> names =
        new ArrayList<>(List.of("A", "B", "C"));

ListIterator<String> iterator =
        names.listIterator();

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

It can move in both directions:

```java
iterator.next();
iterator.previous();
```

It also supports:

```java
add()
remove()
set()
```

---

# 29. Enhanced For Loop

```java
for (String name : names) {
    System.out.println(name);
}
```

For collections, this works through the `Iterable`/iterator mechanism.

Use it when you simply need to traverse.

Use an explicit iterator when you need controlled removal during traversal.

---

# 30. Fail-Fast vs Weakly Consistent Iteration

### Fail-fast

Many ordinary collection iterators detect structural modification and may throw:

```text
ConcurrentModificationException
```

Example:

```java
List<String> names = new ArrayList<>();

names.add("A");
names.add("B");

for (String name : names) {

    if (name.equals("A")) {
        names.remove(name); // ❌
    }
}
```

This can result in `ConcurrentModificationException`.

Correct approach:

```java
Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {

    String name = iterator.next();

    if (name.equals("A")) {
        iterator.remove();
    }
}
```

### Weakly consistent

Concurrent collections such as `ConcurrentHashMap` provide iterators designed for concurrent modification. They don't behave like ordinary fail-fast iterators and may reflect some, all, or none of the modifications made after iteration begins, depending on timing.

---

# 31. ConcurrentModificationException

This usually occurs when you structurally modify a collection while using an iterator that detects such modification.

Wrong:

```java
for (String name : names) {
    names.remove(name);
}
```

Better:

```java
Iterator<String> it = names.iterator();

while (it.hasNext()) {

    if (it.next().equals("Ravi")) {
        it.remove();
    }
}
```

Or use an appropriate collection operation:

```java
names.removeIf(name -> name.equals("Ravi"));
```

---

# 32. Generics ⭐⭐⭐

Generics provide **compile-time type safety**.

Without generics:

```java
List list = new ArrayList();

list.add("Ravi");
list.add(100);
```

Potentially problematic.

With generics:

```java
List<String> names = new ArrayList<>();

names.add("Ravi");
// names.add(100); // ❌
```

Now the compiler catches the error.

---

# 33. Generic Classes & Methods

Generic class:

```java
class Box<T> {

    private T value;

    public void set(T value) {
        this.value = value;
    }

    public T get() {
        return value;
    }
}
```

Usage:

```java
Box<String> box = new Box<>();

box.set("Java");

String value = box.get();
```

Generic method:

```java
public static <T> void print(T value) {
    System.out.println(value);
}
```

---

# 34. Wildcards — `?`, `extends`, `super`

This is one of the more difficult Collection topics.

### Unbounded

```java
List<?> list;
```

Means a List of some unknown type.

You generally can't add arbitrary elements:

```java
// list.add("Java"); // ❌
```

except `null`.

---

### `? extends`

```java
List<? extends Number> numbers;
```

Can represent:

```java
List<Integer>
List<Double>
List<Float>
```

Good for **reading** values as `Number`.

```java
Number n = numbers.get(0);
```

But you generally can't add a Number because the actual subtype is unknown.

---

### `? super`

```java
List<? super Integer> numbers;
```

Can represent:

```java
List<Integer>
List<Number>
List<Object>
```

You can safely add an Integer:

```java
numbers.add(10);
```

But reading gives only `Object` safely.

---

# 35. PECS Principle ⭐⭐⭐

Remember:

> **Producer Extends, Consumer Super**

If a collection **produces** values for you:

```java
List<? extends Number>
```

If a collection **consumes** values from you:

```java
List<? super Integer>
```

Example:

```java
static double sum(List<? extends Number> numbers) {

    double total = 0;

    for (Number n : numbers) {
        total += n.doubleValue();
    }

    return total;
}
```

---

# 36. Type Erasure

Java generics are mainly a compile-time feature.

```java
List<String>
```

and:

```java
List<Integer>
```

are represented without retaining the generic type parameter in the same way at runtime.

Conceptually:

```text
List<String>
      ↓ compile
     List
```

This is called **type erasure**.

### Consequence

You can't normally do:

```java
if (obj instanceof List<String>) {
    // ❌
}
```

because the generic type isn't available for that runtime check.

---

# 37. Comparable

Used when a class defines its **natural ordering**.

```java
class Employee implements Comparable<Employee> {

    private int salary;

    Employee(int salary) {
        this.salary = salary;
    }

    @Override
    public int compareTo(Employee other) {
        return Integer.compare(this.salary, other.salary);
    }
}
```

Now:

```java
Collections.sort(employees);
```

can sort according to salary.

### Think:

```text
Comparable → "How should objects of THIS class naturally be ordered?"
```

---

# 38. Comparator

`Comparator` defines ordering **outside the class**.

```java
Comparator<Employee> bySalary =
        Comparator.comparingInt(Employee::getSalary);
```

Then:

```java
employees.sort(bySalary);
```

You can have multiple comparators:

```java
Comparator<Employee> byName =
        Comparator.comparing(Employee::getName);

Comparator<Employee> bySalary =
        Comparator.comparingInt(Employee::getSalary);
```

---

# 39. Comparable vs Comparator ⭐⭐⭐

| Comparable                   | Comparator                       |
| ---------------------------- | -------------------------------- |
| `java.lang.Comparable`       | `java.util.Comparator`           |
| `compareTo()`                | `compare()`                      |
| Defines natural ordering     | Defines external/custom ordering |
| Class itself implements it   | Separate object/function         |
| Usually one natural ordering | Can define many orderings        |

### Interview scenario

> Employee should naturally sort by ID, but sometimes we need salary or name.

Use:

```text
Comparable → ID
Comparator → salary/name/etc.
```

---

# 40. Sorting Collections

Example:

```java
List<Integer> numbers =
        new ArrayList<>(List.of(5, 1, 4, 2));

Collections.sort(numbers);
```

Or:

```java
numbers.sort(Integer::compareTo);
```

For objects:

```java
employees.sort(
    Comparator.comparing(Employee::getName)
);
```

Multiple fields:

```java
employees.sort(
    Comparator.comparing(Employee::getDepartment)
              .thenComparing(Employee::getSalary)
);
```

---

# 41. Remove Duplicates from a List

Simple approach:

```java
List<Integer> numbers =
        List.of(1, 2, 2, 3, 3, 4);

List<Integer> unique =
        new ArrayList<>(new LinkedHashSet<>(numbers));
```

Result:

```text
[1, 2, 3, 4]
```

Why `LinkedHashSet`?

Because it removes duplicates **while preserving insertion order**.

---

# 42. Find Frequency of Elements

Classic interview question.

```java
List<String> names =
        List.of("A", "B", "A", "C", "B", "A");

Map<String, Integer> frequency = new HashMap<>();

for (String name : names) {
    frequency.put(
        name,
        frequency.getOrDefault(name, 0) + 1
    );
}
```

Result:

```text
A → 3
B → 2
C → 1
```

---

# 43. Find First Non-Repeated Element

A very common interview problem.

```java
String input = "swiss";

Map<Character, Integer> frequency =
        new LinkedHashMap<>();

for (char c : input.toCharArray()) {
    frequency.put(
        c,
        frequency.getOrDefault(c, 0) + 1
    );
}

for (Map.Entry<Character, Integer> entry
        : frequency.entrySet()) {

    if (entry.getValue() == 1) {
        System.out.println(entry.getKey());
        break;
    }
}
```

Output:

```text
w
```

Why `LinkedHashMap`?

Because we need to preserve insertion order.

---

# 44. Find Duplicate Elements

```java
List<Integer> numbers =
        List.of(1, 2, 3, 2, 4, 1, 5);

Set<Integer> seen = new HashSet<>();
Set<Integer> duplicates = new HashSet<>();

for (Integer number : numbers) {

    if (!seen.add(number)) {
        duplicates.add(number);
    }
}

System.out.println(duplicates);
```

Result:

```text
[1, 2]
```

This is a nice interview example of using a Set to exploit uniqueness.

---

# 45. Sort Objects by Multiple Fields

Suppose:

```java
class Employee {
    String name;
    String department;
    int salary;

    // constructors/getters...
}
```

Sort by department and then salary:

```java
employees.sort(
    Comparator.comparing(Employee::getDepartment)
              .thenComparingInt(Employee::getSalary)
);
```

This is much cleaner than writing a large custom comparison method.

---

# 46. Convert List ↔ Set

List → Set:

```java
Set<String> set = new HashSet<>(list);
```

Set → List:

```java
List<String> list = new ArrayList<>(set);
```

Preserve insertion order:

```java
Set<String> set = new LinkedHashSet<>(list);
```

---

# 47. Group Objects Using a Map

Suppose we have:

```java
Employee {
    String name;
    String department;
}
```

We want:

```text
IT → [Ravi, Amit]
HR → [Raj, Neha]
```

Conceptually:

```java
Map<String, List<Employee>> grouped =
        new HashMap<>();

for (Employee employee : employees) {

    grouped
        .computeIfAbsent(
            employee.getDepartment(),
            k -> new ArrayList<>()
        )
        .add(employee);
}
```

This is a very useful real-world collection pattern.

---

# 48. Find Top N Elements

Suppose we need the top 3 salaries.

For a simple approach:

```java
employees.sort(
    Comparator.comparingInt(Employee::getSalary)
              .reversed()
);

List<Employee> top3 =
        employees.subList(
            0,
            Math.min(3, employees.size())
        );
```

For very large datasets, a `PriorityQueue` can often be more efficient because you don't necessarily need to sort everything.

That's an example of how **choosing the right data structure affects algorithm complexity**.

---

# 49. Custom Objects as HashMap Keys ⭐⭐⭐⭐⭐

You can use custom objects as keys:

```java
Map<Employee, String> map = new HashMap<>();
```

But you must properly implement:

```java
equals()
hashCode()
```

And there's another important consideration:

### Don't mutate fields used in hashing while the object is being used as a key.

For example, if:

```java
hashCode()
```

depends on:

```java
employee.id
```

and you change `id` after insertion:

```java
map.put(employee, "Ravi");

employee.setId(200);
```

you can make the entry difficult to retrieve because the object may now hash to a different bucket.

This is a **very good interview follow-up**.

---

# 50. Choosing the Correct Collection ⭐⭐⭐⭐⭐

This is where everything comes together.

### Scenario 1

> I need fast random access.

```java
ArrayList
```

### Scenario 2

> I need unique elements and don't care about order.

```java
HashSet
```

### Scenario 3

> Unique elements + insertion order.

```java
LinkedHashSet
```

### Scenario 4

> Unique + sorted.

```java
TreeSet
```

### Scenario 5

> Key-value lookup.

```java
HashMap
```

### Scenario 6

> Key-value + insertion order.

```java
LinkedHashMap
```

### Scenario 7

> Key-value + sorted keys.

```java
TreeMap
```

### Scenario 8

> Concurrent key-value access.

```java
ConcurrentHashMap
```

### Scenario 9

> Stack behavior.

```java
ArrayDeque
```

### Scenario 10

> Queue where highest/lowest priority should come first.

```java
PriorityQueue
```

---

# 🔥 The Collection Decision Tree

This is worth remembering for interviews:

```text
                    What do I need?
                          |
              +-----------+-----------+
              |                       |
          Key-Value?                 No
              |                       |
             Map                 Duplicates?
              |                       |
       +------+------+            +----+----+
       |      |      |            |         |
     Fast   Ordered Sorted       Yes        No
       |      |      |            |         |
    HashMap Linked  TreeMap      List      Set
             HashMap                       |
                                      +----+----+
                                      |         |
                                  Preserve    Sorted
                                   order        |
                                      |          |
                                LinkedHashSet  TreeSet
```

---

# ⭐ Complexity Cheat Sheet

For typical/general-purpose use:

| Collection    |             Get/Search |    Insert |      Delete | Ordering         |
| ------------- | ---------------------: | --------: | ----------: | ---------------- |
| ArrayList     | O(1) get / O(n) search | O(1)* end | O(n) middle | Insertion        |
| LinkedList    |                   O(n) |    O(1)** |      O(1)** | Insertion        |
| HashSet       |                  O(1)* |     O(1)* |       O(1)* | None guaranteed  |
| LinkedHashSet |                  O(1)* |     O(1)* |       O(1)* | Insertion        |
| TreeSet       |               O(log n) |  O(log n) |    O(log n) | Sorted           |
| HashMap       |                  O(1)* |     O(1)* |       O(1)* | None guaranteed  |
| LinkedHashMap |                  O(1)* |     O(1)* |       O(1)* | Insertion/access |
| TreeMap       |               O(log n) |  O(log n) |    O(log n) | Sorted keys      |

`*` Average/expected case.
`**` Once the relevant position/node is already known.

Don't blindly quote O(1) for HashMap/HashSet—an interviewer may immediately ask **"average or worst case?"**

---

# 🎯 Most Important Interview Questions

For your **3-year Java/Spring Boot profile**, I'd prioritize these:

### 🔴 Must master

1. ArrayList vs LinkedList
2. HashMap internal working
3. HashMap collision
4. `equals()` and `hashCode()`
5. HashMap load factor and resizing
6. HashMap vs Hashtable
7. HashMap vs ConcurrentHashMap
8. HashMap vs LinkedHashMap vs TreeMap
9. HashSet internal implementation
10. HashSet vs LinkedHashSet vs TreeSet
11. Comparable vs Comparator
12. Fail-fast behavior
13. ConcurrentModificationException
14. `? extends` vs `? super`
15. PECS
16. Why Map doesn't extend Collection
17. Choosing the right collection for a scenario

### 🟡 Good to know

18. CopyOnWriteArrayList
19. Vector
20. Stack
21. ListIterator
22. Type erasure
23. PriorityQueue
24. Deque
25. `computeIfAbsent()`, `getOrDefault()`

---

# 🧠 The Interviewer's Favorite Chain

One particularly useful chain to master is:

> **"Explain what happens when I execute `map.put(employee, "Ravi")`."**

A strong 3-year candidate should be able to walk through:

```text
             map.put(key, value)
                     ↓
               key.hashCode()
                     ↓
              hash transformation
                     ↓
               bucket index
                     ↓
          Is bucket empty?
             /             \
           Yes              No
            ↓                ↓
       store node        collision
                             ↓
                       compare keys
                             ↓
                    hash + equals()
                       /         \
                    equal      different
                      ↓             ↓
                  replace       new node
```

Then the interviewer can continue:

> What if the bucket becomes heavily populated?

→ Treeification under the appropriate HashMap conditions.

> What determines resizing?

→ Capacity + load factor / threshold.

> Why do we need `equals()`?

→ To determine logical key equality.

> Why `hashCode()`?

→ To locate the appropriate hash bucket efficiently.

> What happens if `equals()` and `hashCode()` are inconsistent?

→ Hash-based collections can behave incorrectly.

If you can comfortably handle this chain, you're in **very good shape for the Collections portion** of a 3-year Java interview.

---

## 🏁 Stage 2 Completion Checklist

Before we move to Stage 3, you should be able to explain these without looking at notes:

```text
☑ Collection hierarchy
☑ List vs Set vs Map
☑ ArrayList internals
☑ LinkedList
☑ ArrayList vs LinkedList
☑ HashSet internals
☑ HashSet vs LinkedHashSet vs TreeSet
☑ HashMap internals ⭐
☑ HashMap collision ⭐
☑ equals + hashCode ⭐
☑ Load factor + resizing
☑ LinkedHashMap
☑ TreeMap
☑ ConcurrentHashMap
☑ Iterator
☑ Fail-fast behavior
☑ ConcurrentModificationException
☑ Generics
☑ extends / super
☑ PECS
☑ Comparable / Comparator
☑ Collection selection
☑ Common coding problems
```

**One recommendation:** don't worry if HashMap internals, generics wildcards, or concurrent collections feel dense on the first pass. Those are the areas where we should later spend the most time in your **mock interview**, because interviewers can turn a simple question into several follow-ups very quickly.

Next in your roadmap is **Stage 3 — Java 8+**, covering Lambdas, Functional Interfaces, Stream API, Optional, Collectors, method references, and the practical coding questions that commonly combine **Streams + Collections**.
