# Day 3
# Javascript Solution
```js
var reverseString = function(s) {
    let left = 0;
    let right = s.length - 1;

    while (left < right) {
        [s[left], s[right]] = [s[right], s[left]];

        left++;
        right--;
    }
};
```

# Python Solution
```py
def reverseString(s):
    left = 0
    right = len(s) - 1

    while (left < right):
        [s[left], s[right]] = [s[right], s[left]]

        left += 1
        right -= 1
```
# Problem 2
# Javascript
```js
const NumberOfVowels = (s) => {
let vowels = ["a", "e", "i", "o", "u"];
let count = 0;
# create a while loop through array and save the number of times a vowel is seen

for(let i = 0; i < s.length; i++) {
    if(vowels.includes(s[i].toLowerCase())) {
        count++;
    }
}

    return count;
}
console.log(numberOfVowels("hello"));     // 2
console.log(numberOfVowels("Tatiana"));   // 4
```

# Python
```py
def numberOfValues(s):
vowels = "aeiou"
count = 0

for i, in range(len(s)):
    if s[i].lower() in vowels:
        count += 1

    return count


# count the number os consonants

def count_consonants(s):
    pass

# "hello" 
output = 3
for 1, in range(len(s)):
    if(char === consonant): 
        count += 1

    return count
#
```
