# ELEC2645 Unit 1.1 Activity 4 If...Else

C uses comparison statements similar to those in maths e.g. `<` less than, `>=` greater than or equal to, `==` equals or `!=` not equal to.

A comparison _condition_ would be something like `x == y` which is either `true` or `false`. We can use these conditions to select which parts of the code are executed and to perform different actions. The there are most commonly found in `if` and `else` statements.

```c
if (condition) {
  // code which runs if condition is true
} else {
  // code which runs if condition is false
}
```

### 1 Run code

The program `main.c` needs compiling before it can run. In the terminal you can type `gcc main.c -o main.out` and then `./main.out` to run the new program

### 2 The assignment

Ask the user to enter a number, and then use an if else statement to return "The number is even" or "The number is odd". Please match the strings exactly, and make sure they are the final line printed to the terminal. Hint - use the modulus operator `%` to test if the number is even.

### 3 Test command

In the terminal run `make test` which will build `main.c` to create `main.out` if not done already, then run the test script `test.sh`. You should see the message "All test passed :D" if your code is working.

### 4 Submit Solution

Once you have solved the task, you must submit the changes so the autograder runs. To do this you must commit changes and then publish them to the repository.

To do this:

- Switch to `Source Control` tab on the left hand side
- Stage the files you have changed by clicking `+`
- Type a _meaningful_ commit message in the text box then hit `Commit`
- Hit `Sync Changes` to send updates to to the remote repository on github
- The autograder will run in the background, you can check the results on the repository page