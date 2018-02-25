[15. 3Sum](https://leetcode.com/problems/3sum/description/)

`class Solution {
    public void moveZeroes(int[] nums) {
        
        int index = 0;
        for (int i = 0; i < nums.length; i++) {
            if(nums[i] != 0) nums[index++] = nums[i];
        }
        
        while (index < nums.length) {
            nums[index++]= 0;
        }
        
    }
}`