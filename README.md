Description

**This project is a simple Python program that checks whether a given number is a prime number or not a prime number.
A prime number is a number greater than 1 that has only two factors: 1 and itself.**

Examples of prime numbers: 2, 3, 5, 7, 11
Examples of non-prime numbers: 4, 6, 8, 9, 10

**How the Program Works**

The program asks the user to enter a number.

It checks how many numbers can divide the input number.

If the number has exactly two factors, it is considered a prime number.

Otherwise, it is not a prime number.

**Python Code**
num = int(input("Enter a number: "))
count = 0

for i in range(1, num + 1):
    if num % i == 0:
        count += 1

if count == 2:
    print("Prime number")
else:
    print("Not a prime number")
**Requirements
**
Python 3.x installed on your system

**How to Run**

Save the file as prime_number.py

Open a terminal or command prompt.

Run the following command:

python prime_number.py

Enter a number when prompted.

**Example Output**
Enter a number: 7
Prime number: No

Aarisha Talan 
