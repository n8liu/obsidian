Determine if a `9 x 9` Sudoku board is valid. Only the filled cells need to be validated **according to the following rules**:

1. Each row must contain the digits `1-9` without repetition.
2. Each column must contain the digits `1-9` without repetition.
3. Each of the nine `3 x 3` sub-boxes of the grid must contain the digits `1-9` without repetition.

**Note:**

- A Sudoku board (partially filled) could be valid but is not necessarily solvable.
- Only the filled cells need to be validated according to the mentioned rules.
```
class Solution:
    def isValidSudoku(self, board: List[List[str]]) -> bool:
        # sets is unique so if exists return false
        # O(n^2) time
        rows = [set() for _ in range(9)] # store values for each row, column, and boxes
        cols = [set() for _ in range(9)]
        boxes = [set() for _ in range(9)] # <- all hashsets

        for r in range(9): # most or all 2d array questions can only be solved in O(n^2)
            for c in range(9):
                val = board[r][c]
                if val == ".": # check if value is empty
                    continue

                if val in rows[r]: # check if already in a row set
                    return False
                rows[r].add(val)

                if val in cols[c]: # check if already in a col set
                    return False
                cols[c].add(val)

                box = (r // 3) * 3 + c // 3 # check if current number is valid inside the box
                if val in boxes[box]:
                    return False
                boxes[box].add(val)

        return True
```