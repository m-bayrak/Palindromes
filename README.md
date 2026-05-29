# Palindromes
Evaluating Programming Best Practices

# Part 1: Code Analysis and Problem Solving

## Question 1: Evaluating Programming Best Practices

Imagine a user asked the following request to an AI assistant:

> Please create a pseudocode function that will check if all the words in an array are palindromes.  
> For example, an input of `['racecar', 'noon', 'civic']` should return `True`, but an input of `['racecar', 'shoe', 'moon']` should return `False`.

The following are three solutions that were returned by the AI:

---

## Solution A

```text
function reverse_word(string word)
    reversed = ""
    for letter in word:
        reversed = letter + reversed
    return reversed

function check_all_palindromes(array arr)
    if arr[0] == reverse_word(arr[0])
        if arr[1] == reverse_word(arr[1])
            if arr[2] == reverse_word(arr[2])
                return true
    return false
```

---

## Solution B

```text
function reverse_word(string word)
    reversed = ""
    for letter in word:
        reversed = letter + reversed
    return reversed

function is_palindrome(string word)
    return word == reverse_word(word)

function check_all_palindromes(array arr)
    for word in arr:
        if is_palindrome(word) == false
            return false
    return true
```

---

## Solution C

```text
function reverse_word(string word)
    reversed = ""
    for letter in word:
        reversed = letter + reversed
    return reversed

function check_all_palindromes(array arr)
    reversed1 = reverse_word(word1)
    reversed2 = reverse_word(word2)
    reversed3 = reverse_word(word3)

    if arr[0] does not equal reversed1:
        return false

    if arr[1] does not equal reversed2:
        return false

    if arr[2] does not equal reversed3:
        return false

    return true
```

---

## Question

Out of the three above solutions, which one best adheres to good programming practices and principles?

- [ ] Solution A most closely follows programming best practices and principles
- [x] Solution B most closely follows programming best practices and principles
- [ ] Solution C most closely follows programming best practices and principles
- [ ] All three solutions do an equally good job following programming best practices and principles

---

## Correct Answer

**Solution B most closely follows programming best practices and principles.**

## Explanation

Solution B is the best choice because it is modular, readable, and scalable. It uses a helper function, `is_palindrome()`, to check whether a single word is a palindrome.

Then it loops through the entire array, which means it works for arrays of any length. If it finds one word that is not a palindrome, it immediately returns `false`. If all words pass the check, it returns `true`.

Solutions A and C are weaker because they are hardcoded for only three elements. This makes them less flexible and less maintainable.

Solution C also uses `word1`, `word2`, and `word3`, which are not defined, so the pseudocode is less clear and would not work properly.

Therefore, **Solution B** is the best answer.
