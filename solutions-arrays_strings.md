# Arrays Strings

## compress (Python)

```python
class CompressString(object):

    def compress(self, string):
        if string is None or not string:
            return string
        result = ''
        prev_char = string[0]
        count = 0
        for char in string:
            if char == prev_char:
                count += 1
            else:
                result += self._calc_partial_result(prev_char, count)
                prev_char = char
                count = 1
        result += self._calc_partial_result(prev_char, count)
        return result if len(result) < len(string) else string

    def _calc_partial_result(self, prev_char, count):
        return prev_char + (str(count) if count > 1 else '')
```

## compress (JavaScript)

```javascript
// Run-length encode a string: "AAABCC" -> "A3BC2". Return the original string
// when the encoding is not shorter.

function calcPartialResult(prevChar, count) {
  return prevChar + (count > 1 ? String(count) : '');
}

function compressString(string) {
  if (string == null || string.length === 0) return string;
  let result = '';
  let prevChar = string[0];
  let count = 0;
  for (const char of string) {
    if (char === prevChar) {
      count++;
    } else {
      result += calcPartialResult(prevChar, count);
      prevChar = char;
      count = 1;
    }
  }
  result += calcPartialResult(prevChar, count);
  return result.length < string.length ? result : string;
}

module.exports = { compressString };
```

## compress alt (Python)

```python
def compress_string(string):
    if string is None or len(string) == 0:
        return string

    # Calculate the size of the compressed string
    size = 0
    last_char = string[0]
    for char in string:
        if char != last_char:
            size += 2
            last_char = char
    size += 2

    # If the compressed string size is greater than
    # or equal to string size, return original string
    if size >= len(string):
        return string

    # Create compressed_string
    # New objective:
    # Single characters are to be left as is
    # Double characters are to be left as are
    compressed_string = list()
    count = 0
    last_char = string[0]
    for char in string:
        if char == last_char:
            count += 1
        else:
            # Do the old compression tricks only if count exceeds two
            if count > 2:
                compressed_string.append(last_char)
                compressed_string.append(str(count))
                count = 1
                last_char = char
            # If count is either 1 or 2
            else:
                # If count is 1, leave the char as is
                if count == 1:
                    compressed_string.append(last_char)
                    count = 1
                    last_char = char
                # If count is 2, append the character twice
                else:
                    compressed_string.append(last_char)
                    compressed_string.append(last_char)
                    count = 1
                    last_char = char
    compressed_string.append(last_char)
    compressed_string.append(str(count))

    # Convert the characters in the list to a string
    return "".join(compressed_string)

def split_to_blocks(string):
    block = ''
    for char, next_char in zip(string, string[1:] + ' '):
        block += char
        if char is not next_char:
            yield block
            block = ''


def compress_block(block):
    if len(block) <= 2:
        return block
    else:
        return block[0] + str(len(block))


def compress_string(string):
    if string is None or not string:
        return string
    compressed = (compress_block(block) for block in split_to_blocks(string))
    result = ''.join(compressed)
    return result if len(result) < len(string) else string
```

## compress alt (JavaScript)

```javascript
// Alternative run-length encoding. Runs of 1 or 2 characters are kept as they
// are, and longer runs become "<char><count>".

function splitToBlocks(string) {
  const blocks = [];
  let block = '';
  const chars = [...string];
  const nextChars = chars.slice(1).concat(' ');
  chars.forEach((char, i) => {
    block += char;
    if (char !== nextChars[i]) {
      blocks.push(block);
      block = '';
    }
  });
  return blocks;
}

function compressBlock(block) {
  if (block.length <= 2) return block;
  return block[0] + String(block.length);
}

function compressString(string) {
  if (string == null || string.length === 0) return string;
  const result = splitToBlocks(string).map(compressBlock).join('');
  return result.length < string.length ? result : string;
}

module.exports = { compressString };
```

## fizz buzz (Python)

```python
class Solution(object):

    def fizz_buzz(self, num):
        if num is None:
            raise TypeError('num cannot be None')
        if num < 1:
            raise ValueError('num cannot be less than one')
        results = []
        for i in range(1, num + 1):
            if i % 3 == 0 and i % 5 == 0:
                results.append('FizzBuzz')
            elif i % 3 == 0:
                results.append('Fizz')
            elif i % 5 == 0:
                results.append('Buzz')
            else:
                results.append(str(i))
        return results
```

