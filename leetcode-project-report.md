# Project Leetcode

### Problem 1 [25 points]

#### Problem Information

Problem Name: *1137. N-th Tribonacci Number*

[https://leetcode.com/problems/n-th-tribonacci-number/submissions/1959165091](https://leetcode.com/problems/n-th-tribonacci-number/submissions/1959165091)

![Screenshot of successful submission](prob1.png)

~~~
class Solution {
    public int tribonacci(int n) {
        // Handle the base cases where the input is less than 3
        if (n == 0) return 0;
        if (n == 1 || n == 2) return 1;

        // Initialize variables to store the three most recentnumbers
        int t0 = 0, t1 = 1, t2 = 1;
        int tn = 0;

        // Iteratively calculate the next sequence value up to n
        for (int i = 3; i <= n; i++) {
            // The current sequence value is the sum of the previous three
            tn = t0 + t1 + t2;
            
            // Shift the window of the previous three values forward 
            t0 = t1;
            t1 = t2;
            t2 = tn;
        }

        return tn;
    }
}
~~~

#### Time Complexity

The algorithm utilizes a single for loop that iterates from 3 up to $n$. This means the loop executes exactly $n - 2$ times. Within the loop, the algorithm only performs constant time operations (additions and variable assignments). Therefore, the time taken will be $O(n)$

#### Space Complexity

The algorithm only allocates four primitive integer variables (t0, t1, t2, tn) to maintain the state of the sequence. It does not allocate any arrays, hash maps, or other data structures that scale with the size of the input $n$. Thus space complexity will be O(1)

----

### Problem 2 [25 points]

#### Problem Information

Problem Name: *1. Two Sum*

[https://leetcode.com/problems/two-sum/submissions/1959181857](https://leetcode.com/problems/two-sum/submissions/1959181857)

![Screenshot of successful submission](prob2.png)

~~~
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int[] twoSum(int[] nums, int target) {
        // Create a hash map
        Map<Integer, Integer> numMap = new HashMap<>();

        for (int i = 0; i < nums.length; i++) {
            // Calculate the complement needed to reach the target sum
            int complement = target - nums[i];

            // Check if the complement already exists 
            if (numMap.containsKey(complement)) {
                // If complement found return its index and the current index
                return new int[] { numMap.get(complement), i };
            }

            // If not found, add the current number and its index to the map for future checks
            numMap.put(nums[i], i);
        }

        // Return an empty array as fallback
        return new int[] {};
    }
}
~~~

#### Time Complexity

The list containing $n$ elements exactly once. Inside the loop, calculating the complement, looking it up in the hash map, and inserting an element into the hash map all take constant time. Therefore, the total time required is $O(n)$

#### Space Complexity

The extra space required depends entirely on the number of items stored in the hash map. Thus the space take $O(n)$

----

### Problem 3 [25 points]

#### Problem Information

Problem Name: *39. Combination Sum*

[https://leetcode.com/problems/combination-sum/submissions/1959204643](https://leetcode.com/problems/combination-sum/submissions/1959204643)

![Screenshot of successful submission](prob3.png)
~~~
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        // Create the final result list to store all valid combinations
        List<List<Integer>> result = new ArrayList<>();
        backtrack(result, new ArrayList<>(), candidates, target, 0);
        return result;
    }

    private void backtrack(List<List<Integer>> result, List<Integer> currentComb, int[] candidates, int remain, int start) {
        //If the remaining target is negative, the current combination exceeds the target
        if (remain < 0) {
            return; 
        }
        
        //  If the remaining target is exactly zero, a valid combination has been found
        if (remain == 0) {
            result.add(new ArrayList<>(currentComb));
            return;
        }

        // Iterate through the candidates starting from the 'start' index to avoid duplicate combinations
        for (int i = start; i < candidates.length; i++) {
            // Choose the current candidate by adding it to our ongoing combination
            currentComb.add(candidates[i]);
            
            // Explore further by recursively calling backtrack. 
  
            backtrack(result, currentComb, candidates, remain - candidates[i], i);
            
            // Remove the last chosen candidate to try the next potential number in the loop
            currentComb.remove(currentComb.size() - 1);
        }
    }
}
~~~
#### Time Complexity

The execution time is defined by the number of nodes in our recursive execution tree. The maximum depth of the recursion tree would be $T / M$ (Target/Minimum Value, also means maximum depth of the recursion tree). At each node in the tree, we can branch out up to $N$ times. Therefore, the number of nodes is loosely bounded by $O(N^{T/M})$. 

