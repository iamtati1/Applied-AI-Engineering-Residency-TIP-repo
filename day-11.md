# Javascript

function intersection(nums1, nums2) {
    const nums1Set = new Set(nums1);
    const result = new Set();

    for (const num of nums2) {
        if (nums1Set.has(num)) {
            result.add(num);
        }
    }

    return [...result];
}



# Python 
class Solution:
    def intersection(self, nums1: List[int], nums2: List[int]) -> List[int]:

        nums1_set = set(nums1) # nums1_set the variable name. Converts the list into a set set(nums1). Sets only keep unique values.
        result = set()

        for num in nums2:
            if num in nums1_set:
                result.add(num)

        return list(result)


Question 2:
 ## Contains Duplicate
 # Javascript
Given: Integer array nums
Goal: 
- Return True if any value appears at least twice in the array
- Return False if every element is distinct

 Data Structure: object freq counter
 Algorithm:
 1. set up freq obj and add 1 for evey num seen
 2. loop through the array again and compare if any number has been seen at least twice
 3. return True
 4. Else return false
 Time Complexity: 
 Space Complexity:

 const containsDuplicate = (nums) => {
    const count = {};

    for (let num of nums) {
        count[num] = (count[num] || 0) + 1
    }

    for (let num of nums) {
        if (count[num] >= 2) {
            return true;
        }
        else {
            return false;
        }
    }
 }
 console.log(containsDuplicate([1,2,3,1]));

# Python

def containsDuplicate(nums):
    count = {}

    for(let num in nums):
        count[num] = .get

    for (let num in nums):
        if count[num] >= 2:
            return True
        
        else:
            return False

print(containsDuplicate([1,2,3,1]))

# Practice
1.
# js
const nums = [1, 2, 3, 4];
const doubled = nums.map(num => num * 2);

console.log(doubled);
# Python
nums = [1, 2, 3, 4]
doubled = nums.map(num => num * 2)
print(doubled)
1. [1, 4, 9, 12]
2. The .map() method takes each number in the array and translates them based on the set condition, which in this case is to multiply every number by 2. 

# Round 2
What happens is we have the string "apple" and the object count. We will store the count of each character in the word string. for char in word loops through each letter in the "apple" string and adds 1 to the count if the letter has already been counted before, or it starts at 0 and 1 is added to the count. The final dictionary .get(char, 0) + 1 does that above logic.
It would be:
word = "apple"
{
    a:1
    p:2
    l:1
    e:1
}

# Round 3
The dictionary would store: 
{ 
  2:0
  7:1
}

How I would solve this using a TwoSum Dictionary is:
the dictionary will store the values of two numbers. We are tracking added together for example [i, j]. added together. We will figure out the complements which is the target number minus the current number. We then compare and find the two numbers add up to target. current number and complement. find the pair and return the numbers

It is O(n) because we loop through the length of nums twice and we do O(n * n) = O(n^2)


