# Sorting Searching

## anagrams (Python)

```python
from collections import OrderedDict


class Anagram(object):

    def group_anagrams(self, items):
        if items is None:
            raise TypeError('items cannot be None')
        if not items:
            return items
        anagram_map = OrderedDict()
        for item in items:
            # Use a tuple, which is hashable and
            # serves as the key in anagram_map
            sorted_chars = tuple(sorted(item))
            if sorted_chars in anagram_map:
                anagram_map[sorted_chars].append(item)
            else:
                anagram_map[sorted_chars] = [item]
        result = []
        for value in anagram_map.values():
            result.extend(value)
        return result
```

## anagrams (JavaScript)

```javascript
// Group anagrams together, keeping the order in which each group first appears.

class Anagram {
  groupAnagrams(items) {
    if (items == null) throw new TypeError('items cannot be null');
    if (items.length === 0) return items;

    // Map keeps insertion order, like OrderedDict in Python
    const anagramMap = new Map();
    for (const item of items) {
      const key = [...item].sort().join('');
      if (anagramMap.has(key)) {
        anagramMap.get(key).push(item);
      } else {
        anagramMap.set(key, [item]);
      }
    }
    const result = [];
    for (const group of anagramMap.values()) result.push(...group);
    return result;
  }
}

module.exports = { Anagram };
```

## insertion sort (Python)

```python
class InsertionSort(object):

    def sort(self, data):
        if data is None:
            raise TypeError('data cannot be None')
        if len(data) < 2:
            return data
        for r in range(1, len(data)):
            for l in range(r):
                if data[r] < data[l]:
                    temp = data[r]
                    data[l+1:r+1] = data[l:r]
                    data[l] = temp
        return data
```

## insertion sort (JavaScript)

```javascript
// Insertion sort. Sorts the array in place and returns it.

class InsertionSort {
  sort(data) {
    if (data == null) throw new TypeError('data cannot be null');
    if (data.length < 2) return data;

    for (let r = 1; r < data.length; r++) {
      const value = data[r];
      // Find where value belongs among the sorted items before it
      let l = r;
      while (l > 0 && value < data[l - 1]) {
        data[l] = data[l - 1];
        l--;
      }
      data[l] = value;
    }
    return data;
  }
}

module.exports = { InsertionSort };
```

## merge into (Python)

```python
class Array(object):

    def merge_into(self, source, dest, source_end_index, dest_end_index):
        if source is None or dest is None:
            raise TypeError('source or dest cannot be None')
        if source_end_index < 0 or dest_end_index < 0:
            raise ValueError('end indices must be >= 0')
        if not source:
            return dest
        if not dest:
            return source
        source_index = source_end_index - 1
        dest_index = dest_end_index - 1
        insert_index = source_end_index + dest_end_index - 1
        while dest_index >= 0:
            if source[source_index] > dest[dest_index]:
                source[insert_index] = source[source_index]
                source_index -= 1
            else:
                source[insert_index] = dest[dest_index]
                dest_index -= 1
            insert_index -= 1
        return source
```

## merge into (JavaScript)

```javascript
// Merge dest into source, from the back. source has room for both lists.
// source_end_index is the number of real items in source, and dest_end_index
// is the number of items in dest.

class ArrayOps {
  mergeInto(source, dest, sourceEndIndex, destEndIndex) {
    if (source == null || dest == null) throw new TypeError('source or dest cannot be null');
    if (sourceEndIndex < 0 || destEndIndex < 0) throw new RangeError('end indices must be >= 0');
    if (source.length === 0) return dest;
    if (dest.length === 0) return source;

    let sourceIndex = sourceEndIndex - 1;
    let destIndex = destEndIndex - 1;
    let insertIndex = sourceEndIndex + destEndIndex - 1;
    while (destIndex >= 0) {
      if (sourceIndex >= 0 && source[sourceIndex] > dest[destIndex]) {
        source[insertIndex] = source[sourceIndex];
        sourceIndex--;
      } else {
        source[insertIndex] = dest[destIndex];
        destIndex--;
      }
      insertIndex--;
    }
    return source;
  }
}

module.exports = { ArrayOps };
```