#### Space Complexity

 The maximum depth of the recursion call stack is determined by the maximum number of elements in a valid combination, which is $T / M$ in the worst-case scenario. The temporary currentComb list also stores at most $T / M$ elements at any given time. Therefore, the space complexity scales linearly with the maximum possible depth of the recursion tree.

----

### Problem 4 [10 points]

#### Problem Information

Problem Name: *406. Queue Reconstruction by Height*

[https://leetcode.com/problems/queue-reconstruction-by-height/submissions/1959375691](https://leetcode.com/problems/queue-reconstruction-by-height/submissions/1959375691)

![Screenshot of successful submission](prob4.png)

~~~
import java.util.Arrays;
import java.util.ArrayList;
import java.util.List;

class Solution {
    public int[][] reconstructQueue(int[][] people) {
        // Sort the array primarily by height in descending order
        Arrays.sort(people, (a, b) -> {
            if (a[0] == b[0]) {
                return a[1] - b[1]; 
            }
            return b[0] - a[0]; 
        });

        // Initialize a dynamic list to handle insertions at specific indices
        List<int[]> queue = new ArrayList<>();

        // Iterate through the sorted people array
        for (int[] person : people) {
            // Insert each person at the index corresponding to their k-value
            queue.add(person[1], person);
        }

        // Convert the dynamic list back into a 2D integer array for the final result
        return queue.toArray(new int[people.length][]);
    }
}
~~~

#### Time Complexity

Sorting the initial array requires $O(N \log N)$ operations. During each iteration, the ArrayList.add(index, element) operation takes $O(N)$ time in the worst-case scenario. Performing an $O(N)$ insertion $N$ times results in an $O(N^2)$ operation. Thus the final Time Complexity will be $O(N^2)$ 

#### Space Complexity

The intermediate ArrayList used to reconstruct the queue stores all $N$ elements, requiring $O(N)$ space. Java's Arrays.sort for arrays of objects utilizes TimSort under the hood, which requires up to $O(N)$ auxiliary space in the worst-case scenario. Both the list and the sorting overhead scale linearly with the input size. Thus total space complexity $O(N)$

----

### Problem 5 [10 points]

#### Problem Information

Problem Name: *f102. Binary Tree Level-order Traversal*

[https://leetcode.com/problems/binary-tree-level-order-traversal/submissions/1959398937](https://leetcode.com/problems/binary-tree-level-order-traversal/submissions/1959398937)

![Screenshot of successful submission](prob5.png)

~~~
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;
import java.util.Queue;

class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        // Initialize the final result list to store lists of values per level
        List<List<Integer>> result = new ArrayList<>();

        // Handle the edge case where the tree is entirely empty
        if (root == null) {
            return result;
        }

        // Utilize a queue to facilitate Breadth-First Search (BFS)
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);

        // Continue traversing as long as there are discovered nodes to process
        while (!queue.isEmpty()) {
            // Capture the number of nodes currently in the queue, representing the current level's width
            int levelSize = queue.size();
            
            // Initialize a list to hold the values of the nodes at the current level
            List<Integer> currentLevelValues = new ArrayList<>();

            // Process all nodes that belong exclusively to the current level
            for (int i = 0; i < levelSize; i++) {
                // Remove the node from the front of the queue
                TreeNode currentNode = queue.poll();
                
                // Record the node's value for the current level
                currentLevelValues.add(currentNode.val);

                // Enqueue the left child for the next level's processing if it exists
                if (currentNode.left != null) {
                    queue.offer(currentNode.left);
                }
                
                // Enqueue the right child for the next level's processing if it exists
                if (currentNode.right != null) {
                    queue.offer(currentNode.right);
                }
            }

            // Append the fully processed level to the final result
            result.add(currentLevelValues);
        }

        return result;
    }
}
~~~

#### Time Complexity

he algorithm visits every single node in the binary tree exactly once. During a visit, the node is dequeued, its value is added to a list, and its non-null children are enqueued. Since all of these inner operations take constant time, the overall time required is $O(N)$

#### Space Complexity

The primary consumer of extra memory is the queue used for BFS. The queue holds nodes level by level. At its peak memory usage, the queue will hold all the nodes of the widest level in the tree. In the worst-case scenario (a perfectly balanced full binary tree), the lowest level contains roughly $N/2$ nodes. Therefore, the maximum required space is O(N)

----

### Problem 6 [5 points]

#### Problem Information

Problem Name: 547. Number of Provinces

