# 🔢 FizzBuzz — Python
 
A classic programming exercise implemented in Python.
 
## 📌 Problem Statement
 
Print numbers from **1 to 100** with the following rules:
 
- If a number is divisible by **both 3 and 5** → print `FizzBuzz`
- If a number is divisible by **5 only** → print `Buzz`
- If a number is divisible by **3 only** → print `Fizz`
- Otherwise → print the **number itself**
## 🚀 Code
 
```python
for number in range(1, 101):
    if number % 3 == 0 and number % 5 == 0:
        print("FizzBuzz")
    elif number % 5 == 0:
        print("Buzz")
    elif number % 3 == 0:
        print("Fizz")
    else:
        print(number)
```
 
## 📤 Sample Output
 
```
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
...
```
 
## ▶️ How to Run
 
```bash
python fizzbuzz.py
```
 
> Make sure Python 3 is installed on your system.
 
## 🧠 Concepts Used
 
- `for` loop
- Modulo operator `%`
- Conditional statements (`if`, `elif`, `else`)
## 👤 Author
 
**Taha** — [GitHub](https://github.com/NinjaVinja)
