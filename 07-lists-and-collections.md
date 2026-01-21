# Chapter 7: Lists and Collections

## 📚 Learning Objectives

- Understand what collections are and why they're useful
- Master Lists for ordered data
- Use Sets for unique values
- Work with Maps for key-value pairs
- Perform common operations (add, remove, search, iterate)
- Choose the right collection for different situations

## 🌟 Introduction

So far, we've stored single values in variables. But what if you need to store 100 student names? Creating 100 separate variables would be ridiculous! This is where **collections** come in.

Collections are containers that hold multiple values. Think of them like:

- **List** = A numbered list (like a grocery list)
- **Set** = A bag of unique items (no duplicates)
- **Map** = A dictionary (word → definition pairs)

Let's explore how to work with groups of data! 📦

## 📖 Main Content

### Lists (Arrays)

A **List** is an ordered collection of items. Each item has a numbered position (index) starting from 0.

**Creating Lists:**

```dart
void main() {
  // Method 1: Literal syntax (most common)
  List<String> fruits = ['Apple', 'Banana', 'Cherry'];

  // Method 2: Using constructor
  List<int> numbers = List.filled(3, 0);  // [0, 0, 0]

  // Method 3: Empty list that grows
  List<String> names = [];

  // With 'var' (type is inferred)
  var colors = ['Red', 'Green', 'Blue'];

  print(fruits);  // Output: [Apple, Banana, Cherry]
}
```

**Accessing Items by Index:**

```dart
void main() {
  List<String> fruits = ['Apple', 'Banana', 'Cherry', 'Date'];
  //                      [0]      [1]       [2]       [3]

  print(fruits[0]);  // Output: Apple (first item)
  print(fruits[2]);  // Output: Cherry (third item)
  print(fruits[fruits.length - 1]);  // Output: Date (last item)

  // Negative indexing doesn't work in Dart!
  // print(fruits[-1]);  // ❌ Error
}
```

> ⚠️ **Common Pitfall**: Index 0 is the FIRST item, not 1! Trying to access an index that doesn't exist causes an error.

**Modifying Lists:**

```dart
void main() {
  List<String> fruits = ['Apple', 'Banana'];

  // Add items
  fruits.add('Cherry');              // Add to end
  fruits.insert(0, 'Avocado');       // Insert at specific position
  fruits.addAll(['Date', 'Fig']);    // Add multiple items
  print(fruits);  // [Avocado, Apple, Banana, Cherry, Date, Fig]

  // Remove items
  fruits.remove('Banana');           // Remove by value
  fruits.removeAt(0);                // Remove by index
  fruits.removeLast();               // Remove last item
  print(fruits);  // [Apple, Cherry, Date]

  // Update items
  fruits[0] = 'Apricot';             // Change first item
  print(fruits);  // [Apricot, Cherry, Date]

  // Clear all items
  fruits.clear();
  print(fruits);  // []
}
```

**Useful List Properties and Methods:**

```dart
void main() {
  List<int> numbers = [10, 20, 30, 40, 50];

  // Properties
  print(numbers.length);     // 5 - number of items
  print(numbers.isEmpty);    // false
  print(numbers.isNotEmpty); // true
  print(numbers.first);      // 10 - first item
  print(numbers.last);       // 50 - last item

  // Searching
  print(numbers.contains(30));   // true
  print(numbers.indexOf(40));    // 3 (index of value)

  // Sorting
  var unsorted = [5, 2, 8, 1, 9];
  unsorted.sort();
  print(unsorted);  // [1, 2, 5, 8, 9]

  // Reversing
  print(unsorted.reversed.toList());  // [9, 8, 5, 2, 1]

}
```

### Manual equivalents for common List operations

#### contains - Check if a value exists in the list

```dart
void main() {
  List<int> numbers = [5, 2, 8, 1, 9, 4, 7, 6, 3];

  int searchValue = 7;
  bool found = false;

  for (int item in numbers) {
    if (item == searchValue) {
      found = true;
      break;
    }
  }

  print('Does list contain $searchValue? $found');
  // Output: Does list contain 7? true
}
```

#### indexOf - Find the index of a value