## merge sort (Python)

```python
from __future__ import division


class MergeSort(object):

    def sort(self, data):
        if data is None:
            raise TypeError('data cannot be None')
        return self._sort(data)

    def _sort(self, data):
        if len(data) < 2:
            return data
        mid = len(data) // 2
        left = data[:mid]
        right = data[mid:]
        left = self._sort(left)
        right = self._sort(right)
        return self._merge(left, right)

    def _merge(self, left, right):
        l = 0
        r = 0
        result = []
        while l < len(left) and r < len(right):
            if left[l] < right[r]:
                result.append(left[l])
                l += 1
            else:
                result.append(right[r])
                r += 1
        # Copy remaining elements
        while l < len(left):
            result.append(left[l])
            l += 1
        while r < len(right):
            result.append(right[r])
            r += 1
        return result
```

## merge sort (JavaScript)

```javascript
// Merge sort. Returns a new sorted array.

class MergeSort {
  sort(data) {
    if (data == null) throw new TypeError('data cannot be null');
    return this._sort(data);
  }

  _sort(data) {
    if (data.length < 2) return data;
    const mid = Math.floor(data.length / 2);
    const left = this._sort(data.slice(0, mid));
    const right = this._sort(data.slice(mid));
    return this._merge(left, right);
  }

  _merge(left, right) {
    let l = 0;
    let r = 0;
    const result = [];
    while (l < left.length && r < right.length) {
      if (left[l] < right[r]) {
        result.push(left[l]);
        l++;
      } else {
        result.push(right[r]);
        r++;
      }
    }
    while (l < left.length) result.push(left[l++]);
    while (r < right.length) result.push(right[r++]);
    return result;
  }
}

module.exports = { MergeSort };
```

## new int (Python)

```python
from bitstring import BitArray  # Run pip install bitstring


class Bits(object):

    def new_int(self, array, max_size):
        if not array:
            raise TypeError('array cannot be None or empty')
        bit_vector = BitArray(max_size)
        for item in array:
            bit_vector[item] = True
        for index, item in enumerate(bit_vector):
            if not item:
                return index
        return None
```

## new int (JavaScript)

```javascript
// Find the smallest integer in 0..maxSize-1 that is not in the array.
// Uses one bit per possible value, like BitArray in the Python version.

class Bits {
  newInt(array, maxSize) {
    if (array == null || array.length === 0) {
      throw new TypeError('array cannot be null or empty');
    }
    const bitVector = new Uint8Array(maxSize);
    for (const item of array) {
      bitVector[item] = 1;
    }
    for (let index = 0; index < maxSize; index++) {
      if (!bitVector[index]) return index;
    }
    return null;
  }
}

module.exports = { Bits };
```

## quick sort (Python)

```python
from __future__ import division


class QuickSort(object):

    def sort(self, data):
        if data is None:
            raise TypeError('data cannot be None')
        return self._sort(data)

    def _sort(self, data):
        if len(data) < 2:
            return data
        equal = []
        left = []
        right = []
        pivot_index = len(data) // 2
        pivot_value = data[pivot_index]
        # Build the left and right partitions
        for item in data:
            if item == pivot_value:
                equal.append(item)
            elif item < pivot_value:
                left.append(item)
            else:
                right.append(item)
        # Recursively apply quick_sort
        left_ = self._sort(left)
        right_ = self._sort(right)
        return left_ + equal + right_
```

## quick sort (JavaScript)

```javascript
// Quick sort. Returns a new sorted array, using the middle item as the pivot.

class QuickSort {
  sort(data) {
    if (data == null) throw new TypeError('data cannot be null');
    return this._sort(data);
  }

  _sort(data) {
    if (data.length < 2) return data;
    const equal = [];
    const left = [];
    const right = [];
    const pivotValue = data[Math.floor(data.length / 2)];

    // Split into smaller, equal and larger items
    for (const item of data) {
      if (item === pivotValue) equal.push(item);
      else if (item < pivotValue) left.push(item);
      else right.push(item);
    }
    return [...this._sort(left), ...equal, ...this._sort(right)];
  }
}

module.exports = { QuickSort };
```

