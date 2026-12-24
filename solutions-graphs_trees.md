# Graphs Trees

## bst (Python)

```python
class Node(object):

    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None
        self.parent = None

    def __repr__(self):
        return str(self.data)


class Bst(object):

    def __init__(self, root=None):
        self.root = root

    def insert(self, data):
        if data is None:
            raise TypeError('data cannot be None')
        if self.root is None:
            self.root = Node(data)
            return self.root
        else:
            return self._insert(self.root, data)

    def _insert(self, node, data):
        if node is None:
            return Node(data)
        if data <= node.data:
            if node.left is None:
                node.left = self._insert(node.left, data)
                node.left.parent = node
                return node.left
            else:
                return self._insert(node.left, data)
        else:
            if node.right is None:
                node.right = self._insert(node.right, data)
                node.right.parent = node
                return node.right
            else:
                return self._insert(node.right, data)
```

## bst (JavaScript)

```javascript
// Binary search tree with parent pointers. Base class for the tree challenges.

class Node {
  constructor(data) {
    this.data = data;
    this.left = null;
    this.right = null;
    this.parent = null;
  }
}

class Bst {
  constructor(root = null) {
    this.root = root;
  }

  insert(data) {
    if (data == null) throw new TypeError('data cannot be null');
    if (this.root === null) {
      this.root = new Node(data);
      return this.root;
    }
    return this._insert(this.root, data);
  }

  _insert(node, data) {
    if (node === null) return new Node(data);
    if (data <= node.data) {
      if (node.left === null) {
        node.left = this._insert(node.left, data);
        node.left.parent = node;
        return node.left;
      }
      return this._insert(node.left, data);
    }
    if (node.right === null) {
      node.right = this._insert(node.right, data);
      node.right.parent = node;
      return node.right;
    }
    return this._insert(node.right, data);
  }
}

// Visit nodes in order: left, node, right.
function inOrderTraversal(node, visitFunc) {
  if (node !== null) {
    inOrderTraversal(node.left, visitFunc);
    visitFunc(node.data);
    inOrderTraversal(node.right, visitFunc);
  }
}

module.exports = { Node, Bst, inOrderTraversal };
```

## bst min (Python)

```python
from __future__ import division


class MinBst(object):

    def create_min_bst(self, array):
        if array is None:
            return
        return self._create_min_bst(array, 0, len(array) - 1)

    def _create_min_bst(self, array, start, end):
        if end < start:
            return None
        mid = (start + end) // 2
        node = Node(array[mid])
        node.left = self._create_min_bst(array, start, mid - 1)
        node.right = self._create_min_bst(array, mid + 1, end)
        return node
```

## bst min (JavaScript)

```javascript
// Build a binary search tree with minimal height from a sorted array.
const { Node } = require('../bst/solution.js');

class MinBst {
  createMinBst(array) {
    if (array == null) return undefined;
    return this._createMinBst(array, 0, array.length - 1);
  }

  _createMinBst(array, start, end) {
    if (end < start) return null;
    const mid = Math.floor((start + end) / 2);
    const node = new Node(array[mid]);
    node.left = this._createMinBst(array, start, mid - 1);
    node.right = this._createMinBst(array, mid + 1, end);
    return node;
  }
}

module.exports = { MinBst };
```

## bst second largest (Python)

```python
class Solution(Bst):

    def _find_second_largest(self, node):
        if node.right is not None:
            if node.right.left is not None or node.right.right is not None:
                return self._find_second_largest(node.right)
            else:
                return node
        else:
            return self._find_right_most_node(node.left)

    def _find_right_most_node(self, node):
        if node.right is not None:
            return self._find_right_most_node(node.right)
        else:
            return node

    def find_second_largest(self):
        if self.root is None:
            raise TypeError('root cannot be None')
        if self.root.right is None and self.root.left is None:
            raise ValueError('root must have at least one child')
        return self._find_second_largest(self.root)
```

## bst second largest (JavaScript)

```javascript
// Find the second largest value in a binary search tree.
const { Bst } = require('../bst/solution.js');

class Solution extends Bst {
  _findSecondLargest(node) {
    if (node.right !== null) {
      if (node.right.left !== null || node.right.right !== null) {
        return this._findSecondLargest(node.right);
      }
      return node;
    }
    return this._findRightMostNode(node.left);
  }

  _findRightMostNode(node) {
    if (node.right !== null) return this._findRightMostNode(node.right);
    return node;
  }

  findSecondLargest() {
    if (this.root === null) throw new TypeError('root cannot be null');
    if (this.root.right === null && this.root.left === null) {
      throw new RangeError('root must have at least one child');
    }
    return this._findSecondLargest(this.root);
  }
}

module.exports = { Solution };
```

## bst successor (Python)

```python
class BstSuccessor(object):

    def get_next(self, node):
        if node is None:
            raise TypeError('node cannot be None')
        if node.right is not None:
            return self._left_most(node.right)
        else:
            return self._next_ancestor(node)

    def _left_most(self, node):
        if node.left is not None:
            return self._left_most(node.left)
        else:
            return node.data

    def _next_ancestor(self, node):
        if node.parent is not None:
            if node.parent.data > node.data:
                return node.parent.data
            else:
                return self._next_ancestor(node.parent)
        # We reached the root, the original input node
        # must be the largest element in the tree.
        return None
```

