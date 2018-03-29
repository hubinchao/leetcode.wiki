Welcome to the leetcode wiki!
2018.3.29 旋转数组
code c++
class Solution {
public:
    void rotate(vector<int>& nums, int k) {
         if ((k <= 0) || (nums.size() <= 1)) {
            return;
        }
        k %= nums.size();
        if (k > 0) {
            reverse(nums.begin(), nums.begin() + nums.size() - k);
            reverse(nums.end() - k, nums.end());
            reverse(nums.begin(), nums.end());
        }
    }
};

