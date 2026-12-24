# Recursion Dynamic

## coin change (Python)

```python
class CoinChanger(object):

    def make_change(self, coins, total):
        if coins is None or total is None:
            return None
        if not coins or total == 0:
            return 0
        coins = [0] + coins
        num_rows = len(coins)
        num_cols = total + 1
        T = [[None] * num_cols for _ in range(num_rows)]
        for i in range(num_rows):
            for j in range(num_cols):
                if i == 0:
                    T[i][j] = 0
                    continue
                if j == 0:
                    T[i][j] = 1
                    continue
                if coins[i] <= j:
                    T[i][j] = T[i - 1][j] + T[i][j - coins[i]]
                else:
                    T[i][j] = T[i - 1][j]
        return T[num_rows - 1][num_cols - 1]
```

## coin change (JavaScript)

```javascript
// Number of ways to make a total from a list of coin values (order does not matter), bottom-up.

class CoinChanger {
  makeChange(coins, total) {
    if (coins == null || total == null) return null;
    if (coins.length === 0 || total === 0) return 0;
    const allCoins = [0, ...coins];
    const numRows = allCoins.length;
    const numCols = total + 1;
    const T = Array.from({ length: numRows }, () => new Array(numCols).fill(0));
    for (let i = 0; i < numRows; i++) {
      for (let j = 0; j < numCols; j++) {
        if (i === 0) {
          T[i][j] = 0;
        } else if (j === 0) {
          T[i][j] = 1;
        } else if (allCoins[i] <= j) {
          T[i][j] = T[i - 1][j] + T[i][j - allCoins[i]];
        } else {
          T[i][j] = T[i - 1][j];
        }
      }
    }
    return T[numRows - 1][numCols - 1];
  }
}

module.exports = { CoinChanger };
```

## coin change min (Python)

```python
import sys


class CoinChanger(object):

    def make_change(self, coins, total):
        if coins is None or total is None:
            raise TypeError('coins or total cannot be None')
        if not coins or total == 0:
            return 0
        cache = {}
        return self._make_change(coins, total, cache)

    def _make_change(self, coins, total, cache):
        if total == 0:
            return 0
        if total in cache:
            return cache[total]
        min_ways = sys.maxsize
        for coin in coins:
            if total - coin < 0:
                continue
            ways = self._make_change(coins, total - coin, cache)
            if ways < min_ways:
                min_ways = ways
        cache[total] = min_ways + 1
        return cache[total]
```

## coin change min (JavaScript)

```javascript
// Minimum number of coins needed to make a total (top-down with a cache).

class CoinChanger {
  makeChange(coins, total) {
    if (coins == null || total == null) throw new TypeError('coins or total cannot be null');
    if (coins.length === 0 || total === 0) return 0;
    return this._makeChange(coins, total, new Map());
  }

  _makeChange(coins, total, cache) {
    if (total === 0) return 0;
    if (cache.has(total)) return cache.get(total);
    let minWays = Number.MAX_SAFE_INTEGER;
    for (const coin of coins) {
      if (total - coin < 0) continue;
      const ways = this._makeChange(coins, total - coin, cache);
      if (ways < minWays) minWays = ways;
    }
    cache.set(total, minWays + 1);
    return cache.get(total);
  }
}

module.exports = { CoinChanger };
```

## coin change ways (Python)

```python
def change_ways(n, coins):
    arr = [1] + [0] * n
    for coin in coins:
        for i in range(coin, n + 1):
            arr[i] += arr[i - coin]
    return 0 if n == 0 else arr[n]
```

## coin change ways (JavaScript)

```javascript
// Number of ways to make n from the given coins (order does not matter).
// Uses BigInt, because the number of ways grows very quickly.

function changeWays(n, coins) {
  const arr = [1n, ...new Array(n).fill(0n)];
  for (const coin of coins) {
    for (let i = coin; i <= n; i++) {
      arr[i] += arr[i - coin];
    }
  }
  return n === 0 ? 0n : arr[n];
}

module.exports = { changeWays };
```

## fibonacci (Python)

```python
class Math(object):

    def fib_iterative(self, n):
        a = 0
        b = 1
        for _ in range(n):
            a, b = b, a + b
        return a

    def fib_recursive(self, n):
        if n == 0 or n == 1:
            return n
        else:
            return self.fib_recursive(n-1) + self.fib_recursive(n-2)

    def fib_dynamic(self, n):
        cache = {}
        return self._fib_dynamic(n, cache)

    def _fib_dynamic(self, n, cache):
        if n == 0 or n == 1:
            return n
        if n in cache:
            return cache[n]
        cache[n] = self._fib_dynamic(n-1, cache) + self._fib_dynamic(n-2, cache)
        return cache[n]
```

## fibonacci (JavaScript)

