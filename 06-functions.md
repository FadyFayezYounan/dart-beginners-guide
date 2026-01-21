# Chapter 6: Functions

## 📚 Learning Objectives

- Understand what functions are and why they're important
- Create and call your own functions
- Use parameters and arguments effectively
- Return values from functions
- Master optional and named parameters
- Write concise arrow functions

## 🌟 Introduction

As your programs grow, you'll notice you're writing the same code over and over. What if you could write a piece of code once and reuse it whenever you need it? That's exactly what **functions** do!

Think of a function like a recipe. Instead of memorizing every step each time you bake a cake, you follow the recipe. In programming, a function is a "recipe" of code that you can use again and again.

Let's learn to cook up some functions! 🧑‍🍳

## 📖 Main Content

### What Are Functions?

A **function** is a reusable block of code that performs a specific task. You've already been using functions—`print()` and `main()` are both functions!

**The Function Machine Analogy:**

Think of a function like a machine:

1. **Input** (ingredients go in)
2. **Process** (the machine does something)
3. **Output** (result comes out)

```
   Input     →    [ Function ]    →    Output
   (5, 3)         add numbers           8
```

### Defining a Function

Here's how to create (define) your own function:

```dart
// Basic function structure
returnType functionName(parameters) {
  // Function body - code goes here
  return value;  // Optional, depends on returnType
}
```

**Simple example:**

```dart
// Define a function that greets someone
void sayHello() {
  print('Hello, friend! 👋');
}

void main() {
  // Call the function
  sayHello();  // Output: Hello, friend! 👋
  sayHello();  // Output: Hello, friend! 👋
  sayHello();  // Output: Hello, friend! 👋
}
```

**Parts of a function:**

- `void` - Return type (void means no return value)
- `sayHello` - Function name
- `()` - Parameter list (empty in this case)
- `{ }` - Function body containing the code

### Functions with Parameters

**Parameters** let you pass information into a function:

```dart
// Function with one parameter
void greet(String name) {
  print('Hello, $name! Welcome!');
}

void main() {
  greet('Alice');   // Output: Hello, Alice! Welcome!
  greet('Bob');     // Output: Hello, Bob! Welcome!
  greet('Charlie'); // Output: Hello, Charlie! Welcome!
}
```

**Multiple parameters:**

```dart
void introduce(String name, int age, String city) {
  print('$name is $age years old and lives in $city.');
}

void main() {
  introduce('Emma', 25, 'Paris');
  // Output: Emma is 25 years old and lives in Paris.

  introduce('Liam', 30, 'Tokyo');
  // Output: Liam is 30 years old and lives in Tokyo.
}
```

> 💡 **Pro Tip**: The values you pass when calling a function are called **arguments**. The variables that receive them in the function definition are called **parameters**.

### Return Values

Functions can give back (return) a result:

```dart
// Function that returns a value
int add(int a, int b) {
  return a + b;
}

double calculateArea(double width, double height) {
  return width * height;
}

void main() {
  // Use the returned value
  int sum = add(5, 3);
  print('Sum: $sum');  // Output: Sum: 8

  // Use directly in print
  print('10 + 20 = ${add(10, 20)}');  // Output: 10 + 20 = 30

  double area = calculateArea(4.5, 3.0);
  print('Area: $area');  // Output: Area: 13.5
}
```

**Key points about return:**

- The `return` statement exits the function immediately
- The return type must match the value returned
- Use `void` if the function doesn't return anything

```dart
// Return ends the function
int findFirst(List<int> numbers, int target) {
  for (int i = 0; i < numbers.length; i++) {
    if (numbers[i] == target) {
      return i;  // Function stops here if found
    }
  }
  return -1;  // Not found
}

void main() {
  List<int> nums = [10, 20, 30, 40];
  print(findFirst(nums, 30));  // Output: 2
  print(findFirst(nums, 50));  // Output: -1
}
```

### Optional Parameters

Dart supports two types of optional parameters:

**Positional Optional Parameters [ ]**

