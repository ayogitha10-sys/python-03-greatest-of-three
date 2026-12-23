# 03 · Greatest of three

Find the greatest of three numbers. Python can compare all three at once.

**Try first** — What will `solve(3, 9, 4)` return? Write your guess before opening the solution.

<details>
<summary>Solution and line-by-line walkthrough</summary>

```python
def solve(a, b, c):
    return max(a, b, c)
if __name__ == "__main__":
    print(solve(3, 9, 4))
```

**Returned value** — `9`

1. `def solve(a, b, c):` — Define a function called solve. Its inputs are a, b, c.
2. `return max(a, b, c)` — Compare the three inputs and return the largest value.
3. `if __name__ == "__main__":` — Run the example only when this file is launched directly.
4. `print(solve(3, 9, 4))` — Call solve with the example values and display what it returns.

</details>

## Practice

1. Predict `solve(-3, -3, -8)`.
2. Does a tie cause an error?

<details>
<summary>Check your answers</summary>

1. `-3`
2. No. The greatest value is still well defined.

</details>

## Run it

With Python 3.10 or newer, run `python solution.py` in this folder. Change the last line to try your own input. Run `python test_solution.py` to check both examples.

[Original practice link](https://www.geeksforgeeks.org/problems/greatest-of-three-numbers2520/1)

This is a standalone learning exercise. Online judges may use a different function signature or input format.
