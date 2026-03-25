# Day 4 (25-03-2026)
(Levels completed : Beginner, Intermediate & Advanced)

## Beginner Level Question : Missing Number
Link : [https://leetcode.com/problems/missing-number/](https://leetcode.com/problems/missing-number/)

My Code : 
```cpp
class Solution {
public:
    int missingNumber(vector<int>& nums) {
        int n = nums.size();
        int res = 0;
        for (int i = 0; i <= n; i ++)   res ^= i;
        for (int num : nums)    res ^= num;

        return res;
    }
};
```

My Submission : 
<img width="2879" height="1448" alt="image" src="https://github.com/user-attachments/assets/6318e74b-6d1f-4d4f-aa75-7ec755c02186" />


## Intermediate Level Question : Two Sum II – Input Array Is Sorted
Link : [https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

My Code : 
```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        int n = numbers.size();
        unordered_map<int, int> m;
        for (int i = 0; i < n; i ++){
            if (m.find(target - numbers[i]) != m.end()){
                return {m[target - numbers[i]] + 1, i + 1};
            }

            m[numbers[i]] = i;
        }

        return {-1, -1};
    }
};
```

My Submission : 
<img width="2879" height="1446" alt="image" src="https://github.com/user-attachments/assets/90df6dce-d380-4185-a947-aa91165b3f5e" />


## Advanced Level Question : Count of Smaller Numbers After Self
Link : [https://leetcode.com/problems/count-of-smaller-numbers-after-self/](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)

My Code : 
```cpp
class Solution {
public:

    void merge(int left, int mid, int right, vector<pair<int, int>>& arr,vector<int>& count){
        vector<pair<int, int>> temp(right - left + 1);
        
        int i = left;
        int j = mid + 1;
        int k = 0;
        
        while(i <= mid && j <= right){
            if(arr[i].first <= arr[j].first){
                temp[k++] = arr[j++]; 
            }
            else{
                count[arr[i].second] += (right - j + 1);
                
                temp[k++] = arr[i++];
            }
        }
        
        while(i <= mid){
            temp[k++] = arr[i++];
        }
        
        while(j <= right){
            temp[k++] = arr[j++];
        }
        
        for(int l = left; l <= right; l++)
        arr[l] = temp[l - left];
        
    }
                
    void mergeSort(int left, int right, vector<pair<int, int>>& arr, vector<int>& count){
        if(left >= right){
            return;
        }

        int mid = left + (right - left) / 2;
        
        mergeSort(left, mid, arr, count);
        mergeSort(mid + 1, right, arr, count);
        
        merge(left, mid, right, arr, count);
    }
    
	vector<int> countSmaller(vector<int>& nums) {
        int n=nums.size();
	    vector<pair<int, int>> arr;
        
	    for(int i = 0; i < n; i++){
	        arr.push_back({nums[i], i});
	    }
	    
	    vector<int> count(n, 0);
	    
	    mergeSort(0, n - 1, arr, count);
	    
	    return count;
	}
};
```

My Submission : 
<img width="2879" height="1453" alt="image" src="https://github.com/user-attachments/assets/b26908f4-f8a3-48d1-9a9b-288f3d71471f" />
