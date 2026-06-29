# Day 1
# Solution From Javascript -> Python

```py
result = []
for i in range(1, n + 1): 
    if i % 15 === 0:
        result.append('FizzBuzz')
    elif i % 3 === 0:
        result.append('Fizz')
    elif i % 5 === 0:
        result.append('Buzz')
    else:
        result.append(String(i))
return result
```
