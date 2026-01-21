# Chapter 9: Null Safety

## 📚 Learning Objectives

- Understand what null means and why it can be dangerous
- Distinguish between nullable and non-nullable types
- Use null-aware operators effectively (?, ??, ??=, ?.)
- Work with late variables
- Write safer, more reliable code

## 🌟 Introduction

Imagine opening a box expecting to find something inside, but it's completely empty. In programming, that "empty" state is called **null**—the absence of a value.

Null might seem harmless, but it's caused billions of dollars in software bugs! When your code expects a value but gets null instead, it crashes. This is so common it's called the "billion-dollar mistake."

Dart has a superpower to prevent this: **Null Safety**. It helps you write code that handles empty values properly, preventing crashes before they happen.

Let's learn to code with a safety net! 🛡️

## 📖 Main Content

### What is Null?

`null` represents the absence of a value—literally "nothing."

```dart
// In old Dart (before null safety), any variable could be null
// String name = null;  // This was allowed and caused many bugs!

// Someone calls: name.length
// CRASH! You can't get the length of nothing!
```

**Real-World Analogy:**

- You order a pizza, but the box arrives empty = null 🍕📦
- You reach for your wallet, but it's not in your pocket = null 👛
- A user's profile picture before they upload one = null 📷

### Nullable vs Non-Nullable Types

In modern Dart, types are **non-nullable by default**. This means they MUST have a value.

**Non-Nullable (Default):**

```dart
void main() {
  String name = 'Alice';  // Must have a value
  int age = 25;           // Must have a value

  // name = null;  // ❌ ERROR! Can't be null
}
```

**Nullable (Add ? to allow null):**

```dart
void main() {
  String? maybeName = 'Alice';  // Can have a value OR be null
  int? maybeAge = null;         // Currently null

  maybeName = null;  // ✅ This is allowed
  print(maybeName);  // Output: null
}
```

**Key Rule**: Add `?` after the type to make it nullable.

| Type            | Can be null? | Example                  |
| --------------- | ------------ | ------------------------ |
| `String`        | ❌ No        | `String name = 'Alice';` |
| `String?`       | ✅ Yes       | `String? name = null;`   |
| `int`           | ❌ No        | `int age = 25;`          |
| `int?`          | ✅ Yes       | `int? age = null;`       |
| `List<String>`  | ❌ No        | List must exist          |
| `List<String>?` | ✅ Yes       | List can be null         |

### Working with Nullable Values

When a value might be null, you must handle it carefully:

```dart
void main() {
  String? name = null;

  // ❌ This won't compile!
  // print(name.length);  // Error: name might be null

  // ✅ Check if it's not null first
  if (name != null) {
    print(name.length);  // Now it's safe
  }
}
```

### Null-Aware Operators

Dart provides special operators to work with nullable values elegantly:

#### 1. Null-Aware Access (?.)

Safely access properties/methods—returns null if the value is null.

```dart
void main() {
  String? name = null;

  // Without ?.  (would crash if name is null)
  // int length = name.length;  // ❌ Error!

  // With ?. (safe)
  int? length = name?.length;  // Returns null if name is null
  print(length);  // Output: null

  name = 'Alice';
  print(name?.length);  // Output: 5
}
```

**Chaining:**

```dart
void main() {
  String? text = 'hello world';

  // Chain multiple operations safely
  String? upper = text?.toUpperCase()?.substring(0, 5);
  print(upper);  // Output: HELLO
}
```

#### 2. If-Null Operator (??)

Provide a default value if the expression is null.

```dart
void main() {
  String? name = null;

  // Use ?? to provide a default
  String displayName = name ?? 'Guest';
  print(displayName);  // Output: Guest

  name = 'Alice';
  displayName = name ?? 'Guest';
  print(displayName);  // Output: Alice

  // Practical examples
  int? savedScore = null;
  int score = savedScore ?? 0;  // Use 0 if no saved score

  String? userTheme = null;
  String theme = userTheme ?? 'light';  // Default to light theme
}
```

#### 3. Null-Aware Assignment (??=)

Assign a value only if the variable is currently null.

```dart
void main() {
  String? name = null;

  name ??= 'Default';  // Assigns 'Default' because name is null
  print(name);  // Output: Default

  name ??= 'New Value';  // Does nothing because name is already set
  print(name);  // Output: Default (unchanged)
}
```

