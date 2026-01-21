# Chapter 3: Operators

## 📚 Learning Objectives

- Master arithmetic operators for calculations
- Use comparison operators to compare values
- Understand logical operators for combining conditions
- Learn assignment operators for efficient code
- Know operator precedence (which operations happen first)

## 🌟 Introduction

Now that you know how to store data in variables, it's time to learn how to work with that data! **Operators** are special symbols that tell the computer to perform specific operations—like adding numbers, comparing values, or combining conditions.

Think of operators like the buttons on a calculator. Just as you press `+` to add two numbers on a calculator, you use the `+` operator in Dart to add values together.

Let's explore the powerful toolkit of Dart operators! 🧮

## 📖 Main Content

### Arithmetic Operators

These operators perform mathematical calculations:

| Operator | Name               | Example   | Result |
| -------- | ------------------ | --------- | ------ |
| `+`      | Addition           | `5 + 3`   | `8`    |
| `-`      | Subtraction        | `10 - 4`  | `6`    |
| `*`      | Multiplication     | `6 * 7`   | `42`   |
| `/`      | Division           | `15 / 2`  | `7.5`  |
| `%`      | Modulo (remainder) | `17 % 5`  | `2`    |
| `~/`     | Integer Division   | `17 ~/ 5` | `3`    |

```dart
void main() {
  int a = 10;
  int b = 3;

  // Basic arithmetic
  print('Addition: ${a + b}');        // Output: 13
  print('Subtraction: ${a - b}');     // Output: 7
  print('Multiplication: ${a * b}');  // Output: 30
  print('Division: ${a / b}');        // Output: 3.333...

  // Special division operators
  print('Integer Division: ${a ~/ b}'); // Output: 3 (no decimal)
  print('Modulo: ${a % b}');            // Output: 1 (remainder)
}
```

**Understanding Modulo (%)**

The modulo operator gives you the remainder after division. It's super useful!

```dart
// Real-world use: Is a number even or odd?
int number = 17;

if (number % 2 == 0) {
  print('$number is even');
} else {
  print('$number is odd');
}
// Output: 17 is odd

// Real-world use: Wrap around (like clock hours)
int hour = 14;
int displayHour = hour % 12;  // Convert to 12-hour format
print('14:00 is ${displayHour}:00 PM'); // Output: 14:00 is 2:00 PM
```

> 🎯 **Try This!** Use `%` to check if a number is divisible by 5. If `number % 5 == 0`, it's divisible!

### Comparison Operators

These operators compare two values and return `true` or `false`:

| Operator | Name                  | Example  | Result |
| -------- | --------------------- | -------- | ------ |
| `==`     | Equal to              | `5 == 5` | `true` |
| `!=`     | Not equal to          | `5 != 3` | `true` |
| `>`      | Greater than          | `10 > 5` | `true` |
| `<`      | Less than             | `3 < 7`  | `true` |
| `>=`     | Greater than or equal | `5 >= 5` | `true` |
| `<=`     | Less than or equal    | `4 <= 4` | `true` |

```dart
void main() {
  int age = 18;
  int requiredAge = 21;

  print(age == 18);         // true - age equals 18
  print(age != 21);         // true - age is not 21
  print(age > requiredAge); // false - 18 is not greater than 21
  print(age < requiredAge); // true - 18 is less than 21
  print(age >= 18);         // true - 18 is greater than or equal to 18

  // Used in conditions
  if (age >= requiredAge) {
    print('You can enter!');
  } else {
    print('Sorry, you must be $requiredAge or older.');
  }
  // Output: Sorry, you must be 21 or older.
}
```

> ⚠️ **Common Pitfall**: Don't confuse `=` (assignment) with `==` (comparison)!
>
> - `age = 18` means "set age to 18"
> - `age == 18` means "is age equal to 18?"

### Logical Operators

These operators combine multiple conditions:

| Operator | Name | Description               | Example                    |
| -------- | ---- | ------------------------- | -------------------------- |
| `&&`     | AND  | Both must be true         | `true && false` → `false`  |
| `\|\|`   | OR   | At least one must be true | `true \|\| false` → `true` |
| `!`      | NOT  | Reverses the value        | `!true` → `false`          |

