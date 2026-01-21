# Chapter 2: Variables and Data Types

## 📚 Learning Objectives

- Understand what variables are and why we need them
- Learn to declare variables using different keywords
- Master Dart's basic data types (int, double, String, bool)
- Know when to use `var`, `final`, and `const`
- Follow proper naming conventions

## 🌟 Introduction

In the previous chapter, we wrote our first program that printed a message. But what if you want your program to remember things? What if you want to store someone's name, age, or score in a game?

That's where **variables** come in! Think of variables as labeled containers where you can store information. Just like you might have a box labeled "Photos" to store your pictures, in programming we use variables to store data.

Let's unlock this essential programming concept! 🔓

## 📖 Main Content

### What Are Variables?

A **variable** is like a labeled box that holds a piece of information. The label is the variable's name, and what's inside is its value.

![Variables as Labeled Boxes](images/ch02/variables_boxes.png)

**Real-world analogy**: Imagine your bedroom with different containers:

- A jar labeled "Coins" containing 50 coins
- A folder labeled "Homework" containing your assignments
- A switch labeled "Light" that's either ON or OFF

In programming, we'd represent these as:

```dart
int coins = 50;              // A jar with 50 coins
String homework = 'Math';    // A folder with "Math" inside
bool lightOn = true;         // A switch that's ON
```

### Declaring Variables in Dart

There are several ways to create variables in Dart:

**Method 1: Using `var` (Type Inference)**

```dart
// Dart figures out the type automatically
var name = 'Emma';       // Dart knows this is a String
var age = 16;            // Dart knows this is an int
var price = 9.99;        // Dart knows this is a double

print(name);   // Output: Emma
print(age);    // Output: 16
print(price);  // Output: 9.99
```

**Method 2: Explicit Type Declaration**

```dart
// You specify the type yourself
String name = 'Emma';    // Clearly a text value
int age = 16;            // Clearly a whole number
double price = 9.99;     // Clearly a decimal number

print('$name is $age years old');
// Output: Emma is 16 years old
```

> 💡 **Pro Tip**: Using explicit types makes your code clearer and helps catch errors. It's recommended for beginners!

### Dart's Basic Data Types

Dart has several built-in data types. Here are the ones you'll use most often:

![Data Types Overview](images/ch02/data_types_icons.png)

| Data Type | What It Stores              | Examples                     |
| --------- | --------------------------- | ---------------------------- |
| `int`     | Whole numbers (no decimals) | `42`, `-7`, `1000`, `0`      |
| `double`  | Decimal numbers             | `3.14`, `99.99`, `-0.5`      |
| `String`  | Text (in quotes)            | `'Hello'`, `"Dart"`, `'123'` |
| `bool`    | True or false only          | `true`, `false`              |
| `dynamic` | Any type (flexible)         | Any value                    |

#### int (Integers)

```dart
// Whole numbers - positive, negative, or zero
int age = 25;
int temperature = -5;
int score = 0;
int population = 7900000000;  // Big numbers work too!

print('Your score is $score');
// Output: Your score is 0
```

#### double (Decimal Numbers)

```dart
// Numbers with decimal points
double pi = 3.14159;
double price = 19.99;
double temperature = -2.5;
double percentage = 85.5;

print('Pi is approximately $pi');
// Output: Pi is approximately 3.14159
```

#### String (Text)

```dart
// Text wrapped in single or double quotes
String greeting = 'Hello, World!';
String name = "Alice";
String message = 'She said "Hi!"';  // Mix quotes for special cases

// String concatenation (joining)
String fullGreeting = greeting + ' My name is ' + name;
print(fullGreeting);
// Output: Hello, World! My name is Alice

// String interpolation (inserting variables) - RECOMMENDED!
print('Welcome, $name!');
// Output: Welcome, Alice!
```

> 🎯 **Try This!** Use `$variableName` inside strings to insert variable values. It's cleaner than using `+` to join strings!

#### bool (Boolean)

```dart
// Only two possible values: true or false
bool isLoggedIn = true;
bool hasPermission = false;
bool isGameOver = false;

print('Logged in: $isLoggedIn');
// Output: Logged in: true

// Booleans are often used in conditions
if (isLoggedIn) {
  print('Welcome back!');
}
```

### Type Inference vs Explicit Types

You can let Dart figure out the type, or you can specify it yourself:

```dart
// Type inference - Dart determines the type
var city = 'New York';    // Dart infers: String
var count = 42;           // Dart infers: int

// Explicit types - You specify the type
String country = 'USA';   // Clearly a String
int population = 8400000; // Clearly an int
```

**When to use which?**

| Approach      | Best For                              |
| ------------- | ------------------------------------- |
| `var`         | Quick scripts, when type is obvious   |
| Explicit type | Team projects, complex code, learning |

### Constants: final vs const

Sometimes you have values that should never change. Use `final` or `const` for these:

```dart
// final: Value is set once and can't change
final String username = 'player1';
final birthYear = 2008;

// username = 'player2';  // ❌ ERROR! Can't reassign final

// const: Value must be known at compile time
const double pi = 3.14159;
const int maxScore = 100;

// const must be truly constant
const currentYear = 2024;  // ✅ Fixed value
// const now = DateTime.now();  // ❌ ERROR! Value not known at compile time
```

**Visual Comparison:**

| Keyword | Can Reassign? | When Value is Set | Use Case                 |
| ------- | ------------- | ----------------- | ------------------------ |
| `var`   | ✅ Yes        | Runtime           | Changing values          |
| `final` | ❌ No         | Runtime           | Set once, never changes  |
| `const` | ❌ No         | Compile time      | True constants (like pi) |

