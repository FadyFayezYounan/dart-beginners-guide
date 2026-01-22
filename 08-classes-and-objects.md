# Chapter 8: Classes and Objects

## 📚 Learning Objectives

- Understand Object-Oriented Programming (OOP) concepts
- Create classes as blueprints for objects
- Define properties (data) and methods (actions)
- Use constructors to initialize objects
- Understand the `this` keyword
- Learn when and why to use `final` fields for immutability
- Apply OOP to real-world examples

## 🌟 Introduction

So far, we've used Dart's built-in types like `int`, `String`, and `List`. But what if you want to represent something more complex—like a person with a name, age, and email? Or a car with a brand, model, and speed?

**Object-Oriented Programming (OOP)** lets you create your own custom types! You define a "blueprint" (class) and then create "things" (objects) based on that blueprint.

Think of it like this: An architect creates a house blueprint, and then builders use that blueprint to construct many houses. Each house is unique but follows the same design.

Let's become architects of our own code! 🏗️

## 📖 Main Content

### Understanding Classes and Objects

**Class**: A blueprint or template that defines:

- **Properties** (data/attributes): What the thing HAS
- **Methods** (functions): What the thing CAN DO

**Object**: An instance created from a class. Think of it as the actual "thing" built from the blueprint.

**Real-World Analogy:**

| Concept        | Example 1           | Example 2        | Example 3           |
| -------------- | ------------------- | ---------------- | ------------------- |
| **Class**      | Car (blueprint)     | Dog (concept)    | Student (template)  |
| **Object**     | My red Toyota       | My dog Buddy     | Alice (a student)   |
| **Properties** | Color, brand, speed | Name, breed, age | Name, grade, ID     |
| **Methods**    | drive(), brake()    | bark(), eat()    | study(), takeExam() |

### Creating Your First Class

```dart
// Define a class
class Dog {
  // Properties (what a dog HAS)
  String name = '';
  String breed = '';
  int age = 0;

  // Method (what a dog CAN DO)
  void bark() {
    print('$name says: Woof! Woof! 🐕');
  }

  void describe() {
    print('$name is a $age-year-old $breed.');
  }
}

void main() {
  // Create an object (instance of Dog)
  Dog myDog = Dog();

  // Set properties
  myDog.name = 'Buddy';
  myDog.breed = 'Golden Retriever';
  myDog.age = 3;

  // Call methods
  myDog.bark();         // Output: Buddy says: Woof! Woof! 🐕
  myDog.describe();     // Output: Buddy is a 3-year-old Golden Retriever.
}
```

**Key Points:**

- Class names use PascalCase (capitalize each word)
- Use `ClassName()` to create a new object
- Access properties and methods with the dot (`.`) operator

### Constructors

A **constructor** is a special method that runs when you create an object. It's used to initialize properties.

**Default Constructor:**

```dart
class Person {
  String name;
  int age;

  // Constructor
  Person(this.name, this.age);  // Shorthand syntax
}

void main() {
  Person alice = Person('Alice', 25);
  Person bob = Person('Bob', 30);

  print('${alice.name} is ${alice.age}');  // Alice is 25
  print('${bob.name} is ${bob.age}');      // Bob is 30
}
```

**The `this` Keyword:**

`this` refers to the current object. It's useful when parameter names match property names:

```dart
class Rectangle {
  double width;
  double height;

  // Long-form constructor
  Rectangle(double width, double height) {
    this.width = width;   // 'this.width' is the property
    this.height = height; // 'height' alone is the parameter
  }

  // Shorthand (same thing, cleaner)
  // Rectangle(this.width, this.height);
}
```

**Named Constructors:**

