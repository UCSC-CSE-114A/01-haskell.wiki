# Assignment 1: Haskell Crash Course (97 points)

The objective of this assignment is for you to develop some basic familiarity with the Haskell programming language, which we'll be using throughout the rest of the course.

We use Haskell in this course for two reasons.  First, Haskell is a language that is well suited for writing *programs that operate on programs* (like interpreters, compilers, and program analyzers), which are central to the field of programming languages.  Second, Haskell is itself an example of a modern and sophisticated programming language design.  (But you don't have to take our word for it -- see [Matt Might's discussion of why you should learn Haskell](https://matt.might.net/articles/best-programming-languages/).)

## Submission Instructions

To submit your code, first commit and push your repository to GitHub.  Then, submit to the autograder using the instructions below.  **It's not enough to push to GitHub -- you need to actually submit to the autograder to receive credit!**

You must include at the top level of your assignment repository a file called `INTEGRITY.md` that gives credit to all sources you used while working on the assignment. See [Assignment 0](https://github.com/UCSC-CSE-114A/00-lambda/wiki/README) for an example of the  level of detail that is expected. Thorough citation is the way to avoid running afoul of accusations of misconduct.

When you have completed the assignment, submit your files to the autograder using `autograder-py`, which is the autograder's command-line client program (or "autograder client" for short).

You may already have the autograder client installed if you've used it in other classes.  If not, install it by running the following command from the command line:

```shell
$ pip3 install autograder-py
```

(The `$` above is not part of the command; it just indicates that the command should be run at the command line.  We use this same convention throughout this assignment description.)

You need to have Python installed on your system to use the autograder client. If you are using the [CSE 114A Dev Container](https://github.com/UCSC-CSE-114A/cs114a-devcontainer), the autograder client is already installed.

To submit code to the autograder, you will need to specify some configuration settings at the command line.

Submit your code by running the following command from the command line when at the top level of your repository:

```shell
$ python3 -m autograder.run.submit INTEGRITY.md src/Hw1.hs --user <email> --pass <password> --course <course>
```

where

  * `<email>` is your UCSC email address;
  * `<password>` is your autograder password (*not* your UCSC Blue or Gold password -- your autograder password is specific to the autograder, and you should receive an email with your own password);
  * and `<course>` is an identifier specific to this course and section, which you can find on the Canvas assignment description for this assignment.
  
Running the `autograder.run.submit` command will submit your code to the autograder for evaluation and print out the results. Have patience -- it might take a minute or two to see output from the autograder. You can submit as many times as you like before the deadline, and only the last submission will be counted.

The autograder client has other commands that you can use to interact with the autograder. In particular, you can run `python3 -m autograder.run.peek` to see the results of your last submission, and `python3 -m autograder.run.history` to see the results of all your submissions. Refer to the [autograder client documentation](https://github.com/edulinq/autograder-py/blob/main/README.md#commands-for-students) for more information.

If you cannot get your implementation of a function to compile by the time you submit your solutions, leave the broken function defined as `error ...`, with your partial solution enclosed below as a comment. Since all of your solutions are compiled together, a compile-time error with one solution would prevent **all** of them from being graded!

## Solving the Problems

In this assignment, you will edit the [src/Hw1.hs](../blob/main/src/Hw1.hs) file. This file contains a set of functions with bodies that simply throw an error (`error "TBD: "`); your mission is to complete those functions according to the problem descriptions below. You should only need to modify the parts of the files that say `error "TBD: ..."` with suitable Haskell implementations. However, you may define your own helper functions if it helps you; and if you're asked to fill in a function definition, such as:

```haskell
f xs = error "TBD: ..."
```

you are also allowed (and encouraged!) to split this definition into multiple equations, like so:

```haskell
f []     = ...
f (x:xs) = ...
```

All the problems require relatively little code ranging from 2 to 5 lines. If any function requires more than that, you can be sure that you need to rethink your solution.

You may use any library function on integers, but **only the `(++)` (prounounced "append") and `(==)` (equality comparison) library functions on lists**.  You can (and should!) also use the list constructors `(:)` (pronounced "cons") and `[]` (pronounced "nil" or "empty list").

## Checking your Solutions

As you complete each problem, you should run `stack test` to check for various possible issues with your solution. If any tests fail, you will not get full credit. Conversely, you should assume that the autograder may run some additional tests that are not included with the assignment; so having a clean `stack test` does not necessarily mean that your assignment will get full points. You should only trust the numbers reported by the autograder when you [submit your assignment](https://github.com/UCSC-CSE-114A/01-haskell/wiki/README/_edit#submission-instructions).

When you run `stack test`, the end of the output should include the lines

```
All N tests passed (...)
OVERALL SCORE = ... / ...
```

**or**

```
K out of N tests failed
OVERALL SCORE = ... / ...
```

**If your output does not have one of the above, your code will receive a zero.**

The other lines will give you a readout for each test. You are encouraged to try to understand the testing code, but you will not be graded on this.

You may also find it useful to use the Haskell interpreter, GHCi, to test your code by hand. To do this, run the `stack ghci` command, which should wait for further input on a `ghci> ` prompt. You can enter Haskell expressions at this prompt to evaluate them, including expressions that use functions defined in the assignment. The [`ghci` documentation](https://downloads.haskell.org/ghc/latest/docs/users_guide/ghci.html) has a fuller introduction to GHCi.

## Problem 1: Reversing a list (20 points)

Implement a function `listReverse :: [a] -> [a]` that takes a list of elements of any type, and returns a list of the same elements but in the reverse order.  For example:

```haskell
ghci> listReverse [1,2,3,4]
[4,3,2,1]

ghci> listReverse ["i", "want", "to", "ride", "my", "bicycle"]
["bicycle", "my", "ride", "to", "want", "i"]

ghci> listReverse []
[]
```

## Problem 2: Palindromes (15 points) 

Implement a function `palindrome :: String -> Bool` that takes a `String` and returns `True` if the given string is a palindrome and `False` if it is not.  For example:

```haskell
ghci> palindrome "malayalam"
True

ghci> palindrome "palindrome"
False

ghci> palindrome ""
True
```

<details>
  <summary>Hint</summary>

  You can use `listReverse` to implement `palindrome`, and if you do, the `palindrome` function should be a one-liner.  (Remember that in Haskell, a `String` is just a list of characters!)
</details>


## Problem 3: Digits of an integer (12 points)

Implement a function `digitsOfInt :: Integer -> [Integer]` that takes an `Integer` and returns a list of its digits in the order in which they appear.  If the given number is not positive, `digitsOfInt` returns `[]`, the empty list.

```haskell
ghci> digitsOfInt 3124
[3, 1, 2, 4]

ghci> digitsOfInt 352663
[3, 5, 2, 6, 6, 3]

ghci> digitsOfInt (-42)
[]
```

<details>
  <summary>Hint</summary>

The library functions `mod` and `div` will come in handy for this problem.  To get the last digit of a number `n`, you can call `mod n 10`, and to get *all but the last* digit of a number `n`, you can call `div n 10`.  For example:
  
```haskell
ghci> mod 12345 10
5
ghci> div 12345 10
1234
```

With this hint, it should be straightforward to write a recursive function that turns a number into a list of its digits.
</details>

## Problem 4: Digits of a list of integers (5 points)

Implement a function `digitsOfInt :: [Integer] -> [Integer]` that takes a list of `Integer`s `xs` and returns a list containing all of the digits for every number in `xs`, in the same order they appeared in `xs`, skipping over any negative numbers in the original list.  For example:

```haskell
ghci> digitsOfInts [3124, 52, -42, 8]
[3, 1, 2, 4, 5, 2, 8]

ghci> digitsOfInts []
```

<details>
  <summary>Hint</summary>

  You can use `digitsOfInt` to implement `digitsOfInts`, and if you do, the `digitsOfInts` function will be quite simple.
</details>

## Problem 5: Doubling every other integer in a list (15 points)

Implement a function `doubleEveryOther :: [Integer] -> [Integer]` that takes a list of `Integer`s and returns a list in which every other integer in the original list has been doubled, starting with the second element.  For example:

```haskell
ghci> doubleEveryOther [8,7,6,5]
[8,14,6,10]

ghci> doubleEveryOther [1,2,3]
[1,4,3]

ghci> doubleEveryOther []
[]
```

## Problem 6: Summing a list of integers (10 points)

Implement a function `sumList :: [Integer] -> Integer` that, given a list of `Integer`s, returns their sum.  For example:

```haskell
ghci> sumList [1, 2, 3, 4]
10

ghci> sumList [1, -2, 3, 5]
7

ghci> sumList [1, 3, 5, 7, 9, 11]
36

ghci> sumList []
0
```

## Problem 7: Credit card number validation (20 points)

This problem is based on [an assignment written by Brent Yorgey](https://www.seas.upenn.edu/~cis1940/spring13/hw/01-intro.pdf).

The [Luhn algorithm](https://en.wikipedia.org/wiki/Luhn_algorithm) is a simple formula used to validate, among other things, credit card numbers. The steps of the Luhn algorithm (at least, the version we'll use here) are as follows:

* Double the value of every second digit beginning from the *right*. That is, the last digit is unchanged; the second-to-last digit is doubled; the third-to-last digit is unchanged; and so on. For example, `[1,3,8,6]` becomes `[2,3,16,6]`.

* Add the *digits* of the doubled values and the undoubled digits from the original number. For example, `[2,3,16,6]` becomes 2+3+1+6+6 = 18.

* Calculate the remainder when the sum from the previous step is divided by 10. For the above example, since the sum is 18, the remainder would be 8. If the remainder is 0, then the number is valid.

For this problem, you will implement a function `validateCardNumber :: Integer -> Bool` that, given an `Integer`, returns `True` if it is a valid credit card number, and `False` otherwise.  For example:

```haskell
ghci> validateCardNumber 4012888888881881
True

ghci> validateCardNumber 4012888888881882
False
```

For `4012888888881881`, for example, when we double every second digit beginning from the right, we get the list of numbers `[8, 0, 2, 2, 16, 8, 16, 8, 16, 8, 16, 8, 2, 8, 16, 1]`.  Adding the *digits* of all the numbers in that list, we get 90, and since 90 modulo 10 is 0, the number is valid.

To implement `validateCardNumber`, you will use all the functions you wrote for the other problems on this assignment, except `palindrome`.  (If a credit card number happens to also be a palindrome, this makes the owner of the card very happy, but digital merchants don't particularly care.)