## bst successor (JavaScript)

```javascript
// Find the in-order successor of a node in a binary search tree (its data value).

class BstSuccessor {
  getNext(node) {
    if (node == null) throw new TypeError('node cannot be null');
    if (node.right !== null) return this._leftMost(node.right);
    return this._nextAncestor(node);
  }

  _leftMost(node) {
    if (node.left !== null) return this._leftMost(node.left);
    return node.data;
  }

  _nextAncestor(node) {
    if (node.parent !== null) {
      if (node.parent.data > node.data) return node.parent.data;
      return this._nextAncestor(node.parent);
    }
    // Reached the root: the original node is the largest value
    return null;
  }
}

module.exports = { BstSuccessor };
```

## bst validate (Python)

```python
import sys


class BstValidate(Bst):

    def validate(self):
        if self.root is None:
            raise TypeError('No root node')
        return self._validate(self.root)

    def _validate(self, node, minimum=-sys.maxsize, maximum=sys.maxsize):
        if node is None:
            return True
        if node.data <= minimum or node.data > maximum:
            return False
        if not self._validate(node.left, minimum, node.data):
            return False
        if not self._validate(node.right, node.data, maximum):
            return False
        return True
```

## bst validate (JavaScript)

```javascript
// Check that a tree obeys the binary search tree rules.
const { Bst } = require('../bst/solution.js');

class BstValidate extends Bst {
  validate() {
    if (this.root === null) throw new TypeError('No root node');
    return this._validate(this.root, -Infinity, Infinity);
  }

  _validate(node, minimum, maximum) {
    if (node === null) return true;
    if (node.data <= minimum || node.data > maximum) return false;
    if (!this._validate(node.left, minimum, node.data)) return false;
    if (!this._validate(node.right, node.data, maximum)) return false;
    return true;
  }
}

module.exports = { BstValidate };
```

## check balance (Python)

```python
class BstBalance(Bst):

    def _check_balance(self, node):
        if node is None:
            return 0
        left_height = self._check_balance(node.left)
        if left_height == -1:
            return -1
        right_height = self._check_balance(node.right)
        if right_height == -1:
            return -1
        diff = abs(left_height - right_height)
        if diff > 1:
            return -1
        return 1 + max(left_height, right_height)

    def check_balance(self):
        if self.root is None:
            raise TypeError('root cannot be None')
        height = self._check_balance(self.root)
        return height != -1
```

## check balance (JavaScript)

```javascript
// Check whether a tree is balanced: the two subtrees of every node differ in height by at most 1.
const { Bst } = require('../bst/solution.js');

class BstBalance extends Bst {
  _checkBalance(node) {
    if (node === null) return 0;
    const leftHeight = this._checkBalance(node.left);
    if (leftHeight === -1) return -1;
    const rightHeight = this._checkBalance(node.right);
    if (rightHeight === -1) return -1;
    if (Math.abs(leftHeight - rightHeight) > 1) return -1;
    return 1 + Math.max(leftHeight, rightHeight);
  }

  checkBalance() {
    if (this.root === null) throw new TypeError('root cannot be null');
    return this._checkBalance(this.root) !== -1;
  }
}

module.exports = { BstBalance };
```

## graph (Python)

```python
from enum import Enum  # Python 2 users: Run pip install enum34


class State(Enum):

    unvisited = 0
    visiting = 1
    visited = 2


class Node:

    def __init__(self, key):
        self.key = key
        self.visit_state = State.unvisited
        self.incoming_edges = 0
        self.adj_nodes = {}  # Key = key, val = Node
        self.adj_weights = {}  # Key = key, val = weight

    def __repr__(self):
        return str(self.key)

    def __lt__(self, other):
        return self.key < other.key

    def add_neighbor(self, neighbor, weight=0):
        if neighbor is None or weight is None:
            raise TypeError('neighbor or weight cannot be None')
        neighbor.incoming_edges += 1
        self.adj_weights[neighbor.key] = weight
        self.adj_nodes[neighbor.key] = neighbor

    def remove_neighbor(self, neighbor):
        if neighbor is None:
            raise TypeError('neighbor cannot be None')
        if neighbor.key not in self.adj_nodes:
            raise KeyError('neighbor not found')
        neighbor.incoming_edges -= 1
        del self.adj_weights[neighbor.key]
        del self.adj_nodes[neighbor.key]


class Graph:

    def __init__(self):
        self.nodes = {}  # Key = key, val = Node

    def add_node(self, key):
        if key is None:
            raise TypeError('key cannot be None')
        if key not in self.nodes:
            self.nodes[key] = Node(key)
        return self.nodes[key]

    def add_edge(self, source_key, dest_key, weight=0):
        if source_key is None or dest_key is None:
            raise KeyError('Invalid key')
        if source_key not in self.nodes:
            self.add_node(source_key)
        if dest_key not in self.nodes:
            self.add_node(dest_key)
        self.nodes[source_key].add_neighbor(self.nodes[dest_key], weight)

    def add_undirected_edge(self, src_key, dst_key, weight=0):
        if src_key is None or dst_key is None:
            raise TypeError('key cannot be None')
        self.add_edge(src_key, dst_key, weight)
        self.add_edge(dst_key, src_key, weight)
```

