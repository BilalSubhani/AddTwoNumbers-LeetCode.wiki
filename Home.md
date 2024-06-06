# Welcome to the AddTwoNumbers-LeetCode wiki!

## Problem Statment <br>
You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order, and each of their nodes contains a single digit. Add the two numbers and return the sum as a linked list.

You may assume the two numbers do not contain any leading zero, except the number 0 itself.

 

### Example:

Input: l1 = [2,4,3], l2 = [5,6,4] <br>
Output: [7,0,8] <br>
Explanation: 342 + 465 = 807. 

### Constraints:

1. The number of nodes in each linked list is in the range [1, 100]. <br>
2. 0 <= Node.val <= 9 <br>
3. It is guaranteed that the list represents a number that does not have leading zeros. <br>

### Possible solutions:

1. This problem can be solved by inserting all the values of the linked lists into a vector/array. After adding both arrays, we can then insert the values at each index into a new linked list. 
2. By adding values at each index and storing it on a node of a new list, we can decrease the space and time complexity. 

### Output: 

1. <br>
![image](https://github.com/BilalSubhani/AddTwoNumbers-LeetCode/assets/139504369/9eb2e7dd-7d53-4a60-afc8-3a3952d69547)

2. <br> 
![image](https://github.com/BilalSubhani/AddTwoNumbers-LeetCode/assets/139504369/86de6665-034a-494e-a2d1-838e3aa74332)

### Run Time

![image](https://github.com/BilalSubhani/AddTwoNumbers-LeetCode/assets/139504369/82a4887f-29e7-44ef-ba29-cde3c6d768d8)
