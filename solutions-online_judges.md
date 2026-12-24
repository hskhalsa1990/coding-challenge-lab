# Online Judges

## assign cookies (Python)

```python
class Solution(object):

    def find_content_children(self, greed_indices, cookie_sizes):
        if greed_indices is None or cookie_sizes is None:
            raise TypeError('greed_indices or cookie_sizes cannot be None')
        if not greed_indices or not cookie_sizes:
            return 0
        greed_indices.sort()
        cookie_sizes.sort()
        greed_index = 0
        num_children = 0
        for size in cookie_sizes:
            if greed_index >= len(greed_indices):
                break
            if size >= greed_indices[greed_index]:
                num_children += 1
                greed_index += 1
        return num_children
```

## assign cookies (JavaScript)

```javascript
function findContentChildren(greed, sizes) {
  if (greed == null || sizes == null) {
    throw new TypeError('arguments cannot be null');
  }
  const g = [...greed].sort((a, b) => a - b);
  let fed = 0;
  for (const size of [...sizes].sort((a, b) => a - b)) {
    if (fed < g.length && size >= g[fed]) fed++;
  }
  return fed;
}

module.exports = { findContentChildren };
```

## busiest period (Python)

```python
from enum import Enum


class Data(object):

    def __init__(self, timestamp, num_people, event_type):
        self.timestamp = timestamp
        self.num_people = num_people
        self.event_type = event_type

    def __lt__(self, other):
        return self.timestamp < other.timestamp


class Period(object):

    def __init__(self, start, end):
        self.start = start
        self.end = end

    def __eq__(self, other):
        return self.start == other.start and self.end == other.end

    def __repr__(self):
        return str(self.start) + ', ' + str(self.end)


class EventType(Enum):

    ENTER = 0
    EXIT = 1

class Solution(object):

    def find_busiest_period(self, data):
        if data is None:
            raise TypeError('data cannot be None')
        if not data:
            return None
        data.sort()
        max_period = Period(0, 0)
        max_people = 0
        curr_people = 0
        for index, interval in enumerate(data):
            if interval.event_type == EventType.ENTER:
                curr_people += interval.num_people
            elif interval.event_type == EventType.EXIT:
                curr_people -= interval.num_people
            else:
                raise ValueError('Invalid event type')
            if (index < len(data) - 1 and 
                    data[index].timestamp == data[index + 1].timestamp):
                continue
            if curr_people > max_people:
                max_people = curr_people
                max_period.start = data[index].timestamp
                if index < len(data) - 1:
                    max_period.end = data[index + 1].timestamp
                else:
                    max_period.end = data[index].timestamp
        return max_period
```

## busiest period (JavaScript)

```javascript
const EventType = Object.freeze({ ENTER: 0, EXIT: 1 });

function findBusiestPeriod(data) {
  if (data == null) throw new TypeError('data cannot be null');
  if (data.length === 0) return null;
  const events = [...data].sort((a, b) => a.timestamp - b.timestamp);
  let best = { start: 0, end: 0 };
  let most = 0;
  let people = 0;
  events.forEach((event, i) => {
    if (event.type === EventType.ENTER) people += event.count;
    else if (event.type === EventType.EXIT) people -= event.count;
    else throw new RangeError('Invalid event type');
    const next = events[i + 1];
    if (next && next.timestamp === event.timestamp) return;
    if (people > most) {
      most = people;
      best = { start: event.timestamp, end: (next || event).timestamp };
    }
  });
  return best;
}

module.exports = { EventType, findBusiestPeriod };
```

## island perimeter (Python)

```python
class Solution(object):

    def island_perimeter(self, grid):
        if grid is None:
            raise TypeError('grid cannot be None')
        sides = 0
        num_rows = len(grid)
        num_cols = len(grid[0])
        for i in range(num_rows):
            for j in range(num_cols):
                if grid[i][j] == 1:
                    # Check left
                    if j == 0 or grid[i][j - 1] == 0:
                        sides += 1
                    # Check right
                    if j == num_cols - 1 or grid[i][j + 1] == 0:
                        sides += 1
                    # Check up
                    if i == 0 or grid[i - 1][j] == 0:
                        sides += 1
                    # Check down
                    if i == num_rows - 1 or grid[i + 1][j] == 0:
                        sides += 1
        return sides
```