```dart
class Point {
  double x;
  double y;

  // Default constructor
  Point(this.x, this.y);

  // Named constructor - at origin
  Point.origin() : x = 0, y = 0;

  // Named constructor - from another point
  Point.fromPoint(Point other) : x = other.x, y = other.y;

  @override
  String toString() => 'Point($x, $y)';
}

void main() {
  Point p1 = Point(3, 4);
  Point p2 = Point.origin();
  Point p3 = Point.fromPoint(p1);

  print(p1);  // Output: Point(3.0, 4.0)
  print(p2);  // Output: Point(0.0, 0.0)
  print(p3);  // Output: Point(3.0, 4.0)
}
```

**Named Parameters in Constructors:**

```dart
class User {
  String username;
  String email;
  int age;
  bool isActive;

  User({
    required this.username,
    required this.email,
    this.age = 18,        // Default value
    this.isActive = true, // Default value
  });
}

void main() {
  User user1 = User(
    username: 'alice_dev',
    email: 'alice@example.com',
    age: 25,
  );

  User user2 = User(
    username: 'bob_coder',
    email: 'bob@example.com',
  );  // Uses default age (18) and isActive (true)
}
```

### Properties and Methods

```dart
class BankAccount {
  // Properties
  String accountHolder;
  double _balance;  // Private property (starts with _)

  // Constructor
  BankAccount(this.accountHolder, [this._balance = 0]);

  // Getter - read the private balance
  double get balance => _balance;

  // Methods
  void deposit(double amount) {
    if (amount > 0) {
      _balance += amount;
      print('Deposited \$$amount. New balance: \$$_balance');
    } else {
      print('Invalid deposit amount');
    }
  }

  void withdraw(double amount) {
    if (amount > 0 && amount <= _balance) {
      _balance -= amount;
      print('Withdrew \$$amount. New balance: \$$_balance');
    } else {
      print('Invalid withdrawal');
    }
  }

  void showInfo() {
    print('Account: $accountHolder, Balance: \$$_balance');
  }
}

void main() {
  BankAccount account = BankAccount('Alice', 100);

  account.showInfo();      // Account: Alice, Balance: $100.0
  account.deposit(50);     // Deposited $50. New balance: $150.0
  account.withdraw(30);    // Withdrew $30. New balance: $120.0
  print('Balance: ${account.balance}');  // Balance: 120.0
}
```

> 💡 **Pro Tip**: Properties starting with `_` are private—they can only be accessed within the same file. Use getters/setters to control access.

### Getters and Setters

```dart
class Circle {
  double _radius;

  Circle(this._radius);

  // Getter
  double get radius => _radius;

  // Setter with validation
  set radius(double value) {
    if (value > 0) {
      _radius = value;
    } else {
      print('Radius must be positive!');
    }
  }

  // Computed property (getter only)
  double get area => 3.14159 * _radius * _radius;
  double get circumference => 2 * 3.14159 * _radius;
}

void main() {
  Circle circle = Circle(5);

  print('Radius: ${circle.radius}');           // 5.0
  print('Area: ${circle.area}');               // 78.53975
  print('Circumference: ${circle.circumference}');  // 31.4159

  circle.radius = 10;  // Uses setter
  print('New area: ${circle.area}');  // 314.159

  circle.radius = -5;  // Radius must be positive!
}
```

### Real-World Example: Student Class

```dart
class Student {
  String name;
  int age;
  List<int> grades = [];

  Student(this.name, this.age);

  // Add a grade
  void addGrade(int grade) {
    if (grade >= 0 && grade <= 100) {
      grades.add(grade);
      print('Added grade $grade for $name');
    } else {
      print('Invalid grade. Must be 0-100.');
    }
  }

  // Calculate average
  double get averageGrade {
    if (grades.isEmpty) return 0;
    int sum = grades.reduce((a, b) => a + b);
    return sum / grades.length;
  }

  // Get letter grade
  String get letterGrade {
    double avg = averageGrade;
    if (avg >= 90) return 'A';
    if (avg >= 80) return 'B';
    if (avg >= 70) return 'C';
    if (avg >= 60) return 'D';
    return 'F';
  }

  // Display student info
  void displayInfo() {
    print('\n📚 Student Report');
    print('Name: $name');
    print('Age: $age');
    print('Grades: $grades');
    print('Average: ${averageGrade.toStringAsFixed(2)}');
    print('Letter Grade: $letterGrade');
  }
}

void main() {
  Student alice = Student('Alice', 20);

  alice.addGrade(95);
  alice.addGrade(88);
  alice.addGrade(92);
  alice.addGrade(85);

  alice.displayInfo();
}
// Output:
// 📚 Student Report
// Name: Alice
// Age: 20
// Grades: [95, 88, 92, 85]
// Average: 90.00
// Letter Grade: A
```

