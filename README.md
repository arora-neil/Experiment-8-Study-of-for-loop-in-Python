# AIM: To study and understand the concept, syntax, and working of the for loop in Python and to implement it for performing various tasks.


# THEORY:
  A for loop in Python is a control statement used to execute a block of code repeatedly for each item in a sequence.
 
  It is mainly used when the number of iterations is known or when iterating over a collection such as a list, tuple, string, dictionary, or range of numbers.
 
  Definition: A for loop iterates over a sequence (like list, string, tuple, etc.) and executes the given block of code once for each element in that sequence.
 
  Working of For Loop:
   
   The loop starts by taking the first element from the sequence.
  
   The block of code inside the loop executes.
  
   The loop moves to the next element.
 
   This process continues until all elements are processed.
  
   When no elements remain, the loop stops automatically.

# Algorithm:
1. to print numbers from 1 to 5

Start

Initialize the loop using range(1, 6).

Assign the value 1 to variable i.

Print the value of i.

Increase the value of i by 1.

Check if i is less than 6.

--->If Yes, repeat Steps 4–6.

--->If No, exit the loop.

2. PRINT EVEN NUMBERS FROM 2 TO 10
Start

Initialize the loop using range(2, 11, 2)
(Start = 2, Stop = 11, Step = 2)

Assign the value 2 to variable i.

Print the value of i.

Increase the value of i by 2.

Check if i is less than 11.

--->If Yes, repeat Steps 4–6.

--->If No, exit the loop.

Stop

3. TO PRINT THE SUM OF FIRST N NUMBERS.

Start

Input the value of N from the user.

Initialize a variable sum and set it to 0.

Start a for loop from i = 1 to N (inclusive).

Add the current value of i to sum.

Repeat Step 5 until i becomes greater than N.

After the loop ends, display the value of sum.

Stop

4. Algorithm for 3x3 matrix display

Start

Define a 3×3 matrix A with given elements.

Initialize outer loop with i = 0 to 2 (rows).

For each value of i, initialize inner loop with j = 0 to 2 (columns).

Print the element A[i][j] with a space.

Repeat Step 5 until all columns in the current row are printed.

After finishing one row, print a new line.

Repeat Steps 4–7 until all rows are printed.

Stop

5.  Multiplication of two 3X3 matrices using for loop

Start

Define matrix A (3×3).

Define matrix B (3×3).

Create a result matrix of size 3×3 and initialize all elements to 0.

Start outer loop to iterate through rows of matrix A

---> i = 0 to len(A) - 1

Start second loop to iterate through columns of matrix B

---> j = 0 to len(B[0]) - 1

Start third loop to iterate through rows of matrix B (or columns of A)

---> k = 0 to len(B) - 1

Multiply the corresponding elements:

---> result[i][j] = result[i][j] + (A[i][k] * B[k][j])


Repeat Step 8 until all values of k are processed.

Repeat Steps 6–9 until all columns are processed.

Repeat Steps 5–10 until all rows are processed.

Display the message: "Result of matrix multiplication:"

Print each row of the result matrix.

Stop

6. to accept three digits and print all the possible combinations and the numbers should not be repeated.

Start

Display the message:

--->"Enter three different single digits:"

Input the first digit and store it in digit1.

Input the second digit and store it in digit2.

Input the third digit and store it in digit3.

Check whether the digits are distinct:

--->If digit1 == digit2 OR

--->digit1 == digit3 OR

--->digit2 == digit3

---> Print error message: "The digits must be different."

--->Stop the program.

Otherwise:

---> Store the digits in a list digits = [digit1, digit2, digit3].

---> Display the message: "Possible combinations:"

Start outer loop with i = 0 to 2.

Start second loop with j = 0 to 2.

Start third loop with k = 0 to 2.

Check if indices are different:

--->If i ≠ j AND j ≠ k AND i ≠ k,

then:

------>Form a combination using digits[i], digits[j], digits[k].

------>Print the combination.

Repeat until all loop iterations are completed.

Stop

7. to make right angle triangle.

Start

Initialize the loop using range(5, 0, -1)

--->Start = 5

--->Stop = 0 (not included)

--->Step = -1 (decrement by 1)

Assign the value 5 to variable i.

Print the symbol $ repeated i times.

Decrease the value of i by 1.

Check if i is greater than 0:

--->If Yes, repeat Steps 4–6.

--->If No, exit the loop.

Stop

8. Pyramid pattern:

Start

Assign the value 5 to the variable rows.

Start a for loop with i ranging from 1 to rows (inclusive).

For each iteration:

--->Calculate the number of spaces: (rows - i).

--->Calculate the number of stars: i.

Print:

--->" " (space) repeated (rows - i) times, and

--->"* " repeated i times.

Repeat Steps 4–5 until i becomes greater than rows.

Stop

# Conclusion:
In this experiment, the objectives were successfully achieved by implementing the required Python programs using appropriate control structures and logic. 

The concepts of loops, conditional statements, and user input handling were applied effectively to solve the given problems. 

The execution of the programs demonstrated a clear understanding of algorithm design and step-by-step problem solving.

Through this experiment, practical knowledge of Python programming was strengthened, especially in writing efficient and logically structured code.

The results obtained were accurate and verified through proper testing, confirming the correctness of the implemented solutions.