```dart
void main() {
  List<int> numbers = [5, 2, 8, 1, 9, 4, 7, 6, 3];

  int findValue = 9;
  int index = -1;

  for (int i = 0; i < numbers.length; i++) {
    if (numbers[i] == findValue) {
      index = i;
      break;
    }
  }

  print('Index of $findValue: $index');
  // Output: Index of 9: 4
}
```

#### selectionSort - Sort the list in ascending order

```dart
void main() {
  List<int> numbers = [5, 2, 8, 1, 9, 4, 7, 6, 3];

  // Create a copy to avoid modifying the original
  var sortedNumbers = List<int>.from(numbers);

  // Selection sort algorithm
  for (int i = 0; i < sortedNumbers.length - 1; i++) {
    int minIdx = i;
    for (int j = i + 1; j < sortedNumbers.length; j++) {
      if (sortedNumbers[j] < sortedNumbers[minIdx]) {
        minIdx = j;
      }
    }
    // Swap elements
    int temp = sortedNumbers[i];
    sortedNumbers[i] = sortedNumbers[minIdx];
    sortedNumbers[minIdx] = temp;
  }

  print('Original: $numbers');
  print('Sorted: $sortedNumbers');
  // Output: Sorted: [1, 2, 3, 4, 5, 6, 7, 8, 9]
}
```

#### reverseList - Reverse the order of elements

```dart
void main() {
  List<int> numbers = [5, 2, 8, 1, 9, 4, 7, 6, 3];

  var reversed = <int>[];

  for (int i = numbers.length - 1; i >= 0; i--) {
    reversed.add(numbers[i]);
  }

  print('Original: $numbers');
  print('Reversed: $reversed');
  // Output: Reversed: [3, 6, 7, 4, 9, 1, 8, 2, 5]
}
```

#### Filter even numbers

```dart
void main() {
  List<int> numbers = [5, 2, 8, 1, 9, 4, 7, 6, 3];

  var evenNumbers = <int>[];

  for (int n in numbers) {
    if (n % 2 == 0) {
      evenNumbers.add(n);
    }
  }

  print('Original: $numbers');
  print('Even numbers: $evenNumbers');
  // Output: Even numbers: [2, 8, 4, 6]
}
```

**Iterating Through Lists:**

```dart
void main() {
  List<String> fruits = ['Apple', 'Banana', 'Cherry'];

  // Method 1: for-in loop (most common)
  for (String fruit in fruits) {
    print(fruit);
  }

  // Method 2: Traditional for loop (when you need index)
  for (int i = 0; i < fruits.length; i++) {
    print('$i: ${fruits[i]}');
  }

  // Method 3: forEach method
  fruits.forEach((fruit) => print(fruit));
}
```

### Sets

A **Set** is a collection of unique items. Duplicates are automatically removed.

```dart
void main() {
  // Creating Sets
  Set<String> colors = {'Red', 'Green', 'Blue'};
  var numbers = <int>{1, 2, 3};  // Set, not Map!

  // Duplicates are ignored
  Set<int> unique = {1, 2, 2, 3, 3, 3};
  print(unique);  // Output: {1, 2, 3}

  // Adding items
  colors.add('Yellow');
  colors.addAll({'Purple', 'Orange'});
  print(colors);  // {Red, Green, Blue, Yellow, Purple, Orange}

  // Adding duplicate - no effect
  colors.add('Red');
  print(colors.length);  // Still 6

  // Removing items
  colors.remove('Yellow');

  // Checking membership
  print(colors.contains('Red'));    // true
  print(colors.contains('Pink'));   // false
}
```

**Set Operations (like math!):**

```dart
void main() {
  Set<int> setA = {1, 2, 3, 4, 5};
  Set<int> setB = {4, 5, 6, 7, 8};

  // Union - all items from both sets
  print(setA.union(setB));         // {1, 2, 3, 4, 5, 6, 7, 8}

  // Intersection - items in both sets
  print(setA.intersection(setB));  // {4, 5}

  // Difference - items in A but not in B
  print(setA.difference(setB));    // {1, 2, 3}
}
```

