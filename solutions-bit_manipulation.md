# Bit Manipulation

## bit (Python)

```python
def validate_index(func):
    def validate_index_wrapper(self, *args, **kwargs):
        for arg in args:
            if arg < 0:
                raise IndexError('Invalid index')
        return func(self, *args, **kwargs)
    return validate_index_wrapper

class Bit(object):

    def __init__(self, number):
        if number is None:
            raise TypeError('number cannot be None')
        self.number = number

    @validate_index
    def get_bit(self, index):
        mask = 1 << index
        return self.number & mask != 0

    @validate_index
    def set_bit(self, index):
        mask = 1 << index
        self.number |= mask
        return self.number

    @validate_index
    def clear_bit(self, index):
        mask = ~(1 << index)
        self.number &= mask
        return self.number

    @validate_index
    def clear_bits_msb_to_index(self, index):
        mask = (1 << index) - 1
        self.number &= mask
        return self.number

    @validate_index
    def clear_bits_index_to_lsb(self, index):
        mask = ~((1 << index + 1) - 1)
        self.number &= mask
        return self.number

    @validate_index
    def update_bit(self, index, value):
        if value is None or value not in (0, 1):
            raise Exception('Invalid value')
        if self.get_bit(index) == value:
            return self.number
        if value:
            self.set_bit(index)
        else:
            self.clear_bit(index)
        return self.number
```

## bit (JavaScript)

```javascript
// Read, set, clear and update single bits of an integer.

function validateIndex(...args) {
  for (const arg of args) {
    if (arg < 0) throw new RangeError('Invalid index');
  }
}

class Bit {
  constructor(number) {
    if (number == null) throw new TypeError('number cannot be null');
    this.number = number;
  }

  getBit(index) {
    validateIndex(index);
    const mask = 1 << index;
    return (this.number & mask) !== 0;
  }

  setBit(index) {
    validateIndex(index);
    this.number |= 1 << index;
    return this.number;
  }

  clearBit(index) {
    validateIndex(index);
    this.number &= ~(1 << index);
    return this.number;
  }

  clearBitsMsbToIndex(index) {
    validateIndex(index);
    this.number &= (1 << index) - 1;
    return this.number;
  }

  clearBitsIndexToLsb(index) {
    validateIndex(index);
    this.number &= ~((1 << (index + 1)) - 1);
    return this.number;
  }

  updateBit(index, value) {
    validateIndex(index);
    if (value !== 0 && value !== 1) throw new Error('Invalid value');
    if ((this.getBit(index) ? 1 : 0) === value) return this.number;
    if (value) this.setBit(index);
    else this.clearBit(index);
    return this.number;
  }
}

module.exports = { Bit };
```

## bits to flip (Python)

```python
class Bits(object):

    def bits_to_flip(self, a, b):
        if a is None or b is None:
            raise TypeError('a or b cannot be None')
        count = 0
        c = a ^ b
        while c:
            count += c & 1
            c >>= 1
        return count
```

## bits to flip (JavaScript)

```javascript
// Count how many bits must change to turn a into b.

class Bits {
  bitsToFlip(a, b) {
    if (a == null || b == null) throw new TypeError('a or b cannot be null');
    let count = 0;
    let c = a ^ b;
    while (c !== 0) {
      count += c & 1;
      c >>>= 1;
    }
    return count;
  }
}

module.exports = { Bits };
```

## draw line (Python)

```python
class BitsScreen(object):

    def draw_line(self, screen, width, x1, x2):
        if None in (screen, width, x1, x2):
            raise TypeError('Invalid argument: None')
        if not screen or not width:
            raise ValueError('Invalid arg: Empty screen or width')
        MAX_BIT_VALUE = len(screen) * 8
        if x1 < 0 or x2 < 0 or x1 >= MAX_BIT_VALUE or x2 >= MAX_BIT_VALUE:
            raise ValueError('Invalid arg: x1 or x2 out of bounds')
        start_bit = x1 % 8
        end_bit = x2 % 8
        first_full_byte = x1 // 8
        if start_bit != 0:
            first_full_byte += 1
        last_full_byte = x2 // 8
        if end_bit != (8 - 1):
            last_full_byte -= 1
        for byte in range(first_full_byte, last_full_byte + 1):
            screen[byte] = int('11111111', base=2)
        start_byte = x1 // 8
        end_byte = x2 // 8
        if start_byte == end_byte:
            left_mask = (1 << (8 - start_bit)) - 1
            right_mask = ~((1 << (8 - end_bit - 1)) - 1)
            mask = left_mask & right_mask
            screen[start_byte] |= mask
        else:
            start_mask = (1 << (8 - start_bit)) - 1
            end_mask = 1 << (8 - end_bit - 1)
            screen[start_byte] |= start_mask
            screen[end_byte] |= end_mask
```

