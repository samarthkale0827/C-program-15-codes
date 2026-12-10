# C Programming Laboratory II — 24 Experiments

GitHub-ready collection based on the uploaded assignment sheet (Programming Laboratory-II, C Programming).

## Contents
01. **Hello World** — `Experiment_01.c`
02. **Arithmetic Operations** — `Experiment_02.c`
03. **Area of Geometrical Shapes** — `Experiment_03.c`
04. **Electricity Bill** — `Experiment_04.c`
05. **Time to Seconds Conversion** — `Experiment_05.c`
06. **Arithmetic Relational and Logical Operators** — `Experiment_06.c`
07. **Factorial of a Number** — `Experiment_07.c`
08. **Leap Year Check** — `Experiment_08.c`
09. **Fibonacci Sequence** — `Experiment_09.c`
10. **Simple Calculator Using Switch** — `Experiment_10.c`
11. **Binary to Decimal and Decimal to Binary** — `Experiment_11.c`
12. **Print Two Star Patterns** — `Experiment_12.c`
13. **Multiplication Table** — `Experiment_13.c`
14. **Sum of Even Numbers in a Range** — `Experiment_14.c`
15. **Maximum and Minimum in an Array** — `Experiment_15.c`
16. **Print a 3x3 Matrix Using Array** — `Experiment_16.c`
17. **Addition and Subtraction of Two Matrices** — `Experiment_17.c`
18. **Multiplication of Two Matrices** — `Experiment_18.c`
19. **Factorial Using Function** — `Experiment_19.c`
20. **Swap Two Integers Using Call by Value** — `Experiment_20.c`
21. **Maximum and Minimum Using Function** — `Experiment_21.c`
22. **Swap Two Integers Using Pointers** — `Experiment_22.c`
23. **Sum and Average Using Pointers** — `Experiment_23.c`
24. **File Handling: Sum Numbers from Input File** — `Experiment_24.c`

## Compile and run
Install a C compiler such as GCC. Open a terminal in this folder and run:

```bash
gcc Experiment_01.c -o experiment
./experiment
```

Replace `01` with the required experiment number. On Windows, run `experiment.exe` instead of `./experiment`.

## Notes
- Each experiment is a separate, standalone C program.
- Experiment 4 uses example slab rates (first 100 units at Rs 1.50, next 100 at Rs 2.50, remaining units at Rs 4.00). Change these rates to match your electricity board or faculty instructions.
- Experiment 20 demonstrates call by value: changes inside the function do not change the original variables.
- For Experiment 24, create a text file named `input.txt` in the same folder as the executable and put numeric values separated by spaces or new lines. The program writes the result to `output.txt`.
- Sample inputs and expected outputs are summarized below; spacing and prompts may differ slightly when running.

## Sample runs
### Experiment 01: Hello World
- Sample input: `(No input required)`
- Expected result: Hello, World!

### Experiment 02: Arithmetic Operations
- Sample input: `10 5`
- Expected result: Addition = 15.00; Subtraction = 5.00; Multiplication = 50.00; Division = 2.00

### Experiment 03: Area of Geometrical Shapes
- Sample input: `2 then 5 4`
- Expected result: Rectangle area = 20.00

### Experiment 04: Electricity Bill
- Sample input: `250`
- Expected result: Electricity bill = Rs. 650.00

### Experiment 05: Time to Seconds Conversion
- Sample input: `1 2 3`
- Expected result: Total seconds = 3723

### Experiment 06: Arithmetic Relational and Logical Operators
- Sample input: `8 3`
- Expected result: a+b=11, a-b=5, a*b=24; a/b=2, a%b=2

### Experiment 07: Factorial of a Number
- Sample input: `5`
- Expected result: 5! = 120

### Experiment 08: Leap Year Check
- Sample input: `2024`
- Expected result: 2024 is a leap year.

### Experiment 09: Fibonacci Sequence
- Sample input: `7`
- Expected result: 0 1 1 2 3 5 8

### Experiment 10: Simple Calculator Using Switch
- Sample input: `12 + 4`
- Expected result: Result = 16.00

### Experiment 11: Binary to Decimal and Decimal to Binary
- Sample input: `1 then 1011`
- Expected result: Decimal = 11

### Experiment 12: Print Two Star Patterns
- Sample input: `(No input required)`
- Expected result: Pattern 1: 1 to 4 stars; Pattern 2: 4 to 1 stars

### Experiment 13: Multiplication Table
- Sample input: `5`
- Expected result: 5 x 1 = 5 ... 5 x 10 = 50

### Experiment 14: Sum of Even Numbers in a Range
- Sample input: `1 10`
- Expected result: Sum of even numbers = 30

### Experiment 15: Maximum and Minimum in an Array
- Sample input: `5 then 4 9 1 7 3`
- Expected result: Maximum = 9; Minimum = 1

### Experiment 16: Print a 3x3 Matrix Using Array
- Sample input: `1 2 3 4 5 6 7 8 9`
- Expected result: 1 2 3 / 4 5 6 / 7 8 9

### Experiment 17: Addition and Subtraction of Two Matrices
- Sample input: `2 2; matrix A: 1 2 3 4; matrix B: 5 6 7 8`
- Expected result: Addition: 6 8 / 10 12; Subtraction: -4 -4 / -4 -4

### Experiment 18: Multiplication of Two Matrices
- Sample input: `2 2; A: 1 2 3 4; B: 5 6 7 8`
- Expected result: 19 22 / 43 50

### Experiment 19: Factorial Using Function
- Sample input: `6`
- Expected result: Factorial = 720

### Experiment 20: Swap Two Integers Using Call by Value
- Sample input: `10 20`
- Expected result: Inside function: a=20, b=10; original x=10, y=20

### Experiment 21: Maximum and Minimum Using Function
- Sample input: `12 7`
- Expected result: Minimum = 7; Maximum = 12

### Experiment 22: Swap Two Integers Using Pointers
- Sample input: `10 20`
- Expected result: After swap: x=20, y=10

### Experiment 23: Sum and Average Using Pointers
- Sample input: `4 then 10 20 30 40`
- Expected result: Sum = 100; Average = 25.00

### Experiment 24: File Handling: Sum Numbers from Input File
- Sample input: `Create input.txt containing: 10 20 30`
- Expected result: Count = 3; Sum = 60.00; output.txt created

## Upload to GitHub
1. Sign in to GitHub and create a **New repository**.
2. Give it a name such as `C-Programming-Lab-24-Experiments`.
3. Choose Public or Private, then create the repository.
4. Select **Add file → Upload files** and upload all `.c` files plus this `README.md` (or upload the ZIP contents after extracting).
5. Select **Commit changes**. Your code files will appear on your GitHub profile in the repository.