## fizz buzz (JavaScript)

```javascript
// Return the numbers 1..num as strings, replacing multiples of 3 with "Fizz",
// multiples of 5 with "Buzz", and multiples of both with "FizzBuzz".
function fizzBuzz(num) {
  if (num == null) {
    throw new TypeError('num cannot be null');
  }
  if (num < 1) {
    throw new Error('num cannot be less than one');
  }
  const results = [];
  for (let i = 1; i <= num; i++) {
    if (i % 3 === 0 && i % 5 === 0) results.push('FizzBuzz');
    else if (i % 3 === 0) results.push('Fizz');
    else if (i % 5 === 0) results.push('Buzz');
    else results.push(String(i));
  }
  return results;
}

module.exports = { fizzBuzz };
```

## hash map (Python)

```python
class Item(object):

    def __init__(self, key, value):
        self.key = key
        self.value = value


class HashTable(object):

    def __init__(self, size):
        self.size = size
        self.table = [[] for _ in range(self.size)]

    def _hash_function(self, key):
        return key % self.size

    def set(self, key, value):
        hash_index = self._hash_function(key)
        for item in self.table[hash_index]:
            if item.key == key:
                item.value = value
                return
        self.table[hash_index].append(Item(key, value))

    def get(self, key):
        hash_index = self._hash_function(key)
        for item in self.table[hash_index]:
            if item.key == key:
                return item.value
        raise KeyError('Key not found')

    def remove(self, key):
        hash_index = self._hash_function(key)
        for index, item in enumerate(self.table[hash_index]):
            if item.key == key:
                del self.table[hash_index][index]
                return
        raise KeyError('Key not found')

run -i test_hash_map.py
```

## hash map (JavaScript)

```javascript
// A hash table with separate chaining: each bucket is a list of items.

class Item {
  constructor(key, value) {
    this.key = key;
    this.value = value;
  }
}

class HashTable {
  constructor(size) {
    this.size = size;
    this.table = Array.from({ length: size }, () => []);
  }

  hashFunction(key) {
    return key % this.size;
  }

  set(key, value) {
    const bucket = this.table[this.hashFunction(key)];
    for (const item of bucket) {
      if (item.key === key) {
        item.value = value;
        return;
      }
    }
    bucket.push(new Item(key, value));
  }

  get(key) {
    for (const item of this.table[this.hashFunction(key)]) {
      if (item.key === key) return item.value;
    }
    throw new Error('Key not found');
  }

  remove(key) {
    const bucket = this.table[this.hashFunction(key)];
    const index = bucket.findIndex((item) => item.key === key);
    if (index === -1) throw new Error('Key not found');
    bucket.splice(index, 1);
  }
}

module.exports = { HashTable };
```

## permutation (Python)

```python
class Permutations(object):

    def is_permutation(self, str1, str2):
        if str1 is None or str2 is None:
            return False
        return sorted(str1) == sorted(str2)

from collections import defaultdict


class PermutationsAlt(object):

    def is_permutation(self, str1, str2):
        if str1 is None or str2 is None:
            return False
        if len(str1) != len(str2):
            return False
        unique_counts1 = defaultdict(int)
        unique_counts2 = defaultdict(int)
        for char in str1:
            unique_counts1[char] += 1
        for char in str2:
            unique_counts2[char] += 1
        return unique_counts1 == unique_counts2

run -i test_permutation_solution.py
```

## permutation (JavaScript)

```javascript
// Two strings are permutations if they contain the same characters the same
// number of times.

function isPermutation(str1, str2) {
  if (str1 == null || str2 == null) return false;
  return [...str1].sort().join('') === [...str2].sort().join('');
}

function isPermutationAlt(str1, str2) {
  if (str1 == null || str2 == null) return false;
  if (str1.length !== str2.length) return false;
  const counts = new Map();
  for (const char of str1) counts.set(char, (counts.get(char) || 0) + 1);
  for (const char of str2) counts.set(char, (counts.get(char) || 0) - 1);
  return [...counts.values()].every((count) => count === 0);
}

module.exports = { isPermutation, isPermutationAlt };
```

