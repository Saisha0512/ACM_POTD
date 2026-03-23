# Day 2 (23-03-2026)
(Levels completed : Beginner, Intermediate & Advanced)

## Beginner Level Question : 2 Sum
Link : [https://leetcode.com/problems/two-sum/](https://leetcode.com/problems/two-sum/)

My Code : 
```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        int n = nums.size();
        unordered_map<int, int> m;
        for (int i = 0; i < n; i ++){
            if (m.find(target - nums[i]) != m.end()){
                return {m[target - nums[i]], i};
            }

            m[nums[i]] = i;
        }

        return {-1, -1};
    }
};
```

My Submission : 
<img width="2879" height="1448" alt="image" src="https://github.com/user-attachments/assets/a93eb2ff-a95d-43b7-aef3-3ffd1b19859b" />


## Intermediate Level Question : Subarray Sum Equals K
Link : [https://leetcode.com/problems/subarray-sum-equals-k/description/](https://leetcode.com/problems/subarray-sum-equals-k/description/)

My Code : 
```cpp
class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {
        map<int, int> m;
        int prefix = 0, cnt = 0;
        m[0] = 1;
        for (int i = 0; i < nums.size(); i ++){
            prefix += nums[i];

            if (m.find(prefix - k) != m.end()){
                cnt += m[prefix - k];
            }
            m[prefix] ++;
        }
        return cnt;
    }
};
```

My Submission : 
<img width="2879" height="1453" alt="image" src="https://github.com/user-attachments/assets/7db61d5d-ff47-4c41-8c56-dd092a896b13" />


## Advanced Level Question : First Missing Positive
Link : [https://leetcode.com/problems/first-missing-positive/description/](https://leetcode.com/problems/first-missing-positive/description/)

My Code : 
```cpp
class Solution {
public:
    int firstMissingPositive(vector<int>& nums) {
        int n = nums.size();

        for (int i = 0; i < n; i++) {
            while (nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
                swap(nums[i], nums[nums[i] - 1]);
            }
        }

        for (int i = 0; i < n; i++) {
            if (nums[i] != i + 1) {
                return i + 1;
            }
        }

        return n + 1;
    }
};
```

My Submission : 
<img width="2879" height="1447" alt="image" src="https://github.com/user-attachments/assets/dcacd856-cf40-4023-be06-21c3d6288adc" />
