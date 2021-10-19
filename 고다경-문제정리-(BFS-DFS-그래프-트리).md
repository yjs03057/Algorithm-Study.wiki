## 목차

* [백준 일곱난쟁이](#일곱-난쟁이)
* [백준 Z](#Z)
* [백준 용돈관리](#용돈-관리)
* [백준 곱셈](#곱셈)
* [백준 단어 나누기](#단어-나누기)

**BFS&DFS**
* [백준 바이러스](#바이러스)
* [백준 토마토](#토마토)
* [백준 촌수계산](#촌수계산)
* [백준 안전 영역](#안전-영역)
* [백준 효율적인 해킹](#효율적인-해킹)
* [백준 물통](#물통)
* [백준 그림](#그림)
* [백준 빙산](#빙산)
* [백준 숫자고르기](#숫자고르기)
* [백준 친구](#친구)
* [백준 돌다리](#돌다리)
* [백준 꽃길](#꽃길)
* [백준 연구소2](#연구소2)
* [백준 봄버맨](#봄버맨)
* [백준 서울 지하철 2호선](#서울-지하철-2호선)
* [백준 불](#불)
* [백준 미로 탐색](#미로-탐색)
* [백준 연구소](#연구소)
* [백준 중량제한](#중량제한)
* [백준 알고스팟](#알고스팟)
* [백준 DSLR](#DSLR)
* [백준 레이저 통신](#레이저-통신)
* [백준 성곽](#성곽)
* [백준 빵집](#빵집)
* [숨박꼭질4](#숨박꼭질4)
* [백준 트리](#트리)
* [백준 알파벳](#알파벳)
* [백준 소문난 칠공주](#소문난-칠공주)
* [백준 텀 프로젝트](#텀-프로젝트)
* [백준 등수 찾기](#등수-찾기)
* [백준 양 구출 작전](#양-구출-작전)
* [백준 벽 부수고 이동하기](#벽-부수고-이동하기)
* [백준 치즈](#치즈)

**그래프**
* [백준 별자리 만들기](#별자리-만들기)
* [백준 최소 스패닝 트리](#최소-스패닝-트리)
* [백준 ACM Craft](#ACM-Craft)
* [백준 여행 가자](#여행-가자)
* [백준 도시 분할 계획](#도시-분할-계획)
* [백준 최소비용 구하기](#최소비용-구하기)
* [백준 팀배분](#팀배분)
* [백준 우주신과의 교감](#우주신과의-교감)
* [백준 가장 가까운 공통 조상](#가장-가까운-공통-조상)
* [백준 트리](#트리)
* [백준 전단지 돌리기](#전단지-돌리기)
* [백준 문제집](#문제집)

**트리**
* [백준 트리와 쿼리](#트리와-쿼리)

**그리디 알고리즘**
* [백준 전구와 스위치](#전구와-스위치)
* [백준 저울](#저울)
* [백준 배](#배)
* [백준 PPAP](#PPAP)
* [백준 주식](#주식)
* [백준 센서](#센서)
* [백준 공항](#공항)
* [백준 택배](#택배)
* [백준 보석 도둑](#보석-도둑)
* [백준 크게 만들기](#크게-만들기)

**백트래킹**
* [백준 N-Queen](#N-Queen)
* [백준 사다리 조작](#사다리-조작)
* [백준 즐거운 단어](#즐거운-단어)


**혼합/기타**
* [백준 욕심쟁이 판다](#욕심쟁이-판다)
* [백준 찾기](#찾기)
* [백준 사회망 서비스(SNS)](#사회망-서비스(SNS))
* [백준 인터넷 연결](#인터넷-연결)

# **TIP**
* set: 정렬된 set
* unordered_set: 정렬되지 않은 set

-> 장점) set 알아서 중복 제거됨
-> 단점) index접근이 안 됨
* n 크기가 클 경우에, bool visited[n] -> 이게 더 효율적

# 일곱 난쟁이

### 문제
왕비를 피해 일곱 난쟁이들과 함께 평화롭게 생활하고 있던 백설공주에게 위기가 찾아왔다. 일과를 마치고 돌아온 난쟁이가 일곱 명이 아닌 아홉 명이었던 것이다.

아홉 명의 난쟁이는 모두 자신이 "백설 공주와 일곱 난쟁이"의 주인공이라고 주장했다. 뛰어난 수학적 직관력을 가지고 있던 백설공주는, 다행스럽게도 일곱 난쟁이의 키의 합이 100이 됨을 기억해 냈다.

아홉 난쟁이의 키가 주어졌을 때, 백설공주를 도와 일곱 난쟁이를 찾는 프로그램을 작성하시오.

### 입력
아홉 개의 줄에 걸쳐 난쟁이들의 키가 주어진다. 주어지는 키는 100을 넘지 않는 자연수이며, 아홉 난쟁이의 키는 모두 다르며, 가능한 정답이 여러 가지인 경우에는 아무거나 출력한다.

### 출력
일곱 난쟁이의 키를 오름차순으로 출력한다. 일곱 난쟁이를 찾을 수 없는 경우는 없다.

### Solution
* 난쟁이가 9명인데 7명의 키 합을 구해야 한다.
>  -> 2명이 무조건 빠져야 한다.
>  -> 2명이 빠지는 조합을 구하자.
> * For문을 돌려 2명이 빠지는 경우를 만들고, 그 외의 난쟁이들의 키만 합한다.
> * 정확히 100이 되면 종료, 그 외에는 계속 조합에 따른 경우의 수를 진행한다.
> * 원래 난쟁이 7명이 정해지면 sort하여 오름차순으로 정렬하여 출력한다. (sort를 편하게 하기 위해 vector에 넣었다.)

```c++
#include <iostream>
#include <string.h>
#include <vector>
#include <algorithm>

using namespace std;

int main() {

	int dwarves[9];
	int sum = 0;
	int a = -1;
	int b = -1;
	vector<int> ans;

	for (int i = 0; i < 9; i++) {
		cin >> dwarves[i];
	}

	for (int i = 0; i < 9; i++) {
		for (int j = i; j < 9; j++) {
			for (int k = 0; k < 9; k++) {
				if (k == i || k == j) {
					continue;
				}
				else {
					sum += dwarves[k];
				}
				
			}
			if (sum == 100) {
				a = i;
				b = j;
			}
			else {
				sum = 0;
			}
		}
	}

	for (int i = 0; i < 9; i++) {
		if (i == a || i == b) {
			continue;
		}
		else {
			ans.push_back(dwarves[i]);
		}
	}

	sort(ans.begin(), ans.end());
	for (int i = 0; i < ans.size(); i++) {
		cout << ans[i] << "\n";
	}

	return 0;
}
```

# Z

### 문제
한수는 2차원 배열 (항상 2^N * 2^N 크기이다)을 Z모양으로 탐색하려고 한다. 예를 들어, 2*2배열을 왼쪽 위칸, 오른쪽 위칸, 왼쪽 아래칸, 오른쪽 아래칸 순서대로 방문하면 Z모양이다.



만약, 2차원 배열의 크기가 2^N * 2^N라서 왼쪽 위에 있는 칸이 하나가 아니라면, 배열을 4등분 한 후에 (크기가 같은 2^(N-1)로) 재귀적으로 순서대로 방문한다.

다음 예는 2^2 * 2^2 크기의 배열을 방문한 순서이다.

N이 주어졌을 때, (r, c)를 몇 번째로 방문하는지 출력하는 프로그램을 작성하시오.

다음 그림은 N=3일 때의 예이다.

### 입력
첫째 줄에 N r c가 주어진다. N은 15보다 작거나 같은 자연수이고, r과 c는 0보다 크거나 같고, 2^N-1보다 작거나 같은 정수이다

### 출력
첫째 줄에 문제의 정답을 출력한다.

### Solution
* **분할정복**
* 탐색 순서
0 1
2 3

* 처음에는 수학적으로 풀어보려 했으나, 별다른 공식이 떠오르지 않았다.
* 이분탐색으로 풀면 된다는 힌트를 얻고, 다음과 같이 코드를 작성했다.


```c++
#include <iostream>
#include <cmath>

using namespace std;

int solution(int mid, int r, int c) {
	int ans = 0;

	while (mid >= 1) {
		mid = mid / 2;

		if (r < mid && c < mid) {//1사분면
			ans += 0;
		}
		else if (r < mid && c >= mid) { //2사분면
			ans += mid * mid * 1;
			c = c - mid;
		}
		else if (r >= mid && c < mid) { //3사분면
			ans += mid * mid * 2;
			r = r - mid;
		}
		else {//4사분면
			ans += mid * mid * 3;
			r = r - mid;
			c = c - mid;
		}
	}

	return ans;
}

int main() {

	int n, r, c;
	cin >> n >> r >> c;
	int mid = pow(2, n);
	int ans = 0;

	ans = solution(mid, r, c);

	cout << ans << endl;


	return 0;
}
```

# 용돈 관리

### 문제
현우는 용돈을 효율적으로 활용하기 위해 계획을 짜기로 하였다. 현우는 앞으로 N일 동안 자신이 사용할 금액을 계산하였고, 돈을 펑펑 쓰지 않기 위해 정확히 M번만 통장에서 돈을 빼서 쓰기로 하였다. 현우는 통장에서 K원을 인출하며, 통장에서 뺀 돈으로 하루를 보낼 수 있으면 그대로 사용하고, 모자라게 되면 남은 금액은 통장에 집어넣고 다시 K원을 인출한다. 다만 현우는 M이라는 숫자를 좋아하기 때문에, 정확히 M번을 맞추기 위해서 남은 금액이 그날 사용할 금액보다 많더라도 남은 금액은 통장에 집어넣고 다시 K원을 인출할 수 있다. 현우는 돈을 아끼기 위해 인출 금액 K를 최소화하기로 하였다. 현우가 필요한 최소 금액 K를 계산하는 프로그램을 작성하시오.

### 입력
1번째 줄에는 N과 M이 공백으로 주어진다. (1 ≤ N ≤ 100,000, 1 ≤ M ≤ N)

2번째 줄부터 총 N개의 줄에는 현우가 i번째 날에 이용할 금액이 주어진다. (1 ≤ 금액 ≤ 10000)

### 출력
첫 번째 줄에 현우가 통장에서 인출해야 할 최소 금액 K를 출력한다.

### Solution

* **이분탐색**
* 하루 인출 최소 금액: 1원으로 시작
* 하루 인출 최대 금액: 하루에 사용할 금액들의 합 (1번 인출해도 되기 때문.)

```c++
#include <iostream>

using namespace std;

int binarySearch(int min, int max) {

	int mid = (min + max) / 2;
	return mid;
}

int check(int n, int m, int* arr, int k) {
	int cnt = 1;
	int money = k;	//인출해서 갖고 있는 금액
	for (int i = 0; i < n; i++) {
		if (arr[i] > k) {
			return 0;	//증가해야 함.
		}

		if (arr[i] <= money) {
			//인출한 돈 내에서 사용 가능
			money -= arr[i];
		}
		else {
			//인출 해야함
			cnt++;
			money = k - arr[i];
		}
	}

	if (cnt <= m) {
		//k가 감소해야 함
		return 1;
	}
	else if (cnt > m) {
		//k가 증가해도 됨
		return 0;
	}

	return -1;
}

int main() {
	int n, m, k = 0;
	int dayMin = 1;
	int dayMax = 0;
	cin >> n >> m;

	int* arr = new int[n];
	for (int i = 0; i < n; i++) {
		cin >> arr[i];
		dayMax += arr[i];
	}
	
	int tmp = 0;
	int ans = 0;

	while (dayMin <= dayMax) {
		k = binarySearch(dayMin, dayMax);
		tmp = check(n, m, arr, k);
		if (tmp) {
			ans = k;	//감소시키는게 아닐 수 있으니 저장.
			dayMax = k-1;
		}
		else {
			dayMin = k + 1;
		}
	}

	cout << ans << endl;

	return 0;
}
```

# 곱셈

### 문제
자연수 A를 B번 곱한 수를 알고 싶다. 단 구하려는 수가 매우 커질 수 있으므로 이를 C로 나눈 나머지를 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 A, B, C가 빈 칸을 사이에 두고 순서대로 주어진다. A, B, C는 모두 2,147,483,647 이하의 자연수이다.

### 출력
첫째 줄에 A를 B번 곱한 수를 C로 나눈 나머지를 출력한다.

### Solution
* **큰 수 연산인듯 하지만 분할 정복**
* 분할하여 계산하는 것이었다.
* (ex1. b=4, 4 -> 2 -> 1, 1부터 제곱하여 리턴)
* (ex2. b=5, 5-1 =4 -> 2 -> 1, 5에서 -1을 해줬으니 리턴될 때 *a 해줘야 함/1부터 제곱하여 리턴)
* 범위를 넘어가지 않기 위해서 모듈러 할 수 있는 모든 곳에서 해줬다.
* long long과 long long int는 같은 것.

```c++
#include <iostream>

using namespace std;

long long int solution(long long int a, long long int b, long long int c) {

	int mid = 0;
	long long int ans = 0;

	if (b == 0) {
		return 1;
	}
	else if (b == 1) {
		return a % c;
	}
	else if(b % 2 > 0){	//홀수
		//b = b-1
		//a^b하고 리턴할때 a 한 번 더 곱해줌

		mid = (b-1);
		ans = solution(a, mid, c) * a;
		return ans % c;
	}
	else {	//짝수
		mid = b / 2;
		ans = solution(a, mid, c) % c;
		return (ans * ans) % c;
	}
}

int main() {

	//int 2147483647
	long long int a, b, c;
	cin >> a >> b >> c;

	long long int ans = solution(a,b,c);

	cout << ans % c;

	return 0;
}
```

# 단어 나누기

### 문제
알파벳 소문자로 이루어진 단어를 가지고 아래와 같은 과정을 해 보려고 한다.

먼저 단어에서 임의의 두 부분을 골라서 단어를 쪼갠다. 즉, 주어진 단어를 세 개의 더 작은 단어로 나누는 것이다. 각각은 적어도 길이가 1 이상인 단어여야 한다. 이제 이렇게 나눈 세 개의 작은 단어들을 앞뒤를 뒤집고, 이를 다시 원래의 순서대로 합친다.

예를 들어,

단어 : arrested
세 단어로 나누기 : ar / rest / ed
각각 뒤집기 : ra / tser / de
합치기 : ratserde
단어가 주어지면, 이렇게 만들 수 있는 단어 중에서 사전순으로 가장 앞서는 단어를 출력하는 프로그램을 작성하시오.

### 입력
첫째 줄에 영어 소문자로 된 단어가 주어진다. 길이는 3 이상 50 이하이다.

### 출력
첫째 줄에 구하고자 하는 단어를 출력하면 된다.

### Solution
* **구현, 브루트포스 알고리즘**
* 처음 접근한 방법) 첫 번째로 잘라낼 가장 작은 문자를 구하고, 두 번째로 잘라낼 가장 작은 문자를 구하기
* 이 땐, bbab가 예외 케이스임
* 그래서 첫 번째 잘라낼 곳과 두 번째 잘라낼 곳을 한꺼번에 구해야 함!

```c++
#include <iostream>
#include <string>
#include <algorithm>
#include <vector>

using namespace std;

int main() {

	string word;
	cin >> word;

	string one = "", two = "", three = "";
	vector<string> ans;

	for (int i = 0; i < word.size()-2; i++) {
		for (int j = i + 1; j < word.size()-1; j++) {
			one = word.substr(0, i+1);
			two = word.substr(i+1, j-i);
			three = word.substr(j+1);	


			reverse(one.begin(), one.end());
			reverse(two.begin(), two.end());
			reverse(three.begin(), three.end());

			ans.push_back(one+two+three);   //나올 수 있는 모든 답을 벡터에 넣고
		}
	}

	sort(ans.begin(), ans.end());  //소팅 후

	cout << ans[0] << endl;   //가장 작은 값을 답으로 출력


	return 0;
}
```





# 바이러스

### 문제
신종 바이러스인 웜 바이러스는 네트워크를 통해 전파된다. 한 컴퓨터가 웜 바이러스에 걸리면 그 컴퓨터와 네트워크 상에서 연결되어 있는 모든 컴퓨터는 웜 바이러스에 걸리게 된다.

예를 들어 7대의 컴퓨터가 <그림 1>과 같이 네트워크 상에서 연결되어 있다고 하자. 1번 컴퓨터가 웜 바이러스에 걸리면 웜 바이러스는 2번과 5번 컴퓨터를 거쳐 3번과 6번 컴퓨터까지 전파되어 2, 3, 5, 6 네 대의 컴퓨터는 웜 바이러스에 걸리게 된다. 하지만 4번과 7번 컴퓨터는 1번 컴퓨터와 네트워크상에서 연결되어 있지 않기 때문에 영향을 받지 않는다.

![](https://www.acmicpc.net/upload/images/zmMEZZ8ioN6rhCdHmcIT4a7.png)

어느 날 1번 컴퓨터가 웜 바이러스에 걸렸다. 컴퓨터의 수와 네트워크 상에서 서로 연결되어 있는 정보가 주어질 때, 1번 컴퓨터를 통해 웜 바이러스에 걸리게 되는 컴퓨터의 수를 출력하는 프로그램을 작성하시오.

### 입력
첫째 줄에는 컴퓨터의 수가 주어진다. 컴퓨터의 수는 100 이하이고 각 컴퓨터에는 1번 부터 차례대로 번호가 매겨진다. 둘째 줄에는 네트워크 상에서 직접 연결되어 있는 컴퓨터 쌍의 수가 주어진다. 이어서 그 수만큼 한 줄에 한 쌍씩 네트워크 상에서 직접 연결되어 있는 컴퓨터의 번호 쌍이 주어진다.

### 출력
1번 컴퓨터가 웜 바이러스에 걸렸을 때, 1번 컴퓨터를 통해 웜 바이러스에 걸리게 되는 컴퓨터의 수를 첫째 줄에 출력한다.

### Solution
* **BFS**로 풀었다.
* push, pop 순서를 맞추려고 처음엔 queue를 사용했지만, iterator find를 사용하기 위해서 vector로 변경하였다.

```c++
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int n,m;
int arr[101][101];
vector<int> v;
int BFS(int &ans){
    int num = v.front();
    vector<int>::iterator it;

    for(int i=1; i<=n; i++){
        if(arr[num][i] == 1 ){
            it = find(v.begin(), v.end(), i);
            if(it == v.end()) {
                v.push_back(i);
                ans += 1;
            }
            arr[i][num] = 0;
            arr[num][i] = 0;
        }
        else{
            continue;
        }
    }

    v.erase(v.begin());

    return 0;
}
int main(){
    cin>>n>>m;
    for(int i=0; i<=n; i++){
        fill_n(arr[i],101,0);
    }
    int a,b;
    for(int i=0; i<m; i++){
        cin>>a>>b;
        arr[a][b] = 1;
        arr[b][a] = 1;
    }
////////////입력끝////////////////////
    int ans=0;
    v.push_back(1);
    while(v.size() > 0){
        BFS(ans);
    }
    cout<< ans <<endl;

    return 0;
}
```

```java
package com.company;

import java.util.LinkedList;
import java.util.Queue;
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {
	// write your code here
        int ans=0;

        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int m = sc.nextInt();
        boolean[][] arr = new boolean[101][101];
        boolean[] visited = new boolean[101];

        int a,b;
        for(int i=0; i<m; i++){
            a = sc.nextInt();
            b = sc.nextInt();
            arr[a][b] = true;
            arr[b][a] = true;
        }

        int top;
        Queue<Integer> q = new LinkedList<>();
        q.add(1);
        visited[1] = true;

        while(!q.isEmpty()){
            top = q.peek();
            q.remove();
            for(int i=1; i<=n; i++){
                if(arr[top][i] && !visited[i]){
                    q.add(i);
                    visited[i] = true;
                    ans++;
                }
            }
        }

        System.out.println(ans);
    }
}

```

# 토마토

### 문제
철수의 토마토 농장에서는 토마토를 보관하는 큰 창고를 가지고 있다. 토마토는 아래의 그림과 같이 격자모양 상자의 칸에 하나씩 넣은 다음, 상자들을 수직으로 쌓아 올려서 창고에 보관한다.
![](https://www.acmicpc.net/upload/images/tomato.png)
창고에 보관되는 토마토들 중에는 잘 익은 것도 있지만, 아직 익지 않은 토마토들도 있을 수 있다. 보관 후 하루가 지나면, 익은 토마토들의 인접한 곳에 있는 익지 않은 토마토들은 익은 토마토의 영향을 받아 익게 된다. 하나의 토마토에 인접한 곳은 위, 아래, 왼쪽, 오른쪽, 앞, 뒤 여섯 방향에 있는 토마토를 의미한다. 대각선 방향에 있는 토마토들에게는 영향을 주지 못하며, 토마토가 혼자 저절로 익는 경우는 없다고 가정한다. 철수는 창고에 보관된 토마토들이 며칠이 지나면 다 익게 되는지 그 최소 일수를 알고 싶어 한다.

토마토를 창고에 보관하는 격자모양의 상자들의 크기와 익은 토마토들과 익지 않은 토마토들의 정보가 주어졌을 때, 며칠이 지나면 토마토들이 모두 익는지, 그 최소 일수를 구하는 프로그램을 작성하라. 단, 상자의 일부 칸에는 토마토가 들어있지 않을 수도 있다.

### 입력
첫 줄에는 상자의 크기를 나타내는 두 정수 M,N과 쌓아올려지는 상자의 수를 나타내는 H가 주어진다. M은 상자의 가로 칸의 수, N은 상자의 세로 칸의 수를 나타낸다. 단, 2 ≤ M ≤ 100, 2 ≤ N ≤ 100, 1 ≤ H ≤ 100 이다. 둘째 줄부터는 가장 밑의 상자부터 가장 위의 상자까지에 저장된 토마토들의 정보가 주어진다. 즉, 둘째 줄부터 N개의 줄에는 하나의 상자에 담긴 토마토의 정보가 주어진다. 각 줄에는 상자 가로줄에 들어있는 토마토들의 상태가 M개의 정수로 주어진다. 정수 1은 익은 토마토, 정수 0 은 익지 않은 토마토, 정수 -1은 토마토가 들어있지 않은 칸을 나타낸다. 이러한 N개의 줄이 H번 반복하여 주어진다.

### 출력
여러분은 토마토가 모두 익을 때까지 최소 며칠이 걸리는지를 계산해서 출력해야 한다. 만약, 저장될 때부터 모든 토마토가 익어있는 상태이면 0을 출력해야 하고, 토마토가 모두 익지는 못하는 상황이면 -1을 출력해야 한다.

### Solution
* **BFS**
* 처음엔 vector를 사용해서 h,n,m을 순차적으로 push_back해줬다.(따라서, pop_back도 세 번 해줘야 함.)
* => 시간초과
* queue안에 한꺼번에 넣는 방법을 알고, 수정했더니 시간초과가 나지 않았음.

```c++
#include <iostream>
#include <vector>
#include <queue>
using namespace std;
int tomato[102][102][102];  //tomato[h][n][m]
int visited[102][102][102];
int route[6][3] = {{-1,0,0},{1,0,0},{0,-1,0},{0,1,0},{0,0,-1},{0,0,1}};
int m,n,h;

int BFS(queue<vector<int>> q, int cntZero){
    //tomato[q[0]][q[1]][q[2]] == 1
    int ans=0;
    int x,y,z;
    if(q.empty()){
        //익은 토마토가 없는 경우 이므로.?
        return -1;
    }
    while(q.size() > 0 && cntZero > 0){
        for(int i=0; i<6; i++){
            z = q.front()[0]+route[i][0];
            x = q.front()[1]+route[i][1];
            y = q.front()[2]+route[i][2];
            if(z >= 1 && z<= h && x>=1 && x<=n && y>=1 && y<=m
               && tomato[z][x][y] == 0){
                //범위 안에 있는지 확인
                //토마토가 있는 경우
                tomato[z][x][y] = 1;
                visited[z][x][y] = visited[q.front()[0]][q.front()[1]][q.front()[2]] + 1;
                q.push({z,x,y});
                cntZero--;
                ans = max(ans,visited[z][x][y]);
            }
            else{
                continue;
            }
        }

        q.pop();
    }

    if(cntZero == 0){
        return ans;
    }
    else if(cntZero > 0){
        return -1;
    }
}
int main(){

    ios_base :: sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);

    queue<vector<int>> q;
    int cntZero = 0;
    cin>>m>>n>>h;
    for(int i=1; i<=h; i++){
        for(int j=1; j<=n; j++){
            for(int k=1; k<=m; k++){
                cin>>tomato[i][j][k];
                if(tomato[i][j][k] == 1){
                    q.push({i,j,k});
                }
                else if(tomato[i][j][k] == 0){
                    cntZero++;
                }
            }
        }
    }

    if(q.empty() && cntZero == 0 ){ //토마토가 아예 없는 경우
        cout<< -1 <<'\n';
    }
    else if(cntZero == 0){
        cout << 0 <<'\n';
    }
    else{
        cout<<BFS(q, cntZero)<<'\n';
    }

    return 0;
}
```

# 촌수계산

### 문제
우리 나라는 가족 혹은 친척들 사이의 관계를 촌수라는 단위로 표현하는 독특한 문화를 가지고 있다. 이러한 촌수는 다음과 같은 방식으로 계산된다. 기본적으로 부모와 자식 사이를 1촌으로 정의하고 이로부터 사람들 간의 촌수를 계산한다. 예를 들면 나와 아버지, 아버지와 할아버지는 각각 1촌으로 나와 할아버지는 2촌이 되고, 아버지 형제들과 할아버지는 1촌, 나와 아버지 형제들과는 3촌이 된다.

여러 사람들에 대한 부모 자식들 간의 관계가 주어졌을 때, 주어진 두 사람의 촌수를 계산하는 프로그램을 작성하시오.

### 입력
사람들은 1, 2, 3, …, n (1≤n≤100)의 연속된 번호로 각각 표시된다. 입력 파일의 첫째 줄에는 전체 사람의 수 n이 주어지고, 둘째 줄에는 촌수를 계산해야 하는 서로 다른 두 사람의 번호가 주어진다. 그리고 셋째 줄에는 부모 자식들 간의 관계의 개수 m이 주어진다. 넷째 줄부터는 부모 자식간의 관계를 나타내는 두 번호 x,y가 각 줄에 나온다. 이때 앞에 나오는 번호 x는 뒤에 나오는 정수 y의 부모 번호를 나타낸다.

각 사람의 부모는 최대 한 명만 주어진다.

### 출력
입력에서 요구한 두 사람의 촌수를 나타내는 정수를 출력한다. 어떤 경우에는 두 사람의 친척 관계가 전혀 없어 촌수를 계산할 수 없을 때가 있다. 이때에는 -1을 출력해야 한다.

### Solution
* **BFS**
* 부모와 자식 관계가 주어지기 때문에, BFS로 푸는게 맞다고 생각했다! (자식들을 먼저 다 살피는게 맞다고 생각함)

```c++
#include <iostream>
#include <queue>
using namespace std;
int arr[101][101];
int visited[101];
int n,person1,person2,m, x, y;

int BFS(queue<int> q){
    while(q.size()>0){
        for(int i=1; i<=n; i++){
            if(arr[q.front()][i] == 1){
                q.push(i);
                arr[q.front()][i] = 0;
                arr[i][q.front()] = 0;
                visited[i] = visited[q.front()]+1;
                if(i == person2){
                    return visited[person2];
                }
            }
        }
        q.pop();
    }

    if(visited[person2] == 0){
        return -1;
    }
    else{
        return visited[person2];
    }

}

int main(){
    queue<int> q;
    cin>> n >> person1 >> person2 >> m;
    for(int i=0; i<m; i++){
        cin>>x>>y;
        arr[x][y] = 1;
        arr[y][x] = 1;
    }

    q.push(person1);
    visited[person1] = 0;
    cout<<BFS(q)<<endl;

    return 0;
}
```

# 안전 영역

### 문제
재난방재청에서는 많은 비가 내리는 장마철에 대비해서 다음과 같은 일을 계획하고 있다. 먼저 어떤 지역의 높이 정보를 파악한다. 그 다음에 그 지역에 많은 비가 내렸을 때 물에 잠기지 않는 안전한 영역이 최대로 몇 개가 만들어 지는 지를 조사하려고 한다. 이때, 문제를 간단하게 하기 위하여, 장마철에 내리는 비의 양에 따라 일정한 높이 이하의 모든 지점은 물에 잠긴다고 가정한다.

어떤 지역의 높이 정보는 행과 열의 크기가 각각 N인 2차원 배열 형태로 주어지며 배열의 각 원소는 해당 지점의 높이를 표시하는 자연수이다. 예를 들어, 다음은 N=5인 지역의 높이 정보이다.
![](https://onlinejudgeimages.s3-ap-northeast-1.amazonaws.com/upload/images/w1.png)

이제 위와 같은 지역에 많은 비가 내려서 높이가 4 이하인 모든 지점이 물에 잠겼다고 하자. 이 경우에 물에 잠기는 지점을 회색으로 표시하면 다음과 같다.
![](https://onlinejudgeimages.s3-ap-northeast-1.amazonaws.com/upload/images/w2.png)

물에 잠기지 않는 안전한 영역이라 함은 물에 잠기지 않는 지점들이 위, 아래, 오른쪽 혹은 왼쪽으로 인접해 있으며 그 크기가 최대인 영역을 말한다. 위의 경우에서 물에 잠기지 않는 안전한 영역은 5개가 된다(꼭짓점으로만 붙어 있는 두 지점은 인접하지 않는다고 취급한다). 

또한 위와 같은 지역에서 높이가 6이하인 지점을 모두 잠기게 만드는 많은 비가 내리면 물에 잠기지 않는 안전한 영역은 아래 그림에서와 같이 네 개가 됨을 확인할 수 있다. 
![](https://onlinejudgeimages.s3-ap-northeast-1.amazonaws.com/upload/images/w4.png)

이와 같이 장마철에 내리는 비의 양에 따라서 물에 잠기지 않는 안전한 영역의 개수는 다르게 된다. 위의 예와 같은 지역에서 내리는 비의 양에 따른 모든 경우를 다 조사해 보면 물에 잠기지 않는 안전한 영역의 개수 중에서 최대인 경우는 5임을 알 수 있다. 

어떤 지역의 높이 정보가 주어졌을 때, 장마철에 물에 잠기지 않는 안전한 영역의 최대 개수를 계산하는 프로그램을 작성하시오. 

### 입력
첫째 줄에는 어떤 지역을 나타내는 2차원 배열의 행과 열의 개수를 나타내는 수 N이 입력된다. N은 2 이상 100 이하의 정수이다. 둘째 줄부터 N개의 각 줄에는 2차원 배열의 첫 번째 행부터 N번째 행까지 순서대로 한 행씩 높이 정보가 입력된다. 각 줄에는 각 행의 첫 번째 열부터 N번째 열까지 N개의 높이 정보를 나타내는 자연수가 빈 칸을 사이에 두고 입력된다. 높이는 1이상 100 이하의 정수이다.

### 출력
첫째 줄에 장마철에 물에 잠기지 않는 안전한 영역의 최대 개수를 출력한다.

### Solution
* **DFS**로 풀면 for문 안에 for문 안에 for문 안인데 그냥 짰음 허허허허허허

```c++
#include <iostream>
#include <queue>
using namespace std;
int arr[102][102];
int visited[102][102];
int route[4][2] = {{1,0},{0,1},{-1,0},{0,-1} };
int n;

int DFS(int height, int x, int y) {
    
    for (int i = 0; i < 4; i++) {
        if (arr[x + route[i][0]][y + route[i][1]] > height
            && visited[x + route[i][0]][y + route[i][1]] == 0) {
            visited[x + route[i][0]][y + route[i][1]] = 1;
            DFS(height, x + route[i][0], y + route[i][1]);
        }
    }
    
    return 1;
}

int main(){
    int maxheight = 0, result = 1, cnt = 0;
    cin >> n;
    for(int i=1; i<=n; i++){
        for(int j=1; j<=n; j++){
            cin>>arr[i][j];
            maxheight = max(maxheight,arr[i][j]);
        }
    }

    for(int i=1; i<maxheight; i++){
        for (int k = 0; k <= n; k++) {
            fill_n(visited[k], n + 1, 0);
        }
        cnt = 0;
        for (int x = 1; x <= n; x++) {
            for (int y = 1; y <= n; y++) {
                if (arr[x][y] > i && visited[x][y] == 0) {
                    visited[x][y] = 1;
                    DFS(i, x, y);
                    cnt++;
                }
            }
        }
        result = max(result, cnt);
    }

    cout << result << '\n';

    return 0;
}
```

# 효율적인 해킹

### 문제
해커 김지민은 잘 알려진 어느 회사를 해킹하려고 한다. 이 회사는 N개의 컴퓨터로 이루어져 있다. 김지민은 귀찮기 때문에, 한 번의 해킹으로 여러 개의 컴퓨터를 해킹 할 수 있는 컴퓨터를 해킹하려고 한다.

이 회사의 컴퓨터는 신뢰하는 관계와, 신뢰하지 않는 관계로 이루어져 있는데, A가 B를 신뢰하는 경우에는 B를 해킹하면, A도 해킹할 수 있다는 소리다.

이 회사의 컴퓨터의 신뢰하는 관계가 주어졌을 때, 한 번에 가장 많은 컴퓨터를 해킹할 수 있는 컴퓨터의 번호를 출력하는 프로그램을 작성하시오.

### 입력
첫째 줄에, N과 M이 들어온다. N은 10,000보다 작거나 같은 자연수, M은 100,000보다 작거나 같은 자연수이다. 둘째 줄부터 M개의 줄에 신뢰하는 관계가 A B와 같은 형식으로 들어오며, "A가 B를 신뢰한다"를 의미한다. 컴퓨터는 1번부터 N번까지 번호가 하나씩 매겨져 있다.

### 출력
첫째 줄에, 김지민이 한 번에 가장 많은 컴퓨터를 해킹할 수 있는 컴퓨터의 번호를 오름차순으로 출력한다.

### Solution
* **BFS**로 풀고싶은데 메모리초과
* 메모리초과가 나서 인접행렬->인접리스트 변경
* visited를 꼭 사용하자! 아니면 cycle에서 무한루프 돈다

```c++
#include <iostream>
#include <queue>
#include <vector>
#include <algorithm>
using namespace std;

int n, m, maxCnt = 0;
vector<int> arr[10001];
int visited[10001];
int ans[10001];

int BFS(queue<int>& q, int start) {
    int cntTmp = 0;

    while (q.size() > 0) {
        for (int i = 0; i < arr[q.front()].size(); i++) {
            if (visited[arr[q.front()][i]] == 0) { 
                q.push(arr[q.front()][i]);
                visited[arr[q.front()][i]] = 1;
                cntTmp++;
            }
        }
        q.pop();
    }

    ans[start] = cntTmp;
    maxCnt = max(maxCnt, cntTmp);

    return 0;
}

int main() {

    int x, y;
    queue<int> q;
    cin >> n >> m;

    for (int i = 0; i < m; i++) {
        cin >> x >> y;
        arr[y].push_back(x);
    }

    for (int i = 1; i <= n; i++) {
        fill_n(visited, 10001, 0);
        q.push(i);
        visited[i] = 1;
        BFS(q, i);
    }

    for (int i = 1; i <= n; i++) {
        if (maxCnt == ans[i]) {
            cout << i << ' ';

        }
    }

    return 0;
}
```

# 물통

### 문제
각각 부피가 A, B, C(1≤A, B, C≤200) 리터인 세 개의 물통이 있다. 처음에는 앞의 두 물통은 비어 있고, 세 번째 물통은 가득(C 리터) 차 있다. 이제 어떤 물통에 들어있는 물을 다른 물통으로 쏟아 부을 수 있는데, 이때에는 한 물통이 비거나, 다른 한 물통이 가득 찰 때까지 물을 부을 수 있다. 이 과정에서 손실되는 물은 없다고 가정한다.

이와 같은 과정을 거치다보면 세 번째 물통(용량이 C인)에 담겨있는 물의 양이 변할 수도 있다. 첫 번째 물통(용량이 A인)이 비어 있을 때, 세 번째 물통(용량이 C인)에 담겨있을 수 있는 물의 양을 모두 구해내는 프로그램을 작성하시오.

### 입력
첫째 줄에 세 정수 A, B, C가 주어진다.

### 출력
첫째 줄에 공백으로 구분하여 답을 출력한다. 각 용량은 오름차순으로 정렬한다.

### Solution
* **BFS**
* BFS적으로 생각해내기 힘들었다...

```c++
#include <iostream>
#include <queue>
#include <vector>
#include <algorithm>
using namespace std;
int A,B,C;
queue<pair<int,pair<int,int>>> q; //(a,(b,c))
vector<int> ans;
bool visited[201][201][201]; //같은 경우는 돌지 않게 하기 위해서
int main(){
    cin>>A>>B>>C;
    int a,b,c;
    q.push(make_pair(0,make_pair(0,C)));

    while(!q.empty()){

        //현재 물통의 물 양
        a = q.front().first;
        b = q.front().second.first;
        c = q.front().second.second;
        q.pop();

        if(visited[a][b][c]) continue;
        visited[a][b][c] = 1;

        if(a==0){
            ans.push_back(c);
        }

        //C->A
        if(a+c <= A){
            q.push(make_pair(a+c,make_pair(b,0)));
        }
        else{
            q.push(make_pair(A,make_pair(b,a+c-A)));
        }
        //C->B
        if(b+c <= B){
            q.push(make_pair(a,make_pair(b+c,0)));
        }
        else{
            q.push(make_pair(a,make_pair(B,b+c-B)));
        }
        //A->B
        if(b+a <= B){
            q.push(make_pair(0,make_pair(b+a,c)));
        }
        else{
            q.push(make_pair(a+b-B,make_pair(B,c)));
        }
        //A->C
        if(a+c <= C){
            q.push(make_pair(0,make_pair(b,a+c)));
        }
        else{
            q.push(make_pair(a+c-C,make_pair(b,C)));
        }
        //B->A
        if(a+b <= A){
            q.push(make_pair(a+b,make_pair(0,c)));
        }
        else{
            q.push(make_pair(A,make_pair(b+a-A,c)));
        }
        //B->C
        if(c+b <= C){
            q.push(make_pair(a,make_pair(0,b+c)));
        }
        else{
            q.push(make_pair(a,make_pair(b+c-C,C)));
        }
    }

    sort(ans.begin(),ans.end());
    for(int i=0; i<ans.size(); i++){
        cout<<ans[i]<<' ';
    }

    return 0;
}
```

# 그림

### 문제
어떤 큰 도화지에 그림이 그려져 있을 때, 그 그림의 개수와, 그 그림 중 넓이가 가장 넓은 것의 넓이를 출력하여라. 단, 그림이라는 것은 1로 연결된 것을 한 그림이라고 정의하자. 가로나 세로로 연결된 것은 연결이 된 것이고 대각선으로 연결이 된 것은 떨어진 그림이다. 그림의 넓이란 그림에 포함된 1의 개수이다.

### 입력
첫째 줄에 도화지의 세로 크기 n(1 ≤ n ≤ 500)과 가로 크기 m(1 ≤ m ≤ 500)이 차례로 주어진다. 두 번째 줄부터 n+1 줄 까지 그림의 정보가 주어진다. (단 그림의 정보는 0과 1이 공백을 두고 주어지며, 0은 색칠이 안된 부분, 1은 색칠이 된 부분을 의미한다)

### 출력
첫째 줄에는 그림의 개수, 둘째 줄에는 그 중 가장 넓은 그림의 넓이를 출력하여라. 단, 그림이 하나도 없는 경우에는 가장 넓은 그림의 넓이는 0이다.

### Solution
* **DFS**

```c++
#include <iostream>
#include <string.h>
using namespace std;
int n,m;
int paint[502][502];
int visited[502][502];
int route[4][2] = {{0,1},{1,0},{0,-1},{-1,0}};

int count(int x, int y){
    for(int i=0; i<4; i++){
        if(paint[x+route[i][0]][y+route[i][1]] == 1
           && visited[x+route[i][0]][y+route[i][1]]==0){
            visited[x+route[i][0]][y+route[i][1]] = 1;
            count(x+route[i][0], y+route[i][1]);
        }
    }

    return 1; //그림 하나 끝나면 리턴
}

int area(int x, int y){
    int result=1;

    for(int i=0; i<4; i++){
        if(paint[x+route[i][0]][y+route[i][1]] == 1
        && visited[x+route[i][0]][y+route[i][1]]==0){
            visited[x+route[i][0]][y+route[i][1]] = 1;
            result += area(x+route[i][0], y+route[i][1]); //영역 1 증가
        }
    }

    return result;
}

int main(){
    int max_count=0, max_area=0;

    cin>>n>>m;
    for(int i=1; i<=n; i++){
        for(int j=1; j<=m; j++){
            cin>>paint[i][j];
        }
    }

    //개수
    for(int i=1; i<=n; i++){
        for(int j=1; j<=m; j++){
            if(paint[i][j]==1 && visited[i][j]==0){
                visited[i][j] = 1;
                max_count += count(i,j); //그림 하나 끝나면 카운트 올라감
            }
        }
    }
    memset(visited, 0, sizeof(visited));

    //넓이
    for(int i=1; i<=n; i++){
        for(int j=1; j<=m; j++){
            if(paint[i][j]==1 && visited[i][j]==0){
                visited[i][j] = 1;
                max_area = max(max_area, area(i,j));
            }
        }
    }

    cout<<max_count<<'\n'<<max_area<<'\n';

    return 0;
}
```

# 빙산

### 문제
지구 온난화로 인하여 북극의 빙산이 녹고 있다. 빙산을 그림 1과 같이 2차원 배열에 표시한다고 하자. 빙산의 각 부분별 높이 정보는 배열의 각 칸에 양의 정수로 저장된다. 빙산 이외의 바다에 해당되는 칸에는 0이 저장된다. 그림 1에서 빈칸은 모두 0으로 채워져 있다고 생각한다.

![](https://www.acmicpc.net/upload/images/PKxZvV7MUcqRHIe.png)

그림 1. 행의 개수가 5이고 열의 개수가 7인 2차원 배열에 저장된 빙산의 높이 정보

빙산의 높이는 바닷물에 많이 접해있는 부분에서 더 빨리 줄어들기 때문에, 배열에서 빙산의 각 부분에 해당되는 칸에 있는 높이는 일년마다 그 칸에 동서남북 네 방향으로 붙어있는 0이 저장된 칸의 개수만큼 줄어든다. 단, 각 칸에 저장된 높이는 0보다 더 줄어들지 않는다. 바닷물은 호수처럼 빙산에 둘러싸여 있을 수도 있다. 따라서 그림 1의 빙산은 일년후에 그림 2와 같이 변형된다.

그림 3은 그림 1의 빙산이 2년 후에 변한 모습을 보여준다. 2차원 배열에서 동서남북 방향으로 붙어있는 칸들은 서로 연결되어 있다고 말한다. 따라서 그림 2의 빙산은 한 덩어리이지만, 그림 3의 빙산은 세 덩어리로 분리되어 있다.

![](https://www.acmicpc.net/upload/images/nlDR8UUcvmNppi.png)

한 덩어리의 빙산이 주어질 때, 이 빙산이 두 덩어리 이상으로 분리되는 최초의 시간(년)을 구하는 프로그램을 작성하시오. 그림 1의 빙산에 대해서는 2가 답이다. 만일 전부 다 녹을 때까지 두 덩어리 이상으로 분리되지 않으면 프로그램은 0을 출력한다.

### 입력
첫 줄에는 이차원 배열의 행의 개수와 열의 개수를 나타내는 두 정수 N과 M이 한 개의 빈칸을 사이에 두고 주어진다. N과 M은 3 이상 300 이하이다. 그 다음 N개의 줄에는 각 줄마다 배열의 각 행을 나타내는 M개의 정수가 한 개의 빈 칸을 사이에 두고 주어진다. 각 칸에 들어가는 값은 0 이상 10 이하이다. 배열에서 빙산이 차지하는 칸의 개수, 즉, 1 이상의 정수가 들어가는 칸의 개수는 10,000 개 이하이다. 배열의 첫 번째 행과 열, 마지막 행과 열에는 항상 0으로 채워진다.

### 출력
첫 줄에 빙산이 분리되는 최초의 시간(년)을 출력한다. 만일 빙산이 다 녹을 때까지 분리되지 않으면 0을 출력한다.

### Solution
* **DFS**
* 처음부터 두 덩이인 경우 확인
* 동서남북 다 돌아서 바다에 노출된 부분 갯수 세고, 1년이 지났을 시점에 한꺼번에 업데이트 해주어야 함.
* 내가 계속 6%에서 계속 틀린 이유: 삼항연산자 부분에서 arr[i][j] == 0 이러고 있었다...........

```c++
#include <iostream>
#include <string.h>
using namespace std;
int n,m;
int arr[302][302];
int visited[302][302];
int melted[302][302];
int dx[4] = {0,1,0,-1};
int dy[4] = {1,0,-1,0};
int NEWS(int x, int y){ //동서남북 확인
    int cnt = 0;
    for(int i=0; i<4; i++){
        if(arr[x+dx[i]][y+dy[i]] == 0
        && x+dx[i] >0 && x+dx[i]<=n
        && y+dy[i]>0 && y+dy[i] <=m){
            cnt++;
        }
    }
    return cnt;
}
int Check(int x, int y){
    int cnt=1;

    for(int i=0; i<4; i++){
        if(arr[x+dx[i]][y+dy[i]] > 0
           && visited[x+dx[i]][y+dy[i]] == 0){
            visited[x+dx[i]][y+dy[i]] = 1;
            cnt += Check(x+dx[i],y+dy[i]);
        }
    }

    return cnt;
}
int main(){
    int tmp;
    cin>>n>>m;
    for(int i=1; i<=n; i++){
        for(int j=1; j<=m; j++){
            cin>>arr[i][j];
        }
    }

    int ans=0, ice=0, zero=0;
    //처음부터 두 덩이인 경우
    for(int i=1; i<=n; i++){
        for(int j=1; j<=m; j++){
            if(arr[i][j] > 0 && visited[i][j] == 0){
                visited[i][j] = 1;
                tmp = Check(i,j);
                if(tmp > 0){  //빙산 영역 크기가 리턴되겠지
                    ice++;
                }
            }
            if(ice>1){
                cout<<0<<'\n';
                return 0;
            }
        }
    }

    //처음에 한 덩이인 경우
    ans=0;
    while(1){
        memset(visited,0,sizeof(visited));
        memset(melted,0,sizeof(melted));
        for(int i=1; i<=n; i++){
            for(int j=1; j<=m; j++){
                if(arr[i][j] != 0){
                    melted[i][j] = NEWS(i,j);
                }
            }
        }
        //동시간 melt
        for(int i=1; i<=n; i++){
            for(int j=1; j<=m; j++){
                if(melted[i][j] > 0){
                    arr[i][j] -= melted[i][j];
                    arr[i][j] < 0 ? arr[i][j] = 0 : arr[i][j];
                }
            }
        }
        ans++;
        ice=0;  //빙산 갯수
        for(int i=1; i<=n; i++){
            for(int j=1; j<=m; j++){
                if(arr[i][j] > 0 && visited[i][j] == 0){
                    visited[i][j] = 1;
                    tmp = Check(i,j);
                    if(tmp > 0){  //빙산 영역 크기가 리턴되겠지
                        ice++;
                    }
                }
                if(ice>1){  // 두 개로 분리될 경우
                    cout<<ans<<'\n';
                    return 0;
                }
            }
        }

        //다 녹으면 break
        zero=0;
        for(int i=1; i<=n; i++){
            for(int j=1; j<=m; j++){
                if(arr[i][j] == 0){
                    zero++;
                }
            }
        }
        if(zero == n*m){
            cout<<0<<'\n';
            return 0;
        }
    }

    return 0;
}
```

# 숫자고르기

### 문제
세로 두 줄, 가로로 N개의 칸으로 이루어진 표가 있다. 첫째 줄의 각 칸에는 정수 1, 2, …, N이 차례대로 들어 있고 둘째 줄의 각 칸에는 1이상 N이하인 정수가 들어 있다. 첫째 줄에서 숫자를 적절히 뽑으면, 그 뽑힌 정수들이 이루는 집합과, 뽑힌 정수들의 바로 밑의 둘째 줄에 들어있는 정수들이 이루는 집합이 일치한다. 이러한 조건을 만족시키도록 정수들을 뽑되, 최대로 많이 뽑는 방법을 찾는 프로그램을 작성하시오. 예를 들어, N=7인 경우 아래와 같이 표가 주어졌다고 하자.

![](https://www.acmicpc.net/upload/images/u5JZnfExdtFXjmR.png)

이 경우에는 첫째 줄에서 1, 3, 5를 뽑는 것이 답이다. 첫째 줄의 1, 3, 5밑에는 각각 3, 1, 5가 있으며 두 집합은 일치한다. 이때 집합의 크기는 3이다. 만약 첫째 줄에서 1과 3을 뽑으면, 이들 바로 밑에는 정수 3과 1이 있으므로 두 집합이 일치한다. 그러나, 이 경우에 뽑힌 정수의 개수는 최대가 아니므로 답이 될 수 없다.


### 입력
첫째 줄에는 N(1≤N≤100)을 나타내는 정수 하나가 주어진다. 그 다음 줄부터는 표의 둘째 줄에 들어가는 정수들이 순서대로 한 줄에 하나씩 입력된다.

### 출력
첫째 줄에 뽑힌 정수들의 개수를 출력하고, 그 다음 줄부터는 뽑힌 정수들을 작은 수부터 큰 수의 순서로 한 줄에 하나씩 출력한다.

### Solution
* **DFS**
* 고전적인 DFS 방식으로 도는데, 조합을 만들 수 있는 상태로 DFS에서 나왔느냐/아니냐에 따라 리턴 값을 다르게 했다.
* 이 때, 조합을 만들 수 있는 상태란, 시작으로 가져간 숫자가 value로 발견되는 경우이다. => '순환'
* 조합을 만들 수 있는 경우로 DFS에 나왔을 경우만 ans에 추가해주었다.
* 중복 값 제거, sort 후 출력

```c++
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
int n;
int arr[2][101];
vector<int> visited;
vector<int>::iterator it;
int start=0;
int DFS(int me){
    if(arr[1][me] == start){
        return 1;  //정상적으로 종료(조합 가능)
    }

    it = find(visited.begin(), visited.end(), arr[1][me]);
    if(it == visited.end()){
        visited.push_back(arr[1][me]);
        if(DFS(arr[1][me])) return 1;  //정상적으로 종료(조합 가능)
    }

    return 0;
}
int main(){
    cin>>n;
    vector<int> ans;
    for(int i=1; i<=n; i++){
        cin>>arr[1][i];
    }

    for(int i=1; i<=n; i++){
        visited.push_back(i);
        start = i; //조합에 꼭 포함되는 숫자 설정
        if(DFS(i)){
            for(int j=0; j<visited.size(); j++){
                it = find(ans.begin(), ans.end(), visited[j]);
                if(it == ans.end()) ans.push_back(visited[j]);
            }

        }
        visited.clear();
    }

    //계산 다 끝났다면
    cout<< ans.size()<<endl;
    sort(ans.begin(), ans.end());
    for(int i=0; i<ans.size(); i++){
        cout<<ans[i]<<endl;
    }

    return 0;
}
```


# 친구

### 문제
지민이는 세계에서 가장 유명한 사람이 누구인지 궁금해졌다. 가장 유명한 사람을 구하는 방법은 각 사람의 2-친구를 구하면 된다. 어떤 사람 A가 또다른 사람 B의 2-친구가 되기 위해선, 두 사람이 친구이거나, A와 친구이고, B와 친구인 C가 존재해야 된다. 여기서 가장 유명한 사람은 2-친구의 수가 가장 많은 사람이다. 가장 유명한 사람의 2-친구의 수를 출력하는 프로그램을 작성하시오.

A와 B가 친구면, B와 A도 친구이고, A와 A는 친구가 아니다.

### 입력
첫째 줄에 사람의 수 N이 주어진다. N은 50보다 작거나 같은 자연수이다. 둘째 줄부터 N개의 줄에 각 사람이 친구이면 Y, 아니면 N이 주어진다. (예제를 참고)

### 출력
첫째 줄에 가장 유명한 사람의 2-친구의 수를 출력한다.

### Solution1
* **DFS**
* visited, friends 둘 다 필요함

```c++
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
int n;
char arr[50][50];
vector<int> visited;
vector<int> friends;    //친구 저장
vector<int>::iterator it;
vector<int>::iterator it2;
int DFS(int me, int depth){
    if(depth == 2){ //2-친구니까
        return 0;
    }

    for(int i=0; i<n; i++){
        it = find(visited.begin(), visited.end(), i);
        if(arr[me][i]=='Y' && it == visited.end()){
            visited.push_back(i);
            it2 = find(friends.begin(), friends.end(), i);
            if(it2 == friends.end()){   //이미 친구로 등록되어 있지 않아야 추가
                friends.push_back(i);
            }
            DFS(i, depth+1);
            visited.pop_back();
        }

    }

    return friends.size();
}
int main(){
    int maxFriend = 0;
    cin>>n;
    for(int i=0; i<n; i++){
        for(int j=0; j<n; j++){
            cin>>arr[i][j];
        }
    }

    for(int i=0; i<n; i++) {
        visited.push_back(i);
        maxFriend = max(maxFriend, DFS(i, 0));
        visited.clear();
        friends.clear();
    }

    cout<< maxFriend<<endl;

    return 0;
}
```

# 돌다리

### 문제
동규와 주미는 일직선 상의 돌 다리 위에있다. 돌의 번호는 0 부터 100,000 까지 존재하고 동규는 N번 돌 위에, 주미는 M번 돌 위에 위치하고 있다. 동규는 주미가 너무 보고싶기 때문에 최대한 빨리 주미에게 가기 위해 A,B 만큼의 힘을 가진 스카이 콩콩을 가져왔다. 동규가 정한 다리를 건너는 규칙은 턴 방식인데, 한 턴에 이동할 수 있는 거리는 이러하다. 현 위치에서 +1칸, -1칸을 이동할 수 있고, 스카이 콩콩을 이용해 현 위치에서 A나 B만큼 좌우로 점프할 수 있으며, 순간적으로 힘을 모아 현 위치의 A배나 B배의 위치로 이동을 할 수 있다. 예를 들어 지금 동규가 7번 돌 위에 있고 스카이 콩콩의 힘이 8이면 그냥 점프를 해서 15번 돌에 갈 수도 있고, 순간적으로 힘을 모아 56번 돌에 갈 수도 있다는 것이다. 주어진 8가지의 방법 중 적절한 방법을 골라서 최대한 빨리 동규가 주미를 만날 수 있게 도와주자. 단, 이동 과정에서 100,000보다 크거나 0보다 작은 번호의 돌은 존재하지 않으므로 갈 수 없고, 같은 방법을 계속 사용해도 되며 항상 도달할 수 있는 케이스만 주어진다.

### 입력
입력의 첫 줄에 스카이 콩콩의 힘 A와 B, 그리고 동규의 현재위치 N, 주미의 현재 위치 N이 주어진다. (단,  2<=A,B<=30이고 0<=N,M<=100,000 )

### 출력
동규가 주미에게 도달하기 위한 최소한의 이동 횟수를 출력하라.

### Solution
* **BFS**
* int visited[100001]로 선언하고, cnt를 넣는 방법으로 풀었을 때 -> 25%에서 틀렸습니다.
* 왜?????????반례를 못 찾았다. 진짜 억울함.
* 내가 생각한 로직은 그대로인데 왜 아래와 같은 코드로 고쳤을 때 맞는 것인지 모르겠다.

```c++
#include <iostream>
#include <queue>
#include <cstring>
using namespace std;
bool visited[100001];
int main(){
    int A,B,N,M, currentN=0, cnt=0;
    queue<pair<int,int>> q;
    cin>>A>>B>>N>>M;

    q.push(make_pair(N,0));
    visited[N] = true;

    while(!q.empty()){
        currentN = q.front().first;
        cnt = q.front().second;
        q.pop();

        if(currentN == M){
            break;
        }

        //동규 위치+1
        if((currentN+1)<=100000 && currentN+1 >= 0){
            if(!visited[currentN + 1]){
                q.push(make_pair(currentN+1,cnt+1));
                visited[currentN+1] = true;
            }
        }

        //동규 위치-1
        if((currentN-1)<=100000 && currentN-1 >= 0){
            if(!visited[currentN - 1]){
                q.push(make_pair(currentN - 1,cnt+1));
                visited[currentN-1] = true;
            }
        }

        //동규 위치+A
        if((currentN+A)<=100000 && currentN+A >= 0){
            if(!visited[currentN + A]){
                q.push(make_pair(currentN+A,cnt+1));
                visited[currentN+A] = true;
            }
        }

        //동규 위치+B
        if((currentN+B)<=100000 && currentN+B >= 0){
            if(!visited[currentN + B]){
                q.push(make_pair(currentN+B,cnt+1));
                visited[currentN+B] = true;
            }
        }

        //동규 위치-A
        if((currentN-A)<=100000 && currentN-A >= 0){
            if(!visited[currentN - A]){
                q.push(make_pair(currentN-A,cnt+1));
                visited[currentN-A] = true;
            }
        }

        //동규 위치-B
        if((currentN-B)<=100000 && currentN-B >= 0){
            if(!visited[currentN - B]){
                q.push(make_pair(currentN-B, cnt+1));
                visited[currentN-B] = true;
            }
        }

        //동규 위치*A
        if(currentN*A<=100000  && currentN*A >= 0){
            if(!visited[currentN * A]){
                q.push(make_pair(currentN*A,cnt+1) );
                visited[currentN*A] = true;
            }
        }

        //동규 위치*B
        if(currentN*B<=100000 && currentN*B >= 0){
            if(!visited[currentN * B]){
                q.push(make_pair(currentN*B,cnt+1));
                visited[currentN*B] = true;
            }
        }
    }

    cout<<cnt<<endl;

    return 0;
}
```

# 꽃길

### 문제
2017년 4월 5일 식목일을 맞이한 진아는 나무를 심는 대신 하이테크관 앞 화단에 꽃을 심어 등교할 때 마다 꽃길을 걷고 싶었다.

진아가 가진 꽃의 씨앗은 꽃을 심고나면 정확히 1년후에 꽃이 피므로 진아는 다음해 식목일 부터 꽃길을 걸을 수 있다.

하지만 진아에게는 꽃의 씨앗이 세개밖에 없었으므로 세 개의 꽃이 하나도 죽지 않고 1년후에 꽃잎이 만개하길 원한다.

꽃밭은 N*N의 격자 모양이고 진아는 씨앗을 (1,1)~(N,N)의 지점 중 한곳에 심을 수 있다. 꽃의 씨앗은 그림 (a)처럼 심어지며 1년 후 꽃이 피면 그림 (b)모양이 된다.

![](https://onlinejudgeimages.s3-ap-northeast-1.amazonaws.com/problem/14620/1.png)

꽃을 심을 때는 주의할 점이있다. 어떤 씨앗이 꽃이 핀 뒤 다른 꽃잎(혹은 꽃술)과 닿게 될 경우 두 꽃 모두 죽어버린다. 또 화단 밖으로 꽃잎이 나가게 된다면 그 꽃은 죽어버리고 만다.

![](https://onlinejudgeimages.s3-ap-northeast-1.amazonaws.com/problem/14620/2.png)

그림(c)는 세 꽃이 정상적으로 핀 모양이고 그림(d)는 두 꽃이 죽어버린 모양이다.

하이테크 앞 화단의 대여 가격은 격자의 한 점마다 다르기 때문에 진아는 서로 다른 세 씨앗을 모두 꽃이 피게하면서 가장 싼 가격에 화단을 대여하고 싶다.

단 화단을 대여할 때는 꽃잎이 핀 모양을 기준으로 대여를 해야하므로 꽃 하나당 5평의 땅을 대여해야만 한다.

돈이 많지 않은 진아를 위하여 진아가 꽃을 심기 위해 필요한 최소비용을 구해주자!

### 입력
입력의 첫째 줄에 화단의 한 변의 길이 N(6≤N≤10)이 들어온다.

이후 N개의 줄에 N개씩 화단의 지점당 가격(0≤G≤200)이 주어진다.

### 출력
꽃을 심기 위한 최소 비용을 출력한다.

### Solution
* 아직 푸는 중
* DFS , 꽃을 심을 수 있는지 확인하는 함수, 꽃을 심는 함수, 꽃을 다시 뽑는(?)함수
* 아래 코드 시간초과

```c++
#include <iostream>
#include <algorithm>
using namespace std;
int n, ans=987654321;
int garden[12][12];
bool visited[12][12]= {false};
int route[4][2] = {{0,1}, {0,-1}, {1,0}, {-1,0}};
int NEWS(int x, int y){ //동서남북 확인
    int dx=0, dy=0;
    for(int i=0; i<4; i++){
        dx = x+route[i][0];
        dy = y+route[i][1];
        if(dx>=1 && dx<=n && dy>=1 && dy<=n){
            if(visited[dx][dy]) {
                return -1;
            }
        }
        else{
            return -1;
        }
    }
    //아무일 없이 나오면 꽃 필 수 있음
    return 1;
}
int blooming (int x, int y){    //꽃을 피우는 함수
    int dx=0, dy=0, area=0;
    area += garden[x][y];
    visited[x][y] = true;
    for(int i=0; i<4; i++){
        dx = x+route[i][0];
        dy = y+route[i][1];
        visited[dx][dy] = true;
        area += garden[dx][dy]; //가격
    }
    return area;
}
int unbloom(int x, int y){  //뒤로가기
    int dx=0, dy=0;
    visited[x][y] = false;
    for(int i=0; i<4; i++){
        dx = x+route[i][0];
        dy = y+route[i][1];
        visited[dx][dy] = false;
    }
    return 0;
}

int DFS(int cnt, int price){
    if(cnt == 3){
        ans = min(ans, price);
        return 0; //여기서 리턴을 안 해주는 멍청한 짓을 해서 계속 시간초과가 났었다는 ...ㅠㅠㅠ
    }

    for(int i=2; i<n; i++){
        for(int j=2; j<n; j++){
            if(visited[i][j]) continue;
            if(NEWS(i,j)==1){
                //꽃을 피울 수 있다면 꽃을 피우기
                DFS(cnt+1, price + blooming(i,j));
                //피웠던 꽃 없애기
                unbloom(i,j);
            }
        }
    }

    return 0;
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL); cout.tie(NULL);
    cin>>n;
    for(int i=1; i<=n; i++){
        for(int j=1; j<=n; j++){
            cin>>garden[i][j];
        }
    }

    DFS(0,0);
    cout<< ans<<endl;

    return 0;
}
```


# 연구소2

### 문제
인체에 치명적인 바이러스를 연구하던 연구소에 승원이가 침입했고, 바이러스를 유출하려고 한다. 승원이는 연구소의 특정 위치에 바이러스 M개를 놓을 것이고, 승원이의 신호와 동시에 바이러스는 퍼지게 된다.

연구소는 크기가 N×N인 정사각형으로 나타낼 수 있으며, 정사각형은 1×1 크기의 정사각형으로 나누어져 있다. 연구소는 빈 칸, 벽으로 이루어져 있으며, 벽은 칸 하나를 가득 차지한다.

일부 빈 칸은 바이러스를 놓을 수 있는 칸이다. 바이러스는 상하좌우로 인접한 모든 빈 칸으로 동시에 복제되며, 1초가 걸린다.

예를 들어, 아래와 같이 연구소가 생긴 경우를 살펴보자. 0은 빈 칸, 1은 벽, 2는 바이러스를 놓을 수 있는 칸이다.

```
2 0 0 0 1 1 0
0 0 1 0 1 2 0
0 1 1 0 1 0 0
0 1 0 0 0 0 0
0 0 0 2 0 1 1
0 1 0 0 0 0 0
2 1 0 0 0 0 2
```
M = 3이고, 바이러스를 아래와 같이 놓은 경우 6초면 모든 칸에 바이러스를 퍼뜨릴 수 있다. 벽은 -, 바이러스를 놓은 위치는 0, 빈 칸은 바이러스가 퍼지는 시간으로 표시했다.

```
6 6 5 4 - - 2
5 6 - 3 - 0 1
4 - - 2 - 1 2
3 - 2 1 2 2 3
2 2 1 0 1 - -
1 - 2 1 2 3 4
0 - 3 2 3 4 5
```
시간이 최소가 되는 방법은 아래와 같고, 5초만에 모든 칸에 바이러스를 퍼뜨릴 수 있다.

```
0 1 2 3 - - 2
1 2 - 3 - 0 1
2 - - 2 - 1 2
3 - 2 1 2 2 3
3 2 1 0 1 - -
4 - 2 1 2 3 4
5 - 3 2 3 4 5
```

연구소의 상태가 주어졌을 때, 모든 빈 칸에 바이러스를 퍼뜨리는 최소 시간을 구해보자.

### 입력
첫째 줄에 연구소의 크기 N(5 ≤ N ≤ 50), 놓을 수 있는 바이러스의 개수 M(1 ≤ M ≤ 10)이 주어진다.

둘째 줄부터 N개의 줄에 연구소의 상태가 주어진다. 0은 빈 칸, 1은 벽, 2는 바이러스를 놓을 수 있는 칸이다. 2의 개수는 M보다 크거나 같고, 10보다 작거나 같은 자연수이다.

### 출력
연구소의 모든 빈 칸에 바이러스가 있게 되는 최소 시간을 출력한다. 바이러스를 어떻게 놓아도 모든 빈 칸에 바이러스를 퍼뜨릴 수 없는 경우에는 -1을 출력한다.

### Solution
* **DFS&BFS**
* DFS는 바이러스를 심을 위치 조합을 찾는 데 사용하였다.
* 바이러스가 퍼지는 것은 BFS로 짰다.

```c++
#include <iostream>
#include <vector>
#include <cstring>
#include <queue>
#include <algorithm>
using namespace std;
int n,m, ans=987654321;
int arr[52][52];    //입력으로 주어지는
int lab[52][52];
int route[4][2]={{0,1},{1,0},{0,-1},{-1,0}};
vector<pair<int,int>> virus;
vector<pair<int,int>> virus_pos;
queue<pair<int,int>> q;
bool check(){   //연구소에 바이러스가 다 퍼졌는지 확인
    for(int i=1; i<=n; i++){
        for(int j=1; j<=n; j++){
            if((arr[i][j] == 0||arr[i][j] == 2) && lab[i][j]==-1) return false;
        }
    }
    return true;
}
int update(){   //바이러스 퍼지는 함수
    int x,y,dx, dy, time=0;
    while (!q.empty()){
        x = q.front().first;
        y = q.front().second;
        q.pop();
        for(int i=0; i<4; i++){
            dx = x+route[i][0];
            dy = y+route[i][1];
            if(dx<1 || dx>n || dy<1 || dy>n) continue;
            if((arr[dx][dy] == 0||arr[dx][dy] == 2) && lab[dx][dy]==-1){
                lab[dx][dy] = lab[x][y]+1;
                time = max(time, lab[dx][dy]);
                q.push(make_pair(dx,dy));
            }
        }
    }

    if(!check()) return 987654321;
    return time;
}

int DFS(int cnt, int index){ //바이러스 위치 조합
    if(cnt==m){
        for(int v=0; v<m; v++){
            lab[virus[v].first][virus[v].second] = 0;
            q.push(make_pair(virus[v].first,virus[v].second));
        }
        ans = min(ans,update());
        return 0;
    }

    for(int i=index; i<virus_pos.size(); i++){
        virus.push_back(make_pair(virus_pos[i].first, virus_pos[i].second));
        DFS(cnt+1, i+1);
        memset(lab,-1,sizeof(lab));
        virus.pop_back();
    }

    return 0;
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL); cout.tie(NULL);

    cin>>n>>m;
    for(int i=1; i<=n; i++){
        for(int j=1; j<=n; j++){
            cin>>arr[i][j];
            if(arr[i][j] == 2){
                virus_pos.push_back(make_pair(i,j));
            }
        }
    }

    memset(lab,-1,sizeof(lab));
    DFS(0,0);
    if(ans==987654321){
        cout<<-1;
    }
    else{
        cout<<ans;
    }

    return 0;
}
```



# 봄버맨

### 문제
봄버맨은 크기가 R×C인 직사각형 격자판 위에서 살고 있다. 격자의 각 칸은 비어있거나 폭탄이 들어있다.

폭탄이 있는 칸은 3초가 지난 후에 폭발하고, 폭탄이 폭발한 이후에는 폭탄이 있던 칸이 파괴되어 빈 칸이 되며, 인접한 네 칸도 함께 파괴된다. 즉, 폭탄이 있던 칸이 (i, j)인 경우에 (i+1, j), (i-1, j), (i, j+1), (i, j-1)도 함께 파괴된다. 만약, 폭탄이 폭발했을 때, 인접한 칸에 폭탄이 있는 경우에는 인접한 폭탄은 폭발 없이 파괴된다. 따라서, 연쇄 반응은 없다.

봄버맨은 폭탄에 면역력을 가지고 있어서, 격자판의 모든 칸을 자유롭게 이동할 수 있다. 봄버맨은 다음과 같이 행동한다.

가장 처음에 봄버맨은 일부 칸에 폭탄을 설치해 놓는다. 모든 폭탄이 설치된 시간은 같다.
다음 1초 동안 봄버맨은 아무것도 하지 않는다.
다음 1초 동안 폭탄이 설치되어 있지 않은 모든 칸에 폭탄을 설치한다. 즉, 모든 칸은 폭탄을 가지고 있게 된다. 폭탄은 모두 동시에 설치했다고 가정한다.
1초가 지난 후에 3초 전에 설치된 폭탄이 모두 폭발한다.
3과 4를 반복한다.
폭탄을 설치해놓은 초기 상태가 주어졌을 때, N초가 흐른 후의 격자판 상태를 구하려고 한다.

예를 들어, 초기 상태가 아래와 같은 경우를 보자.
...
.O.
...

1초가 지난 후에는 아무 일도 벌어지지 않기 때문에, 위와 같다고 볼 수 있다. 1초가 더 흐른 후에 격자판의 상태는 아래와 같아진다.
OOO
OOO
OOO

1초가 지난 후엔 가운데에 있는 폭탄이 폭발해 가운데 칸과 인접한 네 칸이 빈 칸이 된다.
O.O
...
O.O

### 입력
첫째 줄에 R, C, N (1 ≤ R, C, N ≤ 200)이 주어진다. 둘째 줄부터 R개의 줄에 격자판의 초기 상태가 주어진다. 빈 칸은 '.'로, 폭탄은 'O'로 주어진다.

### 출력
총 R개의 줄에 N초가 지난 후의 격자판 상태를 출력한다.

### Solution
* **BFS**
* 출력 시에, 숫자 0이 아닌 알파벳 O로 해야함. 0으로 했다가 틀렸었음.

```c++
#include <iostream>
#include <cstring>
using namespace std;
int r,c,n;
int area[202][202];
bool visited[202][202]; //동시 업데이트를 위해 사용
void BFS(int x, int y){
    visited[x][y] = true; //터짐
    visited[x][y+1] = true;
    visited[x][y-1] = true;
    visited[x+1][y] = true;
    visited[x-1][y] = true;
}
int Timer(int sec){
    if(sec==n){
        return 0;
    }

    memset(visited, false, sizeof(visited));
    for(int i=1; i<=r; i++){
        for(int j=1; j<=c; j++){
            area[i][j] = area[i][j]+1; //+1초
            if(area[i][j]==3){
                BFS(i,j);   //상하좌우 터짐
            }
        }
    }

    //동시에 터진 자리 업데이트
    for(int i=1; i<=r; i++){
        for(int j=1; j<=c; j++){
           if(visited[i][j]){
               area[i][j] = -1;
           }
        }
    }

    Timer(sec+1);

    return 0;
}
int main(){
    cin>>r>>c>>n;
    char tmp;
    for(int i=1; i<=r; i++){
        for(int j=1; j<=c; j++){
            cin>>tmp;
            tmp=='.'?area[i][j]=-1:area[i][j]=1;
        }
    }

    Timer(1);

    for(int i=1; i<=r; i++){
        for(int j=1; j<=c; j++){
            if(area[i][j]==-1){ //빈 상태
                cout<<'.';
            }
            else{
                cout<<'O';
            }
        }
        cout<<endl;
    }

    return 0;
}
```


# 서울 지하철 2호선

### 문제
서울 지하철 2호선은 다음과 같이 생겼다.

![](https://upload.acmicpc.net/c7f4e70a-f1d0-4f11-8eb1-91a3baedc002/-/preview/)

지하철 2호선에는 51개의 역이 있고, 역과 역 사이를 연결하는 구간이 51개 있다. 즉, 정점이 51개이고, 양방향 간선이 51개인 그래프로 나타낼 수 있다. 2호선은 순환선 1개와 2개의 지선으로 이루어져 있다. 한 역에서 출발해서 계속 가면 다시 출발한 역으로 돌아올 수 있는 노선을 순환선이라고 한다. 지선은 순환선에 속하는 한 역에서 시작하는 트리 형태의 노선이다.

두 역(정점) 사이의 거리는 지나야 하는 구간(간선)의 개수이다. 역 A와 순환선 사이의 거리는 A와 순환선에 속하는 역 사이의 거리 중 최솟값이다.

지하철 2호선과 같은 형태의 노선도가 주어졌을 때, 각 역과 순환선 사이의 거리를 구해보자.

### 입력
첫째 줄에 역의 개수 N(3 ≤ N ≤ 3,000)이 주어진다. 둘째 줄부터 N개의 줄에는 역과 역을 연결하는 구간의 정보가 주어진다. 같은 구간이 여러 번 주어지는 경우는 없고, 역은 1번부터 N번까지 번호가 매겨져 있다. 임의의 두 역 사이에 경로가 항상 존재하는 노선만 입력으로 주어진다.

### 출력
총 N개의 정수를 출력한다. 1번 역과 순환선 사이의 거리, 2번 역과 순환선 사이의 거리, ..., N번 역과 순환선 사이의 거리를 공백으로 구분해 출력한다.

### Solution
* **그래프 & DFS**
* 1. 모든 역을 다 돌면서 순환인지 아닌지 판단
* 1-1. 순환 경로 조건: 2정류장 이상 거쳐서 cur==start
* 1-2. 순환이라면, circular_list에 저장
* 2. 순환이면 바로 0리턴, 순환이 아니면, 순환선이랑 가장 가까운 거리를 return 해야 함.
* 2-1. BFS 돌면서 순환선이랑 인접하면 거리 return

```c++
#include <iostream>
#include <vector>
#include <queue>
#include <cstring>
#include <algorithm>
using namespace std;

int N, start=0;
vector<int> metro[3001];
vector<int> circular_list;
queue<pair<int,int>> q;
bool visited[3001];
bool circular = false;
int isCircular(int cur, int cnt) { //순환인지 아닌지 알아내는 메서드
    visited[cur] = true;

    for (int i = 0; i < metro[cur].size(); i++) {
        if (!visited[metro[cur][i]]) {
            isCircular(metro[cur][i], cnt+1);
        }
        if (metro[cur][i] == start && cnt >= 2) {
            circular = true;
            return 0;
        }
    }

    return 0;
}

int distance(int cur) { //순환선과의 최소 거리
    int top,min;
    vector<int>::iterator it;
    visited[cur] = true;
    q.push(make_pair(cur,1));

    while(!q.empty()){
        top = q.front().first;
        min = q.front().second;
        q.pop();

        for(int i=0; i<metro[top].size(); i++){
            it = find(circular_list.begin(), circular_list.end(), metro[top][i]);
            if(it != circular_list.end()){
                //순환선이랑 인접
                return min;
            }
           //순환선이랑 인접하지 않음
           if(!visited[metro[top][i]]){
               q.push(make_pair(metro[top][i],min+1));
               visited[metro[top][i]] = true;
           }
        }
    }

    return min;
}

int main(){
    int tmp1, tmp2;
    cin >> N;
    for (int i = 0; i < N; i++) {
        cin >> tmp1 >> tmp2;
        metro[tmp1].push_back(tmp2);
        metro[tmp2].push_back(tmp1);
    }

    for (int i = 1; i <= N; i++) {
        circular = false;
        memset(visited, false, sizeof(visited));
        start = i;
        isCircular(i, 0);
        if (circular) {
            //순환선 역임
            circular_list.push_back(i);
        }
    }

    //거리 계산
    vector<int>::iterator  it;
    for (int i = 1; i <= N; i++) {
        it = find(circular_list.begin(), circular_list.end(), i);
        if(it != circular_list.end()){
            //순환선 역임
            cout<<0<<' ';
            continue;
        }

        //순환선 역 아님
        memset(visited, false, sizeof(visited));
        while(!q.empty()){
            q.pop();
        }
        cout<< distance(i) <<' ';

    }

    return 0;
}
```

# 불

### 문제
상근이는 빈 공간과 벽으로 이루어진 건물에 갇혀있다. 건물의 일부에는 불이 났고, 상근이는 출구를 향해 뛰고 있다.

매 초마다, 불은 동서남북 방향으로 인접한 빈 공간으로 퍼져나간다. 벽에는 불이 붙지 않는다. 상근이는 동서남북 인접한 칸으로 이동할 수 있으며, 1초가 걸린다. 상근이는 벽을 통과할 수 없고, 불이 옮겨진 칸 또는 이제 불이 붙으려는 칸으로 이동할 수 없다. 상근이가 있는 칸에 불이 옮겨옴과 동시에 다른 칸으로 이동할 수 있다.

빌딩의 지도가 주어졌을 때, 얼마나 빨리 빌딩을 탈출할 수 있는지 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 테스트 케이스의 개수가 주어진다. 테스트 케이스는 최대 100개이다.

각 테스트 케이스의 첫째 줄에는 빌딩 지도의 너비와 높이 w와 h가 주어진다. (1 ≤ w,h ≤ 1000)

다음 h개 줄에는 w개의 문자, 빌딩의 지도가 주어진다.

'.': 빈 공간
'#': 벽
'@': 상근이의 시작 위치
'*': 불
각 지도에 @의 개수는 하나이다.

### 출력
각 테스트 케이스마다 빌딩을 탈출하는데 가장 빠른 시간을 출력한다. 빌딩을 탈출할 수 없는 경우에는 "IMPOSSIBLE"을 출력한다.

### Solution
* 불 위치 저장 큐, 사람 위치 저장 큐 사용
* 불과 사람 둘 다 상하좌우 로 움직일 수 있음
* 1. map에서 사람 먼저 업데이트 후, 불 업데이트
* 2. 사람이 탈출에 성공하면 시간 출력
* 3. 사람이 더 이상 움직일 수 없는 경우면 탈출 불가로 판단하여 IMPOSSIBLE 출력

```
업데이트 과정
7 6
###.###
#*#.#*#
#.....#
#.....#
#..@..#
#######

###.###
#*#.#*#
#*...*#
#..@..#
#.@@@.#
#######

###.###
#*#.#*#
#**@**#
#*@@@*#
#@@@@@#
#######

###.###
#*#@#*#
#*****#
#**@**#
#*@@@*#
#######

###@###
#*#*#*#
#*****#
#*****#
#**@**#
#######
```

* 처음엔 자료형 vector를 사용했음. -> 25%에서 "시간초과"
* vector::erase(vector::begin()) 연산은 container의 size에 비례하는 시간이 걸리기 때문에 시간초과가 나는 것으로 판단함.
* 시간초과가 나지 않도록 vector -> queue로 자료형 변경
```c++
#include <iostream>
#include <cstring>
#include <queue>
using namespace std;
int t, h, w;
queue<pair<int, int>> loc;
char map[1002][1002];
queue<pair<int, int>> fires;
int route[4][2] = { {0,1},{0,-1},{1,0},{-1,0} };
void spreadFire() {
	int x, y, size= fires.size(), i=0;
	while (i < size) {
		x = fires.front().first;
		y = fires.front().second;
		for (int j = 0; j < 4; j++) {
			if (map[x + route[j][0]][y + route[j][1]] == '.' ||
				map[x + route[j][0]][y + route[j][1]] == '@') {
				// '.' or '@' 이어야만 번질 수 있으므로
				fires.push(make_pair(x + route[j][0], y + route[j][1]));
				map[x + route[j][0]][y + route[j][1]] = '*';
			}
		}
		i++;
		//사용한 요소들 지우기
		fires.pop();
	}
	
	return;
}
int move() {
	int x, y, size = loc.size(), i=0;
	bool ismoved = false;

	while (i < size) {
		x = loc.front().first;
		y = loc.front().second;
		if (map[x][y] != '@') {
			//불로 뒤덮인 경우

			i++;
			//사용한 요소들 지우기
			loc.pop();
			continue;
		}

		for (int j = 0; j < 4; j++) {
			if (map[x + route[j][0]][y + route[j][1]] == '.' ||
				map[x + route[j][0]][y + route[j][1]] == ' ') {
				// '.', ' ' 이어야만 이동 가능
				if (x + route[j][0] <= 0 || x + route[j][0] > h || y + route[j][1] <= 0 || y + route[j][1] > w) {
					//탈출 성공
					return 100;
				}

				map[x + route[j][0]][y + route[j][1]] = '@';
				loc.push(make_pair(x + route[j][0], y + route[j][1]));
				ismoved = true;
			}
		}

		i++;
		//사용한 요소들 지우기
		loc.pop();
	}

	if (!ismoved) {
		//못 움직임
		return 0;
	}

	return 1;
}
int solve() {

	int min = 0, escaped = 0;

	while (1) {
		min++;

		
		//상근이 이동
		escaped = move();
		if (escaped == 0) {
			//탈출 불가
			return -1;
		}
		else if (escaped == 100) {
			//탈출 성공
			return min;
		}

		//불
		spreadFire();
	}

	return min;
}

int main(){
	int ret = 0;
	cin >> t;
	for (int i = 0; i < t; i++) {
		cin >> w >> h;
		//초기화
		memset(map, ' ', sizeof(map));
		while (!fires.empty()) {
			fires.pop();
		}
		//입력
		for (int x = 1; x <= h; x++) {
			for (int y = 1; y <= w; y++) {
				cin >> map[x][y];
				if (map[x][y] == '*') {
					fires.push(make_pair(x, y));
				}
				else if (map[x][y] == '@') {
					loc.push(make_pair(x, y));
				}
			}
		}	
		
		ret = solve();
		if (ret < 0) {
			cout << "IMPOSSIBLE" << endl;
		}
		else {
			cout << ret << endl;
		}
	}

	return 0;
}
```

# 별자리 만들기

### 문제
도현이는 우주의 신이다. 이제 도현이는 아무렇게나 널브러져 있는 n개의 별들을 이어서 별자리를 하나 만들 것이다. 별자리의 조건은 다음과 같다.

별자리를 이루는 선은 서로 다른 두 별을 일직선으로 이은 형태이다.
모든 별들은 별자리 위의 선을 통해 서로 직/간접적으로 이어져 있어야 한다.
별들이 2차원 평면 위에 놓여 있다. 선을 하나 이을 때마다 두 별 사이의 거리만큼의 비용이 든다고 할 때, 별자리를 만드는 최소 비용을 구하시오.

### 입력
첫째 줄에 별의 개수 n이 주어진다. (1 ≤ n ≤ 100)

둘째 줄부터 n개의 줄에 걸쳐 각 별의 x, y좌표가 실수 형태로 주어지며, 최대 소수점 둘째자리까지 주어진다. 좌표는 1000을 넘지 않는 양의 실수이다.

### 출력
첫째 줄에 정답을 출력한다. 절대/상대 오차는 10-2까지 허용한다.

### Solution
* 최소 신장 트리 (MST)
* Kruskal/Prim 중 Kruskal MST 사용
* **Kruskal MST**
-> 합쳐야 하는 weight를 오름차순으로 정렬한 후 수행
* 1. 상호 배타적 집합 자료구조 사용 : 근처에 있는 것 끼리 집합을 이루고, 집합끼리 합쳐지는 형태
* 1-1. 최상위는 자기 자신과 같음(찾기 연산)
* 2. 초기화/합치기연산/찾기 연산
* 2-1. 초기화 수행
* 2-2. 찾기 연산으로 합쳐도 되는지 안 되는지 판단
* 2-3. 합쳐도 순환이 안 이뤄지는게 확인되면 합치기 연산 수행
* 3. 순환이 되면 안 됨!

``` c++
#include <iostream>
#include <cmath>
#include <vector>
#include <algorithm>
using namespace std;
vector<pair<int,int>> stars;
vector<pair<double,pair<int,int>>> weights;
vector<int> parent; //연결된 노드
int find(int u) {
    if (u == parent[u])
        return u;
    return find(parent[u]);
}

void merge(int u, int v) {
    u = find(u);
    v = find(v);
    if (u == v)
        return;
    parent[u] = v;
}

int main(){
    int n;
    double x,y,w;
    double cost, u, v, ans=0;
    cin >> n;
    for(int i=1; i<=n; i++){
        cin>>x>>y;
        stars.push_back(make_pair(x,y));
    }

    //거리 계산
    for(int i=0; i<n; i++){
        for(int j=i+1; j<n; j++){
            w = sqrt(pow(stars[i].first - stars[j].first, 2)+pow(stars[i].second - stars[j].second,2));
            weights.push_back(make_pair(w,make_pair(i,j)));
        }
    }

    //오름차순 정렬 (first로 정렬)
    sort(weights.begin(), weights.end());

    //초기화
    for (int i = 0; i < n; i++) {
        parent.push_back(i);
        //parent[i] = i;
    }
    for(int i=0; i<weights.size(); i++){
        cost = weights[i].first;
        u = weights[i].second.first;
        v = weights[i].second.second;

        if (find(u) == find(v))
            continue;
        merge(u, v);
        ans += cost;
    }

    cout.precision(3); //절대/상대 오차는 10-2까지 허용한다.
    cout << ans;

    return 0;
}
```

# 미로 탐색

### 문제
N×M크기의 배열로 표현되는 미로가 있다.

```
1	0	1	1	1	1
1	0	1	0	1	0
1	0	1	0	1	1
1	1	1	0	1	1
```

미로에서 1은 이동할 수 있는 칸을 나타내고, 0은 이동할 수 없는 칸을 나타낸다. 이러한 미로가 주어졌을 때, (1, 1)에서 출발하여 (N, M)의 위치로 이동할 때 지나야 하는 최소의 칸 수를 구하는 프로그램을 작성하시오. 한 칸에서 다른 칸으로 이동할 때, 서로 인접한 칸으로만 이동할 수 있다.

위의 예에서는 15칸을 지나야 (N, M)의 위치로 이동할 수 있다. 칸을 셀 때에는 시작 위치와 도착 위치도 포함한다.

### 입력
첫째 줄에 두 정수 N, M(2 ≤ N, M ≤ 100)이 주어진다. 다음 N개의 줄에는 M개의 정수로 미로가 주어진다. 각각의 수들은 붙어서 입력으로 주어진다.

### 출력
첫째 줄에 지나야 하는 최소의 칸 수를 출력한다. 항상 도착위치로 이동할 수 있는 경우만 입력으로 주어진다.

### Solution
* **BFS**
```
1. (1,1)부터 시작
2. visited배열은 step수를 저장함, MAX값으로 초기화
3. 이동조건: maze[x][y] == 1 이고, (dx,dy)로 이동할 시에 visited[dx][dy]값이 visited[x][y]+1 보다 클 경우
3-1. visited[dx][dy]에 최소 step 수를 저장하기 위함
3-2. 이동할 수 있는 조건일 때만, (dx,dy)를 queue에 넣음
4. 목표 지점인 visited[N][M] 출력
```

```c++
#include <iostream>
#include <cstring>
#include <queue>
using namespace std;
int N,M;
int maze[102][102];
int visited[102][102];
int route[4][2] = {{0,1}, {0,-1}, {1,0}, {-1,0}};
queue<pair<int,int>> q;
void BFS(){
    visited[1][1] = 1;
    q.push(make_pair(1,1));
    int x,y,dx,dy;
    while(!q.empty()){
        x = q.front().first;
        y = q.front().second;
        q.pop();
        for(int i=0; i<4; i++){
            dx = x+route[i][0];
            dy = y+route[i][1];
            if(maze[dx][dy] && visited[dx][dy] > visited[x][y]+1){
                //이동할 수 있을 경우
                visited[dx][dy] = min(visited[dx][dy], visited[x][y]+1);
                q.push(make_pair(dx,dy));
            }
        }
    }

}
int main(){

    memset(maze,0,sizeof(maze));
    cin>>N>>M;
    string tmp;
    for(int i=1; i<=N; i++){
        cin>>tmp;
        for(int j=1; j<=M; j++){
            maze[i][j] = tmp[j-1]-'0';
        }
    }

    memset(visited,54321, sizeof(visited));
    BFS();
    cout<<visited[N][M]<<endl;

    return 0;
}
```

# 최소 스패닝 트리

### 문제
그래프가 주어졌을 때, 그 그래프의 최소 스패닝 트리를 구하는 프로그램을 작성하시오.

최소 스패닝 트리는, 주어진 그래프의 모든 정점들을 연결하는 부분 그래프 중에서 그 가중치의 합이 최소인 트리를 말한다.

### 입력
첫째 줄에 정점의 개수 V(1 ≤ V ≤ 10,000)와 간선의 개수 E(1 ≤ E ≤ 100,000)가 주어진다. 다음 E개의 줄에는 각 간선에 대한 정보를 나타내는 세 정수 A, B, C가 주어진다. 이는 A번 정점과 B번 정점이 가중치 C인 간선으로 연결되어 있다는 의미이다. C는 음수일 수도 있으며, 절댓값이 1,000,000을 넘지 않는다.

그래프의 정점은 1번부터 V번까지 번호가 매겨져 있고, 임의의 두 정점 사이에 경로가 있다. 최소 스패닝 트리의 가중치가 -2,147,483,648보다 크거나 같고, 2,147,483,647보다 작거나 같은 데이터만 입력으로 주어진다.

### 출력
첫째 줄에 최소 스패닝 트리의 가중치를 출력한다.

### Solution
* **최소 스패닝 트리**
* Kruskal 방식으로 풀었다.

```c++
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
vector<pair<int,pair<int,int>>> weights;
vector<int> parent;
int V,E;
int find(int u){
    if(u==parent[u]) return u;

    return find(parent[u]);
}
void merge(int u, int v){
    u = find(u);
    v = find(v);
    if(u==v) //합치면 순환이라는 뜻이므로 합치면 안 됨
        return;
    parent[u] = v;
}
int main(){
    int A,B,C,cost,u,v, ans=0;
    cin>>V>>E;
    for(int i=0; i<E; i++){
        cin>>A>>B>>C;
        weights.push_back(make_pair(C,make_pair(A,B)));
    }

    //가중치 오름차순 정렬
    sort(weights.begin(), weights.end());
    //초기화
    for(int i=0; i<=V; i++){
        parent.push_back(i);
    }
    //계산
    for(int i=0; i<weights.size(); i++){
        cost = weights[i].first;
        u = weights[i].second.first;
        v = weights[i].second.second;

        if(find(u) == find(v)){
            //합치면 순환이므로 합치면 안 됨
            continue;
        }
        merge(u,v);
        ans += cost;
    }

    cout<<ans<<endl;

    return 0;
}
```

# 연구소

### 문제
인체에 치명적인 바이러스를 연구하던 연구소에서 바이러스가 유출되었다. 다행히 바이러스는 아직 퍼지지 않았고, 바이러스의 확산을 막기 위해서 연구소에 벽을 세우려고 한다.

연구소는 크기가 N×M인 직사각형으로 나타낼 수 있으며, 직사각형은 1×1 크기의 정사각형으로 나누어져 있다. 연구소는 빈 칸, 벽으로 이루어져 있으며, 벽은 칸 하나를 가득 차지한다. 

일부 칸은 바이러스가 존재하며, 이 바이러스는 상하좌우로 인접한 빈 칸으로 모두 퍼져나갈 수 있다. 새로 세울 수 있는 벽의 개수는 3개이며, 꼭 3개를 세워야 한다.

예를 들어, 아래와 같이 연구소가 생긴 경우를 살펴보자.

```
2 0 0 0 1 1 0
0 0 1 0 1 2 0
0 1 1 0 1 0 0
0 1 0 0 0 0 0
0 0 0 0 0 1 1
0 1 0 0 0 0 0
0 1 0 0 0 0 0
```
이때, 0은 빈 칸, 1은 벽, 2는 바이러스가 있는 곳이다. 아무런 벽을 세우지 않는다면, 바이러스는 모든 빈 칸으로 퍼져나갈 수 있다.

2행 1열, 1행 2열, 4행 6열에 벽을 세운다면 지도의 모양은 아래와 같아지게 된다.

```
2 1 0 0 1 1 0
1 0 1 0 1 2 0
0 1 1 0 1 0 0
0 1 0 0 0 1 0
0 0 0 0 0 1 1
0 1 0 0 0 0 0
0 1 0 0 0 0 0
```
바이러스가 퍼진 뒤의 모습은 아래와 같아진다.

```
2 1 0 0 1 1 2
1 0 1 0 1 2 2
0 1 1 0 1 2 2
0 1 0 0 0 1 2
0 0 0 0 0 1 1
0 1 0 0 0 0 0
0 1 0 0 0 0 0
```
벽을 3개 세운 뒤, 바이러스가 퍼질 수 없는 곳을 안전 영역이라고 한다. 위의 지도에서 안전 영역의 크기는 27이다.

연구소의 지도가 주어졌을 때 얻을 수 있는 안전 영역 크기의 최댓값을 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 지도의 세로 크기 N과 가로 크기 M이 주어진다. (3 ≤ N, M ≤ 8)

둘째 줄부터 N개의 줄에 지도의 모양이 주어진다. 0은 빈 칸, 1은 벽, 2는 바이러스가 있는 위치이다. 2의 개수는 2보다 크거나 같고, 10보다 작거나 같은 자연수이다.

빈 칸의 개수는 3개 이상이다.

### 출력
첫째 줄에 얻을 수 있는 안전 영역의 최대 크기를 출력한다.

### Solution
* **BFS**
```
1. 입력 받을 때,
1-1. 빈 공간 벡터로 저장 => empty_box
1-2. 바이러스 위치 벡터로 저장 => virus_v
2. solve()
2-1. 벽을 세울 위치를 저장할 walls 벡터 선언
2-2. empty_box를 순서대로 돌며 3개 조합을 만듦
2-3. 벽을 세울 위치 3개 선정이 끝났으면, lab 배열에 map을 복사하여 lab에서 작업
3. spread_virus()
3-1. virus_v에 있는 원소들을 virus_q로 복사
3-2. BFS 방식으로 빈 공간에 바이러스 전파
4. safeplace()
4-1. 빈 공간(0) count 하여 리턴
4-2. ans에는 리턴 갑과 ans 비교하여 max값 넣기
```

```c++
#include <iostream>
#include <cstring>
#include <vector>
#include <queue>
using namespace std;
int N,M;
int map[10][10];
int lab[10][10];
int route[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
int ans = 0;
vector<pair<int,int>> empty_box;
vector<pair<int,int>> virus_v;

void spread_virus(){
    int x,y,dx,dy;
    queue<pair<int,int>> virus_q;
    for(int i=0; i<virus_v.size(); i++){
        virus_q.push(make_pair(virus_v[i].first, virus_v[i].second));
    }

    while(!virus_q.empty()){
        x = virus_q.front().first;
        y = virus_q.front().second;
        virus_q.pop();
        for(int i=0; i<4; i++){
            dx = x+route[i][0];
            dy = y+route[i][1];
            if(lab[dx][dy] == 0){
                lab[dx][dy] = 2;
                virus_q.push(make_pair(dx,dy));
            }
        }
    }
}

int safeplace(){
    int ret=0;

    for(int i=1; i<=N; i++){
        for(int j=1; j<=M; j++){
            if(lab[i][j] == 0){
                ret++;
            }
        }
    }

    return ret;
}

void solve(){
    vector<pair<int,int>> walls;

    //벽 세우기
    for(int i=0; i<empty_box.size(); i++){
        walls.push_back(make_pair(empty_box[i].first,empty_box[i].second));
        for(int j=i+1; j<empty_box.size(); j++){
            walls.push_back(make_pair(empty_box[j].first,empty_box[j].second));
            for(int k=j+1; k<empty_box.size(); k++){
                walls.push_back(make_pair(empty_box[k].first,empty_box[k].second));
                //벽 세 개 완성

                memcpy(lab,map, sizeof(map)); //map 복사
                for(int v=0; v<3; v++){
                    lab[walls[v].first][walls[v].second] = 1;
                }

                //virus 퍼지기
                spread_virus();
                //안전 영역 크기
                ans = max(ans, safeplace());
                walls.pop_back();
            }
            walls.pop_back();
        }
        walls.pop_back();
    }

    return;
}

int main(){
    cin>>N>>M;
    memset(map, -1, sizeof(map));
    for(int i=1; i<=N; i++){
        for(int j=1; j<=M; j++){
            cin>>map[i][j];
            if(map[i][j] == 0){
                empty_box.push_back(make_pair(i,j));
            }
            else if(map[i][j] == 2){
                virus_v.push_back(make_pair(i,j));
            }
        }
    }

    solve();
    cout<<ans<<endl;

    return 0;
}
```

# 중량제한

### 문제
N(2≤N≤10,000)개의 섬으로 이루어진 나라가 있다. 이들 중 몇 개의 섬 사이에는 다리가 설치되어 있어서 차들이 다닐 수 있다.

영식 중공업에서는 두 개의 섬에 공장을 세워 두고 물품을 생산하는 일을 하고 있다. 물품을 생산하다 보면 공장에서 다른 공장으로 생산 중이던 물품을 수송해야 할 일이 생기곤 한다. 그런데 각각의 다리마다 중량제한이 있기 때문에 무턱대고 물품을 옮길 순 없다. 만약 중량제한을 초과하는 양의 물품이 다리를 지나게 되면 다리가 무너지게 된다.

한 번의 이동에서 옮길 수 있는 물품들의 중량의 최댓값을 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 N, M(1≤M≤100,000)이 주어진다. 다음 M개의 줄에는 다리에 대한 정보를 나타내는 세 정수 A, B(1≤A, B≤N), C(1≤C≤1,000,000,000)가 주어진다. 이는 A번 섬과 B번 섬 사이에 중량제한이 C인 다리가 존재한다는 의미이다. 서로 같은 두 도시 사이에 여러 개의 다리가 있을 수도 있으며, 모든 다리는 양방향이다. 마지막 줄에는 공장이 위치해 있는 섬의 번호를 나타내는 서로 다른 두 정수가 주어진다. 공장이 있는 두 섬을 연결하는 경로는 항상 존재하는 데이터만 입력으로 주어진다.

### 출력
첫째 줄에 답을 출력한다.

### Solution
* **메모이제이션 & DFS**
```
생각한 문제풀이
1) s->e로 가는 모든 경로 탐색
2) 경로 중 min 값 -> ret
3) ans = max(ans, ret)
=> 아래 코드는 "런타임 에러 out of bounds인데 어디서 참조 에러가 나는건지 모르겠다아아아아아아아ㅏ아"
```

```c++
#include <iostream>
#include <cstring>
#include <vector>
using namespace std;
int N, M, s, e; //s->start, e->end
int weight[1001]; //weight[i]: start -> i 최대 중량
vector<pair<int, int>> map[1001]; //<경로,무게>
bool visited[1001];
void DFS(int cur, int w) {
	int route_w; //경로 중 가능한 최대 무게

	if (cur == e) {
		weight[cur] = max(weight[cur], w);
		return;
	}
	
	for (int i = 0; i < map[cur].size(); i++) {
		route_w = min(w, map[cur][i].second);
		if (!visited[map[cur][i].first] && weight[map[cur][i].first] <= route_w) {
			visited[map[cur][i].first] = true;
			DFS(map[cur][i].first, route_w);
			visited[map[cur][i].first] = false;
		}
	}

	return;
}
int main() {
	int A, B, C;
	cin >> N >> M;

	for (int i = 0; i < M; i++) {
		cin >> A >> B >> C;
		map[A].push_back(make_pair(B, C));
		map[B].push_back(make_pair(A, C));
	}
	cin >> s >> e;
	
	//초기화
	memset(weight, 0, sizeof(weight));
	memset(visited, false, sizeof(visited));
	
	//시작점
	visited[s] = true;
	DFS(s, 1000000000);
	cout << weight[e] << endl;

	return 0;
}

```


# ACM Craft

* 문제
서기 2012년! 드디어 2년간 수많은 국민들을 기다리게 한 게임 ACM Craft (Association of Construction Manager Craft)가 발매되었다.

이 게임은 지금까지 나온 게임들과는 다르게 ACM크래프트는 다이나믹한 게임 진행을 위해 건물을 짓는 순서가 정해져 있지 않다. 즉, 첫 번째 게임과 두 번째 게임이 건물을 짓는 순서가 다를 수도 있다. 매 게임시작 시 건물을 짓는 순서가 주어진다. 또한 모든 건물은 각각 건설을 시작하여 완성이 될 때까지 Delay가 존재한다.

![](https://www.acmicpc.net/upload/201003/star.JPG)

위의 예시를 보자.

이번 게임에서는 다음과 같이 건설 순서 규칙이 주어졌다. 1번 건물의 건설이 완료된다면 2번과 3번의 건설을 시작할수 있다. (동시에 진행이 가능하다) 그리고 4번 건물을 짓기 위해서는 2번과 3번 건물이 모두 건설 완료되어야지만 4번건물의 건설을 시작할수 있다.

따라서 4번건물의 건설을 완료하기 위해서는 우선 처음 1번 건물을 건설하는데 10초가 소요된다. 그리고 2번 건물과 3번 건물을 동시에 건설하기 시작하면 2번은 1초뒤에 건설이 완료되지만 아직 3번 건물이 완료되지 않았으므로 4번 건물을 건설할 수 없다. 3번 건물이 완성되고 나면 그때 4번 건물을 지을수 있으므로 4번 건물이 완성되기까지는 총 120초가 소요된다.

프로게이머 최백준은 애인과의 데이트 비용을 마련하기 위해 서강대학교배 ACM크래프트 대회에 참가했다! 최백준은 화려한 컨트롤 실력을 가지고 있기 때문에 모든 경기에서 특정 건물만 짓는다면 무조건 게임에서 이길 수 있다. 그러나 매 게임마다 특정건물을 짓기 위한 순서가 달라지므로 최백준은 좌절하고 있었다. 백준이를 위해 특정건물을 가장 빨리 지을 때까지 걸리는 최소시간을 알아내는 프로그램을 작성해주자.

* 입력
첫째 줄에는 테스트케이스의 개수 T가 주어진다. 각 테스트 케이스는 다음과 같이 주어진다. 첫째 줄에 건물의 개수 N 과 건물간의 건설순서규칙의 총 개수 K이 주어진다. (건물의 번호는 1번부터 N번까지 존재한다) 

둘째 줄에는 각 건물당 건설에 걸리는 시간 D가 공백을 사이로 주어진다. 셋째 줄부터 K+2줄까지 건설순서 X Y가 주어진다. (이는 건물 X를 지은 다음에 건물 Y를 짓는 것이 가능하다는 의미이다) 

마지막 줄에는 백준이가 승리하기 위해 건설해야 할 건물의 번호 W가 주어진다.

* 출력
건물 W를 건설완료 하는데 드는 최소 시간을 출력한다. 편의상 건물을 짓는 명령을 내리는 데는 시간이 소요되지 않는다고 가정한다.

건설순서는 모든 건물이 건설 가능하도록 주어진다.


* Solution
* dp만 시도했다가 **위상정렬**과 혼합하여 풀었음
```
처음 접근은 "dp" 반례 찾음 ->다익스트라 안 되는 예제
1
6 6
1 1 2 2 1 0
1 2
2 3
2 4
3 6
4 5
5 6
6

정답: 5
출력: 4
```
```
<Solution>
1. 입력
1-1. 건물 건설 시간 -> buildTime
1-2. rule[i] -> i를 짓고 지을 수 있는 건물
1-3. rule_reverse[i] -> i를 짓기 전에 지어야 하는 건물
1-4. 진입차수 -> entry
2. 위상정렬
2-1. 탐색 순서 설정 후 dp에 MAX시간 저장하는 방식
2-2. rule_reverse를 이용하여 MAX시간 저장
```

```c++
#include <iostream>
#include <cstring>
#include <vector>
#include <queue>
using namespace std;
int N, K, W; //건물의 개수, 규칙의개수, 건설해야할 건물의 번호
int buildTime[1001];
int entry[1001]; //진입차수
int dp[1001];
bool visited[1001];
vector<int> rule[1001];
vector<int> rule_reverse[1001];
int solution() {
    //위상정렬
    queue<int> q;
    vector<int> sequence; //탐색 순서
    int cur = 0;
    while (sequence.size() < N) {
        //진입차수 0인 노드 삽입
        for (int i = 1; i <= N; i++) {
            if (entry[i] == 0 && !visited[i]) {
                q.push(i);
                visited[i] = true;
                //dp[i] = max(dp[i], dp[cur] + buildTime[i]);
                dp[i] = buildTime[i];
                for (int j = 0; j < rule_reverse[i].size(); j++) {
                    dp[i] = max(dp[i], dp[rule_reverse[i][j]] + buildTime[i]);
                }
            }
        }
        //q와 연결된 노드
        cur = q.front();
        sequence.push_back(cur);
        q.pop();
        for (int i = 0; i < rule[cur].size(); i++) {
            entry[rule[cur][i]]--;
        }
    }

    return dp[W];
}
int main() {
    int T, D, X, Y;

    cin >> T;
    for (int i = 0; i < T; i++) {
        cin >> N >> K;
        memset(buildTime, 0, sizeof(buildTime));
        memset(rule, 0, sizeof(rule));
        memset(rule_reverse, 0, sizeof(rule_reverse));
        memset(entry, 0, sizeof(entry));
        memset(dp, 0, sizeof(dp));
        memset(visited, false, sizeof(visited));
        for (int j = 1; j <= N; j++) {
            cin >> D;
            buildTime[j] = D;
        }
        for (int j = 0; j < K; j++) {
            cin >> X >> Y;
            rule[X].push_back(Y);
            entry[Y] += 1;
            rule_reverse[Y].push_back(X);
        }
        cin >> W;
        cout << solution() << endl;
    }

    return 0;
}
```



# 여행 가자

### 문제
동혁이는 친구들과 함께 여행을 가려고 한다. 한국에는 도시가 N개 있고 임의의 두 도시 사이에 길이 있을 수도, 없을 수도 있다. 동혁이의 여행 일정이 주어졌을 때, 이 여행 경로가 가능한 것인지 알아보자. 물론 중간에 다른 도시를 경유해서 여행을 할 수도 있다. 예를 들어 도시가 5개 있고, A-B, B-C, A-D, B-D, E-A의 길이 있고, 동혁이의 여행 계획이 E C B C D 라면 E-A-B-C-B-C-B-D라는 여행경로를 통해 목적을 달성할 수 있다.

도시들의 개수와 도시들 간의 연결 여부가 주어져 있고, 동혁이의 여행 계획에 속한 도시들이 순서대로 주어졌을 때 가능한지 여부를 판별하는 프로그램을 작성하시오. 같은 도시를 여러 번 방문하는 것도 가능하다.

### 입력
첫 줄에 도시의 수 N이 주어진다. N은 200이하이다. 둘째 줄에 여행 계획에 속한 도시들의 수 M이 주어진다. M은 1000이하이다. 다음 N개의 줄에는 N개의 정수가 주어진다. i번째 줄의 j번째 수는 i번 도시와 j번 도시의 연결 정보를 의미한다. 1이면 연결된 것이고 0이면 연결이 되지 않은 것이다. A와 B가 연결되었으면 B와 A도 연결되어 있다. 마지막 줄에는 여행 계획이 주어진다. 도시의 번호는 1부터 N까지 차례대로 매겨져 있다.

### 출력
첫 줄에 가능하면 YES 불가능하면 NO를 출력한다.

### Solution
* 부분적**DFS**로 풀었음
* 여행 계획을 루트별로 쪼개서 갈 수 있는지 없는지 판단했음.
* start->start 경로가 0으로 주어져도 상식적으로 가능하다고 출력해야하는 문제였음.
```c++
#include <iostream>
#include <vector>
#include <queue>
#include <cstring>
using namespace std;
int N,M;
bool visited[201];
vector<int> map[201];
queue<int> travel; //여행 계획
int route(int now, int next){

    for(int i=0; i<map[now].size(); i++){
        if(map[now][i] == next){
            return 1;
        }
        if(!visited[map[now][i]]){
            visited[map[now][i]] = true;
            if(route(map[now][i],next)) return 1;
        }
    }

    return 0;
}
int solution(){
    int now, next, ret;

    while(travel.size()>1){
        now = travel.front();
        travel.pop();
        next = travel.front();
        memset(visited,false, sizeof(visited));
        visited[now] = true;
        ret = route(now, next);
        if(ret == 0){
            return 0;
        }
    }

    return 1;
}
int main(){
    int tmp;

    cin>>N>>M;
    for(int i=1; i<=N; i++){
        map[i].push_back(i);
        for(int j=1; j<=N; j++){
            cin>>tmp;
            if(tmp){
                map[i].push_back(j);
            }
        }
    }
    for(int i=0; i<M; i++){
        cin>>tmp;
        travel.push(tmp);
    }

    if(solution()){
        cout<<"YES"<<endl;
    }
    else{
        cout<<"NO"<<endl;
    }

    return 0;
}
```


# 전구와 스위치

### 문제
N개의 스위치와 N개의 전구가 있다. 각각의 전구는 켜져 있는(1) 상태와 꺼져 있는 (0) 상태 중 하나의 상태를 가진다. i(1<i<N)번 스위치를 누르면 i-1, i, i+1의 세 개의 전구의 상태가 바뀐다. 즉, 꺼져 있는 전구는 켜지고, 켜져 있는 전구는 꺼지게 된다. 1번 스위치를 눌렀을 경우에는 1, 2번 전구의 상태가 바뀌고, N번 스위치를 눌렀을 경우에는 N-1, N번 전구의 상태가 바뀐다.

N개의 전구들의 현재 상태와 우리가 만들고자 하는 상태가 주어졌을 때, 그 상태를 만들기 위해 스위치를 최소 몇 번 누르면 되는지 알아내는 프로그램을 작성하시오.

### 입력
첫째 줄에 자연수 N(2≤N≤100,000)이 주어진다. 다음 줄에는 전구들의 현재 상태를 나타내는 숫자 N개가 공백 없이 주어진다. 그 다음 줄에는 우리가 만들고자 하는 전구들의 상태를 나타내는 숫자 N개가 공백 없이 주어진다.

### 출력
첫째 줄에 답을 출력한다. 불가능한 경우에는 -1을 출력한다.

### Solution
* **그리디 알고리즘**

```c++
#include <iostream>
using namespace std;
int N, ans=987654321;
string bulb,goal;

void click(string& s, int cur){
    if(cur==0){
        s[cur] = s[cur]=='0'? '1':'0';
        s[cur+1] = s[cur+1]=='0'? '1':'0';
    }
    else if(cur==N-1){
        s[cur-1] = s[cur-1]=='0'? '1':'0';
        s[cur] = s[cur]=='0'? '1':'0';
    }
    else{
        s[cur-1] = s[cur-1]=='0'? '1':'0';
        s[cur] = s[cur]=='0'? '1':'0';
        s[cur+1] = s[cur+1]=='0'? '1':'0';
    }
    return;
}
int solution(string& s, int cur, int cnt){

    if(cur==N-1){
        //마지막 전구의 경우
        if(s[cur-1] == goal[cur-1] && s[cur] == goal[cur]){
            //스위치 안 누를 경우
            ans = min(ans,cnt);
            return 1;
        }
        else if(s[cur-1] != goal[cur-1] && s[cur] != goal[cur]){
            click(s,cur);
            ans = min(ans,cnt+1);
            return 1;
        }
        else{
            //불가함
            return 0;
        }
    }
    else if(cur==0){
        //제일 첫 전구인 경우
        click(s, cur);
        if(solution(s,cur+1,cnt+1)){ return 1;}
        else{return 0;}
    }
    else{
        if(s[cur-1]!=goal[cur-1]){
            //i-1번째 전구를 동일하게 만들기
            click(s, cur);
            if(solution(s,cur+1,cnt+1)){ return 1;}
            else{return 0;}
        }
        else{
            if(solution(s,cur+1,cnt)){ return 1;}
            else{return 0;}
        }
    }

    return 0;
}
int main(){
    int tmp;
    int real_ans=987654321;
    string s;

    cin>>N;
    cin>>bulb>>goal;
    s = bulb;

    //0번째를 누르는 경우, 안 누르는 경우를 봐야 함.
    //i번째 전구는 i-1번째 상태를 봐야 함.
    //마지막 전구는 본인도 봐야 함.
    tmp = solution(s,0,0); //0번째 전구 누를 경우
    if(tmp){
        real_ans = min(real_ans,ans);
    }

    s = bulb;
    ans=987654321;
    tmp = solution(s, 1,0); //0번째 전구 누르지 않을 경우
    if(tmp){
        real_ans = min(real_ans,ans);
    }

    //출력
    if(real_ans==987654321){
        cout<<-1<<endl;
    }
    else{
        cout<<real_ans<<endl;
    }

    return 0;
}
```





# 욕심쟁이 판다

### 문제
n*n의 크기의 대나무 숲이 있다. 욕심쟁이 판다는 어떤 지역에서 대나무를 먹기 시작한다. 그리고 그 곳의 대나무를 다 먹어 치우면 상, 하, 좌, 우 중 한 곳으로 이동을 한다. 그리고 또 그곳에서 대나무를 먹는다. 그런데 단 조건이 있다. 이 판다는 매우 욕심이 많아서 대나무를 먹고 자리를 옮기면 그 옮긴 지역에 그 전 지역보다 대나무가 많이 있어야 한다. 만약에 그런 지점이 없으면 이 판다는 불만을 가지고 단식 투쟁을 하다가 죽게 된다(-_-)

이 판다의 사육사는 이런 판다를 대나무 숲에 풀어 놓아야 하는데, 어떤 지점에 처음에 풀어 놓아야 하고, 어떤 곳으로 이동을 시켜야 둘 다 소중한 생명이지만 판다가 최대한 오래 살 수 있는지 고민에 빠져 있다. 우리의 임무는 이 사육사를 도와주는 것이다. n*n 크기의 대나무 숲이 주어져 있을 때, 이 판다가 최대한 오래 살려면 어떤 경로를 통하여 움직여야 하는지 구하여라.

### 입력
첫째 줄에 대나무 숲의 크기 n(1 ≤ n ≤ 500)이 주어진다. 그리고 둘째 줄부터 n+1번째 줄까지 대나무 숲의 정보가 주어진다. 대나무 숲의 정보는 공백을 사이로 두고 각 지역의 대나무의 양이 정수 값으로 주어진다. 대나무의 양은 1,000,000보다 작거나 같은 자연수이다.

### 출력
첫째 줄에는 판다가 최대한 살 수 있는 일수(K)를 출력한다.

### Solution
* **DFS & DP 메모이제이션**
* DP값을 이용하여 visited없이 재귀 줄일 수 있음을 잘 이용하기

```c++
#include <iostream>
#include <cstring>
using namespace std;
int n, ans=0;
int map[502][502];
int dp[502][502];
int route[4][2] = {{0,1},{1,0},{0,-1},{-1,0}};
int DFS(int x, int y){
    int dx,dy;
    if(dp[x][y] != 0){
        return dp[x][y];
    }

    dp[x][y] = 1;

    for(int i=0; i<4; i++){
        dx = x + route[i][0];
        dy = y + route[i][1];
        if(dx >0 && dx<=n && dy>0 && dy<=n &&
           map[dx][dy] > map[x][y]){

            dp[x][y] = max(dp[x][y], DFS(dx,dy)+1);
        }
    }

    return dp[x][y];
}
void solve(){

    for(int i=1; i<=n; i++){
        for(int j=1; j<=n; j++){
            ans = max(ans, DFS(i,j));
        }
    }
    return;
}
int main(){
    cin>>n;
    for(int i=1; i<=n; i++){
        for(int j=1; j<=n; j++){
            cin>>map[i][j];
        }
    }

    memset(dp, 0, sizeof(dp));
    solve();
    cout<<ans<<endl;

    return 0;
}
```

# 찾기

### 문제
워드프로세서 등을 사용하는 도중에 찾기 기능을 이용해 본 일이 있을 것이다. 이 기능을 여러분이 실제로 구현해 보도록 하자.

두 개의 문자열 P와 T에 대해, 문자열 P가 문자열 T 중간에 몇 번, 어느 위치에서 나타나는지 알아내는 문제를 '문자열 매칭'이라고 한다. 워드프로세서의 찾기 기능은 이 문자열 매칭 문제를 풀어주는 기능이라고 할 수 있다. 이때의 P는 패턴이라고 부르고 T는 텍스트라고 부른다.

편의상 T의 길이를 n, P의 길이를 m이라고 하자. 일반적으로, n ≥ m이라고 가정해도 무리가 없다.  n<m이면 어차피 P는 T중간에 나타날 수 없기 때문이다. 또, T의 i번째 문자를 T[i]라고 표현하도록 하자. 그러면 물론, P의 i번째 문자는 P[i]라고 표현된다.

```
      1 2 3 4 5 6 7 8 9 …
T : [ A B C D A B C D A B D E ]
      | | | | | | X
P : [ A B C D A B D ]
      1 2 3 4 5 6 7
```

문자열 P가 문자열 T 중간에 나타난다는 것, 즉 문자열 P가 문자열 T와 매칭을 이룬다는 것이 어떤 것인지 위와 아래의 두 예를 통해 알아보자. 위의 예에서 P는, T의 1번 문자에서 시작하는 매칭에 실패했다. T의 7번 문자 T[7]과, P의 7번 문자 P[7]이 서로 다르기 때문이다.

그러나 아래의 예에서 P는, T의 5번 문자에서 시작하는 매칭에 성공했다. T의 5～11번 문자와 P의 1～7번 문자가 서로 하나씩 대응되기 때문이다.

```
      1 2 3 4 5 6 7 8 9 …
T : [ A B C D A B C D A B D E ]
              | | | | | | |
P :         [ A B C D A B D ]
              1 2 3 4 5 6 7
```

가장 단순한 방법으로, 존재하는 모든 매칭을 확인한다면, 시간복잡도가 어떻게 될까? T의 1번 문자에서 시작하는 매칭이 가능한지 알아보기 위해서, T의 1～m번 문자와 P의 1～m번 문자를 비교한다면 최대 m번의 연산이 필요하다. 이 비교들이 끝난 후, T의 2번 문자에서 시작하는 매칭이 가능한지 알아보기 위해서, T의 2～m+1번 문자와 P의 1～m번 문자를 비교한다면 다시 최대 m번의 연산이 수행된다. 매칭은 T의 n-m+1번 문자에서까지 시작할 수 있으므로, 이러한 방식으로 진행한다면 O( (n-m+1) × m ) = O(nm) 의 시간복잡도를 갖는 알고리즘이 된다.

더 좋은 방법은 없을까? 물론 있다. 위에 제시된 예에서, T[7] ≠ P[7] 이므로 T의 1번 문자에서 시작하는 매칭이 실패임을 알게 된 순간으로 돌아가자. 이때 우리는 매칭이 실패라는 사실에서, T[7] ≠ P[7] 라는 정보만을 얻은 것이 아니다. 오히려 i=1…6에 대해 T[i] = P[i] 라고 하는 귀중한 정보를 얻지 않았는가? 이 정보를 십분 활용하면, O(n)의 시간복잡도 내에 문자열 매칭 문제를 풀어내는 알고리즘을 설계할 수 있다.

P 내부에 존재하는 문자열의 반복에 주목하자. P에서 1, 2번 문자 A, B는 5, 6번 문자로 반복되어 나타난다. 또, T의 1번 문자에서 시작하는 매칭이 7번 문자에서야 실패했으므로 T의 5, 6번 문자도 A, B이다.

따라서 T의 1번 문자에서 시작하는 매칭이 실패한 이후, 그 다음으로 가능한 매칭은 T의 5번 문자에서 시작하는 매칭임을 알 수 있다! 더불어, T의 5～6번 문자는 P의 1～2번 문자와 비교하지 않아도, 서로 같다는 것을 이미 알고 있다! 그러므로 이제는 T의 7번 문자와 P의 3번 문자부터 비교해 나가면 된다.

이제 이 방법을 일반화 해 보자. T의 i번 문자에서 시작하는 매칭을 검사하던 중 T[i+j-1] ≠ P[j]임을 발견했다고 하자. 이렇게 P의 j번 문자에서 매칭이 실패한 경우, P[1…k] = P[j-k…j-1]을 만족하는 최대의 k(≠j-1)에 대해 T의 i+j-1번 문자와 P의 k+1번 문자부터 비교를 계속해 나가면 된다.

이 최대의 k를 j에 대한 함수라고 생각하고, 1～m까지의 각 j값에 대해 최대의 k를 미리 계산해 놓으면 편리할 것이다. 이를 전처리 과정이라고 부르며, O(m)에 완료할 수 있다.

이러한 원리를 이용하여, T와 P가 주어졌을 때, 문자열 매칭 문제를 해결하는 프로그램을 작성하시오.

### 입력
첫째 줄에 문자열 T가, 둘째 줄에 문자열 P가 주어진다. T와 P의 길이 n, m은 1이상 100만 이하이고, 알파벳 대소문자와 공백으로만 이루어져 있다.

### 출력
첫째 줄에, T 중간에 P가 몇 번 나타나는지를 나타내는 음이 아닌 정수를 출력한다. 둘째 줄에는 P가 나타나는 위치를 차례대로 공백으로 구분해 출력한다. 예컨대, T의 i～i+m-1번 문자와 P의 1～m번 문자가 차례로 일치한다면, i를 출력하는 식이다.

### Solution
* **문자열 KMP**
```
1. Pi배열 구하기
    * Pi배열:  접두사와 접미사가 동일한 것 중, 최대 길이 저장
2. KMP 알고리즘 적용
    2-1. Pi배열을 이용하여, Pattern 비교 위치 이동
    2-2. 복잡도: O(T길이+P길이)
```

```c++
#include <iostream>
#include <string>
#include <vector>
using namespace std;
int main(){
    int cur=0, cnt=0;
    vector<int> loc;
    int pi[1000001];
    string t,p;
    getline(cin, t);
    getline(cin,p);

    //pi구하기
    int j=0;
    pi[0] = 0;
    for(int i=1; i<p.size(); i++){
        while(p[i] != p[j]){
            if(j==0){
                pi[i] = j;
                break;
            }
            j = pi[j-1];
        }
        if(p[i]==p[j]){
            pi[i] = ++j;
        }
    }

    //kmp
    j=0;
    for(int i=0; i<t.size(); i++){
        while(t[i] != p[j]){
            if(j==0) break;
            j = pi[j-1];
        }
        if(t[i] == p[j]){
            j++;
            if(j == p.size()){
                cnt++;
                loc.push_back(i-p.size()+2);
                j = pi[j-1];
            }
        }
    }

    cout<<cnt<<endl;
    for(int i=0; i<loc.size(); i++){
        cout<<loc[i]<<' ';
    }

    return 0;
}
```


# N-Queen

### 문제
N-Queen 문제는 크기가 N × N인 체스판 위에 퀸 N개를 서로 공격할 수 없게 놓는 문제이다.

N이 주어졌을 때, 퀸을 놓는 방법의 수를 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 N이 주어진다. (1 ≤ N < 15)

### 출력
첫째 줄에 퀸 N개를 서로 공격할 수 없게 놓는 경우의 수를 출력한다.

### Solution
* **백트래킹**
* DFS로 구현
* 처음 시도에는 벡터 대신 int map[15][15]에 퀸 자리를 표시하도록 했지만, 시간초과가 남.
* 따라서 아래와 같이 변경하여 연산량을 줄임
```c++
#include <iostream>
#include <cstring>
#include <vector>
using namespace std;
int n,ans=0;
int map[15][15];
vector<pair<int,int>> queens;
//int map[15][15]에 저장했더니, 검사하는 과정에서 시간초과가 나는 것 같아서 벡터 자료형에 퀸 위치 저장
bool rowcolcheck(int x, int y){

    for(int i=0; i<queens.size(); i++){
        if(queens[i].first == x || queens[i].second == y) return false;
    }

    return true;
}
bool diagonalcheck(int x, int y){

    for(int i=0; i<queens.size(); i++){
        if(abs(queens[i].first-x) == abs(queens[i].second-y)) return false;
    }

    return true;
}
int DFS(int cnt){

    if(cnt==n-1){
        ans++;
        return 1;
    }

    for(int i=0; i<n; i++){
        if(rowcolcheck(cnt+1,i) && diagonalcheck(cnt+1,i)){
            queens.push_back(make_pair(cnt+1,i));
            DFS(cnt+1);
            queens.pop_back();
        }
    }

    return 0;
}
int main(){
    cin>>n;

    memset(map,0,sizeof(map));
    for(int i=0; i<n; i++){
        queens.push_back(make_pair(0,i));
        DFS(0);
        queens.pop_back();
    }

    cout<<ans<<endl;

    return 0;
}
```

# 사다리 조작

### 문제
사다리 게임은 N개의 세로선과 M개의 가로선으로 이루어져 있다. 인접한 세로선 사이에는 가로선을 놓을 수 있는데, 각각의 세로선마다 가로선을 놓을 수 있는 위치의 개수는 H이고, 모든 세로선이 같은 위치를 갖는다. 아래 그림은 N = 5, H = 6 인 경우의 그림이고, 가로선은 없다.

![](https://onlinejudgeimages.s3-ap-northeast-1.amazonaws.com/problem/15684/1.png)

초록선은 세로선을 나타내고, 초록선과 점선이 교차하는 점은 가로선을 놓을 수 있는 점이다. 가로선은 인접한 두 세로선을 연결해야 한다. 단, 두 가로선이 연속하거나 서로 접하면 안 된다. 또, 가로선은 점선 위에 있어야 한다.

![](https://onlinejudgeimages.s3-ap-northeast-1.amazonaws.com/problem/15684/2.png)

위의 그림에는 가로선이 총 5개 있다. 가로선은 위의 그림과 같이 인접한 두 세로선을 연결해야 하고, 가로선을 놓을 수 있는 위치를 연결해야 한다.

사다리 게임은 각각의 세로선마다 게임을 진행하고, 세로선의 가장 위에서부터 아래 방향으로 내려가야 한다. 이때, 가로선을 만나면 가로선을 이용해 옆 세로선으로 이동한 다음, 이동한 세로선에서 아래 방향으로 이동해야 한다.

위의 그림에서 1번은 3번으로, 2번은 2번으로, 3번은 5번으로, 4번은 1번으로, 5번은 4번으로 도착하게 된다. 아래 두 그림은 1번과 2번이 어떻게 이동했는지 나타내는 그림이다

|  |  |
|:---:|:---:|
|![](https://onlinejudgeimages.s3-ap-northeast-1.amazonaws.com/problem/15684/3.png)|![](https://onlinejudgeimages.s3-ap-northeast-1.amazonaws.com/problem/15684/4.png)|
|1번 세로선|2번 세로선|

사다리에 가로선을 추가해서, 사다리 게임의 결과를 조작하려고 한다. 이때, i번 세로선의 결과가 i번이 나와야 한다. 그렇게 하기 위해서 추가해야 하는 가로선 개수의 최솟값을 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 세로선의 개수 N, 가로선의 개수 M, 세로선마다 가로선을 놓을 수 있는 위치의 개수 H가 주어진다. (2 ≤ N ≤ 10, 1 ≤ H ≤ 30, 0 ≤ M ≤ (N-1)×H)

둘째 줄부터 M개의 줄에는 가로선의 정보가 한 줄에 하나씩 주어진다.

가로선의 정보는 두 정수 a과 b로 나타낸다. (1 ≤ a ≤ H, 1 ≤ b ≤ N-1) b번 세로선과 b+1번 세로선을 a번 점선 위치에서 연결했다는 의미이다.

가장 위에 있는 점선의 번호는 1번이고, 아래로 내려갈 때마다 1이 증가한다. 세로선은 가장 왼쪽에 있는 것의 번호가 1번이고, 오른쪽으로 갈 때마다 1이 증가한다.

입력으로 주어지는 가로선이 서로 연속하는 경우는 없다.

### 출력
i번 세로선의 결과가 i번이 나오도록 사다리 게임을 조작하려면, 추가해야 하는 가로선 개수의 최솟값을 출력한다. 만약, 정답이 3보다 큰 값이면 -1을 출력한다. 또, 불가능한 경우에도 -1을 출력한다.

### Solution
* **백트래킹**
* 가로선 -> "조합"

```c++
#include <iostream>
#include <cstring>
using namespace std;
int n,m,h,ans=987654321;
int map[31][11];
//map[i][j]: i층에서 j세로선이 이동할 곳
//map[1][2] = 1 -> 1층에서 현재 내가 2라면, 1로 이동

bool check(){
    int cur;

    for(int i=1; i<=n; i++){
        cur = i;
        for(int j=1; j<=h; j++){
            if(map[j][cur]>0) cur = map[j][cur];
        }

        //사다리 다 내려옴
        if(cur != i) return false;
    }

    return true;
}
void line(int height, int cnt){
    if(cnt>=4) return;
    if(check()){
        ans = min(ans, cnt);
        return;
    }

    for(int i=height; i<=h; i++){
        for(int j = 1; j<n; j++){
            if(map[i][j]>0 || map[i][j+1]>0) continue;

            //가로선 추가
            map[i][j] = j+1;
            map[i][j+1] = j;
            line(i,cnt+1);
            map[i][j] = 0;
            map[i][j+1] = 0;
        }
    }

    return;
}

int main(){

    int heighttmp,loctmp;
    memset(map,0,sizeof(map));

    cin>>n>>m>>h;
    for (int i = 0; i < m; i++) {
        cin>>heighttmp>>loctmp;
        map[heighttmp][loctmp] = loctmp+1;
        map[heighttmp][loctmp+1] = loctmp;
    }

    line(1,0);
    if(ans==987654321) cout<<-1<<endl;
    else cout<<ans<<endl;

    return 0;
}
```

# 즐거운 단어

### 문제
상근이는 자신이 다니는 학교에서 영어단어를 가장 많이 외우고 있다. 그 비법은 바로 조기교육이었다. 상근이는 젖병을 물기도 전에 영어 단어를 외웠다. 따라서, 지금은 자리에 앉으면 사전을 만들 수 있을 정도로 많이 외우게 되었다.

더 이상 외울 단어가 없어진 상근이는 이제 단어를 만들기로 결심했다.

상근이는 단어는 두 종류, 즐거운 단어와 즐겁지 않은 단어로 분류할 수 있다고 생각한다. 새로운 단어를 만들기 위해 즐겁지 않은 단어를 공책에 적는다. 그 다음, 보기 싫은 알파벳을 지우개로 지우고 그 자리에 밑 줄(_)을 적는다. 이렇게 보기 싫은 단어를 모두 지운 다음에는 즐거운 단어를 만들 수 있도록 밑 줄에 알파벳을 적는다.

상근이에게 즐거운 단어란, 모음(A,E,I,O,U)이 연속해서 3번, 자음(모음을 제외한 나머지 알파벳)이 연속해서 3번 나오지 않아야 한다. 또, L을 반드시 포함해야 한다.

상근이게 보기 싫은 알파벳을 지운 단어가 주어졌을 때, 즐거운 단어를 만들 수 있는 경우의 수를 세는 프로그램을 작성하시오.

### 입력
첫째 줄에 상근이가 공책에 적은 단어가 주어진다. 단어의 길이는 최대 100이고, 알파벳 대문자와 밑 줄(_)로만 이루어져 있다. 단어에 포함된 밑 줄의 개수는 최대 10이다.

### 출력
첫째 줄에, 밑 줄을 알파벳으로 바꿔 즐거운 단어를 만들 수 있는 경우의 수를 출력한다.

### Solution
1. L 포함
2. 모음 3개 연속 X
3. 자음 3개 연속 X

``` c++
#include <iostream>
using namespace std;
string input;
int Nsize;
long long int tracking(int vcnt, int ccnt, int lcnt, int idx){
    long long int ans=0;
    //자음, 모음 연속 3개 막기
    if(vcnt>=3 || ccnt>=3 || lcnt>=3) return 0;

    if(idx==Nsize){
        //L포함
        if(lcnt>0) return 1;
        return 0;
    }

    if(input[idx]=='_'){
        ans += (5*tracking(vcnt+1, 0, lcnt, idx+1));
        ans += (20*tracking(0, ccnt+1, lcnt, idx+1));
        ans += tracking(0,ccnt+1, lcnt+1, idx+1);
    }
    else{
        switch(input[idx]){
            case 'A': case 'E': case 'I': case 'O': case 'U':
                ans = tracking(vcnt+1,0,lcnt,idx+1);
                break;
            case 'L':
                ans = tracking(0,ccnt+1,lcnt+1,idx+1);
                break;
            default:
                ans = tracking(0, ccnt+1, lcnt, idx+1);
                break;
        }
    }

    return ans;
}
int main(){
    cin>>input;
    //1. L 포함
    //2. 모음 3개 연속 X
    //3. 자음 3개 연속 X
   Nsize = input.size();
   cout<< tracking(0,0,0,0)<<endl;

    return 0;
}
```

# 저울

### 문제
하나의 양팔 저울을 이용하여 물건의 무게를 측정하려고 한다. 이 저울의 양 팔의 끝에는 물건이나 추를 올려놓는 접시가 달려 있고, 양팔의 길이는 같다. 또한, 저울의 한쪽에는 저울추들만 놓을 수 있고, 다른 쪽에는 무게를 측정하려는 물건만 올려놓을 수 있다.

![](https://www.acmicpc.net/upload/images/Screen%20Shot%202012-09-07%20at%20%EC%98%A4%ED%9B%84%203_42_35.png)

무게가 양의 정수인 N개의 저울추가 주어질 때, 이 추들을 사용하여 측정할 수 없는 양의 정수 무게 중 최솟값을 구하는 프로그램을 작성하시오.

예를 들어, 무게가 각각 3, 1, 6, 2, 7, 30, 1인 7개의 저울추가 주어졌을 때, 이 추들로 측정할 수 없는 양의 정수 무게 중 최솟값은 21이다. 

### 입력
첫 째 줄에는 저울추의 개수를 나타내는 양의 정수 N이 주어진다. N은 1 이상 1,000 이하이다. 둘째 줄에는 저울추의 무게를 나타내는 N개의 양의 정수가 빈칸을 사이에 두고 주어진다. 각 추의 무게는 1이상 1,000,000 이하이다.

### 출력
첫째 줄에 주어진 추들로 측정할 수 없는 양의 정수 무게 중 최솟값을 출력한다.

### Solution
```
    //1,1,2,3,6,7,30
    //추의 개수만큼 돌기
    //1~sum의 무게까지
    //sum+1, 추의 무게를 비교
    // => 추가 sum+1보다 크지 않으면 sum에 추 더하기
    // => 추로 1~sum까지 만들 수 있다는 것

    // ex) 1,1,4
    // sum+1==추 => 추 자신으로 만들 수 있음
    // sum+1<추 => 앞의 추들로 만들 수 있음.
```

```c++
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
int n;
vector<int> chu;

int main(){
    int tmp;

    cin>>n;
    for(int i=0; i<n; i++){
        cin>>tmp;
        chu.push_back(tmp);
    }
    sort(chu.begin(), chu.end());

    int sum=0;
    for(int i=0; i<n; i++){
        if(sum+1 >= chu[i]){
            sum += chu[i];
        }
        else{
            break;
        }
    }

    cout<<sum+1<<endl;

    return 0;
}
```

# 배

### 문제
지민이는 항구에서 일한다. 그리고 화물을 배에 실어야 한다. 모든 화물은 박스에 안에 넣어져 있다. 항구에는 크레인이 N대 있고, 1분에 박스를 하나씩 배에 실을 수 있다. 모든 크레인은 동시에 움직인다.

각 크레인은 무게 제한이 있다. 이 무게 제한보다 무거운 박스는 크레인으로 움직일 수 없다. 모든 박스를 배로 옮기는데 드는 시간의 최솟값을 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 N이 주어진다. N은 50보다 작거나 같은 자연수이다. 둘째 줄에는 각 크레인의 무게 제한이 주어진다. 이 값은 1,000,000보다 작거나 같다. 셋째 줄에는 박스의 수 M이 주어진다. M은 10,000보다 작거나 같은 자연수이다. 넷째 줄에는 각 박스의 무게가 주어진다. 이 값도 1,000,000보다 작거나 같은 자연수이다.

### 출력
첫째 줄에 모든 박스를 배로 옮기는데 드는 시간의 최솟값을 출력한다. 만약 모든 박스를 배로 옮길 수 없으면 -1을 출력한다.

### Solution
```c++
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
int n,m;
vector<int> cranes;
vector<int> boxes;
bool compare(int i, int j){
    return j<i;
}
int main(){
    int tmp;
    cin>>n;
    for(int i=0; i<n; i++){
        cin>>tmp;
        cranes.push_back(tmp);
    }
    cin>>m;
    for(int i=0; i<m; i++){
        cin>>tmp;
        boxes.push_back(tmp);
    }

    sort(cranes.begin(), cranes.end(),compare);
    sort(boxes.begin(), boxes.end(),compare);

    // 각 크레인에 1분에 박스 하나씩 실을 수 있음.
    // 크레인 최대 무게 < 박스 무게 -> -1 (실을 수 없음)
    int ans=0;
    if(cranes[0] < boxes[0]){
        ans = -1;
    }
    else{
        while(boxes.size()>0){
            ans++;
            for(int i=0; i<cranes.size(); i++){
                for(int j=0; j<boxes.size(); j++){
                    if(cranes[i] >= boxes[j]){
                        boxes.erase(boxes.begin()+j);
                        break;
                    }
                }
            }
        }
    }

    cout<<ans<<endl;

    return 0;
}
```

# PPAP

### 문제
bryan은 PPAP를 좋아한다. bryan은 어떻게 하면 사람들에게 PPAP를 전파할 수 있을까 고민하던 중 PPAP 문자열이라는 것을 고안하게 되었다.

PPAP 문자열은 문자열 P에서 시작하여, 문자열 내의 P를 PPAP로 바꾸는 과정을 반복하여 만들 수 있는 문자열로 정의된다. 정확하게는 다음과 같이 정의된다.

P는 PPAP 문자열이다.
PPAP 문자열에서 P 하나를 PPAP로 바꾼 문자열은 PPAP 문자열이다.
예를 들어 PPAP는 PPAP 문자열이다. 또한, PPAP의 두 번째 P를 PPAP로 바꾼 PPPAPAP 역시 PPAP 문자열이다.

문자열이 주어졌을 때, 이 문자열이 PPAP 문자열인지 아닌지를 알려주는 프로그램을 작성하여라.

### 입력
첫 번째 줄에 문자열이 주어진다. 문자열은 대문자 알파벳 P와 A로만 이루어져 있으며, 문자열의 길이는 1 이상 1,000,000 이하이다.

### 출력
첫 번째 줄에 주어진 문자열이 PPAP 문자열이면 PPAP를, 아닌 경우 NP를 출력한다.

### Solution

```c++
#include <iostream>
#include <stack>
using namespace std;
int main(){
    string input;
    int ans=0, cnt=0; //cnt: P의 갯수
    cin>>input;

    for(int i=0; i<input.size(); i++){
        if(input[i] =='P') cnt++;
        else if(cnt>=2 && input[i+1]=='P'){
            //현재 내가 A일 때, PPAP 만들 수 있는 조건
            cnt--; //PPAP -> P로 치환시 P의 갯수 감소
            i++;
        }
        else{
            //A인데, PPAP가 안 됨.
            cout<<"NP"<<endl;
            return 0;
        }
    }

    if(cnt==1) cout<<"PPAP"<<endl;
    else cout<<"NP"<<endl;
}
```

# 주식

### 문제
홍준이는 요즘 주식에 빠져있다. 그는 미래를 내다보는 눈이 뛰어나, 날 별로 주가를 예상하고 언제나 그게 맞아떨어진다. 매일 그는 아래 세 가지 중 한 행동을 한다.

주식 하나를 산다.
원하는 만큼 가지고 있는 주식을 판다.
아무것도 안한다.
홍준이는 미래를 예상하는 뛰어난 안목을 가졌지만, 어떻게 해야 자신이 최대 이익을 얻을 수 있는지 모른다. 따라서 당신에게 날 별로 주식의 가격을 알려주었을 때, 최대 이익이 얼마나 되는지 계산을 해달라고 부탁했다.

예를 들어 날 수가 3일이고 날 별로 주가가 10, 7, 6일 때, 주가가 계속 감소하므로 최대 이익은 0이 된다. 그러나 만약 날 별로 주가가 3, 5, 9일 때는 처음 두 날에 주식을 하나씩 사고, 마지막날 다 팔아 버리면 이익이 10이 된다.

### 입력
입력의 첫 줄에는 테스트케이스 수를 나타내는 자연수 T가 주어진다. 각 테스트케이스 별로 첫 줄에는 날의 수를 나타내는 자연수 N(2 ≤ N ≤ 1,000,000)이 주어지고, 둘째 줄에는 날 별 주가를 나타내는 N개의 자연수들이 공백으로 구분되어 순서대로 주어진다. 날 별 주가는 10,000이하다.

### 출력
각 테스트케이스 별로 최대 이익을 나타내는 정수 하나를 출력한다. 답은 부호있는 64bit 정수형으로 표현 가능하다.

### Solution
* **그리디 알고리즘**
* 뒤에서부터 계산하면, 언제 최대 이익을 내며 팔 수 있을지 알 수 있음.
* 답은 부호있는 64bit 정수형으로 표현 가능하다. -> **long long**

```c++
#include <iostream>
#include <vector>
using namespace std;
int t,n;
vector<int> stocks;
long long solve(){
    long long profit=0, max_stock=0;

    for(int i=n-1; i>=0; i--){
        if(stocks[i] > max_stock){
            max_stock = stocks[i];
        }
        else if(stocks[i] < max_stock){
            //차익
            profit += (max_stock - stocks[i]);
        }
    }

    return profit;
}
int main(){
    int tmp;

    cin>>t;
    for(int i=0; i<t; i++){
        cin>>n;
        for(int j=0; j<n; j++){
            cin>>tmp;
            stocks.push_back(tmp);
        }
        cout<< solve() <<endl;

        stocks.clear();
    }

    return 0;
}
```

# 센서

### 문제
한국도로공사는 고속도로의 유비쿼터스화를 위해 고속도로 위에 N개의 센서를 설치하였다. 문제는 이 센서들이 수집한 자료들을 모으고 분석할 몇 개의 집중국을 세우는 일인데, 예산상의 문제로, 고속도로 위에 최대 K개의 집중국을 세울 수 있다고 한다.

각 집중국은 센서의 수신 가능 영역을 조절할 수 있다. 집중국의 수신 가능 영역은 고속도로 상에서 연결된 구간으로 나타나게 된다. N개의 센서가 적어도 하나의 집중국과는 통신이 가능해야 하며, 집중국의 유지비 문제로 인해 각 집중국의 수신 가능 영역의 길이의 합을 최소화해야 한다.

편의를 위해 고속도로는 평면상의 직선이라고 가정하고, 센서들은 이 직선 위의 한 기점인 원점으로부터의 정수 거리의 위치에 놓여 있다고 하자. 따라서, 각 센서의 좌표는 정수 하나로 표현된다. 이 상황에서 각 집중국의 수신 가능영역의 거리의 합의 최솟값을 구하는 프로그램을 작성하시오. 단, 집중국의 수신 가능영역의 길이는 0 이상이며 모든 센서의 좌표가 다를 필요는 없다.

### 입력
첫째 줄에 센서의 개수 N(1<=N<=10,000), 둘째 줄에 집중국의 개수 K(1<=K<=1000)가 주어진다. 셋째 줄에는 N개의 센서의 좌표가 한 개의 정수로 N개 주어진다. 각 좌표 사이에는 빈 칸이 하나 이상 있으며, 좌표의 절댓값은 1,000,000 이하이다.

### 출력
첫째 줄에 문제에서 설명한 최대 K개의 집중국의 수신 가능 영역의 길이의 합의 최솟값을 출력한다.

### Solution
* **그리디 알고리즘**
* 문제 해석 -> 고속도로를 K개의 구간으로 나눔 -> 그 구간들 길이의 합이 최소가 되도록
* K개 구간으로 나눌 것이므로 각 구간들의 거리 차는 K-1개가 필요
* diff.size()->size_t형을 반환

```c++
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;

int n,k;
long long ans=0;
vector<int> v;
vector<int> diff;

int main(){
    int tmp;

    cin>>n>>k;
    for(int i=0; i<n; i++){
        cin>>tmp;
        v.push_back(tmp);
    }
    sort(v.begin(), v.end());
    //1,3,6,6,7,9 -> K개 구간으로 나눠야 함
    //차: 2,3,1,2 ->k-1개 제거 후 합
    for(int i=0; i<n-1; i++){
        if(v[i+1]-v[i]<1) continue;
        diff.push_back(v[i+1]-v[i]);
    }
    sort(diff.begin(), diff.end());
    //1,2,2,3
    int diffsize = diff.size();
    //그냥 diff.size() 사용하면 런타임 에러 (diff.size()->size_t형을 반환하므로)
    //꼭 int 형으로 변환해주어야 함.
    for(int i=0; i<diffsize-(k-1); i++){
        ans += diff[i];
    }

    cout<<ans<<endl;

    return 0;
}
```

# 도시 분할 계획

### 문제
동물원에서 막 탈출한 원숭이 한 마리가 세상구경을 하고 있다. 그러다가 평화로운 마을에 가게 되었는데, 그곳에서는 알 수 없는 일이 벌어지고 있었다.

마을은 N개의 집과 그 집들을 연결하는 M개의 길로 이루어져 있다. 길은 어느 방향으로든지 다닐 수 있는 편리한 길이다. 그리고 각 길마다 길을 유지하는데 드는 유지비가 있다.

마을의 이장은 마을을 두 개의 분리된 마을로 분할할 계획을 가지고 있다. 마을이 너무 커서 혼자서는 관리할 수 없기 때문이다. 마을을 분할할 때는 각 분리된 마을 안에 집들이 서로 연결되도록 분할해야 한다. 각 분리된 마을 안에 있는 임의의 두 집 사이에 경로가 항상 존재해야 한다는 뜻이다. 마을에는 집이 하나 이상 있어야 한다.

그렇게 마을의 이장은 계획을 세우다가 마을 안에 길이 너무 많다는 생각을 하게 되었다. 일단 분리된 두 마을 사이에 있는 길들은 필요가 없으므로 없앨 수 있다. 그리고 각 분리된 마을 안에서도 임의의 두 집 사이에 경로가 항상 존재하게 하면서 길을 더 없앨 수 있다. 마을의 이장은 위 조건을 만족하도록 길들을 모두 없애고 나머지 길의 유지비의 합을 최소로 하고 싶다. 이것을 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 집의 개수N, 길의 개수M이 주어진다. N은 2이상 100,000이하인 정수이고, M은 1이상 1,000,000이하인 정수이다. 그 다음 줄부터 M줄에 걸쳐 길의 정보가 A B C 세 개의 정수로 주어지는데 A번 집과 B번 집을 연결하는 길의 유지비가 C (1 ≤ C ≤ 1,000)라는 뜻이다.

### 출력
첫째 줄에 없애고 남은 길 유지비의 합의 최솟값을 출력한다.

### Solution
* **최소 스패닝 트리**
* 1. 최소 비용으로 모든 마을 연결
* 2. 그 중 가장 큰 비용 삭제 -> 마을이 두 개로 분리됨

```c++
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
int n,m;
vector<pair<pair<int,int>,int>> roads; //<<마을,마을>, 유지비>
vector<int> parent;
bool compare(pair<pair<int,int>,int> a, pair<pair<int,int>,int> b){
    return a.second < b.second;
}
int find(int u){
    if(u==parent[u]) return u;

//  return find(parent[u]); 하면 시간초과 남.
    return parent[u] = find(parent[u]);
}
void merge(int u, int v){
    u = find(u);
    v = find(v);
    if(u==v) //합치면 순환이라는 뜻이므로 합치면 안 됨
        return;
    parent[u] = v;
}
int main(){
    int a,b,c, cost,sum=0, u,v, max_cost=0;

    cin>>n>>m;
    for(int i=0; i<m; i++){
        cin>>a>>b>>c;
        roads.push_back(make_pair(make_pair(a,b),c));
    }

    //유지비 오름차순 정렬
    sort(roads.begin(), roads.end(), compare);
    //초기화
    for(int i=0; i<=n; i++) parent.push_back(i);
    //계산 -> 최소비용으로 모든 마을 연결하는 것
    for(int i=0; i<roads.size(); i++){
        cost = roads[i].second;
        u = roads[i].first.first;
        v = roads[i].first.second;

        if(find(u)==find(v)) continue;
        merge(u,v);
        sum += cost;
        max_cost = max(max_cost,cost);

        //cout<<cost<<' '<<sum<<endl;
    }
    cout<<sum-max_cost; //최대 비용 삭제하면 마을 분리됨

    return 0;
}
```


# 알고스팟

### 문제
알고스팟 운영진이 모두 미로에 갇혔다. 미로는 N*M 크기이며, 총 1*1크기의 방으로 이루어져 있다. 미로는 빈 방 또는 벽으로 이루어져 있고, 빈 방은 자유롭게 다닐 수 있지만, 벽은 부수지 않으면 이동할 수 없다.

알고스팟 운영진은 여러명이지만, 항상 모두 같은 방에 있어야 한다. 즉, 여러 명이 다른 방에 있을 수는 없다. 어떤 방에서 이동할 수 있는 방은 상하좌우로 인접한 빈 방이다. 즉, 현재 운영진이 (x, y)에 있을 때, 이동할 수 있는 방은 (x+1, y), (x, y+1), (x-1, y), (x, y-1) 이다. 단, 미로의 밖으로 이동 할 수는 없다.

벽은 평소에는 이동할 수 없지만, 알고스팟의 무기 AOJ를 이용해 벽을 부수어 버릴 수 있다. 벽을 부수면, 빈 방과 동일한 방으로 변한다.

만약 이 문제가 알고스팟에 있다면, 운영진들은 궁극의 무기 sudo를 이용해 벽을 한 번에 다 없애버릴 수 있지만, 안타깝게도 이 문제는 Baekjoon Online Judge에 수록되어 있기 때문에, sudo를 사용할 수 없다.

현재 (1, 1)에 있는 알고스팟 운영진이 (N, M)으로 이동하려면 벽을 최소 몇 개 부수어야 하는지 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 미로의 크기를 나타내는 가로 크기 M, 세로 크기 N (1 ≤ N, M ≤ 100)이 주어진다. 다음 N개의 줄에는 미로의 상태를 나타내는 숫자 0과 1이 주어진다. 0은 빈 방을 의미하고, 1은 벽을 의미한다.

(1, 1)과 (N, M)은 항상 뚫려있다.

### 출력
첫째 줄에 알고스팟 운영진이 (N, M)으로 이동하기 위해 벽을 최소 몇 개 부수어야 하는지 출력한다.


### Solution
* **BFS**
* 다익스트라, 그래프 이론 문제라고 한다

```c++
#include <iostream>
#include <cstring>
#include <queue>

using namespace std;

int main(){
    int M,N;
    int map[101][101];
    int move[101][101];
    int route[4][2] = {{0,1},{1,0},{0,-1},{-1,0}};
    memset(map, 0, sizeof(map));

    cin>>M>>N;
    string s;
    for(int i=1; i<=N; i++){
        cin>>s;
        for(int j=1; j<=M; j++){
            map[i][j] = s[j-1] - '0';
            move[i][j] = 987654321; //memset은 0만 가능해서 여기서 초기화해줌
        }
    }

    queue<pair<int,int>> q;
    int x,y,dx,dy;
    q.push({1,1});
    move[1][1] = 0;
    while(!q.empty()){
        x = q.front().first, y = q.front().second;
        q.pop();
        for(int i=0; i<4; i++){
            dx=x+route[i][0], dy=y+route[i][1];
            if(dx>0&&dy>0&&dx<=N&&dy<=M){
                if(map[dx][dy] && move[dx][dy] > move[x][y]+1){ //move 값 변화가 있을 때만 queue에 넣어서 메모리 초과 막음
                    move[dx][dy] = move[x][y]+1;
                    q.push({dx,dy});
                }
                else if(!map[dx][dy] && move[dx][dy] > move[x][y]){ //move 값 변화가 있을 때만 queue에 넣어서 메모리 초과 막음
                    move[dx][dy] = move[x][y];
                    q.push({dx,dy});
                }

            }
        }
    }

    cout<<move[N][M];

    return 0;
}
```


# 사회망 서비스(SNS)

### 문제
페이스북, 트위터, 카카오톡과 같은 사회망 서비스(SNS)가 널리 사용됨에 따라, 사회망을 통하여 사람들이 어떻게 새로운 아이디어를 받아들이게 되는가를 이해하는 문제가 중요해졌다. 사회망에서 사람들의 친구 관계는 그래프로 표현할 수 있는데,  이 그래프에서 사람은 정점으로 표현되고, 두 정점을 잇는 에지는 두 정점으로 표현되는 두 사람이 서로 친구 관계임을 표현한다. 

예를 들어, 철수와 영희, 철수와 만수, 영희와 순희가 서로 친구 관계라면 이를 표현하는 친구 관계 그래프는 다음과 같다. 

![](https://www.acmicpc.net/upload/images/asdasdasasdas.png)

친구 관계 그래프를 이용하면 사회망 서비스에서 어떤 새로운 아이디어가 전파되는 과정을 이해하는데 도움을 줄 수 있다. 어떤 새로운 아이디어를 먼저 받아들인 사람을 얼리 아답터(early adaptor)라고 하는데, 사회망 서비스에 속한 사람들은 얼리 아답터이거나 얼리 아답터가 아니다. 얼리 아답터가 아닌 사람들은 자신의 모든 친구들이 얼리 아답터일 때만 이 아이디어를 받아들인다. 

어떤 아이디어를 사회망 서비스에서 퍼뜨리고자 할 때, 가능한 한 최소의 수의 얼리 아답터를 확보하여 모든 사람이 이 아이디어를 받아들이게 하는  문제는 매우 중요하다. 

일반적인 그래프에서 이 문제를 푸는 것이 매우 어렵다는 것이 알려져 있기 때문에, 친구 관계 그래프가 트리인 경우, 즉 모든 두 정점 사이에 이들을 잇는 경로가 존재하면서 사이클이 존재하지 않는 경우만 고려한다. 

예를 들어, 8명의 사람으로 이루어진 다음 친구 관계 트리를 생각해보자. 2, 3, 4번 노드가 표현하는 사람들이 얼리 아답터라면, 얼리 아답터가 아닌 사람들은 자신의 모든 친구가 얼리 아답터이기 때문에 새로운 아이디어를 받아들인다.

![](https://www.acmicpc.net/upload/images/trtrtrtrtr.png)

친구 관계 트리가 주어졌을 때, 모든 개인이 새로운 아이디어를 수용하기 위하여 필요한 최소 얼리 어답터의 수를 구하는 프로그램을 작성하시오.

### 입력
첫 번째 줄에는 친구 관계 트리의 정점 개수 N이 주어진다. 단, 2 <= N <= 1,000,000이며, 각 정점은 1부터 N까지 일련번호로 표현된다. 두 번째 줄부터 N-1개의 줄에는 각 줄마다 친구 관계 트리의 에지 (u, v)를 나타내는 두 정수 u 와 v가 하나의 빈칸을 사이에 두고 주어진다. 

### 출력
주어진 친구 관계 그래프에서 아이디어를 전파하는데 필요한 얼리 아답터의 최소 수를 하나의 정수로 출력한다.


### Solution
* **Segment Fault**
*  vector<int> friends[1000001]; -> 이 정도 크기로 선언하니까 나는 에러인듯

```
<접근법>
* friends 벡터 => 자식노드들 저장
* friends_reverse 벡터 => 부모 노드 저장
* notConvinced => 설득되지 않은 정점들 저장.

1. 제일 하단 노드의 부모를 얼리어답터로 선정
   -> 제일 하단 노드 설득 완료(notConvinced에서 제거)
   -> 제일 하단 노드의 부모이므로 friends[parent] clear 시켜버림.

2. earlyAdapters(set)
   -> ans로 옮김 (나중에 clear해주려고)
   -> notConvinced에서 제거
   -> 얼리어답터를 자식노드로 가지고 있으면, 요소 제거
   -> clear

3. notConvince.empty() 될때까지 돌기
4. 최종적으로 ans.size()가 정답

=> 입력 시, 부모, 자식노드가 거꾸로 주어지면 해결 불가
```

```c++
#include <iostream>
#include <vector>
#include <set>

using namespace std;

int main(){

    int N,a,b,parent;
    vector<int> friends[1000001]; //사이즈 수정해야 함
    vector<int> friends_reverse[1000001];
    set<int> earlyAdapters;
    set<int> ans;
    set<int> notConvinced;

    cin>>N;


    for(int i=1; i<=N-1; i++){
        cin>>a>>b;
        friends[a].push_back(b);
        friends_reverse[b].push_back(a);
        notConvinced.insert(i);
    }
    notConvinced.insert(N);

    //얼리 아답터가 아닌 사람들은 자신의 모든 친구들이 얼리 아답터일때만 아이디어를 받아들인다.
    while(!notConvinced.empty()){
        for(int i=1; i<=N; i++){
            if(notConvinced.find(i)!=notConvinced.end()
                && friends[i].empty()){ //제일 하단 노드
                parent = friends_reverse[i][0];
                earlyAdapters.insert(parent);
                notConvinced.erase(notConvinced.find(i));
                friends[parent].clear();
            }
        }

        for(auto j: earlyAdapters){
            ans.insert(j);
            notConvinced.erase(notConvinced.find(j));
            for(int i=1; i<=N; i++){
                for(int k=0; k<friends[i].size(); k++){
                    if(j != friends[i][k]) continue;
                    friends[i].erase(friends[i].begin()+k);
                }

            }
        }
        earlyAdapters.clear();

    }

    cout<<ans.size()<<endl;

    return 0;
}

```

# DSLR

### 문제
네 개의 명령어 D, S, L, R 을 이용하는 간단한 계산기가 있다. 이 계산기에는 레지스터가 하나 있는데, 이 레지스터에는 0 이상 10,000 미만의 십진수를 저장할 수 있다. 각 명령어는 이 레지스터에 저장된 n을 다음과 같이 변환한다. n의 네 자릿수를 d1, d2, d3, d4라고 하자(즉 n = ((d1 × 10 + d2) × 10 + d3) × 10 + d4라고 하자)

1. D: D 는 n을 두 배로 바꾼다. 결과 값이 9999 보다 큰 경우에는 10000 으로 나눈 나머지를 취한다. 그 결과 값(2n mod 10000)을 레지스터에 저장한다.
2. S: S 는 n에서 1 을 뺀 결과 n-1을 레지스터에 저장한다. n이 0 이라면 9999 가 대신 레지스터에 저장된다.
3. L: L 은 n의 각 자릿수를 왼편으로 회전시켜 그 결과를 레지스터에 저장한다. 이 연산이 끝나면 레지스터에 저장된 네 자릿수는 왼편부터 d2, d3, d4, d1이 된다.
4. R: R 은 n의 각 자릿수를 오른편으로 회전시켜 그 결과를 레지스터에 저장한다. 이 연산이 끝나면 레지스터에 저장된 네 자릿수는 왼편부터 d4, d1, d2, d3이 된다.
위에서 언급한 것처럼, L 과 R 명령어는 십진 자릿수를 가정하고 연산을 수행한다. 예를 들어서 n = 1234 라면 여기에 L 을 적용하면 2341 이 되고 R 을 적용하면 4123 이 된다.

여러분이 작성할 프로그램은 주어진 서로 다른 두 정수 A와 B(A ≠ B)에 대하여 A를 B로 바꾸는 최소한의 명령어를 생성하는 프로그램이다. 예를 들어서 A = 1234, B = 3412 라면 다음과 같이 두 개의 명령어를 적용하면 A를 B로 변환할 수 있다.

1234 →L 2341 →L 3412
1234 →R 4123 →R 3412

따라서 여러분의 프로그램은 이 경우에 LL 이나 RR 을 출력해야 한다.

n의 자릿수로 0 이 포함된 경우에 주의해야 한다. 예를 들어서 1000 에 L 을 적용하면 0001 이 되므로 결과는 1 이 된다. 그러나 R 을 적용하면 0100 이 되므로 결과는 100 이 된다.

### 입력
프로그램 입력은 T 개의 테스트 케이스로 구성된다. 테스트 케이스 개수 T 는 입력의 첫 줄에 주어진다. 각 테스트 케이스로는 두 개의 정수 A와 B(A ≠ B)가 공백으로 분리되어 차례로 주어지는데 A는 레지스터의 초기 값을 나타내고 B는 최종 값을 나타낸다. A 와 B는 모두 0 이상 10,000 미만이다.

### 출력
A에서 B로 변환하기 위해 필요한 최소한의 명령어 나열을 출력한다. 가능한 명령어 나열이 여러가지면, 아무거나 출력한다.

### Solution
* **BFS**
* 런타임에러 OutofBounds 어디서나는지 모르겠음

```c++
#include <iostream>
#include <string>
#include <queue>
#include <cstring>
using namespace std;
int main(){

    int T,A,B, cur=0, next=0;
    string ans="", cmd="";
    bool visited[10000];
    cin>>T;

    for(int i=0; i<T; i++){
        cin>>A>>B;

        memset(visited, false, sizeof(visited));
        queue<pair<int, string>> q;
        q.push({A,""});
        visited[A] = 1;

        while(!q.empty()){
            cur = q.front().first;
            cmd = q.front().second;
            if(cur==B) break;
            q.pop();

            // D: 2n mod 10000
            next = cur*2 % 10000;
            if(!visited[next]){
                visited[next] = 1;
                q.push({next,cmd+"D"});
            }

            // S: n-1 (if n==0 then 9999)
            if(cur==0) next=9999;
            else next = cur-1;
            if(!visited[next]){
                visited[next] = 1;
                q.push({next,cmd+"S"});
            }

            // L: 2341
            next = (cur%1000)*10 + cur/1000;
            if(!visited[next]){
                visited[next] = 1;
                q.push({next,cmd+"L"});
            }

            // R: 4123
            next = cur%10 * 1000 + cur/10;
            if(!visited[next]) {
                visited[next] = 1;
                q.push({next,cmd+"R"});
            }
        }
        cout<<cmd<<endl;
    }

    return 0;
}
```

# 공항

### 문제
오늘은 신승원의 생일이다.

박승원은 생일을 맞아 신승원에게 인천국제공항을 선물로 줬다.

공항에는 G개의 게이트가 있으며 각각은 1에서 G까지의 번호를 가지고 있다.

공항에는 P개의 비행기가 순서대로 도착할 예정이며, 당신은 i번째 비행기를 1번부터 gi (1 ≤ gi ≤ G) 번째 게이트중 하나에 영구적으로 도킹하려 한다. 비행기가 어느 게이트에도 도킹할 수 없다면 공항이 폐쇄되고, 이후 어떤 비행기도 도착할 수 없다.

신승원은 가장 많은 비행기를 공항에 도킹시켜서 박승원을 행복하게 하고 싶어한다. 승원이는 비행기를 최대 몇 대 도킹시킬 수 있는가?

### 입력
첫 번째 줄에는 게이트의 수 G (1 ≤ G ≤ 105)가 주어진다.

두 번째 줄에는 비행기의 수 P (1 ≤ P ≤ 105)가 주어진다.

이후 P개의 줄에 gi (1 ≤ gi ≤ G) 가 주어진다.

### 출력
승원이가 도킹시킬 수 있는 최대의 비행기 수를 출력한다.

### Solution
* **Union Find** -> Kruskal이랑 비슷
* Greedy -> 1부터 도킹할 경우, 5%에서 시간초과 & gi부터 도킹할 경우, 73%에서 시간초과

```c++
//10775
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;
int G,P,tmp,ans=0;
vector<int> planes;
bool gates[100001];
int parent[100001];
int find(int cur){
    int root = parent[cur];

    if(root==0) return -1;
    else if(!gates[root]) return root;
    else{
        root = find(root);
        parent[cur] = root;
        return root;
    }
}

int solve(){
    int cur, next;
    for(int i=1; i<=P; i++){
        cur = planes[i];
        if(!gates[cur]){
            //해당 게이트가 비어있는 경우
            gates[cur] = 1;
            parent[cur]--;
        }
        else{
            //해당 게이트가 차있는 경우
            next = find(cur); //다른 게이트 찾기
            if(next==-1) return i-1;
            else{
                gates[next] = true;
                parent[next] = parent[next-1];
            }
        }
    }

    return P;
}

int main() {

    memset(gates,false,sizeof(gates));
    cin >> G >> P;

    planes.push_back(0);
    for(int i=1; i<=P; i++){
        cin>>tmp;
        planes.push_back(tmp);
        parent[i] = i;
    }

    ans = solve();
    cout<< ans;

    return 0;
}

//////////////////////////////
//입력받으며 greedy하는 방식 -> 73%에서 시간초과

#include <iostream>
#include <vector>
#include <cstring>
using namespace std;
int G,P,tmp,ans=0;
vector<int> planes;
bool gates[100001];

int main() {

    memset(gates,false,sizeof(gates));
    cin >> G >> P;

    int flag;
    for(int i=0; i<P; i++){
        flag=0;
        cin>>tmp;
        //planes.push_back(tmp);

        if(!gates[tmp]){
            gates[tmp]=1;
            flag=1;
            ans++;
        }
        else{
            while(tmp>0){
                tmp--;
                if(!gates[tmp] && tmp>=1){
                    gates[tmp] = 1;
                    flag=1;
                    ans++;
                    break;
                }
            }
        }

        if(!flag) break;
    }

    cout<< ans;

    return 0;
}
```



# 레이저 통신

### 문제
크기가 1×1인 정사각형으로 나누어진 W×H 크기의 지도가 있다. 지도의 각 칸은 빈 칸이거나 벽이며, 두 칸은 'C'로 표시되어 있는 칸이다.

'C'로 표시되어 있는 두 칸을 레이저로 통신하기 위해서 설치해야 하는 거울 개수의 최솟값을 구하는 프로그램을 작성하시오. 레이저로 통신한다는 것은 두 칸을 레이저로 연결할 수 있음을 의미한다.

레이저는 C에서만 발사할 수 있고, 빈 칸에 거울('/', '\')을 설치해서 방향을 90도 회전시킬 수 있다. 

아래 그림은 H = 8, W = 7인 경우이고, 빈 칸은 '.', 벽은 '*'로 나타냈다. 왼쪽은 초기 상태, 오른쪽은 최소 개수의 거울을 사용해서 두 'C'를 연결한 것이다.
```
7 . . . . . . .         7 . . . . . . .
6 . . . . . . C         6 . . . . . /-C
5 . . . . . . *         5 . . . . . | *
4 * * * * * . *         4 * * * * * | *
3 . . . . * . .         3 . . . . * | .
2 . . . . * . .         2 . . . . * | .
1 . C . . * . .         1 . C . . * | .
0 . . . . . . .         0 . \-------/ .
  0 1 2 3 4 5 6           0 1 2 3 4 5 6
```

### 입력
첫째 줄에 W와 H가 주어진다. (1 ≤ W, H ≤ 100)

둘째 줄부터 H개의 줄에 지도가 주어진다. 지도의 각 문자가 의미하는 것은 다음과 같다.

* .: 빈 칸
* *: 벽
* C: 레이저로 연결해야 하는 칸
'C'는 항상 두 개이고, 레이저로 연결할 수 있는 입력만 주어진다.

### 출력
첫째 줄에 C를 연결하기 위해 설치해야 하는 거울 개수의 최솟값을 출력한다.


### Solution
* **BFS**
* 반례) https://bingorithm.tistory.com/2

```c++
#include <iostream>
#include <queue>
#include <vector>
#include <cstring>
#include <cmath>
using namespace std;
int W,H, ans=987654321;
char arr[102][102];
int visited[102][102]; //거울 수 저장
int route[4][2] = {{0,1},{1,0},{0,-1},{-1,0}}; //우,하,좌,상
vector<pair<int,int>> Cs;
struct laser{
    int x;
    int y;
    int dir; //0:우, 1:하, 2:좌, 3:상
    int cnt;
};
int main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL);

    for(int i=0; i<102; i++){
        for(int j=0; j<102; j++) visited[i][j] = 10001;
    }
    queue<laser> q;

    cin>>W>>H;
    for(int i=1; i<=H; i++){
        for(int j=1; j<=W; j++){
            cin>>arr[i][j];
            if(arr[i][j] == 'C') Cs.push_back({i,j});
        }
    }

    int start_x=Cs[0].first, start_y=Cs[0].second;
    int end_x=Cs[1].first, end_y=Cs[1].second;
    int x,y,cnt,dx,dy,dir;
    laser l;

    //첫 이동
    for(int i=0; i<4; i++){
        dx = start_x+route[i][0], dy = start_y+route[i][1];
        if(dx<=0 || dy<=0 || dx>H || dy>W) continue;
        if(arr[dx][dy]=='.'){
            l.x = dx, l.y = dy, l.dir = i, l.cnt = 0;
            visited[dx][dy]=0;
            q.push(l);
        }
    }

    while(!q.empty()){
        x = q.front().x, y = q.front().y;
        dir = q.front().dir, cnt = q.front().cnt;
        q.pop();
        if(cnt > visited[x][y]) continue;

        for(int i=0; i<4; i++){
            dx = x+route[i][0], dy = y+route[i][1];
            if(dx<=0 || dy<=0 || dx>H || dy>W) continue;
            if(abs(dir-i)==2) continue; //왔던 방향으로 돌아가지 않기

            if(dx==end_x&&dy==end_y){
                //도착 지점
                if(dir==i) l.cnt = cnt;
                else l.cnt = cnt+1; //거울 셋팅
                ans = min(ans, l.cnt);
                break;
            }

            if(arr[dx][dy]=='.'){
                //이동할 수 있는 칸
                l.x = dx, l.y = dy, l.dir = i;
                if(dir==i) l.cnt = cnt;
                else l.cnt = cnt+1; //거울 셋팅

                if(visited[dx][dy]>=l.cnt){
                    //더 적거나 같은 거울 사용해서 해당 칸으로 가는 경우
                    q.push(l);
                    visited[dx][dy] = l.cnt;
                }
            }
        }
    }

    cout<<ans<<endl;

    return 0;
}

```

# 택배

### 문제
아래 그림과 같이 직선 도로상에 왼쪽부터 오른쪽으로 1번부터 차례대로 번호가 붙여진 마을들이 있다. 마을에 있는 물건을 배송하기 위한 트럭 한 대가 있고, 트럭이 있는 본부는 1번 마을 왼쪽에 있다. 이 트럭은 본부에서 출발하여 1번 마을부터 마지막 마을까지 오른쪽으로 가면서 마을에 있는 물건을 배송한다. 

![](https://upload.acmicpc.net/bfa825aa-3abf-4012-96bf-55af2f76fb26/-/preview/)

각 마을은 배송할 물건들을 박스에 넣어 보내며, 본부에서는 박스를 보내는 마을번호, 박스를 받는 마을번호와 보낼 박스의 개수를 알고 있다. 박스들은 모두 크기가 같다. 트럭에 최대로 실을 수 있는 박스의 개수, 즉 트럭의 용량이 있다. 이 트럭 한대를 이용하여 다음의 조건을 모두 만족하면서 최대한 많은 박스들을 배송하려고 한다.

* 조건 1: 박스를 트럭에 실으면, 이 박스는 받는 마을에서만 내린다.
* 조건 2: 트럭은 지나온 마을로 되돌아가지 않는다.
* 조건 3: 박스들 중 일부만 배송할 수도 있다.
마을의 개수, 트럭의 용량, 박스 정보(보내는 마을번호, 받는 마을번호, 박스 개수)가 주어질 때, 트럭 한 대로 배송할 수 있는 최대 박스 수를 구하는 프로그램을 작성하시오. 단, 받는 마을번호는 보내는 마을번호보다 항상 크다.

### 입력
입력의 첫 줄은 마을 수 N과 트럭의 용량 C가 빈칸을 사이에 두고 주어진다. N은 2이상 2,000이하 정수이고, C는 1이상 10,000이하 정수이다. 다음 줄에, 보내는 박스 정보의 개수 M이 주어진다. M은 1이상 10,000이하 정수이다. 다음 M개의 각 줄에 박스를 보내는 마을번호, 박스를 받는 마을번호, 보내는 박스 개수(1이상 10,000이하 정수)를 나타내는 양의 정수가 빈칸을 사이에 두고 주어진다. 박스를 받는 마을번호는 보내는 마을번호보다 크다. 

### 출력
트럭 한 대로 배송할 수 있는 최대 박스 수를 한 줄에 출력한다.

### Solution
* **그리디 알고리즘**
* 목적지 우선으로 정렬, 그 다음으로는 출발지로 정렬
* 배열로 트럭이 i번째 마을에서 들고 있는 박스의 개수 저장

```c++
//8980
#include <iostream>
#include <vector>
#include <algorithm>
#include <cstring>
using namespace std;
int N,C,M; //마을의 수, 트럭 용량, 보내는 박스 정보 개수
vector<pair<pair<int,int>,int>> boxes; //<<목적지,출발지> 박스 개수>
int truck[2001]; //i번째 마을에서 트럭이 들고 있는 박스의 개수
int truckValue=0;
int ans=0;
int main(){
    int s,e,box;
    int capacity=0;

    cin>>N>>C>>M;
    for(int i=0; i<M; i++){
        cin>>s>>e>>box;
        boxes.push_back({{e,s},box});
    }
    sort(boxes.begin(), boxes.end()); //목적지 순으로 정렬
    memset(truck,0,sizeof(truck));

    for(int i=0; i<boxes.size(); i++){
        e = boxes[i].first.first;
        s = boxes[i].first.second;
        box = boxes[i].second;
        truckValue=0;

        //시작 ~ 도착마을-1까지
        for(int j=s; j<=e-1; j++){
            truckValue = max(truckValue, truck[j]); //트럭이 싣고 있는 최대값
        }

        capacity = min(box, C-truckValue); //싣을수 있는 만큼 싣기 위해
        ans += capacity;

        //시작 ~ 도착마을-1까지
        for(int j=s; j<=e-1; j++){
            truck[j] += capacity;
        }
    }

    cout<<ans<<"\n";

    return 0;
}
```

# 성곽

### 문제
![](https://www.acmicpc.net/JudgeOnline/upload/201008/cas.PNG)

대략 위의 그림과 같이 생긴 성곽이 있다. 굵은 선은 벽을 나타내고, 점선은 벽이 없어서 지나다닐 수 있는 통로를 나타낸다. 이러한 형태의 성의 지도를 입력받아서 다음을 계산하는 프로그램을 작성하시오.

1. 이 성에 있는 방의 개수
2. 가장 넓은 방의 넓이
3. 하나의 벽을 제거하여 얻을 수 있는 가장 넓은 방의 크기
위의 예에서는 방은 5개고, 가장 큰 방은 9개의 칸으로 이루어져 있으며, 위의 그림에서 화살표가 가리키는 벽을 제거하면 16인 크기의 방을 얻을 수 있다.

성은 m×n(1 ≤ m, n ≤ 50)개의 정사각형 칸으로 이루어진다. 성에는 최소 두 개의 방이 있어서, 항상 하나의 벽을 제거하여 두 방을 합치는 경우가 있다.

### 입력
첫째 줄에 두 정수 n, m이 주어진다. 다음 m개의 줄에는 n개의 정수로 벽에 대한 정보가 주어진다. 벽에 대한 정보는 한 정수로 주어지는데, 서쪽에 벽이 있을 때는 1을, 북쪽에 벽이 있을 때는 2를, 동쪽에 벽이 있을 때는 4를, 남쪽에 벽이 있을 때는 8을 더한 값이 주어진다. 참고로 이진수의 각 비트를 생각하면 쉽다. 따라서 이 값은 0부터 15까지의 범위 안에 있다.

### 출력
첫째 줄에 1의 답을, 둘째 줄에 2의 답을, 셋째 줄에 3의 답을 출력한다.

### Solution
* **비트마스크 & BFS**
* Bitmask -> 이동할 수 있는 방향인지 아닌지 결정
* BFS -> 이동
* 3번 같은 경우는 값 조작으로 Bitmask 값도 조작하여 벽 하나씩 없애보기

```c++
#include <iostream>
#include <cstring>
#include <queue>
#include <cmath>
#include <bitset>
using namespace std;
int n,m;
int map[51][51];
bool visited[51][51];
int route[4][2]={{1,0},{0,1},{-1,0},{0,-1}}; //남,동,북,서
int room_cnt=0,widest=0,merged_room=0; //방의 개수, 가장 넓은 방, 벽 제거 넓은 방
int main(){

    memset(map, 0, sizeof(map));
    memset(visited, false, sizeof(visited));
    cin>>n>>m;

    // +1:서, +2:북, +4:동, +8:남 => 0~15
    for(int i=1; i<=m; i++){
        for(int j=1; j<=n; j++) cin>>map[i][j];
    }

    // 비트마스트
    // (남동북서)1111 - map[i][j] => 이동할 수 있는 방향
    // 0 1 2 3 동서남북,동남북,동서남,동남
    // 4 5 6 7 서남북,남북,서남,남
    // 8 9 10 11 동서북,동북,동서,동
    // 12 13 14 15 서북,북,서,X
    // bitset<4>(15-num).to_string()

    int x,y,dx,dy,cnt;
    string s;
    queue<pair<int,int>> q; //<x,y>
    for(int i=1; i<=m; i++){
        for(int j=1; j<=n; j++){
            if(visited[i][j]) continue;

            q.push({i,j});
            visited[i][j]=1;
            cnt=0;
            while(!q.empty()){ //q 하나가 끝나면 방 하나가 끝난 것
                x=q.front().first, y=q.front().second;
                q.pop();
                cnt++;
                s=bitset<4>(15-map[x][y]).to_string();

                for(int k=0; k<4; k++){
                    if(s[k]=='0') continue;
                    dx = x+route[k][0], dy = y+route[k][1];
                    if(dx<=0||dy<=0||dx>m||dy>n||visited[dx][dy]) continue;
                    q.push({dx,dy});
                    visited[dx][dy]=1;
                }
            }
            room_cnt++;
            widest = max(widest,cnt);
        }
    }

    //3번
    //벽을 하나씩 없애보기
    for(int i=1; i<=m; i++) {
        for (int j = 1; j <= n; j++) {
            s=bitset<4>(15-map[i][j]).to_string();
            for(int k=0; k<s.size(); k++){
                if(s[k]=='0'){
                    memset(visited,0,sizeof(visited));
                    q.push({i,j});
                    visited[i][j]=1;
                    cnt=0;
                    map[i][j] -= pow(2,s.size()-1-k);
                    //벽 하나 없애기
                    //BFS
                    while(!q.empty()){
                        x=q.front().first, y=q.front().second;
                        q.pop();
                        cnt++;
                        s=bitset<4>(15-map[x][y]).to_string();

                        for(int p=0; p<4; p++){
                            if(s[p]=='0') continue;
                            dx=x+route[p][0], dy=y+route[p][1];
                            if(dx<=0||dy<=0||dx>m||dy>n||visited[dx][dy]) continue;
                            q.push({dx,dy});
                            visited[dx][dy]=1;
                        }
                    }
                    merged_room = max(merged_room,cnt);
                    //벽 다시 세우기
                    map[i][j] += pow(2,s.size()-1-k);
                }
            }
        }
    }


    cout<<room_cnt<<endl<<widest<<endl<<merged_room<<endl;


    return 0;
}
```

# 최소비용 구하기

### 문제
N개의 도시가 있다. 그리고 한 도시에서 출발하여 다른 도시에 도착하는 M개의 버스가 있다. 우리는 A번째 도시에서 B번째 도시까지 가는데 드는 버스 비용을 최소화 시키려고 한다. A번째 도시에서 B번째 도시까지 가는데 드는 최소비용을 출력하여라. 도시의 번호는 1부터 N까지이다.

### 입력
첫째 줄에 도시의 개수 N(1 ≤ N ≤ 1,000)이 주어지고 둘째 줄에는 버스의 개수 M(1 ≤ M ≤ 100,000)이 주어진다. 그리고 셋째 줄부터 M+2줄까지 다음과 같은 버스의 정보가 주어진다. 먼저 처음에는 그 버스의 출발 도시의 번호가 주어진다. 그리고 그 다음에는 도착지의 도시 번호가 주어지고 또 그 버스 비용이 주어진다. 버스 비용은 0보다 크거나 같고, 100,000보다 작은 정수이다.

그리고 M+3째 줄에는 우리가 구하고자 하는 구간 출발점의 도시번호와 도착점의 도시번호가 주어진다. 출발점에서 도착점을 갈 수 있는 경우만 입력으로 주어진다.

### 출력
첫째 줄에 출발 도시에서 도착 도시까지 가는데 드는 최소 비용을 출력한다.

### Solution
* **다익스트라 & 그래프**
* 다익스트라 + 우선순위 큐 사용

```c++
#include <iostream>
#include <vector>
#include <queue>
using namespace std;
int N,M,s,e,cost;
vector<pair<int,int>> buses[1001]; // <비용,목적지>
priority_queue<pair<int,int>> q; // <비용,목적지>
int price[1001]; //도착지까지의 비용

int main(){
    int cur,dest,new_cost;

    cin>>N>>M;
    //init
    for(int i=0; i<=N; i++) price[i]=987654321;
    for(int i=0; i<M; i++){
        cin>>s>>e>>cost;
        buses[s].push_back({cost,e});
    }
    cin>>s>>e;

    q.push({0,s});
    price[s]=0;
    while(!q.empty()){
        cur=q.top().second, cost=q.top().first;
        q.pop();
        if(cur==e || price[cur]<cost) continue; //price[cur]<cost 이 부분 추가로 시간초과 막음
        for(int i=0; i<buses[cur].size(); i++){
            dest=buses[cur][i].second, new_cost=buses[cur][i].first+cost;
            if(new_cost >= price[dest]) continue;
            q.push({new_cost,dest});
            price[dest] = new_cost;
        }
    }

    cout<<price[e];

    return 0;
}
```

# 빵집

### 문제
유명한 제빵사 김원웅은 빵집을 운영하고 있다. 원웅이의 빵집은 글로벌 재정 위기를 피해가지 못했고, 결국 심각한 재정 위기에 빠졌다.

원웅이는 지출을 줄이고자 여기저기 지출을 살펴보던 중에, 가스비가 제일 크다는 것을 알게되었다. 따라서 원웅이는 근처 빵집의 가스관에 몰래 파이프를 설치해 훔쳐서 사용하기로 했다.

빵집이 있는 곳은 R*C 격자로 표현할 수 있다. 첫째 열은 근처 빵집의 가스관이고, 마지막 열은 원웅이의 빵집이다.

원웅이는 가스관과 빵집을 연결하는 파이프를 설치하려고 한다. 빵집과 가스관 사이에는 건물이 있을 수도 있다. 건물이 있는 경우에는 파이프를 놓을 수 없다.

가스관과 빵집을 연결하는 모든 파이프라인은 첫째 열에서 시작해야 하고, 마지막 열에서 끝나야 한다. 각 칸은 오른쪽, 오른쪽 위 대각선, 오른쪽 아래 대각선으로 연결할 수 있고, 각 칸의 중심끼리 연결하는 것이다.

원웅이는 가스를 되도록 많이 훔치려고 한다. 따라서, 가스관과 빵집을 연결하는 파이프라인을 여러 개 설치할 것이다. 이 경로는 겹칠 수 없고, 서로 접할 수도 없다. 즉, 각 칸을 지나는 파이프는 하나이어야 한다.

원웅이 빵집의 모습이 주어졌을 때, 원웅이가 설치할 수 있는 가스관과 빵집을 연결하는 파이프라인의 최대 개수를 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 R과 C가 주어진다. (1 ≤ R ≤ 10,000, 5 ≤ C ≤ 500)

다음 R개 줄에는 빵집 근처의 모습이 주어진다. '.'는 빈 칸이고, 'x'는 건물이다. 처음과 마지막 열은 항상 비어있다.

### 출력
첫째 줄에 원웅이가 놓을 수 있는 파이프라인의 최대 개수를 출력한다.

### Solution
* **DFS**
* visited 설정/해제 위치에 따라 시간초과가 났었음.

```c++
#include <iostream>
#include <cstring>
using namespace std;
int R,C, ans=0;
char map[10001][501];
bool visited[10001][501];
int route[3][2] = {{-1,1},{0,1},{1,1}};
int DFS(int i,int j){
    int dx,dy;
    bool flag=false;

    visited[i][j] = 1; //여기서 visited 처리해주면 더 깔끔

    if(j==C-1){
        if(visited[i][j]) return 1;
        else return 0;
    }

    for(int r=0; r<3; r++){
        dx=i+route[r][0], dy=j+route[r][1];
        if(dx<0||dy<0||dx>=R||dy>=C) continue;
        if(map[dx][dy]=='.' && !visited[dx][dy]){
            flag = DFS(dx,dy);
            if(flag) return flag;
        }
        if(r==2) return 0;
    }

    return 0;
}
int main(){
    cin>>R>>C;
    for(int i=0; i<R; i++){
        for(int j=0; j<C; j++) cin>>map[i][j];
    }

    memset(visited,false,sizeof(visited));
    for(int i=0; i<R; i++){
        visited[i][0]=1;
    }

    for(int i=0; i<R; i++){
        if(map[i][0]=='.' && visited[i][0]){
            if(DFS(i,0)) ans++;
        }
    }

    cout<<ans;

    return 0;
}
```

# 인터넷 설치

### 문제
오늘 팀전을 다들 열심히 하시는 것을 보고 원장선생님은 세미나 실에 인터넷을 설치해 주기로 마음을 먹으셨다. 하지만 비 협조적인 코레스코 콘도는 원장님께서 학생들에게 인터넷 선을 연결하는 것에 대해서 일부에 대해 돈을 요구하였다.

각각의 학생들의 번호가 1부터 N까지 붙여져 있다고 하면 아무나 서로 인터넷 선이 연결되어 있지 않다. P(P<=10,000)개의 쌍만이 서로 이어 질수 있으며 서로 선을 연결하는데 가격이 다르다.

1번은 다행히 인터넷 서버와 바로 연결되어 있어 인터넷이 가능하다. 우리의 목표는 N번 컴퓨터가 인터넷에 연결하는 것이다. 나머지 컴퓨터는 연결 되어 있거나 연결 안되어 있어도 무방하다.

하지만 코레스코에서는 K개의 인터넷 선에 대해서는 공짜로 연결해주기로 하였다. 그리고 나머지 인터넷 선에 대해서는 남은 것 중 제일 가격이 비싼 것에 대해서만 가격을 받기로 하였다. 이때 원장선생님이 내게 되는 최소의 값을 구하여라.

### 입력
첫 번째 줄에 N(1 ≤ N ≤ 1,000), 케이블선의 개수 P(1 ≤ P ≤ 10,000), 공짜로 제공하는 케이블선의 개수 K(0 ≤ K < N)이 주어진다. 다음 P개의 줄에는 케이블이 연결하는 두 컴퓨터 번호와 그 가격이 차례로 들어온다. 가격은 1 이상 1,000,000 이하다.

### 출력
첫째 줄에 원장선생님이 내게 되는 최소의 돈을 출력한다. 만약 1번과 N번 컴퓨터를 잇는 것이 불가능 하다면 -1을 출력한다.

### Solution
* **다익스트라+이분탐색**
* K개의 선을 제외하고 가장 큰 값 => 임계값(=원장선생님이 내야하는 돈) => 이분탐색
* mid로 다익스트라를 도는 것
* mid를 기준으로 dijkstra 배열에서 이보다 큰 것을 셌을 때, K개면 바로 그게 정답

```c++
#include <iostream>
#include <vector>
#include <cstring>
#include <algorithm>
#include <queue>
using namespace std;

int N,P,K;
int ans=987654321;
int cur, to, cost, cur_remain, next_cost;
vector<pair<int,int>> map[1001];
int visited[1001];

bool dijkstra(int mid){
    queue<pair<int,int>> q;
    for(int i=1; i<=N; i++) visited[i] = -1;

    q.push({1,K});
    while(!q.empty()){
        cur = q.front().first;
        cur_remain = q.front().second;
        q.pop();
        if(cur == N) return true;

        for(int i=0; i<map[cur].size(); i++){
            to = map[cur][i].first;
            next_cost = map[cur][i].second;
            if(visited[to] >= cur_remain) continue;
            if(next_cost > mid){
                if(cur_remain==0) continue;
                visited[to] = cur_remain - 1;
                q.push({to, cur_remain-1});
            }
            else{
                visited[to] = cur_remain;
                q.push({to, cur_remain});
            }
        }
    }

    return false; //N과 연결 안 됨
}

int main(){
    //K개의 선을 제외하고 가장 큰 값 => 임계값(=원장선생님이 내야하는 돈) => 이분탐색
    //이분탐색 + 다익스트라
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);

    int l=0,r,mid;

    memset(visited, 0, sizeof(visited));

    cin>>N>>P>>K;
    for(int i=0; i<P; i++){
        cin>>cur>>to>>cost;
        map[cur].push_back({to,cost});
        map[to].push_back({cur,cost});
        r = max(r,cost);
    }

    while(l<=r){
        mid = (l+r)/2;
        if(dijkstra(mid)){
            r = mid-1;
            ans = mid;
        }
        else{
            l = mid+1;
        }
    }

    if(ans==987654321) ans=-1;
    cout<<ans;

    return 0;
}
```


# 보석 도둑

[백준1202](https://www.acmicpc.net/problem/1202)

### Solution
* **Greedy 알고리즘**
* 보석 정보(무게, 가격) -> priority_queue 사용
* 이미 지나간 보석은 다시 안 보는 방법 (아예 pop 해버림)

1. 1차 도전
* 보석 무게기준 내림차순 접근, 가방 내림차순 정렬 후 접근
=> 반례 발견

2. 2차 도전
* 보석 무게기준 내립차순 접근, 가방 오름차순 정렬 후 접근
=> 시간 초과
```c++
#include <iostream>
#include <cstring>
#include <queue>
#include <algorithm>
using namespace std;

int N,K; //보석 수, 가방 수
priority_queue<pair<int,int>> jams; // 보석(무게, 가격)
vector<int> bags; // 각 가방 최대 무게
int dp[300001]; //i번째 가방에 보석을 넣었을 경우 최대 무게
long long ans=0;

int main(){
    int m,v,c;
    memset(dp, 0, sizeof(dp));

    cin>>N>>K;
    for(int i=1; i<=N; i++){
        cin>>m>>v;
        jams.push({m,v});
    }

    for(int i=1; i<=K; i++){
        cin>>c;
        bags.push_back(c);
    }
    sort(bags.begin(), bags.end());

    for(int i=N; i>0; i--){
        for(int j=0; j<K; j++){
            if(bags[j] >= jams.top().first && dp[j]<jams.top().second){
                dp[j] = jams.top().second;
                break;
            }
        }
        jams.pop();
    }

    for(int i=0; i<K; i++){
        ans += dp[i];
    }

    cout<<ans<<endl;

    return 0;
}

```

3. 3차 도전
* 가격을 기준으로 정렬
* lower_bound를 사용하여 보석을 담을 가방을 찾고, 보석을 담은 가방은 지워버리기
* 탐색 시간 해결

```
mutiset의 lower_bound 사용함으로써 탐색 시간 줄이기!

multiset 사용 이유)
 -> set의 내장 함수인 **lower_bound(x)**를 사용하기 위하여 (탐색 시간: _O(logN)_)
 -> set의 lower_bound(x) : x와 같은 값을 리턴하거나 더 큰 값중 가장 작은 값 리턴
 -> set을 사용할 경우) 동일한 bag 값이 들어올 경우, 중복 처리가 되어버림. 
 -> set과의 차이점) key값 중복 가능!!
(해결 방법 참조함.)
```


```c++
#include <iostream>
#include <set>
#include <queue>
using namespace std;

int N,K; //보석 수, 가방 수
priority_queue<pair<int,int>> jams; // 보석(가격, 무게)
multiset<int> bags; // 각 가방 최대 무게
long long ans=0;

int main(){
    int m,v,c;

    cin>>N>>K;
    for(int i=1; i<=N; i++){
        cin>>m>>v;
        jams.push({v,m});
    }

    for(int i=1; i<=K; i++){
        cin>>c;
        bags.insert(c);
    }

    while(!jams.empty() && !bags.empty()){
        //set의 lower_bound(x) : x와 같은 값을 리턴하거나 더 큰 값중 가장 작은 값 리턴
        auto it = bags.lower_bound(jams.top().second);
        if(it != bags.end()){
            ans += jams.top().first;
            bags.erase(it);
        }
        jams.pop();
    }

    cout<<ans<<endl;

    return 0;
}
```

# 크게 만들기

[백준2812](https://www.acmicpc.net/problem/2812)

### Solution
* **Greedy 알고리즘**

1.1차 도전
* N자리 숫자, K개의 숫자 제거
* ans의 x번째 자리는 x ~ K+x 범위 내 최댓 값
* => 시간초과

```c++
#include <iostream>
using namespace std;
int N,K;
string num;
string ans="";
int main(){

    cin>>N>>K>>num;
    //K개의 숫자 제거

    int i=0, idx=0, cnt=0;
    while(cnt<N-K){
        for(int j=i+1; j<=K+cnt; j++){
            if(num[idx]<num[j]){
                idx = j;
            }
        }
        ans+=num[idx];
        i = idx;
        idx++;
        cnt++;
    }

    while(ans.size()<N-K){
        ans += num[idx];
        idx++;
    }

    cout<<ans;

    return 0;
}
```

2. 2차 도전
* 더 이상 while문을 돌 필요가 없으면 종료하는 조건문 넣었는데
* => 틀렸습니다. (반례도 다 돌아가서 못 찾고 있는 중)

```c++
#include <iostream>
#include <string>
using namespace std;
int N,K;
string num;
int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    cin>>N>>K>>num;
    //K개의 숫자 제거

    int i=0, idx=0, cnt=0;
    while(cnt<N-K){
        for(int j=i+1; j<=K+cnt; j++){
            if(num[idx]<num[j]){
                idx = j;
            }
        }
        printf("%c",num[idx]);
        if(idx==K+cnt && cnt<N-K-1){
            string s = num.substr(idx+1,N);
            cout<<s;
            break;
        }

        i = idx;
        cnt++;
        idx++;
    }

    return 0;
}
```

3. 3차 도전
* 삭제 횟수가 남아있고, 바로 앞 숫자보다 클 경우 -> 바로 앞 숫자 삭제하고 넣기
* => 성공
```c++
#include <iostream>
#include <string>
using namespace std;
int N,K;
string num;
int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    cin>>N>>K>>num;
    //K개의 숫자 제거
    int tmp=K;

    char ans[500001];
    ans[0] = num[0];
    int idx=1;

    for(int i=1; i<N; i++){
        //삭제 횟수가 남아있고, 바로 앞 숫자보다 클 경우
        //=> 바로 앞 숫자 삭제하고 넣기
        while(ans[idx-1]<num[i] && K>0 && idx>0){
            idx--;
            K--;
        }
        ans[idx] = num[i];
        idx++;
    }

    for(int i=0; i<N-tmp; i++) cout<<ans[i];

    return 0;
}
```



# 숨박꼭질4

[백준13913](https://www.acmicpc.net/problem/13913)

### Solution

1. 1차 도전
* queue 안에 vector로 경로 저장하면서 진행했더니
* => 시간초과

```c++
#include <iostream>
#include <vector>
#include <cstring>
#include <queue>
using namespace std;
int N,K;
int main(){
    int cur,next;
    vector<int> route;
    queue<pair<int,vector<int>>> q;
    int visited[100001];
    memset(visited, 0, sizeof(visited));

    cin>>N>>K;
    // 수빈 위치 : X
    // 걷기 : X+1, X-1
    // 순간이동 : 2*X

    vector<int> v;
    v.push_back(N);
    visited[N]=1;
    q.push({N,v});
    while(!q.empty()){
        cur = q.front().first;
        if(cur==K){
            v = q.front().second;
            break;
        }

        //걷기
        next = cur+1;
        if(next>=0 && next<=100000){
            if(!visited[next]){
                v = q.front().second;
                v.push_back(next);
                q.push({next,v});
                visited[next]=1;
            }
        }

        next = cur-1;
        if(next>=0 && next<=100000){
            if(!visited[next]){
                v = q.front().second;
                v.push_back(next);
                q.push({next,v});
                visited[next]=1;
            }
        }

        //순간이동
        next = 2*cur;
        if(next>=0 && next<=100000) {
            if (!visited[next]) {
                v = q.front().second;
                v.push_back(next);
                q.push({next, v});
                visited[next] = 1;
            }
        }
        q.pop();
    }

    cout<<v.size()-1<<endl;
    for(int i=0; i<v.size(); i++) cout<<v[i]<<' ';

    return 0;
}
```

2. 2차 도전
* visited에 부모 노드 저장으로 역추적하는 방법 사용

```c++
#include <iostream>
#include <cstring>
#include <queue>
#include <stack>
using namespace std;
int N,K;
int main(){
    int cur,next;
    queue<int> q;
    stack<int> st;
    int visited[100001]; //부모 노드 저장
    memset(visited, -1, sizeof(visited));

    cin>>N>>K;
    // 수빈 위치 : X
    // 걷기 : X+1, X-1
    // 순간이동 : 2*X

    visited[N]=-2; //시작점 표시
    q.push(N);
    while(!q.empty()){
        cur = q.front();
        if(cur==K) break;

        //순간이동
        next = 2*cur;
        if(next>=0 && next<=100000) {
            if (visited[next]==-1) {
                q.push(next);
                visited[next] = cur;
            }
        }

        //걷기
        next = cur+1;
        if(next>=0 && next<=100000){
            if(visited[next]==-1){
                q.push(next);
                visited[next] = cur;
            }
        }

        next = cur-1;
        if(next>=0 && next<=100000){
            if(visited[next]==-1){
                q.push(next);
                visited[next] = cur;
            }
        }

        q.pop();
    }

    while(1){
        st.push(cur);
        cur = visited[cur];
        if(cur==-2) break;
    }
    cout<<st.size()-1<<endl;
    while(!st.empty()){
        cout<<st.top()<<' ';
        st.pop();
    }

    return 0;
}
```

# 트리

[백준1068](https://www.acmicpc.net/problem/1068)

### Solution
* **DFS**
* 1차 시도) 무조건 0번째 root가 주어진다고 생각하여 문제를 풀었더니 틀렸음
* -> 수정하고 제출하니 AC

```c++
#include <iostream>
#include <cstring>
using namespace std;
int N,del,ans=0;
int nodes[50];
int child_cnt[50]; //leaf 노드 체크 위함
bool alive[50]; //노드 제거 유무 체크

bool DFS(int i){
    bool ret;

    if(!alive[i]) return false;
    if(nodes[i]==-1) return true;

    ret=DFS(nodes[i]);
    alive[i]=ret;

    return ret;
}
int main(){
    memset(child_cnt, 0, sizeof(child_cnt));
    memset(alive, true, sizeof(alive));

    cin>>N;
    for(int i=0; i<N; i++){
        cin>>nodes[i];
        if(nodes[i]==-1) continue; //root
        child_cnt[nodes[i]]++;
    }
    cin>>del;
    alive[del]=false;
    child_cnt[nodes[del]]--;

    for(int i=0; i<N; i++){
        if(DFS(i) && child_cnt[i]<=0){ //이미 leaf인 것을 제거할 수도 있으므로 <=0 으로 설정
            ans++;
        }
    }

    cout<<ans;

    return 0;
}
```

# 알파벳

[백준1987](https://www.acmicpc.net/problem/1987)

### Solution
* **DFS**
* 지나간 알파벳 체크 -> map 자료구조 사용

```c++
#include <iostream>
#include <cstring>
#include <map>
using namespace std;
int R,C;
string arr[21];
bool visited[21][21]; //지나간 칸 체크
int route[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
int ans=0;
map<char, bool> alphabet_visited; //지나간 알파벳 체크
void DFS(int i, int j, int cnt){
    int dx,dy;
    char cur;
    ans = max(ans, cnt);

    for(int r=0; r<4; r++){
        dx = i+route[r][0], dy = j+route[r][1];
        if(dx<0||dy<0||dx>=R||dy>=C) continue;
        cur = arr[dx][dy];
        if(!visited[dx][dy] && !alphabet_visited[cur]){
            visited[dx][dy] = 1;
            alphabet_visited[cur] = 1;
            DFS(dx,dy,cnt+1);
            visited[dx][dy] = 0;
            alphabet_visited[cur] = 0;
        }
    }

    return;
}
int main(){

    cin>>R>>C;
    for(int i=0; i<R; i++){
        cin>>arr[i];
    }
    for(int i=0; i<26; i++){
        alphabet_visited.insert({65+i,false});
    }

    //초기화
    memset(visited, false, sizeof(visited));

    //DFS
    visited[0][0]=1;
    alphabet_visited[arr[0][0]]=1;
    DFS(0,0,1);

    cout<<ans;

    return 0;
}
```

# 소문난 칠공주

### Solution
* **조합**

1. 1차 도전
* **DFS**
* 이 방법으로는 중복된 조합이 카운트됨.

```c++
#include <iostream>
#include <cstring>
using namespace std;
int ans=0;
string arr[5];
int route[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
bool visited[5][5];
void DFS(int i, int j, int Scnt, int cnt){
    int dx,dy;
    if(cnt==7){
        if(Scnt>=4) ans++;
        return;
    }

    for(int r=0; r<4; r++){
        dx=i+route[r][0], dy=j+route[r][1];
        if(dx<0||dy<0||dx>=5||dy>=5) continue;
        if(!visited[dx][dy]){
            visited[dx][dy]=1;
            if(arr[dx][dy]=='S') DFS(dx,dy,Scnt+1,cnt+1);
            else DFS(dx,dy,Scnt,cnt+1);
            visited[dx][dy]=0;
        }
    }

    return;
}
int main(){

    for(int i=0; i<5; i++){
        cin>>arr[i];
    }

    memset(visited, false, sizeof(visited));
    for(int i=0; i<5; i++){
        for(int j=0; j<5; j++){
            visited[i][j]=1;
            if(arr[i][j]=='S') DFS(i,j,1,1);
            else DFS(i,j,0,1);
            visited[i][j]=0;
        }
    }

    cout<<ans;

    return 0;
}
```

2. 2차 도전
* **조합&BFS**
```
1. 25C 7조합을 구하고, S가 4개 이상인지 확인
2. 조합이 모두 인접한지 확인(BFS)
```

```c++
#include <iostream>
#include <cstring>
#include <queue>
using namespace std;
int ans=0;
string arr[5];
int route[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
bool visited[5][5];
bool chk[25];
void DFS(int idx, int Scnt, int cnt){
    int x,y,dx,dy,bfs_cnt=0;
    queue<pair<int,int>> q;

    if(cnt==7){
        if(Scnt>=4){
            //인접한지 확인해야 함
            memset(visited, false, sizeof(visited));
            q.push({idx/5,idx%5}); // 시작점
            visited[idx/5][idx%5]=1;
            bfs_cnt=1;
            while(!q.empty()){
                x=q.front().first, y=q.front().second;
                q.pop();
                //조합이 모두 인접하므로 정답 추가
                if(bfs_cnt==7){
                    ans++;
                    break;
                }

                for(int r=0; r<4; r++){
                    dx=x+route[r][0], dy=y+route[r][1];
                    if(dx<0||dy<0||dx>=5||dy>=5) continue;
                    if(visited[dx][dy]) continue;
                    if(!chk[dx*5+dy]) continue; //조합이 아닌 곳

                    visited[dx][dy]=1;
                    q.push({dx,dy});
                    bfs_cnt++;
                }
            }
        }
        return;
    }

    for(int i=idx; i<25; i++){
        if(chk[i]) continue;
        chk[i]=1;
        if(arr[i/5][i%5]=='S') DFS(i,Scnt+1,cnt+1);
        else DFS(i,Scnt,cnt+1);
        chk[i]=0;
    }

    return;
}
int main(){

    for(int i=0; i<5; i++){
        cin>>arr[i];
    }

    DFS(0,0,0);

    cout<<ans;

    return 0;
}
```

# 팀배분

[백준1953](https://www.acmicpc.net/problem/1953)

### Solution
* **그래프**
* **BFS**방식으로 품

```c++
#include <iostream>
#include <vector>
#include <queue>
#include <cstring>
#include <set>
using namespace std;
int n;
vector<int> hate[101]; //싫어하는 사람들 저장
set<int> blue;
set<int> white;
int visited[101]; //0:미지정, 1:청팀, -1:백팀
queue<int> q;
int main(){
    int cnt,h,cur;
    memset(visited, 0, sizeof(visited));

    cin>>n;
    for(int i=1; i<=n; i++){
        cin>>cnt;
        for(int j=0; j<cnt; j++){
            cin>>h;
            hate[i].push_back(h);
        }
    }

    cnt=0;
    while(cnt<n){
        for(int k=1; k<=n; k++){
            if(visited[k]) continue;
            q.push(k);
            visited[k]=1;
            break;
        }
        cnt++;
        while(!q.empty()){
            cur= q.front();
            q.pop();
            if(hate[cur].empty()){
                //아무 팀이나 가도 상관 없음
                visited[cur]=1;
            }
            for(int i=0; i<hate[cur].size(); i++){
                if(visited[hate[cur][i]]) continue;
                q.push(hate[cur][i]);
                visited[hate[cur][i]] = -visited[cur];
                cnt++;
            }
        }
    }

    for(int i=1; i<=n; i++){
        if(visited[i]==1) blue.insert(i);
        else white.insert(i);
    }

    cout<<blue.size()<<'\n';
    for(auto b: blue) cout<<b<<' ';
    cout<<'\n'<<white.size()<<'\n';
    for(auto w: white) cout<<w<<' ';

    return 0;
}
```

# 텀 프로젝트

[백준9466](https://www.acmicpc.net/problem/9466)

### Solution
* **DFS**

1. 1차 시도
* => 시간초과
* int visited 배열 하나로 O(n)을 만들 수 있는 방법을 찾아야 함

```c++
#include <iostream>
#include <cstring>
#include <queue>
using namespace std;
int T,n;
int arr[100001];
int ans,cur,nxt,start;
bool visited[100001];
bool chk[100001];
int DFS(int i){
    int cnt=1;
    queue<int> q;
    memset(chk,false,sizeof(chk));
    q.push(i);
    chk[i]=1;
    start=i;

    while(!q.empty()){
        cur = q.front();
        q.pop();
        nxt = arr[cur];
        if(nxt==start) return cnt; //팀 구현 완료
        if(chk[nxt]) return 0; //팀 구현 못 함
        q.push(nxt);
        chk[nxt]=1;
        cnt++;
    }

    return false;
}
int main(){
    bool ret;

    cin>>T;
    while(T>0){
        cin>>n;
        for(int i=1; i<=n; i++) cin>>arr[i];

        ans=n;
        memset(visited, false, sizeof(visited));
        for(int i=1; i<=n; i++){
            if(visited[i]) continue;
            ret = DFS(i);
            if(ret>0) ans = ans-ret; 팀 이룬 학생 수 빼주기
        }

        cout<<ans<<'\n';
        T--;
    }

    return 0;
}
```

2. 2차 도전
* => 82%에서 시간 초과

```c++
#include <iostream>
#include <cstring>
using namespace std;
int T,n;
int arr[100001];
int ans,start;
bool visited[100001]; //0:미방문, 1:사이클
bool DFS(int i){
    bool ret=false;
    int nxt=arr[i];
    if(nxt==start) return 1; //팀 구현 완료
    if(visited[nxt]) return 0; //팀 구현 못 함
    visited[nxt]=1;
    ret = DFS(nxt);
    visited[nxt]=ret;
    return ret;
}
int main(){
    int ret;

    cin>>T;
    while(T>0){
        ans=0;
        memset(visited, false, sizeof(visited));
        memset(arr, 0, sizeof(arr));

        cin>>n;
        for(int i=1; i<=n; i++) cin>>arr[i];

        for(int i=1; i<=n; i++){
            if(visited[i]) continue;
            start=i;
            visited[i]=1;
            ret = DFS(i);
            visited[i] = ret;
        }
        for(int i=1; i<=n; i++){
            if(!visited[i]) ans++;
        }

        cout<<ans<<'\n';
        T--;
    }

    return 0;
}
```

3. 3차 도전
* **DFS**
* 이전 도전의 반례) 부분 사이클
* 시간초과 해결 핵심) 이전에 방문했는데, 실패했던 곳은 다시 방문하지 않도록
```c++
#include <iostream>
#include <cstring>
using namespace std;
int T,n;
int arr[100001];
int ans;
int visited[100001]; //0:미방문, 1:사이클, -1:사이클 실패
bool teamed[100001]; //팀형성했는지
void DFS(int i){
    int nxt=arr[i];
    visited[i] = 1;

    //아직 탐색하지 않은 학생이면 DFS 계속
   if(!visited[nxt]) DFS(nxt);

    //다음 학생이 탐색 완료 && 팀형성 안됐으면
    //=> 사이클 형성
    else if(!teamed[nxt]){
        for(int j=nxt; j!=i; j=arr[j]){
            ans++;
        }
        ans++; // 현재 i
    }
    teamed[i] = 1;
}

int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    cin>>T;
    while(T>0){
        ans=0;
        memset(visited, 0, sizeof(visited));
        memset(teamed,0, sizeof(teamed));
        memset(arr, 0, sizeof(arr));

        cin>>n;
        for(int i=1; i<=n; i++) cin>>arr[i];

        for(int i=1; i<=n; i++){
            if(!visited[i]){
                DFS(i);
            }
        }

        cout<<n-ans<<'\n';
        T--;
    }

    return 0;
}
```

```c++
#include <iostream>
#include <cstring>
using namespace std;
int T,n;
int arr[100001];
int ans,start;
int visited[100001]; //0:미방문, 1:사이클, -1:사이클 실패
bool no_cycle[100001]; //no_cycle[i]: i번이 사이클에 포함됐는지를 판별
bool DFS(int i){
    bool ret=false;
    int nxt=arr[i];
    if(visited[nxt]==0 || (visited[nxt]==-1 && no_cycle[nxt])){
        visited[nxt]=1;
        if(nxt==start) return 1; //팀 구현 완료
        ret = DFS(nxt);
        if(!ret) visited[nxt] = -1;
        return ret;
    }

    //팀 구현 못 함
    no_cycle[nxt]=1;
    return false;
}
int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    cin>>T;
    while(T>0){
        ans=0;
        memset(visited, 0, sizeof(visited));
        memset(no_cycle,0, sizeof(no_cycle));
        memset(arr, 0, sizeof(arr));

        cin>>n;
        for(int i=1; i<=n; i++) cin>>arr[i];

        for(int i=1; i<=n; i++){
            if(visited[i]>0) continue; //사이클완성이면 안 돌게 함
            start=i;
            DFS(i);
        }
        for(int i=1; i<=n; i++){
            if(visited[i]!=1) ans++; //다음 노드를 보고 방문하지 않는 경우도 있으므로 0도 포함해야함
        }

        cout<<ans<<'\n';
        T--;
    }

    return 0;
}
```

# 트리와 쿼리

[백준15681](https://www.acmicpc.net/problem/15681)


### Solution
* **트리 && DFS**

```c++
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;
int N,R,Q;
vector<int> edge[100001];
int arr[100001];
bool visited[100001];
int DFS(int u){
    int v;
    visited[u] = 1;

    for (int i = 0; i < edge[u].size(); i++) {
        v = edge[u][i];
        if(visited[v]) continue;
        arr[u] += DFS(v);
    }

    return arr[u];
}
int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    int u,v,U;

    cin>>N>>R>>Q;
    //초기화
    memset(visited, 0, sizeof(visited));
    for(int i=0; i<=N; i++) arr[i]=1;
    for(int i=0; i<N-1; i++){
        cin>>u>>v;
        edge[u].push_back(v);
        edge[v].push_back(u);
    }

    DFS(R); //root에서 시작

    while(Q--){
        cin>>U;
        cout<<arr[U]<<'\n';
    }

    return 0;
}
```

# 우주신과의 교감

[백준1774](https://www.acmicpc.net/problem/1774)

### Solution

1. 1차 도전
* **MST**
* edges :연결해야하는 간선들 idx
* connected : 이미 연결에 성공한 idx들
* 이미 연결된 간선은 가중치를 0으로 edges에 추가
* 이미 연결된 정점들과 연결되지 않은 정점들을 연결한 간선만 만듦
* => 9%에서 틀렸습니다.

```c++
#include <iostream>
#include <vector>
#include <algorithm>
#include <cmath>
#include <set>
using namespace std;
int N,M;
long double ans=0.0;
int parent[1001];
vector<pair<int,int>> location; //좌표 <x,y>
set<int> connected; //이미 연결된 통로 Idx
vector<pair<long double,pair<int,int>>> edges; //<거리, <x,y>>
int find(int u){
    if(u==parent[u]) return u;

    return find(parent[u]);
}
void merge(int u, int v){
    u = find(u);
    v = find(v);
    if(u==v) return;
    parent[v] = u;
}

void make_edge(int u, int v){
    long double dist;
    dist = sqrt(pow(location[u].first - location[v].first,2)
                + pow(location[u].second - location[v].second,2));
    edges.push_back({dist,{u,v}});
}

int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    int x,y;
    long double dist;

    cin>>N>>M;
    //초기화
    for(int i=0; i<=N; i++) parent[i]=i;

    location.push_back({-1,-1}); //tmp
    for(int i=0; i<N; i++){ //좌표
        cin>>x>>y;
        location.push_back({x,y});
    }
    for(int i=0; i<M; i++){ //이미 연결된 통로
        //location의 idx
        cin>>x>>y;
        parent[x]=y;
        connected.insert(x);
        connected.insert(y);
        edges.push_back({0,{x,y}}); //이미 주어진 간선이므로 가중치 0
    }

    for(int i=1; i<=N; i++){
        if(parent[i]==i){
            //연결해주어야 함
            for(auto c:connected){
                make_edge(c,i);
            }
        }
    }


    //MST
    sort(edges.begin(), edges.end());
    for(int i=0; i<edges.size(); i++){
        dist=edges[i].first;
        x=edges[i].second.first, y=edges[i].second.second;
        if(find(x)==find(y)) continue;
        merge(x,y);
        ans += dist;
    }

    cout<<fixed;
    cout.precision(2);
    cout<<ans;

    return 0;
}
```

2. 2차 도전
* 이미 연결된 정점들과만 연결하면 된다고 생각했는데, 가능한 모든 간선을 만들어야 했음
* 이미 연결된 간선들은 가중치 0으로 edges에 추가
* **MST** 적용

```c++
#include <iostream>
#include <vector>
#include <algorithm>
#include <cmath>
#include <set>
using namespace std;
int N,M;
long double ans=0.0;
int parent[1001];
vector<pair<int,int>> location; //좌표 <x,y>
vector<pair<long double,pair<int,int>>> edges; //<거리, <x,y>>
int find(int u){
    if(u==parent[u]) return u;

    return find(parent[u]);
}
void merge(int u, int v){
    u = find(u);
    v = find(v);
    if(u==v) return;
    parent[v] = u;
}

void make_edge(int u, int v){
    long double dist;
    dist = sqrt(pow(location[u].first - location[v].first,2)
                + pow(location[u].second - location[v].second,2));
    edges.push_back({dist,{u,v}});
}

int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    int x,y;
    long double dist;

    cin>>N>>M;

    location.push_back({-1,-1}); //tmp
    for(int i=0; i<N; i++){ //좌표
        cin>>x>>y;
        location.push_back({x,y});
    }
    //가능한 모든 간선 만들기
    for(int i=1; i<=N; i++){
        for(int j=i+1; j<=N; j++){
            make_edge(i,j);
        }
    }
    //이미 연결된 통로
    for(int i=0; i<M; i++){
        //location의 idx
        cin>>x>>y;
        edges.push_back({0,{x,y}}); //이미 주어진 간선이므로 가중치 0
    }

    //MST
    sort(edges.begin(), edges.end());
    //초기화
    for(int i=0; i<=N; i++) parent[i]=i;
    for(int i=0; i<edges.size(); i++){
        dist=edges[i].first;
        x=edges[i].second.first, y=edges[i].second.second;
        if(find(x)==find(y)) continue;
        merge(x,y);
        ans += dist;
    }

    cout<<fixed;
    cout.precision(2);
    cout<<ans;

    return 0;
}
```

# 가장 가까운 공통 조상

[백준3584](https://www.acmicpc.net/problem/3584)

### Solution
* **그래프**

```
1. node1의 부모들 모두 찾기 => parent1에 저장
2. parent1에 node2가 속해있는지 판별
2-1. 속해있으면 정답
2-2. 속해있지 않으면, node2를 현재 node2의 부모로 바꿔줌
```

```c++
#include <iostream>
#include <map>
#include <vector>
#include <algorithm>
using namespace std;
int T,N;
map<int,int> child_parent; //<자식, 부모>
int node1, node2, ans;
vector<int> parent1; //node1의 부모들
void findParent(int n){ //node1의 부모들 찾기
    int cur=n;

    parent1.push_back(cur);
    while(1){
        if(child_parent[cur]==0) break;
        cur = child_parent[cur];
        parent1.push_back(cur);
    }
    return;
}
void findCommonParent(){ //공통 부모 찾기

    vector<int>::iterator it;
    while(1){
        it = find(parent1.begin(), parent1.end(),node2);
        if(it!=parent1.end()){
            ans=node2;
            return;
        }
        else node2 = child_parent[node2];
    }

}
int main(){
    int A,B;

    cin>>T;
    while(T--){
        child_parent.clear();
        parent1.clear();
        cin>>N;
        for(int i=0; i<N-1; i++){
            cin>>A>>B;
            child_parent[B]=A;
        }
        cin>>node1>>node2;
        findParent(node1);
        findCommonParent();
        cout<<ans<<'\n';
    }

    return 0;
}
```

# 트리

[백준4803](https://www.acmicpc.net/problem/4803)

### Solution
* **그래프 & DFS**
* 초기화 위치 때문에 계속 WA 받음. (n입력받고, edge를 n+1만큼 반복하며 초기화하는 방식으로 변경)

```
<반례>
6 6
1 2
1 3
2 3
4 5
4 6
3 5
=> Case 1: No trees.
```

```c++
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;
int n,m, tc=1;
bool visited[501];
vector<int> edges[501];
bool DFS(int num, int before){
    int nxt;
    bool ret=true;
    visited[num]=1;

    for(int i=0; i<edges[num].size(); i++){
        nxt = edges[num][i];
        if(nxt==before) continue;
        if(visited[nxt]) return false;

        ret = DFS(nxt,num);
        if(!ret) return ret;
    }

    return ret;
}
int main(){
    int a,b, tree=0;

    
    while(1){
        cin>>n>>m;
        if(n==0&&m==0) break;
        //초기화 -> 위치 때문에 계속 WA 받음.
        for(int i=0; i<=n; i++) edges[i].clear();
        memset(visited, false, sizeof(visited));
        tree=0;

        for(int i=0; i<m; i++){
            cin>>a>>b;
            edges[a].push_back(b);
            edges[b].push_back(a);
        }

        for(int i=1; i<=n; i++){
            if(visited[i]) continue;
            if(DFS(i,-1)) tree++;
        }

        cout<<"Case "<<tc++<<": ";
        if(tree==0) cout<<"No trees."<<'\n';
        else if(tree==1) cout<<"There is one tree."<<'\n';
        else cout<<"A forest of "<<tree<<" trees."<<'\n';
    }

    return 0;
}
```

# 등수 찾기

[백준17616](https://www.acmicpc.net/problem/17616)

### Solution
* **DFS**

```c++
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;
int N,M,X;
int U,V; // 학생 X의 가장 높은 등수(U), 가장 낮은 등수(V)
vector<int> better[100001]; //[i]보다 잘한 사람들
vector<int> worse[100001]; //[i]보다 못한 사람들
bool visited[100001];
int worse_dfs(int cur){
    int ret=1,nxt;
    visited[cur] = 1;

    for(int i=0; i<worse[cur].size(); i++){
        nxt=worse[cur][i];
        if(visited[nxt]) continue;
        ret += worse_dfs(nxt);
    }

    return ret;
}
int better_dfs(int cur){
    int ret=1,nxt;
    visited[cur]=1;

    for(int i=0; i<better[cur].size(); i++){
        nxt=better[cur][i];
        if(visited[nxt]) continue;
        ret += better_dfs(nxt);
    }

    return ret;
}
int main(){
    int A,B;

    cin>>N>>M>>X;
    for(int i=0; i<M; i++){
        cin>>A>>B; //A가 B보다 더 잘함.
        better[B].push_back(A);
        worse[A].push_back(B);
    }

    memset(visited, false, sizeof(visited));
    U = better_dfs(X);
    memset(visited, false, sizeof(visited));
    V = N-worse_dfs(X)+1;
    cout<<U<<' '<<V;

    return 0;
}
```

# 전단지 돌리기
[백준19542](https://www.acmicpc.net/problem/19542)
### Solution

1. 1차 시도
* **DFS**
* leaf에서의 depth가 D이하이면, 꼭 방문하지 않아도 됨
* 방문해야 하는 곳의 수*2 -> 정답
* => 틀렸습니다.

```c++
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;
int N,S,D, ans=0;
vector<int> edges[100001];
bool visited[100001];
bool chk[100001]; // 방문해야하는 곳 저장
int DFS(int cur){
    int nxt;
    int ret=1, depth;
    visited[cur]=1;

    for(int i=0; i<edges[cur].size(); i++){
        nxt = edges[cur][i];
        if(visited[nxt]) continue;
        depth = DFS(nxt);
        if(depth>D) chk[cur]=1;
        ret += depth;
    }
    return ret;
}

int main(){
    int u,v;

    cin>>N>>S>>D;
    memset(visited, false, sizeof(visited));
    memset(chk, false, sizeof(chk));
    for(int i=1; i<N; i++){
        cin>>u>>v;
        edges[u].push_back(v);
        edges[v].push_back(u);
    }

    //거리 D 이하는 그 곳에 가지 않고도 전단지를 돌릴 수 있음
    DFS(S);
    for(int i=1; i<=N; i++){
        if(chk[i]) ans++;
    }
    cout<<ans*2;

    return 0;
}
```

2. 2차 도전
* chk 배열 안 쓰는 방식으로 풀어봄
* => 37%에서 틀렸습니다.

```c++
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;
int N,S,D, ans=0;
vector<int> edges[100001];
int visited[100001]; //D보다 크면 꼭 방문해야 함
int DFS(int cur){
    int nxt;
    int ret,depth=0;
    visited[cur]=1;

    for(int i=0; i<edges[cur].size(); i++){
        nxt = edges[cur][i];
        if(visited[nxt]) continue;
        ret = DFS(nxt);
        depth = max(depth,ret);
    }
    visited[cur] += depth;

    return visited[cur];
}

int main(){
    int u,v;

    cin>>N>>S>>D;
    memset(visited, 0, sizeof(visited));
    for(int i=1; i<N; i++){
        cin>>u>>v;
        edges[u].push_back(v);
        edges[v].push_back(u);
    }

    //거리 D 이하는 그 곳에 가지 않고도 전단지를 돌릴 수 있음
    DFS(S);
    for(int i=1; i<=N; i++){
        if(visited[i]>D) ans++;
    }
    cout<<(ans-1)*2; // 시작점 빼주기

    return 0;
}
```

3. 3차 도전
* 거리 이동하는 DFS 과정 하나 더 추가
* => AC

```c++
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;
int N,S,D;
vector<int> edges[100001];
int visited[100001]; //D보다 크면 꼭 방문해야 함
bool vst[100001];
int DFS(int cur){
    int nxt;
    int ret,depth=0;
    visited[cur]=1;

    for(int i=0; i<edges[cur].size(); i++){
        nxt = edges[cur][i];
        if(visited[nxt]) continue;
        ret = DFS(nxt);
        depth = max(depth,ret);
    }
    visited[cur] += depth;

    return visited[cur];
}
int Route(int cur){
    int nxt,ret=1;
    vst[cur]=1;
    for(int i=0; i<edges[cur].size(); i++){
        nxt = edges[cur][i];
        if(!vst[nxt] && visited[nxt]>D){
            ret += Route(nxt);
        }
    }
    return ret;
}
int main(){
    int u,v;

    cin>>N>>S>>D;
    memset(visited, 0, sizeof(visited));
    memset(vst, false, sizeof(vst));
    for(int i=1; i<N; i++){
        cin>>u>>v;
        edges[u].push_back(v);
        edges[v].push_back(u);
    }

    //거리 D 이하는 그 곳에 가지 않고도 전단지를 돌릴 수 있음
    DFS(S);
    //거리재기
    cout<<(Route(S)-1)*2; // 시작점 빼주기

    return 0;
}
```

# 양 구출 작전

### Solution
* **DFS**

1. 1차 시도
* **DFS**
* leaf노드까지 내려가지 않고, for문으로 방문하지 않은 섬마다 DFS돌기
* => 44% 시간초과

```c++
#include <iostream>
using namespace std;
int N;
long long ans=0;
char isl_type[123457];
long long animals[123457];
int bridge[123457];
bool movetoone(int cur, long long num){
    bool ret=true;
    if(cur==1){
        ans += num;
        return true;
    }
    //늑대 섬
    if(isl_type[cur]=='W'){
        if(animals[cur]>=num){
            animals[cur] -= num;
            num=0;
            return false;
        }
        else{
            num -= animals[cur];
            animals[cur]=0;
        }
    }
    //양 섬
    else{
        num += animals[cur];
        animals[cur] = 0;
    }
    //이동
    ret = movetoone(bridge[cur],num);
    return ret;
}
int main(){

    cin>>N;
    for(int i=2; i<=N; i++){
        cin>>isl_type[i]>>animals[i]>>bridge[i];
    }

    for(int i=2; i<=N; i++){
        if(isl_type[i]=='S' && animals[i]>0){
            movetoone(i,0);
        }
    }

    cout<<ans;

    return 0;
}
```

2. 2차 시도
* **DFS**
* leaf node까지 내려간 후 올라오며 살아있는 양의 수 계산
* -> 이전 방법보다 연산을 줄일 수 있는 방법

```c++
#include <iostream>
#include <vector>
using namespace std;
int N;
long long ans=0;
char isl_type[123457];
long long animals[123457];
vector<int> v[123457];
long long movetoone(int cur){
    long long ret=0;
    int nxt;

    if(v[cur].empty()){
        //leaf node
        if(isl_type[cur]=='S') return animals[cur];
        else return 0;
    }

    //no leaf node
    for(int i=0; i<v[cur].size(); i++){
        nxt = v[cur][i];
        ret += movetoone(nxt);
    }
    if(isl_type[cur]=='S') ret += animals[cur];
    else ret -= animals[cur];
    ret = ret<0 ? 0:ret;

    return ret;
}
int main(){
    int p;

    cin>>N;
    for(int i=2; i<=N; i++){
        cin>>isl_type[i]>>animals[i]>>p;
        v[p].push_back(i);
    }

    for(int i=0; i<v[1].size(); i++){
        ans += movetoone(v[1][i]);
    }

    cout<<ans;

    return 0;
}
```

# 벽 부수고 이동하기

[백준2206](https://www.acmicpc.net/problem/2206)

### Solution
* **BFS**

1. 1차 도전
* **BFS**
* 벽 하나씩 제거하며 각각 BFS돌기
* =>시간초과
```c++
#include <iostream>
#include <vector>
#include <queue>
using namespace std;
int N,M, ans=987654321;
string map[1000];
int route[4][2] = {{0,1},{1,0},{0,-1},{-1,0}};
vector<pair<int,int>> walls;
int visited[1000][1000];
int BFS(){
    // (1,1) -> (N,M)
    int x,y,dx,dy;
    queue<pair<int,int>> q;
    q.push({0,0});
    visited[0][0]=1;
    while(!q.empty()){
        x=q.front().first, y=q.front().second;
        q.pop();
        for(int i=0; i<4; i++){
            dx=x+route[i][0], dy=y+route[i][1];
            if(dx<0||dy<0||dx>=N||dy>=M) continue;
            if(map[dx][dy]=='1') continue;
            if(visited[dx][dy]>visited[x][y]+1){
                visited[dx][dy] = visited[x][y]+1;
                q.push({dx,dy});
            }
        }
    }
    return visited[N-1][M-1];
}
void init_visited(){
    for(int i=0; i<1000; i++){
        for(int j=0; j<1000; j++) visited[i][j]=987654321;
    }
}
int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cin>>N>>M;
    for(int i=0; i<N; i++){
        cin>>map[i];
        for(int j=0; j<M; j++){
            if(map[i][j]=='1') walls.push_back({i,j});
        }
    }

    //벽을 한 개까지 부수고 이동할 수 있음
    for(int i=0; i<walls.size(); i++){
        map[walls[i].first][walls[i].second] = '0';
        init_visited();
        ans = min(ans,BFS());
        map[walls[i].first][walls[i].second] = '1';
    }
    if(walls.empty()) ans = min(ans,BFS());
    if(ans==987654321) cout<<-1;
    else cout<<ans;

    return 0;
}
```

2. 2차 도전
* **BFS**
* visited에 해당 위치까지 오는데 벽을 부쉈을 때/안부쉈을 때 나눠서 저장해야 함
    * ex) (2,2)까지 오는데 벽을 부수는게 최적이고, (2,2)에서 (3,3)까지 가는데 또 부숴야만 이동할 수 있을 수도 있는 케이스 존재하므로
* => AC

```c++
#include <iostream>
#include <queue>
using namespace std;
int N,M, ans=987654321;
string map[1000];
int route[4][2] = {{0,1},{1,0},{0,-1},{-1,0}};
int visited[1000][1000][2]; // [x][y][여기 오기까지 벽을 부순적 있는가]
void BFS(){
    // (0,0) -> (N-1,M-1)
    int x,y,dx,dy;
    int wall_break;
    queue<pair<pair<int,int>,int>> q; //<<x,y>,벽부수기>
    q.push({{0,0},0});
    visited[0][0][0] = visited[0][0][1] =1;
    while(!q.empty()){
        x=q.front().first.first, y=q.front().first.second;
        wall_break = q.front().second;
        q.pop();
        for(int i=0; i<4; i++){
            dx=x+route[i][0], dy=y+route[i][1];
            if(dx<0||dy<0||dx>=N||dy>=M) continue;
            if(map[dx][dy]=='1'){
                if(wall_break) continue;
                else { // 벽 부수기
                    if(visited[dx][dy][1] > visited[x][y][0]+1){
                        visited[dx][dy][1] = visited[x][y][0]+1;
                        q.push({{dx,dy},1});
                    }
                }
            }
            else{
                if(visited[dx][dy][wall_break] > visited[x][y][wall_break]+1){
                    visited[dx][dy][wall_break] = visited[x][y][wall_break]+1;
                    q.push({{dx,dy},wall_break});
                }
            }
        }
    }
    return;
}
int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cin>>N>>M;
    for(int i=0; i<N; i++){
        cin>>map[i];
    }

    //벽을 한 개까지 부수고 이동할 수 있음
    for(int i=0; i<N; i++){
        for(int j=0; j<M; j++){
            visited[i][j][0] = visited[i][j][1] = 987654321;
        }
    }
    BFS();
    ans = min(ans,visited[N-1][M-1][0]);
    ans = min(ans, visited[N-1][M-1][1]);
    if(ans==987654321) cout<<-1;
    else cout<<ans;

    return 0;
}
```

# 문제집

[백준 1766](https://www.acmicpc.net/problem/1766)

### Solution
* **위상정렬**

```c++
#include <iostream>
#include <vector>
#include <cstring>
#include <queue>
using namespace std;
int N,M;
vector<int> preSolve[32001]; //먼저 풀어야 함
vector<int> afterSolve[32001];
queue<int> q;
vector<int> ans;
bool visited[32001];
int entry[32001]; //진입차수
int main(){
    int A,B;
    memset(visited, false, sizeof(visited));
    memset(entry, 0, sizeof(entry));

    cin>>N>>M;
    for(int i=0; i<M; i++){
        cin>>A>>B;
        preSolve[B].push_back(A);
        afterSolve[A].push_back(B);
        entry[B]++;
    }

    int cnt=0,cur;
    while(cnt<N){
        for(int i=1; i<N+1; i++){
            if(!entry[i] && !visited[i]){
                q.push(i);
                ans.push_back(i);
                visited[i] = 1;
                cnt++;
                break;
            }
        }

        cur = q.front();
        q.pop();
        for(int i=0; i<afterSolve[cur].size(); i++){
            entry[afterSolve[cur][i]]--;
        }
    }

    for(int i=0; i<ans.size(); i++) cout<<ans[i]<<' ';

    return 0;
}
```

# 치즈

[백준2636](https://www.acmicpc.net/problem/2636)

### Solution
* **BFS**

```c++
#include <iostream>
#include <vector>
#include <cstring>
#include <queue>
using namespace std;
int r,c;
int map[100][100];
int cp_map[100][100];
int t_ans=0, cheese; //모두 녹아 없어지는데 걸리는 시간, 모두 녹기 한 시간 전 치즈 조각
int all_cheese=0;
int route[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
bool visited[100][100];
void BFS(int a, int b){
    queue<pair<int,int>> q;
    int x,y,dx,dy;
    memcpy(cp_map, map, sizeof(map));

    q.push({a,b});
    while(!q.empty()){
        x=q.front().first, y=q.front().second;
        q.pop();
        for(int i=0; i<4; i++){
            dx=x+route[i][0], dy=y+route[i][1];
            if(dx<0||dy<0||dx>=r||dy>=c) continue;
            if(visited[dx][dy]) continue;
            if(map[dx][dy]){
                //테두리
                visited[dx][dy]=1;
                cp_map[dx][dy]=0;
                all_cheese--;
            }
            else{
                visited[dx][dy]=1;
                q.push({dx,dy});
            }
        }
    }

    memcpy(map, cp_map, sizeof(map));

    return;
}
int main(){
    memset(visited, false, sizeof(visited));

    cin>>r>>c;
    for(int i=0; i<r; i++){
        for(int j=0; j<c; j++){
            cin>>map[i][j];
            if(map[i][j]) all_cheese++;
        }
    }

    while(all_cheese>0){
        memset(visited, false, sizeof(visited));
        cheese = all_cheese;
        BFS(0,0);
        t_ans++;
    }

    cout<<t_ans<<'\n'<<cheese;

    return 0;
}
```