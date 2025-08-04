# The Bash Command Line

**Note**:  
This tutorial was adapted from the original [Bash tutorial](https://github.com/krother/bash_tutorial)  
by **Dr. Kristian Rother (© 2010)**, which was published under the Creative Commons Attribution Share-alike License 4.0.  
Adapted by **Paul Wlodkowski** (2019).

You can find the full sources on [https://github.com/krother/bash_tutorial](https://github.com/krother/bash_tutorial).

---

## Introduction

This tutorial introduces **bash**, a Unix shell and command line language native to most Linux distributions as well as macOS.  
In this interactive tutorial, you can learn commands to navigate directories, manipulate files, and run programs.  
If you have no previous experience with Unix-like systems or only know a few commands but would like to know more, this tutorial is a great start.

**Note**:  
*This tutorial was originally prepared for Ubuntu Linux, but it works on macOS, Cygwin, Windows Subsystem for Linux (WSL), and Git Bash, given that Python 3 is installed on your system.*

---

## Goal

In this tutorial, you will be looking for a word with 11 characters:

![solution.png](images/solution.png)

All characters are hidden in the exercises below.

---

## Preparations

All exercises can be solved using a **Unix-like terminal** (including macOS terminal) as well as **Windows Subsystem for Linux (WSL)** and **Git Bash** for Windows.

1. Open a bash terminal and navigate to an appropriate workspace / directory.
2. Clone the repository:  
   ```bash
   git clone https://github.com/spicedacademy/bash_tutorial.git
   ```
   

Once cloned, navigate into the bash_tutorial directory.


## 📁 2. Directories and Files

### 🧭 Navigating Directories

The **first character** is hidden in a file somewhere in the `exercise_1/` directory tree.

Use:

```bash
  cd <directory_name>
  ```
To move into directories.

- List directory contents:
  ```bash
  ls
  ```

- Move up one level:
  ```bash
  cd ..
  ```

- Go back to your home folder:
  ```bash
  cd
  ```

---

Look for a directory named solution_1.1 and list its contents.

### 🕵️ Show a Hidden File

Some files are hidden. To show them:

```bash
ls -a
```

The **second character** is in the same directory as the first, but inside a hidden file.

---

### 🧨 Execute a Program

Go to `exercise_1/directoryB/` and run the shell script:

```bash
source program.sh
```

This reveals the **third character**.

---

### 📏 Find Out File Size and Use ASCII

Navigate to `exercise_1/directoryC/` and list file info:

```bash
ls -l
```

Find the file size (in bytes), then convert the number to a character using the ASCII table.

**Example:**  
If the file size is `65`, the **fourth character** is **A** (ASCII 65).

**Hint:** Use `[TAB]` to autocomplete filenames and directory names.

---



##  3. Edit Text Files

Navigate back to the root of the tutorial, then into `exercise_2`:

```bash
cd ../exercise_2
```

### 📄 See What's in a Text File

The **fifth character** is in `solution_2.1.txt`. View its content with:

```bash
less solution_2.1.txt
```

**Hint:** Press `q` to quit.

---

### 📝 Edit Text Files

To get the **sixth character**, create a file using:

```bash
nano <filename>
```

After editing, save and exit. The sixth character is the **letter following the key used to save** (write out) the file (check the shortcut shown in nano — usually `^O` → Ctrl + O → letter **P**).

---

## 📂 4. Copy and Remove Files

Navigate into `exercise_3`:

```bash
cd ../exercise_3
```

### 📁 Create a Directory and Copy Files

To find characters **seven and eight**, do the following:

- Create a directory:
  ```bash
  mkdir solution
  ```

- Copy files:
  ```bash
  cp part1/* solution/
  cp part2/* solution/
  ```

- Check copied files:
  ```bash
  ls -l solution/*
  ```

---

### 🗑️ Removing Files

Inside the `data/` directory, delete all files with a **Y** in the name:

```bash
rm *Y*
```

The **ninth and tenth characters** are in the files that remain.

**Hint:**

- Remove an empty directory:
  ```bash
  rmdir <directory_name>
  ```

- Remove a directory and all its contents:
  ```bash
  rm -rf <directory_name>
  ```

**Warning:**  
Use caution with `rm` and `*` — you can accidentally delete everything in a directory.

---

## 🐍 5. Python Interpreter

Navigate to `exercise_4`:

```bash
cd ../exercise_4
```

Run the script:

```bash
python (or python3 if you are on Mac) file.py
```

The **final character** will be printed to the console.

---

🎉 Great job! You've now completed the Bash tutorial exercises.






