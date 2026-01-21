# Chapter 4: Control Flow

## 📚 Learning Objectives

- Understand what control flow means in programming
- Master if, else if, and else statements
- Use switch-case for multiple choices
- Learn the ternary operator for simple conditions
- Apply decision-making to real-world problems

## 🌟 Introduction

So far, your programs have run from top to bottom, executing every line in order. But real programs need to make **decisions**! Should I show this message? Which path should I take? What should happen when the user clicks this button?

**Control flow** is how we tell our program to make choices and take different actions based on conditions. It's like being at a crossroads—you check the signs and decide which way to go.

Let's teach your programs to think! 🧠

## 📖 Main Content

### The if Statement

The `if` statement is the most basic way to make decisions. It checks a condition and runs code only if that condition is `true`.

**Basic Structure:**

```dart
if (condition) {
  // This code runs only if condition is true
}
```

**Real-World Example:**

```dart
void main() {
  int temperature = 35;

  if (temperature > 30) {
    print("It's hot outside! ☀️");
  }
}
// Output: It's hot outside! ☀️
```

Think of it like this: "IF it's hot (condition is true), THEN tell me to drink water."

### if-else Statement

What if you want to do something when the condition is `false`? Use `else`!

```dart
void main() {
  int age = 15;
  int requiredAge = 18;

  if (age >= requiredAge) {
    print('Welcome! You can enter.');
  } else {
    print('Sorry, you must be $requiredAge or older.');
  }
}
// Output: Sorry, you must be 18 or older.
```

**Visualize it as a fork in the road:**

- ✅ Condition true → Take the first path (if block)
- ❌ Condition false → Take the second path (else block)

### else if for Multiple Conditions

Sometimes you need to check multiple conditions. Use `else if`!

```dart
void main() {
  int score = 75;

  if (score >= 90) {
    print('Grade: A - Excellent! 🌟');
  } else if (score >= 80) {
    print('Grade: B - Great job! 👍');
  } else if (score >= 70) {
    print('Grade: C - Good effort! 📚');
  } else if (score >= 60) {
    print('Grade: D - Keep trying! 💪');
  } else {
    print('Grade: F - Need improvement 😕');
  }
}
// Output: Grade: C - Good effort! 📚
```

**How it works:**

1. Dart checks each condition from top to bottom
2. When it finds a `true` condition, it runs that block
3. It skips all remaining else if / else blocks
4. If no condition is true, the `else` block runs (if present)

> ⚠️ **Common Pitfall**: Order matters! Put more specific conditions first. If you check `score >= 60` before `score >= 90`, everyone with 90+ would get a D!

### Nested if Statements

You can put if statements inside other if statements:

```dart
void main() {
  bool hasTicket = true;
  int age = 12;

  if (hasTicket) {
    if (age >= 13) {
      print('Enjoy the movie!');
    } else {
      print('Sorry, this movie is for ages 13+');
    }
  } else {
    print('Please purchase a ticket first.');
  }
}
// Output: Sorry, this movie is for ages 13+
```

> 💡 **Pro Tip**: Too many nested ifs become hard to read. Consider using logical operators (`&&`, `||`) to combine conditions instead.

### Switch-Case Statements

When you're comparing one value against many options, `switch` is cleaner than many else-if blocks:

```dart
void main() {
  String day = 'Monday';

  switch (day) {
    case 'Monday':
      print('Start of the work week 😓');
      break;
    case 'Tuesday':
    case 'Wednesday':
    case 'Thursday':
      print('Midweek grind 💼');
      break;
    case 'Friday':
      print('TGIF! Almost weekend! 🎉');
      break;
    case 'Saturday':
    case 'Sunday':
      print('Weekend vibes! 😎');
      break;
    default:
      print('Invalid day');
  }
}
// Output: Start of the work week 😓
```

**Key Points:**

- Each `case` checks if the value matches
- Use `break` to exit after a case runs
- Multiple cases can share the same code (like Tuesday/Wednesday/Thursday)
- `default` runs if no case matches (like `else`)

**When to use switch vs if-else:**

| Use Switch When...                          | Use If-Else When...                   |
| ------------------------------------------- | ------------------------------------- |
| Comparing ONE variable against exact values | Checking ranges (>, <, >=, <=)        |
| Many possible values to check               | Complex conditions with &&, \|\|      |
| Values are simple (String, int, enum)       | Conditions involve multiple variables |

### The Ternary Operator

For simple if-else decisions, the ternary operator is a one-liner shortcut:

**Syntax:**

```dart
condition ? valueIfTrue : valueIfFalse
```

**Examples:**

```dart
void main() {
  int age = 20;

  // Traditional if-else
  String message;
  if (age >= 18) {
    message = 'Adult';
  } else {
    message = 'Minor';
  }

  // Same thing with ternary operator
  String status = age >= 18 ? 'Adult' : 'Minor';

  print(status);  // Output: Adult

  // Using ternary directly in print
  int score = 85;
  print(score >= 60 ? 'Passed! ✅' : 'Failed ❌');
  // Output: Passed! ✅
}
```

> 💡 **Pro Tip**: Use ternary for simple, short conditions. If the logic is complex, stick with regular if-else for readability.

### Real-World Decision Examples

**Example 1: Login System**

```dart
void main() {
  String enteredPassword = 'secret123';
  String correctPassword = 'secret123';
  int attempts = 2;

  if (attempts >= 3) {
    print('Account locked! Too many failed attempts.');
  } else if (enteredPassword == correctPassword) {
    print('Login successful! Welcome back!');
  } else {
    print('Wrong password. ${3 - attempts - 1} attempts remaining.');
  }
}
// Output: Login successful! Welcome back!
```

