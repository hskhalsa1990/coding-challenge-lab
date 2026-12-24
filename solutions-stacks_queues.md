# Stacks Queues

## n stacks (Python)

```python
class Stacks(object):

    def __init__(self, num_stacks, stack_size):
        self.num_stacks = num_stacks
        self.stack_size = stack_size
        self.stack_pointers = [-1] * self.num_stacks
        self.stack_array = [None] * self.num_stacks * self.stack_size

    def abs_index(self, stack_index):
        return stack_index * self.stack_size + self.stack_pointers[stack_index]

    def push(self, stack_index, data):
        if self.stack_pointers[stack_index] == self.stack_size - 1:
            raise Exception('Stack is full')
        self.stack_pointers[stack_index] += 1
        array_index = self.abs_index(stack_index)
        self.stack_array[array_index] = data

    def pop(self, stack_index):
        if self.stack_pointers[stack_index] == -1:
            raise Exception('Stack is empty')
        array_index = self.abs_index(stack_index)
        data = self.stack_array[array_index]
        self.stack_array[array_index] = None
        self.stack_pointers[stack_index] -= 1
        return data

run -i test_n_stacks.py
```

## n stacks (JavaScript)

```javascript
// Several stacks stored in one fixed-size array.

class Stacks {
  constructor(numStacks, stackSize) {
    this.numStacks = numStacks;
    this.stackSize = stackSize;
    this.stackPointers = new Array(numStacks).fill(-1);
    this.stackArray = new Array(numStacks * stackSize).fill(null);
  }

  absIndex(stackIndex) {
    return stackIndex * this.stackSize + this.stackPointers[stackIndex];
  }

  push(stackIndex, data) {
    if (this.stackPointers[stackIndex] === this.stackSize - 1) {
      throw new Error('Stack is full');
    }
    this.stackPointers[stackIndex] += 1;
    this.stackArray[this.absIndex(stackIndex)] = data;
  }

  pop(stackIndex) {
    if (this.stackPointers[stackIndex] === -1) {
      throw new Error('Stack is empty');
    }
    const arrayIndex = this.absIndex(stackIndex);
    const data = this.stackArray[arrayIndex];
    this.stackArray[arrayIndex] = null;
    this.stackPointers[stackIndex] -= 1;
    return data;
  }
}

module.exports = { Stacks };
```

## queue from stacks (Python)

```python
class QueueFromStacks(object):

    def __init__(self):
        self.left_stack = Stack()
        self.right_stack = Stack()

    def shift_stacks(self, source, destination):
        while source.peek() is not None:
            destination.push(source.pop())

    def enqueue(self, data):
        self.shift_stacks(self.right_stack, self.left_stack)
        self.left_stack.push(data)

    def dequeue(self):
        self.shift_stacks(self.left_stack, self.right_stack)
        return self.right_stack.pop()
```

## queue from stacks (JavaScript)

```javascript
// Queue built from two stacks. Items are moved between them as needed.
const { Stack } = require('../stack/solution.js');

class QueueFromStacks {
  constructor() {
    this.leftStack = new Stack();
    this.rightStack = new Stack();
  }

  shiftStacks(source, destination) {
    while (source.peek() !== null) {
      destination.push(source.pop());
    }
  }

  enqueue(data) {
    this.shiftStacks(this.rightStack, this.leftStack);
    this.leftStack.push(data);
  }

  dequeue() {
    this.shiftStacks(this.leftStack, this.rightStack);
    return this.rightStack.pop();
  }
}

module.exports = { QueueFromStacks };
```

## queue list (Python)

```python
class Node(object):

    def __init__(self, data):
        self.data = data
        self.next = None


class Queue(object):

    def __init__(self):
        self.head = None
        self.tail = None

    def enqueue(self, data):
        node = Node(data)
        # Empty list
        if self.head is None and self.tail is None:
            self.head = node
            self.tail = node
        else:
            self.tail.next = node
            self.tail = node

    def dequeue(self):
        # Empty list
        if self.head is None and self.tail is None:
            return None
        data = self.head.data
        # Remove only element from a one element list
        if self.head == self.tail:
            self.head = None
            self.tail = None
        else:
            self.head = self.head.next
        return data
```