## draw line (JavaScript)

```javascript
// Draw a horizontal line on a monochrome screen stored as bytes (8 pixels per byte).

class BitsScreen {
  drawLine(screen, width, x1, x2) {
    if (screen == null || width == null || x1 == null || x2 == null) {
      throw new TypeError('Invalid argument: null');
    }
    if (screen.length === 0 || !width) {
      throw new RangeError('Invalid arg: empty screen or width');
    }
    const maxBitValue = screen.length * 8;
    if (x1 < 0 || x2 < 0 || x1 >= maxBitValue || x2 >= maxBitValue) {
      throw new RangeError('Invalid arg: x1 or x2 out of bounds');
    }

    const startBit = x1 % 8;
    const endBit = x2 % 8;
    let firstFullByte = Math.floor(x1 / 8);
    if (startBit !== 0) firstFullByte += 1;
    let lastFullByte = Math.floor(x2 / 8);
    if (endBit !== 8 - 1) lastFullByte -= 1;

    // Bytes completely inside the line are all ones
    for (let byte = firstFullByte; byte <= lastFullByte; byte++) {
      screen[byte] = 0xff;
    }

    const startByte = Math.floor(x1 / 8);
    const endByte = Math.floor(x2 / 8);
    if (startByte === endByte) {
      const leftMask = (1 << (8 - startBit)) - 1;
      const rightMask = ~((1 << (8 - endBit - 1)) - 1);
      screen[startByte] |= leftMask & rightMask;
    } else {
      const startMask = (1 << (8 - startBit)) - 1;
      const endMask = 1 << (8 - endBit - 1);
      screen[startByte] |= startMask;
      screen[endByte] |= endMask;
    }
  }
}

module.exports = { BitsScreen };
```

## flip bit (Python)

```python
class Bits(object):

    MAX_BITS = 32
    
    def _build_seen_list(self, num):
        seen = []
        looking_for = 0
        count = 0
        for _ in range(self.MAX_BITS):
            if num & 1 != looking_for:
                seen.append(count)
                looking_for = not looking_for
                count = 0
            count += 1
            num >>= 1
        seen.append(count)
        return seen
    
    def flip_bit(self, num):
        if num is None:
            raise TypeError('num cannot be None')
        if num == -1:
            return self.MAX_BITS
        if num == 0:
            return 1
        seen = self._build_seen_list(num)
        max_result = 0
        looking_for = 0
        for index, count in enumerate(seen):
            result = 0
            # Only look for zeroes
            if looking_for == 1:
                looking_for = not looking_for
                continue
            # First iteration, take trailing zeroes
            # or trailing ones into account
            if index == 0:
                if count != 0:
                    # Trailing zeroes
                    try:
                        result = seen[index + 1] + 1
                    except IndexError:
                        result = 1
            # Last iteration
            elif index == len(seen) - 1:
                result = 1 + seen[index - 1]
            else:
                # One zero
                if count == 1:
                    result = seen[index + 1] + seen[index - 1] + 1
                # Multiple zeroes
                else:
                    result = max(seen[index + 1], seen[index - 1]) + 1
            if result > max_result:
                max_result = result
            looking_for = not looking_for
        return max_result
```

## flip bit (JavaScript)

