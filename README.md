# Smallest-Subtree-with-all-the-Deepest-Nodes

Given the root of a binary tree, the depth of each node is the shortest distance to the root.
Return the smallest subtree such that it contains all the deepest nodes in the original tree.
A node is called the deepest if it has the largest depth possible among any node in the entire tree.
The subtree of a node is a tree consisting of that node, plus the set of all descendants of that node.

class Solution:

    def subtreeWithAllDeepest(self, root: Optional[TreeNode]) -> Optional[TreeNode]:
        def dfs(node):
            if not node:
                return (0, None)
            ld, ln = dfs(node.left)
            rd, rn = dfs(node.right)
            if ld > rd:
                return (ld + 1, ln)
            elif rd > ld:
                return (rd + 1, rn)
            else:
                return (ld + 1, node)
        return dfs(root)[1]

        