### Real-World Example: Shopping Cart

```dart
class Product {
  String name;
  double price;

  Product(this.name, this.price);
}

class ShoppingCart {
  List<Product> items = [];

  void addItem(Product product) {
    items.add(product);
    print('Added ${product.name} to cart');
  }

  void removeItem(String productName) {
    items.removeWhere((item) => item.name == productName);
    print('Removed $productName from cart');
  }

  double get total {
    double sum = 0;
    for (Product item in items) {
      sum += item.price;
    }
    return sum;
  }

  void showCart() {
    print('\n🛒 Shopping Cart:');
    if (items.isEmpty) {
      print('Cart is empty');
      return;
    }
    for (Product item in items) {
      print('- ${item.name}: \$${item.price}');
    }
    print('Total: \$${total.toStringAsFixed(2)}');
  }
}

void main() {
  ShoppingCart cart = ShoppingCart();

  cart.addItem(Product('Laptop', 999.99));
  cart.addItem(Product('Mouse', 29.99));
  cart.addItem(Product('Keyboard', 79.99));

  cart.showCart();

  cart.removeItem('Mouse');
  cart.showCart();
}
```

### Using Final Fields with Classes

In Dart, you can make properties **immutable** (unchangeable) by using the `final` keyword. Once a final property is set, it cannot be changed. This is incredibly useful for creating safe, predictable objects!

**What are Final Fields?**

A `final` field is a property that can only be set once—either when you declare it or in the constructor. After that, it's locked! 🔒

**Why Use Final Fields?**

1. **Safety**: Prevents accidental changes to important data
2. **Clarity**: Makes your code intention clear—this value won't change
3. **Predictability**: Objects behave consistently throughout their lifetime
4. **Better Performance**: Dart can optimize immutable objects

**Basic Example:**

```dart
class ImmutablePerson {
  final String name;
  final int birthYear;

  ImmutablePerson(this.name, this.birthYear);

  // Computed property - safe because birthYear never changes
  int get age => DateTime.now().year - birthYear;
}

void main() {
  ImmutablePerson person = ImmutablePerson('Alice', 2000);

  print(person.name);      // Alice
  print(person.age);       // 24 (in 2024)

  // ❌ This would cause an ERROR:
  // person.name = 'Bob';  // Can't change a final field!
}
```

**Comparison: Final vs Non-Final**

```dart
// ❌ BAD: Mutable properties can be changed accidentally
class MutablePoint {
  double x;
  double y;

  MutablePoint(this.x, this.y);
}

void main() {
  MutablePoint point = MutablePoint(3, 4);
  print('Point: (${point.x}, ${point.y})');  // Point: (3.0, 4.0)

  // Oops! Someone accidentally changed it
  point.x = 999;
  point.y = -50;
  print('Point: (${point.x}, ${point.y})');  // Point: (999.0, -50.0) 😱
}
```

```dart
// ✅ GOOD: Final properties can't be changed
class ImmutablePoint {
  final double x;
  final double y;

  ImmutablePoint(this.x, this.y);

  // Computed properties are safe
  double get distanceFromOrigin {
    return (x * x + y * y);  // We know x and y won't change!
  }
}

void main() {
  ImmutablePoint point = ImmutablePoint(3, 4);
  print('Point: (${point.x}, ${point.y})');  // Point: (3.0, 4.0)

  // ❌ Compile error - can't modify final fields
  // point.x = 999;  // Won't compile!

  print('Distance²: ${point.distanceFromOrigin}');  // Distance²: 25.0
}
```

