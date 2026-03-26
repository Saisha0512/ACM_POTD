# Day 5 (26-03-2026)
(Levels completed : Beginner, Intermediate & Advanced)

## Beginner Level Question : Move Zeroes
Link : [https://leetcode.com/problems/move-zeroes/](https://leetcode.com/problems/move-zeroes/)

My Code : 
```cpp
class Solution {
public:
    void moveZeroes(vector<int>& nums) {
        int left = 0;

        for (int right = 0; right < nums.size(); right++) {
            if (nums[right] != 0) {
                swap(nums[right], nums[left]);
                left++;
            }
        }        
    }
};
```

My Submission : 
<img width="2879" height="1455" alt="image" src="https://github.com/user-attachments/assets/f84487f5-450d-4369-a413-bbb7aff87d0e" />


## Intermediate Level Question : Product of Array Except Self
Link : [https://leetcode.com/problems/product-of-array-except-self/](https://leetcode.com/problems/product-of-array-except-self/)

My Code : 
```cpp
class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) {
        int n = nums.size();
        vector<int> left(n, 1), right(n, 1);

        // Calculating the left prefix product : 
        for (int i = 1; i < n; i ++){
            left[i] = (left[i - 1] * nums[i - 1]);
        }

        // Calculating the right prefix product : 
        for (int i = n - 2; i >= 0; i --){
            right[i] = (right[i + 1] * nums[i + 1]);
        }

        // Calculating the ans vector : 
        for (int i = 0; i < n; i ++){
            left[i] *= right[i];
        }

        return left;
    }
};
```

My Submission : 
<img width="2879" height="1451" alt="image" src="https://github.com/user-attachments/assets/1bbdc94b-ca96-461b-be96-2ff57aac2c06" />


## Advanced Level Question : Sliding Window Maximum
Link : [https://leetcode.com/problems/sliding-window-maximum/](https://leetcode.com/problems/sliding-window-maximum/)

My Code : 
```cpp
class Solution {
public:
    vector<int> maxSlidingWindow(vector<int>& nums, int k) {
        int n = nums.size();
        deque<int> dq;
        vector<int> ans;
        ans.reserve(n - k + 1); 

        for (int i = 0; i < n; i++) {

            
            while (!dq.empty() && dq.front() <= i - k)
                dq.pop_front();

            
            while (!dq.empty() && nums[dq.back()] <= nums[i])
                dq.pop_back();

            dq.push_back(i);

          
            if (i >= k - 1)
                ans.push_back(nums[dq.front()]);
        }

        return ans;
    }
};
```

My Submission : 
<img width="2879" height="1452" alt="image" src="https://github.com/user-attachments/assets/354c1cb0-39c7-4227-87f0-68d9bad4a971" />
