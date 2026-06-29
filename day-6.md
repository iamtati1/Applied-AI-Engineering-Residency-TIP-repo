# Day 6
# Javascript
```js

function isAnagram(s, t) {
  if (s.length !== t.length) {
    return false;
  }

  const counts = {};

  for (const char of s) {
    counts[char] = (counts[char] || 0) + 1;
  }

  for (const char of t) {
    if (!counts[char]) {
      return false;
    }

    counts[char]--;
  }

  return true;
}
```
# Python
```js
def isAnagram(s, t):
    if (len(s) != len(t)):
        return false

    counts = {}

    for char in s:
        counts.get = counts.get(char, 0) + 1

    for char in t:
        if char not in counts:
            return False

        counts[char]--
    
    return True
```
# ---------------------------------------
# Javascript
```js
const containsDuplicate = (nums) => {
    const count = {};

    for (const num of nums) {
        count[num] = (count[num] || 0) + 1;
    }

    for (const num of nums) {
        if (count[num] >= 2) {
            return true;
        }
    }

    return false;
    }
```

# Python
```py
def containsDuplicate(nums):
    count = {}

    for num in nums:
        count[num] = count.get(num, 0) + 1

    for num in nums:
        if count[num] >= 2:
            return True
    
    return False
```
# ------------------------------------------
# Javascript
```js
function findMax(nums) {
  let max = nums[0];

  for (const num of nums) {
    if (num > max) {
      max = num;
    }
  }

  return max;
}
```
# Python
```py
def findMax(nums):
    max = nums[0]

    for num in nums:
        if (num > max):
            max = num

    return max
```
# -----------------------------------------------

# Javascript
```js
function twoSum(nums, target) {
  const seen = {};

  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];

    if (complement in seen) {
      return [seen[complement], i];
    }

    seen[nums[i]] = i;
  }
}
```
# Python
```py
def twoSum(nums, target):
    seen = {}

    for i in range (len(nums)):
        complement = target - nums[i]

        if complement in seen:
            return [seen[complement], i]

        seen[nums[i]] = i
```






