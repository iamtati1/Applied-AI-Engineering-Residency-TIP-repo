# Day 4
# Javascript
```js
const containsDuplicate = (nums) => {
    const seen = {};

    for (let num of nums) {
        if (seen[num]) {
            return true;
        }

        seen[num] = true;
    }

    return false;
};
```

# Python
```py
def containsDuplicate(nums):
    seen = {}

    for num in nums:
        if num in seen:
            return true

        seen[num] = true

    return false
```