```javascript
// Three ways to compute the n-th Fibonacci number.

class Fib {
  fibIterative(n) {
    let a = 0;
    let b = 1;
    for (let i = 0; i < n; i++) [a, b] = [b, a + b];
    return a;
  }

  fibRecursive(n) {
    if (n === 0 || n === 1) return n;
    return this.fibRecursive(n - 1) + this.fibRecursive(n - 2);
  }

  fibDynamic(n) {
    return this._fibDynamic(n, new Map());
  }

  _fibDynamic(n, cache) {
    if (n === 0 || n === 1) return n;
    if (cache.has(n)) return cache.get(n);
    const value = this._fibDynamic(n - 1, cache) + this._fibDynamic(n - 2, cache);
    cache.set(n, value);
    return value;
  }
}

module.exports = { Fib };
```

## grid path (Python)

```python
class Grid(object):

    def find_path(self, matrix):
        if matrix is None or not matrix:
            return None
        cache = {}
        path = []
        if self._find_path(matrix, len(matrix) - 1, 
                           len(matrix[0]) - 1, cache, path):
            return path
        else:
            return None

    def _find_path(self, matrix, row, col, cache, path):
        if row < 0 or col < 0 or not matrix[row][col]:
            return False
        cell = (row, col)
        if cell in cache:
            return cache[cell]
        cache[cell] = (row == 0 and col == 0 or
                       self._find_path(matrix, row, col - 1, cache, path) or
                       self._find_path(matrix, row - 1, col, cache, path))
        if cache[cell]:
            path.append(cell)
        return cache[cell]
```

## grid path (JavaScript)

```javascript
// Find a path from the top-left to the bottom-right of a grid. Cells with 0 are blocked.

class Grid {
  findPath(matrix) {
    if (matrix == null || matrix.length === 0) return null;
    const cache = new Map();
    const path = [];
    if (this._findPath(matrix, matrix.length - 1, matrix[0].length - 1, cache, path)) {
      return path;
    }
    return null;
  }

  _findPath(matrix, row, col, cache, path) {
    if (row < 0 || col < 0 || !matrix[row][col]) return false;
    const key = `${row},${col}`;
    if (cache.has(key)) return cache.get(key);
    const result =
      (row === 0 && col === 0) ||
      this._findPath(matrix, row, col - 1, cache, path) ||
      this._findPath(matrix, row - 1, col, cache, path);
    cache.set(key, result);
    if (result) path.push([row, col]);
    return result;
  }
}

module.exports = { Grid };
```

## hanoi (Python)

```python
class Hanoi(object):

    def move_disks(self, num_disks, src, dest, buff):
        if src is None or dest is None or buff is None:
            raise TypeError('Cannot have a None input')
        self._move_disks(num_disks, src, dest, buff)

    def _move_disks(self, num_disks, src, dest, buff):
        if num_disks == 0:
            return
        self.move_disks(num_disks - 1, src, buff, dest)
        dest.push(src.pop())
        self.move_disks(num_disks - 1, buff, dest, src)
```

## hanoi (JavaScript)

```javascript
// Towers of Hanoi: move disks from src to dest using buff, one disk at a time.
const { Stack } = require('../../stacks_queues/stack/solution.js');

class Hanoi {
  moveDisks(numDisks, src, dest, buff) {
    if (src == null || dest == null || buff == null) {
      throw new TypeError('Cannot have a null input');
    }
    this._moveDisks(numDisks, src, dest, buff);
  }

  _moveDisks(numDisks, src, dest, buff) {
    if (numDisks === 0) return;
    this.moveDisks(numDisks - 1, src, buff, dest);
    dest.push(src.pop());
    this.moveDisks(numDisks - 1, buff, dest, src);
  }
}

module.exports = { Hanoi, Stack };
```

## knapsack 01 (Python)

