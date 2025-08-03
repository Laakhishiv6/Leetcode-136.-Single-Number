# Leetcode-136.-Single-Number
# Description
Given a non-empty array of integers nums, every element appears twice except for one. Find that single one.

You must implement a solution with a linear runtime complexity and use only constant extra space.
# Solution
In the given problem we have been given an arrat of integer numbers and we have to find a number which appears only once . 

Eg : nums = [4,1,2,1,2]

In the given array 4 appears only once .

Hence , the number is 4

# Algorithm
1. Create an empty hash map freq to store number → frequency.
2.  Loop through nums and for each number val, do freq[val]++.
3.  After building the map, loop through each key-value pair in freq.
4.  Check if any number has frequency == 1.
5.  If yes, return that number immediately.
# Code
class Solution {
public:

    int singleNumber(vector<int>& nums) {
        unordered_map<int,int>freq;
        for(int val:nums){
            freq[val]++;
        }
        for(auto it:freq){
            if(it.second==1)
                return it.first;
        }
        return -1;

    }
};
# Complexity
Time Complexity – O(n)

🔸 Loop through the array once to build the frequency map → O(n).

🔸 Then loop through the map to find the element with frequency 1 → O(n) in the worst case.

🔸 So total time = O(n + n) = O(n).

Space Complexity – O(n)

🔸 An unordered map (freq) is used to store each unique number and its frequency.

🔸 In the worst case (all elements are unique), the map will hold n keys.

🔸 So auxiliary space used = O(n).