## graph (JavaScript)

```javascript
// Directed, weighted graph with adjacency maps. Base class for the graph challenges.

const State = { unvisited: 'unvisited', visiting: 'visiting', visited: 'visited' };

class Node {
  constructor(key) {
    this.key = key;
    this.visitState = State.unvisited;
    this.incomingEdges = 0;
    this.adjNodes = new Map(); // key -> Node
    this.adjWeights = new Map(); // key -> weight
  }

  addNeighbor(neighbor, weight = 0) {
    if (neighbor == null || weight == null) throw new TypeError('neighbor or weight cannot be null');
    neighbor.incomingEdges += 1;
    this.adjWeights.set(neighbor.key, weight);
    this.adjNodes.set(neighbor.key, neighbor);
  }

  removeNeighbor(neighbor) {
    if (neighbor == null) throw new TypeError('neighbor cannot be null');
    if (!this.adjNodes.has(neighbor.key)) throw new Error('neighbor not found');
    neighbor.incomingEdges -= 1;
    this.adjWeights.delete(neighbor.key);
    this.adjNodes.delete(neighbor.key);
  }
}

class Graph {
  constructor() {
    this.nodes = new Map(); // key -> Node
  }

  addNode(key) {
    if (key == null) throw new TypeError('key cannot be null');
    if (!this.nodes.has(key)) this.nodes.set(key, new Node(key));
    return this.nodes.get(key);
  }

  addEdge(sourceKey, destKey, weight = 0) {
    if (sourceKey == null || destKey == null) throw new Error('Invalid key');
    if (!this.nodes.has(sourceKey)) this.addNode(sourceKey);
    if (!this.nodes.has(destKey)) this.addNode(destKey);
    this.nodes.get(sourceKey).addNeighbor(this.nodes.get(destKey), weight);
  }

  addUndirectedEdge(srcKey, dstKey, weight = 0) {
    if (srcKey == null || dstKey == null) throw new TypeError('key cannot be null');
    this.addEdge(srcKey, dstKey, weight);
    this.addEdge(dstKey, srcKey, weight);
  }
}

module.exports = { State, Node, Graph };
```

## graph bfs (Python)

```python
from collections import deque


class GraphBfs(Graph):

    def bfs(self, root, visit_func):
        if root is None:
            return
        queue = deque()
        queue.append(root)
        root.visit_state = State.visited
        while queue:
            node = queue.popleft()
            visit_func(node)
            for adjacent_node in node.adj_nodes.values():
                if adjacent_node.visit_state == State.unvisited:
                    queue.append(adjacent_node)
                    adjacent_node.visit_state = State.visited
```

## graph bfs (JavaScript)

```javascript
// Breadth-first search over a graph, starting at root.
const { State, Graph } = require('../graph/solution.js');

class GraphBfs extends Graph {
  bfs(root, visitFunc) {
    if (root == null) return;
    const queue = [root];
    root.visitState = State.visited;
    while (queue.length > 0) {
      const node = queue.shift();
      visitFunc(node);
      for (const adjacent of node.adjNodes.values()) {
        if (adjacent.visitState === State.unvisited) {
          queue.push(adjacent);
          adjacent.visitState = State.visited;
        }
      }
    }
  }
}

module.exports = { GraphBfs };
```

## graph build order (Python)

```python
from collections import deque


class Dependency(object):

    def __init__(self, node_key_before, node_key_after):
        self.node_key_before = node_key_before
        self.node_key_after = node_key_after

class BuildOrder(object):

    def __init__(self, dependencies):
        self.dependencies = dependencies
        self.graph = Graph()
        self._build_graph()

    def _build_graph(self):
        for dependency in self.dependencies:
            self.graph.add_edge(dependency.node_key_before,
                                dependency.node_key_after)

    def _find_start_nodes(self, processed_nodes):
        nodes_to_process = {}
        for key, node in self.graph.nodes.items():
            if node.incoming_edges == 0 and key not in processed_nodes:
                nodes_to_process[key] = node
        return nodes_to_process

    def _process_nodes(self, nodes_to_process, processed_nodes):
        for node in nodes_to_process.values():
            # We'll need to iterate on copies since we'll need
            # to change the dictionaries during iteration with
            # the remove_neighbor call
            for adj_node in list(node.adj_nodes.values()):
                node.remove_neighbor(adj_node)
            processed_nodes[node.key] = node
        nodes_to_process = {}

    def find_build_order(self):
        result = []
        nodes_to_process = {}
        processed_nodes = {}
        while len(result) != len(self.graph.nodes):
            nodes_to_process = self._find_start_nodes(processed_nodes)
            if not nodes_to_process:
                return None
            result.extend(nodes_to_process.values())
            self._process_nodes(nodes_to_process, processed_nodes)
        return result
```

## graph build order (JavaScript)