## island perimeter (JavaScript)

```javascript
function islandPerimeter(grid) {
  if (grid == null) {
    throw new TypeError('arguments cannot be null');
  }
  let sides = 0;
  grid.forEach((row, i) => row.forEach((cell, j) => {
    if (cell !== 1) return;
    for (const [r, c] of [[i - 1, j], [i + 1, j], [i, j - 1], [i, j + 1]]) {
      if (!grid[r] || !grid[r][c]) sides++;
    }
  }));
  return sides;
}

module.exports = { islandPerimeter };
```

## license key (Python)

```python
class Solution(object):

    def format_license_key(self, license_key, k):
        if license_key is None:
            raise TypeError('license_key must be a str')
        if not license_key:
            raise ValueError('license_key must not be empty')
        formatted_license_key = []
        num_chars = 0
        for char in license_key[::-1]:
            if char == '-':
                continue
            num_chars += 1
            formatted_license_key.append(char.upper())
            if num_chars >= k:
                formatted_license_key.append('-')
                num_chars = 0
        if formatted_license_key and formatted_license_key[-1] == '-':
            formatted_license_key.pop(-1)
        return ''.join(formatted_license_key[::-1])
```

## license key (JavaScript)

```javascript
function formatLicenseKey(key, k) {
  if (key == null || !(k > 0)) {
    throw new TypeError('arguments cannot be null');
  }
  if (key === '') throw new RangeError('key must not be empty');
  const chars = key.replace(/-/g, '').toUpperCase();
  const groups = [];
  for (let end = chars.length; end > 0; end -= k) {
    groups.unshift(chars.slice(Math.max(0, end - k), end));
  }
  return groups.join('-');
}

module.exports = { formatLicenseKey };
```

## longest abs file path (Python)

```python
class Solution(object):

    def length_longest_path(self, file_system):
        if file_system is None:
            raise TypeError('file_system cannot be None')
        max_len = 0
        path_len = {0: 0}
        for line in file_system.splitlines():
            name = line.lstrip('\t')
            depth = len(line) - len(name)
            if '.' in name:
                max_len = max(max_len, path_len[depth] + len(name))
            else:
                path_len[depth + 1] = path_len[depth] + len(name) + 1
        return max_len
```

## longest abs file path (JavaScript)

```javascript
// Longest absolute path to a file in a text file system. Tabs show depth, and names with a dot are files.

class Solution {
  lengthLongestPath(fileSystem) {
    if (fileSystem == null) throw new TypeError('fileSystem cannot be null');
    let maxLen = 0;
    const pathLen = new Map([[0, 0]]); // depth -> length of the path to that folder
    for (const line of fileSystem.split('\n')) {
      const name = line.replace(/^\t+/, '');
      const depth = line.length - name.length;
      if (name.includes('.')) {
        maxLen = Math.max(maxLen, pathLen.get(depth) + name.length);
      } else {
        pathLen.set(depth + 1, pathLen.get(depth) + name.length + 1);
      }
    }
    return maxLen;
  }
}

module.exports = { Solution };
```

## longest substr k distinct (Python)

```python
class Solution(object):

    def longest_substr(self, string, k):
        if string is None:
            raise TypeError('string cannot be None')
        if k is None:
            raise TypeError('k cannot be None')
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
// Length of the longest substring with at most k distinct characters.

class Solution {
  longestSubstr(string, k) {
    if (string == null) throw new TypeError('string cannot be null');
    if (k == null) throw new TypeError('k cannot be null');
    let lowIndex = 0;
    let maxLength = 0;
    const charsToIndex = new Map();
    for (let index = 0; index < string.length; index++) {
      charsToIndex.set(string[index], index);
      if (charsToIndex.size > k) {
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

## math ops (Python)

```python
from __future__ import division


class Solution(object):

    def __init__(self, upper_limit=100):
        self.max = None
        self.min = None
        # Mean
        self.num_items = 0
        self.running_sum = 0
        self.mean = None
        # Mode
        self.array = [0] * (upper_limit+1)
        self.mode_ocurrences = 0
        self.mode = None

    def insert(self, val):
        if val is None:
            raise TypeError('val cannot be None')
        if self.max is None or val > self.max:
            self.max = val
        if self.min is None or val < self.min:
            self.min = val
        # Calculate the mean
        self.num_items += 1
        self.running_sum += val
        self.mean = self.running_sum / self.num_items
        # Calculate the mode
        self.array[val] += 1
        if self.array[val] > self.mode_ocurrences:
            self.mode_ocurrences = self.array[val]
            self.mode = val
