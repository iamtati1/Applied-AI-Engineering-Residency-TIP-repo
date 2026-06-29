
        class Solution:
    def firstUniqChar(self, s: str) -> int:
        count = {}

        for i in range(len(s)):
            char = s[i]
            count[char] = count.get(char, 0) + 1

        for i in range(len(s)):
            char = s[i]

            if count[char] == 1:
                return i

        return -1
        
# Given: s
# Goal: Return the first non-repeating character in it and return it's index
# if it does not exist, return -1
Example 1:

Input: s = "leetcode"
            
Output: 0

Explanation:

The character 'l' at index 0 is the first character that does not occur at any other index.

Data Structure: Hash Map() which we will save to a counter variable
Algorithm:
1. Save a counter variable object
2. Loop through the string once, while counting how many times a a char pops up (add + 1)
3. Loop through the string again this time finding the 1st value that equals 1
4. return that char index if it does
5. if it doesn't exist return -1 
Time Complexity: 0(n)
Space Complexity: 0(n)
Edge Cases: There may be times where we find there are multiple times in the string that a char occured once. We must find the 1st time it occured so that's why we loop a second time the 1st time we hit it once , we stop looping.

""

Empty string

and

"aabbcc"

No unique characters