**Real-World Example: User Account**

```dart
class UserAccount {
  final String userId;        // Never changes
  final String email;         // Never changes
  final DateTime createdAt;   // Never changes
  String displayName;         // Can be changed
  bool isVerified;            // Can be changed

  UserAccount({
    required this.userId,
    required this.email,
    required this.displayName,
    this.isVerified = false,
  }) : createdAt = DateTime.now();

  // This is safe because userId and email are final
  String get accountInfo => 'User: $userId ($email)';

  void updateDisplayName(String newName) {
    displayName = newName;  // ✅ This is allowed
    print('Display name updated to: $displayName');
  }

  void verify() {
    isVerified = true;  // ✅ This is allowed
    print('Account verified!');
  }

  // ❌ This won't work - can't change final fields
  // void changeEmail(String newEmail) {
  //   email = newEmail;  // ERROR!
  // }
}

void main() {
  UserAccount user = UserAccount(
    userId: 'user_12345',
    email: 'alice@example.com',
    displayName: 'Alice',
  );

  print(user.accountInfo);  // User: user_12345 (alice@example.com)

  user.updateDisplayName('Alice Wonder');
  user.verify();

  print('Display Name: ${user.displayName}');  // Alice Wonder
  print('Verified: ${user.isVerified}');       // true

  // ❌ These would cause compile errors:
  // user.userId = 'different_id';   // Can't change!
  // user.email = 'new@email.com';   // Can't change!
}
```

**Example: Configuration Object**

```dart
class AppConfig {
  final String appName;
  final String version;
  final int maxRetries;
  final Duration timeout;
  final bool debugMode;

  const AppConfig({
    required this.appName,
    required this.version,
    this.maxRetries = 3,
    this.timeout = const Duration(seconds: 30),
    this.debugMode = false,
  });

  void displayConfig() {
    print('📱 App Configuration');
    print('Name: $appName');
    print('Version: $version');
    print('Max Retries: $maxRetries');
    print('Timeout: ${timeout.inSeconds}s');
    print('Debug Mode: $debugMode');
  }
}

void main() {
  // Using const for compile-time constants
  const AppConfig config = AppConfig(
    appName: 'My Awesome App',
    version: '1.0.0',
    maxRetries: 5,
    debugMode: true,
  );

  config.displayConfig();

  // ❌ Can't modify configuration
  // config.debugMode = false;  // ERROR!
  // Configuration is locked and safe! 🔒
}
```

**Example: Temperature Reading**

```dart
class TemperatureReading {
  final double celsius;
  final DateTime timestamp;
  final String location;

  TemperatureReading({
    required this.celsius,
    required this.location,
  }) : timestamp = DateTime.now();

  // Computed properties based on final celsius
  double get fahrenheit => (celsius * 9 / 5) + 32;
  double get kelvin => celsius + 273.15;

  void display() {
    print('\n🌡️ Temperature Reading');
    print('Location: $location');
    print('Time: ${timestamp.hour}:${timestamp.minute}');
    print('Temperature:');
    print('  ${celsius.toStringAsFixed(1)}°C');
    print('  ${fahrenheit.toStringAsFixed(1)}°F');
    print('  ${kelvin.toStringAsFixed(1)}K');
  }
}

void main() {
  TemperatureReading temp1 = TemperatureReading(
    celsius: 25,
    location: 'Living Room',
  );

  temp1.display();

  TemperatureReading temp2 = TemperatureReading(
    celsius: 100,
    location: 'Boiling Water',
  );

  temp2.display();

  // ❌ Can't modify readings - they're historical data!
  // temp1.celsius = 30;  // ERROR!
}
```

**Example: Product Catalog**

