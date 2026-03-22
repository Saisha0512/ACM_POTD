# Day 1 (22-03-2026)
(Levels completed : Beginner, Intermediate & Advanced)

## Beginner Level Question : Remove Duplicates from Sorted Array
Link : [https://leetcode.com/problems/remove-duplicates-from-sorted-array/](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)

My Code : 
```cpp
class Solution {
public:
    int removeDuplicates(vector<int>& nums) {
        int n = nums.size();
        int i = 1, j = 1;
        while (j < n){
            if (nums[j] != nums[i - 1]){
                swap(nums[j], nums[i ++]);
            }
   
            j ++;
        }

        return i;
    }
};
```

My Submission : 
<img width="2879" height="1455" alt="image" src="https://github.com/user-attachments/assets/9b06b761-34a4-4d3c-9760-5bb4e6cc3f16" />


## Intermediate Level Question : 3 Sum
Link : [https://leetcode.com/problems/3sum/](https://leetcode.com/problems/3sum/)

My Code : 
```cpp
class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        int n = nums.size();
        sort(nums.begin(), nums.end());
        vector<vector<int>> res;

        for (int i = 0; i < n - 2; i ++){
            // Avoiding duplicate solutions : 
            if (i > 0 && nums[i] == nums[i - 1]){
                continue;
            }

            int j = i + 1, k = n - 1;
            while (j < k){
                // Checking the sum : 
                if (nums[i] + nums[j] + nums[k] == 0){
                    res.push_back({nums[i], nums[j], nums[k]});
                    j ++;
                    k --;

                    while (j < k && nums[j] == nums[j - 1]){
                        j ++;
                    }
                    while (j < k && nums[k] == nums[k + 1]){
                        k --;
                    }
                }
                else if (nums[i] + nums[j] + nums[k] < 0){
                    j ++;
                }
                else {
                    k --;
                }
            }
        }

        return res;
    }
};
```

My Submission : 
<img width="2879" height="1452" alt="image" src="https://github.com/user-attachments/assets/3136995e-bd27-425b-a081-955d5b71c8e0" />


## Advanced Level Question : Trapping Rain Water
Link : [https://leetcode.com/problems/trapping-rain-water/](https://leetcode.com/problems/trapping-rain-water/)

My Code : 
```cpp
class Solution {
public:
    int trap(vector<int>& height) {
        int n = height.size();

        vector<int> lmax(n), rmax(n);
        // Calculating the left max for each index : 
        lmax[0] = height[0];
        for (int i = 1; i < n; i ++){
            lmax[i] = max(lmax[i - 1], height[i]);
        }

        // Calculating the right max for each index : 
        rmax[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i --){
            rmax[i] = max(rmax[i + 1], height[i]);
        }

        // Iterating over all the indexes to calculate the trapped water : 
        int water = 0;
        for (int i = 0; i < n; i ++){
            water += min(lmax[i], rmax[i]) - height[i];
        }

        return water;
    }
};
```

My Submission : 
<img width="2879" height="1456" alt="image" src="https://github.com/user-attachments/assets/41722237-05f2-4013-a7b8-a840ca3bcc31" />