## queue list (JavaScript)

```javascript
// Queue implemented as a linked list with head (dequeue end) and tail (enqueue end).

class Node {
  constructor(data) {
    this.data = data;
    this.next = null;
  }
}

class Queue {
  constructor() {
    this.head = null;
    this.tail = null;
  }

  enqueue(data) {
    const node = new Node(data);
    if (this.head === null && this.tail === null) {
      this.head = node;
      this.tail = node;
    } else {
      this.tail.next = node;
      this.tail = node;
    }
  }

  dequeue() {
    if (this.head === null && this.tail === null) return null;
    const data = this.head.data;
    if (this.head === this.tail) {
      this.head = null;
      this.tail = null;
    } else {
      this.head = this.head.next;
    }
    return data;
  }
}

module.exports = { Node, Queue };
```

## set of stacks (Python)

```python
class StackWithCapacity(Stack):

    def __init__(self, top=None, capacity=10):
        super(StackWithCapacity, self).__init__(top)
        self.capacity = capacity
        self.num_items = 0

    def push(self, data):
        if self.is_full():
            raise Exception('Stack full')
        super(StackWithCapacity, self).push(data)
        self.num_items += 1

    def pop(self):
        self.num_items -= 1
        return super(StackWithCapacity, self).pop()

    def is_full(self):
        return self.num_items == self.capacity

    def is_empty(self):
        return self.num_items == 0


class SetOfStacks(object):

    def __init__(self, indiv_stack_capacity):
        self.indiv_stack_capacity = indiv_stack_capacity
        self.stacks = []
        self.last_stack = None

    def push(self, data):
        if self.last_stack is None or self.last_stack.is_full():
            self.last_stack = StackWithCapacity(None, self.indiv_stack_capacity)
            self.stacks.append(self.last_stack)
        self.last_stack.push(data)

    def pop(self):
        if self.last_stack is None:
            return None
        data = self.last_stack.pop()
        if self.last_stack.is_empty():
            self.stacks.pop()
            self.last_stack = self.stacks[-1] if self.stacks else None
        return data
```

## set of stacks (JavaScript)

```javascript
// A list of stacks. A new stack starts when the last one is full.
const { Stack } = require('../stack/solution.js');

class StackWithCapacity extends Stack {
  constructor(top = null, capacity = 10) {
    super(top);
    this.capacity = capacity;
    this.numItems = 0;
  }

  push(data) {
    if (this.isFull()) throw new Error('Stack full');
    super.push(data);
    this.numItems += 1;
  }

  pop() {
    this.numItems -= 1;
    return super.pop();
  }

  isFull() {
    return this.numItems === this.capacity;
  }

  isEmpty() {
    return this.numItems === 0;
  }
}

class SetOfStacks {
  constructor(indivStackCapacity) {
    this.indivStackCapacity = indivStackCapacity;
    this.stacks = [];
    this.lastStack = null;
  }

  push(data) {
    if (this.lastStack === null || this.lastStack.isFull()) {
      this.lastStack = new StackWithCapacity(null, this.indivStackCapacity);
      this.stacks.push(this.lastStack);
    }
    this.lastStack.push(data);
  }

  pop() {
    if (this.lastStack === null) return null;
    const data = this.lastStack.pop();
    if (this.lastStack.isEmpty()) {
      this.stacks.pop();
      this.lastStack = this.stacks.length > 0 ? this.stacks[this.stacks.length - 1] : null;
    }
    return data;
  }
}

module.exports = { StackWithCapacity, SetOfStacks };
```

## sort stack (JavaScript)

