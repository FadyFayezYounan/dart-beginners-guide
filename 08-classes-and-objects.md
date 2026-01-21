# Chapter 8: Classes and Objects

## 📚 Learning Objectives

- Understand Object-Oriented Programming (OOP) concepts
- Create classes as blueprints for objects
- Define properties (data) and methods (actions)
- Use constructors to initialize objects
- Understand the `this` keyword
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

## 💡 Key Takeaways

- **Classes** are blueprints; **Objects** are instances of classes
- **Properties** store data; **Methods** define actions
- **Constructors** initialize objects when created
- Use `this` to refer to the current object's properties
- Use `_` prefix for private properties
- **Getters/Setters** control access to private properties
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

## 🚀 What's Next?

You've learned Object-Oriented Programming! 🎉

In the next chapter, **Null Safety**, you'll learn how Dart helps you avoid the dreaded "null reference error" that crashes many programs. It's a superpower for writing reliable code!

---

📖 Previous: [Lists and Collections](07-lists-and-collections.md) | Next: [Null Safety](09-null-safety.md) ➡️