```javascript
// Find a valid build order for projects with dependencies. Returns null when there is a cycle.
const { Graph } = require('../graph/solution.js');

class Dependency {
  constructor(nodeKeyBefore, nodeKeyAfter) {
    this.nodeKeyBefore = nodeKeyBefore;
    this.nodeKeyAfter = nodeKeyAfter;
  }
}

class BuildOrder {
  constructor(dependencies) {
    this.dependencies = dependencies;
    this.graph = new Graph();
    this._buildGraph();
  }

  _buildGraph() {
    for (const dependency of this.dependencies) {
      this.graph.addEdge(dependency.nodeKeyBefore, dependency.nodeKeyAfter);
    }
  }

  _findStartNodes(processedNodes) {
    const nodesToProcess = new Map();
    for (const [key, node] of this.graph.nodes) {
      if (node.incomingEdges === 0 && !processedNodes.has(key)) {
        nodesToProcess.set(key, node);
      }
    }
    return nodesToProcess;
  }

  _processNodes(nodesToProcess, processedNodes) {
    for (const node of nodesToProcess.values()) {
      // Copy first: removeNeighbor changes adjNodes while we loop
      for (const adjNode of [...node.adjNodes.values()]) {
        node.removeNeighbor(adjNode);
      }
      processedNodes.set(node.key, node);
    }
  }

  findBuildOrder() {
    const result = [];
    const processedNodes = new Map();
    while (result.length !== this.graph.nodes.size) {
      const nodesToProcess = this._findStartNodes(processedNodes);
      if (nodesToProcess.size === 0) return null;
      result.push(...nodesToProcess.values());
      this._processNodes(nodesToProcess, processedNodes);
    }
    return result;
  }
}

module.exports = { Dependency, BuildOrder };
```

## graph dfs (Python)

```python
class GraphDfs(Graph):

    def dfs(self, root, visit_func):
        if root is None:
            return
        visit_func(root)
        root.visit_state = State.visited
        for node in root.adj_nodes.values():
            if node.visit_state == State.unvisited:
                self.dfs(node, visit_func)
```

## graph dfs (JavaScript)

```javascript
// Depth-first search over a graph, starting at root.
const { State, Graph } = require('../graph/solution.js');

class GraphDfs extends Graph {
  dfs(root, visitFunc) {
    if (root == null) return;
    visitFunc(root);
    root.visitState = State.visited;
    for (const node of root.adjNodes.values()) {
      if (node.visitState === State.unvisited) this.dfs(node, visitFunc);
    }
  }
}

module.exports = { GraphDfs };
```

## graph path exists (Python)

```python
from collections import deque


class GraphPathExists(Graph):

    def path_exists(self, start, end):
        if start is None or end is None:
            return False
        if start is end:
            return True
        queue = deque()
        queue.append(start)
        start.visit_state = State.visited
        while queue:
            node = queue.popleft()
            if node is end:
                return True
            for adj_node in node.adj_nodes.values():
                if adj_node.visit_state == State.unvisited:
                    queue.append(adj_node)
                    adj_node.visit_state = State.visited
        return False
```

## graph path exists (JavaScript)

```javascript
// Check whether a path exists between two nodes, using breadth-first search.
const { State, Graph } = require('../graph/solution.js');

class GraphPathExists extends Graph {
  pathExists(start, end) {
    if (start == null || end == null) return false;
    if (start === end) return true;
    const queue = [start];
    start.visitState = State.visited;
    while (queue.length > 0) {
      const node = queue.shift();
      if (node === end) return true;
      for (const adjNode of node.adjNodes.values()) {
        if (adjNode.visitState === State.unvisited) {
          queue.push(adjNode);
          adjNode.visitState = State.visited;
        }
      }
    }
    return false;
  }
}

module.exports = { GraphPathExists };
```

## graph shortest path (Python)

```python
import sys


class ShortestPath(object):

    def __init__(self, graph):
        if graph is None:
            raise TypeError('graph cannot be None')
        self.graph = graph
        self.previous = {}  # Key: node key, val: prev node key, shortest path
        self.path_weight = {}  # Key: node key, val: weight, shortest path
        self.remaining = PriorityQueue()  # Queue of node key, path weight
        for key in self.graph.nodes.keys():
            # Set each node's previous node key to None
            # Set each node's shortest path weight to infinity
            # Add each node's shortest path weight to the priority queue
            self.previous[key] = None
            self.path_weight[key] = sys.maxsize
            self.remaining.insert(
                PriorityQueueNode(key, self.path_weight[key]))

    def find_shortest_path(self, start_node_key, end_node_key):
        if start_node_key is None or end_node_key is None:
            raise TypeError('Input node keys cannot be None')
        if (start_node_key not in self.graph.nodes or
                end_node_key not in self.graph.nodes):
            raise ValueError('Invalid start or end node key')
        # Set the start node's shortest path weight to 0
        # and update the value in the priority queue
        self.path_weight[start_node_key] = 0
        self.remaining.decrease_key(start_node_key, 0)
        while self.remaining:
            # Extract the min node (node with minimum path weight)
            # from the priority queue
            min_node_key = self.remaining.extract_min().obj
            min_node = self.graph.nodes[min_node_key]
            # Loop through each adjacent node in the min node
            for adj_key in min_node.adj_nodes.keys():
                # Node's path:
                # Adjacent node's edge weight + the min node's
                # shortest path weight
                new_weight = (min_node.adj_weights[adj_key] +
                    self.path_weight[min_node_key])
                # Only update if the newly calculated path is
                # less than the existing node's shortest path
                if self.path_weight[adj_key] > new_weight:
                    # Set the node's previous node key leading to the shortest path
                    # Update the adjacent node's shortest path and
                    # update the value in the priority queue
                    self.previous[adj_key] = min_node_key
                    self.path_weight[adj_key] = new_weight
                    self.remaining.decrease_key(adj_key, new_weight)
        # Walk backwards to determine the shortest path:
        # Start at the end node, walk the previous dict to get to the start node
        result = []
        current_node_key = end_node_key
        while current_node_key is not None:
            result.append(current_node_key)
            current_node_key = self.previous[current_node_key]
        # Reverse the list
        return result[::-1]
```

