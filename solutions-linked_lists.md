# Linked Lists

## add reverse (Python)

```python
class MyLinkedList(LinkedList):

    def _add_reverse(self, first_node, second_node, carry):
        # Base case
        if first_node is None and second_node is None and not carry:
            return None

        # Recursive case
        value = carry
        value += first_node.data if first_node is not None else 0
        value += second_node.data if second_node is not None else 0
        carry = 1 if value >= 10 else 0
        value %= 10
        node = Node(value)
        node.next = self._add_reverse(
            first_node.next if first_node is not None else None,
            second_node.next if first_node is not None else None,
            carry)
        return node

    def add_reverse(self, first_list, second_list):
        # See constraints
        if first_list is None or second_list is None:
            return None
        head = self._add_reverse(first_list.head, second_list.head, 0)
        return MyLinkedList(head)
```

## add reverse (JavaScript)

```javascript
// Add two numbers stored as linked lists with the least significant digit first.
const { Node, LinkedList } = require('../linked_list/linked_list.js');

class MyLinkedList extends LinkedList {
  _addReverse(firstNode, secondNode, carry) {
    // Base case: nothing left to add
    if (firstNode == null && secondNode == null && !carry) return null;

    // Recursive case
    let value = carry;
    value += firstNode != null ? firstNode.data : 0;
    value += secondNode != null ? secondNode.data : 0;
    const newCarry = value >= 10 ? 1 : 0;
    value %= 10;

    const node = new Node(value);
    node.next = this._addReverse(
      firstNode != null ? firstNode.next : null,
      secondNode != null ? secondNode.next : null,
      newCarry,
    );
    return node;
  }

  addReverse(firstList, secondList) {
    if (firstList == null || secondList == null) return null;
    const head = this._addReverse(firstList.head, secondList.head, 0);
    return new MyLinkedList(head);
  }
}

module.exports = { MyLinkedList };
```

## delete mid (Python)

```python
class MyLinkedList(LinkedList):

    def delete_node(self, node):
        if node is None:
            return
        if node.next is None:
            node.data = None
        else:
            node.data = node.next.data
            node.next = node.next.next
```

## delete mid (JavaScript)

```javascript
// Delete a node from the middle of a list when only that node is given.
const { LinkedList } = require('../linked_list/linked_list.js');

class MyLinkedList extends LinkedList {
  deleteNode(node) {
    if (node == null) return;
    if (node.next == null) {
      node.data = null;
    } else {
      node.data = node.next.data;
      node.next = node.next.next;
    }
  }
}

module.exports = { MyLinkedList };
```

## find loop start (Python)

```python
class MyLinkedList(LinkedList):

    def find_loop_start(self):
        if self.head is None or self.head.next is None:
            return None
        slow = self.head
        fast = self.head
        while fast.next is not None:
            slow = slow.next
            fast = fast.next.next
            if fast is None:
                return None
            if slow == fast:
                break
        slow = self.head
        while slow != fast:
            slow = slow.next
            fast = fast.next
            if fast is None:
                return None
        return slow
```

## find loop start (JavaScript)

```javascript
// Find where a cycle starts in a linked list, or return null if there is none.
const { LinkedList } = require('../linked_list/linked_list.js');

class MyLinkedList extends LinkedList {
  findLoopStart() {
    if (this.head == null || this.head.next == null) return null;

    // Floyd's algorithm: slow moves 1 step, fast moves 2 steps
    let slow = this.head;
    let fast = this.head;
    while (fast.next != null) {
      slow = slow.next;
      fast = fast.next.next;
      if (fast == null) return null;
      if (slow === fast) break;
    }

    // Move slow back to the head. Walking both at speed 1 meets at the loop start.
    slow = this.head;
    while (slow !== fast) {
      slow = slow.next;
      fast = fast.next;
      if (fast == null) return null;
    }
    return slow;
  }
}

module.exports = { MyLinkedList };
```

## kth to last elem (Python)