```python
class Item(object):

    def __init__(self, label, value, weight):
        self.label = label
        self.value = value
        self.weight = weight

    def __repr__(self):
        return self.label + ' v:' + str(self.value) + ' w:' + str(self.weight)

class Knapsack(object):

    def fill_knapsack(self, input_items, total_weight):
        if input_items is None or total_weight is None:
            raise TypeError('input_items or total_weight cannot be None')
        if not input_items or total_weight == 0:
            return 0
        items = list([Item(label='', value=0, weight=0)] + input_items)
        num_rows = len(items)
        num_cols = total_weight + 1
        T = [[None] * num_cols for _ in range(num_rows)]
        for i in range(num_rows):
            for j in range(num_cols):
                if i == 0 or j == 0:
                    T[i][j] = 0
                elif j >= items[i].weight:
                    T[i][j] = max(items[i].value + T[i - 1][j - items[i].weight],
                                  T[i - 1][j])
                else:
                    T[i][j] = T[i - 1][j]
        results = []
        i = num_rows - 1
        j = num_cols - 1
        while T[i][j] != 0:
            if T[i - 1][j] ==  T[i][j]:
                i -= 1
            elif T[i][j - 1] ==  T[i][j]:
                j -= 1
            else:
                results.append(items[i])
                i -= 1
                j -= items[i].weight
        return results

class KnapsackTopDown(object):

    def fill_knapsack(self, items, total_weight):
        if items is None or total_weight is None:
            raise TypeError('input_items or total_weight cannot be None')
        if not items or not total_weight:
            return 0
        memo = {}
        result = self._fill_knapsack(items, total_weight, memo, index=0)
        return result


    def _fill_knapsack(self, items, total_weight, memo, index):
        if total_weight < 0:
            return 0
        if not total_weight or index >= len(items):
            return items[index - 1].value
        if (total_weight, len(items) - index - 1) in memo:
            return memo[(total_weight, len(items) - index - 1)] + items[index - 1].value
        results = []
        for i in range(index, len(items)):
            total_weight -= items[i].weight
            result = self._fill_knapsack(items, total_weight, memo, index=i + 1)
            total_weight += items[i].weight
            results.append(result)
        results_index = 0
        for i in range(index, len(items)):
            memo[total_weight, len(items) - i] = max(results[results_index:])
            results_index += 1
        return max(results) + (items[index - 1].value if index > 0 else 0)

class Result(object):

    def __init__(self, total_weight, item):
        self.total_weight = total_weight
        self.item = item

    def __repr__(self):
        return 'w:' + str(self.total_weight) + ' i:' + str(self.item)

    def __lt__(self, other):
        return self.total_weight < other.total_weight


def knapsack_top_down_alt(items, total_weight):
    if items is None or total_weight is None:
        raise TypeError('input_items or total_weight cannot be None')
    if not items or not total_weight:
        return 0
    memo = {}
    result = _knapsack_top_down_alt(items, total_weight, memo, index=0)
    curr_item = result.item
    curr_weight = curr_item.weight
    picked_items = [curr_item]
    while curr_weight > 0:
        total_weight -= curr_item.weight
        curr_item = memo[(total_weight, len(items) - len(picked_items))].item
    return result


def _knapsack_top_down_alt(items, total_weight, memo, index):
    if total_weight < 0:
        return Result(total_weight=0, item=None)
    if not total_weight or index >= len(items):
        return Result(total_weight=items[index - 1].value, item=items[index - 1])
    if (total_weight, len(items) - index - 1) in memo:
        weight=memo[(total_weight, 
                     len(items) - index - 1)].total_weight + items[index - 1].value
        return Result(total_weight=weight,
                      item=items[index-1])
    results = []
    for i in range(index, len(items)):
        total_weight -= items[i].weight
        result = _knapsack_top_down_alt(items, total_weight, memo, index=i + 1)
        total_weight += items[i].weight
        results.append(result)
    results_index = 0
    for i in range(index, len(items)):
        memo[(total_weight, len(items) - i)] = max(results[results_index:])
        results_index += 1
    if index == 0:
        result_item = memo[(total_weight, len(items) - 1)].item
    else:
        result_item = items[index - 1]
    weight = max(results).total_weight + (items[index - 1].value if index > 0 else 0)
    return Result(total_weight=weight,
                  item=result_item)
```

## knapsack 01 (JavaScript)

```javascript
function check(items, capacity) {
  if (items == null || capacity == null) {
    throw new TypeError('items and capacity cannot be null');
  }
}

function buildTable(items, capacity) {
  const table = [new Array(capacity + 1).fill(0)];
  items.forEach(({ value, weight }, i) => {
    table.push(table[i].map((skip, c) => (
      c >= weight ? Math.max(skip, value + table[i][c - weight]) : skip)));
  });
  return table;
}

// Returns the chosen items, last item first
function fillKnapsack(items, capacity) {
  check(items, capacity);
  const list = items || [];
  const table = buildTable(list, capacity);
  const chosen = [];
  let c = capacity;
  for (let i = list.length; i > 0; i--) {
    if (table[i][c] !== table[i - 1][c]) {
      chosen.push(list[i - 1]);
      c -= list[i - 1].weight;
    }
  }
  return chosen;
}

// Returns the best total value, using memoised recursion
function knapsackValue(items, capacity) {
  check(items, capacity);
  const memo = new Map();
  const best = (i, c) => {
    if (i === items.length) return 0;
    const key = `${i},${c}`;
    if (!memo.has(key)) {
      const { value, weight } = items[i];
      const skip = best(i + 1, c);
      memo.set(key, weight > c ? skip : Math.max(skip, value + best(i + 1, c - weight)));
    }
    return memo.get(key);
  };
  return best(0, capacity);
}

module.exports = { fillKnapsack, knapsackValue };
```

## knapsack unbounded (Python)

