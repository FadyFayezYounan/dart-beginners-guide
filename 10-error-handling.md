# Chapter 10: Error Handling

## 📚 Learning Objectives

- Understand the difference between errors and exceptions
- Master try-catch-finally blocks
- Throw and create custom exceptions
- Handle common error types
- Learn basic debugging techniques
- Complete a final project that combines all concepts!

## 🌟 Introduction

Even the best programmers encounter errors. Files might not exist, networks might fail, users might enter invalid data. The difference between a good program and a great one is how it handles these problems.

**Error handling** is like having a backup plan. Instead of crashing when something goes wrong, your program catches the problem to handle it—maybe showing an nice error message, trying again, or taking an alternative path.

Think of it like driving: you hope you never need your seatbelt, but you're glad it's there when things go wrong! 🚗

## 📖 Main Content

### Errors vs Exceptions

**Errors**: Serious problems that usually can't be recovered from.

- Running out of memory
- Stack overflow (infinite recursion)

**Exceptions**: Problems that CAN be caught and handled.

- File not found
- Invalid input
- Network timeout

In Dart, we mainly deal with exceptions, and we can catch and handle them!

### The try-catch Block

Wrap risky code in `try` and handle problems in `catch`:

```dart
void main() {
  try {
    // Risky code goes here
    int result = 10 ~/ 0;  // Division by zero!
    print(result);
  } catch (e) {
    // Handle the error
    print('Oops! Something went wrong: $e');
  }

  print('Program continues...');  // This still runs!
}
// Output:
// Oops! Something went wrong: IntegerDivisionByZeroException
// Program continues...
```

**Without try-catch**, your program would crash:

```dart
void main() {
  int result = 10 ~/ 0;  // 💥 CRASH! Program stops here.
  print('This never runs');
}
```

### Catching Specific Exceptions

You can catch different types of exceptions differently:

```dart
void main() {
  try {
    // Different errors might happen here
    List<int> numbers = [1, 2, 3];
    print(numbers[10]);  // Index out of range!
  } on RangeError {
    print('Error: Index out of range!');
  } on FormatException {
    print('Error: Invalid format!');
  } catch (e) {
    // Catch-all for any other exception
    print('Unknown error: $e');
  }
}
// Output: Error: Index out of range!
```

**Getting more error details:**

```dart
void main() {
  try {
    int.parse('not a number');
  } catch (e, stackTrace) {
    print('Error: $e');
    print('Stack trace:\n$stackTrace');
  }
}
```

### The finally Block

`finally` runs no matter what—whether there was an error or not. It's perfect for cleanup tasks.

```dart
void main() {
  try {
    print('Starting operation...');
    int result = 10 ~/ 2;  // This works fine
    print('Result: $result');
  } catch (e) {
    print('Error: $e');
  } finally {
    print('Cleanup: Closing resources...');  // ALWAYS runs
  }
}
// Output:
// Starting operation...
// Result: 5
// Cleanup: Closing resources...
```

**With an error:**

```dart
void main() {
  try {
    print('Starting operation...');
    int result = 10 ~/ 0;  // Error!
    print('Result: $result');
  } catch (e) {
    print('Error occurred!');
  } finally {
    print('Cleanup runs anyway!');  // Still runs!
  }
}
// Output:
// Starting operation...
// Error occurred!
// Cleanup runs anyway!
```

### Throwing Exceptions

You can throw your own exceptions:

```dart
void validateAge(int age) {
  if (age < 0) {
    throw Exception('Age cannot be negative!');
  }
  if (age > 150) {
    throw Exception('Age seems unrealistic!');
  }
  print('Age $age is valid!');
}

void main() {
  try {
    validateAge(25);    // Valid
    validateAge(-5);    // Throws exception
  } catch (e) {
    print('Validation failed: $e');
  }
}
// Output:
// Age 25 is valid!
// Validation failed: Exception: Age cannot be negative!
```

### Common Exception Types