**AND (&&) - Both conditions must be true**

```dart
void main() {
  int age = 25;
  bool hasLicense = true;

  // Can you rent a car? (Must be 21+ AND have a license)
  if (age >= 21 && hasLicense) {
    print('You can rent a car!');
  } else {
    print('Sorry, you cannot rent a car.');
  }
  // Output: You can rent a car!
}
```

**OR (||) - At least one condition must be true**

```dart
void main() {
  bool isWeekend = true;
  bool isHoliday = false;

  // Can you sleep in?
  if (isWeekend || isHoliday) {
    print('You can sleep in today! 😴');
  } else {
    print('Time to wake up early! ⏰');
  }
  // Output: You can sleep in today! 😴
}
```

**NOT (!) - Reverses true/false**

```dart
void main() {
  bool isRaining = false;

  if (!isRaining) {
    print('No umbrella needed!');
  }
  // Output: No umbrella needed!

  // !false becomes true
  print(!isRaining);  // Output: true
}
```

**Truth Table for Logical Operators:**

| A     | B     | A && B | A \|\| B | !A    |
| ----- | ----- | ------ | -------- | ----- |
| true  | true  | true   | true     | false |
| true  | false | false  | true     | false |
| false | true  | false  | true     | true  |
| false | false | false  | false    | true  |

### Assignment Operators

These operators assign values to variables, with shortcuts for common operations:

| Operator | Example   | Equivalent To |
| -------- | --------- | ------------- |
| `=`      | `x = 5`   | x = 5         |
| `+=`     | `x += 3`  | `x = x + 3`   |
| `-=`     | `x -= 2`  | `x = x - 2`   |
| `*=`     | `x *= 4`  | `x = x * 4`   |
| `/=`     | `x /= 2`  | `x = x / 2`   |
| `%=`     | `x %= 3`  | `x = x % 3`   |
| `~/=`    | `x ~/= 2` | `x = x ~/ 2`  |

```dart
void main() {
  int score = 100;

  score += 10;  // Add 10 points
  print(score); // Output: 110

  score -= 25;  // Lose 25 points
  print(score); // Output: 85

  score *= 2;   // Double the score
  print(score); // Output: 170

  // Increment and decrement shortcuts
  int lives = 3;
  lives++;      // Same as lives += 1
  print(lives); // Output: 4

  lives--;      // Same as lives -= 1
  print(lives); // Output: 3
}
```

> 💡 **Pro Tip**: Use `++` and `--` when you just need to add or subtract 1. It's clean and commonly used in loops!

### Operator Precedence

When you have multiple operators, Dart follows a specific order (just like math class!):

**Precedence Order (highest to lowest):**

1. `()` - Parentheses (evaluated first)
2. `!`, `++`, `--` - Unary operators
3. `*`, `/`, `%`, `~/` - Multiplication, division
4. `+`, `-` - Addition, subtraction
5. `<`, `<=`, `>`, `>=` - Comparison
6. `==`, `!=` - Equality
7. `&&` - Logical AND
8. `||` - Logical OR
9. `=`, `+=`, `-=` - Assignment (evaluated last)

```dart
void main() {
  // Without parentheses - follows precedence rules
  int result1 = 2 + 3 * 4;   // First 3*4=12, then 2+12=14
  print(result1);            // Output: 14

  // With parentheses - override precedence
  int result2 = (2 + 3) * 4; // First 2+3=5, then 5*4=20
  print(result2);            // Output: 20

  // Complex example
  bool check = 5 > 3 && 10 <= 10;
  // Step 1: 5 > 3 = true
  // Step 2: 10 <= 10 = true
  // Step 3: true && true = true
  print(check);              // Output: true
}
```

> 💡 **Pro Tip**: When in doubt, use parentheses! They make your code clearer and ensure operations happen in the order you want.

### Increment and Decrement

Special operators for adding or subtracting 1:

```dart
void main() {
  int count = 5;

  // Post-increment: Use value, THEN add 1
  print(count++);  // Output: 5 (prints 5, then count becomes 6)
  print(count);    // Output: 6

  // Pre-increment: Add 1, THEN use value
  print(++count);  // Output: 7 (count becomes 7, then prints)

  // Same principle for decrement (--)
  count = 10;
  print(count--);  // Output: 10 (prints, then count becomes 9)
  print(--count);  // Output: 8 (count becomes 8, then prints)
}
```

## 💡 Key Takeaways

- **Arithmetic operators** (`+`, `-`, `*`, `/`, `%`, `~/`) perform math calculations
- **Comparison operators** (`==`, `!=`, `>`, `<`, `>=`, `<=`) compare values and return `true`/`false`
- **Logical operators** (`&&`, `||`, `!`) combine or reverse conditions
- **Assignment operators** (`+=`, `-=`, etc.) are shortcuts for updating variables
- Use **parentheses** to control the order of operations
- `++` and `--` are shortcuts for adding/subtracting 1

## 🎯 Exercises

### 🎯 Exercise 1: Calculator

**Difficulty**: Beginner

**Task**: Create a program that takes two numbers and prints the results of all arithmetic operations.

**Solution**:

```dart
void main() {
  int num1 = 20;
  int num2 = 6;

  print('Numbers: $num1 and $num2');
  print('Addition: ${num1 + num2}');
  print('Subtraction: ${num1 - num2}');
  print('Multiplication: ${num1 * num2}');
  print('Division: ${num1 / num2}');
  print('Integer Division: ${num1 ~/ num2}');
  print('Modulo: ${num1 % num2}');
}
```

**Explanation**: We use string interpolation with `${}` to embed expressions directly in strings.

---

### 🎯 Exercise 2: Can You Vote?

**Difficulty**: Beginner

**Task**: Write a program that checks if a person can vote (must be 18 or older AND a citizen).

**Solution**:

```dart
void main() {
  int age = 19;
  bool isCitizen = true;

  bool canVote = age >= 18 && isCitizen;

  if (canVote) {
    print('You are eligible to vote!');
  } else {
    print('Sorry, you cannot vote.');
  }
}
```

**Explanation**: We use `&&` to ensure BOTH conditions are true. The person must be 18+ AND a citizen.

---

### 🎯 Exercise 3: Predict the Output

**Difficulty**: Intermediate

**Task**: What will this program print? Predict before running.

```dart
void main() {
  int x = 10;
  x += 5;
  x *= 2;
  x -= 10;
  x ~/= 4;
  print(x);
}
```

**Solution**: The output is `5`.

**Explanation**:

- Start: x = 10
- x += 5 → x = 15
- x \*= 2 → x = 30
- x -= 10 → x = 20
- x ~/= 4 → x = 5 (integer division)

---

### 🎯 Exercise 4: Even or Odd?

**Difficulty**: Beginner

**Task**: Write a program that checks if a number is even or odd using the modulo operator.

**Solution**:

```dart
void main() {
  int number = 42;

  if (number % 2 == 0) {
    print('$number is even');
  } else {
    print('$number is odd');
  }
}
```

**Explanation**: If a number divided by 2 has no remainder (`% 2 == 0`), it's even. Otherwise, it's odd.

---

### 🎯 Exercise 5: Complex Condition

**Difficulty**: Intermediate

**Task**: Write a condition that checks if a person can get a student discount (must be a student OR under 18, AND must be a member).

**Solution**:

```dart
void main() {
  bool isStudent = false;
  int age = 16;
  bool isMember = true;

  bool getsDiscount = (isStudent || age < 18) && isMember;

  if (getsDiscount) {
    print('You qualify for the student discount!');
  } else {
    print('Sorry, no discount available.');
  }
}
// Output: You qualify for the student discount!
```

**Explanation**: Using parentheses, we group `isStudent || age < 18` to check the student/age requirement first, then use `&&` to ensure they're also a member.

---

## 🚀 What's Next?

Excellent work with operators! 🎉

In the next chapter, **Control Flow**, you'll learn how to make your programs make decisions using `if` statements and `switch` cases. Your programs are about to get much smarter!

---

📖 Previous: [Variables and Data Types](02-variables-and-data-types.md) | Next: [Control Flow](04-control-flow.md) ➡️