```python
class Item(object):

    def __init__(self, label, value, weight):
        self.label = label
        self.value = value
        self.weight = weight

    def __repr__(self):
        return self.label + ' v:' + str(self.value) + ' w:' + str(self.weight)

class Knapsack(object):

    def fill_knapsack(self, items, total_weight):
        if items is None or total_weight is None:
            raise TypeError('items or total_weight cannot be None')
        if not items or total_weight == 0:
            return 0
        num_rows = len(items)
        num_cols = total_weight + 1
        T = [0] * (num_cols)
        for i in range(num_rows):
            for j in range(num_cols):
                if j >= items[i].weight:
                    T[j] = max(items[i].value + T[j - items[i].weight],
                               T[j])
        return T[-1]
```

## knapsack unbounded (JavaScript)

```javascript
// Unbounded knapsack: each item can be taken any number of times. Returns the best total value.

class Item {
  constructor(label, value, weight) {
    this.label = label;
    this.value = value;
    this.weight = weight;
  }
}

class Knapsack {
  fillKnapsack(items, totalWeight) {
    if (items == null || totalWeight == null) {
      throw new TypeError('items or totalWeight cannot be null');
    }
    if (items.length === 0 || totalWeight === 0) return 0;
    const T = new Array(totalWeight + 1).fill(0);
    for (const item of items) {
      for (let j = 0; j <= totalWeight; j++) {
        if (j >= item.weight) {
          T[j] = Math.max(item.value + T[j - item.weight], T[j]);
        }
      }
    }
    return T[totalWeight];
  }
}

module.exports = { Item, Knapsack };
```

## longest common subsequence (Python)

```python
class StringCompare(object):

    def longest_common_subseq(self, str0, str1):
        if str0 is None or str1 is None:
            raise TypeError('str input cannot be None')
        # Add one to number of rows and cols for the dp table's
        # first row of 0's and first col of 0's
        num_rows = len(str0) + 1
        num_cols = len(str1) + 1
        T = [[None] * num_cols for _ in range(num_rows)]
        for i in range(num_rows):
            for j in range(num_cols):
                if i == 0 or j == 0:
                    T[i][j] = 0
                elif str0[j - 1] != str1[i - 1]:
                    T[i][j] = max(T[i][j - 1],
                                  T[i - 1][j])
                else:
                    T[i][j] = T[i - 1][j - 1] + 1
        results = ''
        i = num_rows - 1
        j = num_cols - 1
        # Walk backwards to determine the subsequence
        while T[i][j]:
            if T[i][j] == T[i][j - 1]:
                j -= 1
            elif T[i][j] == T[i - 1][j]:
                i -= 1
            elif T[i][j] == T[i - 1][j - 1] + 1:
                results += str1[i - 1]
                i -= 1
                j -= 1
            else:
                raise Exception('Error constructing table')
        # Walking backwards results in a string in reverse order
        return results[::-1]
```

## longest common subsequence (JavaScript)

```javascript
// Longest common subsequence of two strings, using a bottom-up table.

class StringCompare {
  longestCommonSubseq(str0, str1) {
    if (str0 == null || str1 == null) throw new TypeError('str input cannot be null');
    const numRows = str0.length + 1;
    const numCols = str1.length + 1;
    const T = Array.from({ length: numRows }, () => new Array(numCols).fill(0));
    for (let i = 1; i < numRows; i++) {
      for (let j = 1; j < numCols; j++) {
        if (str0[j - 1] !== str1[i - 1]) {
          T[i][j] = Math.max(T[i][j - 1], T[i - 1][j]);
        } else {
          T[i][j] = T[i - 1][j - 1] + 1;
        }
      }
    }

    // Walk backwards through the table to rebuild the subsequence
    let results = '';
    let i = numRows - 1;
    let j = numCols - 1;
    while (T[i][j] !== 0) {
      if (T[i][j] === T[i][j - 1]) {
        j--;
      } else if (T[i][j] === T[i - 1][j]) {
        i--;
      } else if (T[i][j] === T[i - 1][j - 1] + 1) {
        results += str1[i - 1];
        i--;
        j--;
      } else {
        throw new Error('Error constructing table');
      }
    }
    return [...results].reverse().join('');
  }
}

module.exports = { StringCompare };
```

## longest inc subseq (Python)

```python
class Subsequence(object):

    def longest_inc_subseq(self, seq):
        if seq is None:
            raise TypeError('seq cannot be None')
        if not seq:
            return []
        temp = [1] * len(seq)
        prev = [None] * len(seq)
        for r in range(1, len(seq)):
            for l in range(r):
                if seq[l] < seq[r]:
                    if temp[r] < temp[l] + 1:
                        temp[r] = temp[l] + 1
                        prev[r] = l
        max_val = 0
        max_index = -1
        results = []
        for index, value in enumerate(temp):
            if value > max_val:
                max_val = value
                max_index = index
        curr_index = max_index
        while curr_index is not None:
            results.append(seq[curr_index])
            curr_index = prev[curr_index]
        return results[::-1]
```

## longest inc subseq (JavaScript)

