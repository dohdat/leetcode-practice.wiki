![image](https://user-images.githubusercontent.com/30649150/205174398-73d5942d-a926-4920-86e8-7cfbedcff532.png)

## Leetcode Study Plans:
- Algorithm 1
<details>
  <summary>Planned Courses</summary>
  
- Algorithm 2
- Algorithm 3
- Graph Theory 1
- Graph Theory 2
- Graph Theory 3
- Binary Search 1
- Binary Search 2
- Binary Search 3
- Dynamic Programming 1
- Dynamic Programming 2
- Dynamic Programming 3
- Dynamic Programming 4
  
</details>

## Backtracking:
Given an array nums of distinct integers, return all the possible permutations. You can return the answer in any order.


**Input:** nums = [1,2,3]

**Output:** [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]



  
```javascript
var permute = function(nums) {
  let res = [];
  let cur = new Set();
  function backtrack() {
    if (cur.size === nums.length) {
      res.push([...cur]);
      return;
    }

    for (let n of nums) {
      if (cur.has(n)) {
        continue;
      }
      cur.add(n);
      backtrack();
      cur.delete(n);
    }
  }
  backtrack();
  return res;
};
```
  

___

## Sliding Window:

![Image](https://cdn.tealfeed.com/articles/content-images/6297b46357c93285cbbca84c/1654109346418-123360.gif)

Given a string s, find the _length of the longest substring without repeating characters_.

**Input:** s = "abcabcbb"

**Output:** 3

**Explanation:** The answer is "abc", with the length of 3.
  
```javascript
var lengthOfLongestSubstring = function(s) {
    let set = new Set();
    let max = 0;
    let left = 0;
    for (let right = 0; right < s.length; right++) {
        while (set.has(s[right])) {
            set.delete(s[left++]);
        }
        set.add(s[right]);
        max = Math.max(max, right - left + 1);
    }
    return max;
};

```
 
___


## Stack:

**Question:**

Decode this string.
  
**Input:** s = "3[a]2[bc]"
  
**Output:** "aaabcbc"
 

  
```javascript
const decodeString = s => {
  const stack = [];
  for (const char of s) {
    if (char !== "]") { stack.push(char); continue; }
    let cur = stack.pop();
    let str = '';
    while (cur !== '[') {
      str = cur + str;
      cur = stack.pop();
    }
    let num = '';
    cur = stack.pop();
    while (!Number.isNaN(Number(cur))) {
      num = cur + num;
      cur = stack.pop();
    }
    stack.push(cur);
    stack.push(str.repeat(Number(num)));
  }
  return stack.join('');
};
```
___
**Question:**

Determine valid parentheses.

**Input:** s = "()[]{}"

**Output:** true

```javascript
var isValid = function(s) {   
    const stack = [];
    const map = {
      '(': ')',
      '[': ']',
      '{': '}'
    }
    
    for (let i = 0 ; i < s.length ; i++) {
        let c = s[i];
        if (map[c]) {
          stack.push(map[c])
        } else if (c !== stack.pop()) {
          return false;
        } 
    }
    
    return !stack.length;
};
```
  

___
## Two Pointers:

![Image](https://logicmojo.com/assets/dist/new_pages/images/twosum1.gif)
  
Return the _maximum amount of water a container can store_.
  
![image](https://user-images.githubusercontent.com/30649150/204601200-bcc4e2e8-6186-4d7f-b37e-489725210212.png)
  
**Input:** height = [1,8,6,2,5,4,8,3,7]
  
**Output:** 49
  
**Explanation:** The above vertical lines are represented by array [1,8,6,2,5,4,8,3,7]. In this case, the max area of water (blue section) the container can contain is 49.
  
```javascript
var maxArea = function(height) {
  let left = 0;
  let right = height.length - 1;
  let max = 0;
  while (left <= right) {
    let curArea = Math.min(height[left], height[right]) * (right - left);
    if (height[left] <= height[right]) {
      left++;
    } else {
      right--;
    }
    max = Math.max(max, curArea);
  }
  return max;
};
```
___
## BFS:
  
#### Iterative
Given the root of a binary tree, return the level order traversal of its nodes' values. (i.e., from left to right, level by level).
  
![image](https://user-images.githubusercontent.com/30649150/204590605-7587d0a6-f9be-47e2-be27-42ad32de2f28.png)
  
**Input:** root = [3,9,20,null,null,15,7]
  
**Output:** [[3],[9,20],[15,7]]
  
  
```javascript
var levelOrder = function(root) {
    if(!root) return [];
    let q = [root];
    let res = [];
    while (q.length !== 0) {
        let temp = [];
        let len = q.length;
        for (let i = 0; i < len; i++) {
            let c = q.shift();
            temp.push(c.val);
            c.left && q.push(c.left);
            c.right && q.push(c.right);
        }
        res.push(temp);
    }
    return res;
};
```
                                
  
___
## DFS:
  
##### In-order: 
Left-> Root -> Right
##### Pre-order: 
Root-> Left -> Right
##### Post-order: 
Left-> Right -> Root
  
<img src="https://user-images.githubusercontent.com/30649150/204592320-ca049928-eadf-4862-a5c0-4652bb76d63c.png" width="300" height="300"/>

  
#### Recursion

**Question:**

Find the total sum of all root-to-leaf numbers. A **leaf** node is a node with no children. 
  
![image](https://user-images.githubusercontent.com/30649150/204594786-e9473ae0-b2c2-4c0b-8f64-d25ec1f56461.png)
  
**Input:** root = [1,2,3] 
  
**Output:** 25
  
**Explanation:** 
  
The root-to-leaf path 1->2 represents the number 12.
  
The root-to-leaf path 1->3 represents the number 13.
  
Therefore, sum = 12 + 13 = 25. 

```javascript
var sumNumbers = function(root) {
  let res = [];
  function dfs(node, path) {
    if (!node) {
      return false;
    }
    path.push(node.val);
    if (!node.left && !node.right) {
      res.push(Number(path.join("")));
      return true;
    }
    node.left && dfs(node.left, [...path]);
    node.right && dfs(node.right, [...path]);
  }
  dfs(root, []);
  let answer = res.reduce((a, b) => a + b);
  return answer;
};
```
___

**Question:**

Find the number of islands in a grid.

![image](https://user-images.githubusercontent.com/30649150/204641606-8eeb52bb-467d-418e-9f02-3be2f8e4e17d.png)

**Output:** 3

```javascript
var numIslands = function(grid) {
    let rows = grid.length;
    let cols = grid[0].length;
    let res = 0;
    function dfs(r, c) {
        if (r < 0 || c < 0 || r >= rows || c >= cols || !grid[r][c] || grid[r][c] === '0') {
            return;
        }
        grid[r][c] = '0';
        dfs(r - 1, c);
        dfs(r + 1, c);
        dfs(r, c - 1);
        dfs(r, c + 1);
    }
    for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
            if (grid[r][c] === '1') {
                res++;
                dfs(r, c);
            }
        }
    }
    return res;
};
```
___
## Binary Search:

![Image](https://blog.penjee.com/wp-content/uploads/2015/04/binary-and-linear-search-animations.gif)

Find if target exists in array. You must write an algorithm with _**O(log n)**_ time complexity.
  
**Input:** nums = [-1,0,3,5,9,12], target = 9
  
**Output:** 4
  
**Explanation:** 9 exists in nums and its index is 4
  
  
```javascript
var search = function(nums, target) {
  let left = 0;
  let right = nums.length - 1;
  while (left <= right) {
    let mid = Math.floor((right + left) / 2);
    if (nums[mid] === target) {
      return mid;
    }
    if (nums[mid] > target) {
      right = mid - 1;
    } else {
      left = mid + 1;
    }
  }
  return -1;
};

```
  

___ 
## Graphs:

#### Vertex vs Edge
![image](https://user-images.githubusercontent.com/30649150/204603322-a7cc9c31-f8e6-4567-8a23-b07e4d121102.png)

#### Shortest Path:
  
Find the _shortest path_ from k to n
  
![image](https://user-images.githubusercontent.com/30649150/204414568-0f596aa8-a850-4463-9fb3-3ed3720709b7.png)
  
  
**Input:** times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2
  
**Output:** 2

#### Dijkstra (weighted)
  
<details>
  
```javascript
  var networkDelayTime = function (times, n, k) {

    
    // Our return value, how long did it take
    // to reach all nodes within the network from {k}
    let time_taken = 0;

    // A set so we don't visit the same node twice.
    const visited_set = new Set();

    const min_heap = new MinPriorityQueue();

    // An adjacency list, where we store 
    // Node -> [[Edge, Cost],[Edge, Cost]]
    const node_edge_cost = new Map();

    // Build the adjacency list.
    for (const [node, edge, cost] of times) {
        let edges = [];
        if (node_edge_cost.has(node)) {
            edges = node_edge_cost.get(node);
        }
        edges.push([edge, cost]);
        node_edge_cost.set(node, edges);
    }

    // We have been asked to start at {k}
    // So we enqueue {k} at the cost of 0, as of course
    // it costs nothing as we start here.
    min_heap.enqueue([k, 0], 0);

    while (min_heap.size()) {

        // Get the cheapest operation relative to {k}
        // Node and cost
        const [node, cost] = min_heap.dequeue().element;

        // Have we already been here? No loops today kiddo
        if (visited_set.has(node)) continue;

        // Set it. We don't want to come back here. 
        visited_set.add(node);

        // Did our distance increase?
        // If so, update it. If not, keep the same
        time_taken = Math.max(cost, time_taken);

        // Get the edges for this node (If any)
        const node_edges = node_edge_cost.get(node) || [];

        for (const [edge_node, edge_cost] of node_edges) {
            if (!visited_set.has(edge_node)) {
                
                // Add it to the queue, set the priority to the cost of the edge
                // So we only ever visit the cheapest edge.
                min_heap.enqueue([edge_node, edge_cost + cost], edge_cost + cost);
            }
        }
    }

    // Did we visit every node?
    // If not, we failed to spread the message across the network.
    // If so, return the time taken. 
    return visited_set.size === n ? time_taken : -1;
};

```

**Time Complexity:** O(E log V)
  
</details>
  
#### Bellman Ford
Works when there is **negative weight edge**. Slower than Dijkstra.


  
```javascript
var networkDelayTime = function(times, n, k) {
  let arr = new Array(n + 1).fill(Infinity);
  arr[k] = 0;
  for (let i = 0; i <= n; i++) {
    let temp = arr.slice();
    for (let [source, target, cost] of times) {
      if (temp[source] === Infinity) continue;
      temp[target] = Math.min(temp[target], temp[source] + cost);
    }
    arr = temp;
  }
  arr.shift();
  let res = Math.max(...arr);
  return res === Infinity ? -1 : res;
};
```
**Time Complexity:** O ( V ⋅ E )

___
  
#### All paths from Source to Target:
  
Find all possible paths from source to target. Return them in **any order**.
  
![image](https://user-images.githubusercontent.com/30649150/204597998-57d77c73-94a9-431d-a805-ecbed876be12.png)
  
**Input:** graph = [[1,2],[3],[3],[]]
  
**Output:** [[0,1,3],[0,2,3]]
  
**Explanation:** There are two paths: 0 -> 1 -> 3 and 0 -> 2 -> 3.


```javascript
var allPathsSourceTarget = function(graph) {
  let res = [];
  let target = graph.length - 1;
  function dfs(node, path) {
    path.push(node);
    if (node === target) {
      res.push(path);
      return;
    }

    let visiting = graph[node];
    for(let cur of visiting) {
      dfs(cur, [...path])
    }
  }

  dfs(0, []);
  return res;
};
```
  