# 🔄🐍 **Python For Loops: Student Handout**

### *Pip & Rolo’s Repeating Adventures*

---

## 📖 The Story: Rolo’s Packing Inspection

Pip has packed the backpack, but now Rolo wants to **check each item one by one**.

Rolo says:

> “Instead of looking at just one item, I want to look at every item in the backpack!”
> 

Pip explains:

> “Great idea! That’s what a for loop does — it repeats actions for every item in a list or collection.”
> 

---

## 🧠 What Is a For Loop?

A **for loop** in Python lets you:

- **Repeat a block of code**
- **For every item** in a list, string, or other collections
- **Easily automate repetitive tasks**

---

## 🧪 Example: Checking Backpack Items

```python
python

backpack = ["map", "flashlight", "energy bar", "water bottle"]

for item in backpack:
    print("Checking:", item)

```

🖨️ Output:

```

Checking: map
Checking: flashlight
Checking: energy bar
Checking: water bottle

```

---

## 🔍 How It Works

- `for item in backpack:` means:
    
    “For **each item** in the list called `backpack`…”
    
- The indented code below runs **once per item**
- `item` is a **variable name** that holds the current list element

---

## 🔁 Looping Over Strings

You can also loop through **characters** in a string:

```python

message = "Hi Rolo"

for letter in message:
    print(letter)

```

---

## 🔢 Using `range()` to Loop Over Numbers

Sometimes you want to repeat something a specific number of times:

```python

for i in range(5):
    print("Step", i)

```

🖨️ Output:

```
vbnet
CopyEdit
Step 0
Step 1
Step 2
Step 3
Step 4

```

`range(5)` means numbers from **0 up to (but not including) 5**.

---

## 🧰 Quick Tips

- Always **indent** the code inside the loop!
- Variable names like `item`, `letter`, or `i` are placeholders you can choose
- You can loop over **lists, strings, ranges**, and more

---

## 🎯 Your Turn: Loop with Rolo

1. Create a list `tools = ["rope", "compass", "knife"]`
2. Write a for loop to print each tool with `"Tool:"` before it.
3. Loop over the string `"Python"` and print each letter.
4. Use `range(3)` to print `"Counting:"` followed by numbers 0 to 2.

---

## 🚀 Why This Matters

Loops help your programs:

- **Work efficiently** with many items
- Avoid writing repetitive code
- Do tasks like processing user input, generating patterns, or analyzing data