```javascript
// Longest strictly increasing subsequence. Returns the values in order.

class Subsequence {
  longestIncSubseq(seq) {
    if (seq == null) throw new TypeError('seq cannot be null');
    if (seq.length === 0) return [];
    const temp = new Array(seq.length).fill(1);
    const prev = new Array(seq.length).fill(null);
    for (let r = 1; r < seq.length; r++) {
      for (let l = 0; l < r; l++) {
        if (seq[l] < seq[r] && temp[r] < temp[l] + 1) {
          temp[r] = temp[l] + 1;
          prev[r] = l;
        }
      }
    }

    let maxVal = 0;
    let maxIndex = -1;
    temp.forEach((value, index) => {
      if (value > maxVal) {
        maxVal = value;
        maxIndex = index;
      }
    });

    const results = [];
    let curr = maxIndex;
    while (curr !== null && curr !== -1) {
      results.push(seq[curr]);
      curr = prev[curr];
    }
    return results.reverse();
  }
}

module.exports = { Subsequence };
```

## longest substr k distinct (Python)

```python
class Solution(object):

    def longest_substr(self, string, k):
        if not isinstance(string, str):
            raise TypeError('string must be of type str')
        if not isinstance(k, int):
            raise TypeError('k must be of type int')
        low_index = 0
        max_length = 0
        chars_to_index_map = {}
        for index, char in enumerate(string):
            chars_to_index_map[char] = index
            if len(chars_to_index_map) > k:
                low_index = min(chars_to_index_map.values())
                del chars_to_index_map[string[low_index]]
                low_index += 1
            max_length = max(max_length, index - low_index + 1)
        return max_length
```

## longest substr k distinct (JavaScript)

```javascript
// Length of the longest substring that has at most k distinct characters.

class Solution {
  longestSubstr(string, k) {
    if (typeof string !== 'string') throw new TypeError('string must be a string');
    if (!Number.isInteger(k)) throw new TypeError('k must be an integer');
    let lowIndex = 0;
    let maxLength = 0;
    const charsToIndex = new Map(); // char -> last index seen
    for (let index = 0; index < string.length; index++) {
      const char = string[index];
      charsToIndex.set(char, index);
      if (charsToIndex.size > k) {
        // Drop the character whose last occurrence is earliest
        lowIndex = Math.min(...charsToIndex.values());
        charsToIndex.delete(string[lowIndex]);
        lowIndex++;
      }
      maxLength = Math.max(maxLength, index - lowIndex + 1);
    }
    return maxLength;
  }
}

module.exports = { Solution };
```

## longest substring (Python)

```python
class StringCompare(object):

    def longest_common_substr(self, str0, str1):
        if str0 is None or str1 is None:
            raise TypeError('str input cannot be None')
        # Add one to number of rows and cols for the dp table's
        # first row of 0's and first col of 0's
        num_rows = len(str0) + 1
        num_cols = len(str1) + 1
        T = [[None] * num_cols for _ in range(num_rows)]
        for i in range(num_rows):
            for j in range(num_cols):
                if i == 0 or j == 0:
                    T[i][j] = 0
                elif str0[j-1] != str1[i-1]:
                    T[i][j] = max(T[i][j-1],
                                  T[i-1][j])
                else:
                    T[i][j] = T[i-1][j-1] + 1
        results = ''
        i = num_rows - 1
        j = num_cols - 1
        # Walk backwards to determine the substring
        while T[i][j]:
            if T[i][j] == T[i][j-1]:
                j -= 1
            elif T[i][j] == T[i-1][j]:
                i -= 1
            elif T[i][j] == T[i-1][j-1] + 1:
                results += str1[i-1]
                i -= 1
                j -= 1
            else:
                raise Exception('Error constructing table')
        # Walking backwards results in a string in reverse order
        return results[::-1]
```

## longest substring (JavaScript)

```javascript
// Longest common substring of two strings (contiguous characters), using a bottom-up table.

class StringCompare {
  longestCommonSubstr(str0, str1) {
    if (str0 == null || str1 == null) throw new TypeError('str input cannot be null');
    const numRows = str0.length + 1;
    const numCols = str1.length + 1;
    const T = Array.from({ length: numRows }, () => new Array(numCols).fill(0));
    for (let i = 1; i < numRows; i++) {
      for (let j = 1; j < numCols; j++) {
        if (str0[j - 1] !== str1[i - 1]) {
          T[i][j] = Math.max(T[i][j - 1], T[i - 1][j]);
        } else {
          T[i][j] = T[i - 1][j - 1] + 1;
        }
      }
    }

    let results = '';
    let i = numRows - 1;
    let j = numCols - 1;
    while (T[i][j] !== 0) {
      if (T[i][j] === T[i][j - 1]) {
        j--;
      } else if (T[i][j] === T[i - 1][j]) {
        i--;
      } else if (T[i][j] === T[i - 1][j - 1] + 1) {
        results += str1[i - 1];
        i--;
        j--;
      } else {
        throw new Error('Error constructing table');
      }
    }
    return [...results].reverse().join('');
  }
}

module.exports = { StringCompare };
```

