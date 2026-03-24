# Day 3 (24-03-2026)
(Levels completed : Beginner, Intermediate & Advanced)

## Beginner Level Question : Best Time to Buy and Sell Stock
Link : [https://leetcode.com/problems/best-time-to-buy-and-sell-stock/](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)

My Code : 
```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int n = prices.size();

        int maxProf = 0, lastBuy = prices[0];
        for (int i = 1; i < n; i ++){
            // If we sell the stock at the current price : 
            maxProf = max(maxProf, prices[i] - lastBuy);

            // We can buy the stock at the current price, only if it is less than any of the prices encountered till now : 
            lastBuy = min(lastBuy, prices[i]);
        }

        return maxProf;

        // TC : O(n)
        // SC : O(1)
    }
};
```

My Submission : 
<img width="2879" height="1452" alt="image" src="https://github.com/user-attachments/assets/ae1ea690-f7b4-451a-af9d-2b6409c487aa" />


## Intermediate Level Question : Sort Colors
Link : [https://leetcode.com/problems/sort-colors/](https://leetcode.com/problems/sort-colors/)

My Code : 
```cpp
class Solution {
public:
    void sortColors(vector<int>& nums) {
        int n = nums.size();

        int i = 0, j = 0, k = n - 1;
        while (j <= k){
            if (nums[j] == 0){
                swap(nums[i ++], nums[j ++]);
            }
            else if (nums[j] == 2){
                swap(nums[k --], nums[j]);
            }
            else {
                j ++;
            }
        }

        // TC : O(n)
        // SC : O(1)
    }
};
```

My Submission : 
<img width="2879" height="1454" alt="image" src="https://github.com/user-attachments/assets/f4565bd1-c38a-490b-a255-b11cada71a21" />


## Advanced Level Question : Largest Rectangle in Histogram
Link : [https://leetcode.com/problems/largest-rectangle-in-histogram/](https://leetcode.com/problems/largest-rectangle-in-histogram/)

My Code : 
```cpp
// OPTIMIZED APPROACH : 
class Solution {
public:
    int largestRectangleArea(vector<int>& heights) {
        heights.push_back(0);
        int n = heights.size();
        stack<int> s;
        int maxarea = 0;

        for (int i = 0; i < n; i ++){
            while (!s.empty() && heights[s.top()] >= heights[i]){
                int h = heights[s.top()];
                s.pop();
                int w = i - ((s.empty())? -1 : s.top()) - 1;
                maxarea = max(maxarea, h * w);
            }

            s.push(i);
        }

        return maxarea;
    }
};
```

My Submission : 
<img width="2879" height="1448" alt="image" src="https://github.com/user-attachments/assets/909bdbb5-9533-430f-bd3d-84022f5e7f86" />