```dart
// Square brackets make parameters optional
void printInfo(String name, [int? age, String? city]) {
  print('Name: $name');
  if (age != null) print('Age: $age');
  if (city != null) print('City: $city');
}

void main() {
  printInfo('Alice');                    // Just name
  printInfo('Bob', 25);                  // Name and age
  printInfo('Charlie', 30, 'London');    // All parameters
}
```

**Default Values**

```dart
// Provide defaults for optional parameters
void greet(String name, [String greeting = 'Hello']) {
  print('$greeting, $name!');
}

void main() {
  greet('Alice');           // Output: Hello, Alice!
  greet('Bob', 'Welcome');  // Output: Welcome, Bob!
}
```

### Named Parameters

Named parameters make function calls clearer and more readable:

```dart
// Use curly braces for named parameters
void createUser({
  required String username,
  required String email,
  int age = 18,
  bool isActive = true,
}) {
  print('Creating user: $username');
  print('Email: $email');
  print('Age: $age');
  print('Active: $isActive');
}

void main() {
  createUser(
    username: 'alice_dev',
    email: 'alice@example.com',
    age: 25,
  );

  // Order doesn't matter with named parameters
  createUser(
    email: 'bob@example.com',
    username: 'bob_coder',
  );
}
```

> 💡 **Pro Tip**: Use `required` for named parameters that must be provided. Use default values for truly optional ones.

### Arrow Functions

For simple functions that contain just one expression, use arrow syntax:

```dart
// Regular function
int add(int a, int b) {
  return a + b;
}

// Arrow function (same thing, shorter)
int addArrow(int a, int b) => a + b;

// More examples
double square(double n) => n * n;
bool isEven(int n) => n % 2 == 0;
String greet(String name) => 'Hello, $name!';

void main() {
  print(addArrow(5, 3));  // Output: 8
  print(square(4.0));     // Output: 16.0
  print(isEven(7));       // Output: false
  print(greet('Dart'));   // Output: Hello, Dart!
}
```

### Functions as First-Class Citizens

In Dart, functions are "first-class citizens"—you can store them in variables and pass them around:

```dart
void main() {
  // Store a function in a variable
  var myFunction = (int x) => x * 2;
  print(myFunction(5));  // Output: 10

  // Pass functions to other functions
  List<int> numbers = [1, 2, 3, 4, 5];

  // map() takes a function and applies it to each element
  var doubled = numbers.map((n) => n * 2);
  print(doubled.toList());  // Output: [2, 4, 6, 8, 10]

  // filter with where()
  var evens = numbers.where((n) => n % 2 == 0);
  print(evens.toList());  // Output: [2, 4]
}
```

### Real-World Examples

**Example 1: Temperature Converter**

```dart
double celsiusToFahrenheit(double celsius) {
  return (celsius * 9 / 5) + 32;
}

double fahrenheitToCelsius(double fahrenheit) {
  return (fahrenheit - 32) * 5 / 9;
}

void main() {
  print('100°C = ${celsiusToFahrenheit(100)}°F');
  // Output: 100°C = 212°F

  print('68°F = ${fahrenheitToCelsius(68)}°C');
  // Output: 68°F = 20°C
}
```

**Example 2: Validation Functions**

```dart
bool isValidEmail(String email) {
  return email.contains('@') && email.contains('.');
}

bool isStrongPassword(String password) {
  return password.length >= 8 &&
         password.contains(RegExp(r'[0-9]')) &&
         password.contains(RegExp(r'[A-Z]'));
}

void main() {
  print(isValidEmail('user@example.com'));  // true
  print(isValidEmail('invalid'));           // false

  print(isStrongPassword('Secure123'));     // true
  print(isStrongPassword('weak'));          // false
}
```

**Example 3: Calculator with Functions**