```dart
class Product {
  final String id;
  final String name;
  final double price;
  final String category;
  final List<String> tags;

  Product({
    required this.id,
    required this.name,
    required this.price,
    required this.category,
    List<String>? tags,
  }) : tags = tags ?? [];

  // Calculate discount price
  double getDiscountedPrice(double discountPercent) {
    return price * (1 - discountPercent / 100);
  }

  bool hasTag(String tag) {
    return tags.contains(tag);
  }

  void displayProduct() {
    print('\n🏷️ Product Details');
    print('ID: $id');
    print('Name: $name');
    print('Category: $category');
    print('Price: \$${price.toStringAsFixed(2)}');
    if (tags.isNotEmpty) {
      print('Tags: ${tags.join(', ')}');
    }
  }
}

void main() {
  Product laptop = Product(
    id: 'PROD001',
    name: 'Gaming Laptop',
    price: 1299.99,
    category: 'Electronics',
    tags: ['gaming', 'portable', 'high-performance'],
  );

  laptop.displayProduct();

  // Calculate 15% discount
  double salePrice = laptop.getDiscountedPrice(15);
  print('Sale Price (15% off): \$${salePrice.toStringAsFixed(2)}');

  // Check for specific tag
  if (laptop.hasTag('gaming')) {
    print('✅ This is a gaming product!');
  }

  // ❌ Can't change product details
  // laptop.price = 999.99;  // ERROR! Price is final
}
```

**When to Use Final Fields:**

✅ **DO use final for:**

- IDs and unique identifiers
- Configuration values
- Timestamps and creation dates
- Data that represents a historical fact
- Values that define the object's identity
- Reference data that shouldn't change

❌ **DON'T use final for:**

- Values that need to change over time (like status, balance)
- Properties that users can update (like display name, settings)
- Counters or accumulated values
- Temporary or cached data

**Pro Tips:**

> 💡 **Tip 1**: Start with final by default! Only make fields mutable when you have a good reason.

> 💡 **Tip 2**: Final fields make your code easier to understand. When you see `final`, you know that value won't change.

> 💡 **Tip 3**: Combine `final` with `const` for compile-time constants that never change at all!

> 💡 **Tip 4**: Note that `final` prevents reassignment, but if the value is a list or map, you can still modify the contents. Use `const` for truly immutable collections.

```dart
class Example {
  final List<String> items = [];  // final reference
  
  void addItem(String item) {
    items.add(item);  // ✅ This works! We're modifying the list, not reassigning
  }
  
  void replaceList() {
    // ❌ This would fail:
    // items = ['new', 'list'];  // Can't reassign final variable
  }
}
```

## 💡 Key Takeaways

- **Classes** are blueprints; **Objects** are instances of classes
- **Properties** store data; **Methods** define actions
- **Constructors** initialize objects when created
- Use `this` to refer to the current object's properties
- Use `_` prefix for private properties
- **Getters/Setters** control access to private properties
- **Final fields** create immutable properties for safety and clarity
- Use `final` for values that shouldn't change after initialization
- OOP helps organize code and model real-world things

## 🎯 Exercises

### 🎯 Exercise 1: Create a Book Class

**Difficulty**: Beginner

**Task**: Create a `Book` class with title, author, and pages properties, plus a method to display book info.

**Solution**:

```dart
class Book {
  String title;
  String author;
  int pages;

  Book(this.title, this.author, this.pages);

  void displayInfo() {
    print('"$title" by $author ($pages pages)');
  }
}

void main() {
  Book book1 = Book('The Dart Guide', 'John Smith', 250);
  Book book2 = Book('Flutter Basics', 'Jane Doe', 180);

  book1.displayInfo();  // "The Dart Guide" by John Smith (250 pages)
  book2.displayInfo();  // "Flutter Basics" by Jane Doe (180 pages)
}
```

---

### 🎯 Exercise 2: Rectangle Calculator

**Difficulty**: Intermediate

**Task**: Create a `Rectangle` class with width and height, and methods/getters for area and perimeter.