```

## math ops (JavaScript)

```javascript
// Track max, min, mean and mode of whole numbers from 0 to upperLimit as they arrive.

class Solution {
  constructor(upperLimit = 100) {
    this.upperLimit = upperLimit;
    this.max = null;
    this.min = null;
    this.numItems = 0;
    this.runningSum = 0;
    this.mean = null;
    this.array = new Array(upperLimit + 1).fill(0);
    this.modeOccurrences = 0;
    this.mode = null;
  }

  insert(val) {
    if (val == null) throw new TypeError('val cannot be null');
    if (val < 0 || val > this.upperLimit) throw new RangeError('val out of range');
    if (this.max === null || val > this.max) this.max = val;
    if (this.min === null || val < this.min) this.min = val;
    this.numItems += 1;
    this.runningSum += val;
    this.mean = this.runningSum / this.numItems;
    this.array[val] += 1;
    if (this.array[val] > this.modeOccurrences) {
      this.modeOccurrences = this.array[val];
      this.mode = val;
    }
  }
}

module.exports = { Solution };
```

## max profit (Python)

```python
import sys


class Solution(object):

    def find_max_profit(self, prices):
        if prices is None:
            raise TypeError('prices cannot be None')
        if len(prices) < 2:
            raise ValueError('prices must have at least two values')
        min_price = prices.pop(0)
        max_profit = prices[0] - min_price
        for price in prices:
            profit = price - min_price
            min_price = min(price, min_price)
            max_profit = max(profit, max_profit)
        return max_profit
```

## max profit (JavaScript)

```javascript
// Best profit from buying once and selling once later. Returns a negative value when prices only fall.

class Solution {
  findMaxProfit(prices) {
    if (prices == null) throw new TypeError('prices cannot be null');
    if (prices.length < 2) throw new RangeError('prices must have at least two values');
    let minPrice = prices[0];
    let maxProfit = prices[1] - minPrice;
    for (const price of prices.slice(1)) {
      const profit = price - minPrice;
      minPrice = Math.min(price, minPrice);
      maxProfit = Math.max(profit, maxProfit);
    }
    return maxProfit;
  }
}

module.exports = { Solution };
```

## maximizing xor (Python)

```python
class Solution(object):

    def max_xor(self, lower, upper):
        result = 0
        for l in range(lower, upper + 1):
            for u in range(lower, upper + 1):
                curr = l ^ u
                if result < curr:
                    result = curr
        return result
```

## maximizing xor (JavaScript)

```javascript
// Largest value of l XOR u for any pair l, u in the range lower..upper (both included).

class Solution {
  maxXor(lower, upper) {
    let result = 0;
    for (let l = lower; l <= upper; l++) {
      for (let u = lower; u <= upper; u++) {
        const curr = l ^ u;
        if (result < curr) result = curr;
      }
    }
    return result;
  }
}

module.exports = { Solution };
```

## merge ranges (Python)

```python
class Solution(object):

    def merge_ranges(self, array):
        if array is None:
            raise TypeError('array cannot be None')
        if not array:
            return array
        sorted_array = sorted(array)
        merged_array = [sorted_array[0]]
        for index, item in enumerate(sorted_array):
            if index == 0:
                continue
            start_prev, end_prev = merged_array[-1]
            start_curr, end_curr = item
            if end_prev < start_curr:
                # No overlap, add the entry
                merged_array.append(item)
            else:
                # Overlap, update the previous entry's end value
                merged_array[-1] = (start_prev, max(end_prev, end_curr))
        return merged_array
```

## merge ranges (JavaScript)

```javascript
// Merge overlapping [start, end] ranges. Input pairs are arrays of two numbers.