## priority queue (Python)

```python
import sys


class PriorityQueueNode(object):

    def __init__(self, obj, key):
        self.obj = obj
        self.key = key

    def __repr__(self):
        return str(self.obj) + ': ' + str(self.key)


class PriorityQueue(object):

    def __init__(self):
        self.array = []

    def __len__(self):
        return len(self.array)

    def insert(self, node):
        self.array.append(node)
        return self.array[-1]

    def extract_min(self):
        if not self.array:
            return None
        minimum = sys.maxsize
        for index, node in enumerate(self.array):
            if node.key < minimum:
                minimum = node.key
                minimum_index = index
        return self.array.pop(minimum_index)

    def decrease_key(self, obj, new_key):
        for node in self.array:
            if node.obj is obj:
                node.key = new_key
                return node
        return None
```

## priority queue (JavaScript)

```javascript
// A simple priority queue. extractMin scans the array, which is O(n).

class PriorityQueueNode {
  constructor(obj, key) {
    this.obj = obj;
    this.key = key;
  }
}

class PriorityQueue {
  constructor() {
    this.array = [];
  }

  get length() {
    return this.array.length;
  }

  insert(node) {
    this.array.push(node);
    return this.array[this.array.length - 1];
  }

  extractMin() {
    if (this.array.length === 0) return null;
    let minIndex = 0;
    for (let i = 1; i < this.array.length; i++) {
      if (this.array[i].key < this.array[minIndex].key) minIndex = i;
    }
    return this.array.splice(minIndex, 1)[0];
  }

  decreaseKey(obj, newKey) {
    for (const node of this.array) {
      if (node.obj === obj) {
        node.key = newKey;
        return node;
      }
    }
    return null;
  }
}

module.exports = { PriorityQueue, PriorityQueueNode };
```

## reverse string (Python)

```python
from __future__ import division


class ReverseString(object):

    def reverse(self, chars):
        if chars:
            size = len(chars)
            for i in range(size // 2):
                chars[i], chars[size - 1 - i] = \
                    chars[size - 1 - i], chars[i]
        return chars

class ReverseStringAlt(object):

    def reverse_string_alt(string):
        if string:
            return string[::-1]
        return string

    def reverse_string_alt2(string):
        if string:
            return ''.join(reversed(string))
        return string

# %load reverse_string.cpp
#include <stdio.h>

void Reverse(char* str) {
    if (str) {
        char* i = str;	// first letter
        char* j = str;	// last letter
        
        // find the end of the string
        while (*j) {
            j++;
        }
        
        // don't point to the null terminator
        j--;
        
        char tmp;
        
        // swap chars to reverse the string
        while (i < j) {
            tmp = *i;
            *i++ = *j;
            *j-- = tmp;
        }
    }
}

int main() {
    char test0[] = "";
    char test1[] = "foo";
    Reverse(NULL);
    Reverse(test0);
    Reverse(test1);
    printf("%s \n", test0);
    printf("%s \n", test1);
    return 0;
}
```

## reverse string (JavaScript)

```javascript
// Reverse an array of characters in place and return it.
function reverse(chars) {
  if (chars) {
    let i = 0;
    let j = chars.length - 1;
    while (i < j) {
      [chars[i], chars[j]] = [chars[j], chars[i]];
      i++;
      j--;
    }
  }
  return chars;
}

module.exports = { reverse };
```

## rotation (Python)

```python
class Rotation(object):

    def is_substring(self, s1, s2):
        return s1 in s2

    def is_rotation(self, s1, s2):
        if s1 is None or s2 is None:
            return False
        if len(s1) != len(s2):
            return False
        return self.is_substring(s1, s2 + s2)
```

## rotation (JavaScript)

```javascript
// s2 is a rotation of s1 if s2 appears inside s1 + s1.

function isSubstring(s1, s2) {
  return s2.includes(s1);
}

function isRotation(s1, s2) {
  if (s1 == null || s2 == null) return false;
  if (s1.length !== s2.length) return false;
  return isSubstring(s1, s2 + s2);
}

module.exports = { isRotation, isSubstring };
```