## radix sort (Python)

```python
class RadixSort(object):

    def sort(self, array, base=10):
        if array is None:
            raise TypeError('array cannot be None')
        if not array:
            return []
        max_element = max(array)
        max_digits = len(str(abs(max_element)))
        curr_array = array
        for digit in range(max_digits):
            buckets = [[] for _ in range(base)]
            for item in curr_array:
                buckets[(item//(base**digit))%base].append(item)
            curr_array = []
            for bucket in buckets:
                curr_array.extend(bucket)
        return curr_array
```

## radix sort (JavaScript)

```javascript
// Radix sort for non-negative integers. Sorts by each digit, least significant first.

class RadixSort {
  sort(array, base = 10) {
    if (array == null) throw new TypeError('array cannot be null');
    if (array.length === 0) return [];

    const maxElement = Math.max(...array);
    const maxDigits = String(Math.abs(maxElement)).length;
    let currArray = array;
    for (let digit = 0; digit < maxDigits; digit++) {
      const buckets = Array.from({ length: base }, () => []);
      const divisor = base ** digit;
      for (const item of currArray) {
        buckets[Math.floor(item / divisor) % base].push(item);
      }
      currArray = [];
      for (const bucket of buckets) currArray.push(...bucket);
    }
    return currArray;
  }
}

module.exports = { RadixSort };
```

## rotated array search (Python)

```python
class Array(object):

    def search_sorted_array(self, array, val):
        if array is None or val is None:
            raise TypeError('array or val cannot be None')
        if not array:
            return None
        return self._search_sorted_array(array, val, start=0, end=len(array) - 1)

    def _search_sorted_array(self, array, val, start, end):
        if end < start:
            return None
        mid = (start + end) // 2
        if array[mid] == val:
            return mid
        # Left side is sorted
        if array[start] < array[mid]:
            if array[start] <= val < array[mid]:
                return self._search_sorted_array(array, val, start, mid - 1)
            else:
                return self._search_sorted_array(array, val, mid + 1, end)
        # Right side is sorted
        elif array[start] > array[mid]:
            if array[mid] < val <= array[end]:
                return self._search_sorted_array(array, val, mid + 1, end)
            else:
                return self._search_sorted_array(array, val, start, mid - 1)
        # Duplicates
        else:
            if array[mid] != array[end]:
                return self._search_sorted_array(array, val, mid + 1, end)
            else:
                result = self._search_sorted_array(array, val, start, mid - 1)
                if result != None:
                    return result
                else:
                    return self._search_sorted_array(array, val, mid + 1, end)
```

## rotated array search (JavaScript)

```javascript
// Binary search in a sorted array that has been rotated, possibly with duplicates.

class ArrayOps {
  searchSortedArray(array, val) {
    if (array == null || val == null) throw new TypeError('array or val cannot be null');
    if (array.length === 0) return null;
    return this._searchSortedArray(array, val, 0, array.length - 1);
  }

  _searchSortedArray(array, val, start, end) {
    if (end < start) return null;
    const mid = Math.floor((start + end) / 2);
    if (array[mid] === val) return mid;

    // Left side is sorted
    if (array[start] < array[mid]) {
      if (array[start] <= val && val < array[mid]) {
        return this._searchSortedArray(array, val, start, mid - 1);
      }
      return this._searchSortedArray(array, val, mid + 1, end);
    }

    // Right side is sorted
    if (array[start] > array[mid]) {
      if (array[mid] < val && val <= array[end]) {
        return this._searchSortedArray(array, val, mid + 1, end);
      }
      return this._searchSortedArray(array, val, start, mid - 1);
    }

    // Duplicates: cannot tell which side is sorted, so try both
    if (array[mid] !== array[end]) {
      return this._searchSortedArray(array, val, mid + 1, end);
    }
    const result = this._searchSortedArray(array, val, start, mid - 1);
    if (result !== null) return result;
    return this._searchSortedArray(array, val, mid + 1, end);
  }
}

module.exports = { ArrayOps };
```