**Solution**:

```dart
class Rectangle {
  double width;
  double height;

  Rectangle(this.width, this.height);

  double get area => width * height;
  double get perimeter => 2 * (width + height);

  void display() {
    print('Rectangle: ${width}x$height');
    print('Area: $area');
    print('Perimeter: $perimeter');
  }
}

void main() {
  Rectangle rect = Rectangle(10, 5);
  rect.display();
}
// Output:
// Rectangle: 10.0x5.0
// Area: 50.0
// Perimeter: 30.0
```

---

### 🎯 Exercise 3: Counter Class

**Difficulty**: Beginner

**Task**: Create a `Counter` class with a count property and methods: increment(), decrement(), and reset().

**Solution**:

```dart
class Counter {
  int _count = 0;

  int get count => _count;

  void increment() => _count++;
  void decrement() => _count--;
  void reset() => _count = 0;
}

void main() {
  Counter counter = Counter();

  counter.increment();
  counter.increment();
  counter.increment();
  print('Count: ${counter.count}');  // 3

  counter.decrement();
  print('Count: ${counter.count}');  // 2

  counter.reset();
  print('Count: ${counter.count}');  // 0
}
```

---

### 🎯 Exercise 4: Car Class

**Difficulty**: Intermediate

**Task**: Create a `Car` class with brand, model, speed, and methods to accelerate and brake.

**Solution**:

```dart
class Car {
  String brand;
  String model;
  int _speed = 0;

  Car(this.brand, this.model);

  int get speed => _speed;

  void accelerate(int amount) {
    _speed += amount;
    if (_speed > 200) _speed = 200;  // Max speed
    print('$brand $model accelerating... Speed: $_speed km/h');
  }

  void brake(int amount) {
    _speed -= amount;
    if (_speed < 0) _speed = 0;  // Can't go negative
    print('$brand $model braking... Speed: $_speed km/h');
  }

  void displayInfo() {
    print('🚗 $brand $model - Current speed: $_speed km/h');
  }
}

void main() {
  Car myCar = Car('Toyota', 'Camry');

  myCar.displayInfo();
  myCar.accelerate(50);
  myCar.accelerate(30);
  myCar.brake(20);
  myCar.displayInfo();
}
```

---

### 🎯 Exercise 5: Todo List

**Difficulty**: Intermediate

**Task**: Create a `Todo` class and a `TodoList` class that manages multiple todos.

**Solution**:

```dart
class Todo {
  String title;
  bool isCompleted;

  Todo(this.title, [this.isCompleted = false]);

  void toggleComplete() {
    isCompleted = !isCompleted;
  }

  @override
  String toString() {
    String status = isCompleted ? '✅' : '⬜';
    return '$status $title';
  }
}

class TodoList {
  String name;
  List<Todo> todos = [];

  TodoList(this.name);

  void addTodo(String title) {
    todos.add(Todo(title));
    print('Added: $title');
  }

  void complete(int index) {
    if (index >= 0 && index < todos.length) {
      todos[index].toggleComplete();
    }
  }

  void display() {
    print('\n📋 $name');
    for (int i = 0; i < todos.length; i++) {
      print('$i. ${todos[i]}');
    }
    int completed = todos.where((t) => t.isCompleted).length;
    print('Progress: $completed/${todos.length} completed');
  }
}

void main() {
  TodoList myList = TodoList('My Tasks');

  myList.addTodo('Learn Dart');
  myList.addTodo('Build an app');
  myList.addTodo('Practice daily');

  myList.complete(0);
  myList.display();
}
```

---

### 🎯 Exercise 6: Immutable Book Class

**Difficulty**: Beginner

**Task**: Create a `Book` class where the title, author, ISBN, and publication year are final. Add a method to display book information.

**Solution**:

```dart
class Book {
  final String title;
  final String author;
  final String isbn;
  final int publicationYear;

  Book({
    required this.title,
    required this.author,
    required this.isbn,
    required this.publicationYear,
  });

  int get age => DateTime.now().year - publicationYear;

  void displayInfo() {
    print('📖 Book Information');
    print('Title: $title');
    print('Author: $author');
    print('ISBN: $isbn');
    print('Publication Year: $publicationYear');
    print('Age: $age years old');
  }
}

void main() {
  Book book = Book(
    title: 'The Dart Programming Language',
    author: 'Gilad Bracha',
    isbn: '978-0-321-92770-2',
    publicationYear: 2015,
  );

  book.displayInfo();

  // ❌ This won't work:
  // book.title = 'New Title';  // ERROR!
}
```

---

### 🎯 Exercise 7: Bank Transaction

**Difficulty**: Intermediate

**Task**: Create a `Transaction` class with final properties for transaction ID, amount, type (deposit/withdrawal), and timestamp. Add a method to display transaction details.

**Solution**:

```dart
class Transaction {
  final String id;
  final double amount;
  final String type;  // 'deposit' or 'withdrawal'
  final DateTime timestamp;

  Transaction({
    required this.id,
    required this.amount,
    required this.type,
  }) : timestamp = DateTime.now();

  void displayTransaction() {
    String emoji = type == 'deposit' ? '💰' : '💸';
    String sign = type == 'deposit' ? '+' : '-';

    print('\n$emoji Transaction Details');
    print('ID: $id');
    print('Type: $type');
    print('Amount: $sign\$${amount.toStringAsFixed(2)}');
    print('Date: ${timestamp.day}/${timestamp.month}/${timestamp.year}');
    print('Time: ${timestamp.hour}:${timestamp.minute}:${timestamp.second}');
  }
}

void main() {
  Transaction t1 = Transaction(
    id: 'TXN001',
    amount: 500.00,
    type: 'deposit',
  );

  Transaction t2 = Transaction(
    id: 'TXN002',
    amount: 150.00,
    type: 'withdrawal',
  );

  t1.displayTransaction();
  t2.displayTransaction();

  // ❌ Transactions are immutable - can't be changed!
  // t1.amount = 1000;  // ERROR!
}
```

---

### 🎯 Exercise 8: Student ID Card

**Difficulty**: Intermediate

**Task**: Create a `StudentIDCard` class with final properties for student ID, name, school, and enrollment year. Add a getter for calculating years enrolled.

**Solution**:

```dart
class StudentIDCard {
  final String studentId;
  final String name;
  final String school;
  final int enrollmentYear;

  StudentIDCard({
    required this.studentId,
    required this.name,
    required this.school,
    required this.enrollmentYear,
  });

  int get yearsEnrolled => DateTime.now().year - enrollmentYear;

  String get status {
    int years = yearsEnrolled;
    if (years <= 1) return 'Freshman';
    if (years == 2) return 'Sophomore';
    if (years == 3) return 'Junior';
    if (years >= 4) return 'Senior';
    return 'Graduate';
  }

  void displayCard() {
    print('\n🎓 Student ID Card');
    print('╔════════════════════════════════╗');
    print('║ ID: $studentId');
    print('║ Name: $name');
    print('║ School: $school');
    print('║ Enrolled: $enrollmentYear');
    print('║ Status: $status');
    print('╚════════════════════════════════╝');
  }
}

void main() {
  StudentIDCard alice = StudentIDCard(
    studentId: 'STU2021001',
    name: 'Alice Johnson',
    school: 'Dart University',
    enrollmentYear: 2021,
  );

  StudentIDCard bob = StudentIDCard(
    studentId: 'STU2023045',
    name: 'Bob Smith',
    school: 'Dart University',
    enrollmentYear: 2023,
  );

  alice.displayCard();
  bob.displayCard();

  // ❌ ID card details can't be changed
  // alice.studentId = 'NEW001';  // ERROR!
}
```

---

### 🎯 Exercise 9: Recipe Class

**Difficulty**: Advanced