https://leetcode.com/problems/number-of-provinces/submissions/1959403624(https://leetcode.com/problems/number-of-provinces/submissions/1959403624)

![Screenshot of successful submission](prob6.png)
~~~
class Solution {
    public int findCircleNum(int[][] isConnected) {
        //total number of cities
        int n = isConnected.length;
        
        // Array to keep track of which cities we have already visited
        boolean[] visited = new boolean[n];
        int provinces = 0;

        // Iterate  every city
        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                provinces++;
                // Use DFS to visit all cities connected to this new province
                dfs(isConnected, visited, i);
            }
        }

        return provinces;
    }

    private void dfs(int[][] isConnected, boolean[] visited, int city) {
        // Mark the current city as visited
        visited[city] = true;

        // Check all potential neighboring cities
        for (int neighbor = 0; neighbor < isConnected.length; neighbor++) {
            // If there is a connection (1) and the neighbor hasn't been visited yet, visit it
            if (isConnected[city][neighbor] == 1 && !visited[neighbor]) {
                dfs(isConnected, visited, neighbor);
            }
        }
    }
}
~~~

#### Time Complexity

The main loop iterates through all $N$ cities.  Inside the DFS, we iterate through the entire row of length $N$ in the adjacency matrix to find neighbors. Because the visited array ensures that the DFS is called exactly once for each city, we end up checking every single cell in the $N \times N$ matrix exactly once across the entire execution of the program.

#### Space Complexity

We allocate a visited boolean array of size $N$, taking $O(N)$ space. Additionally, the DFS recursion stack can go as deep as $N$ in the worst-case scenario. Therefore, the space required scales linearly with the number of cities.

----

### Problem 7 [5 extra credit points]

#### Problem Information

Problem Name: 236. Lowest Common Ancestor of a Binary Tree

[https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/submissions/1959436119](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/submissions/1959436119)

![Screenshot of successful submission](prob7.png)

~~~
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode(int x) { val = x; }
 * }
 */
class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        // Base case: if the current node is null, we've reached a leaf's child If the current node is p or q, we've found one of the target nodes
        if (root == null || root == p || root == q) {
            return root;
        }

        // Search for p and q in the left subtree
        TreeNode left = lowestCommonAncestor(root.left, p, q);
        // Search right subtree
        TreeNode right = lowestCommonAncestor(root.right, p, q);

        // If both left and right are non-null, p and q are in different subtrees Thus, the current node is their lowest common ancestor
        if (left != null && right != null) {
            return root;
        }

        // If one side is null, it means both targets (or the LCA itself) were found in the other non-null subtree
        return left != null ? left : right;
    }
}
~~~

#### Time Complexity

The algorithm performs a post-order traversal of the tree. In the worst-case scenario, it must visit every single node once to locate both $p$ and $q$ or to confirm their positions. Since each node is visited exactly once and the work performed at each node  is constant, thus total time cost is O(N)

#### Space Complexity

The space complexity is determined by the maximum depth of the recursion stack, which corresponds to the height of the tree. In the worst-case scenario of a completely skewed tree (), the height of the tree is $N$. In a balanced tree, the space would be $O(\log N)$, Thus the space complexity is $O(N)$

----

### Problem 8 [5 extra credit points]

#### Problem Information

Problem Name: 120. Triangle