## search sorted matrix (Python)

```python
class SortedMatrix(object):

    def find_val(self, matrix, val):
        if matrix is None or val is None:
            raise TypeError('matrix and val cannot be None')
        row = 0
        col = len(matrix[0]) - 1
        while row < len(matrix) and col >= 0:
            if matrix[row][col] == val:
                return (row, col)
            elif matrix[row][col] > val:
                col -= 1
            else:
                row += 1
        return None
```

## search sorted matrix (JavaScript)

```javascript
// Search a matrix whose rows and columns are both sorted in increasing order.

class SortedMatrix {
  findVal(matrix, val) {
    if (matrix == null || val == null) throw new TypeError('matrix and val cannot be null');
    // Start at the top-right corner and move left or down
    let row = 0;
    let col = matrix[0].length - 1;
    while (row < matrix.length && col >= 0) {
      if (matrix[row][col] === val) return [row, col];
      if (matrix[row][col] > val) col--;
      else row++;
    }
    return null;
  }
}

module.exports = { SortedMatrix };
```

## selection sort (Python)

```python
class SelectionSort(object):

    def sort(self, data):
        if data is None:
            raise TypeError('data cannot be None')
        if len(data) < 2:
            return data
        for i in range(len(data) - 1):
            min_index = i
            for j in range(i + 1, len(data)):
                if data[j] < data[min_index]:
                    min_index = j
            if data[min_index] < data[i]:
                data[i], data[min_index] = data[min_index], data[i]
        return data

    def sort_iterative_alt(self, data):
        if data is None:
            raise TypeError('data cannot be None')
        if len(data) < 2:
            return data
        for i in range(len(data) - 1):
            self._swap(data, i, self._find_min_index(data, i))
        return data

    def sort_recursive(self, data):
        if data is None:
            raise TypeError('data cannot be None')
        if len(data) < 2:
            return data
        return self._sort_recursive(data, start=0)

    def _sort_recursive(self, data, start):
        if data is None:
            return
        if start < len(data) - 1:
            swap(data, start, self._find_min_index(data, start))
            self._sort_recursive(data, start + 1)
        return data

    def _find_min_index(self, data, start):
        min_index = start
        for i in range(start + 1, len(data)):
            if data[i] < data[min_index]:
                min_index = i
        return min_index

    def _swap(self, data, i, j):
        if i != j:
            data[i], data[j] = data[j], data[i]
        return data
```

## selection sort (JavaScript)

```javascript
// Selection sort. Three versions, all sorting the array in place and returning it.

class SelectionSort {
  sort(data) {
    if (data == null) throw new TypeError('data cannot be null');
    if (data.length < 2) return data;
    for (let i = 0; i < data.length - 1; i++) {
      let minIndex = i;
      for (let j = i + 1; j < data.length; j++) {
        if (data[j] < data[minIndex]) minIndex = j;
      }
      if (data[minIndex] < data[i]) {
        [data[i], data[minIndex]] = [data[minIndex], data[i]];
      }
    }
    return data;
  }

  sortIterativeAlt(data) {
    if (data == null) throw new TypeError('data cannot be null');
    if (data.length < 2) return data;
    for (let i = 0; i < data.length - 1; i++) {
      this._swap(data, i, this._findMinIndex(data, i));
    }
    return data;
  }

  sortRecursive(data) {
    if (data == null) throw new TypeError('data cannot be null');
    if (data.length < 2) return data;
    return this._sortRecursive(data, 0);
  }

  _sortRecursive(data, start) {
    if (start < data.length - 1) {
      this._swap(data, start, this._findMinIndex(data, start));
      this._sortRecursive(data, start + 1);
    }
    return data;
  }

  _findMinIndex(data, start) {
    let minIndex = start;
    for (let i = start + 1; i < data.length; i++) {
      if (data[i] < data[minIndex]) minIndex = i;
    }
    return minIndex;
  }

  _swap(data, i, j) {
    if (i !== j) [data[i], data[j]] = [data[j], data[i]];
    return data;
  }
}

module.exports = { SelectionSort };
```