class Solution {
  mergeRanges(array) {
    if (array == null) throw new TypeError('array cannot be null');
    if (array.length === 0) return array;
    const sorted = [...array].sort((a, b) => a[0] - b[0] || a[1] - b[1]);
    const merged = [sorted[0]];
    for (let index = 1; index < sorted.length; index++) {
      const [startPrev, endPrev] = merged[merged.length - 1];
      const [startCurr, endCurr] = sorted[index];
      if (endPrev < startCurr) {
        merged.push(sorted[index]);
      } else {
        merged[merged.length - 1] = [startPrev, Math.max(endPrev, endCurr)];
      }
    }
    return merged;
  }
}

module.exports = { Solution };
```

## move zeroes (Python)

```python
class Solution(object):

    def move_zeroes(self, nums):
        if nums is None:
            raise TypeError('nums cannot be None')
        pos = 0
        for num in nums:
            if num != 0:
                nums[pos] = num
                pos += 1
        if pos < len(nums):
            nums[pos:] = [0] * (len(nums) - pos)
```

## move zeroes (JavaScript)

```javascript
// Move all zeroes to the end of the array, keeping the order of the other values. Works in place.

class Solution {
  moveZeroes(nums) {
    if (nums == null) throw new TypeError('nums cannot be null');
    let pos = 0;
    for (const num of nums) {
      if (num !== 0) {
        nums[pos] = num;
        pos++;
      }
    }
    for (let i = pos; i < nums.length; i++) nums[i] = 0;
  }
}

module.exports = { Solution };
```

## mult other numbers (Python)

```python
class Solution(object):

    def mult_other_numbers_brute(self, array):
        if array is None:
            raise TypeError('array cannot be None')
        if not array:
            return array
        if len(array) == 1:
            return []
        result = []
        for i in range(len(array)):
            curr_sum = 1
            for j in range(len(array)):
                if i == j:
                    continue
                curr_sum *= array[j]
            result.append(curr_sum)
        return result

    def mult_other_numbers(self, array):
        if array is None:
            raise TypeError('array cannot be None')
        if not array:
            return array
        if len(array) == 1:
            return []
        result = [None] * len(array)
        curr_product = 1
        for i in range(len(array)):
            result[i] = curr_product
            curr_product *= array[i]
        curr_product = 1
        for i in range(len(array))[::-1]:
            result[i] *= curr_product
            curr_product *= array[i]
        return result
```

## mult other numbers (JavaScript)

```javascript
// For each position, the product of all the other numbers, without division.

class Solution {
  multOtherNumbers(array) {
    if (array == null) throw new TypeError('array cannot be null');
    if (array.length === 0) return array;
    if (array.length === 1) return [];
    const result = new Array(array.length).fill(null);
    let currProduct = 1;
    for (let i = 0; i < array.length; i++) {
      result[i] = currProduct;
      currProduct *= array[i];
    }
    currProduct = 1;
    for (let i = array.length - 1; i >= 0; i--) {
      result[i] *= currProduct;
      currProduct *= array[i];
    }
    return result;
  }
}

module.exports = { Solution };
```

## nim (Python)

```python
class Solution(object):

    def can_win_nim(self, num_stones_left):
        return num_stones_left % 4 != 0
```

## nim (JavaScript)

```javascript
// Nim with one pile: the first player wins unless the number of stones is a multiple of 4.

class Solution {
  canWinNim(numStonesLeft) {
    if (numStonesLeft == null) throw new TypeError('numStonesLeft cannot be null');
    return numStonesLeft % 4 !== 0;
  }
}

module.exports = { Solution };
```

## prod three (Python)

```python
class Solution(object):

    def max_prod_three_nlogn(self, array):
        if array is None:
            raise TypeError('array cannot be None')
        if len(array) < 3:
            raise ValueError('array must have 3 or more ints')
        array.sort()
        product = 1
        for item in array[-3:]:
            product *= item
        return product

    def max_prod_three(self, array):
        if array is None:
            raise TypeError('array cannot be None')
        if len(array) < 3:
            raise ValueError('array must have 3 or more ints')
        curr_max_prod_three = array[0] * array[1] * array[2]
        max_prod_two = array[0] * array[1]
        min_prod_two = array[0] * array[1]
        max_num = max(array[0], array[1])
        min_num = min(array[0], array[1])
        for i in range(2, len(array)):
            curr_max_prod_three = max(curr_max_prod_three,
                                      max_prod_two * array[i],
                                      min_prod_two * array[i])
            max_prod_two = max(max_prod_two,
                               max_num * array[i],
                               min_num * array[i])
            min_prod_two = min(min_prod_two,
                               max_num * array[i],
                               min_num * array[i])
            max_num = max(max_num, array[i])
            min_num = min(min_num, array[i])
        return curr_max_prod_three
