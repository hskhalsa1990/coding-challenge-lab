# Math Probability

## add digits (Python)

```python
class Solution(object):

    def add_digits(self, num):
        if num is None:
            raise TypeError('num cannot be None')
        if num < 0:
            raise ValueError('num cannot be negative')
        digits = []
        while num != 0:
            digits.append(num % 10)
            num //= 10
        digits_sum = sum(digits)
        if digits_sum >= 10:
            return self.add_digits(digits_sum)
        else:
            return digits_sum

    def add_digits_optimized(self, num):
        if num is None:
            raise TypeError('num cannot be None')
        if num < 0:
            raise ValueError('num cannot be negative')
        if num == 0:
            return 0
        elif num % 9 == 0:
            return 9
        else:
            return num % 9
```

## add digits (JavaScript)

```javascript
// Repeatedly add the digits of a number until one digit is left.

class Solution {
  addDigits(num) {
    if (num == null) throw new TypeError('num cannot be null');
    if (num < 0) throw new RangeError('num cannot be negative');
    let digitsSum = 0;
    let n = num;
    while (n !== 0) {
      digitsSum += n % 10;
      n = Math.floor(n / 10);
    }
    return digitsSum >= 10 ? this.addDigits(digitsSum) : digitsSum;
  }

  addDigitsOptimized(num) {
    if (num == null) throw new TypeError('num cannot be null');
    if (num < 0) throw new RangeError('num cannot be negative');
    if (num === 0) return 0;
    return num % 9 === 0 ? 9 : num % 9;
  }
}

module.exports = { Solution };
```

## check prime (Python)

```python
import math


class Math(object):

    def check_prime(self, num):
        if num is None:
            raise TypeError('num cannot be None')
        if num < 2:
            return False
        for i in range(2, num):
            if num % i == 0:
                return False
        return True

    def check_prime_optimized(self, num):
        if num is None:
            raise TypeError('num cannot be None')
        if num < 2:
            return False
        for i in range(2, int(math.sqrt(num)+1)):
            if num % i == 0:
                return False
        return True
```

## check prime (JavaScript)

```javascript
// Check whether a whole number is prime.

class PrimeMath {
  checkPrime(num) {
    if (num == null || !Number.isInteger(num)) throw new TypeError('num must be an integer');
    if (num < 2) return false;
    for (let i = 2; i < num; i++) {
      if (num % i === 0) return false;
    }
    return true;
  }

  checkPrimeOptimized(num) {
    if (num == null || !Number.isInteger(num)) throw new TypeError('num must be an integer');
    if (num < 2) return false;
    const limit = Math.floor(Math.sqrt(num)) + 1;
    for (let i = 2; i < limit; i++) {
      if (num % i === 0) return false;
    }
    return true;
  }
}

module.exports = { PrimeMath };
```

## generate primes (Python)

```python
import math


class PrimeGenerator(object):

    def generate_primes(self, max_num):
        if max_num is None:
            raise TypeError('max_num cannot be None')
        array = [True] * max_num
        array[0] = False
        array[1] = False
        prime = 2
        while prime <= math.sqrt(max_num):
            self._cross_off(array, prime)
            prime = self._next_prime(array, prime)
        return array

    def _cross_off(self, array, prime):
        for index in range(prime*prime, len(array), prime):
            # Start with prime*prime because if we have a k*prime
            # where k < prime, this value would have already been
            # previously crossed off
            array[index] = False

    def _next_prime(self, array, prime):
        next = prime + 1
        while next < len(array) and not array[next]:
            next += 1
        return next
```

## generate primes (JavaScript)

```javascript
// Sieve of Eratosthenes: array[i] is true when i is prime.

class PrimeGenerator {
  generatePrimes(maxNum) {
    if (maxNum == null || !Number.isInteger(maxNum)) throw new TypeError('maxNum must be an integer');
    const array = new Array(maxNum).fill(true);
    if (maxNum > 0) array[0] = false;
    if (maxNum > 1) array[1] = false;
    let prime = 2;
    while (prime <= Math.sqrt(maxNum)) {
      this._crossOff(array, prime);
      prime = this._nextPrime(array, prime);
    }
    return array;
  }

  _crossOff(array, prime) {
    // Start at prime * prime: smaller multiples were already crossed off
    for (let index = prime * prime; index < array.length; index += prime) {
      array[index] = false;
    }
  }

  _nextPrime(array, prime) {
    let next = prime + 1;
    while (next < array.length && !array[next]) next++;
    return next;
  }
}

module.exports = { PrimeGenerator };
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
        self.array = [0] * (upper_limit + 1)
        self.mode_occurrences = 0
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
        if self.array[val] > self.mode_occurrences:
            self.mode_occurrences = self.array[val]
            self.mode = val
```

## math ops (JavaScript)

```javascript
// Track max, min, mean and mode of numbers as they arrive.
// Values must be whole numbers from 0 to upperLimit (used for mode counting).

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

## power two (Python)

```python
class Solution(object):

    def is_power_of_two(self, n):
        if n is None:
            raise TypeError('n cannot be None')
        if n <= 0:
            return False
        return (n & (n - 1)) == 0
```

## power two (JavaScript)

```javascript
// A positive number is a power of two when it has exactly one 1 bit.

class Solution {
  isPowerOfTwo(n) {
    if (n == null) throw new TypeError('n cannot be null');
    if (n <= 0) return false;
    return (n & (n - 1)) === 0;
  }
}

module.exports = { Solution };
```

## sub two (JavaScript)

```javascript
// Subtract b from a using only bit operations (a - b = a + (-b)).
// Recursion: XOR gives the difference bits, and the borrow is carried left.

class Solution {
  subTwo(a, b) {
    if (a == null || b == null) throw new TypeError('a or b cannot be null');
    const result = a ^ b;
    const borrow = (~a & b) << 1;
    if (borrow !== 0) return this.subTwo(result, borrow);
    return result;
  }
}

module.exports = { Solution };
```

## sub two (Python)

```python
class Solution(object):

    def sub_two(self, a, b):
        if a is None or b is None:
            raise TypeError('a or b cannot be None')
        result = a ^ b;
        borrow = (~a & b) << 1
        if borrow != 0:
            return self.sub_two(result, borrow)
        return result;
```

## sum two (JavaScript)

```javascript
// Add two numbers using only bit operations: XOR gives the sum bits, AND gives the carries.

class Solution {
  sumTwo(a, b) {
    if (a == null || b == null) throw new TypeError('a or b cannot be null');
    const result = a ^ b;
    const carry = (a & b) << 1;
    if (carry !== 0) return this.sumTwo(result, carry);
    return result;
  }
}

module.exports = { Solution };
```

## sum two (Python)

```python
class Solution(object):

    def sum_two(self, a, b):
        if a is None or b is None:
            raise TypeError('a or b cannot be None')
        result = a ^ b;
        carry = (a&b) << 1
        if carry != 0:
            return self.sum_two(result, carry)
        return result;
```
