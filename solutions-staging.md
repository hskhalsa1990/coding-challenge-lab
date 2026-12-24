# Staging

## reverse words (Python)

```python
def reverse_words(S):
    if len(S) == 0:
        return None

    # Split on single spaces (not split()), so repeated spaces are kept.
    words = S.split(" ")
    for i in range(len(words)):
        words[i] = words[i][::-1]

    return " ".join(words)

import unittest


class TestReverseWords(unittest.TestCase):

    def testReverseWords(self, func):
            self.assertEqual(func('the sun is hot'), 'eht nus si toh')
            self.assertEqual(func(''), None)
            self.assertEqual(func('123 456 789'), '321 654 987')
            self.assertEqual(func('magic'), 'cigam')
            print('Success: reverse_words')


def main():
    test = TestReverseWords()
    test.testReverseWords(reverse_words)


if __name__=="__main__":
  main()

run -i reverse_words_solution.py
```

## reverse words (JavaScript)

```javascript
// Reverse each word in a string, keeping the spaces between words as they are.

function reverseWords(s) {
  if (s.length === 0) return null;
  return s
    .split(' ')
    .map((word) => [...word].reverse().join(''))
    .join(' ');
}

module.exports = { reverseWords };
```

## binary tree (Python)

```python

class Node (object):
	def __init__ (self, data):
		self.data = data
		self.rightChild = None
		self.leftChild = None

class BinaryTree (object):
	def __init__ (self):
		self.root = None

	def insert (self, newData):
		leaf = Node(newData)

		if self.root is None:
			self.root = leaf
		else:
			current = self.root
			parent = self.root
			while current is not None:
				parent = current
				if newData < current.data:
					current = current.leftChild
				else:
					current = current.rightChild

			if newData < parent.data:
				parent.leftChild = leaf
			else:
				parent.rightChild = leaf

	# returns false if the item to be deleted is not on the tree
	def delete (self, data):
		current = self.root
		parent = self.root
		isLeft = False

		if current is None:
			return False

		while current is not None and current.data is not data:
			parent = current
			if data < current.data:
				current = current.leftChild
				isLeft = True 
			else:
				current = current.rightChild
				isLeft = False

		if current is None:
			return False

		if current.leftChild is None and current.rightChild is None:
			if current is self.root:
				self.root = None
			elif isLeft:
				parent.leftChild = None
			else:
				parent.rightChild = None

		elif current.rightChild is None:
			if current is self.root:
				self.root = current.leftChild
			elif isLeft:
				parent.leftChild = current.leftChild
			else:
				parent.rightChild = current.leftChild

		elif current.rightChild is None:
			if current is self.root:
				self.root = current.rightChild
			elif isLeft:
				parent.lChild = current.rightChild
			else:
				parent.rightChild = current.rightChild

		else:
			successor = current.rightChild
			successorParent = current

			while successor.leftChild is not None:
				successorParent = successor
				successor = successor.leftChild

			if current is self.root:
				self.root = successor
			elif isLeft:
				parent.leftChild = successor
			else:
				parent.rightChild = successor

			successor.leftChild = current.leftChild

			if successor is not current.rightChild:
				successorParent.leftChild = successor.rightChild
				successor.rightChild = current.rightChild

		return True 


	def minNode (self):
		current = self.root
		while current.leftChild is not None:
			current = current.leftChild

		return current.data

	def maxNode (self):
		current = self.root
		while current.rightChild is not None:
			current = current.rightChild

		return current.data

	def printPostOrder (self):
		global postOrder
		postOrder = []

		def PostOrder(node):
			if node is not None:
				PostOrder(node.leftChild)
				PostOrder(node.rightChild)
				postOrder.append(node.data)

		PostOrder(self.root)
		return postOrder

	def printInOrder (self):
		global inOrder 
		inOrder = []

		def InOrder (node):
			if node is not None:
				InOrder(node.leftChild)
				inOrder.append(node.data)
				InOrder(node.rightChild)

		InOrder(self.root)
		return inOrder

	def printPreOrder (self):
		global preOrder
		preOrder = []

		def PreOrder (node):
			if node is not None:
				preOrder.append(node.data)
				PreOrder(node.leftChild)
				PreOrder(node.rightChild)

		PreOrder(self.root)
		return preOrder

	def treeIsEmpty (self):
		return self.root is None
```

## binary tree (JavaScript)

