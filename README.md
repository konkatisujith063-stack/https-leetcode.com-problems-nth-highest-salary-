# https-leetcode.com-problems-nth-highest-salary-
LeetCode 177 asks us to return the Nth highest salary from the Employee table. Using DISTINCT to remove duplicates, ORDER BY salary DESC to sort, and LIMIT N-1,1 to fetch the correct row, the function retrieves the desired salary or returns NULL if N exceeds available entries.