```javascript
// Longest sequence of 1s that can be made by flipping one 0 bit (32-bit integer).

class Bits {
  static MAX_BITS = 32;

  // Lengths of alternating runs of 0s and 1s, starting from the lowest bit
  _buildSeenList(num) {
    const seen = [];
    let lookingFor = 0;
    let count = 0;
    for (let i = 0; i < Bits.MAX_BITS; i++) {
      if ((num & 1) !== lookingFor) {
        seen.push(count);
        lookingFor = 1 - lookingFor;
        count = 0;
      }
      count += 1;
      num >>>= 1;
    }
    seen.push(count);
    return seen;
  }

  flipBit(num) {
    if (num == null) throw new TypeError('num cannot be null');
    if (num === -1) return Bits.MAX_BITS;
    if (num === 0) return 1;

    const seen = this._buildSeenList(num);
    let maxResult = 0;
    let lookingFor = 0;
    seen.forEach((count, index) => {
      let result = 0;
      // Only look at runs of zeroes
      if (lookingFor === 1) {
        lookingFor = 1 - lookingFor;
        return;
      }
      if (index === 0) {
        // First run: trailing zeroes or ones
        if (count !== 0) {
          result = index + 1 < seen.length ? seen[index + 1] + 1 : 1;
        }
      } else if (index === seen.length - 1) {
        result = 1 + seen[index - 1];
      } else if (count === 1) {
        result = seen[index + 1] + seen[index - 1] + 1;
      } else {
        result = Math.max(seen[index + 1], seen[index - 1]) + 1;
      }
      if (result > maxResult) maxResult = result;
      lookingFor = 1 - lookingFor;
    });
    return maxResult;
  }
}

module.exports = { Bits };
```

## get next (Python)

```python
class Bits(object):

    def get_next_largest(self, num):
        if num is None:
            raise TypeError('num cannot be None')
        if num <= 0:
            raise ValueError('num cannot be 0 or negative')
        num_ones = 0
        num_zeroes = 0
        num_copy = num
        # We'll look for index, which is the right-most non-trailing zero
        # Count number of zeroes to the right of index
        while num_copy != 0 and num_copy & 1 == 0:
            num_zeroes += 1
            num_copy >>= 1
        # Count number of ones to the right of index
        while num_copy != 0 and num_copy & 1 == 1:
            num_ones += 1
            num_copy >>= 1
        # Determine index and set the bit
        index = num_zeroes + num_ones
        num |= 1 << index
        # Clear all bits to the right of index
        num &= ~((1 << index) - 1)
        # Set bits starting from 0
        num |= ((1 << num_ones - 1) - 1)
        return num

    def get_next_smallest(self, num):
        if num is None:
            raise TypeError('num cannot be None')
        if num <= 0:
            raise ValueError('num cannot be 0 or negative')
        num_ones = 0
        num_zeroes = 0
        num_copy = num
        # We'll look for index, which is the right-most non-trailing one
        # Count number of zeroes to the right of index
        while num_copy != 0 and num_copy & 1 == 1:
            num_ones += 1
            num_copy >>= 1
        # Count number of zeroes to the right of index
        while num_copy != 0 and num_copy & 1 == 0:
            num_zeroes += 1
            num_copy >>= 1
        # Determine index and clear the bit
        index = num_zeroes + num_ones
        num &= ~(1 << index)
        # Clear all bits to the right of index
        num &= ~((1 << index) - 1)
        # Set bits starting from 0
        num |= (1 << num_ones + 1) - 1
        return num
```

## get next (JavaScript)

```javascript
// Next larger and next smaller numbers that have the same count of 1 bits.

class Bits {
  getNextLargest(num) {
    if (num == null) throw new TypeError('num cannot be null');
    if (num <= 0) throw new RangeError('num cannot be 0 or negative');
    let numOnes = 0;
    let numZeroes = 0;
    let numCopy = num;
    // Count zeroes to the right of the right-most non-trailing zero
    while (numCopy !== 0 && (numCopy & 1) === 0) {
      numZeroes += 1;
      numCopy >>>= 1;
    }
    // Count ones in the run that follows
    while (numCopy !== 0 && (numCopy & 1) === 1) {
      numOnes += 1;
      numCopy >>>= 1;
    }
    const index = numZeroes + numOnes;
    num |= 1 << index;
    num &= ~((1 << index) - 1);
    num |= (1 << (numOnes - 1)) - 1;
    return num;
  }

  getNextSmallest(num) {
    if (num == null) throw new TypeError('num cannot be null');
    if (num <= 0) throw new RangeError('num cannot be 0 or negative');
    let numOnes = 0;
    let numZeroes = 0;
    let numCopy = num;
    // Count ones to the right of the right-most non-trailing one
    while (numCopy !== 0 && (numCopy & 1) === 1) {
      numOnes += 1;
      numCopy >>>= 1;
    }
    // Count zeroes in the run that follows
    while (numCopy !== 0 && (numCopy & 1) === 0) {
      numZeroes += 1;
      numCopy >>>= 1;
    }
    const index = numZeroes + numOnes;
    num &= ~(1 << index);
    num &= ~((1 << index) - 1);
    num |= (1 << (numOnes + 1)) - 1;
    return num;
  }
}

module.exports = { Bits };
```