## magic index (Python)

```python
from __future__ import division


class MagicIndex(object):

    def find_magic_index(self, array):
        if array is None or not array:
            return -1
        return self._find_magic_index(array, 0, len(array) - 1)

    def _find_magic_index(self, array, start, end):
        if end < start or start < 0 or end >= len(array):
            return -1
        mid = (start + end) // 2
        if mid == array[mid]:
            return mid
        left_end = min(mid - 1, array[mid])
        left_result = self._find_magic_index(array, start, end=left_end)
        if left_result != -1:
            return left_result
        right_start = max(mid + 1, array[mid])
        right_result = self._find_magic_index(array, start=right_start, end=end)
        if right_result != -1:
            return right_result
        return -1
```

## magic index (JavaScript)

```javascript
// Magic index: an index i where array[i] === i. The array is sorted but may hold duplicates.

class MagicIndex {
  findMagicIndex(array) {
    if (array == null || array.length === 0) return -1;
    return this._findMagicIndex(array, 0, array.length - 1);
  }

  _findMagicIndex(array, start, end) {
    if (end < start || start < 0 || end >= array.length) return -1;
    const mid = Math.floor((start + end) / 2);
    if (mid === array[mid]) return mid;

    // Search the left side, then the right side, using the value at mid to limit each search
    const leftResult = this._findMagicIndex(array, start, Math.min(mid - 1, array[mid]));
    if (leftResult !== -1) return leftResult;
    return this._findMagicIndex(array, Math.max(mid + 1, array[mid]), end);
  }
}

module.exports = { MagicIndex };
```

## matrix mult (Python)

```python
class Matrix(object):

    def __init__(self, first, second):
        self.first = first
        self.second = second

import sys


class MatrixMultiplicationCost(object):

    def find_min_cost(self, matrices):
        if matrices is None:
            raise TypeError('matrices cannot be None')
        if not matrices:
            return 0
        size = len(matrices)
        T = [[0] * size for _ in range(size)]
        for offset in range(1, size):
            for i in range(size-offset):
                j = i + offset
                min_cost = sys.maxsize
                for k in range(i, j):
                    cost = (T[i][k] + T[k+1][j] +
                            matrices[i].first *
                            matrices[k].second *
                            matrices[j].second)
                    if cost < min_cost:
                        min_cost = cost
                T[i][j] = min_cost
        return T[0][size-1]
```

## matrix mult (JavaScript)

```javascript
// Minimum number of multiplications needed to multiply a chain of matrices.

class Matrix {
  constructor(first, second) {
    this.first = first;
    this.second = second;
  }
}

class MatrixMultiplicationCost {
  findMinCost(matrices) {
    if (matrices == null) throw new TypeError('matrices cannot be null');
    if (matrices.length === 0) return 0;
    const size = matrices.length;
    const T = Array.from({ length: size }, () => new Array(size).fill(0));
    for (let offset = 1; offset < size; offset++) {
      for (let i = 0; i < size - offset; i++) {
        const j = i + offset;
        let minCost = Number.MAX_SAFE_INTEGER;
        for (let k = i; k < j; k++) {
          const cost =
            T[i][k] + T[k + 1][j] + matrices[i].first * matrices[k].second * matrices[j].second;
          if (cost < minCost) minCost = cost;
        }
        T[i][j] = minCost;
      }
    }
    return T[0][size - 1];
  }
}

module.exports = { Matrix, MatrixMultiplicationCost };
```

## max profit k (Python)