**Task**: Create an immutable `Recipe` class with final properties for name, ingredients list, prep time, and cook time. Add methods to calculate total time and display the recipe.

**Solution**:

```dart
class Recipe {
  final String name;
  final List<String> ingredients;
  final int prepTimeMinutes;
  final int cookTimeMinutes;
  final int servings;

  Recipe({
    required this.name,
    required this.ingredients,
    required this.prepTimeMinutes,
    required this.cookTimeMinutes,
    this.servings = 4,
  });

  int get totalTimeMinutes => prepTimeMinutes + cookTimeMinutes;

  String get totalTimeFormatted {
    int hours = totalTimeMinutes ~/ 60;
    int minutes = totalTimeMinutes % 60;
    if (hours > 0) {
      return '${hours}h ${minutes}m';
    }
    return '${minutes}m';
  }

  void displayRecipe() {
    print('\n👨‍🍳 Recipe: $name');
    print('═' * 40);
    print('Servings: $servings');
    print('Prep Time: ${prepTimeMinutes} minutes');
    print('Cook Time: ${cookTimeMinutes} minutes');
    print('Total Time: $totalTimeFormatted');
    print('\n📝 Ingredients:');
    for (int i = 0; i < ingredients.length; i++) {
      print('  ${i + 1}. ${ingredients[i]}');
    }
    print('═' * 40);
  }
}

void main() {
  Recipe pancakes = Recipe(
    name: 'Fluffy Pancakes',
    ingredients: [
      '2 cups flour',
      '2 eggs',
      '1.5 cups milk',
      '2 tbsp sugar',
      '2 tsp baking powder',
      '1/2 tsp salt',
      '2 tbsp melted butter',
    ],
    prepTimeMinutes: 10,
    cookTimeMinutes: 15,
    servings: 4,
  );

  pancakes.displayRecipe();

  // ❌ Recipe is immutable
  // pancakes.name = 'New Recipe';  // ERROR!
  // pancakes.ingredients.add('vanilla');  // ⚠️ This works but modifies the list!
}
```

---

### 🎯 Exercise 10: Movie Class

**Difficulty**: Beginner

**Task**: Create a `Movie` class with final properties for title, director, release year, and duration. Add a getter to check if it's a classic (over 30 years old).

**Solution**:

```dart
class Movie {
  final String title;
  final String director;
  final int releaseYear;
  final int durationMinutes;

  Movie({
    required this.title,
    required this.director,
    required this.releaseYear,
    required this.durationMinutes,
  });

  int get age => DateTime.now().year - releaseYear;

  bool get isClassic => age >= 30;

  String get durationFormatted {
    int hours = durationMinutes ~/ 60;
    int minutes = durationMinutes % 60;
    return '${hours}h ${minutes}m';
  }

  void displayInfo() {
    String classicBadge = isClassic ? '🎬 CLASSIC' : '🎥';
    print('\n$classicBadge $title');
    print('Director: $director');
    print('Released: $releaseYear (${age} years ago)');
    print('Duration: $durationFormatted');
  }
}

void main() {
  Movie movie1 = Movie(
    title: 'The Godfather',
    director: 'Francis Ford Coppola',
    releaseYear: 1972,
    durationMinutes: 175,
  );

  Movie movie2 = Movie(
    title: 'Inception',
    director: 'Christopher Nolan',
    releaseYear: 2010,
    durationMinutes: 148,
  );

  movie1.displayInfo();
  movie2.displayInfo();

  // ❌ Movie details are final
  // movie1.title = 'New Title';  // ERROR!
}
```

---

## 🚀 What's Next?

You've learned Object-Oriented Programming! 🎉

In the next chapter, **Null Safety**, you'll learn how Dart helps you avoid the dreaded "null reference error" that crashes many programs. It's a superpower for writing reliable code!

---

📖 Previous: [Lists and Collections](07-lists-and-collections.md) | Next: [Null Safety](09-null-safety.md) ➡️
