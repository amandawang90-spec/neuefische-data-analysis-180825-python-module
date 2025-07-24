
# 🗂️🐍 Python Dictionaries: Student Handout

## 📖 The Story: Rolo’s Secret Storage

After packing Pip’s backpack using a list, Rolo had another idea:

> “What if we store items with labels, like a real inventory?”
> 

So instead of just knowing *what* is packed, Rolo wanted to know **how many** of each item was packed.

Pip agreed and said:

> “Let’s create a dictionary! That way, we can pair each item with its quantity.”
> 

Rolo typed:

```python
inventory = {
    "map": 1,
    "flashlight": 2,
    "snacks": 5
}

```

📦 This is a **Python dictionary** — a collection of **key–value pairs**.

---

## 🧠 What Is a Dictionary?

A **dictionary** in Python stores **related information** using:

- **Keys** 🗝️ (like "flashlight")
- **Values** 📦 (like 2)

Think of it like a **real dictionary**:

You look up a **word (key)** and find its **definition (value)**.

---

## 🧪 Dictionary Example

```python
# Dictionary of items
inventory = {
    "rope": 1,
    "compass": 1,
    "snacks": 3
}

```

- `"snacks"` is the **key**
- `3` is the **value**

Together: `"snacks": 3`

---

## 🔍 Accessing Values

```python
print(inventory["snacks"])  # Output: 3

```

This tells Rolo how many snacks are in the bag.

---

## ✍️ Adding and Changing Items

### Add something new:

```python
inventory["water bottle"] = 1

```

### Update an existing item:

```python

inventory["snacks"] = 6

```

---

## 🗑️ Removing Items

Rolo decides to remove the compass:

```python
del inventory["compass"]

```

---

## 🔁 Looping Through a Dictionary

```python

for item in inventory:
    print(item, "→", inventory[item])

```

🖨️ Output:

```
rope → 1
snacks → 6
water bottle → 1

```

---

## 🧰 Useful Dictionary Functions

| Function | Description |
| --- | --- |
| `dict[key]` | Access value for a key |
| `dict[key] = value` | Add or update item |
| `del dict[key]` | Remove a key-value pair |
| `len(dict)` | Count of pairs |
| `in` | Check if a key exists |
| `.keys()` | List of all keys |
| `.values()` | List of all values |
| `.items()` | List of (key, value) pairs |

---

## 🧪 Your Turn: Rolo’s Updated Inventory

1. Create a dictionary called `bag` with `"hat": 1` and `"book": 2`.
2. Add `"binoculars"` with value 1.
3. Update the number of books to 3.
4. Delete the hat.
5. Print every item and its quantity using a loop.

---

## 🚀 Why This Matters

Dictionaries are powerful for storing **structured, labeled data**:

- 🧑‍💻 User profiles (name, age, email)
- 📦 Inventories in games
- 🌡️ Sensor readings
- 📅 Events with dates and locations

They help you **organize data** clearly and access it fast.

---
