---
tags:
  - 双指针
  - easy
date: 2026-03-16
练习次数: 1
---
# 题目

https://www.acwing.com/problem/content/description/2818/

给定一个长度为 n 的整数序列 a1,a2,…,an 以及一个长度为 m 的整数序列 b1,b2,…,bm。

请你判断 a 序列是否为 b 序列的子序列。

子序列指序列的一部分项按**原有次序排列**而得的序列，例如序列 {a1,a3,a5} 是序列 {a1,a2,a3,a4,a5} 的一个子序列。

#### 输入格式

第一行包含两个整数 n,m。

第二行包含 n 个整数，表示 a1,a2,…,an。

第三行包含 m 个整数，表示 b1,b2,…,bm。

#### 输出格式

如果 a 序列是 b 序列的子序列，输出一行 `Yes`。

否则，输出 `No`。

#### 数据范围

1≤n≤m≤$10^5$,  
$−10^9$≤ai,bi≤$10^9$

#### 输入样例：

```
3 5
1 3 5
1 2 3 4 5
```

#### 输出样例：

```
Yes
```

# 思路

# 代码
```c++
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10;
int a[N],b[N],n,m;

int main(){
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=m;i++) cin>>b[i];
    
    int j=1;
    for(int i=1;i<=m;i++){
        if(a[j] == b[i]){
            j++;
        }
    }
    
    if(j>n)
        cout<<"Yes"<<endl;
    else
        cout<<"No"<<endl;
}
```

# 关联题目

[[leetcode 1143.最长公共子序列]]：本题用双指针判断一个给定序列是否完整包含在另一个序列中；最长公共子序列则需要用 DP 寻找两者能共同保留的最长部分。若 LCS 长度等于待判断序列的长度，它就是另一个序列的子序列。
