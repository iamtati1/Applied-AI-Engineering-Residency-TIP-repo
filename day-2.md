# Day 2
```js
function twoSum(nums, target) {
  for (let i = 0; i < nums.length; i++) {
    for (let j = i + 1; j < nums.length; j++) {
      if (nums[i] + nums[j] === target) {
        return [i, j];
      }
    }
  }
}
```
# see if pair of numbers add up to target
# can't use the same number twice

# Python
```py
def twoSum(nums, target):
  for i, item in enumerate(nums):
  for j = i + 1, 
if nums[i] + nums[j] === target:
    return [i, j]

def (self, nums: List[int], target: int) -> List[int]
    for i in range(len(nums)):
        for j in range(i+1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
```