```javascript
// Sort a stack so the largest value ends up on top, using a second stack as a buffer.
const { Stack } = require('../stack/solution.js');

class MyStack extends Stack {
  sort() {
    const buff = new MyStack();
    while (!this.isEmpty()) {
      const temp = this.pop();
      if (buff.isEmpty() || temp >= buff.peek()) {
        buff.push(temp);
      } else {
        while (!buff.isEmpty() && temp < buff.peek()) {
          this.push(buff.pop());
        }
        buff.push(temp);
      }
    }
    return buff;
  }
}

// Same idea, with the comparison moved into the loop.
class MyStackSimplified extends Stack {
  sort() {
    const buff = new MyStack();
    while (!this.isEmpty()) {
      const temp = this.pop();
      while (!buff.isEmpty() && temp < buff.peek()) {
        this.push(buff.pop());
      }
      buff.push(temp);
    }
    return buff;
  }
}

module.exports = { MyStack, MyStackSimplified };
```

## sort stack (Python)

```python
class MyStack(Stack):

    def sort(self):
        buff = MyStack()
        while not self.is_empty():
            temp = self.pop()
            if buff.is_empty() or temp >= buff.peek():
                buff.push(temp)
            else:
                while not buff.is_empty() and temp < buff.peek():
                    self.push(buff.pop())
                buff.push(temp)
        return buff

class MyStackSimplified(Stack):

    def sort(self):
        buff = MyStack()
        while not self.is_empty():
            temp = self.pop()
            while not buff.is_empty() and temp < buff.peek():
                self.push(buff.pop())
            buff.push(temp)
        return buff
```

## stack (JavaScript)

```javascript
// Stack implemented as a linked list. Top of the stack is the head.

class Node {
  constructor(data, next = null) {
    this.data = data;
    this.next = next;
  }
}

class Stack {
  constructor(top = null) {
    this.top = top;
  }

  push(data) {
    this.top = new Node(data, this.top);
  }

  pop() {
    if (this.top === null) return null;
    const data = this.top.data;
    this.top = this.top.next;
    return data;
  }

  peek() {
    return this.top !== null ? this.top.data : null;
  }

  isEmpty() {
    return this.peek() === null;
  }
}

module.exports = { Node, Stack };
```

## stack (Python)

```python
class Node(object):

    def __init__(self, data, next=None):
        self.data = data
        self.next = next


class Stack(object):

    def __init__(self, top=None):
        self.top = top

    def push(self, data):
        self.top = Node(data, self.top)

    def pop(self):
        if self.top is None:
            return None
        data = self.top.data
        self.top = self.top.next
        return data

    def peek(self):
        return self.top.data if self.top is not None else None

    def is_empty(self):
        return self.peek() is None
```

## stack min (JavaScript)

```javascript
// A stack that also returns its minimum value in constant time.
const { Stack } = require('../stack/solution.js');

class StackMin extends Stack {
  constructor(top = null) {
    super(top);
    this.stackOfMins = new Stack();
  }

  minimum() {
    if (this.stackOfMins.top === null) return Number.MAX_SAFE_INTEGER;
    return this.stackOfMins.peek();
  }

  push(data) {
    super.push(data);
    // <= keeps duplicate minimums, so popping one copy does not lose the minimum
    if (data <= this.minimum()) this.stackOfMins.push(data);
  }

  pop() {
    const data = super.pop();
    if (data === this.minimum()) this.stackOfMins.pop();
    return data;
  }
}

module.exports = { StackMin };
```

## stack min (Python)

```python
import sys


class StackMin(Stack):

    def __init__(self, top=None):
        super(StackMin, self).__init__(top)
        self.stack_of_mins = Stack()

    def minimum(self):
        if self.stack_of_mins.top is None:
            return sys.maxsize
        else:
            return self.stack_of_mins.peek()

    def push(self, data):
        super(StackMin, self).push(data)
        if data < self.minimum():
            self.stack_of_mins.push(data)

    def pop(self):
        data = super(StackMin, self).pop()
        if data == self.minimum():
            self.stack_of_mins.pop()
        return data

run -i test_stack_min.py
```