```python
class MyLinkedList(LinkedList):

    def kth_to_last_elem(self, k):
        if self.head is None:
            return None
        fast = self.head
        slow = self.head

        # Give fast a headstart, incrementing it
        # once for k = 1, twice for k = 2, etc
        for _ in range(k):
            fast = fast.next
            # If k >= num elements, return None
            if fast is None:
                return None

        # Increment both pointers until fast reaches the end
        while fast.next is not None:
            fast = fast.next
            slow = slow.next
        return slow.data
```

## kth to last elem (JavaScript)

```javascript
// Return the k-th element counting from the end (k = 0 is the last element).
const { LinkedList } = require('../linked_list/linked_list.js');

class MyLinkedList extends LinkedList {
  kthToLastElem(k) {
    if (this.head == null) return null;
    let fast = this.head;
    let slow = this.head;

    // Give fast a head start of k steps
    for (let i = 0; i < k; i++) {
      fast = fast.next;
      if (fast == null) return null; // k is too large
    }

    // Move both until fast reaches the last node
    while (fast.next != null) {
      fast = fast.next;
      slow = slow.next;
    }
    return slow.data;
  }
}

module.exports = { MyLinkedList };
```

## linked list (Python)

```python
class Node(object):

    def __init__(self, data, next=None):
        self.next = next
        self.data = data

    def __str__(self):
        return self.data


class LinkedList(object):

    def __init__(self, head=None):
        self.head = head

    def __len__(self):
        curr = self.head
        counter = 0
        while curr is not None:
            counter += 1
            curr = curr.next
        return counter

    def insert_to_front(self, data):
        if data is None:
            return None
        node = Node(data, self.head)
        self.head = node
        return node

    def append(self, data):
        if data is None:
            return None
        node = Node(data)
        if self.head is None:
            self.head = node
            return node
        curr_node = self.head
        while curr_node.next is not None:
            curr_node = curr_node.next
        curr_node.next = node
        return node

    def find(self, data):
        if data is None:
            return None
        curr_node = self.head
        while curr_node is not None:
            if curr_node.data == data:
                return curr_node
            curr_node = curr_node.next
        return None

    def delete(self, data):
        if data is None:
            return
        if self.head is None:
            return
        if self.head.data == data:
            self.head = self.head.next
            return
        prev_node = self.head
        curr_node = self.head.next
        while curr_node is not None:
            if curr_node.data == data:
                prev_node.next = curr_node.next
                return
            prev_node = curr_node
            curr_node = curr_node.next

    def delete_alt(self, data):
        if data is None:
            return
        if self.head is None:
            return
        curr_node = self.head
        if curr_node.data == data:
            self.head = curr_node.next
            return
        while curr_node.next is not None:
            if curr_node.next.data == data:
                curr_node.next = curr_node.next.next
                return
            curr_node = curr_node.next

    def print_list(self):
        curr_node = self.head
        while curr_node is not None:
            print(curr_node.data)
            curr_node = curr_node.next

    def get_all_data(self):
        data = []
        curr_node = self.head
        while curr_node is not None:
            data.append(curr_node.data)
            curr_node = curr_node.next
        return data
```

## palindrome (Python)

```python
from __future__ import division


class MyLinkedList(LinkedList):

    def is_palindrome(self):
        if self.head is None or self.head.next is None:
            return False
        curr = self.head
        reversed_list = MyLinkedList()
        length = 0

        # Reverse the linked list
        while curr is not None:
            reversed_list.insert_to_front(curr.data)
            length += 1
            curr = curr.next

        # Compare the reversed list with the original list
        # Only need to compare the first half
        iterations = length // 2
        curr = self.head
        curr_reversed = reversed_list.head
        for _ in range(iterations):
            if curr.data != curr_reversed.data:
                return False
            curr = curr.next
            curr_reversed = curr_reversed.next
        return True
```

## palindrome (JavaScript)

```javascript
// Check whether a linked list reads the same forwards and backwards.
const { LinkedList } = require('../linked_list/linked_list.js');

class MyLinkedList extends LinkedList {
  isPalindrome() {
    if (this.head == null || this.head.next == null) return false;

    // Build a reversed copy of the list
    let curr = this.head;
    const reversedList = new MyLinkedList();
    let length = 0;
    while (curr != null) {
      reversedList.insertToFront(curr.data);
      length++;
      curr = curr.next;
    }

    // Only the first half needs comparing
    const iterations = Math.floor(length / 2);
    curr = this.head;
    let currReversed = reversedList.head;
    for (let i = 0; i < iterations; i++) {
      if (curr.data !== currReversed.data) return false;
      curr = curr.next;
      currReversed = currReversed.next;
    }
    return true;
  }
}

module.exports = { MyLinkedList };
```