## graph shortest path (JavaScript)

```javascript
// Dijkstra's shortest path on a weighted graph.
const { Graph } = require('../graph/solution.js');
const { PriorityQueue, PriorityQueueNode } = require('../../arrays_strings/priority_queue/solution.js');

class ShortestPath {
  constructor(graph) {
    if (graph == null) throw new TypeError('graph cannot be null');
    this.graph = graph;
    this.previous = new Map(); // key -> previous node key on the shortest path
    this.pathWeight = new Map(); // key -> shortest known weight
    this.remaining = new PriorityQueue(); // nodes not yet finished
    for (const key of this.graph.nodes.keys()) {
      this.previous.set(key, null);
      this.pathWeight.set(key, Infinity);
      this.remaining.insert(new PriorityQueueNode(key, Infinity));
    }
  }

  findShortestPath(startKey, endKey) {
    if (startKey == null || endKey == null) throw new TypeError('Input node keys cannot be null');
    if (!this.graph.nodes.has(startKey) || !this.graph.nodes.has(endKey)) {
      throw new RangeError('Invalid start or end node key');
    }
    this.pathWeight.set(startKey, 0);
    this.remaining.decreaseKey(startKey, 0);

    while (this.remaining.length > 0) {
      const minKey = this.remaining.extractMin().obj;
      const minNode = this.graph.nodes.get(minKey);
      for (const adjKey of minNode.adjNodes.keys()) {
        const newWeight = minNode.adjWeights.get(adjKey) + this.pathWeight.get(minKey);
        if (this.pathWeight.get(adjKey) > newWeight) {
          this.previous.set(adjKey, minKey);
          this.pathWeight.set(adjKey, newWeight);
          this.remaining.decreaseKey(adjKey, newWeight);
        }
      }
    }

    // Walk back from the end node to the start, then reverse
    const result = [];
    let current = endKey;
    while (current != null) {
      result.push(current);
      current = this.previous.get(current);
    }
    return result.reverse();
  }
}

module.exports = { ShortestPath };
```

## graph shortest path unweighted (Python)

```python
from collections import deque


class GraphShortestPath(Graph):

    def shortest_path(self, source_key, dest_key):
        if source_key is None or dest_key is None:
            return None
        if source_key is dest_key:
            return [source_key]
        prev_node_keys = self._shortest_path(source_key, dest_key)
        if prev_node_keys is None:
            return None
        else:
            path_ids = [dest_key]
            prev_node_key = prev_node_keys[dest_key]
            while prev_node_key is not None:
                path_ids.append(prev_node_key)
                prev_node_key = prev_node_keys[prev_node_key]
            return path_ids[::-1]

    def _shortest_path(self, source_key, dest_key):
        queue = deque()
        queue.append(self.nodes[source_key])
        prev_node_keys = {source_key: None}
        self.nodes[source_key].visit_state = State.visited
        while queue:
            node = queue.popleft()
            if node.key is dest_key:
                return prev_node_keys
            prev_node = node
            for adj_node in node.adj_nodes.values():
                if adj_node.visit_state == State.unvisited:
                    queue.append(adj_node)
                    prev_node_keys[adj_node.key] = prev_node.key
                    adj_node.visit_state = State.visited
        return None
```

## graph shortest path unweighted (JavaScript)

```javascript
// Shortest path in number of edges (breadth-first search). Returns the list of keys, or null.
const { State, Graph } = require('../graph/solution.js');

class GraphShortestPath extends Graph {
  shortestPath(sourceKey, destKey) {
    if (sourceKey == null || destKey == null) return null;
    if (sourceKey === destKey) return [sourceKey];
    const prevNodeKeys = this._shortestPath(sourceKey, destKey);
    if (prevNodeKeys === null) return null;

    const pathIds = [destKey];
    let prevKey = prevNodeKeys.get(destKey);
    while (prevKey != null) {
      pathIds.push(prevKey);
      prevKey = prevNodeKeys.get(prevKey);
    }
    return pathIds.reverse();
  }

  _shortestPath(sourceKey, destKey) {
    const queue = [this.nodes.get(sourceKey)];
    const prevNodeKeys = new Map([[sourceKey, null]]);
    this.nodes.get(sourceKey).visitState = State.visited;
    while (queue.length > 0) {
      const node = queue.shift();
      if (node.key === destKey) return prevNodeKeys;
      for (const adjNode of node.adjNodes.values()) {
        if (adjNode.visitState === State.unvisited) {
          queue.push(adjNode);
          prevNodeKeys.set(adjNode.key, node.key);
          adjNode.visitState = State.visited;
        }
      }
    }
    return null;
  }
}

module.exports = { GraphShortestPath };
```