> 💡 **When to use Set**: Use Set when you need to ensure uniqueness (like unique usernames, tags, or categories).

### Maps (Dictionaries)

A **Map** stores data as key-value pairs. Each key maps to one value.

```dart
void main() {
  // Creating Maps
  Map<String, int> ages = {
    'Alice': 25,
    'Bob': 30,
    'Charlie': 35,
  };

  // Accessing values by key
  print(ages['Alice']);  // Output: 25
  print(ages['Bob']);    // Output: 30

  // Key doesn't exist
  print(ages['David']);  // Output: null
}
```

**Working with Maps:**

```dart
void main() {
  Map<String, String> capitals = {
    'USA': 'Washington D.C.',
    'France': 'Paris',
    'Japan': 'Tokyo',
  };

  // Adding/updating entries
  capitals['Germany'] = 'Berlin';     // Add new
  capitals['France'] = 'Paris City';  // Update existing

  // Removing entries
  capitals.remove('Japan');

  // Checking keys and values
  print(capitals.containsKey('USA'));    // true
  print(capitals.containsValue('Tokyo')); // false

  // Getting all keys and values
  print(capitals.keys);    // (USA, France, Germany)
  print(capitals.values);  // (Washington D.C., Paris City, Berlin)

  // Length
  print(capitals.length);  // 3
}
```

**Iterating Through Maps:**

```dart
void main() {
  Map<String, int> scores = {
    'Alice': 95,
    'Bob': 87,
    'Charlie': 92,
  };

  // Method 1: forEach
  scores.forEach((name, score) {
    print('$name scored $score');
  });

  // Method 2: for-in with entries
  for (var entry in scores.entries) {
    print('${entry.key}: ${entry.value}');
  }

  // Method 3: Loop through keys
  for (String name in scores.keys) {
    print('$name: ${scores[name]}');
  }
}
```

### Choosing the Right Collection

| Use Case                             | Collection | Example                |
| ------------------------------------ | ---------- | ---------------------- |
| Ordered list with duplicates allowed | **List**   | Shopping cart items    |
| Only unique items, no duplicates     | **Set**    | Unique tags, user IDs  |
| Access by key, not position          | **Map**    | Student grades by name |
| Need to access by index              | **List**   | Items at positions     |
| Fast membership checking             | **Set**    | "Is user banned?"      |
| Key-value relationships              | **Map**    | Country → Capital      |

### Practical Examples

**Example 1: Shopping Cart**

```dart
void main() {
  List<Map<String, dynamic>> cart = [];

  // Add items
  cart.add({'name': 'Laptop', 'price': 999.99, 'quantity': 1});
  cart.add({'name': 'Mouse', 'price': 29.99, 'quantity': 2});
  cart.add({'name': 'Keyboard', 'price': 79.99, 'quantity': 1});

  // Calculate total
  double total = 0;
  for (var item in cart) {
    total += item['price'] * item['quantity'];
  }

  print('Cart Total: \$${total.toStringAsFixed(2)}');
  // Output: Cart Total: $1139.96
}
```

**Example 2: Word Frequency Counter**

```dart
void main() {
  String text = 'apple banana apple cherry banana apple';
  List<String> words = text.split(' ');

  Map<String, int> frequency = {};

  for (String word in words) {
    if (frequency.containsKey(word)) {
      frequency[word] = frequency[word]! + 1;
    } else {
      frequency[word] = 1;
    }
  }

  print(frequency);
  // Output: {apple: 3, banana: 2, cherry: 1}
}
```

**Example 3: Remove Duplicates**

```dart
void main() {
  List<int> numbersWithDupes = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4];

  // Convert to Set to remove duplicates, then back to List
  List<int> uniqueNumbers = numbersWithDupes.toSet().toList();

  print(uniqueNumbers);  // Output: [1, 2, 3, 4]
}
```

## 💡 Key Takeaways

- **List**: Ordered collection with index access, allows duplicates
- **Set**: Unordered collection of unique items, no duplicates
- **Map**: Key-value pairs, access by key
- Lists use `[index]`, Maps use `[key]` to access items
- Use `.add()`, `.remove()` to modify collections
- Use `.contains()` to check if an item exists
- Use `for-in` loops to iterate through collections

