# 🔁🐍 **Python While Loops: Student Handout**

### *Rolo’s Repeat Adventure*

---

## 📖 The Story: Rolo Keeps Exploring

Rolo loves exploring the island 🌴. Pip tells Rolo:

> “Keep walking forward until you find the shiny treasure chest!”
> 

Rolo doesn’t know how many steps that will take — it could be 3 steps, or 10, or more.

Pip explains:

> “You’ll need a while loop — it keeps repeating your steps as long as you haven’t found the treasure.”
> 

---

## 🧠 What Is a While Loop?

A **while loop** repeats a block of code **as long as a condition is true**.

It’s perfect when you don’t know how many times you’ll repeat something — you just keep going until the condition changes.

---

## 🧪 Example: Rolo Walks Until Treasure

```python

steps = 0
found_treasure = False

while not found_treasure:
    steps += 1
    print("Rolo takes step", steps)
    if steps == 5:
        found_treasure = True

print("Treasure found after", steps, "steps!")

```

🖨️ Output:

```

Rolo takes step 1
Rolo takes step 2
Rolo takes step 3
Rolo takes step 4
Rolo takes step 5
Treasure found after 5 steps!

```

---

## 🔍 How It Works

- `while not found_treasure:` means “keep doing the next steps **while** we haven’t found the treasure.”
- Inside the loop, Rolo takes one step at a time (`steps += 1`)
- When `steps` reaches 5, Rolo finds the treasure and stops the loop

---

## ⚠️ Important: Avoid Infinite Loops!

A **while loop must eventually stop** — if the condition never becomes false, the loop runs forever!

Example of an infinite loop:

```python

while True:
    print("This will never stop!")

```

---

## 🧰 Useful Tips

- Change variables inside the loop to avoid infinite loops
- Use `break` to exit a loop early (advanced)
- You can use while loops with input or other conditions

---

## 🎯 Your Turn: Help Rolo Explore!

1. Create a variable `count = 0`
2. Write a while loop that runs while `count < 4`
3. Inside the loop, print `“Step”` and the count, then add 1 to `count`
4. Print “Rolo finished walking!” after the loop

---

## 🚀 Why This Matters

While loops help you:

- Repeat **unknown numbers** of times
- Wait for conditions to change
- Create games, wait for user input, or process tasks step-by-step
