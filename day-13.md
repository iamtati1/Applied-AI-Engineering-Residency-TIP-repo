class Solution:
    def runningSum(self, nums: List[int]) -> List[int]:

Given: nums array
Example 1:

Input: nums = [1,2,3,4]
Output: [1,3,6,10]
Explanation: Running sum is obtained as follows: [1, 1+2, 1+2+3, 1+2+3+4].
                                                  1   3     6       10
Example 2:

Input: nums = [1,1,1,1,1]
Output: [1,2,3,4,5]
Explanation: Running sum is obtained as follows: [1, 1+1, 1+1+1, 1+1+1+1, 1+1+1+1+1].

Based on the example. I would say find the pattern of addition when going from the input to the output.

for the input nums, return a new array applying a running sum to the numbers
- the first index always stays the same.
- We take the current number and add the number directly next to it- to get the new number in the new array

Data Structure: array of values
Algorithm:
1. Setting what was given to me in the problem. The running sum.
2. Created a for loop starting at 1 and not the 0 index, because the 1st index always stays the same.
3. Created a variable for the sum to start at 0
4. Used the forEach() method because it allows me to run a function on each element, incrementing the sum by the neghbors value
5. Return a new array with the new values
Time Complexity: 0(n)
Space Complexity: 0(n)
# Javascript
```js
const runningSumOfOneDArray = (nums) => {
 
for(let i = 1; i <= nums.length; i++) {
    let sum = 0;

    nums.forEach(x => {
        runningSum[i] += sum(nums[0]…nums[i]);
    });
    console.log(runningSum[i]);
    }

  return nums;
}
console.log(runningSumOfOneArray([1,2,3,4]));
```
# Python
```py
def runningSumOfOneDArray(nums):
    for i = 1 in range:
        sum = 0

        for x in nums:
            print( runningSum[i] += sum(nums[0]…nums[i]))
  
    print(runningSum[i])

    print(runningSumOfOneArray([1,2,3,4]))
    ```