| Exception                        | When It Occurs                                  |
| -------------------------------- | ----------------------------------------------- |
| `FormatException`                | Parsing invalid data (e.g., `int.parse('abc')`) |
| `RangeError`                     | Accessing invalid index                         |
| `ArgumentError`                  | Invalid argument to a function                  |
| `StateError`                     | Operation in wrong state                        |
| `TypeError`                      | Wrong type assignment                           |
| `IntegerDivisionByZeroException` | Dividing integer by zero                        |

```dart
void main() {
  // FormatException
  try {
    int.parse('hello');
  } on FormatException {
    print('Cannot parse "hello" as integer');
  }

  // RangeError
  try {
    List<int> nums = [1, 2, 3];
    print(nums[100]);
  } on RangeError {
    print('Index 100 does not exist');
  }
}
```

### Creating Custom Exceptions

For cleaner code, create your own exception types:

```dart
// Custom exception class
class InsufficientFundsException implements Exception {
  final double amount;
  final double balance;

  InsufficientFundsException(this.amount, this.balance);

  @override
  String toString() {
    return 'InsufficientFundsException: Cannot withdraw \$$amount. '
           'Current balance: \$$balance';
  }
}

class BankAccount {
  double balance;

  BankAccount(this.balance);

  void withdraw(double amount) {
    if (amount > balance) {
      throw InsufficientFundsException(amount, balance);
    }
    balance -= amount;
    print('Withdrew \$$amount. New balance: \$$balance');
  }
}

void main() {
  BankAccount account = BankAccount(100);

  try {
    account.withdraw(30);   // Works
    account.withdraw(150);  // Throws exception
  } on InsufficientFundsException catch (e) {
    print(e);
  }
}
// Output:
// Withdrew $30.0. New balance: $70.0
// InsufficientFundsException: Cannot withdraw $150.0. Current balance: $70.0
```

### Basic Debugging Techniques

**1. Use print statements:**

```dart
void calculateTotal(List<int> prices) {
  print('DEBUG: prices = $prices');  // See what's coming in

  int total = 0;
  for (int price in prices) {
    total += price;
    print('DEBUG: Adding $price, total now = $total');  // Track progress
  }

  print('Final total: $total');
}
```

**2. Use assert for development checks:**

```dart
void setAge(int age) {
  // Only runs in debug mode, ignored in production
  assert(age >= 0, 'Age must be positive');
  assert(age < 150, 'Age must be realistic');

  print('Age set to $age');
}

void main() {
  setAge(25);   // Works
  setAge(-5);   // AssertionError in debug mode
}
```

**3. Break down complex operations:**

```dart
// Hard to debug
String process(String input) {
  return input.trim().toLowerCase().replaceAll(' ', '_').substring(0, 10);
}

// Easier to debug - step by step
String processBetter(String input) {
  String step1 = input.trim();
  print('After trim: "$step1"');

  String step2 = step1.toLowerCase();
  print('After lowercase: "$step2"');

  String step3 = step2.replaceAll(' ', '_');
  print('After replace: "$step3"');

  String step4 = step3.length >= 10 ? step3.substring(0, 10) : step3;
  print('After substring: "$step4"');

  return step4;
}
```

### Practical Examples

**Example 1: Safe Number Input**

```dart
int? getIntFromUser(String input) {
  try {
    return int.parse(input);
  } on FormatException {
    print('Invalid number format. Please enter a whole number.');
    return null;
  }
}

void main() {
  String userInput1 = '42';
  String userInput2 = 'forty-two';

  int? num1 = getIntFromUser(userInput1);
  int? num2 = getIntFromUser(userInput2);

  print('Result 1: $num1');  // 42
  print('Result 2: $num2');  // null
}
```

**Example 2: File-Like Operations**

