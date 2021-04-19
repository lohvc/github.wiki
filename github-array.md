# 第189题目
## 方法1
`java`
`class Solution {`
    `public void rotate(int[] nums, int k) {`
        `for(int i=0;i<nums.length/2;i++){`
            `int temp = nums[i];`
            `nums[i]=nums[nums.length-i-1];`
            `nums[nums.length-i-1]=temp;`
        `}`
        `for(int i=0;i<(k%nums.length)/2;i++){`
            `int temp = nums[i];`
            `nums[i]=nums[k%nums.length-i-1];`
            `nums[k%nums.length-i-1]=temp;`
        `}`
        `for(int i=k%nums.length,j=0;i<(nums.length+k%nums.length)/2;i++,j++){`
            `int temp = nums[i];`
            `nums[i]=nums[nums.length-j-1];`
            `nums[nums.length-j-1]=temp;`
        `}`
    `}`
`}`