## 🎯 Exercises

### 🎯 Exercise 1: Average Calculator

**Difficulty**: Beginner

**Task**: Create a list of 5 numbers and calculate their average.

**Solution**:

```dart
void main() {
  List<int> numbers = [85, 90, 78, 92, 88];

  int sum = 0;
  for (int num in numbers) {
    sum += num;
  }

  double average = sum / numbers.length;
  print('Numbers: $numbers');
  print('Average: ${average.toStringAsFixed(2)}');
}
// Output: Average: 86.60
```

---

### 🎯 Exercise 2: Unique Items

**Difficulty**: Beginner

**Task**: Given a list with duplicates, create a new list with only unique items.

**Solution**:

```dart
void main() {
  List<String> items = ['apple', 'banana', 'apple', 'cherry', 'banana', 'date'];

  Set<String> uniqueSet = items.toSet();
  List<String> uniqueList = uniqueSet.toList();

  print('Original: $items');
  print('Unique: $uniqueList');
}
```

---

### 🎯 Exercise 3: Phone Book

**Difficulty**: Intermediate

**Task**: Create a simple phone book using a Map that stores names and phone numbers.

**Solution**:

```dart
void main() {
  Map<String, String> phoneBook = {};

  // Add contacts
  phoneBook['Alice'] = '555-1234';
  phoneBook['Bob'] = '555-5678';
  phoneBook['Charlie'] = '555-9012';

  // Look up a contact
  String? alicePhone = phoneBook['Alice'];
  print('Alice\'s number: $alicePhone');

  // Check if contact exists
  String searchName = 'David';
  if (phoneBook.containsKey(searchName)) {
    print('$searchName: ${phoneBook[searchName]}');
  } else {
    print('$searchName not found in phone book.');
  }

  // Print all contacts
  print('\nAll Contacts:');
  phoneBook.forEach((name, phone) {
    print('$name: $phone');
  });
}
```

---

### 🎯 Exercise 4: List Operations

**Difficulty**: Intermediate

**Task**: Given a list of numbers, find and print:

- The smallest number
- The largest number
- All even numbers

**Solution**:

```dart
void main() {
  List<int> numbers = [23, 8, 15, 42, 7, 36, 19, 50];

  // Find smallest
  int smallest = numbers.first;
  for (int num in numbers) {
    if (num < smallest) smallest = num;
  }

  // Find largest
  int largest = numbers.first;
  for (int num in numbers) {
    if (num > largest) largest = num;
  }

  // Find even numbers
  List<int> evens = numbers.where((n) => n % 2 == 0).toList();

  print('Numbers: $numbers');
  print('Smallest: $smallest');
  print('Largest: $largest');
  print('Even numbers: $evens');
}
```

---

### 🎯 Exercise 5: Student Grades

**Difficulty**: Intermediate

**Task**: Create a Map of students and their grades, then find:

- The student with the highest grade
- The average grade

**Solution**:

```dart
void main() {
  Map<String, int> grades = {
    'Alice': 92,
    'Bob': 85,
    'Charlie': 78,
    'Diana': 95,
    'Edward': 88,
  };

  // Find highest grade
  String topStudent = grades.keys.first;
  int highestGrade = grades.values.first;

  grades.forEach((student, grade) {
    if (grade > highestGrade) {
      highestGrade = grade;
      topStudent = student;
    }
  });

  // Calculate average
  int total = 0;
  for (int grade in grades.values) {
    total += grade;
  }
  double average = total / grades.length;

  print('Top Student: $topStudent with $highestGrade');
  print('Class Average: ${average.toStringAsFixed(2)}');
}
// Output:
// Top Student: Diana with 95
// Class Average: 87.60
```

---

## 🚀 What's Next?

You've conquered collections! 🎉

In the next chapter, **Classes and Objects**, you'll learn about Object-Oriented Programming (OOP). This is where you create your own custom types to model real-world things!

---

📖 Previous: [Functions](06-functions.md) | Next: [Classes and Objects](08-classes-and-objects.md) ➡️