```javascript
// Binary search tree (staging version). Duplicate values go to the right.

class Node {
  constructor(data) {
    this.data = data;
    this.rightChild = null;
    this.leftChild = null;
  }
}

class BinaryTree {
  constructor() {
    this.root = null;
  }

  insert(newData) {
    const leaf = new Node(newData);
    if (this.root === null) {
      this.root = leaf;
      return;
    }
    let current = this.root;
    let parent = this.root;
    while (current !== null) {
      parent = current;
      current = newData < current.data ? current.leftChild : current.rightChild;
    }
    if (newData < parent.data) parent.leftChild = leaf;
    else parent.rightChild = leaf;
  }

  // Returns false when the value is not in the tree
  delete(data) {
    let current = this.root;
    let parent = this.root;
    let isLeft = false;
    if (current === null) return false;

    while (current !== null && current.data !== data) {
      parent = current;
      if (data < current.data) {
        current = current.leftChild;
        isLeft = true;
      } else {
        current = current.rightChild;
        isLeft = false;
      }
    }
    if (current === null) return false;

    if (current.leftChild === null && current.rightChild === null) {
      // Leaf
      if (current === this.root) this.root = null;
      else if (isLeft) parent.leftChild = null;
      else parent.rightChild = null;
    } else if (current.rightChild === null) {
      // Only a left child
      if (current === this.root) this.root = current.leftChild;
      else if (isLeft) parent.leftChild = current.leftChild;
      else parent.rightChild = current.leftChild;
    } else if (current.leftChild === null) {
      // Only a right child
      if (current === this.root) this.root = current.rightChild;
      else if (isLeft) parent.leftChild = current.rightChild;
      else parent.rightChild = current.rightChild;
    } else {
      // Two children: replace with the in-order successor
      let successor = current.rightChild;
      let successorParent = current;
      while (successor.leftChild !== null) {
        successorParent = successor;
        successor = successor.leftChild;
      }
      if (current === this.root) this.root = successor;
      else if (isLeft) parent.leftChild = successor;
      else parent.rightChild = successor;

      successor.leftChild = current.leftChild;
      if (successor !== current.rightChild) {
        successorParent.leftChild = successor.rightChild;
        successor.rightChild = current.rightChild;
      }
    }
    return true;
  }

  minNode() {
    let current = this.root;
    while (current.leftChild !== null) current = current.leftChild;
    return current.data;
  }

  maxNode() {
    let current = this.root;
    while (current.rightChild !== null) current = current.rightChild;
    return current.data;
  }

  printPostOrder() {
    const out = [];
    const walk = (node) => {
      if (node === null) return;
      walk(node.leftChild);
      walk(node.rightChild);
      out.push(node.data);
    };
    walk(this.root);
    return out;
  }

  printInOrder() {
    const out = [];
    const walk = (node) => {
      if (node === null) return;
      walk(node.leftChild);
      out.push(node.data);
      walk(node.rightChild);
    };
    walk(this.root);
    return out;
  }

  printPreOrder() {
    const out = [];
    const walk = (node) => {
      if (node === null) return;
      out.push(node.data);
      walk(node.leftChild);
      walk(node.rightChild);
    };
    walk(this.root);
    return out;
  }

  treeIsEmpty() {
    return this.root === null;
  }
}

module.exports = { Node, BinaryTree };
```

## group ordered (Python)

```python
def make_order_list(list_in):
    order_list = []
    for item in list_in:
        if item not in order_list:
            order_list.append(item)
    return order_list


def group_ordered(list_in):
    if list_in is None:
        return None
    order_list = make_order_list(list_in)
    current = 0
    for item in order_list:
        search = current + 1
        while True:
            try:
                if list_in[search] != item:
                    search += 1
                else:
                    current += 1
                    list_in[current], list_in[search] = list_in[search], list_in[current]
                    search += 1
            except IndexError:
                break
    return list_in

from collections import OrderedDict

def group_ordered_alt(list_in):
    if list_in is None:
        return None
    result = OrderedDict()
    for value in list_in:
        result.setdefault(value, []).append(value)
    return [v for group in result.values() for v in group]
```

## group ordered (JavaScript)

```javascript
// Group equal values together, keeping the first-seen order of the groups.

function makeOrderList(listIn) {
  // Unique values in the order they first appear
  return [...new Set(listIn)];
}

// In-place version: swaps items forward into their group
function groupOrdered(listIn) {
  if (listIn == null) return null;
  const orderList = makeOrderList(listIn);
  let current = 0;
  for (const item of orderList) {
    let search = current + 1;
    while (search < listIn.length) {
      if (listIn[search] !== item) {
        search++;
      } else {
        current++;
        [listIn[current], listIn[search]] = [listIn[search], listIn[current]];
        search++;
      }
    }
  }
  return listIn;
}

// Alternative version: builds a new array of groups
function groupOrderedAlt(listIn) {
  if (listIn == null) return null;
  const groups = new Map();
  for (const value of listIn) {
    if (!groups.has(value)) groups.set(value, []);
    groups.get(value).push(value);
  }
  const result = [];
  for (const group of groups.values()) result.push(...group);
  return result;
}

module.exports = { groupOrdered, groupOrderedAlt };
```