```dart
class FileReader {
  bool isOpen = false;

  void open(String filename) {
    print('Opening $filename...');
    if (filename.isEmpty) {
      throw ArgumentError('Filename cannot be empty');
    }
    isOpen = true;
  }

  String read() {
    if (!isOpen) {
      throw StateError('File is not open');
    }
    return 'File contents here...';
  }

  void close() {
    isOpen = false;
    print('File closed.');
  }
}

void main() {
  FileReader reader = FileReader();

  try {
    reader.open('data.txt');
    String content = reader.read();
    print(content);
  } catch (e) {
    print('Error: $e');
  } finally {
    reader.close();  // Always close the file
  }
}
```

---

## 🏆 Final Project: Student Grade Manager

Let's build a complete application that uses everything you've learned!

**Requirements:**

- Store students with names and grades
- Add and remove students
- Calculate class average
- Handle errors gracefully
- Display a menu system

```dart
// Custom exception for our app
class StudentNotFoundException implements Exception {
  final String name;
  StudentNotFoundException(this.name);

  @override
  String toString() => 'StudentNotFoundException: "$name" not found';
}

class InvalidGradeException implements Exception {
  final int grade;
  InvalidGradeException(this.grade);

  @override
  String toString() => 'InvalidGradeException: $grade is not valid (0-100)';
}

// Student class
class Student {
  String name;
  List<int> grades;

  Student(this.name) : grades = [];

  void addGrade(int grade) {
    if (grade < 0 || grade > 100) {
      throw InvalidGradeException(grade);
    }
    grades.add(grade);
  }

  double get average {
    if (grades.isEmpty) return 0;
    return grades.reduce((a, b) => a + b) / grades.length;
  }

  String get letterGrade {
    double avg = average;
    if (avg >= 90) return 'A';
    if (avg >= 80) return 'B';
    if (avg >= 70) return 'C';
    if (avg >= 60) return 'D';
    return 'F';
  }

  @override
  String toString() {
    return '$name: ${grades.isEmpty ? "No grades" : grades.toString()} '
           '(Avg: ${average.toStringAsFixed(1)}, Grade: $letterGrade)';
  }
}

// Grade Manager class
class GradeManager {
  Map<String, Student> _students = {};

  // Add a new student
  void addStudent(String name) {
    if (name.trim().isEmpty) {
      throw ArgumentError('Name cannot be empty');
    }
    if (_students.containsKey(name)) {
      throw StateError('Student "$name" already exists');
    }
    _students[name] = Student(name);
    print('✅ Added student: $name');
  }

  // Remove a student
  void removeStudent(String name) {
    if (!_students.containsKey(name)) {
      throw StudentNotFoundException(name);
    }
    _students.remove(name);
    print('✅ Removed student: $name');
  }

  // Add grade to a student
  void addGrade(String studentName, int grade) {
    Student? student = _students[studentName];
    if (student == null) {
      throw StudentNotFoundException(studentName);
    }
    student.addGrade(grade);  // This may throw InvalidGradeException
    print('✅ Added grade $grade to $studentName');
  }

  // Get class average
  double get classAverage {
    if (_students.isEmpty) return 0;
    double total = 0;
    int count = 0;
    for (Student student in _students.values) {
      if (student.grades.isNotEmpty) {
        total += student.average;
        count++;
      }
    }
    return count > 0 ? total / count : 0;
  }

  // Display all students
  void displayAll() {
    print('\n📋 Student Roster:');
    if (_students.isEmpty) {
      print('   No students enrolled');
      return;
    }
    for (Student student in _students.values) {
      print('   $student');
    }
    print('   ---');
    print('   Class Average: ${classAverage.toStringAsFixed(1)}');
  }

  // Get student count
  int get studentCount => _students.length;
}

// Main application
void main() {
  GradeManager manager = GradeManager();

  print('🎓 Welcome to Student Grade Manager!\n');

  // Simulate adding students
  try {
    manager.addStudent('Alice');
    manager.addStudent('Bob');
    manager.addStudent('Charlie');

    // Add grades
    manager.addGrade('Alice', 95);
    manager.addGrade('Alice', 88);
    manager.addGrade('Alice', 92);

    manager.addGrade('Bob', 78);
    manager.addGrade('Bob', 85);
    manager.addGrade('Bob', 80);

    manager.addGrade('Charlie', 90);
    manager.addGrade('Charlie', 87);

    // Display all
    manager.displayAll();

  } catch (e) {
    print('Error: $e');
  }

  // Test error handling
  print('\n--- Testing Error Handling ---');

  // Try to add invalid grade
  try {
    manager.addGrade('Alice', 150);  // Invalid!
  } on InvalidGradeException catch (e) {
    print('❌ $e');
  }

  // Try to find non-existent student
  try {
    manager.addGrade('David', 80);  // Student doesn't exist!
  } on StudentNotFoundException catch (e) {
    print('❌ $e');
  }

  // Try to add empty name
  try {
    manager.addStudent('');  // Empty name!
  } on ArgumentError catch (e) {
    print('❌ $e');
  }

  // Try to add duplicate student
  try {
    manager.addStudent('Alice');  // Already exists!
  } on StateError catch (e) {
    print('❌ $e');
  }

  // Final display
  print('\n--- Final State ---');
  manager.displayAll();

  print('\n🎉 Congratulations! You\'ve completed the Dart course!');
}
```