## partition (Python)

```python
class MyLinkedList(LinkedList):

    def partition(self, data):
        if self.head is None:
            return
        left = MyLinkedList(None)
        right = MyLinkedList(None)
        curr = self.head

        # Build the left and right lists
        while curr is not None:
            if curr.data < data:
                left.append(curr.data)
            elif curr.data == data:
                right.insert_to_front(curr.data)
            else:
                right.append(curr.data)
            curr = curr.next
        curr_left = left.head
        if curr_left is None:
            return right
        else:
            # Merge the two lists
            while curr_left.next is not None:
                curr_left = curr_left.next
            curr_left.next = right.head
            return left

run -i test_partition.py
```

## partition (JavaScript)

```javascript
// Partition a list around a value: smaller items first, then equal, then larger.
const { LinkedList } = require('../linked_list/linked_list.js');

class MyLinkedList extends LinkedList {
  partition(data) {
    if (this.head == null) return undefined;
    const left = new MyLinkedList(null);
    const right = new MyLinkedList(null);

    // Build the left and right lists
    let curr = this.head;
    while (curr != null) {
      if (curr.data < data) {
        left.append(curr.data);
      } else if (curr.data === data) {
        right.insertToFront(curr.data);
      } else {
        right.append(curr.data);
      }
      curr = curr.next;
    }

    // Join the two lists
    let currLeft = left.head;
    if (currLeft == null) return right;
    while (currLeft.next != null) currLeft = currLeft.next;
    currLeft.next = right.head;
    return left;
  }
}

module.exports = { MyLinkedList };
```

## remove duplicates (Python)

```python
class MyLinkedList(LinkedList):

    def remove_dupes(self):
        if self.head is None:
            return
        node = self.head
        seen_data = set()
        while node is not None:
            if node.data not in seen_data:
                seen_data.add(node.data)
                prev = node
                node = node.next
            else:
                prev.next = node.next
                node = node.next

    def remove_dupes_single_pointer(self):
        if self.head is None:
            return
        node = self.head
        seen_data = set({node.data})
        while node.next is not None:
            if node.next.data in seen_data:
                node.next = node.next.next
            else:
                seen_data.add(node.next.data)
                node = node.next

    def remove_dupes_in_place(self):
        curr = self.head
        while curr is not None:
            runner = curr
            while runner.next is not None:
                if runner.next.data == curr.data:
                    runner.next = runner.next.next
                else:
                    runner = runner.next
            curr = curr.next

run -i test_remove_duplicates.py
```

## remove duplicates (JavaScript)

```javascript
// Three ways to remove duplicate values from a linked list.
const { LinkedList } = require('../linked_list/linked_list.js');

class MyLinkedList extends LinkedList {
  // Uses a set of seen values. Single pass.
  removeDupes() {
    if (this.head == null) return;
    let node = this.head;
    let prev = null;
    const seen = new Set();
    while (node != null) {
      if (!seen.has(node.data)) {
        seen.add(node.data);
        prev = node;
        node = node.next;
      } else {
        prev.next = node.next;
        node = node.next;
      }
    }
  }

  // Same idea, but only one pointer is moved along the list.
  removeDupesSinglePointer() {
    if (this.head == null) return;
    let node = this.head;
    const seen = new Set([node.data]);
    while (node.next != null) {
      if (seen.has(node.next.data)) {
        node.next = node.next.next;
      } else {
        seen.add(node.next.data);
        node = node.next;
      }
    }
  }

  // No extra storage: for each node, remove later nodes with the same value.
  removeDupesInPlace() {
    let curr = this.head;
    while (curr != null) {
      let runner = curr;
      while (runner.next != null) {
        if (runner.next.data === curr.data) {
          runner.next = runner.next.next;
        } else {
          runner = runner.next;
        }
      }
      curr = curr.next;
    }
  }
}

module.exports = { MyLinkedList };
```