## invert tree (Python)

```python
class InverseBst(Bst):

    def invert_tree(self):
        if self.root is None:
            raise TypeError('root cannot be None')
        return self._invert_tree(self.root)

    def _invert_tree(self, root):
        if root is None:
            return
        self._invert_tree(root.left)
        self._invert_tree(root.right)
        root.left, root.right = root.right, root.left
        return root
```

## invert tree (JavaScript)

```javascript
// Mirror a binary tree by swapping left and right children at every node.
const { Bst } = require('../bst/solution.js');

class InverseBst extends Bst {
  invertTree() {
    if (this.root === null) throw new TypeError('root cannot be null');
    return this._invertTree(this.root);
  }

  _invertTree(root) {
    if (root === null) return null;
    this._invertTree(root.left);
    this._invertTree(root.right);
    [root.left, root.right] = [root.right, root.left];
    return root;
  }
}

module.exports = { InverseBst };
```

## min heap (Python)

```python
from __future__ import division

import sys


class MinHeap(object):

    def __init__(self):
        self.array = []

    def __len__(self):
        return len(self.array)

    def extract_min(self):
        if not self.array:
            return None
        if len(self.array) == 1:
            return self.array.pop(0)
        minimum = self.array[0]
        # Move the last element to the root
        self.array[0] = self.array.pop(-1)
        self._bubble_down(index=0)
        return minimum

    def peek_min(self):
        return self.array[0] if self.array else None

    def insert(self, key):
        if key is None:
            raise TypeError('key cannot be None')
        self.array.append(key)
        self._bubble_up(index=len(self.array) - 1)

    def _bubble_up(self, index):
        if index == 0:
            return
        index_parent = (index - 1) // 2
        if self.array[index] < self.array[index_parent]:
            # Swap the indices and recurse
            self.array[index], self.array[index_parent] = \
                self.array[index_parent], self.array[index]
            self._bubble_up(index_parent)

    def _bubble_down(self, index):
        min_child_index = self._find_smaller_child(index)
        if min_child_index == -1:
            return
        if self.array[index] > self.array[min_child_index]:
            # Swap the indices and recurse
            self.array[index], self.array[min_child_index] = \
                self.array[min_child_index], self.array[index]
            self._bubble_down(min_child_index)

    def _find_smaller_child(self, index):
        left_child_index = 2 * index + 1
        right_child_index = 2 * index + 2
        # No right child
        if right_child_index >= len(self.array):
            # No left child
            if left_child_index >= len(self.array):
                return -1
            # Left child only
            else:
                return left_child_index
        else:
            # Compare left and right children
            if self.array[left_child_index] < self.array[right_child_index]:
                return left_child_index
            else:
                return right_child_index
```

## min heap (JavaScript)

```javascript
// Min-heap stored in an array. The smallest value is always at index 0.

class MinHeap {
  constructor() {
    this.array = [];
  }

  get length() {
    return this.array.length;
  }

  extractMin() {
    if (this.array.length === 0) return null;
    if (this.array.length === 1) return this.array.shift();
    const minimum = this.array[0];
    // Move the last element to the root, then push it down
    this.array[0] = this.array.pop();
    this._bubbleDown(0);
    return minimum;
  }

  peekMin() {
    return this.array.length > 0 ? this.array[0] : null;
  }

  insert(key) {
    if (key == null) throw new TypeError('key cannot be null');
    this.array.push(key);
    this._bubbleUp(this.array.length - 1);
  }

  _bubbleUp(index) {
    if (index === 0) return;
    const parent = Math.floor((index - 1) / 2);
    if (this.array[index] < this.array[parent]) {
      [this.array[index], this.array[parent]] = [this.array[parent], this.array[index]];
      this._bubbleUp(parent);
    }
  }

  _bubbleDown(index) {
    const minChild = this._findSmallerChild(index);
    if (minChild === -1) return;
    if (this.array[index] > this.array[minChild]) {
      [this.array[index], this.array[minChild]] = [this.array[minChild], this.array[index]];
      this._bubbleDown(minChild);
    }
  }

  _findSmallerChild(index) {
    const left = 2 * index + 1;
    const right = 2 * index + 2;
    if (right >= this.array.length) {
      return left >= this.array.length ? -1 : left;
    }
    return this.array[left] < this.array[right] ? left : right;
  }
}

module.exports = { MinHeap };
```

## tree bfs (Python)

```python
from collections import deque


class BstBfs(Bst):

    def bfs(self, visit_func):
        if self.root is None:
            raise TypeError('root is None')
        queue = deque()
        queue.append(self.root)
        while queue:
            node = queue.popleft()
            visit_func(node)
            if node.left is not None:
                queue.append(node.left)
            if node.right is not None:
                queue.append(node.right)
```