> ⚠️ **Common Pitfall**: Trying to reassign a `final` or `const` variable will cause an error. Use regular `var` or explicit types if the value needs to change.

### Naming Conventions

Good variable names make your code readable:

```dart
// ✅ GOOD: camelCase, descriptive names
int studentAge = 18;
String firstName = 'Alice';
bool isRegistered = true;
double accountBalance = 1250.50;

// ❌ BAD: Unclear or wrong style
int x = 18;              // What is x?
String FIRSTNAME = 'Bob'; // Wrong case (this is for constants in some languages)
int student_age = 20;     // Use camelCase, not snake_case
```

**Naming Rules:**

1. Start with a letter or underscore
2. Use only letters, numbers, and underscores
3. Use **camelCase** (first word lowercase, then capitalize each word)
4. Make names descriptive and meaningful
5. Avoid reserved words (like `int`, `class`, `for`)

## 💡 Key Takeaways

- **Variables** store data with a name (label) and value (contents)
- Use `int` for whole numbers, `double` for decimals
- Use `String` for text (always in quotes)
- Use `bool` for true/false values
- `var` lets Dart infer the type; explicit types are clearer
- `final` = set once at runtime; `const` = compile-time constant
- Use **camelCase** for variable names and make them descriptive

## 🎯 Exercises

### 🎯 Exercise 1: Create Your Profile

**Difficulty**: Beginner

**Task**: Create variables to store your personal information and print them.

**Hints**:

- Use appropriate data types for each piece of information
- Use string interpolation to print a nice message

**Solution**:

```dart
void main() {
  String name = 'Alex';
  int age = 20;
  String city = 'London';
  bool isStudent = true;
  double height = 1.75;

  print('My name is $name');
  print('I am $age years old');
  print('I live in $city');
  print('Student status: $isStudent');
  print('My height is $height meters');
}
```

**Explanation**: Each variable uses the appropriate type for its data. String interpolation with `$variableName` makes printing clean and readable.

---

### 🎯 Exercise 2: What's the Type?

**Difficulty**: Beginner

**Task**: For each value below, identify the correct data type (int, double, String, or bool):

1. `"Hello"`
2. `42`
3. `3.14`
4. `true`
5. `'123'`
6. `-17`
7. `0.0`
8. `false`

**Solution**:

1. `"Hello"` → **String** (text in quotes)
2. `42` → **int** (whole number)
3. `3.14` → **double** (decimal number)
4. `true` → **bool** (true/false value)
5. `'123'` → **String** (it's in quotes, so it's text!)
6. `-17` → **int** (negative whole number)
7. `0.0` → **double** (has decimal point)
8. `false` → **bool** (true/false value)

**Explanation**: The key is to look at the format: quotes mean String, decimal point means double, whole numbers are int, and true/false are bool.

---

### 🎯 Exercise 3: Fix the Bugs

**Difficulty**: Beginner

**Task**: This code has 4 errors. Find and fix them!

```dart
void main() {
  int age = 25.5;
  String name = Sarah;
  bool isHappy = 'true';
  final score = 100;
  score = 150;
}
```

**Hints**:

- Check data types match their values
- Strings need quotes
- Think about what `final` means

**Solution**:

```dart
void main() {
  double age = 25.5;      // Fixed: 25.5 is a decimal, use double
  String name = 'Sarah';  // Fixed: Added quotes around Sarah
  bool isHappy = true;    // Fixed: Removed quotes (true is not a String)
  int score = 100;        // Fixed: Changed final to int (we want to reassign)
  score = 150;            // Now this works!
}
```

**Explanation**:

1. `25.5` has a decimal, so it needs `double`, not `int`
2. Text values must be in quotes
3. Boolean `true`/`false` are keywords, not strings
4. `final` variables can't be reassigned

---

### 🎯 Exercise 4: Calculate and Store

**Difficulty**: Intermediate

**Task**: Create variables to store the following information about a rectangle, then calculate and print its area and perimeter.

- Width: 10.5
- Height: 6.0
- Area formula: width × height
- Perimeter formula: 2 × (width + height)

**Solution**:

```dart
void main() {
  // Store the dimensions
  double width = 10.5;
  double height = 6.0;

  // Calculate area and perimeter
  double area = width * height;
  double perimeter = 2 * (width + height);

  // Display results
  print('Rectangle Dimensions:');
  print('Width: $width');
  print('Height: $height');
  print('Area: $area');
  print('Perimeter: $perimeter');
}

// Output:
// Rectangle Dimensions:
// Width: 10.5
// Height: 6.0
// Area: 63.0
// Perimeter: 33.0
```

**Explanation**: We store dimensions in `double` variables, then use arithmetic operators to calculate. The results are stored in new variables before printing.

---

### 🎯 Exercise 5: Variable Reassignment

**Difficulty**: Intermediate

**Task**: Predict the final output of this program, then verify by running it.

```dart
void main() {
  var score = 0;
  print('Start: $score');

  score = 10;
  print('After first update: $score');

  score = score + 5;
  print('After adding 5: $score');

  score = score * 2;
  print('After doubling: $score');
}
```

**Solution**:

```
Start: 0
After first update: 10
After adding 5: 15
After doubling: 30
```

**Explanation**: Variables declared with `var` can be reassigned. The value changes step by step: 0 → 10 → 15 → 30. Note how `score = score + 5` takes the current value (10), adds 5, and stores the result back in `score`.

---

## 🚀 What's Next?

Great job mastering variables and data types! 🎉

In the next chapter, **Operators**, you'll learn how to perform calculations and comparisons with your variables. You'll discover how to add, subtract, multiply, compare values, and much more!

---

📖 Previous: [Introduction to Dart](01-introduction-to-dart.md) | Next: [Operators](03-operators.md) ➡️
