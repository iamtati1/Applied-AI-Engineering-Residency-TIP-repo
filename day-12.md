# Word Pattern

Given: 
Example 1:

Input: pattern = "abba", s = "dog cat cat dog"

Output: true

Explanation:

The bijection can be established as:

'a' maps to "dog".
'b' maps to "cat".
Goal: for the pattern string we want to return true or false based on if the words in the string match up with the flow of in the pattern.
Data Structure: Set()
Algorithm:
1. Create a set to converst my list into a set
2. We will have unique values but loop through the array and apply the map method. 
3. Use a freq counter to count how many of each word appears in the original array. Then we just do an equation or multiplication to find the actual pattern of the words.
4. We can return the full pattern 
Time Complexity:
Space Complexity:

# Javascript
``` js
function wordPattern(pattern, s) {
    const words = s.split(" ");

    // If the lengths don't match, it can't follow the pattern.
    if (pattern.length !== words.length) {
        return false;
    }

    const letterToWord = {};
    const wordToLetter = {};

    for (let i = 0; i < pattern.length; i++) {
        const letter = pattern[i];
        const word = words[i];

        // If we've seen this letter before,
        // it must map to the same word.
        if (letterToWord[letter] && letterToWord[letter] !== word) {
            return false;
        }

        // If we've seen this word before,
        // it must map to the same letter.
        if (wordToLetter[word] && wordToLetter[word] !== letter) {
            return false;
        }

        letterToWord[letter] = word;
        wordToLetter[word] = letter;
    }

    return true;
}
```

Use the map() method to translate words in hte s string to pattern letters. 
map()
{
    dog: 2
    cat: 2
}
# Set 
word_set = set(s)
transformation = s.map(word => word === "a" || "b")
s = "dog cat cat dog"


# Python
def wordPattern(pattern, s):
    words = s.split(" ")
    
    if pattern(len) !== words(len):
        return False

        
