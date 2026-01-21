# Chapter 5: Loops

## 📚 Learning Objectives

- Understand why loops are essential in programming
- Master for loops for counting iterations
- Use while loops for condition-based repetition
- Know when to use do-while loops
- Control loop flow with break and continue

## 🌟 Introduction

Imagine you need to print "Hello" 100 times. Would you write `print('Hello')` 100 times? Of course not! That's where **loops** come in.

Loops let you repeat code automatically. They're one of the most powerful tools in programming—they save time, reduce errors, and make your code much shorter and cleaner.

Think of a loop like a running track: you keep going around until you've completed all your laps. Let's start running! 🏃

## 📖 Main Content

### Why Use Loops?

**Without loops (the hard way):**

```dart
print('Hello 1');
print('Hello 2');
print('Hello 3');
// ... 97 more lines!
```

**With loops (the smart way):**

```dart
for (int i = 1; i <= 100; i++) {
  print('Hello $i');
}
```

Same result, much less code! 🎉

### The for Loop

The `for` loop is perfect when you know **how many times** you want to repeat something.

**Structure:**

```dart
for (initialization; condition; update) {
  // Code to repeat
}
```

**Breaking it down:**

- **Initialization**: Sets up a counter variable (runs once at start)
- **Condition**: Checked before each iteration (loop continues while true)
- **Update**: Changes the counter after each iteration

```dart
void main() {
  // Print numbers 1 to 5
  for (int i = 1; i <= 5; i++) {
    print('Count: $i');
  }
}
// Output:
// Count: 1
// Count: 2
// Count: 3
// Count: 4
// Count: 5
```

**How it works step by step:**

| Step | i value | i <= 5? | Action           | After update |
| ---- | ------- | ------- | ---------------- | ------------ |
| 1    | 1       | true    | Print "Count: 1" | i becomes 2  |
| 2    | 2       | true    | Print "Count: 2" | i becomes 3  |
| 3    | 3       | true    | Print "Count: 3" | i becomes 4  |
| 4    | 4       | true    | Print "Count: 4" | i becomes 5  |
| 5    | 5       | true    | Print "Count: 5" | i becomes 6  |
| 6    | 6       | false   | Loop ends        | -            |

**More for loop examples:**

```dart
void main() {
  // Counting down
  for (int i = 5; i >= 1; i--) {
    print('Countdown: $i');
  }
  print('Blast off! 🚀');

  // Counting by 2s
  for (int i = 0; i <= 10; i += 2) {
    print('Even: $i');
  }

  // Multiplication table
  int number = 7;
  for (int i = 1; i <= 10; i++) {
    print('$number x $i = ${number * i}');
  }
}
```

### The for-in Loop

Dart has a special loop for going through collections (like lists):

```dart
void main() {
  List<String> fruits = ['Apple', 'Banana', 'Cherry', 'Date'];

  // Using for-in loop
  for (String fruit in fruits) {
    print('I love $fruit!');
  }
}
// Output:
// I love Apple!
// I love Banana!
// I love Cherry!
// I love Date!
```

> 💡 **Pro Tip**: Use `for-in` when you just need each item. Use regular `for` when you need the index position.

### The while Loop

The `while` loop repeats code **as long as a condition is true**. Use it when you don't know exactly how many times to loop.

**Structure:**

```dart
while (condition) {
  // Code to repeat
}
```

**Example:**

```dart
void main() {
  int fuel = 5;

  while (fuel > 0) {
    print('Driving... Fuel left: $fuel');
    fuel--;
  }
  print('Out of fuel! 🚗💨');
}
// Output:
// Driving... Fuel left: 5
// Driving... Fuel left: 4
// Driving... Fuel left: 3
// Driving... Fuel left: 2
// Driving... Fuel left: 1
// Out of fuel! 🚗💨
```

> ⚠️ **Warning**: Be careful! If the condition never becomes false, you get an **infinite loop** that runs forever!

```dart
// DANGER! This loops forever!
// int x = 1;
// while (x > 0) {  // x is always positive
//   print('This never ends!');
// }
```

### The do-while Loop

Similar to `while`, but the code runs **at least once** before checking the condition.

**Structure:**

```dart
do {
  // Code to repeat
} while (condition);
```

**Key difference:**

- `while` checks condition BEFORE running
- `do-while` checks condition AFTER running

```dart
void main() {
  int number = 0;

  // While loop - might not run at all
  while (number > 5) {
    print('While: $number');
    number++;
  }
  // Nothing prints! Condition is false from start.

  // Do-while loop - always runs at least once
  do {
    print('Do-while: $number');
    number++;
  } while (number > 5);
  // Prints once! Code runs, then condition fails.
}
// Output:
// Do-while: 0
```

**When to use do-while:**

```dart
void main() {
  // Perfect for menus that should show at least once
  int choice;

  do {
    print('\n--- Menu ---');
    print('1. Play Game');
    print('2. Settings');
    print('3. Exit');
    print('Your choice: ');

    choice = 2;  // Simulating user input

    if (choice == 1) {
      print('Starting game...');
    } else if (choice == 2) {
      print('Opening settings...');
    }
  } while (choice != 3);

  print('Goodbye!');
}
```

### Comparing Loop Types

| Loop Type  | Best For                            | Condition Check       |
| ---------- | ----------------------------------- | --------------------- |
| `for`      | Known number of iterations          | Before each iteration |
| `for-in`   | Going through collections           | Before each iteration |
| `while`    | Unknown iterations, may run 0 times | Before each iteration |
| `do-while` | Must run at least once              | After each iteration  |