[https://leetcode.com/problems/triangle/submissions/1959434519](https://leetcode.com/problems/triangle/submissions/1959434519)

![Screenshot of successful submission](prob8.png)
~~~
import java.util.List;

class Solution {
    public int minimumTotal(List<List<Integer>> triangle) {
        int n = triangle.size();
        // Use a 1D array to store the minimum path sums
        int[] dp = new int[n];

        // Fill the array with the values from the bottom row
        for (int i = 0; i < n; i++) {
            dp[i] = triangle.get(n - 1).get(i);
        }

        // Start from the row above the bottom and work up to the top
        for (int row = n - 2; row >= 0; row--) {
            for (int i = 0; i <= row; i++) {
                // Current value + the smaller of the two neighbors below it
                dp[i] = triangle.get(row).get(i) + Math.min(dp[i], dp[i + 1]);
            }
        }

        // The top of the triangle now contains the final answer
        return dp[0];
    }
}
~~~
#### Time Complexity

The algorithm uses nested loops to visit every number in the triangle. In a triangle with $N$ rows, there are approximately $\frac{N^2}{2}$ elements. Since we perform a constant amount of work for each element, the time complexity is  $O(N^2)$

#### Space Complexity

This question created one extra 1D array named dp with a size equal to the number of rows $N$. Therefore, the extra space used grows linearly with the height of the triangle. Which is $O(N)$.

----

### Problem 9 [5 extra credit points]

#### Problem Information

Problem Name: 279. Perfect Squares

[https://leetcode.com/problems/perfect-squares/submissions/1959438879](https://leetcode.com/problems/perfect-squares/submissions/1959438879)

![Screenshot of successful submission](prob9.png)
~~~
import java.util.Arrays;

class Solution {
    public int numSquares(int n) {
        // Just create a big array to store the result for each number
        int[] dp = new int[n + 1];
        
        // Fill it with a large number first
        Arrays.fill(dp, n); 
        
        // Base case: 0 takes 0 squares
        dp[0] = 0;

        // Loop through every number from 1 to n
        for (int i = 1; i <= n; i++) {
            // Try every square number j*j that is less than or equal to i
            for (int j = 1; j * j <= i; j++) {
                // Keep the minimum count found so far
                dp[i] = Math.min(dp[i], dp[i - j * j] + 1);
            }
        }
        
        return dp[n];
    }
}
~~~

#### Time Complexity

 The outer loop runs $n$ times. For each $i$, the inner loop runs as many times as there are perfect squares less than $i$, which is approximately $\sqrt{i}$ times. Summing this up across all $i$ from 1 to $n$, the total number of operations is roughly proportional to $n \times \sqrt{n}$. Thus the time complexity will be $O(n \sqrt{n})$.

#### Space Complexity

The algorithm creates a single integer array of size $n + 1$ to store the minimum number of squares for every value up to $n$. No other significant data structures or recursive calls are used. Therefore, the memory usage grows linearly with the input $n$. Thus it will be $O(n)$.

----

### Problem 10 [5 extra credit points]

#### Problem Information

Problem Name: *fill me in*

[https://leetcode.com/problems/course-schedule/submissions/1959442401](https://leetcode.com/problems/course-schedule/submissions/1959442401)

![Screenshot of successful submission](prob10.png)

~~~
import java.util.*;

class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        // use an array to track how many prerequisites each course has
        int[] inDegree = new int[numCourses];
        List<List<Integer>> adj = new ArrayList<>();
        
        for (int i = 0; i < numCourses; i++) {
            adj.add(new ArrayList<>());
        }
        
        // Fill the graph and count prerequisites
        for (int[] pre : prerequisites) {
            int course = pre[0];
            int required = pre[1];
            adj.get(required).add(course);
            inDegree[course]++;
        }
        
        // Find courses with no prerequisites to start with
        Queue<Integer> canTake = new LinkedList<>();
        for (int i = 0; i < numCourses; i++) {
            if (inDegree[i] == 0) {
                canTake.add(i);
            }
        }
        
        int count = 0;
        // Keep taking courses that have no remaining prerequisites
        while (!canTake.isEmpty()) {
            int current = canTake.poll();
            count++;
            
            // "Remove" this course and update its dependent courses
            for (int neighbor : adj.get(current)) {
                inDegree[neighbor]--;
                // If the neighbor now has no prerequisites, it can be taken
                if (inDegree[neighbor] == 0) {
                    canTake.add(neighbor);
                }
            }
        }
        
        // If we took all courses, there was no cycle
        return count == numCourses;
    }
}
~~~

#### Time Complexity

 loop through all the prerequisites to build the adjacency list and count in-degrees, which takes $O(E)$. Then we loop through all courses to find the initial set of courses with zero prerequisites, taking $O(V)$. During the main loop, each course is added and removed from the queue exactly once, and each edge/prerequisite is checked exactly once. Thus the complexity O(V+E)

#### Space Complexity

The adjacency list stores all $E$ prerequisites, taking $O(E)$ space. The in-degree array and the queue both take up to $O(V)$ space. Therefore, the total auxiliary space scales linearly with both the number of courses and the number of prerequisites. Thus this space complexity will be O(V+E)


## Project Review

I used an AI to refine the code readability, speed, and comments. By completing these problems, I practiced identifying the most efficient "tool" for a given situation and analyzing its theoretical bounds. For the Triangle problem, we both utilized a bottom-up DP approach, but my partner initially used a 2D array for the DP table. We discussed how to optimize this to $O(n)$ space by using a 1D array. For Course Schedule, we compared DFS (cycle detection) versus BFS (Kahn’s algorithm). We agreed that Kahn's algorithm is more intuitive for "taking courses" sequentially. n this project, 