**Use Case:**

```dart
void main() {
  // Initialize only if not set
  int? counter;

  counter ??= 0;  // First time: sets to 0
  counter++;      // Increment
  counter ??= 0;  // Does nothing, already has a value

  print(counter);  // Output: 1
}
```

#### 4. Null Assertion Operator (!)

Tell Dart "I'm SURE this isn't null—trust me!"

> ⚠️ **Warning**: Use with caution! If it IS null, your app crashes!

```dart
void main() {
  String? name = 'Alice';

  // You're 100% sure it's not null
  int length = name!.length;  // ! asserts: this is NOT null
  print(length);  // Output: 5

  // DANGER: If you're wrong, it crashes!
  // String? nullName = null;
  // int len = nullName!.length;  // 💥 CRASH!
}
```

**When to use `!`:**

- After a null check in the same code block
- When you've initialized a value elsewhere
- When external guarantees ensure it's not null

### The late Keyword

`late` tells Dart: "This will have a value before it's used—I'll set it later."

```dart
class User {
  late String name;  // Will be set before use
  late int age;

  void initialize(String userName, int userAge) {
    name = userName;
    age = userAge;
  }

  void display() {
    print('$name, $age years old');
  }
}

void main() {
  User user = User();

  // Must initialize before using
  user.initialize('Alice', 25);
  user.display();  // Output: Alice, 25 years old

  // ❌ If you forget to initialize:
  // User user2 = User();
  // user2.display();  // 💥 CRASH! 'name' was never set
}
```

**Use Cases for `late`:**

1. Initialization happens in a setup method
2. Lazy initialization (compute only when first accessed)

```dart
class ExpensiveResource {
  late String data = loadExpensiveData();  // Only runs when first accessed

  String loadExpensiveData() {
    print('Loading heavy data...');
    return 'Expensive Result';
  }
}

void main() {
  ExpensiveResource resource = ExpensiveResource();
  print('Resource created');
  // 'Loading heavy data...' hasn't printed yet!

  print(resource.data);  // NOW it loads
  // Output:
  // Resource created
  // Loading heavy data...
  // Expensive Result
}
```

### Null Safety in Functions

**Nullable Parameters:**

```dart
void greet(String? name) {
  String displayName = name ?? 'Guest';
  print('Hello, $displayName!');
}

void main() {
  greet('Alice');  // Hello, Alice!
  greet(null);     // Hello, Guest!
}
```

**Nullable Return Values:**

```dart
String? findUser(int id) {
  Map<int, String> users = {1: 'Alice', 2: 'Bob'};
  return users[id];  // Returns null if not found
}

void main() {
  String? user = findUser(1);
  print(user ?? 'Not found');  // Alice

  user = findUser(99);
  print(user ?? 'Not found');  // Not found
}
```

### Practical Examples

**Example 1: Safe Navigation**

```dart
class Address {
  String? street;
  String? city;

  Address({this.street, this.city});
}

class Person {
  String name;
  Address? address;

  Person(this.name, [this.address]);
}

void main() {
  Person alice = Person('Alice', Address(city: 'New York'));
  Person bob = Person('Bob');  // No address

  // Safe navigation with ?.
  print(alice.address?.city ?? 'Unknown');  // New York
  print(bob.address?.city ?? 'Unknown');    // Unknown
}
```

**Example 2: Parsing User Input**

```dart
int? parseAge(String input) {
  return int.tryParse(input);  // Returns null if parsing fails
}

void main() {
  String userInput1 = '25';
  String userInput2 = 'twenty-five';

  int age1 = parseAge(userInput1) ?? 0;
  int age2 = parseAge(userInput2) ?? 0;

  print('Age 1: $age1');  // Age 1: 25
  print('Age 2: $age2');  // Age 2: 0 (fallback)
}
```

**Example 3: Optional Configuration**

```dart
class AppConfig {
  String? apiKey;
  String? baseUrl;
  int? timeout;

  String get effectiveBaseUrl => baseUrl ?? 'https://api.default.com';
  int get effectiveTimeout => timeout ?? 30;

  void display() {
    print('API Key: ${apiKey ?? "NOT SET"}');
    print('Base URL: $effectiveBaseUrl');
    print('Timeout: $effectiveTimeout seconds');
  }
}

void main() {
  AppConfig config = AppConfig();
  config.apiKey = 'abc123';
  // baseUrl and timeout use defaults

  config.display();
  // Output:
  // API Key: abc123
  // Base URL: https://api.default.com
  // Timeout: 30 seconds
}
```