### break and continue

Sometimes you need to control the flow inside a loop:

**break - Exit the loop immediately**

```dart
void main() {
  // Find the first even number
  for (int i = 1; i <= 10; i++) {
    if (i % 2 == 0) {
      print('First even number: $i');
      break;  // Exit the loop
    }
  }
  print('Done!');
}
// Output:
// First even number: 2
// Done!
```

**continue - Skip to the next iteration**

```dart
void main() {
  // Print only odd numbers
  for (int i = 1; i <= 10; i++) {
    if (i % 2 == 0) {
      continue;  // Skip even numbers
    }
    print('Odd: $i');
  }
}
// Output:
// Odd: 1
// Odd: 3
// Odd: 5
// Odd: 7
// Odd: 9
```

### Nested Loops

You can put loops inside loops:

```dart
void main() {
  // Print a 3x3 grid of stars
  for (int row = 1; row <= 3; row++) {
    for (int col = 1; col <= 3; col++) {
      print('Row $row, Col $col');
    }
    print('---');
  }
}
// Output:
// Row 1, Col 1
// Row 1, Col 2
// Row 1, Col 3
// ---
// Row 2, Col 1
// ... and so on
```

**Real example: Multiplication table**

```dart
void main() {
  for (int i = 1; i <= 3; i++) {
    for (int j = 1; j <= 3; j++) {
      print('$i x $j = ${i * j}');
    }
    print('---');
  }
}
```

## 💡 Key Takeaways

- **for loops** are best when you know the exact number of iterations
- **for-in loops** are perfect for iterating through collections
- **while loops** repeat while a condition is true (may run 0 times)
- **do-while loops** always run at least once
- **break** exits a loop immediately
- **continue** skips to the next iteration
- Be careful to avoid infinite loops!

## 🎯 Exercises

### 🎯 Exercise 1: Sum of Numbers

**Difficulty**: Beginner

**Task**: Use a for loop to calculate the sum of numbers from 1 to 10.

**Solution**:

```dart
void main() {
  int sum = 0;

  for (int i = 1; i <= 10; i++) {
    sum += i;
  }

  print('Sum of 1 to 10 is: $sum');
}
// Output: Sum of 1 to 10 is: 55
```

**Explanation**: We start with sum = 0, then add each number from 1 to 10.

---

### 🎯 Exercise 2: FizzBuzz

**Difficulty**: Intermediate

**Task**: Print numbers 1 to 20, but:

- For multiples of 3, print "Fizz"
- For multiples of 5, print "Buzz"
- For multiples of both, print "FizzBuzz"

**Solution**:

```dart
void main() {
  for (int i = 1; i <= 20; i++) {
    if (i % 3 == 0 && i % 5 == 0) {
      print('FizzBuzz');
    } else if (i % 3 == 0) {
      print('Fizz');
    } else if (i % 5 == 0) {
      print('Buzz');
    } else {
      print(i);
    }
  }
}
```

**Explanation**: Check for both 3 AND 5 first (FizzBuzz), then check each individually.

---

### 🎯 Exercise 3: Guess the Number

**Difficulty**: Intermediate

**Task**: Create a simple guessing game using a while loop. The secret number is 7, and the player gets 3 attempts.

**Solution**:

```dart
void main() {
  int secretNumber = 7;
  int attempts = 0;
  int maxAttempts = 3;
  bool found = false;

  // Simulating guesses
  List<int> guesses = [5, 8, 7];

  while (attempts < maxAttempts && !found) {
    int guess = guesses[attempts];
    print('Attempt ${attempts + 1}: Guessing $guess');

    if (guess == secretNumber) {
      print('Correct! You found it! 🎉');
      found = true;
    } else if (guess < secretNumber) {
      print('Too low!');
    } else {
      print('Too high!');
    }

    attempts++;
  }

  if (!found) {
    print('Game over! The number was $secretNumber');
  }
}
```

**Explanation**: The while loop continues until we find the number OR run out of attempts.

---

### 🎯 Exercise 4: Pattern Printing

**Difficulty**: Beginner

**Task**: Print this pattern using nested loops:

```
*
**
***
****
*****
```

**Solution**:

```dart
void main() {
  for (int row = 1; row <= 5; row++) {
    String stars = '';
    for (int col = 1; col <= row; col++) {
      stars += '*';
    }
    print(stars);
  }
}
```

**Explanation**: The outer loop controls rows. The inner loop adds stars equal to the row number.

---

### 🎯 Exercise 5: Skip and Stop

**Difficulty**: Intermediate

**Task**: Print numbers 1-20, but skip multiples of 3 and stop completely if you reach 17.

**Solution**:

```dart
void main() {
  for (int i = 1; i <= 20; i++) {
    if (i == 17) {
      print('Reached 17, stopping!');
      break;
    }

    if (i % 3 == 0) {
      continue;  // Skip multiples of 3
    }

    print(i);
  }
}
// Output: 1, 2, 4, 5, 7, 8, 10, 11, 13, 14, 16, Reached 17, stopping!
```

**Explanation**: Use `continue` to skip multiples of 3, and `break` to stop at 17.

---

## 🚀 What's Next?

You've mastered loops! 🎉

In the next chapter, **Functions**, you'll learn how to organize your code into reusable blocks. This is a game-changer for writing clean, maintainable programs!

---

📖 Previous: [Control Flow](04-control-flow.md) | Next: [Functions](06-functions.md) ➡️
