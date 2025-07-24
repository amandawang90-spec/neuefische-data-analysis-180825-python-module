# ⚙️🐍 **Python Functions: Student Handout**

### *Rolo Learns to Work Smarter, Not Harder*

---

## 📖 The Story: Rolo’s Repeated Tasks

Pip watches Rolo doing lots of small jobs over and over:

> “Rolo, you’re taking the same steps again and again!
> 
> 
> Why don’t we teach you a special trick called a **function**?”
> 

Pip explains:

> “A function is like a little machine — you give it instructions once, and then you can use it anytime you want, without rewriting everything!”
> 

---

## 🧠 What Is a Function?

A **function** is a named block of code that you can **reuse** whenever you want.

- You **define** it once
- You **call** it whenever you need it
- It can take **inputs** (called *parameters*)
- It can give back **outputs** (called *return values*)

---

## 🧪 Example: Rolo’s Greeting Function

Pip teaches Rolo how to greet people:

```python

def greet(name):
    print("Hello, " + name + "!")

greet("Pip")
greet("Rolo")

```

🖨️ Output:

```

Hello, Pip!
Hello, Rolo!

```

---

## 🔍 How It Works

- `def greet(name):` means **define** a function called `greet` that takes one input called `name`
- The code indented under the definition runs whenever you call `greet()`
- `print("Hello, " + name + "!")` uses the input to personalize the message
- Calling `greet("Pip")` runs the function with `"Pip"` as the input

---

## ✍️ Functions Without Parameters

Sometimes functions don’t need extra information:

```python

def say_hello():
    print("Hello!")

say_hello()

```

---

## 🔄 Functions with Return Values

Functions can **send back** a result for you to use:

```python

def add(a, b):
    return a + b

result = add(3, 4)
print(result)  # Output: 7

```

---

## 🧰 Quick Tips

- Use functions to **organize code** and avoid repetition
- Choose **clear names** for your functions and parameters
- Use `return` when you want to give back a result
- Call functions by their **name and parentheses**

---

## 🎯 Your Turn: Rolo’s Task Machine

1. Define a function `square(num)` that returns the square of a number.
2. Call `square(5)` and print the result.
3. Define a function `shout(message)` that prints the message in uppercase.
4. Call `shout("hello world")`.

---

## 🚀 Why This Matters

Functions help programmers:

- Write cleaner, easier-to-read code
- Reuse code without copying it
- Break big problems into smaller, manageable pieces
- Build complex programs step by step