```python
from enum import Enum  # Python 2 users: Run pip install enum34


class Type(Enum):
    SELL = 0
    BUY = 1


class Transaction(object):

    def __init__(self, type, day, price):
        self.type = type
        self.day = day
        self.price = price

    def __eq__(self, other):
        return self.type == other.type and \
            self.day == other.day and \
            self.price == other.price

    def __repr__(self):
        return str(self.type) + ' day: ' + \
            str(self.day) + ' price: ' + \
            str(self.price)

import sys


class StockTrader(object):

    def find_max_profit(self, prices, k):
        if prices is None or k is None:
            raise TypeError('prices or k cannot be None')
        if not prices or k <= 0:
            return []
        num_rows = k + 1  # 0th transaction for dp table
        num_cols = len(prices)
        T = [[None] * num_cols for _ in range(num_rows)]
        for i in range(num_rows):
            for j in range(num_cols):
                if i == 0 or j == 0:
                    T[i][j] = 0
                    continue
                max_profit = -sys.maxsize
                for m in range(j):
                    profit = prices[j] - prices[m] + T[i - 1][m]
                    if profit > max_profit:
                        max_profit = profit
                T[i][j] = max(T[i][j - 1], max_profit)
        return self._find_max_profit_transactions(T, prices)

    def find_max_profit_optimized(self, prices, k):
        if prices is None or k is None:
            raise TypeError('prices or k cannot be None')
        if not prices or k <= 0:
            return []
        num_rows = k + 1
        num_cols = len(prices)
        T = [[None] * num_cols for _ in range(num_rows)]
        for i in range(num_rows):
            max_diff = prices[0] * -1
            for j in range(num_cols):
                if i == 0 or j == 0:
                    T[i][j] = 0
                    continue
                max_diff = max(
                    max_diff,
                    T[i - 1][j - 1] - prices[j - 1])
                T[i][j] = max(
                    T[i][j - 1],
                    prices[j] + max_diff)
        return self._find_max_profit_transactions(T, prices)

    def _find_max_profit_transactions(self, T, prices):
        results = []
        i = len(T) - 1
        j = len(T[0]) - 1
        max_profit = T[i][j]
        while i != 0 and j != 0:
            if T[i][j] == T[i][j - 1]:
                j -= 1
            else:
                sell_price = prices[j]
                results.append(Transaction(Type.SELL, j, sell_price))
                profit = T[i][j] - T[i - 1][j - 1]
                i -= 1
                j -= 1
                for m in range(j + 1)[::-1]:
                    if sell_price - prices[m] == profit:
                        results.append(Transaction(Type.BUY, m, prices[m]))
                        break
        return (max_profit, results)
```

## max profit k (JavaScript)

```javascript
// Best profit from at most k buy/sell pairs, plus the trades (latest first)
function findMaxProfit(prices, k) {
  if (prices == null || k == null) throw new TypeError('prices and k cannot be null');
  if (prices.length === 0 || k <= 0) return { profit: 0, trades: [] };
  const table = [new Array(prices.length).fill(0)];
  for (let i = 1; i <= k; i++) {
    const row = [0];
    let maxDiff = -prices[0];
    for (let j = 1; j < prices.length; j++) {
      maxDiff = Math.max(maxDiff, table[i - 1][j - 1] - prices[j - 1]);
      row.push(Math.max(row[j - 1], prices[j] + maxDiff));
    }
    table.push(row);
  }
  const trades = [];
  let i = k;
  let j = prices.length - 1;
  while (i > 0 && j > 0) {
    if (table[i][j] === table[i][j - 1]) {
      j--;
      continue;
    }
    let buy = j - 1;
    while (table[i - 1][buy] + prices[j] - prices[buy] !== table[i][j]) buy--;
    trades.push({ type: 'SELL', day: j, price: prices[j] });
    trades.push({ type: 'BUY', day: buy, price: prices[buy] });
    i--;
    j = buy;
  }
  return { profit: table[k][prices.length - 1], trades };
}

module.exports = { findMaxProfit };
```

## n pairs parentheses (Python)

```python
class Parentheses(object):

    def find_pair(self, num_pairs):
        if num_pairs is None:
            raise TypeError('num_pairs cannot be None')
        if num_pairs < 0:
            raise ValueError('num_pairs cannot be < 0')
        if not num_pairs:
            return []
        results = []
        curr_results = []
        self._find_pair(num_pairs, num_pairs, curr_results, results)
        return results

    def _find_pair(self, nleft, nright, curr_results, results):
        if nleft == 0 and nright == 0:
            results.append(''.join(curr_results))
        else:
            if nleft >= 0:
                self._find_pair(nleft-1, nright, curr_results+['('], results)
            if nright > nleft:
                self._find_pair(nleft, nright-1, curr_results+[')'], results)
```

## n pairs parentheses (JavaScript)

```javascript
// All strings of n matched pairs of parentheses.

class Parentheses {
  findPair(numPairs) {
    if (numPairs == null) throw new TypeError('numPairs cannot be null');
    if (numPairs < 0) throw new RangeError('numPairs cannot be < 0');
    if (numPairs === 0) return [];
    const results = [];
    this._findPair(numPairs, numPairs, [], results);
    return results;
  }

  _findPair(nLeft, nRight, currResults, results) {
    if (nLeft === 0 && nRight === 0) {
      results.push(currResults.join(''));
      return;
    }
    if (nLeft >= 0) this._findPair(nLeft - 1, nRight, [...currResults, '('], results);
    if (nRight > nLeft) this._findPair(nLeft, nRight - 1, [...currResults, ')'], results);
  }
}

module.exports = { Parentheses };
```

## permutations (Python)

```python
from collections import OrderedDict


class Permutations(object):

    def _build_counts_map(self, string):
        counts_map = OrderedDict()
        for char in string:
            if char in counts_map:
                counts_map[char] += 1
            else:
                counts_map[char] = 1
        return counts_map

    def find_permutations(self, string):
        if string is None or string == '':
            return string
        counts_map = self._build_counts_map(string)
        curr_results = []
        results = []
        self._find_permutations(counts_map, curr_results, results, len(string))
        return results

    def _find_permutations(self, counts_map, curr_result,
                           results, input_length):
        for char in counts_map:
            if counts_map[char] == 0:
                continue
            curr_result.append(char)
            counts_map[char] -= 1
            if len(curr_result) == input_length:
                results.append(''.join(curr_result))
            else:
                self._find_permutations(counts_map, curr_result,
                                        results, input_length)
            counts_map[char] += 1
            curr_result.pop()
```