## tree bfs (JavaScript)

```javascript
// Breadth-first traversal: visit level by level, left to right.
const { Bst } = require('../bst/solution.js');

class BstBfs extends Bst {
  bfs(visitFunc) {
    if (this.root === null) throw new TypeError('root is null');
    const queue = [this.root];
    while (queue.length > 0) {
      const node = queue.shift();
      visitFunc(node);
      if (node.left !== null) queue.push(node.left);
      if (node.right !== null) queue.push(node.right);
    }
  }
}

module.exports = { BstBfs };
```

## tree dfs (Python)

```python
class BstDfs(Bst):

    def in_order_traversal(self, node, visit_func):
        if node is not None:
            self.in_order_traversal(node.left, visit_func)
            visit_func(node)
            self.in_order_traversal(node.right, visit_func)

    def pre_order_traversal(self, node, visit_func):
        if node is not None:
            visit_func(node)
            self.pre_order_traversal(node.left, visit_func)
            self.pre_order_traversal(node.right, visit_func)

    def post_order_traversal(self, node, visit_func):
        if node is not None:
            self.post_order_traversal(node.left, visit_func)
            self.post_order_traversal(node.right, visit_func)
            visit_func(node)
```

## tree dfs (JavaScript)

```javascript
// Depth-first traversals of a binary search tree: in-order, pre-order and post-order.
const { Bst } = require('../bst/solution.js');

class BstDfs extends Bst {
  inOrderTraversal(node, visitFunc) {
    if (node !== null) {
      this.inOrderTraversal(node.left, visitFunc);
      visitFunc(node);
      this.inOrderTraversal(node.right, visitFunc);
    }
  }

  preOrderTraversal(node, visitFunc) {
    if (node !== null) {
      visitFunc(node);
      this.preOrderTraversal(node.left, visitFunc);
      this.preOrderTraversal(node.right, visitFunc);
    }
  }

  postOrderTraversal(node, visitFunc) {
    if (node !== null) {
      this.postOrderTraversal(node.left, visitFunc);
      this.postOrderTraversal(node.right, visitFunc);
      visitFunc(node);
    }
  }
}

module.exports = { BstDfs };
```

## tree height (Python)

```python
class BstHeight(Bst):

    def height(self, node):
        if node is None:
            return 0
        return 1 + max(self.height(node.left),
                       self.height(node.right))
```

## tree height (JavaScript)

```javascript
// Height of a binary search tree: the number of nodes on the longest path from the root.
const { Bst } = require('../bst/solution.js');

class BstHeight extends Bst {
  height(node) {
    if (node === null) return 0;
    return 1 + Math.max(this.height(node.left), this.height(node.right));
  }
}

module.exports = { BstHeight };
```

## tree lca (JavaScript)

```javascript
// Lowest common ancestor in a binary tree (not a search tree).

class Node {
  constructor(key, left = null, right = null) {
    this.key = key;
    this.left = left;
    this.right = right;
  }
}

class BinaryTree {
  lca(root, node1, node2) {
    if ([root, node1, node2].some((n) => n == null)) return null;
    if (!this._nodeInTree(root, node1) || !this._nodeInTree(root, node2)) return null;
    return this._lca(root, node1, node2);
  }

  _nodeInTree(root, node) {
    if (root === null) return false;
    if (root === node) return true;
    return this._nodeInTree(root.left, node) || this._nodeInTree(root.right, node);
  }

  _lca(root, node1, node2) {
    if (root === null) return null;
    if (root === node1 || root === node2) return root;
    const leftNode = this._lca(root.left, node1, node2);
    const rightNode = this._lca(root.right, node1, node2);
    if (leftNode !== null && rightNode !== null) return root;
    return leftNode !== null ? leftNode : rightNode;
  }
}

module.exports = { Node, BinaryTree };
```

## tree lca (Python)

```python
class Node(object):

    def __init__(self, key, left=None, right=None):
        self.key = key
        self.left = left
        self.right = right

    def __repr__(self):
        return str(self.key)

class BinaryTree(object):

    def lca(self, root, node1, node2):
        if None in (root, node1, node2):
            return None
        if (not self._node_in_tree(root, node1) or
                not self._node_in_tree(root, node2)):
            return None
        return self._lca(root, node1, node2)

    def _node_in_tree(self, root, node):
        if root is None:
            return False
        if root is node:
            return True
        left = self._node_in_tree(root.left, node)
        right = self._node_in_tree(root.right, node)
        return left or right

    def _lca(self, root, node1, node2):
        if root is None:
            return None
        if root is node1 or root is node2:
            return root
        left_node = self._lca(root.left, node1, node2)
        right_node = self._lca(root.right, node1, node2)
        if left_node is not None and right_node is not None:
            return root
        else:
            return left_node if left_node is not None else right_node

class LcaResult(object):

    def __init__(self, node, is_ancestor):
        self.node = node
        self.is_ancestor = is_ancestor


class BinaryTreeOptimized(object):

    def lca(self, root, node1, node2):
        if root is None:
            raise TypeError('root cannot be None')
        result = self._lca(root, node1, node2)
        if result.is_ancestor:
            return result.node
        return None

    def _lca(self, curr_node, node1, node2):
        if curr_node is None:
            return LcaResult(None, is_ancestor=False)
        if curr_node is node1 and curr_node is node2:
            return LcaResult(curr_node, is_ancestor=True)
        left_result = self._lca(curr_node.left, node1, node2)
        if left_result.is_ancestor:
            return left_result
        right_result = self._lca(curr_node.right, node1, node2)
        if right_result.is_ancestor:
            return right_result
        if left_result.node is not None and right_result.node is not None:
            return LcaResult(curr_node, is_ancestor=True)
        elif curr_node is node1 or curr_node is node2:
            is_ancestor = left_result.node is not None or \
                right_result.node is not None
            return LcaResult(curr_node, is_ancestor)
        else:
            return LcaResult(left_result.node if left_result.node is not None \
                                 else right_result.node, is_ancestor=False)
```

