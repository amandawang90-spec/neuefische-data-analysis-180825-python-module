
# 🤖🔍 Python Conditions: Student Handout


# 🤖 The Tale of Rolo, the Decision-Making Robot

On the same Python-powered island 🌴, our friend Pip has built a smart robot named **Rolo**.

Rolo is special because he can **make decisions**. But he’s still learning…

One day, Pip sends Rolo down a path that **splits in two**.

At the fork in the road, there’s a **sign**. Pip tells Rolo:

> 🧭 “If the sign says ‘Pizza Ahead’, go to the right.
> 
> 
> Otherwise, go to the left.”
> 

Now Rolo needs to follow the rule.

In Python, Pip writes:

```python

if sign == "Pizza Ahead":
    go("right")
else:
    go("left")

```
Just like that, Rolo made his **first decision**!
---

## 💡 What Rolo Is Learning

Rolo learns how to:

- **Check conditions**: Is something true?
- **Make decisions**: What to do if it is — and what to do if it isn’t

This is the beginning of **conditional logic** — the power to choose what code runs!




## 📘 What Are Conditions?

In Python, **conditions** let your program **make decisions** based on whether something is **true or false**.

Think of it like asking:

> 🧠 "If this is true... what should I do?"
>



## 🧠 Python Conditional Keywords

| Keyword | What it does |
| --- | --- |
| `if` | Checks a condition |
| `elif` | Checks another condition if the first is false |
| `else` | Runs if nothing else matched |

---

## 🧪 Examples


## Examples:

```python
python

age = 15

if age >= 18:
    print("You're an adult!")
elif age >= 13:
    print("You're a teenager!")
else:
    print("You're a kid!")

```

### 🧾 Output:

```
python

You're a teenager!

```

---

## 🛠️ Comparison Operators

These help compare values inside `if` statements:

| Operator | Meaning | Example | Result |
| --- | --- | --- | --- |
| `==` | Equal to | `5 == 5` | `True` |
| `!=` | Not equal to | `5 != 3` | `True` |
| `>` | Greater than | `10 > 3` | `True` |
| `<` | Less than | `3 < 7` | `True` |
| `>=` | Greater than or equal | `5 >= 5` | `True` |
| `<=` | Less than or equal | `4 <= 6` | `True` |

---

## 🔄 Combining Conditions

Use **and**, **or**, and **not** to mix multiple checks:

```python

temperature = 25
is_sunny = True

if temperature > 20 and is_sunny:
    print("Perfect day to go outside!")

```

---

## 💬 Your Turn: Try These!

1. Write a program that checks if someone passed an exam (score >= 50).
2. Write a program that prints "Good morning!" only if the time is less than 12.
3. Create a program that tells Rolo what to wear:
    
    ```python
   
    weather = "cold"
    # Rolo should wear a jacket if it’s cold
    
    ```
    

---

## 🎯 Why This Matters

Conditional logic helps programs **adapt** to situations:

- Games 🎮: “If player health <= 0, game over”
- Websites 🌐: “If user is logged in, show dashboard”
- Apps 📱: “If it’s dark, switch to night mode”

Conditions make your programs **smart and responsive**!


## 🧠 Final Tip

Indentation is **super important** in Python!

```python

if hungry:
    print("Grab a snack!")  # This line must be indented!

```