## str diff (JavaScript)

```javascript
// str2 is str1 with one extra character. Find that character.

function findDiff(str1, str2) {
  if (str1 == null || str2 == null) throw new TypeError('str1 or str2 cannot be null');
  const seen = new Map();
  for (const char of str1) seen.set(char, (seen.get(char) || 0) + 1);
  for (const char of str2) {
    if (!seen.has(char)) return char;
    seen.set(char, seen.get(char) - 1);
    if (seen.get(char) < 0) return char;
  }
  for (const char of seen.keys()) return char;
  return undefined;
}

// XOR every character code. Matching pairs cancel out, leaving the extra one.
function findDiffXor(str1, str2) {
  if (str1 == null || str2 == null) throw new TypeError('str1 or str2 cannot be null');
  let result = 0;
  for (const char of str1) result ^= char.charCodeAt(0);
  for (const char of str2) result ^= char.charCodeAt(0);
  return String.fromCharCode(result);
}

module.exports = { findDiff, findDiffXor };
```

## str diff (Python)

```python
class Solution(object):

    def find_diff(self, str1, str2):
        if str1 is None or str2 is None:
            raise TypeError('str1 or str2 cannot be None')
        seen = {}
        for char in str1:
            if char in seen:
                seen[char] += 1
            else:
                seen[char] = 1
        for char in str2:
            try:
                seen[char] -= 1
            except KeyError:
                return char
            if seen[char] < 0:
                return char
        for char, count in seen.items():
            return char

    def find_diff_xor(self, str1, str2):
        if str1 is None or str2 is None:
            raise TypeError('str1 or str2 cannot be None')
        result = 0
        for char in str1:
            result ^= ord(char)
        for char in str2:
            result ^= ord(char)
        return chr(result)
```

## two sum (JavaScript)

```javascript
// Two-sum: return the indices [i, j] of the two numbers that add up to target.
function twoSum(nums, target) {
  if (nums == null || target == null) {
    throw new TypeError('nums or target cannot be null');
  }
  if (nums.length === 0) {
    throw new Error('nums cannot be empty');
  }
  const cache = new Map();
  for (let index = 0; index < nums.length; index++) {
    const num = nums[index];
    if (cache.has(num)) {
      return [cache.get(num), index];
    }
    cache.set(target - num, index);
  }
  return null;
}

module.exports = { twoSum };
```

## two sum (Python)

```python
class Solution(object):

    def two_sum(self, nums, target):
        if nums is None or target is None:
            raise TypeError('nums or target cannot be None')
        if not nums:
            raise ValueError('nums cannot be empty')
        cache = {}
        for index, num in enumerate(nums):
            cache_target = target - num
            if num in cache:
                return [cache[num], index]
            else:
                cache[cache_target] = index
        return None
```

## unique chars (JavaScript)

```javascript
// Three ways to check whether a string has all unique characters.

// Compare the size of a set with the length of the string.
function hasUniqueCharsSet(string) {
  if (string == null) return false;
  return new Set(string).size === string.length;
}

// Track seen characters while scanning the string.
function hasUniqueChars(string) {
  if (string == null) return false;
  const seen = new Set();
  for (const char of string) {
    if (seen.has(char)) return false;
    seen.add(char);
  }
  return true;
}

// Count each character by scanning the string again. No extra storage.
function hasUniqueCharsInPlace(string) {
  if (string == null) return false;
  for (const char of string) {
    if (string.split(char).length - 1 > 1) return false;
  }
  return true;
}

module.exports = { hasUniqueChars, hasUniqueCharsSet, hasUniqueCharsInPlace };
```

## unique chars (Python)

```python
class UniqueCharsSet(object):

    def has_unique_chars(self, string):
        if string is None:
            return False
        return len(set(string)) == len(string)

class UniqueChars(object):

    def has_unique_chars(self, string):
        if string is None:
            return False
        chars_set = set()
        for char in string:
            if char in chars_set:
                return False
            else:
                chars_set.add(char)
        return True

class UniqueCharsInPlace(object):

    def has_unique_chars(self, string):
        if string is None:
            return False
        for char in string:
            if string.count(char) > 1:
                return False
        return True
```