```

## prod three (JavaScript)

```javascript
// Largest product of three numbers in an array.

class Solution {
  maxProdThreeNlogn(array) {
    if (array == null) throw new TypeError('array cannot be null');
    if (array.length < 3) throw new RangeError('array must have 3 or more ints');
    array.sort((a, b) => a - b);
    let product = 1;
    for (const item of array.slice(-3)) product *= item;
    return product;
  }

  maxProdThree(array) {
    if (array == null) throw new TypeError('array cannot be null');
    if (array.length < 3) throw new RangeError('array must have 3 or more ints');
    let currMaxProdThree = array[0] * array[1] * array[2];
    let maxProdTwo = array[0] * array[1];
    let minProdTwo = array[0] * array[1];
    let maxNum = Math.max(array[0], array[1]);
    let minNum = Math.min(array[0], array[1]);
    for (let i = 2; i < array.length; i++) {
      currMaxProdThree = Math.max(currMaxProdThree, maxProdTwo * array[i], minProdTwo * array[i]);
      maxProdTwo = Math.max(maxProdTwo, maxNum * array[i], minNum * array[i]);
      minProdTwo = Math.min(minProdTwo, maxNum * array[i], minNum * array[i]);
      maxNum = Math.max(maxNum, array[i]);
      minNum = Math.min(minNum, array[i]);
    }
    return currMaxProdThree;
  }
}

module.exports = { Solution };
```

## ransom note (Python)

```python
class Solution(object):

    def match_note_to_magazine(self, ransom_note, magazine):
        if ransom_note is None or magazine is None:
            raise TypeError('ransom_note or magazine cannot be None')
        seen_chars = {}
        for char in magazine:
            if char in seen_chars:
                seen_chars[char] += 1
            else:
                seen_chars[char] = 1
        for char in ransom_note:
            try:
                seen_chars[char] -= 1
            except KeyError:
                return False
            if seen_chars[char] < 0:
                return False
        return True
```

## ransom note (JavaScript)

```javascript
function matchNoteToMagazine(note, magazine) {
  if (note == null || magazine == null) {
    throw new TypeError('arguments cannot be null');
  }
  const seen = new Map();
  for (const ch of magazine) seen.set(ch, (seen.get(ch) || 0) + 1);
  for (const ch of note) {
    if (!seen.get(ch)) return false;
    seen.set(ch, seen.get(ch) - 1);
  }
  return true;
}

module.exports = { matchNoteToMagazine };
```

## sentence screen fit (Python)

```python
class Solution(object):

    def count_sentence_fit_brute_force(self, sentence, rows, cols):
        if sentence is None:
            raise TypeError('sentence cannot be None')
        if rows is None or cols is None:
            raise TypeError('rows and cols cannot be None')
        if rows < 0 or cols < 0:
            raise ValueError('rows and cols cannot be negative')
        if cols == 0 or not sentence:
            return 0
        curr_row = 0
        curr_col = 0
        count = 0
        while curr_row < rows:
            for word in sentence:
                # If the current word doesn't fit on the current line,
                # move to the next line
                if len(word) > cols - curr_col:
                    curr_col = 0
                    curr_row += 1
                # If we are beyond the number of rows, return
                if curr_row >= rows:
                    return count
                # If the current word fits on the current line,
                # 'insert' it here
                if len(word) <= cols - curr_col:
                    curr_col += len(word) + 1
                # If it still doesn't fit, then the word is too long
                # and we should just return the current count
                else:
                    return count
            count += 1
        return count

    def count_sentence_fit(self, sentence, rows, cols):
        if sentence is None:
            raise TypeError('sentence cannot be None')
        if rows is None or cols is None:
            raise TypeError('rows and cols cannot be None')
        if rows < 0 or cols < 0:
            raise ValueError('rows and cols cannot be negative')
        if cols == 0 or not sentence:
            return 0
        string = ' '.join(sentence) + ' '
        start = 0
        str_len = len(string)
        for row in range(rows):
            start += cols
            # We don't need extra space for the current row
            if string[start % str_len] == ' ':
                start += 1
            # The current row can't fit, so we'll need to 
            # remove characters from the next word
            else:
                while (start > 0 and string[(start - 1) % str_len] != ' '):
                    start -= 1
        return start // str_len