## insert m into n (Python)

```python
class Bits(object):

    def insert_m_into_n(self, m, n, i, j):
        if None in (m, n, i, j):
            raise TypeError('Argument cannot be None')
        if i < 0 or j < 0:
            raise ValueError('Index cannot be negative')
        left_mask = -1 << (j + 1)
        right_mask = (1 << i) - 1
        n_mask = left_mask | right_mask
        # Clear bits from j to i, inclusive
        n_cleared = n & n_mask
        # Shift m into place before inserting it into n
        m_mask = m << i
        return n_cleared | m_mask
```

## insert m into n (JavaScript)

```javascript
// Insert the bits of m into n, starting at bit position i and ending at bit j.

class Bits {
  insertMIntoN(m, n, i, j) {
    if (m == null || n == null || i == null || j == null) {
      throw new TypeError('Argument cannot be null');
    }
    if (i < 0 || j < 0) throw new RangeError('Index cannot be negative');
    const leftMask = -1 << (j + 1);
    const rightMask = (1 << i) - 1;
    const nMask = leftMask | rightMask;
    // Clear bits i..j in n, then put m in those positions
    const nCleared = n & nMask;
    const mMask = m << i;
    return nCleared | mMask;
  }
}

module.exports = { Bits };
```

## pairwise swap (Python)

```python
class Bits(object):

    def pairwise_swap(self, num):
        if num is None:
            raise TypeError('num cannot be None')
        if num == 0 or num == 1:
            return num
        odd = (num & int('1010101010101010', base=2)) >> 1
        even = (num & int('0101010101010101', base=2)) << 1
        return odd | even
```

## pairwise swap (JavaScript)

```javascript
// Swap each pair of adjacent bits: bit 0 with bit 1, bit 2 with bit 3, and so on.

class Bits {
  pairwiseSwap(num) {
    if (num == null) throw new TypeError('num cannot be null');
    if (num === 0 || num === 1) return num;
    const odd = (num & parseInt('1010101010101010', 2)) >>> 1;
    const even = (num & parseInt('0101010101010101', 2)) << 1;
    return odd | even;
  }
}

module.exports = { Bits };
```

## print binary (Python)

```python
from __future__ import division


class Bits(object):

    MAX_BITS = 32

    def print_binary(self, num):
        if num is None or num >= 1 or num <= 0:
            return 'ERROR'
        result = ['0', '.']
        fraction = 0.5
        while num:
            if num >= fraction:
                result.append('1')
                num -= fraction
            else:
                result.append('0')
            if len(result) > self.MAX_BITS:
                return 'ERROR'
            fraction /= 2
        return ''.join(result)
```

## print binary (JavaScript)

```javascript
// Binary representation of a fraction between 0 and 1, or 'ERROR' if it needs more than 32 bits.

class Bits {
  static MAX_BITS = 32;

  printBinary(num) {
    if (num == null || num >= 1 || num <= 0) return 'ERROR';
    const result = ['0', '.'];
    let fraction = 0.5;
    while (num !== 0) {
      if (num >= fraction) {
        result.push('1');
        num -= fraction;
      } else {
        result.push('0');
      }
      if (result.length > Bits.MAX_BITS) return 'ERROR';
      fraction /= 2;
    }
    return result.join('');
  }
}

module.exports = { Bits };
```