**Output:**

```
🎓 Welcome to Student Grade Manager!

✅ Added student: Alice
✅ Added student: Bob
✅ Added student: Charlie
✅ Added grade 95 to Alice
✅ Added grade 88 to Alice
✅ Added grade 92 to Alice
✅ Added grade 78 to Bob
✅ Added grade 85 to Bob
✅ Added grade 80 to Bob
✅ Added grade 90 to Charlie
✅ Added grade 87 to Charlie

📋 Student Roster:
   Alice: [95, 88, 92] (Avg: 91.7, Grade: A)
   Bob: [78, 85, 80] (Avg: 81.0, Grade: B)
   Charlie: [90, 87] (Avg: 88.5, Grade: B)
   ---
   Class Average: 87.1

--- Testing Error Handling ---
❌ InvalidGradeException: 150 is not valid (0-100)
❌ StudentNotFoundException: "David" not found
❌ Invalid argument(s): Name cannot be empty
❌ Bad state: Student "Alice" already exists

--- Final State ---
📋 Student Roster:
   Alice: [95, 88, 92] (Avg: 91.7, Grade: A)
   Bob: [78, 85, 80] (Avg: 81.0, Grade: B)
   Charlie: [90, 87] (Avg: 88.5, Grade: B)
   ---
   Class Average: 87.1

🎉 Congratulations! You've completed the Dart course!
```

---

## 💡 Key Takeaways

- **try-catch** prevents crashes by handling exceptions gracefully
- **finally** always runs—perfect for cleanup
- Use **on** to catch specific exception types
- **throw** to create your own exceptions when something goes wrong
- Create **custom exceptions** for better error messages
- Use **assert** for development-time checks
- Always handle errors—never let your app crash unexpectedly!

## 🎯 Exercises

### 🎯 Exercise 1: Safe Division

**Difficulty**: Beginner

**Task**: Write a function that divides two numbers and handles division by zero.

**Solution**:

```dart
double safeDivide(double a, double b) {
  try {
    if (b == 0) {
      throw Exception('Cannot divide by zero');
    }
    return a / b;
  } catch (e) {
    print('Error: $e');
    return 0;
  }
}

void main() {
  print(safeDivide(10, 2));   // 5.0
  print(safeDivide(10, 0));   // Error message, returns 0
}
```

---

### 🎯 Exercise 2: Parse List of Numbers

**Difficulty**: Intermediate

**Task**: Write a function that takes a list of strings and returns a list of integers, skipping invalid entries.

**Solution**:

