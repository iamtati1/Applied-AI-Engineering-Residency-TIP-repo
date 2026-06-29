Problem 1

Contains Duplicate

Given: array of integers nums
Goal: 
- Return true if any value appears at least twice in the array
- Return false if every element is distinct

Example 1
containsDuplicate([1, 2, 3, 1])

Output:

true

Because 1 appears twice.

const containsDuplicate(nums) {
    let count = {};

    for (let num of nums) {
        count[num] = (count[num] || 0) + 1
    }

    for(let num of nums) {
        if (count[num] >= 2) {
            return true;
        } 
    }
         
    return false;
    }

console.log(containsDuplicate([1, 2, 3, 1]));

Data Structure: array of integers
Algorithm:
1. Set up a hash map freq counter to store the freq of numbers
2. loop through the array of numbers and add 1 for every time a number is seen
3. Set up an if statement, If number is equal to or greater than 2 return true
4. return false if evey number is distinct
Time Complexity: Your solution:

First loop → count frequencies
Second loop → check frequencies

Total: O(n) + O(n) = O(n)
Space Complexity: O(n)

# Python
def containsDuplicate(nums):
    count = {}

    for(let num of nums):
        count[num] = count.get(num, 0) + 1

    for(let num of nums):
        if(count[num] >= 2):
            return True
        
        else:

    return False

print(containsDuplicate([1, 2, 3, 1]))  
If there are n unique numbers, the dictionary contains n entries.

"The first loop builds a frequency counter in O(n) time. The second loop checks whether any value appears more than once, which is also O(n). Combining them gives O(2n), which simplifies to O(n). The hash map may store every element in the input in the worst case, so the space complexity is O(n)."



# Two Sum
Given: 
- an array of integers(nums)
- an integer target
Goal:
return the [indicies] of the two numbers that add up to target 
Edge Cases: only one solution exists

Example 1:

nums = [2,7,11,15]
target = 9

Output: [0,1]
Because:

nums[0] + nums[1]
2 + 7
= 9

Data Structure: array of integers 
Algorithm:

1. Loop through nums
2. Loop through nums again
3. Add nums[i] + nums[j]
4. If equal to target, return [i, j]
return i 

const twoSum = (nums, target) => {

for(let i = 0; i <= nums.length; i++){
    for(let j = i + 1; j < nums.length; j++) {

        if (nums[i] + nums[j] === target) {
                return [i, j];
        }
      }

    }
}
console.log(twoSum([2,7,11,15], 9));
Time Complexity: O(n^2) nested loops
Space Complexity: O(1)

# Python

def twoSum(nums, target):

    for i in range(len(nums)):

        for j in range(i + 1, len(nums)):

            if nums[i] + nums[j] == target:
                return [i, j]

print(twoSum([2,7,11,15], 9))