```

## sentence screen fit (JavaScript)

```javascript
function countSentenceFit(sentence, rows, cols) {
  if (sentence == null || rows == null || cols == null) {
    throw new TypeError('arguments cannot be null');
  }
  if (rows < 0 || cols < 0) throw new RangeError('rows and cols cannot be negative');
  if (cols === 0 || sentence.length === 0) return 0;
  if (sentence.some((word) => word.length > cols)) return 0;
  const text = `${sentence.join(' ')} `;
  let start = 0;
  for (let row = 0; row < rows; row++) {
    start += cols;
    if (text[start % text.length] === ' ') start++;
    else while (start > 0 && text[(start - 1) % text.length] !== ' ') start--;
  }
  return Math.floor(start / text.length);
}

module.exports = { countSentenceFit };
```

## str diff (JavaScript)

```javascript
function findDiff(s, t) {
  if (s == null || t == null) {
    throw new TypeError('arguments cannot be null');
  }
  const seen = new Map();
  for (const ch of s) seen.set(ch, (seen.get(ch) || 0) + 1);
  for (const ch of t) {
    if (!seen.get(ch)) return ch;
    seen.set(ch, seen.get(ch) - 1);
  }
  return null;
}

module.exports = { findDiff };
```

## str diff (Python)

```python
class Solution(object):

    def find_diff(self, s, t):
        if s is None or t is None:
            raise TypeError('s or t cannot be None')
        seen = {}
        for char in s:
            if char in seen:
                seen[char] += 1
            else:
                seen[char] = 1
        for char in t:
            try:
                seen[char] -= 1
            except KeyError:
                return char
            if seen[char] < 0:
                return char
        return None
```

## sub two (JavaScript)

```javascript
function subTwo(a, b) {
  if (a == null || b == null) {
    throw new TypeError('arguments cannot be null');
  }
  // JavaScript bitwise operators work on 32-bit two's complement
  while (b !== 0) {
    [a, b] = [a ^ b, (~a & b) << 1];
  }
  return a;
}

module.exports = { subTwo };
```

## sub two (Python)

```python
class Solution(object):

    def sub_two(self, a, b):
        if a is None or b is None:
            raise TypeError('a or b cannot be None')
        # Python ints are unbounded, so emulate 32-bit two's complement
        mask = 0xFFFFFFFF
        a, b = a & mask, b & mask
        while b:
            a, b = a ^ b, ((~a & b) << 1) & mask
        return a if a <= 0x7FFFFFFF else ~(a ^ mask)
```

## sum two (JavaScript)

```javascript
function sumTwo(a, b) {
  if (a == null || b == null) {
    throw new TypeError('arguments cannot be null');
  }
  // JavaScript bitwise operators work on 32-bit two's complement
  while (b !== 0) {
    [a, b] = [a ^ b, (a & b) << 1];
  }
  return a;
}

module.exports = { sumTwo };
```

## sum two (Python)

```python
class Solution(object):

    def sum_two(self, a, b):
        if a is None or b is None:
            raise TypeError('a or b cannot be None')
        # Python ints are unbounded, so emulate 32-bit two's complement
        mask = 0xFFFFFFFF
        a, b = a & mask, b & mask
        while b:
            a, b = a ^ b, ((a & b) << 1) & mask
        return a if a <= 0x7FFFFFFF else ~(a ^ mask)
```

## utopian tree (JavaScript)

```javascript
function utopianTreeHeight(cycles) {
  if (cycles == null) {
    throw new TypeError('arguments cannot be null');
  }
  let height = 1;
  for (let i = 1; i <= cycles; i++) height = i % 2 ? height * 2 : height + 1;
  return height;
}

module.exports = { utopianTreeHeight };
```

## utopian tree (Python)

```python
class Solution(object):

    def calc_utopian_tree_height(self, cycles):
        height = 1
        if cycles == 0:
            return height
        for i in range(1, cycles+1):
            if i % 2 == 1:
                height *= 2
            else:
                height += 1
        return height

run -i test_utopian_tree.py
```