**Example 2: Weather Advice**

```dart
void main() {
  int temperature = 22;
  bool isRaining = true;

  if (isRaining) {
    print('Take an umbrella! ☔');
  }

  if (temperature < 10) {
    print('Wear a warm coat! 🧥');
  } else if (temperature < 20) {
    print('A light jacket would be nice. 🧣');
  } else if (temperature < 30) {
    print('T-shirt weather! 👕');
  } else {
    print('Stay cool, drink water! 🥤');
  }
}
// Output:
// Take an umbrella! ☔
// T-shirt weather! 👕
```

**Example 3: Simple Menu System**

```dart
void main() {
  int choice = 2;

  switch (choice) {
    case 1:
      print('Starting new game...');
      break;
    case 2:
      print('Loading saved game...');
      break;
    case 3:
      print('Opening settings...');
      break;
    case 4:
      print('Goodbye!');
      break;
    default:
      print('Invalid choice. Please select 1-4.');
  }
}
// Output: Loading saved game...
```

## 💡 Key Takeaways

- **if** statements run code only when a condition is true
- **else** provides an alternative when the condition is false
- **else if** lets you check multiple conditions in sequence
- **switch-case** is cleaner when comparing one value against many options
- The **ternary operator** (`? :`) is a shortcut for simple if-else
- Always remember to use `break` in switch cases!
- Order your conditions carefully—the first true condition wins

## 🎯 Exercises

### 🎯 Exercise 1: Age Group Classifier

**Difficulty**: Beginner

**Task**: Write a program that classifies a person into age groups:

- 0-12: Child
- 13-19: Teenager
- 20-59: Adult
- 60+: Senior

**Solution**:

```dart
void main() {
  int age = 25;

  if (age < 0) {
    print('Invalid age');
  } else if (age <= 12) {
    print('Child 👶');
  } else if (age <= 19) {
    print('Teenager 🧑');
  } else if (age <= 59) {
    print('Adult 👨');
  } else {
    print('Senior 👴');
  }
}
```

**Explanation**: We use `else if` to check ranges in order from youngest to oldest.

---

### 🎯 Exercise 2: Day Type

**Difficulty**: Beginner

**Task**: Use a switch statement to determine if a day is a weekday or weekend.

**Solution**:

```dart
void main() {
  String day = 'Saturday';

  switch (day) {
    case 'Monday':
    case 'Tuesday':
    case 'Wednesday':
    case 'Thursday':
    case 'Friday':
      print('$day is a weekday 💼');
      break;
    case 'Saturday':
    case 'Sunday':
      print('$day is a weekend! 🎉');
      break;
    default:
      print('Invalid day name');
  }
}
```

**Explanation**: Multiple cases can share the same code by stacking them without break.

---

### 🎯 Exercise 3: Simple Calculator

**Difficulty**: Intermediate

**Task**: Create a simple calculator that performs an operation based on user choice.

**Solution**:

```dart
void main() {
  double num1 = 10;
  double num2 = 5;
  String operation = '+';

  double result;

  switch (operation) {
    case '+':
      result = num1 + num2;
      break;
    case '-':
      result = num1 - num2;
      break;
    case '*':
      result = num1 * num2;
      break;
    case '/':
      if (num2 != 0) {
        result = num1 / num2;
      } else {
        print('Error: Cannot divide by zero!');
        return;
      }
      break;
    default:
      print('Invalid operation');
      return;
  }

  print('$num1 $operation $num2 = $result');
}
// Output: 10.0 + 5.0 = 15.0
```

**Explanation**: Switch handles the operation choice, with a nested if to prevent division by zero.

---

### 🎯 Exercise 4: Ternary Practice

**Difficulty**: Beginner

**Task**: Rewrite this if-else using the ternary operator:

```dart
String result;
int number = 7;
if (number % 2 == 0) {
  result = 'even';
} else {
  result = 'odd';
}
```

**Solution**:

```dart
void main() {
  int number = 7;
  String result = number % 2 == 0 ? 'even' : 'odd';
  print('$number is $result');
}
// Output: 7 is odd
```

**Explanation**: The ternary operator condenses the if-else into a single line: `condition ? ifTrue : ifFalse`.

---

### 🎯 Exercise 5: Theme Park Ride

**Difficulty**: Intermediate

**Task**: Determine if a person can ride a roller coaster. Requirements:

- Must be at least 48 inches tall
- Must be less than 78 inches tall
- If under 12 years old, must have an adult with them

**Solution**:

```dart
void main() {
  int height = 52;  // in inches
  int age = 10;
  bool hasAdult = true;

  bool meetsHeightRequirement = height >= 48 && height < 78;
  bool meetsAgeRequirement = age >= 12 || hasAdult;

  if (!meetsHeightRequirement) {
    print('Sorry, you do not meet the height requirements.');
    if (height < 48) {
      print('You must be at least 48 inches tall.');
    } else {
      print('You must be under 78 inches tall.');
    }
  } else if (!meetsAgeRequirement) {
    print('Children under 12 must be accompanied by an adult.');
  } else {
    print('Enjoy the ride! 🎢');
  }
}
// Output: Enjoy the ride! 🎢
```

**Explanation**: We break down complex requirements into boolean variables for clarity, then use nested conditions for specific error messages.

---

## 🚀 What's Next?

You've learned how to make decisions! 🎉

In the next chapter, **Loops**, you'll learn how to repeat actions without writing the same code over and over. You'll discover for loops, while loops, and how to control when to stop or skip iterations.

---

📖 Previous: [Operators](03-operators.md) | Next: [Loops](05-loops.md) ➡️