## tree level lists (JavaScript)

```javascript
// Collect the nodes of each level of a binary search tree into a list.
const { Bst } = require('../bst/solution.js');

class BstLevelLists extends Bst {
  createLevelLists() {
    if (this.root === null) return undefined;
    const results = [];
    let current = [this.root];
    while (current.length > 0) {
      results.push(current);
      const next = [];
      for (const parent of current) {
        if (parent.left !== null) next.push(parent.left);
        if (parent.right !== null) next.push(parent.right);
      }
      current = next;
    }
    return results;
  }
}

module.exports = { BstLevelLists };
```

## tree level lists (Python)

```python
class BstLevelLists(Bst):

    def create_level_lists(self):
        if self.root is None:
            return
        results = []
        current = []
        parents = []
        current.append(self.root)
        while current:
            results.append(current)
            parents = list(current)
            current = []
            for parent in parents:
                if parent.left is not None:
                    current.append(parent.left)
                if parent.right is not None:
                    current.append(parent.right)
        return results
```

## trie (JavaScript)

```javascript
// Trie (prefix tree) for storing words.

class Node {
  constructor(key, parent = null, terminates = false) {
    this.key = key;
    this.terminates = terminates;
    this.parent = parent;
    this.children = new Map();
  }
}

class Trie {
  constructor() {
    this.root = new Node('');
  }

  find(word) {
    if (word == null) throw new TypeError('word cannot be null');
    let node = this.root;
    for (const char of word) {
      if (!node.children.has(char)) return null;
      node = node.children.get(char);
    }
    return node.terminates ? node : null;
  }

  insert(word) {
    if (word == null) throw new TypeError('word cannot be null');
    let node = this.root;
    for (const char of word) {
      if (!node.children.has(char)) node.children.set(char, new Node(char, node));
      node = node.children.get(char);
    }
    node.terminates = true;
  }

  remove(word) {
    if (word == null) throw new TypeError('word cannot be null');
    let node = this.find(word);
    if (node === null) throw new Error('word does not exist');
    node.terminates = false;
    let parent = node.parent;
    // Remove nodes upward while they are not needed by another word
    while (parent !== null) {
      if (node.children.size > 0 || node.terminates) return;
      parent.children.delete(node.key);
      node = parent;
      parent = parent.parent;
    }
  }

  listWords() {
    const result = [];
    this._listWords(this.root, '', result);
    return result;
  }

  _listWords(node, currWord, result) {
    if (node == null) return;
    for (const [key, child] of node.children) {
      if (child.terminates) result.push(currWord + key);
      this._listWords(child, currWord + key, result);
    }
  }
}

module.exports = { Node, Trie };
```

## trie (Python)

```python
from collections import OrderedDict


class Node(object):

    def __init__(self, key, parent=None, terminates=False):
        self.key = key
        self.terminates = False
        self.parent = parent
        self.children = {}


class Trie(object):

    def __init__(self):
        self.root = Node('')

    def find(self, word):
        if word is None:
            raise TypeError('word cannot be None')
        node = self.root
        for char in word:
            if char in node.children:
                node = node.children[char]
            else:
                return None
        return node if node.terminates else None

    def insert(self, word):
        if word is None:
            raise TypeError('word cannot be None')
        node = self.root
        parent = None
        for char in word:
            if char in node.children:
                node = node.children[char]
            else:
                node.children[char] = Node(char, parent=node)
                node = node.children[char]
        node.terminates = True

    def remove(self, word):
        if word is None:
            raise TypeError('word cannot be None')
        node = self.find(word)
        if node is None:
            raise KeyError('word does not exist')
        node.terminates = False
        parent = node.parent
        while parent is not None:
            # As we are propagating the delete up the 
            # parents, if this node has children, stop
            # here to prevent orphaning its children.
            # Or
            # if this node is a terminating node that is
            # not the terminating node of the input word, 
            # stop to prevent removing the associated word.
            if node.children or node.terminates:
                return
            del parent.children[node.key]
            node = parent
            parent = parent.parent

    def list_words(self):
        result = []
        curr_word = ''
        self._list_words(self.root, curr_word, result)
        return result

    def _list_words(self, node, curr_word, result):
        if node is None:
            return
        for key, child in node.children.items():
            if child.terminates:
                result.append(curr_word + key)
            self._list_words(child, curr_word + key, result)
```