## 💡 Key Takeaways

- **null** means "no value" and can cause crashes if not handled
- Types are **non-nullable by default**—use `?` to allow null
- `?.` safely accesses properties (returns null if object is null)
- `??` provides a default value when something is null
- `??=` assigns only if the variable is currently null
- `!` asserts non-null (use carefully—crashes if wrong!)
- `late` delays initialization but promises a value before use
- Null safety catches errors at compile time, not runtime!

## 🎯 Exercises

### 🎯 Exercise 1: Safe Greeting

**Difficulty**: Beginner

**Task**: Write a function that greets a user. If the name is null, use "Friend" instead.

**Solution**:

```dart
void greetUser(String? name) {
  String greeting = 'Hello, ${name ?? "Friend"}!';
  print(greeting);
}

void main() {
  greetUser('Alice');  // Hello, Alice!
  greetUser(null);     // Hello, Friend!
}
```

---

### 🎯 Exercise 2: Null Check Practice

**Difficulty**: Beginner

**Task**: What will each line print? Predict before running.

```dart
void main() {
  String? a = null;
  String? b = 'Hello';

  print(a ?? 'default');
  print(b ?? 'default');
  print(a?.length);
  print(b?.length);
}
```

**Solution**:

```
default
Hello
null
5
```

**Explanation**:

- `a ?? 'default'` → a is null, so 'default'
- `b ?? 'default'` → b has value, so 'Hello'
- `a?.length` → a is null, so null
- `b?.length` → b is 'Hello', length is 5

---

### 🎯 Exercise 3: User Profile

**Difficulty**: Intermediate

**Task**: Create a `UserProfile` class where email is required but phone and address are optional. Implement a display method that shows "Not provided" for missing info.

**Solution**:

```dart
class UserProfile {
  String email;
  String? phone;
  String? address;

  UserProfile(this.email, {this.phone, this.address});

  void display() {
    print('Email: $email');
    print('Phone: ${phone ?? "Not provided"}');
    print('Address: ${address ?? "Not provided"}');
  }
}

void main() {
  UserProfile user1 = UserProfile(
    'alice@example.com',
    phone: '555-1234',
  );

  UserProfile user2 = UserProfile('bob@example.com');

  print('--- User 1 ---');
  user1.display();

  print('\n--- User 2 ---');
  user2.display();
}
```

---

### 🎯 Exercise 4: Safe Division

**Difficulty**: Intermediate

**Task**: Write a function that divides two numbers. Return null if dividing by zero.

**Solution**:

```dart
double? safeDivide(double a, double b) {
  if (b == 0) {
    return null;
  }
  return a / b;
}

void main() {
  double? result1 = safeDivide(10, 2);
  double? result2 = safeDivide(10, 0);

  print('10 / 2 = ${result1 ?? "Cannot divide by zero"}');
  print('10 / 0 = ${result2 ?? "Cannot divide by zero"}');
}
// Output:
// 10 / 2 = 5.0
// 10 / 0 = Cannot divide by zero
```

---

### 🎯 Exercise 5: First Non-Null

**Difficulty**: Intermediate

**Task**: Write a function that takes three nullable strings and returns the first non-null one, or "No value" if all are null.

**Solution**:

```dart
String getFirstNonNull(String? a, String? b, String? c) {
  return a ?? b ?? c ?? 'No value';
}

void main() {
  print(getFirstNonNull(null, 'second', 'third'));  // second
  print(getFirstNonNull('first', null, null));      // first
  print(getFirstNonNull(null, null, 'third'));      // third
  print(getFirstNonNull(null, null, null));         // No value
}
```

---

## 🚀 What's Next?

You've mastered null safety! 🎉

In the final chapter, **Error Handling**, you'll learn how to gracefully handle problems in your code using try-catch blocks. Plus, we'll build a final project that brings everything together!

---

📖 Previous: [Classes and Objects](08-classes-and-objects.md) | Next: [Error Handling](10-error-handling.md) ➡️