```dart
double calculate(double a, double b, String operation) {
  switch (operation) {
    case '+': return a + b;
    case '-': return a - b;
    case '*': return a * b;
    case '/': return b != 0 ? a / b : 0;
    default: return 0;
  }
}

void main() {
  print(calculate(10, 5, '+'));  // 15.0
  print(calculate(10, 5, '-'));  // 5.0
  print(calculate(10, 5, '*'));  // 50.0
  print(calculate(10, 5, '/'));  // 2.0
}
```

## 💡 Key Takeaways

- **Functions** are reusable blocks of code that perform specific tasks
- Use **parameters** to pass data into functions
- Use **return** to get results back from functions
- `void` means the function returns nothing
- **Optional parameters** use `[]` for positional, `{}` for named
- **Arrow functions** (`=>`) are shortcuts for single-expression functions
- Functions make code organized, reusable, and easier to test

## 🎯 Exercises

### 🎯 Exercise 1: Area Calculator

**Difficulty**: Beginner

**Task**: Create functions to calculate the area of a rectangle and a circle.

**Solution**:

```dart
double rectangleArea(double width, double height) {
  return width * height;
}

double circleArea(double radius) {
  const double pi = 3.14159;
  return pi * radius * radius;
}

void main() {
  print('Rectangle (5x3): ${rectangleArea(5, 3)}');
  print('Circle (r=4): ${circleArea(4)}');
}
// Output:
// Rectangle (5x3): 15.0
// Circle (r=4): 50.26544
```

---

### 🎯 Exercise 2: Max Finder

**Difficulty**: Beginner

**Task**: Create a function that returns the largest of three numbers.

**Solution**:

```dart
int findMax(int a, int b, int c) {
  if (a >= b && a >= c) {
    return a;
  } else if (b >= a && b >= c) {
    return b;
  } else {
    return c;
  }
}

void main() {
  print(findMax(5, 9, 3));   // Output: 9
  print(findMax(15, 8, 12)); // Output: 15
  print(findMax(2, 2, 5));   // Output: 5
}
```

---

### 🎯 Exercise 3: Named Parameters Practice

**Difficulty**: Intermediate

**Task**: Create a function `createProfile` with named parameters for name (required), age (default 18), and country (default 'Unknown').

**Solution**:

```dart
void createProfile({
  required String name,
  int age = 18,
  String country = 'Unknown',
}) {
  print('Profile Created:');
  print('  Name: $name');
  print('  Age: $age');
  print('  Country: $country');
  print('---');
}

void main() {
  createProfile(name: 'Alice');
  createProfile(name: 'Bob', age: 25);
  createProfile(name: 'Charlie', country: 'Canada', age: 30);
}
```

---

### 🎯 Exercise 4: Arrow Functions

**Difficulty**: Beginner

**Task**: Convert these regular functions to arrow functions:

```dart
int double(int n) {
  return n * 2;
}

bool isPositive(int n) {
  return n > 0;
}
```

**Solution**:

```dart
int double(int n) => n * 2;
bool isPositive(int n) => n > 0;

void main() {
  print(double(7));       // Output: 14
  print(isPositive(-5));  // Output: false
  print(isPositive(10));  // Output: true
}
```

---

### 🎯 Exercise 5: Word Counter

**Difficulty**: Intermediate

**Task**: Create a function that counts how many words are in a sentence.

**Solution**:

```dart
int countWords(String sentence) {
  if (sentence.trim().isEmpty) {
    return 0;
  }
  List<String> words = sentence.trim().split(' ');
  return words.where((word) => word.isNotEmpty).length;
}

void main() {
  print(countWords('Hello world'));           // Output: 2
  print(countWords('Dart is awesome!'));      // Output: 3
  print(countWords(''));                      // Output: 0
  print(countWords('   One   Two   Three ')); // Output: 3
}
```

---

## 🚀 What's Next?

Excellent work mastering functions! 🎉

In the next chapter, **Lists and Collections**, you'll learn how to store and work with groups of data. This is essential for handling real-world data like shopping carts, user lists, and more!

---

📖 Previous: [Loops](05-loops.md) | Next: [Lists and Collections](07-lists-and-collections.md) ➡️