## permutations (JavaScript)

```javascript
// All permutations of a string, including repeated characters, in first-seen order.

class Permutations {
  _buildCountsMap(string) {
    const counts = new Map();
    for (const char of string) counts.set(char, (counts.get(char) || 0) + 1);
    return counts;
  }

  findPermutations(string) {
    if (string == null || string === '') return string;
    const countsMap = this._buildCountsMap(string);
    const results = [];
    this._findPermutations(countsMap, [], results, string.length);
    return results;
  }

  _findPermutations(countsMap, currResult, results, inputLength) {
    for (const char of countsMap.keys()) {
      if (countsMap.get(char) === 0) continue;
      currResult.push(char);
      countsMap.set(char, countsMap.get(char) - 1);
      if (currResult.length === inputLength) {
        results.push(currResult.join(''));
      } else {
        this._findPermutations(countsMap, currResult, results, inputLength);
      }
      countsMap.set(char, countsMap.get(char) + 1);
      currResult.pop();
    }
  }
}

module.exports = { Permutations };
```

## power set (Python)

```python
from collections import OrderedDict


class Combinatoric(object):

    def _build_counts_map(self, string):
        counts_map = OrderedDict()
        for char in string:
            if char in counts_map:
                counts_map[char] += 1
            else:
                counts_map[char] = 1
        return counts_map

    def find_power_set(self, string):
        if string is None:
            return string
        if string == '':
            return ['']
        counts_map = self._build_counts_map(string)
        curr_results = []
        results = []
        self._find_power_set(counts_map, curr_results,
                             results, index=0)
        results.append('')
        return results

    def _find_power_set(self, counts_map, curr_result,
                        results, index):
        for curr_index, char in enumerate(counts_map):
            if curr_index < index or counts_map[char] == 0:
                continue
            curr_result.append(char)
            counts_map[char] -= 1
            results.append(''.join(curr_result))
            self._find_power_set(counts_map, curr_result,
                                 results, curr_index)
            counts_map[char] += 1
            curr_result.pop()
```

## power set (JavaScript)

```javascript
// Every subset of the characters in a string, as strings. Each subset is built in order.

class Combinatoric {
  _buildCountsMap(string) {
    const counts = new Map();
    for (const char of string) counts.set(char, (counts.get(char) || 0) + 1);
    return counts;
  }

  findPowerSet(string) {
    if (string == null) return string;
    if (string === '') return [''];
    const countsMap = this._buildCountsMap(string);
    const results = [];
    this._findPowerSet(countsMap, [], results, 0);
    results.push('');
    return results;
  }

  _findPowerSet(countsMap, currResult, results, index) {
    const keys = [...countsMap.keys()];
    keys.forEach((char, currIndex) => {
      if (currIndex < index || countsMap.get(char) === 0) return;
      currResult.push(char);
      countsMap.set(char, countsMap.get(char) - 1);
      results.push(currResult.join(''));
      this._findPowerSet(countsMap, currResult, results, currIndex);
      countsMap.set(char, countsMap.get(char) + 1);
      currResult.pop();
    });
  }
}

module.exports = { Combinatoric };
```

## steps (JavaScript)

```javascript
// Count the ways to climb n steps taking 1, 2 or 3 steps at a time.

class Steps {
  countWays(numSteps) {
    if (numSteps == null || numSteps < 0) throw new TypeError('numSteps cannot be null or negative');
    return this._countWays(numSteps, new Map());
  }

  _countWays(numSteps, cache) {
    if (numSteps < 0) return 0;
    if (numSteps === 0) return 1;
    if (cache.has(numSteps)) return cache.get(numSteps);
    const ways =
      this._countWays(numSteps - 1, cache) +
      this._countWays(numSteps - 2, cache) +
      this._countWays(numSteps - 3, cache);
    cache.set(numSteps, ways);
    return ways;
  }
}

module.exports = { Steps };
```

## steps (Python)

```python
class Steps(object):

    def count_ways(self, num_steps):
        if num_steps is None or num_steps < 0:
            raise TypeError('num_steps cannot be None or negative')
        cache = {}
        return self._count_ways(num_steps, cache)

    def _count_ways(self, num_steps, cache):
        if num_steps < 0:
            return 0
        if num_steps == 0:
            return 1
        if num_steps in cache:
            return cache[num_steps]
        cache[num_steps] = (self._count_ways(num_steps-1, cache) +
                            self._count_ways(num_steps-2, cache) +
                            self._count_ways(num_steps-3, cache))
        return cache[num_steps]
```
