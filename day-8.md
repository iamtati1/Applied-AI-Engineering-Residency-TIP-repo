# Javascript
```js
function maxProfit(prices) {
  let minPrice = Infinity;
  let maxProfit = 0;
  for (let i = 0; i < prices.length; i++) {
    if (prices[i] < minPrice) {
      minPrice = prices[i];
    } else if (prices[i] - minPrice > maxProfit) {
      maxProfit = prices[i] - minPrice;
    }
  }
  return maxProfit;
}
```
Time Complexity: O(n^2)

# Python
```py
def maxProfit(prices):
    min_price = float('inf') 
    max_profit = 0
    for i in range (len(prices)):
        if prices[i] < min_price:
            min_price = prices[i]
        elif prices[i] - minPrice > max_profit:
            max_profit = prices[i] - min_price
    

    return maxProfit
```
    
# Another way
```py
def maxProfit(prices):
    min_price = float('inf') 
    max_profit = 0
    for prince in prices:
        if price < min_price:
            min_price = price
        elif price - min_price > max_profit:
            max_profit = price - min_price
    return max_profit
```