```dart
List<int> parseNumbers(List<String> inputs) {
  List<int> results = [];

  for (String input in inputs) {
    try {
      results.add(int.parse(input));
    } on FormatException {
      print('Skipping invalid input: "$input"');
    }
  }

  return results;
}

void main() {
  List<String> data = ['10', 'hello', '20', 'world', '30'];
  List<int> numbers = parseNumbers(data);
  print('Valid numbers: $numbers');
}
// Output:
// Skipping invalid input: "hello"
// Skipping invalid input: "world"
// Valid numbers: [10, 20, 30]
```

---

### 🎯 Exercise 3: Custom Exception

**Difficulty**: Intermediate

**Task**: Create an `InvalidEmailException` and a function that validates email format.

**Solution**:

```dart
class InvalidEmailException implements Exception {
  final String email;
  InvalidEmailException(this.email);

  @override
  String toString() => 'InvalidEmailException: "$email" is not a valid email';
}

void validateEmail(String email) {
  if (!email.contains('@') || !email.contains('.')) {
    throw InvalidEmailException(email);
  }
  print('Email "$email" is valid!');
}

void main() {
  try {
    validateEmail('user@example.com');  // Valid
    validateEmail('invalid-email');     // Throws
  } on InvalidEmailException catch (e) {
    print(e);
  }
}
```

---

### 🎯 Exercise 4: Finally Practice

**Difficulty**: Beginner

**Task**: Write code that opens a "connection", does some work, and always closes the connection using finally.

**Solution**:

```dart
class DatabaseConnection {
  bool isOpen = false;

  void open() {
    print('Opening connection...');
    isOpen = true;
  }

  void query(String sql) {
    if (!isOpen) throw StateError('Connection not open');
    if (sql.isEmpty) throw ArgumentError('SQL cannot be empty');
    print('Executing: $sql');
  }

  void close() {
    print('Closing connection...');
    isOpen = false;
  }
}

void main() {
  DatabaseConnection db = DatabaseConnection();

  try {
    db.open();
    db.query('SELECT * FROM users');
    db.query('');  // This will throw
  } catch (e) {
    print('Error: $e');
  } finally {
    db.close();  // Always closes!
  }
}
```

---

### 🎯 Exercise 5: Retry Logic

**Difficulty**: Advanced

**Task**: Create a function that attempts an operation up to 3 times before giving up.

**Solution**:

```dart
import 'dart:math';

// Simulates an unreliable operation
bool unreliableOperation() {
  int chance = Random().nextInt(3);  // 0, 1, or 2
  if (chance == 0) {
    return true;  // Success 1/3 of the time
  } else {
    throw Exception('Operation failed');
  }
}

void attemptWithRetry({int maxAttempts = 3}) {
  int attempt = 0;

  while (attempt < maxAttempts) {
    attempt++;
    try {
      print('Attempt $attempt of $maxAttempts...');
      if (unreliableOperation()) {
        print('✅ Success on attempt $attempt!');
        return;
      }
    } catch (e) {
      print('❌ Failed: $e');
      if (attempt == maxAttempts) {
        print('🛑 All attempts failed.');
      }
    }
  }
}

void main() {
  attemptWithRetry();
}
```

---

## 🎉 Congratulations!

You've completed the **Dart Programming Guide for Beginners**!

### What You've Learned:

1. ✅ Dart basics and syntax
2. ✅ Variables and data types
3. ✅ Operators
4. ✅ Control flow (if/else, switch)
5. ✅ Loops (for, while, do-while)
6. ✅ Functions
7. ✅ Lists, Sets, and Maps
8. ✅ Classes and Objects (OOP)
9. ✅ Null Safety
10. ✅ Error Handling

### What's Next?

- 🚀 Start learning **Flutter** to build beautiful mobile apps!
- 📚 Explore advanced Dart: Generics, Streams, Async/Await
- 💻 Build projects to practice your skills
- 🌐 Join the Dart community on Discord and Stack Overflow

**Remember**: The best way to learn is by doing. Keep coding, keep practicing, and don't be afraid to make mistakes—that's how we all learn!

Happy coding! 🎯

---

📖 Previous: [Null Safety](09-null-safety.md) | ⭐ Course Complete! 🎉
