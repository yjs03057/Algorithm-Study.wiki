## 목차

* [메모이제이션](#메모이제이션)
* [최소비용 & 최단거리](#최소비용-최단거리) 
* [백준 1,2,3 더하기 4](#1,2,3-더하기-4)
* [백준 이친수](#이친수)
* [백준 퇴사](#퇴사)
* [백준 동물원](#동물원)
* [백준 상자넣기](#상자넣기)
* [백준 전깃줄](#전깃줄)
* [백준 팰린드롬?](#팰린드롬)
* [백준 점프 점프](#점프-점프)
* [백준 조합](#조합)
* [백준 줄세우기](#줄세우기)
* [백준 파일 합치기](#파일-합치기)
* [백준 작업](#작업)
* [백준 괄호 추가하기 3](#괄호-추가하기-3)
* [백준 그림 교환](#그림-교환)
* [백준 평범한 배낭](#평범한-배낭)
* [백준 보드게임](#보드게임)
* [백준 악수](#악수)
* [백준 게임 개발](#게임-개발)
* [백준 Dance Dance Revolution](#Dance-Dance-Revolution)
* [백준 기업투자](#기업투자)
* [백준 멀티탭 스케줄링](#멀티탭-스케줄링)
* [백준 이항 계수 2](#이항-계수-2)
* [백준 파이프 옮기기 1](#파이프-옮기기-1)
* [백준 카드 구매하기](#카드-구매하기)
* [백준 줄어들지 않아](#줄어들지-않아)
* [백준 알약](#알약)
* [백준 RGB거리 2](#RGB거리-2)
* [백준 스티커](#스티커)
* [백준 암호코드](#암호코드)
* [백준 벼락치기](#벼락치기)
* [백준 문자판](#문자판)
* [백준 신나는 함수 실행](#신나는-함수-실행)
* [백준 카우버거 알바생](#카우버거-알바생)
* [백준 사탕 가게](#사탕-가게)
* [백준 LCS](#LCS)
* [백준 가장 긴 증가하는 부분 수열 4](#가장-긴-증가하는-부분-수열-4)
* [백준 최단경로](#최단경로)
* [백준 주지수](#주지수)
* [백준 특정한 최단 경로](#특정한-최단-경로)
* [백준 플로이드](#플로이드)
* [백준 운동](#운동)
* [백준 타임머신](#타임머신)
* [백준 가장 긴 바이토닉 부분 수열](#가장-긴-바이토닉-부분-수열)
* [백준 미확인 도착지](#미확인-도착지)
* [백준 태상이의 훈련소 생활](#태상이의-훈련소-생활)
* [백준 UNIST는 무엇의 약자일까?](#UNIST는-무엇의-약자일까?)
* [백준 도로의 개수](#도로의-개수)
* [백준 합분해](#합분해)

# 메모이제이션
### 정의
메모이제이션(Memoization) : 컴퓨터 프로그램이 동일한 계산을 반복해야 할 때, 이전에 계산한 값을 메모리에 저장함으로써 동일한 계산의 반복 수행을 제거하여 프로그램 실행 속도를 빠르게 하는 기술 
-> 동적 계획법의 핵심이 되는 기술

# 최소비용 최단거리

### 다익스트라
* DP문제임
* 현재 노드와 연결된 노드들 중, 비용이 가장 적게 드는 정점을 선택하는 방법
* 주로 priority_queue 사용하여 구현함
    * priority_queue는 내림차순 정렬되기 때문에, (-가중치)로 저장
    * priority_queue 사용 => 시간복잡도 O(|E||log|V|)

### 플로이드-와샬
* '모든 정점'에서 '모든 정점'으로 가는 최단 거리를 구할 때 사용
* _'거쳐가는 정점'_을 기준으로 최단 거리 구하는 알고리즘
* 3중 for문으로 구현 가능
    * _거쳐가는 정점_이 for문 가장 밖에 있어야 함.
    * 그렇지 않으면, 여러 정점을 거쳐가는 경로를 못 찾음
```
for(int k=1; k<=N; j++){ //거쳐가는 정점
    for(int i=1; i<=N; i++){ //출발지
        for(int j=1; j<=N; j++){ //도착지
        }
    }
}
```

### 벨만-포드
* 특정 출발지에서 다른 곳으로 최단거리를 찾을 때 사용하는 알고리즘
* 그래프 가중치에 음수가 포함됐을 때 사용
* 시간복잡도 O(VE) V: 정점 수, E: 간선 수
```
<작동 방식>
정점 수 (n)-1 만큼 아래 과정 반복
1) 매 반복마다 **모든 간선** 확인
2) 현재 간선의 출발지로 가는 데 최단거리 갱신됨 && 현재 간선을 거쳐서 도착지로 이동하는 것이 최단거리일 경우
    => 갱신
3) 음수 순환 -> 최단 거리 찾지 못함.
    3-1) n-1번 반복 이후, n번째에도 최단거리가 갱신되면 => 음수 순환
```

# 1,2,3 더하기 4

[백준15989](https://www.acmicpc.net/problem/15989)

### Solution
- **다이나믹 프로그래밍**
- DP 몸풀기용 문제인데, 수학적으로 풀어버렸다.....

```c++
#include <iostream>

using namespace std;

int solution(int n) {

	int ans = 0;
	int number = n;
	int three = n / 3;
	int two = 0;

	for (int i = three; i >= 0; i--) {
		number = number - i * 3;
		if (number == 0) {
			ans++;
		}
		else {
			two = number / 2 + 1;
			ans += two;
		}
		number = n;
	}

	return ans;
}

int main() {

	int t, n;
	cin >> t;
	
	for (int i = 0; i < t; i++) {
		cin >> n;
		cout << solution(n) << endl;
	}

	return 0;
}
```

# 이친수

### 문제
0과 1로만 이루어진 수를 이진수라 한다. 이러한 이진수 중 특별한 성질을 갖는 것들이 있는데, 이들을 이친수(pinary number)라 한다. 이친수는 다음의 성질을 만족한다.

이친수는 0으로 시작하지 않는다.
이친수에서는 1이 두 번 연속으로 나타나지 않는다. 즉, 11을 부분 문자열로 갖지 않는다.
예를 들면 1, 10, 100, 101, 1000, 1001 등이 이친수가 된다. 하지만 0010101이나 101101은 각각 1, 2번 규칙에 위배되므로 이친수가 아니다.

N(1 ≤ N ≤ 90)이 주어졌을 때, N자리 이친수의 개수를 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 N이 주어진다.

### 출력
첫째 줄에 N자리 이친수의 개수를 출력한다.

### Solution
* **다이나믹 프로그래밍**
* N-1자리의 이친수를 가져와 뒤에 0 또는 1을 붙여 N자리의 이친수를 만들 수 있다.
* 0으로 끝나는 이친수 뒤에는 0과 1이 붙을 수 있다.
* 1로 끝나는 이친수 뒤에는 1이 붙을 수 있다.

```c++
#include <iostream>
using namespace std;
int main(){

    int n;
    cin>>n;

    long int arr[91][2];
    //arr[i][0] 0으로 끝나는 이친수
    //arr[i][1] 1로 끝나는 이친수
    arr[1][0] = 0;
    arr[1][1] = 1;
    arr[2][0] = 1;
    arr[2][1] = 0;

    for(int i=3; i<=n; i++){
        arr[i][0] = arr[i-1][0] + arr[i-1][1];
        arr[i][1] = arr[i-1][0];
    }

    cout<<arr[n][0]+arr[n][1] <<endl;

    return 0;
}
```

# 퇴사

[백준14501](https://www.acmicpc.net/problem/14501)

### Solution
* **다이나믹 프로그래밍**

```c++
#include <iostream>

using namespace std;

int main() {

	int n;
	int arrT[16] = { 0 };
	int arrP[16] = { 0 };
	int dp[17] = { 0 };
	//17로 해주는 이유는 n=15일 때, max(0, dp[i+1])-> 여기서 dp[i+1]을 가져오기 위함

	cin >> n;
	for (int i = 1; i <= n; i++) {
		cin >> arrT[i] >> arrP[i];
	}
	for (int i = n; i >= 1; i--) {
		if (n - i + 1 >= arrT[i]) {
			dp[i] = max(dp[i + 1], arrP[i] + dp[i + arrT[i]]);
			
		}
		else {
			dp[i] = max(0, dp[i + 1]);
		}
	}

	
	cout << dp[1] << endl;

	return 0;
}
```
# 동물원

[백준1309](https://www.acmicpc.net/problem/1309)

### Solution
* **다이나믹 프로그래밍**

```c++
#include <iostream>

using namespace std;

int n;
int dp[100001][3];

int main() {
	
	//윗 줄에
	dp[1][0] = 1;	//양 쪽에 사자가 없을 때
	dp[1][1] = 1;	//왼 쪽에 사자가 없을 때
	dp[1][2] = 1;	//오른 쪽에 사자가 없을 때
	
	cin >> n;
	
	for (int i = 2; i <= n; i++) {
		dp[i][0] = (dp[i - 1][0] + dp[i - 1][1] + dp[i - 1][2]) % 9901;
		dp[i][1] = (dp[i - 1][0] + dp[i - 1][2]) % 9901;
		dp[i][2] = (dp[i - 1][0] + dp[i - 1][1]) % 9901;
	}
	
	cout << (dp[n][0] + dp[n][1] + dp[n][2]) % 9901 << endl;
	

	return 0;
}
```

# 상자넣기

[백준1965](https://www.acmicpc.net/problem/1965)

### Solution
* **다이나믹 프로그래밍**

```c++
#include <iostream>

using namespace std;

int main() {

	int n;
	int arr[1000];
	int dp[1000];
	int MAX_INT = 0;
	cin >> n;

	fill_n(dp, 1000, 1);

	for (int i = 0; i < n; i++) {
		cin >> arr[i];
	}

	for (int i = 0; i < n; i++) {
		for (int j = 0; j < i; j++) {
			if (arr[j] < arr[i] && dp[i] < dp[j] + 1) {
				dp[i] = dp[j] + 1;
			}
		}
		MAX_INT = max(MAX_INT, dp[i]);
	}

	cout << MAX_INT << endl;

	return 0;
}
```

# 전깃줄

### 문제
두 전봇대 A와 B 사이에 하나 둘씩 전깃줄을 추가하다 보니 전깃줄이 서로 교차하는 경우가 발생하였다. 합선의 위험이 있어 이들 중 몇 개의 전깃줄을 없애 전깃줄이 교차하지 않도록 만들려고 한다.

예를 들어, <그림 1>과 같이 전깃줄이 연결되어 있는 경우 A의 1번 위치와 B의 8번 위치를 잇는 전깃줄, A의 3번 위치와 B의 9번 위치를 잇는 전깃줄, A의 4번 위치와 B의 1번 위치를 잇는 전깃줄을 없애면 남아있는 모든 전깃줄이 서로 교차하지 않게 된다.

![](https://www.acmicpc.net/upload/images/i7Wn4h3qIiezi.jpg)

전깃줄이 전봇대에 연결되는 위치는 전봇대 위에서부터 차례대로 번호가 매겨진다. 전깃줄의 개수와 전깃줄들이 두 전봇대에 연결되는 위치의 번호가 주어질 때, 남아있는 모든 전깃줄이 서로 교차하지 않게 하기 위해 없애야 하는 전깃줄의 최소 개수를 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에는 두 전봇대 사이의 전깃줄의 개수가 주어진다. 전깃줄의 개수는 100 이하의 자연수이다. 둘째 줄부터 한 줄에 하나씩 전깃줄이 A전봇대와 연결되는 위치의 번호와 B전봇대와 연결되는 위치의 번호가 차례로 주어진다. 위치의 번호는 500 이하의 자연수이고, 같은 위치에 두 개 이상의 전깃줄이 연결될 수 없다.

### 출력
첫째 줄에 남아있는 모든 전깃줄이 서로 교차하지 않게 하기 위해 없애야 하는 전깃줄의 최소 개수를 출력한다.

### Solution
* **다이나믹 프로그래밍**
* A를 기준으로 오름차순 Sort -> B도 오름차순이어야 전깃줄이 겹치지 않음.
* LIS로 푸는 것!! LIS 이젠 공부 좀 하자....

```c++
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
int sortArr(const pair<int,int> &a, const pair<int,int> &b){

    return a.first < b.first;
}
int main(){

    int n,x,y,ans=1;
    vector<pair<int,int>> arr(501);

    cin>>n;
    int dp[100];
    fill_n(dp,n,1);

    for(int i=0; i<n; i++){
        cin>>x>>y;
        arr[i] = make_pair(x,y);
    }

    //A를 기준으로 정렬
    sort(arr.begin(), arr.begin()+n, sortArr);

    int size=0;
    for(int i=1; i<n; i++){
        for(int j=i-1; j>=0; j--){
            if(arr[j].second<arr[i].second){    //오름차순인지 확인
                dp[i] = max(dp[i],dp[j]+1);
            }
            ans = max(ans, dp[i]);
        }
    }

    cout<<n - ans<<endl;

    return 0;
}
```

```java
import java.util.*;

public class Main {

    public static void main(String[] args) {
        // write your code here
        int n,x,y,ans=1;

        Scanner sc = new Scanner(System.in);
        Vector<Pair> arr = new Vector<>();
        Vector<Integer> v = new Vector<>();

        n = sc.nextInt();
        int[] dp = new int[100];
        for(int i=0; i<100; i++) dp[i]=1;

        for(int i=0; i<n; i++){
            x = sc.nextInt();
            y = sc.nextInt();
            Pair p = new Pair(x,y);
            arr.add(p);
        }

        //정렬
        Collections.sort(arr, new Comparator<Pair>() {
            @Override
            public int compare(Pair p1, Pair p2) {
                return Integer.compare(p1.x, p2.x);
            }
        });

        int size=0;
        for(int i=1; i<n; i++){
            for(int j=i-1; j>=0; j--){
                if(arr.get(j).y < arr.get(i).y){
                    dp[i] = dp[i] > dp[j]+1 ? dp[i] : dp[j]+1;
                }
                ans = ans > dp[i] ? ans : dp[i];
            }
        }
        System.out.println(n-ans);
    }

}

class Pair{
    public int x;
    public int y;
    Pair(int x, int y){
        this.x = x;
        this.y = y;
    }
}

```


# 팰린드롬

### 문제
명우는 홍준이와 함께 팰린드롬 놀이를 해보려고 한다.

먼저, 홍준이는 자연수 N개를 칠판에 적는다. 그 다음, 명우에게 질문을 총 M번 한다.

각 질문은 두 정수 S와 E(1 ≤ S ≤ E ≤ N)로 나타낼 수 있으며, S번째 수부터 E번째 까지 수가 팰린드롬을 이루는지를 물어보며, 명우는 각 질문에 대해 팰린드롬이다 또는 아니다를 말해야 한다.

예를 들어, 홍준이가 칠판에 적은 수가 1, 2, 1, 3, 1, 2, 1라고 하자.

S = 1, E = 3인 경우 1, 2, 1은 팰린드롬이다.
S = 2, E = 5인 경우 2, 1, 3, 1은 팰린드롬이 아니다.
S = 3, E = 3인 경우 1은 팰린드롬이다.
S = 5, E = 7인 경우 1, 2, 1은 팰린드롬이다.
자연수 N개와 질문 M개가 모두 주어졌을 때, 명우의 대답을 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 수열의 크기 N (1 ≤ N ≤ 2,000)이 주어진다.

둘째 줄에는 홍준이가 칠판에 적은 수 N개가 순서대로 주어진다. 칠판에 적은 수는 100,000보다 작거나 같은 자연수이다.

셋째 줄에는 홍준이가 한 질문의 개수 M (1 ≤ M ≤ 1,000,000)이 주어진다.

넷째 줄부터 M개의 줄에는 홍준이가 명우에게 한 질문 S와 E가 한 줄에 하나씩 주어진다.

### 출력
총 M개의 줄에 걸쳐 홍준이의 질문에 대한 명우의 답을 입력으로 주어진 순서에 따라서 출력한다. 팰린드롬인 경우에는 1, 아닌 경우에는 0을 출력한다.

### Solution
* **다이나믹 프로그래밍**
* 팰린드롬과의 싸움에서 이겼다.

```c++
#include <iostream>

using namespace std;

int arr[2000];
int dp[2000][2000];
int main() {

	//입출력 속도 늘리기
	cin.tie(NULL);
	ios_base::sync_with_stdio(false);

	int n;
	cin >> n;
	for (int i = 0; i < n; i++) {
		cin >> arr[i];
		dp[i][i] = 1;
	}

	//dp채우는 알고리즘
	for (int dist = 1; dist < n; dist++) {
		if (dist == 1 || dist == 2) {
			for (int i = 0; i < n - dist; i++) {
				if (arr[i] == arr[i + dist]) {
					dp[i][i + dist] = 1;
				}
				else {
					dp[i][i + dist] = 0;
				}
			}
		}
		else {
			//dist: 3~n-1
			for (int i = 0; i < n - dist; i++) {
				if (arr[i] == arr[i + dist] && 
					dp[i+1][i+dist-1]) {
					//양 끝도 같고, 사이에 있는 수도 팰린드롬이고
					dp[i][i + dist] = 1;
				}
				else {
					dp[i][i + dist] = 0;
				}
			}
		}
	}

	int m,s,e;
	cin >> m;
	for (int i = 0; i < m; i++) {
		cin >> s >> e;
		cout << dp[s - 1][e - 1] << "\n";
	}
	
	return 0;
}
```

# 점프 점프

### 문제
재환이가 1×N 크기의 미로에 갇혀있다. 미로는 1×1 크기의 칸으로 이루어져 있고, 각 칸에는 정수가 하나 쓰여 있다. i번째 칸에 쓰여 있는 수를 Ai라고 했을 때, 재환이는 Ai이하만큼 오른쪽으로 떨어진 칸으로 한 번에 점프할 수 있다. 예를 들어, 3번째 칸에 쓰여 있는 수가 3이면, 재환이는 4, 5, 6번 칸 중 하나로 점프할 수 있다.

재환이는 지금 미로의 가장 왼쪽 끝에 있고, 가장 오른쪽 끝으로 가려고 한다. 이때, 최소 몇 번 점프를 해야 갈 수 있는지 구하는 프로그램을 작성하시오. 만약, 가장 오른쪽 끝으로 갈 수 없는 경우에는 -1을 출력한다.

### 입력
첫째 줄에 N(1 ≤ N ≤ 1,000)이 주어진다. 둘째 줄에는 Ai (0 ≤ Ai ≤ 100)가 주어진다.

### 출력
재환이가 최소 몇 번 점프를 해야 가장 오른쪽 끝 칸으로 갈 수 있는지 출력한다. 만약, 가장 오른쪽 끝으로 갈 수 없는 경우에는 -1을 출력한다.

### Solution
* **다이나믹 프로그래밍**

```c++
#include <iostream>

using namespace std;

int dp[1000];
int main() {

	int n;
	int arr[1000];
	fill_n(dp, 1000, 999999);
	dp[0] = 0;

	cin >> n;
	for (int i = 0; i < n; i++) {
		cin >> arr[i];
	}

	for (int i = 0; i < n; i++) {
		for (int j = 1; j <= arr[i]; j++) {
			dp[i + j] = min(dp[i] + 1,dp[i+j]);
		}
	}

	if (dp[n - 1] == 999999) {
		cout << -1 << endl;
	}
	else {
		cout << dp[n - 1] << endl;
	}

	return 0;
}
```

# 조합

### 문제
nCm을 출력한다.

### 입력
n과 m이 주어진다. (5 ≤ n ≤ 100, 5 ≤ m ≤ 100, m ≤ n)

### 출력
nCm을 출력한다.

### Solution
* **다이나믹 프로그래밍**
* 큰 수 연산 (big int 연산).......

```c++
#include <iostream>
#include <string>
#include <algorithm>

using namespace std;

string dp[101][101];
string bigIntAdd(string a, string b){

    long long sum = 0;
    string result="";

    while(!a.empty() || !b.empty() || sum){
        if(!a.empty()){
            sum += a.back() - '0';  //숫자로 만들어주기
            a.pop_back();
        }
        if(!b.empty()){
            sum+=b.back() - '0';
            b.pop_back();
        }
        result.push_back((sum%10)+'0');//string으로 만들어주기
        sum /= 10;
    }
    reverse(result.begin(), result.end());
    return result;
}
string comb(int n, int m){

    if(n==m || m==0){
        return "1";
    }

    string &result = dp[n][m];
    if(result != ""){
        return result;
    }

    result = bigIntAdd(comb(n-1,m-1),comb(n-1,m));
    return result;
}

int main() {
    int n, m;
    cin >> n >> m;
    //nCr = n-1Cr + n-1Cr-1
    cout << comb(n,m) << endl;

    return 0;
}
```
# 줄세우기

[백준 2631](https://www.acmicpc.net/problem/2631)

### Solution
* **다이나믹 프로그래밍**
* 오름차순 정렬을 해야하는 걸 보자마자 LIS인걸 깨달았다.
* 역시 LIS를 공부해놓길 잘했다.

```c++
#include <iostream>
using namespace std;
int main(){

    int n, arr[201], dp[201], ans=0;
    cin>>n;
    fill_n(dp,201,1);
    for(int i=1; i<=n; i++){
        cin>>arr[i];
    }

    for(int i=1; i<=n; i++){
        for(int j=i-1; j>=1; j--){
            if(arr[j]< arr[i]){
                dp[i] = max(dp[i], dp[j]+1);
            }
            ans = max(ans,dp[i]);
        }
    }

    cout<<n - ans<<endl;

    return 0;
}
```

# 파일 합치기

[백준11066](https://www.acmicpc.net/problem/11066)

### Solution
* **다이나믹 프로그래밍**
* 선언을 main 안에서 하면 "틀렸습니다"...
* ㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠ

```c++
#include <iostream>
using namespace std;
int t,k;
int dp[501][501];
int sum[501];
int arr[501];
int main(){

    sum[0] = 0;
    cin>>t;

    for(int i=0; i<t; i++){
        cin>>k;
        for(int j=1; j<=k; ++j){
            cin>>arr[j];
            sum[j] = sum[j-1]+arr[j];
        }

        ///solution
       for(int d = 1; d<k; ++d){
           //d가 거리차이
           //거리차이 1부터 채우기
           //dp[1][3]의 경우, dp[1][2] & dp[2][3]을 가져다 써야 하므로
           for(int tx=1; tx<=k-d; ++tx){
               int ty = tx+d;
               dp[tx][ty] = 1000000007;

               for(int mid = tx; mid <ty; ++mid){
                   dp[tx][ty] =
                           min(dp[tx][ty], dp[tx][mid] + dp[mid+1][ty] + sum[ty] - sum[tx-1]);
               }
           }
       }

       cout<<dp[1][k]<<endl;

    }

    return 0;
}
```

# 작업

### 문제
수행해야 할 작업 N개 (3 ≤ N ≤ 10000)가 있다. 각각의 작업마다 걸리는 시간(1 ≤ 시간 ≤ 100)이 정수로 주어진다.

몇몇 작업들 사이에는 선행 관계라는 게 있어서, 어떤 작업을 수행하기 위해 반드시 먼저 완료되어야 할 작업들이 있다. 이 작업들은 번호가 아주 예쁘게 매겨져 있어서, K번 작업에 대해 선행 관계에 있는(즉, K번 작업을 시작하기 전에 반드시 먼저 완료되어야 하는) 작업들의 번호는 모두 1 이상 (K-1) 이하이다. 작업들 중에는, 그것에 대해 선행 관계에 있는 작업이 하나도 없는 작업이 반드시 하나 이상 존재한다. (1번 작업이 항상 그러하다)

모든 작업을 완료하기 위해 필요한 최소 시간을 구하여라. 물론, 서로 선행 관계가 없는 작업들은 동시에 수행 가능하다.

### 입력
첫째 줄에 N이 주어진다.

두 번째 줄부터 N+1번째 줄까지 N개의 줄이 주어진다. 2번째 줄은 1번 작업, 3번째 줄은 2번 작업, ..., N+1번째 줄은 N번 작업을 각각 나타낸다. 각 줄의 처음에는, 해당 작업에 걸리는 시간이 먼저 주어지고, 그 다음에 그 작업에 대해 선행 관계에 있는 작업들의 개수(0 ≤ 개수 ≤ 100)가 주어진다. 그리고 선행 관계에 있는 작업들의 번호가 주어진다.

### 출력
첫째 줄에 모든 작업을 완료하기 위한 최소 시간을 출력한다.

### Solution
* **DP**
* 'K번 작업에 대해 선행 관계에 있는(즉, K번 작업을 시작하기 전에 반드시 먼저 완료되어야 하는) 작업들의 번호는 모두 1 이상 (K-1) 이하이다.' -> 이 조건이 있기 때문에, DP가능
* 원래 선행작업 → '위상정렬'이라고 한다.

```c++
#include <iostream>
#include <vector>
using namespace std;
int work[10001]={0};
int dp[10001] = {0};
vector<int> prework[10001];
int main(){
    int n, cnt=0, tmp=0, maxTime=0;
    cin>>n;
    for(int i=1; i<=n; i++){
        cin>>work[i] >> cnt;
        for(int j=0; j<cnt; j++){
            cin>>tmp;
            prework[i].push_back(tmp);
        }
    }

    dp[1] = work[1];

    for(int i=2; i<=n; i++){
        dp[i] = work[i];
        for(int j=0; j<prework[i].size(); j++){
            dp[i] = max(dp[i], dp[prework[i][j]]+work[i]);
        }
        maxTime = max(maxTime, dp[i]);
    }

    cout<<maxTime<<endl;

    return 0;
}
```

# 괄호 추가하기 3

### 문제
길이가 N인 수식이 있다. 수식은 0보다 크거나 같고, 9보다 작거나 같은 정수와 연산자(+, -, ×)로 이루어져 있다. 곱하기의 연산자 우선순위가 더하기와 빼기보다 높기 때문에, 곱하기를 먼저 계산 해야 한다. 수식을 계산할 때는 왼쪽에서부터 순서대로 계산해야 한다. 예를 들어, 3+8×7-9×2의 결과는 41이다.

수식에 괄호를 추가하면, 괄호 안에 들어있는 식은 먼저 계산해야 한다. 예를 들어, 3+8×7-9×2에 괄호를 (3+8)×7-(9×2)와 같이 추가했으면, 식의 결과는 59가 된다. 중첩된 괄호도 사용할 수 있고, 괄호 안에 여러 개의 연산자가 들어 있어도 된다. 즉, 3+((8×7)-9)×2, 3+((8×7)-(9×2)), (3+8)×(7-9×2) 모두 올바른 식이고, 결과는 97, 41, -121이다.

수식이 주어졌을 때, 괄호를 적절히 추가해 만들 수 있는 식의 결과의 최댓값을 구하는 프로그램을 작성하시오. 추가하는 괄호 개수의 제한은 없으며, 추가하지 않아도 된다.

### 입력
첫째 줄에 수식의 길이 N(1 ≤ N ≤ 19)가 주어진다. 둘째 줄에는 수식이 주어진다. 수식에 포함된 정수는 모두 0보다 크거나 같고, 9보다 작거나 같다. 문자열은 정수로 시작하고, 연산자와 정수가 번갈아가면서 나온다. 연산자는 +, -, * 중 하나이다. 여기서 *는 곱하기 연산을 나타내는 × 연산이다. 항상 올바른 수식만 주어지기 때문에, N은 홀수이다.

### 출력
첫째 줄에 괄호를 적절히 추가해서 얻을 수 있는 결과의 최댓값을 출력한다. 정답은 2^31보다 작고, -2^31보다 크다.

### Solution
* **DP**
* dp[i][j] -> i~j 구간에서의 최댓값
* 보통의 경우라면 dp배열이 하나일 것이다.
* 음수 * 음수가 최댓값이 될 경우를 고려하여 min_dp 배열도 만든 것이다.
* climits를 include함으로써, INT_MIN, INT_MAX를 사용할 수 있다.
* min_dp를 고려하지 않고, 초기화를 0으로 하면 안 된다....

```c++
#include <iostream>
#include <algorithm>
#include <vector>
#include <climits>

using namespace std;
int n, max_dp[19][19], min_dp[19][19];
int numArr[19];
char opArr[19];
int calc(char oper, int num1, int num2){
    if(oper == '+') return num1+num2;
    else if(oper == '-') return num1-num2;
    else return num1*num2;
}
int main(){

    fill_n(&max_dp[0][0], 19*19, INT_MIN);
    fill_n(&min_dp[0][0], 19*19, INT_MAX);

    cin>>n;
    for(int i=0;i<n/2; i++){
        cin>>numArr[i];
        cin>>opArr[i];
        max_dp[i][i] = numArr[i];
        min_dp[i][i] = numArr[i];
    }
    cin>>numArr[n/2];
    max_dp[n/2][n/2] = numArr[n/2];
    min_dp[n/2][n/2] = numArr[n/2];

    int dist=1;
    vector<int> result;
    while(dist<=n/2){
        for(int i=0; i<=n/2-dist; i++){
            for(int j=i; j<=i+dist-1; j++){
                result.push_back(calc(opArr[j], max_dp[i][j], max_dp[j+1][i+dist]));
                result.push_back(calc(opArr[j], max_dp[i][j], min_dp[j+1][i+dist]));
                result.push_back(calc(opArr[j], min_dp[i][j], max_dp[j+1][i+dist]));
                result.push_back(calc(opArr[j], min_dp[i][j], min_dp[j+1][i+dist]));

                sort(result.begin(), result.end());
                max_dp[i][i+dist] = max(max_dp[i][i+dist],result[3]);
                min_dp[i][i+dist] = min(min_dp[i][i+dist],result[0]);
                result.clear();
            }
        }

        dist++;
    }

    cout<<max_dp[0][n/2];

    return 0;
}
```

# 그림 교환

### 문제
예술을 사랑하는 사람들이 시장에 모여서 그들의 그림을 서로 거래하려고 한다. 모든 그림의 거래는 다음과 같은 조건을 만족해야 한다.

그림을 팔 때, 그림을 산 가격보다 크거나 같은 가격으로 팔아야 한다.
같은 그림을 두 번 이상 사는 것은 불가능하다.
방금 시장에 새로운 그림이 들어왔다. 1번 아티스트는 그 그림을 외부 상인에게 가격 0을 주고 샀다. 이제 그 그림을 자신의 예술가 친구들에게 팔려고 한다. 위의 조건을 모두 만족하는 거래만 이루어진다고 가정했을 때, 그림을 소유했던 사람의 수의 최댓값을 출력하는 프로그램을 작성하시오. (1번 아티스트와 마지막으로 그 그림을 소유한 사람도 포함한다).

### 입력
첫째 줄에 예술가의 수 N이 주어진다. N은 2보다 크거나 같고, 15보다 작거나 같은 자연수이다.

둘째 줄부터 N개의 줄에는 N개의 수가 주어진다. i번째 줄의 j번째 수는 j번 예술가가 i번 예술가에게 그 그림을 살 때의 가격이다. 모든 가격은 0이 제일 낮은 가격이고, 9가 제일 높은 가격이다.

### 출력
첫째 줄에 그 그림을 소유 했던 사람들 (잠시라도 소유했던 사람도 포함)의 최댓값을 출력한다.

### Solution
* **DP,비트마스킹** 
* 비트마스킹으로 visited 표시하는 방식

```c++
#include <iostream>
using namespace std;
int n;
int map[16][16];
int dp[16][(1<<15)+1][10];
// 16 => 최대 n이 15이므로
//(1<<15)+1 => 최대 n이 15이고, 1번은 항상 visited(시작이니까)
//10 => 그림 가격 범위 0~9
int dfs(int cur, int visited, int prePrice){
    //메모이제이션에 prePrice 추가
    int& ret = dp[cur][visited][prePrice];

    //1<<n => 1000 (n이 3일 경우)
    //(1<<n) - 1 => 0111 => 모두 visited
    if(visited == (1<<n) - 1) return ret=1;

    //메모이제이션 배열에 이미 값이 있을 때
    if(ret!=0) return ret;

    ret = 1;
    for(int next=0; next<n; next++){
        if(visited & (1<<next)){
            //이미 방문한 경우
            continue;
        }
        else if(cur == next){
            //현재와 동일한 경우
            continue;
        }
        else{
            //방문 가능
            //가격이 높은 경우에만 판매한다.
            if(map[cur][next] >= prePrice){
                ret = max(ret, dfs(next,(visited | 1<<next),map[cur][next])+1);
            }
            //ex) (visited | 1<<next)
            //000111111110000 => visited
            //000000000001000 => 1<<next
            //000000000000000 => or 연산 완료
        }
    }

    return ret;
}

int main(){
    string tmp;

    cin>>n;
    for(int i=0; i<n; i++){
        cin>>tmp;
        for(int j=0; j<n; j++){
            map[i][j] = tmp[j] - '0';
        }
    }

    cout<<dfs(0,1,0)<<endl;

    return 0;
}
```

# 평범한 배낭

### 문제
이 문제는 아주 평범한 배낭에 관한 문제이다.

한 달 후면 국가의 부름을 받게 되는 준서는 여행을 가려고 한다. 세상과의 단절을 슬퍼하며 최대한 즐기기 위한 여행이기 때문에, 가지고 다닐 배낭 또한 최대한 가치 있게 싸려고 한다.

준서가 여행에 필요하다고 생각하는 N개의 물건이 있다. 각 물건은 무게 W와 가치 V를 가지는데, 해당 물건을 배낭에 넣어서 가면 준서가 V만큼 즐길 수 있다. 아직 행군을 해본 적이 없는 준서는 최대 K무게까지의 배낭만 들고 다닐 수 있다. 준서가 최대한 즐거운 여행을 하기 위해 배낭에 넣을 수 있는 물건들의 가치의 최댓값을 알려주자.

### 입력
첫 줄에 물품의 수 N(1 ≤ N ≤ 100)과 준서가 버틸 수 있는 무게 K(1 ≤ K ≤ 100,000)가 주어진다. 두 번째 줄부터 N개의 줄에 거쳐 각 물건의 무게 W(1 ≤ W ≤ 100,000)와 해당 물건의 가치 V(0 ≤ V ≤ 1,000)가 주어진다.

입력으로 주어지는 모든 수는 정수이다.

### 출력
한 줄에 배낭에 넣을 수 있는 물건들의 가치합의 최댓값을 출력한다.

### Solution
* **DP**
* Knapsack 문제
* dp[i][j] -> i번째 물건이 무조건 포함
* i번째 아이템을 포함할 때, 무게가 j보다 작으면 점화식 사용
 : dp[i][j] = max(i번째 아이템 가치+dp[i-1][j-i번째 아이템 무게], dp[i-1][j])
* 무게가 j보다 크면 이전에 배낭에 넣어놨던거 그대로 가져오기 

```c++
#include <iostream>
#include <cstring>
using namespace std;
int N,K;
int items[101][2];    //무게, 가치
int dp[101][100001]; //포함할 물건, 배낭 무게
int main(){
    int ans = 0;

    cin>>N>>K;
    for(int i=1; i<=N; i++){
        cin>>items[i][0]>>items[i][1];
    }

    memset(dp, 0, sizeof(dp));
    //dp[i][j] = i번째 물건이 무조건 포함
    //첫 번째 아이템 채우기
    for(int j=1; j<=K; j++){
        if(j>=items[1][0]){
            dp[1][j] = items[1][1];
        }
    }
    //그 외
    for(int i=2; i<=N; i++){
        for(int j=1; j<=K; j++){
            if(items[i][0] <= j){
                //무게가 j보다 작을 때
                dp[i][j] = max(items[i][1]+dp[i-1][j-items[i][0]], dp[i-1][j]);
            }
            else{
                dp[i][j] = dp[i-1][j];
            }
            ans = max(ans, dp[i][j]);
        }
    }

    cout<<ans<<endl;

    return 0;
}
```

# 보드게임

### 문제
KOI 보드 게임은 N장의 카드를 갖고 시작한다. 각각의 카드 앞면에는 1번부터 N번까지 번호가 순서대로 적혀 있고, 뒷면에는 빨간색(R), 녹색(G), 파란색(B) 중 하나의 색깔이 칠해져 있다.

항상 1번 마을로부터 시작하여 길이 연결되어 있는 이웃 마을로 이동해 가는데 한 번 이동할 때마다 갖고 있는 카드를 번호 순서대로 한 장씩 내야 한다. 각 길은 빨간색(R), 녹색(G), 파란색(B) 중 하나의 색깔이 칠해져 있는데 만약 내놓은 카드의 색깔과 길의 색깔이 일치하면 10점의 점수를 얻는다.

예를 들어 N이 5이고 1번부터 5번까지의 카드 색깔이 R, G, R, B, G이라고 하자. 지도가 <그림 1>과 같이 주어졌다고 할 때,

![](https://www.acmicpc.net/upload/images/96FS9xNMp7SWHHO9qMus7H8BlDkLS.gif)

1번 마을에서 시작하여 2번 마을로 가면 길의 색깔과 1번 카드의 색깔이 R로 일치하므로 10점을 받게 된다. 다음 3번 마을로 가면 마찬가지로 길의 색깔과 2번 카드의 색깔이 G로 일치하므로 10점을 추가로 받게 된다. 이어 1번, 2번, 3번 마을로 이동하면 총 30점을 받는다. 하지만 1번 마을에서 시작하여 2번 마을을 거쳐 3번, 4번, 3번, 2번 마을로 이동하면 총 40점을 받게 된다.

갖고 있는 카드의 정보와 지도가 주어질 때 받을 수 있는 최대 점수를 출력하는 프로그램을 작성하시오.

### 입력
첫째 줄에 카드의 수 N이 주어진다. 둘째 줄에 N장의 카드의 색깔이 번호 순서대로 빈칸을 사이에 두고 주어진다. 셋째 줄에는 마을의 수 M과 길의 수 K가 빈칸을 사이에 두고 주어진다. 이어 K개의 줄에 길의 정보가 주어진다. 길의 정보는 양 끝 마을의 번호를 나타내는 서로 다른 두 개의 자연수와 길의 색깔이 빈칸을 사이에 두고 주어진다. 두 마을을 잇는 길은 최대 1개이다. N은 1000이하의 자연수, M은 500이하의 자연수, K는 10000이하의 자연수이다. 카드의 색깔과 길의 색깔은 R, G, B중 하나이다.

### 출력
첫째 줄에 보드 게임에서 받을 수 있는 최대 점수를 출력한다.

### Solution
* **DP**
* dp[i][j] -> j번째 마을에서 i번째 카드를 내야하는 경우에 얻을 수 있는 최대 점수
* dp 거꾸로 채우기 (미래의 선택이 불확실한 경우)
```c++
//원래 시도한 코드 -> 문제점은 아래에
#include <iostream>
#include <cstring>
using namespace std;
int N,M,K;
char cards[1001];
char map[501][501];
int dp[1001][501]; //j번째 마을에서 i번째 카드를 내야하는 경우에 얻을 수 있는 최대 점수
int main(){
    int start,end;
    memset(map, 'X', sizeof(map)); //갈 수 없는 길은 X

    cin>>N;
    for(int i=1; i<=N; i++){
        cin>>cards[i];
    }
    cin>>M>>K;
    for(int i=0; i<K; i++){
        cin>>start>>end;
        cin>>map[start][end];
        map[end][start] = map[start][end];
    }

    memset(dp, 0, sizeof(dp)); //0으로 초기화
    //dp 채우기 (거꾸로 <- 미래의 선택이 불확실한 경우)
    for(int i=1; i<=N; i++){
       for(int j=1; j<=M; j++){
           if(cards[N] == map[i][j]){
               dp[N][i]=10;
           }
       }
    }
    //N-1줄(i줄) 부터는 i+1 이용 -> 미래의 선택
    for(int i=N-1; i>0; i--){
        //i: 현재 카드
        for(int j=1; j<=M; j++){
            //j: 현재 마을
            for(int t=1; t<=M; t++){
                //t: 다음에 이동할 마을
                if(map[j][t] != 'X'){ // ->문제점!! 최악의 경우, 500*500연산을 해야함. (=> K의 최댓값인 10000으로 줄일 수 있음)
                    if(map[j][t]==cards[i]){
                        //카드가 일치할 경우
                        //dp[i+1][t] -> 미래에 얻을 수 있는 점수
                        dp[i][j] = max(dp[i][j], dp[i+1][t]+10);
                    }
                    else{
                        //카드가 불일치할 경우
                        dp[i][j] = max(dp[i][j], dp[i+1][t]);
                    }
                }
            }
        }
    }

    cout<<dp[1][1]<<endl;

    return 0;
}


//////제출해서 맞은 코드//////
#include <iostream>
#include <cstring>
#include <vector>
using namespace std;
int N,M,K;
char cards[1001];
char map[501][501];
int dp[1001][501]; //j번째 마을에서 i번째 카드를 내야하는 경우에 얻을 수 있는 최대 점수
vector<int> v[501];
int main(){
    int start,end;
    memset(map, 'X', sizeof(map)); //갈 수 없는 길은 X

    cin>>N;
    for(int i=1; i<=N; i++){
        cin>>cards[i];
    }
    cin>>M>>K;
    for(int i=0; i<K; i++){
        cin>>start>>end;
        cin>>map[start][end];
        map[end][start] = map[start][end];
        v[start].push_back(end);
        v[end].push_back(start);
    }

    memset(dp, 0, sizeof(dp)); //0으로 초기화
    //dp 채우기 (거꾸로 <- 미래의 선택이 불확실한 경우)
    for(int i=1; i<=M; i++){
       for(auto j : v[i]){
           if(cards[N] == map[i][j]){
               dp[N][i]=10;
           }
       }
    }
    //N-1줄(i줄) 부터는 i+1 이용 -> 미래의 선택
    for(int i=N-1; i>0; i--){
        //i: 현재 카드
        for(int j=1; j<=M; j++){
            //j: 현재 마을
            for(auto t: v[j]){
                //t: 다음에 이동할 마을
                if(map[j][t]==cards[i]){
                    //카드가 일치할 경우
                    //dp[i+1][t] -> 미래에 얻을 수 있는 점수
                    dp[i][j] = max(dp[i][j], dp[i+1][t]+10);
                }
                else{
                    //카드가 불일치할 경우
                    dp[i][j] = max(dp[i][j], dp[i+1][t]);
                }
            }
        }
    }

    cout<<dp[1][1]<<endl;

    return 0;
}
```

# 악수

### 문제
회의가 끝났고, 이제 악수를 하는 시간이다. 모든 사람은 직사각형 탁자 하나의 한 면에 앉아있다.

자리를 벗어나지 않고 악수를 하는 방법의 수는 총 몇 가지일까?

각 사람들은 자신의 왼쪽이나 오른쪽에 있는 사람들과 악수를 할 수 있다. (안 할 수도 있다)

### 입력
첫째 줄에 회의에 참석한 사람의 수 n (1 ≤ n ≤ 10,000,000)이 주어진다.

### 출력
첫째 줄에 악수를 하는 방법의 수를 출력한다. 수가 매우 커질 수 있기 때문에, 마지막 자리만 출력한다.

### Solution
* **DP**
* dp배열이 피보나치 수처럼 나옴
``` c++
#include <iostream>
#include <vector>

using namespace std;

int main() {
	int n;
	vector<int> dp;
	cin >> n;
	dp.push_back(0);
	dp.push_back(1); //n=1일때, 악수할 수 있는 방법의 수
	dp.push_back(2);
	for (int i = 3; i <= n; i++) {
		dp.push_back((dp[i - 1] + dp[i - 2]) % 10);
	}

	cout << dp[n];

	return 0;
}
```

# 게임 개발

### 문제
숌 회사에서 이번에 새로운 전략 시뮬레이션 게임 세준 크래프트를 개발하기로 하였다. 핵심적인 부분은 개발이 끝난 상태고, 종족별 균형과 전체 게임 시간 등을 조절하는 부분만 남아 있었다.

게임 플레이에 들어가는 시간은 상황에 따라 다를 수 있기 때문에, 모든 건물을 짓는데 걸리는 최소의 시간을 이용하여 근사하기로 하였다. 물론, 어떤 건물을 짓기 위해서 다른 건물을 먼저 지어야 할 수도 있기 때문에 문제가 단순하지만은 않을 수도 있다. 예를 들면 스타크래프트에서 벙커를 짓기 위해서는 배럭을 먼저 지어야 하기 때문에, 배럭을 먼저 지은 뒤 벙커를 지어야 한다. 여러 개의 건물을 동시에 지을 수 있다.

편의상 자원은 무한히 많이 가지고 있고, 건물을 짓는 명령을 내리기까지는 시간이 걸리지 않는다고 가정하자.

### 입력
첫째 줄에 건물의 종류 수 N(1 ≤ N ≤ 500)이 주어진다. 다음 N개의 줄에는 각 건물을 짓는데 걸리는 시간과 그 건물을 짓기 위해 먼저 지어져야 하는 건물들의 번호가 주어진다. 건물의 번호는 1부터 N까지로 하고, 각 줄은 -1로 끝난다고 하자. 각 건물을 짓는데 걸리는 시간은 100,000보다 작거나 같은 자연수이다.

### 출력
N개의 각 건물이 완성되기까지 걸리는 최소 시간을 출력한다.

### Solution
* **DP**
* **위상정렬**
``` c++
#include <iostream>
#include <vector>
#include <queue>
#include <cstring>
using namespace std;

int n, dp[501], time[501], prebuild_cnt[501];
vector<int> prebuild[501];
bool visited[501];
queue<int> q;
int main() {

	int tmp, cur = 0, cnt = 0;
	cin >> n;
	for (int i = 1; i <= n; i++) {
		cin >> time[i];
		cin >> tmp;
		while (tmp != -1) {
			prebuild[i].push_back(tmp);
			cin >> tmp;
			prebuild_cnt[i]++;
		}
	}
	memset(visited, false, sizeof(visited));

	//위상정렬
	while (cnt < n) {
		//진입차수 0인 노드 삽입
		for (int i = 1; i <= n; i++) {
			if (prebuild_cnt[i] == 0 && visited[i] == false) {
				q.push(i);
				visited[i] = true;
				cnt++;
				dp[i] = time[i];
				for (int j = 0; j < prebuild[i].size(); j++) {
					dp[i] = max(dp[i], dp[prebuild[i][j]] + time[i]);
				}
			}
		}

		cur = q.front();
		q.pop();
		for (int i = 1; i <= n; i++) {
			for (int j = 0; j < prebuild[i].size(); j++) {
				if (prebuild[i][j] == cur) {
					prebuild_cnt[i]--;
				}
			}
		}
	}

	for (int i = 1; i <= n; i++) {
		cout << dp[i] << endl;
	}


	return 0;
}
```

# Dance Dance Revolution

[백준2342](https://www.acmicpc.net/problem/2342)

### Solution
```
1. 처음 시도한 방식
Dp[i]: 각 단계까지 사용되는 최소의 힘 => Greedy
2. DFS + DP
=> 메모이제이션
 * 왼발, 오른발 각각 움직일 때 확인
```

```c++
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;
vector<int> steps;
int dp[5][5][100001]; //dp[i][j][idx]: i왼발위치, j오른발위치, idx:단계
int calc(int cur, int next){
    if(cur==next) return 1;
    else if(cur==0) return 2;
    else if(abs(cur-next)==2) return 4;
    else return 3;
}
int dfs(int left, int right, int idx){
    if(idx==steps.size()) return 0;
    int next = steps[idx];
    if(dp[left][right][idx]==-1){
        dp[left][right][idx] = min(dfs(next,right,idx+1)+calc(left,next),
                                   dfs(left,next,idx+1)+calc(right,next));
    }

    return dp[left][right][idx];
}
int main(){
    char n;
    while(1){
        cin.get(n);
        if(n == '\n') break;
        else if(n!=' ') {
            steps.push_back(n - '0');
        }
    }
    steps.pop_back();

    memset(dp, -1, sizeof(dp));

    cout<<dfs(0,0,0)<<endl;

    return 0;
}
```

# 기업투자

[백준2662](https://www.acmicpc.net/problem/2662)

```c++
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;
int n,m;
vector<int> investment[301];    //투자 액수 표
int amount[301][21]; //각 기업들에 투자하는 값
int dp[301][21]; //기업의 수가  m개 이고, 투자금액이 n원 일때의 최댓값
void tracert(int cur, int company){
    if(company==0) return;

    tracert(cur-amount[cur][company], company-1);
    cout<<amount[cur][company]<<' ';
}
int DFS(int cur, int company){
    //cur: 현재 투자가능한 투자자금, company: 기업의 수
    if(company == 0) return 0;

    if(dp[cur][company] != -1) return dp[cur][company];
    for(int i=0; i<=cur; ++i){
        int value = DFS(i,company-1) + investment[cur-i][company-1];
        if(dp[cur][company] < value){
            dp[cur][company] = value;
            amount[cur][company] = cur - i;
        }
    }

    return dp[cur][company];
}
int main(){
    int tmp;

    cin>>n>>m;
    for(int j=0; j<m; j++){
        investment[0].push_back(0);
    }
    for(int i=1; i<=n; i++){
        cin>>tmp;
        for(int j=1; j<=m; j++){
            cin>>tmp;
            investment[i].push_back(tmp);
        }
    }

    memset(amount, 0, sizeof(amount));
    memset(dp, -1, sizeof(dp));

    cout<<DFS(n,m)<<endl;
    tracert(n,m);

    return 0;
}
```

# 멀티탭 스케줄링

### 문제
기숙사에서 살고 있는 준규는 한 개의 멀티탭을 이용하고 있다. 준규는 키보드, 헤어드라이기, 핸드폰 충전기, 디지털 카메라 충전기 등 여러 개의 전기용품을 사용하면서 어쩔 수 없이 각종 전기용품의 플러그를 뺐다 꽂았다 하는 불편함을 겪고 있다. 그래서 준규는 자신의 생활 패턴을 분석하여, 자기가 사용하고 있는 전기용품의 사용순서를 알아내었고, 이를 기반으로 플러그를 빼는 횟수를 최소화하는 방법을 고안하여 보다 쾌적한 생활환경을 만들려고 한다.

예를 들어 3 구(구멍이 세 개 달린) 멀티탭을 쓸 때, 전기용품의 사용 순서가 아래와 같이 주어진다면, 

1.키보드
2.헤어드라이기
3.핸드폰 충전기
4.디지털 카메라 충전기
5.키보드
6.헤어드라이기
키보드, 헤어드라이기, 핸드폰 충전기의 플러그를 순서대로 멀티탭에 꽂은 다음 디지털 카메라 충전기 플러그를 꽂기 전에 핸드폰충전기 플러그를 빼는 것이 최적일 것이므로 플러그는 한 번만 빼면 된다.

### 입력
첫 줄에는 멀티탭 구멍의 개수 N (1 ≤ N ≤ 100)과 전기 용품의 총 사용횟수 K (1 ≤ K ≤ 100)가 정수로 주어진다. 두 번째 줄에는 전기용품의 이름이 K 이하의 자연수로 사용 순서대로 주어진다. 각 줄의 모든 정수 사이는 공백문자로 구분되어 있다. 

### 출력
하나씩 플러그를 빼는 최소의 횟수를 출력하시오. 

### Solution
* **DP**문제
* 현재 꽂혀있는 것들이 이후에도 사용될 경우, 가장 나중에 사용될 전기용품 플러그를 뽑는 방법
* => Greedy 방식인듯하다.

```c++
#include <iostream>
#include <vector>
#include <cstring>
#include <algorithm>
using namespace std;
int n,k,ans=0;
vector<int> appliances; //각 전기용품 사용 순서
vector<int> plugs; //현재 플러그 상태
int main(){
    //플러그를 뺴는 횟수 최소화
    int tmp, start=0, outplug=-1, outindex=-1, flag=0;
    vector<int>::iterator it;

    cin>>n>>k;
    for(int i=0; i<k; i++){
        cin>>tmp;
        appliances.push_back(tmp);
    }
    //플러그에 처음 꽂기
    for(int i=start; i<k; i++){
        it = find(plugs.begin(), plugs.end(), appliances[i]);
        if(it == plugs.end() && plugs.size()<n){
            plugs.push_back(appliances[i]); //플러그에 꽂기
        }
        if(plugs.size() == n){
            start = i+1;
            break;
        }
    }

    //start 지점 부터 플러그 꽂기 시작
    for(int i=start; i<k; i++){
        it = find(plugs.begin(), plugs.end(), appliances[i]);
        if(it==plugs.end()){
            //빼고 꽂아야 함
            ans++;
            //무엇을 뽑을 것인가?
            //뒤에도 쓰이는게 여러 개라면, 더 뒤에 쓰이는걸 뽑아야 함
            outindex = -1;
            outplug = -1;
            for(int j=0; j<plugs.size(); j++){
                flag=0;
                for(int p=i; p<k; p++){
                    if(plugs[j] == appliances[p]){
                        if(outindex < p){
                            //j번째 플러그를 뽑아야 함.
                            outindex = p;
                            outplug = j;
                        }
                        flag=1;
                        break;
                    }
                }

                //j번째에 꽂혀있는 기구가 뒤에 나오지 않으므로 뽑음
                if(flag==0){
                    outplug = j;
                    break;
                }
            }
            //out 위치를 빼고 꽂기
            plugs.erase(plugs.begin()+outplug);
            plugs.push_back(appliances[i]);
        }
    }

    cout<<ans;

    return 0;
}
```
# 이항 계수 2

### 문제
자연수 N과 정수 K가 주어졌을 때 이항 계수 (N K)를 10,007로 나눈 나머지를 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 N과 K가 주어진다. (1 ≤ N ≤ 1,000, 0 ≤ K ≤ N)

### 출력
(N K)를 10,007로 나눈 나머지를 출력한다.

### Solution
* **DP**
* nCr = n-1Cr-1 + n-1Cr

```c++
#include <iostream>
#include <cstring>

using namespace std;

int main(){
    int n,k;
    int dp[1001][1001];
    memset(dp, 0, sizeof(dp));

    cin>>n>>k;
    for(int i=0; i<=n; i++){
        dp[i][0] = 1;
    }
    for(int i=1; i<=n; i++){
        for(int j=1; j<=k; j++){
            if(j==i){
                dp[i][j] = 1;
                break;
            }
            else if(j==1) dp[i][j] = i%10007;
            else {
                dp[i][j] = (dp[i-1][j-1] + dp[i-1][j])%10007;
            }
        }
    }

    cout<<dp[n][k];

    return 0;
}
```

# 파이프 옮기기 1

[백준17070](https://www.acmicpc.net/problem/17070)

### Solution
* **DP**
* DP 백터 배열에 해당 칸에 올 수 있는 파이프 종류,방법 저장 

```c++
#include <iostream>
#include <vector>
#include <cstring>

using namespace std;

int main(){
    int N;
    int map[17][17]; //현재 파이프 (1,1)(1,2) -> 가로
    vector<pair<int,int>> dp[17][17];
    //방향 => 0: 가로, 1: 오른쪽 아래 대각선, 2: 세로
    cin>>N;
    for(int i=1; i<=N; i++){
        for(int j=1; j<=N; j++){
            cin>>map[i][j]; // 0:빈칸, 1:벽
        }
    }

    dp[1][1].push_back({0,1});
    dp[1][2].push_back({0,1});

    int dir=0;
    for(int i=1; i<=N; i++){
        for(int j=3; j<=N; j++){
            if(map[i][j]) continue;
            for(int k=0; k<dp[i][j-1].size(); k++){ //가로
                dir = dp[i][j-1][k].first;
                if(dir==0 || dir==1){
                    dp[i][j].push_back({0,dp[i][j-1][k].second});
                }
            }
            for(int k=0; k<dp[i-1][j-1].size(); k++){ //대각선
                if(map[i-1][j] || map[i][j-1]) continue; //여기가 벽이면 대각선 파이프 못 놓음
                dp[i][j].push_back({1,dp[i-1][j-1][k].second});
            }
            for(int k=0; k<dp[i-1][j].size(); k++){ //세로
                dir = dp[i-1][j][k].first;
                if(dir==2 || dir==1){
                    dp[i][j].push_back({2,dp[i-1][j][k].second});
                }
            }
        }
    }

    cout<<dp[N][N].size();
    
    return 0;
}
```

# 카드 구매하기

[백준 11052](https://www.acmicpc.net/problem/11052)

### Solution
* **DP**

```c++
#include <iostream>
#include <vector>
#include <cstring>

using namespace std;

int main(){
    int N;
    int cards[1001];
    int dp[1001]; //dp[i]: 카드 i개를 살 때 금액의 최댓값

    cin>>N;
    for(int i=1; i<=N; i++){
        cin>>cards[i];
        dp[i] = cards[i];
    }

    for(int i=2; i<=N; i++){
        for(int j=i; j>=i/2; j--){
            dp[i] = max(dp[i], dp[j]+dp[i-j]);
        }
    }

    cout<<dp[N];

    return 0;
}
```

# 줄어들지 않아

### 문제
어떤 숫자가 줄어들지 않는다는 것은 그 숫자의 각 자리 수보다 그 왼쪽 자리 수가 작거나 같을 때 이다.

예를 들어, 1234는 줄어들지 않는다. 

줄어들지 않는 4자리 수를 예를 들어 보면 0011, 1111, 1112, 1122, 2223이 있다. 줄어들지 않는 4자리수는 총 715개가 있다.

이 문제에서는 숫자의 앞에 0(leading zero)이 있어도 된다. 0000, 0001, 0002는 올바른 줄어들지 않는 4자리수이다.

n이 주어졌을 때, 줄어들지 않는 n자리 수의 개수를 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 테스트 케이스의 개수 T(1 <= T <= 1,000)이 주어진다. 각 테스트 케이스는 숫자 하나 n으로 이루어져 있다. (1 <= n <= 64)

### 출력
각 테스트 케이스에 대해 한 줄에 하나씩 줄어들지 않는 n자리 수의 개수를 출력한다.

### Solution
* **DP**
* dp[i][j] : j로 시작하는 i자리수
* dp[i][j] = dp[i-1][j] + ... + dp[i-1][9]


|n\시작하는 수| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 2 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
| 3 | 55 | 45 | 36 | 28 | 21 | 15 | 10 | 6 | 3 | 1 |


```c++
#include <iostream>
#include <cstring>
using namespace std;
int main(){

    int T,n,cur=2;
    long long dp[65][10];
    long long ans;
    memset(dp, 0, sizeof(dp));

    cin>>T;
    for(int i=0; i<10; i++){
        dp[1][i] = 1;
        dp[2][i] = 10-i;
    }

    for(int i=0; i<T; i++){
        cin>>n;
        cur=2;
        if(!dp[n][0]){
            while(cur!=n){
                cur++;
                if(dp[cur][0]) continue;

                for(int j=0; j<=9; j++){
                    for(int k=j; k<=9; k++){
                        dp[cur][j] += dp[cur-1][k];
                    }
                }
            }
        }

        ans=0;
        for(int j=0; j<=9; j++){
            ans += dp[n][j];
        }
        cout<<ans<<endl;
    }

    return 0;
}
```

# 알약

### 문제
70세 박종수 할아버지는 매일 매일 약 반알을 먹는다. 손녀 선영이는 종수 할아버지에게 약이 N개 담긴 병을 선물로 주었다.

첫째 날에 종수는 병에서 약 하나를 꺼낸다. 그 다음, 그 약을 반으로 쪼개서 한 조각은 먹고, 다른 조각은 다시 병에 넣는다.

다음 날부터 종수는 병에서 약을 하나 꺼낸다. (약은 한 조각 전체 일 수도 있고, 쪼갠 반 조각 일 수도 있다) 반 조각이라면 그 약을 먹고, 아니라면 반을 쪼개서 한 조각을 먹고, 다른 조각은 다시 병에 넣는다.

종수는 손녀에게 한 조각을 꺼낸 날에는 W를, 반 조각을 꺼낸 날에는 H 보낸다. 손녀는 할아버지에게 받은 문자를 종이에 기록해 놓는다. 총 2N일이 지나면 길이가 2N인 문자열이 만들어지게 된다. 이때, 가능한 서로 다른 문자열의 개수는 총 몇 개일까?

### 입력
입력은 최대 1000개의 테스트 케이스로 이루어져 있다. 각 테스트 케이스는 한 줄이며, 병에 들어있는 약의 개수 N ≤ 30 가 주어진다.

입력의 마지막 줄에는 0이 하나 주어진다.

### 출력
각 테스트 케이스에 대해서 가능한 문자열의 개수를 출력한다.


### Solution
* **DP**
* 1차 접근법
```
1. N-1 문자열 S에서 WH+S , S+WH , W+S+H 이렇게 되지 않을까
2. 그런데, WHWHWH 같은 문자는 S+WH == WH+S  
```

* 2차 접근법
```
"카탈란 수"라는 수열이였음
C1 = C0 + C0
C2 = C0C1 + C1C0
C3 = C0C2 + C1+C1 + C2C0
... 

이용해서 풀었다!
```

```c++
#include <iostream>
#include <cstring>

using namespace std;

int main(){
    int N,i=2;
    long long dp[31];
    memset(dp, 0, sizeof(dp));

    cin >> N;
    //N이 하나 증가할 때마다 'W','H'가 순서 유지하며 추가됨.
    //1->2->5->14->?->132
    dp[0]=0, dp[1]=1, dp[2]=2;

    while(N!=0){
        if(dp[N]>0){
            cout<<dp[N]<<endl;
        }
        else{
            i=2;
            while(N!=i){
                i++;
                if(dp[i]) continue;
                dp[i] = (dp[i-1]-1)*3+2;
            }
            cout<<dp[N]<<endl;
        }

        cin>>N;
    }

    return 0;
}
```

# RGB거리-2

### 문제
RGB거리에는 집이 N개 있다. 거리는 선분으로 나타낼 수 있고, 1번 집부터 N번 집이 순서대로 있다.

집은 빨강, 초록, 파랑 중 하나의 색으로 칠해야 한다. 각각의 집을 빨강, 초록, 파랑으로 칠하는 비용이 주어졌을 때, 아래 규칙을 만족하면서 모든 집을 칠하는 비용의 최솟값을 구해보자.

* 1번 집의 색은 2번, N번 집의 색과 같지 않아야 한다.
* N번 집의 색은 N-1번, 1번 집의 색과 같지 않아야 한다.
* i(2 ≤ i ≤ N-1)번 집의 색은 i-1, i+1번 집의 색과 같지 않아야 한다.

# 입력
첫째 줄에 집의 수 N(2 ≤ N ≤ 1,000)이 주어진다. 둘째 줄부터 N개의 줄에는 각 집을 빨강, 초록, 파랑으로 칠하는 비용이 1번 집부터 한 줄에 하나씩 주어진다. 집을 칠하는 비용은 1,000보다 작거나 같은 자연수이다.

# 출력
첫째 줄에 모든 집을 칠하는 비용의 최솟값을 출력한다.

### Solution
* **DP**

```c++
#include <iostream>
using namespace std;
int main(){

    int N, ans=987654321;
    int arr[1001][4];
    int dp[1001][4]; //[집 번호][색]

    cin>>N;
    for(int i=1; i<=N; i++){
        for(int j=1; j<=3; j++){
            cin>>arr[i][j];
        }
    }

    for(int i=1; i<=3; i++){
        for(int j=1; j<=3; j++){
            dp[1][j] = 987654321;
        }
        dp[1][i] = arr[1][i];

        for(int k=2; k<=N; k++){
            dp[k][1] = arr[k][1] + min(dp[k-1][3], dp[k-1][2]);
            dp[k][2] = arr[k][2] + min(dp[k-1][1], dp[k-1][3]);
            dp[k][3] = arr[k][3] + min(dp[k-1][2], dp[k-1][1]);
        }

        for(int k=1; k<=3; k++){
            if(i != k) ans = min(ans, dp[N][k]);
        }
    }

    cout<<ans;

    return 0;
}
```

# 스티커

### 문제
상근이의 여동생 상냥이는 문방구에서 스티커 2n개를 구매했다. 스티커는 그림 (a)와 같이 2행 n열로 배치되어 있다. 상냥이는 스티커를 이용해 책상을 꾸미려고 한다.

상냥이가 구매한 스티커의 품질은 매우 좋지 않다. 스티커 한 장을 떼면, 그 스티커와 변을 공유하는 스티커는 모두 찢어져서 사용할 수 없게 된다. 즉, 뗀 스티커의 왼쪽, 오른쪽, 위, 아래에 있는 스티커는 사용할 수 없게 된다.

![](https://www.acmicpc.net/upload/images/sticker.png)

모든 스티커를 붙일 수 없게된 상냥이는 각 스티커에 점수를 매기고, 점수의 합이 최대가 되게 스티커를 떼어내려고 한다. 먼저, 그림 (b)와 같이 각 스티커에 점수를 매겼다. 상냥이가 뗄 수 있는 스티커의 점수의 최댓값을 구하는 프로그램을 작성하시오. 즉, 2n개의 스티커 중에서 점수의 합이 최대가 되면서 서로 변을 공유 하지 않는 스티커 집합을 구해야 한다.

위의 그림의 경우에 점수가 50, 50, 100, 60인 스티커를 고르면, 점수는 260이 되고 이 것이 최대 점수이다. 가장 높은 점수를 가지는 두 스티커 (100과 70)은 변을 공유하기 때문에, 동시에 뗄 수 없다.

### 입력
첫째 줄에 테스트 케이스의 개수 T가 주어진다. 각 테스트 케이스의 첫째 줄에는 n (1 ≤ n ≤ 100,000)이 주어진다. 다음 두 줄에는 n개의 정수가 주어지며, 각 정수는 그 위치에 해당하는 스티커의 점수이다. 연속하는 두 정수 사이에는 빈 칸이 하나 있다. 점수는 0보다 크거나 같고, 100보다 작거나 같은 정수이다. 

### 출력
각 테스트 케이스 마다, 2n개의 스티커 중에서 두 변을 공유하지 않는 스티커 점수의 최댓값을 출력한다.

### Solution
* **DP**
* dp배열에서 현재 스티커 포함할 때, 아닐 때 나눠서 계산

```c++
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;
int main(){

    int t, n, ans=0;
    int arr[4][100000];
    int dp[4][100000][2]; // 0: 포함X, 1: 포함O

    cin>>t;
    for(int tc=0; tc<t; tc++){
        cin>>n;
        memset(arr, 0, sizeof(arr));
        memset(dp, 0, sizeof(dp));
        ans=0;

        for(int i=1; i<=2; i++){
            for(int j=1; j<=n; j++){
                cin>>arr[i][j];
            }
        }

        //DP
        for(int j=1; j<=n; j++){
            for(int i=1; i<=2; i++){
                if(i==1){
                    dp[i][j][1] = max(dp[i][j][1], dp[i][j-1][0]+arr[i][j]);
                    dp[i][j][1] = max(dp[i][j][1], dp[i+1][j-1][1]+arr[i][j]);

                    dp[i][j][0] = max(dp[i][j][0], dp[i][j-1][1]);
                    dp[i][j][0] = max(dp[i][j][0], dp[i][j-1][0]);
                    dp[i][j][0] = max(dp[i][j][0], dp[i+1][j-1][1]);
                    dp[i][j][0] = max(dp[i][j][0], dp[i+1][j-1][0]);
                }
                else{
                    dp[i][j][1] = max(dp[i][j][1], dp[i-1][j-1][0]+arr[i][j]);
                    dp[i][j][1] = max(dp[i][j][1], dp[i][j-1][0]+arr[i][j]);

                    dp[i][j][0] = max(dp[i][j][0], dp[i][j-1][1]);
                    dp[i][j][0] = max(dp[i][j][0], dp[i][j-1][0]);
                    dp[i][j][0] = max(dp[i][j][0], dp[i-1][j][1]);
                    dp[i][j][0] = max(dp[i][j][0], dp[i-1][j][0]);
                }
            }
        }

        ans = max(dp[2][n][0], dp[2][n][1]);
        cout<<ans<<endl;

    }

    return 0;
 }
```

# 암호코드

### 문제
상근이와 선영이가 다른 사람들이 남매간의 대화를 듣는 것을 방지하기 위해서 대화를 서로 암호화 하기로 했다. 그래서 다음과 같은 대화를 했다.

* 상근: 그냥 간단히 암호화 하자. A를 1이라고 하고, B는 2로, 그리고 Z는 26으로 하는거야.
* 선영: 그럼 안돼. 만약, "BEAN"을 암호화하면 25114가 나오는데, 이걸 다시 글자로 바꾸는 방법은 여러 가지가 있어.
* 상근: 그렇네. 25114를 다시 영어로 바꾸면, "BEAAD", "YAAD", "YAN", "YKD", "BEKD", "BEAN" 총 6가지가 나오는데, BEAN이 맞는 단어라는건 쉽게 알수 있잖아?
* 선영: 예가 적절하지 않았네 ㅠㅠ 만약 내가 500자리 글자를 암호화 했다고 해봐. 그 때는 나올 수 있는 해석이 정말 많은데, 그걸 언제 다해봐?
* 상근: 얼마나 많은데?
* 선영: 구해보자!

어떤 암호가 주어졌을 때, 그 암호의 해석이 몇 가지가 나올 수 있는지 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 5000자리 이하의 암호가 주어진다. 암호는 숫자로 이루어져 있다.

### 출력
나올 수 있는 해석의 가짓수를 구하시오. 정답이 매우 클 수 있으므로, 1000000으로 나눈 나머지를 출력한다.

암호가 잘못되어 암호를 해석할 수 없는 경우에는 0을 출력한다.

### Solution
* **DP**
```
* 처음엔 모든 가지 수를 vector에 저장하고, size를 출력하려고 하다보니 메모리 초과가 났다!
(벡터에 1000000만큼 저장이 안 되기 때문)
* DP 배열에 가짓수를 저장하는 방식을 선택
* 바로 끝 자리가 1자리 숫자면, 1자리와 2자리 케이스 생성 가능
* 바로 끝 자리가 2자리 숫자면, 1자리 케이스로만 생성 가능
ex) 2 5 1 1 4
2 -> 2,5 or 25
2,5 -> 2,5,1 or 2, 51 (51은 범위 벗어나서 탈락)
25 -> 25, 1

dp[n][0] : 1자리
dp[n][1] : 2자리

```

```c++
//2011
#include <iostream>
#include <cstring>

using namespace std;
int mod = 1000000;

int main(){
    //A = 65, Z = 90
    int size;
    string input;
    int dp[5001][2]; //가지 수 저장 -> 0: 1자리, 1: 2자리
    memset(dp, 0, sizeof(dp));

    cin>>input;
    size = input.size();

    if(input[0]-'0' == 0){
        cout<<0;
        return 0;
    }

    dp[0][0] = 1;
    for(int i=1; i<size; i++){
        //바로 앞이 1자리 숫자: input[i-1] -> 1자리 or 2자리
        //바로 앞이 2자리 숫자 -> 1자리

        if(input[i]-'0' !=0){
            // 1 -> 1
            dp[i][0] += (dp[i-1][0])%mod;
            // 2 -> 1
            dp[i][0] += (dp[i-1][1])%mod;
        }
        // 1 -> 2
        int next = (input[i-1]-'0')*10+(input[i]-'0');
        if(next>=1 && next<=26) dp[i][1] += (dp[i-1][0])%mod;

    }

    cout<< (dp[size-1][0]+dp[size-1][1])%mod<<endl;

    return 0;
}

```

# 벼락치기

### 문제
ChAOS(Chung-ang Algorithm Organization and Study) 회장이 되어 일이 많아진 준석이는 시험기간에도 일 때문에 공부를 하지 못하다가 시험 전 날이 되어버리고 말았다. 다행히도 친절하신 교수님께서 아래와 같은 힌트를 시험 전에 공지해 주셨다. 내용은 아래와 같다.

여러 단원을 융합한 문제는 출제하지 않는다.
한 단원에 한 문제를 출제한다. 단, 그 단원에 모든 내용을 알고 있어야 풀 수 있는 문제를 낼 것이다.
이런 두가지 힌트와 함께 각 단원 별 배점을 적어 놓으셨다. 어떤 단원의 문제를 맞추기 위해서는 그 단원의 예상 공부 시간만큼, 혹은 그보다 더 많이 공부하면 맞출 수 있다고 가정하자. 이때, ChAOS 회장 일로 인해 힘든 준석이를 위하여 남은 시간 동안 공부해서 얻을 수 있는 최대 점수를 구하는 프로그램을 만들어 주도록 하자.

### 입력
첫째 줄에는 이번 시험의 단원 개수 N(1 ≤ N ≤ 100)과 시험까지 공부 할 수 있는 총 시간 T(1 ≤ T ≤ 10000)가 공백을 사이에 두고 주어진다.

둘째 줄부터 N 줄에 걸쳐서 각 단원 별 예상 공부 시간 K(1 ≤ K ≤ 1000)와 그 단원 문제의 배점 S(1 ≤ S ≤ 1000)가 공백을 사이에 두고 주어진다.

### 출력
첫째 줄에 준석이가 얻을 수 있는 최대 점수를 출력한다.

### Solution
* **DP(배낭 문제)**
* dp[i][j] = j시간 동안, i번째 과목까지 공부햇을 때, 최대 점수

* Value(여기서는 점수)를 분할하지 못 하기 때문에 DP
* Value를 분할할 수 있다면, Greedy로 풀어야 함.

```c++
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;

int N,T,K,S;
vector<pair<int,int>> classes;
int dp[100][10001]; //dp[i][j]: j시간 동안, i번째 과목까지 공부햇을 때, 최대 점수
int main(){
    memset(dp, 0, sizeof(dp));

    cin>>N>>T;
    classes.push_back({0,0});
    for(int i=0; i<N; i++){
        cin>>K>>S; //공부시간, 배점
        classes.push_back({K,S});
    }

    for(int i=1; i<=N; i++){
        for(int j=0; j<=T; j++){
            if(classes[i].first>j){
                dp[i][j] = dp[i-1][j];
                continue;
            }
            dp[i][j] = max(dp[i-1][j], dp[i-1][j-classes[i].first]+classes[i].second);
        }
    }

    cout<<dp[N][T];

    return 0;
}
```

# 문자판

[백준2186](https://www.acmicpc.net/problem/2186)

### Solution
* **DFS&DP(메모이제이션)**
* DFS와 메모이제이션
* 방문했던 칸을 또 방문할 수 있기 때문에 dp[x][y][idx] -> idx 칸도 필요

* 처음엔 BFS 방식으로 했더니, 방문했던 칸을 또 방문할 수 있다는 점에서 막힘

```c++
#include <iostream>
#include <cstring>
#include <algorithm>
using namespace std;

int N,M,K;
string map[101];
string word;
int dp[101][101][101];
int route[4][2] = {{-1,0},{1,0},{0,1},{0,-1}};

int DFS(int x, int y, int idx){
    int dx,dy;

    if(dp[x][y][idx] != -1) return dp[x][y][idx]; // -1이 아니라는 것은 이미 탐색한 지점으로 그냥 dp값 리턴
    if(idx==word.size()) return 1;

    dp[x][y][idx]=0; // -> 이미 탐색한 지점은 최소 0 값을 갖게 됨
    for(int i=0; i<4; i++){
        for(int j=1; j<=K; j++){
            dx=x+route[i][0]*j, dy=y+route[i][1]*j;
            if(dx<0||dy<0||dx>=N||dy>=M) continue;
            if(map[dx][dy]==word[idx]){
                dp[x][y][idx] += DFS(dx,dy,idx+1);
            }
        }
    }

    return dp[x][y][idx];
}

int main(){
    int ans=0;
    memset(dp,-1,sizeof(dp));

    cin>>N>>M>>K;
    for(int i=0; i<N; i++){
        cin>>map[i];
    }
    cin>>word;

    for(int i=0; i<N; i++){
        for(int j=0; j<M; j++){
            if(map[i][j]==word[0]){
                ans += DFS(i,j,1);
            }
        }
    }

    cout<<ans;

    return 0;
}
```

# 신나는 함수 실행

[백준9184](https://www.acmicpc.net/problem/9184)

### Solution
* **DP**
* 재귀를 이용한 DP 메모이제이션 기초 문제

```c++
#include <iostream>
#include <cstring>

using namespace std;

int a,b,c;
int dp[21][21][21];

int w(int a, int b, int c){
    if(a<=0 || b<=0 || c<=0) return 1;
    if(a>20 || b>20 || c>20) return w(20,20,20);
    if(dp[a][b][c]!=-1) return dp[a][b][c];

    if(a<b && b<c){
        dp[a][b][c] = w(a,b,c-1) + w(a,b-1,c-1) - w(a,b-1,c);
        return dp[a][b][c];
    }
    dp[a][b][c] = w(a-1,b,c) + w(a-1,b-1,c) + w(a-1,b,c-1) - w(a-1,b-1,c-1);

    return dp[a][b][c];
}
int main(){
    memset(dp,-1,sizeof(dp));
    for(int i=0; i<21; i++){
        for(int j=0; j<21; j++){
            dp[0][i][j] = 1;
            dp[i][0][j] = 1;
            dp[i][j][0] = 1;
        }
    }

    while(1){
        cin>>a>>b>>c;
        if(a==-1 && b==-1 && c==-1) break;

        cout<<"w("<<a<<", "<<b<<", "<<c<<") = "<<w(a,b,c)<<endl;
    }
    
    return 0;
}
```

# 카우버거 알바생

[백준17208](https://www.acmicpc.net/problem/17208)

### Solution
* **DP(배낭문제)**

```
dp[i][x][y] = max(dp[i-1][x][y], dp[i-1][x-orders[i][0]][y-orders[i][1]]+1);

-> 여기서 orders[i-1] value를 빼고 있어서 계속 틀렸다.

=> 현재 갖고 있는 value도 포함될 수 있는지 알기 위해서는 orders[i]를 빼주어야 함!!
```

```c++
#include <iostream>
#include <cstring>

using namespace std;

int N,M,K;
int orders[101][2];
int dp[101][301][301];
//dp[a][b][c]: a번째 주문을 처리, b는 최대 치즈버거, c는 최대 감자튀김 => 최대 해결 주문 수

int main(){
    memset(dp,0,sizeof(dp));

    cin>>N>>M>>K;
    for(int i=1; i<=N; i++){
        cin>>orders[i][0]>>orders[i][1]; //치즈버거, 감자튀김
    }

    for(int i=1; i<=N; i++){
        for(int x=0; x<=M; x++){
            for(int y=0; y<=K; y++){
                if(orders[i][0]>x || orders[i][1]>y){
                    dp[i][x][y] = dp[i-1][x][y];
                    continue;
                }
                dp[i][x][y] = max(dp[i-1][x][y], dp[i-1][x-orders[i][0]][y-orders[i][1]]+1);
            }
        }
    }

    cout<<dp[N][M][K];

    return 0;
}
```

# 사탕 가게

[백준4781](https://www.acmicpc.net/problem/4781)

### Solution
* **DP(배낭 문제)**
* 다른 배낭 문제와의 차이점 -> 동일한 아이템을 여러 번 집어넣을 수 있다는 점!

1. 처음 시도한 코드
* dp[i][j]: 최대 j가격, i번째 사탕 종류까지 고려할 때 최대 칼로리
* 시간 초과
```c++
#include <iostream>
#include <vector>
#include <cstring>
using namespace std;
int n; //사탕 종류 수
float m; //돈의 양
vector<pair<int,int>> candies; //<칼로리,가격*100>
int dp[5001][10001]; // dp[i][j]: 최대 j가격, i번째 사탕 종류까지 고려할 때 최대 칼로리
int main(){
    int c;
    float p;

    while(1){
        memset(dp, 0, sizeof(dp));
        candies.clear();
        cin>>n>>m;
        if(n==0 && m==0.00) return 0;

        candies.push_back({0,0});
        for(int i=0; i<n; i++){
            cin>>c>>p;
            candies.push_back({c,p*100}); //칼로리, 가격
        }

        for(int i=1; i<=n; i++){
            for(int j=0; j<=(int)m*100; j++){
                dp[i][j] = max(dp[i][j], dp[i-1][j]);
                if(candies[i].second>j) continue;

                dp[i][j] = max(dp[i][j],
                               dp[i][j-candies[i].second]+candies[i].first);

            }
        }
        cout<<dp[n][(int)m*100]<<endl;
    }

    return 0;
}
```

2. 다음 시도
* 정답
* [float, double](https://www.acmicpc.net/board/view/63498)
* 위의 글과는 다르게 float도 +0.5해서야 정답

```c++
#include <iostream>
#include <cstring>
using namespace std;
int n; //사탕 종류 수
float m; //돈의 양
int candies[5001][2]; //칼로리,가격
int dp[10001]; // dp[i]: 최대 i가격일 때, 최대 칼로리
int main(){
    int c,money;
    float p;

    while(1){
        memset(dp, 0, sizeof(dp));
        memset(candies, 0, sizeof(candies));
        cin>>n>>m;
        if(n==0 && m==0.00) return 0;
        money = (int)(m*100+0.5);

        for(int i=1; i<=n; i++){
            cin>>c>>p;
            candies[i][0] = c; //칼로리
            candies[i][1] = (int)(p*100+0.5); //가격
        }

        for(int j=1; j<=n; j++){ //사탕 종류 차근차근 고려
            for(int i=candies[j][1]; i<=money; i++) {
                if (candies[j][1] > i) continue;
                dp[i] = max(dp[i], dp[i - candies[j][1]] + candies[j][0]);
            }
        }

        cout<<dp[money]<<endl;
    }

    return 0;
}
```

# LCS

[백준9251](https://www.acmicpc.net/problem/9251)

### Solution
* 일치하는 글자를 찾았을 경우, dp[i][j] = dp[i-1][j-1]+1; //바로 이전 글자들까지만 확인했을 때+1
* 그 외, 그냥 최댓값 가져가기 max(dp[i][j-1],dp[i-1][j])

<img src="https://github.com/yjs03057/Algorithm-Study/blob/master/tmp_img/IMG_89D466C24712-1.jpeg" height="500px" width="300px">

```c++
#include <iostream>
#include <cstring>
using namespace std;

int main(){
    string A,B;
    int dp[1001][1001]; //A의 i번째 글자, B의 j번째 글자 비교했을 때 LCS의 길이
    memset(dp,0,sizeof(dp));

    cin>>A>>B;

    for(int i=1; i<=A.size(); i++){
        for(int j=1; j<=B.size(); j++){
            if(A[i-1]==B[j-1]){
                dp[i][j] = dp[i-1][j-1]+1;
            }
            else{
                dp[i][j] = max(dp[i][j-1],dp[i-1][j]);
            }
        }
    }

    cout<<dp[A.size()][B.size()];

    return 0;
}

```

# 가장 긴 증가하는 부분 수열 4

[백준14002](https://www.acmicpc.net/problem/14002)

### Solution
* **DP**
* **LIS**

1. 1차 도전
* 반례 발견
```
11
1 2 999 1000 13 14 15 16 3 4 5
```

```c++
#include <iostream>
#include <vector>
using namespace std;
int main(){
    vector<int> A;
    vector<vector<int>> dp; //부분수열 연결
    int N,tmp;

    cin>>N;
    for(int i=0; i<N; i++){
        cin>>tmp;
        A.push_back(tmp);
    }

    vector<int> v;
    v.push_back(A[0]);
    dp.push_back(v);

    for(int i=1; i<N; i++){
        v.clear();
        v = dp[i-1];
        tmp = v.size();
        for(int j=tmp-1; j>=0; j--){
            if(v[j]>=A[i]) v.pop_back();
            else break;
        }

        v.push_back(A[i]);
        if(tmp < v.size()) dp.push_back(v);
        else if(tmp==v.size()){
            if(A[i]<dp[i-1][tmp-1]) dp.push_back(v);
            else dp.push_back(dp[i-1]);
        }
        else dp.push_back(dp[i-1]); //이전 부분 수열이 더 길다면 가져가기
    }

    cout<<dp[N-1].size()<<endl;
    for(int i=0; i<dp[N-1].size(); i++){
        cout<<dp[N-1][i]<<' ';
    }

    return 0;
}
```

2. 2차 도전

```c++
#include <iostream>
#include <cstring>
#include <stack>
using namespace std;
int main(){
    int A[1000];
    int dp[1000][2]; //dp[i][0]: max_cnt, dp[i][1]: 바로 전 index (역추적 위해)
    int N,ans=0,idx=0;
    stack<int> s;
    memset(dp, 0, sizeof(dp));

    cin>>N;
    for(int i=0; i<N; i++) cin>>A[i];

    dp[0][0]=1, dp[0][1]=-1;
    for(int i=1; i<N; i++){
        dp[i][0]=1;
        dp[i][1]=-1;
        for(int j=i-1; j>=0; j--){
            if(A[j]<A[i] && dp[i][0]<dp[j][0]+1){
                dp[i][0] = dp[j][0]+1;
                dp[i][1] = j;
            }
        }
        if(ans<dp[i][0]){
            ans = dp[i][0];
            idx = i; //가장 긴 길이 부분수열 마지막 인덱스
        }
    }

    if(!ans) ans=1;
    cout<<ans<<endl;
    while(1){ //idx부터 시작하여 역추적
        if(idx==-1) break;
        s.push(A[idx]); //순서대로 stack에 넣어주기
        idx = dp[idx][1];
    }
    while(!s.empty()){
        cout<<s.top()<<' ';
        s.pop();
    }

    return 0;
}
```

# 최단경로

[백준1753](https://www.acmicpc.net/problem/1753)

### Solution
* **다익스트라**
* 우선순위 큐 이용

1. 1차 도전
* queue 사용한 다익스트라
* => 시간초과

```c++
#include <iostream>
#include <vector>
#include <algorithm>
#include <queue>
using namespace std;

int V,E,K;
vector<pair<int,int>> roads[20001]; //roads[시작점]: <가중치, 도착점>
int ans[20001];
queue<pair<int,int>> pq; // <가중치, 도착점>
int main(){
    int u,v,w,new_w;

    cin>>V>>E;
    cin>>K;
    for(int i=1; i<=V; i++) ans[i]=987654321; //초기화

    for(int i=0; i<E; i++){
        cin>>u>>v>>w;
        roads[u].push_back({w,v});
    }

    for(int i=1; i<=V; i++){
        if(i==K){ //시작점과 동일한 도착지
            ans[i]=0;
            continue;
        }
       // cout<<endl<<"i: "<<i<<endl;
        pq.push({0,K}); //시작
        while(!pq.empty()){
            w = pq.front().first;
            u = pq.front().second;
            pq.pop();
            //출력
            //cout<<"w: "<<w<<" u: "<<u<<endl;

            if(u==i){
                ans[i] = min(ans[i],w);
            }

            for(int j=0; j<roads[u].size(); j++){
                new_w = roads[u][j].first;
                v = roads[u][j].second;
                if(w+new_w < ans[v]){
                    ans[v] = w+new_w;
                    pq.push({ans[v], v});
                }
            }
        }
    }

    for(int i=1; i<=V; i++){
        if(ans[i]==987654321){
            cout<<"INF"<<endl;
            continue;
        }
        cout<<ans[i]<<endl;
    }

    return 0;
}
```

2. 2차 도전
* priority_queue는 내림차순으로 정렬되므로 가중치에 -를 곱하여 저장해야 함.
* priority_queue 사용으로 [시간복잡도 O(|E||log|V|)](https://sungjk.github.io/2016/05/13/Dijkstra.html)
* 기본적인 시간초과 해결법
   * ios::sync_with_stdio(false); cin.tie(0);
   * endl -> '\n'
* => 시간초과

```c++
#include <iostream>
#include <vector>
#include <algorithm>
#include <queue>
using namespace std;

int V,E,K;
vector<pair<int,int>> roads[20001]; //roads[시작점]: <가중치, 도착점>
int ans[20001];
priority_queue<pair<int,int>> pq; // <가중치, 도착점>
int main(){
    ios::sync_with_stdio(false); cin.tie(0);

    int u,v,w,new_w;

    cin>>V>>E;
    cin>>K;
    for(int i=1; i<=V; i++) ans[i]=987654321; //초기화

    for(int i=0; i<E; i++){
        cin>>u>>v>>w;
        roads[u].push_back({w,v});
    }

    for(int i=1; i<=V; i++){
        if(i==K){ //시작점과 동일한 도착지
            ans[i]=0;
            continue;
        }
        pq.push({0,K}); //시작
        while(!pq.empty()){
            w = -pq.top().first;
            u = pq.top().second;
            pq.pop();

            if(ans[u]<w) continue;

            for(int j=0; j<roads[u].size(); j++){
                new_w = roads[u][j].first;
                v = roads[u][j].second;
                if(w+new_w < ans[v]){
                    ans[v] = w+new_w;
                    pq.push({-(w+new_w), v});
                }
            }
        }
    }

    for(int i=1; i<=V; i++){
        if(ans[i]==987654321){
            cout<<"INF"<<'\n';
            continue;
        }
        cout<<ans[i]<<'\n';
    }

    return 0;
}
```

3. 3차 도전
* for문으로 도착점마다 pq를 돌 필요 없었음.
* => AC

``` c++
#include <iostream>
#include <vector>
#include <algorithm>
#include <queue>
using namespace std;

int V,E,K;
vector<pair<int,int>> roads[20001]; //roads[시작점]: <가중치, 도착점>
int ans[20001];
priority_queue<pair<int,int>> pq; // <가중치, 도착점>
int main(){
    ios::sync_with_stdio(false); cin.tie(0);

    int u,v,w,new_w;

    cin>>V>>E;
    cin>>K;
    for(int i=1; i<=V; i++) ans[i]=987654321; //초기화

    for(int i=0; i<E; i++){
        cin>>u>>v>>w;
        roads[u].push_back({w,v});
    }

    ans[K]=0; //시작점과 동일한 도착지

    pq.push({0,K}); //시작
    while(!pq.empty()){
        w = -pq.top().first;
        u = pq.top().second;
        pq.pop();

        if(ans[u]<w) continue;

        for(int j=0; j<roads[u].size(); j++){
            new_w = roads[u][j].first;
            v = roads[u][j].second;
            if(w+new_w < ans[v]){
                ans[v] = w+new_w;
                pq.push({-ans[v], v});
            }
        }
    }

    for(int i=1; i<=V; i++){
        if(ans[i]==987654321){
            cout<<"INF"<<'\n';
            continue;
        }
        cout<<ans[i]<<'\n';
    }

    return 0;
}
```

# 주지수

### Solution
* **DP & 누적합**
* 누적합 배열 생성
    *int sum[1025][1025]; // dp[i][j] = [1][1]에서 [i][j]까지 누적 합
* => 시간초과
    * //속도향상
    * ios_base::sync_with_stdio(0);
    * cin.tie(0);
* => 시간초과 해결 (AC)

```c++
#include <iostream>
#include <cstring>
using namespace std;
int N,M,K;
int map[1025][1025];
int sum[1025][1025]; // dp[i][j] = [1][1]에서 [i][j]까지 누적 합
int main(){
    //속도향상
    ios_base::sync_with_stdio(0);
    cin.tie(0);

    int x1,y1,x2,y2;

    memset(map, 0, sizeof(map));
    memset(sum, 0, sizeof(sum));

    cin>>N>>M;
    for(int i=1; i<=N; i++){
        for(int j=1; j<=M; j++){
            cin>>map[i][j];
            sum[i][j] = sum[i-1][j] + sum[i][j-1] - sum[i-1][j-1] + map[i][j];
        }
    }

    cin>>K;
    for(int i=0; i<K; i++){
        cin>>x1>>y1>>x2>>y2;

        //직사각형 범위 내에 살고 있는 사람 수의 합
        cout<<sum[x2][y2]-sum[x1-1][y2]-sum[x2][y1-1]+sum[x1-1][y1-1]<<'\n';
    }

    return 0;
}
```

# 특정한 최단 경로

[백준1504](https://www.acmicpc.net/problem/1504)

### Solution
* **DP & 다익스트라**
* ans1: 1 -> v1 -> v2 -> N
* ans2: 1 -> v2 -> v1 -> N
* => 이 두 경로 중 짧은거 선택 후, 가능한 경로라면 출력, 불가능하다면 -1 출력
* long long 형식, visited[시작점] 초기화 안해줘서 처음엔 틀림!

```c++
#include <iostream>
#include <queue>
using namespace std;

int N,E;
long long visited[801];
vector<pair<long long,int>> v[801]; //<-거리, 도착지>
priority_queue<pair<long long,int>> pq;
int a,b,c,v1,v2;

long long dijkstra(int start, int end){
    for(int i=0; i<=N; i++) visited[i]=987654321; //초기화
    visited[start]=0; //시작점 초기화

    pq.push({0,start});
    while(!pq.empty()){
        a = pq.top().second;
        c = -pq.top().first;
        pq.pop();

        if(c > visited[a]) continue;

        for(int i=0; i<v[a].size(); i++){
            if(c-v[a][i].first < visited[v[a][i].second]){
                pq.push({-(c-v[a][i].first), v[a][i].second});
                visited[v[a][i].second] = c-v[a][i].first;
            }
        }
    }

    return visited[end];
}

int main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0);
    long long ans1[3];
    long long ans2[3];

    cin>>N>>E;
    for(int i=1; i<=E; i++){
        cin>>a>>b>>c;
        v[a].push_back({-c,b});
        v[b].push_back({-c,a});
    }
    cin>>v1>>v2;
    // ans1: 1 -> v1 -> v2 -> N
    // ans2: 1 -> v2 -> v1 -> N
    ans1[0] = dijkstra(1,v1);
    ans2[0] = visited[v2];
    ans1[1] = dijkstra(v1,v2);
    ans2[1] = visited[N];
    ans1[2] = dijkstra(v2,N);
    ans2[2] = visited[v1];

    if(ans1[0]+ans1[1]+ans1[2] < ans2[0]+ans2[1]+ans2[2]){
        if(ans1[0]==987654321 || ans1[1]==987654321 || ans1[2]==987654321){
            cout<< -1;
        }
        else{
            cout<< ans1[0]+ans1[1]+ans1[2];
        }
    } else{
        if(ans2[0]==987654321 || ans2[1]==987654321 || ans2[2]==987654321){
            cout<< -1;
        }
        else{
            cout<< ans2[0]+ans2[1]+ans2[2];
        }
    }

    return 0;
}
```

# 플로이드

[백준 11404](https://www.acmicpc.net/problem/11404)

### Solution
* **플로이드-와샬**
* _거쳐가는 지점_이 for문 가장 밖에 있어야 함.
* => 처음엔 for문 가장 안에 있게 구현했는데, 이러면 여러 경로를 거쳐가는 방법을 못 찾음.

```c++
#include <iostream>
#include <cstring>
using namespace std;
int n,m;
int a,b,c;
long long arr[101][101];
int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    cin>>n>>m;
    //초기화
    for(int i=1; i<=n; i++){
        for(int j=1; j<=n; j++){
            arr[i][j]=987654321;
            if(i==j) arr[i][j]=0;
        }
    }

    for(int i=0; i<m; i++){
        cin>>a>>b>>c;
        if(arr[a][b] > c) arr[a][b] = c;
    }

    for(int k=1; k<=n; k++){ //거쳐가는 지점
        for(int i=1; i<=n; i++){ //시작
            for(int j=1; j<=n; j++){ //도착
                if(arr[i][k]==-1 && arr[k][j]==-1) continue; //갈 수 없음
                if(arr[i][k]==-1){
                    if(arr[k][j] < arr[i][j]){
                        arr[i][j] = arr[k][j];
                        continue;
                    }
                }
                if(arr[k][j]==-1){
                    if(arr[i][k] < arr[i][j]){
                        arr[i][j] = arr[i][k];
                        continue;
                    }
                }
                if(arr[i][k]+arr[k][j] < arr[i][j]){
                    arr[i][j] = arr[i][k]+arr[k][j];
                }
            }
        }
    }

    for(int i=1; i<=n; i++){
        for(int j=1; j<=n; j++){
            if(arr[i][j]==987654321){
                cout<<0<<' ';
                continue;
            }
            cout<<arr[i][j]<<' ';
        }
        cout<<endl;
    }

    return 0;
}
```

# 운동

[백준1956](https://www.acmicpc.net/problem/1956)

### Solution
* **플로이드-와샬**
* 사이클 최소합 -> visited[i][i]의 최소값

```c++
#include <iostream>
#include <vector>
using namespace std;

int V,E;
int visited[401][401]; //visited[i][j]: i에서 j까지 가는데 거리
int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    int a,b,c;
    int ans=987654321;

    //입력
    cin>>V>>E;
    //초기화
    for(int i=1; i<=V; i++){
        for(int j=1; j<=V; j++) visited[i][j]=987654321;
    }
    for(int i=0; i<E; i++){
        cin>>a>>b>>c;
        visited[a][b] = c;
    }

    //최소 사이클 도로 길이의 합
    for(int k=1; k<=V; k++){
        for(int i=1; i<=V; i++){
            for(int j=1; j<=V; j++){
                if(visited[i][j] > visited[i][k]+visited[k][j]){
                    visited[i][j] = visited[i][k]+visited[k][j];
                }
            }
        }
    }

    //출력
    for(int k=1; k<=V; k++){
        ans = min(ans, visited[k][k]);
    }
    if(ans>=987654321) ans = -1;
    cout<<ans;

    return 0;
}
```

# 타임머신

[백준11657](https://www.acmicpc.net/problem/11657)

### Solution
* 그래프 간선에 음수가 있는 문제

1. 1차 도전
* 플로이드-와샬 알고리즘으로 도전
* 찾은 반례는 모두 통과하지만 40%대에서 틀렸습니다.
* 그래프 간선에서 음수 가중치가 있을 경우, 플로이드-와샬은 효율적이지 않다는 것을 알게됨.

```c++
#include <iostream>
#include <cmath>
using namespace std;
int N,M;
int visited[501][501];
int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    int A,B,C;

    cin>>N>>M;

    //초기화
    for(int i=1; i<=N; i++){
        for(int j=1; j<=N; j++) visited[i][j] = 987654321;
    }

    for(int i=0; i<M; i++){
        cin>>A>>B>>C;
        if(visited[A][B]>C) visited[A][B] = C;
        // C=0:순간이동 C<0:타임머신으로 과거
    }

    for(int k=1; k<=N; k++){
        for(int i=1; i<=N; i++){
            for(int j=1; j<=N; j++){
                if(visited[i][k]==987654321 || visited[k][j]==987654321) continue; //갈 수 없음

                if(visited[i][j] > visited[i][k]+visited[k][j]){
                    visited[i][j] = visited[i][k]+visited[k][j];
                }
            }
        }
    }

    //출력
    for(int i=1; i<=N; i++){
        //1번 도시에서 어떤 도시로 가는 과정 중 무한히 과거 => -1
        if(visited[i][i]<0 && abs(visited[1][i]) < abs(visited[i][i])){
            cout<< -1;
            return 0;
        }
    }

    for(int i=2; i<=N; i++){
        //해당 도시로 가는 경로가 없다면 => -1
        if(visited[1][i] == 987654321) visited[1][i] = -1;
        cout<<visited[1][i]<<'\n';
    }

    return 0;
}
```

2. 2차 도전
* **벨만-포드 알고리즘**
* 그래프 간선 가중치에 음수가 존재하므로 벨만-포드 알고리즘을 써야 함.
* visited 배열 int로 할당할 시, 출력 초과

```c++
#include <iostream>
#include <cmath>
#include <vector>
using namespace std;
int N,M;
long long visited[501]; // visited[i]: 1번에서 i번으로 갈 때의 최소시간
vector<pair<int,int>> v[501]; //v[출발지]: <가중치, 목적지>
int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    int A,B,C;
    bool cycle=false;

    cin>>N>>M;

    //초기화
    for(int i=1; i<=N; i++) visited[i] = 987654321;

    for(int i=0; i<M; i++){
        cin>>A>>B>>C;
        v[A].push_back({C,B}); // C=0:순간이동 C<0:타임머신으로 과거
    }

    visited[1] = 0; //출발지
    for(int k=1; k<=N; k++){
        for(int i=1; i<=N; i++){
            for(int j=0; j<v[i].size(); j++){
                if(visited[i]==987654321) continue;
                // 출발지가 방문한 지점이여야만, 갱신 가능
                if(visited[v[i][j].second] > visited[i]+v[i][j].first){
                    visited[v[i][j].second] = visited[i]+v[i][j].first;
                    if(k==N){
                        // n-1번 반복 이후, n번째 반복에서도 거리 값이 갱신된다면 음수 순환 존재
                        cycle = true;
                    }
                }
            }
        }
    }

    //출력
    if(cycle){ //1번 도시에서 어떤 도시로 가는 과정 중 무한히 과거 => -1
        cout<<-1;
        return 0;
    }
    for(int i=2; i<=N; i++){
        //해당 도시로 가는 경로가 없다면 => -1
        if(visited[i] == 987654321) visited[i] = -1;
        cout<<visited[i]<<'\n';
    }

    return 0;
}
```

# 가장 긴 바이토닉 부분 수열

[백준11054](https://www.acmicpc.net/problem/11054)

### Solution
* **DP & LIS**
```
1) 오른쪽,왼쪽 각 방향으로 증가하는 부분 수열 길이 구하기
2) 특정 인덱스에서 양 방향으로 부분 수열의 길이의 합 -1


Ex)    10
       1 5 2 1 4 3 4 5 2 1

   dp  1 1 2 1 3 3 4 5 2 1
   dp2 1 5 2 1 4 3 3 3 2 1
바이토닉 1 5 3 1 6 5 6 7 3 1 
                     => ans: 7
```

```c++
#include <iostream>
#include <cstring>
using namespace std;
int main(){

    int N;
    int S[1000];
    int ans=0;
    int dp[1000]; // 오른쪽으로 증가하는 부분수열
    int dp2[1000]; // 왼쪽으로 증가하는 부분수열

    memset(dp, 0, sizeof(dp));
    memset(dp2, 0, sizeof(dp2));
    cin>>N;
    for(int i=0; i<N; i++){
        cin>>S[i];
    }

    dp[0]=1;
    for(int i=1; i<N; i++){
        dp[i]=1;
        for(int j=i-1; j>=0; j--){
            if(S[j]<S[i] && dp[i]<dp[j]+1){
                dp[i] = dp[j]+1;
            }
        }
    }

    dp2[N-1]=1;
    for(int i=N-2; i>=0; i--){
        dp2[i]=1;
        for(int j=i+1; j<N; j++){
            if(S[j]<S[i] && dp2[i]<dp2[j]+1){
                dp2[i] = dp2[j]+1;
            }
        }
    }

    for(int i=0; i<N; i++){
        ans = max(ans, dp[i]+dp2[i]-1);
    }
    cout<<ans;

    return 0;
}
```

# 미확인 도착지

[백준9370](https://www.acmicpc.net/problem/9370)

### Solution
* **다익스트라**
* 특정 간선을 지나는가? => 가중치 홀수,짝수로 판별 가능

1. 1차 도전
* 최소거리일때, g-h를 지나는지 배열에 저장하면 된다고 생각했음
* => 33%에서 틀렸습니다.

```c++
#include <iostream>
#include <vector>
#include <set>
#include <queue>
#include <cstring>
using namespace std;
int T,n,m,t;
int s,g,h;
int a,b,d;
int x;
vector<int> goals;
set<int> ans;
int visited[2001];
bool gh_visited[2001];
priority_queue<pair<pair<int,int>,bool>> pq; //<<-거리,목적지>,g-h방문여부>
int cur,cost,n_cur,n_cost;
bool gh;
int main(){

    cin>>T;
    while(T>0){

        cin>>n>>m>>t; //교차로, 도로, 목적지 후보 개수
        cin>>s>>g>>h; //g-h 지나감

        //초기화
        vector<pair<int,int>> roads[2001]; //<거리,목적지>
        goals.clear();
        ans.clear();
        for(int i=0; i<=n; i++) visited[i] = 2000000000;
        memset(gh_visited, false, sizeof(gh_visited));

        //도로
        for(int i=0; i<m; i++){
            cin>>a>>b>>d;
            roads[a].push_back({d,b});
            roads[b].push_back({d,a});
        }
        //목적지 후보
        for(int i=0; i<t; i++){
            cin>>x;
            goals.push_back(x);
        }

        //시작점(s)에서 각 목적지 후보로 가는 최단경로 구하기
        pq.push({{0,s},0});
        visited[s]=0;
        while(!pq.empty()){
            cur = pq.top().first.second, cost = -pq.top().first.first;
            gh=pq.top().second;
            pq.pop();

            if(cost==visited[cur] && gh_visited[cur]!=gh){
                gh_visited[cur]=1;
                continue;
            }
            if(cost>visited[cur]) continue;

            for(int i=0; i<roads[cur].size(); i++){
                n_cost=roads[cur][i].first;
                n_cur=roads[cur][i].second;

                if(visited[n_cur] >= cost+n_cost){ //최단거리 갱신
                    visited[n_cur] = cost+n_cost;
                    if((cur==g&&n_cur==h) || (cur==h&&n_cur==g)) gh = 1;
                    gh_visited[n_cur] = gh;
                    pq.push({{-(cost+n_cost),n_cur},gh});
                }
            }
        }

        //최단경로에 g-h 포함되어야 ans에 추가
        for(int i=0; i<goals.size(); i++){
            cur=goals[i];
            if(gh_visited[cur]) ans.insert(cur);
        }
        for(auto p:ans) cout<<p<<' ';
        T--;
    }

    return 0;
}
```

2. 2차 도전
* g-h 도로만 홀수로, 그 외는 짝수로 가중치를 두어 저장
* 결과적으로 구해진 최단거리가 홀수일 경우, g-h를 지나는 것으로 판별 가능

```c++
#include <iostream>
#include <vector>
#include <set>
#include <queue>
using namespace std;
int T,n,m,t;
int s,g,h;
int a,b,d;
int x;
set<int> goals;
int visited[2001];
priority_queue<pair<int,int>> pq; //<-거리,목적지>
int cur,cost,n_cur,n_cost;
int main(){

    cin>>T;
    while(T>0){

        cin>>n>>m>>t; //교차로, 도로, 목적지 후보 개수
        cin>>s>>g>>h; //g-h 지나감

        //초기화
        vector<pair<int,int>> roads[2001]; //<거리,목적지>
        goals.clear();
        for(int i=0; i<=n; i++) visited[i] = 2000000000;

        //도로
        for(int i=0; i<m; i++){
            cin>>a>>b>>d;
            //g-h 도로만 2*d-1 => 가중치 홀수
            if((a==g&&b==h)||(a==h&&b==g)){
                roads[a].push_back({2*d-1,b});
                roads[b].push_back({2*d-1,a});
                continue;
            }
            //그 외 => 가중치 짝수
            roads[a].push_back({d*2,b});
            roads[b].push_back({d*2,a});
        }
        //목적지 후보
        for(int i=0; i<t; i++){
            cin>>x;
            goals.insert(x);
        }

        //시작점(s)에서 각 목적지 후보로 가는 최단경로 구하기
        pq.push({0,s});
        visited[s]=0;
        while(!pq.empty()){
            cur = pq.top().second, cost = -pq.top().first;
            pq.pop();

            if(cost>visited[cur]) continue;

            for(int i=0; i<roads[cur].size(); i++){
                n_cost=roads[cur][i].first;
                n_cur=roads[cur][i].second;

                if(visited[n_cur] > cost+n_cost){ //최단거리 갱신
                    visited[n_cur] = cost+n_cost;
                    pq.push({-(cost+n_cost),n_cur});
                }
            }
        }

        //최단경로에 g-h 포함되어야 ans에 추가
        for(auto gg: goals){
            //홀수면 g-h지난 것
            if(visited[gg]%2!=0) cout<<gg<<' ';
        }

        T--;
    }

    return 0;
}
```

# 태상이의 훈련소 생활

[백준 19951](https://www.acmicpc.net/problem/19951)

### Solution
* **누적합**
* O(N^2)는 시간초과
* => O(N)으로 풀 수 있는 방법을 찾아야 함.

```c++
#include <iostream>
#include <cstring>
using namespace std;
int N,M;
int a,b,k;
int height[100001];
int order[100001][2]; //i부터 시작-> [i][0]=k, i까지->[i][1]=k
int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    memset(height, 0, sizeof(height));
    memset(order, 0, sizeof(order));

    cin>>N>>M;
    for(int i=1; i<=N; i++){
        cin>>height[i];
    }
    for(int i=0; i<M; i++){
        cin>>a>>b>>k;
        order[a][0] += k;
        order[b][1] += k;
    }
    int sum=0; // 구간동안 변경해줄 값 저장
    for(int i=1; i<=N; i++){
        sum += order[i][0];
        height[i] += sum;
        sum -= order[i][1];
    }

    for(int i=1; i<=N; i++) cout<<height[i]<<' ';

    return 0;
}
```

# UNIST는 무엇의 약자일까?

[백준17841](https://www.acmicpc.net/problem/17841)

### Solution

1. 1차 도전
* **DFS** 재귀함수 사용 -> 100001 depth까지 들어갈 수 있으므로 말이 안 되는 방법이였음
* => 시간 초과
```c++
#include <iostream>
#include <cstring>
using namespace std;
int N, ans=0;
string unist="UNIST";
int arr[100001][5][5]; //arr[k][i][j]: k번째 단어로 (UNIST 인덱스 i~j까지) 만들 수 있는 개수
void UNIST(int k, int idx){ //k번째 단어, idx:다음 봐야할 인덱스
    if(idx==5){
        ans = (ans+1)%1000000007;
        return;
    }
    //못 만드는 조합
    if(k>=N){
        return;
    }

    for(int j=idx; j<5; j++){
        if(arr[k][idx][j]){
            UNIST(k+1,j+1);
        }
    }
    UNIST(k+1,idx); //이 단어 스킵

    return;
}
int main(){
    //UNIST 만들기
    string s;
    int idx=0;
    memset(arr, 0, sizeof(arr));

    cin>>N;
    for(int i=0; i<N; i++){
        cin>>s;
        for(int j=0; j<5; j++){ //UNIST
            idx=0;
            for(int k=0; k<s.size(); k++){
                if(s[k]==unist[j+idx]){
                    arr[i][j][j+idx]=1;
                    idx++;
                }
                else break;
            }
        }
    }

    //print
//    for(int k=0; k<N; k++){
//        cout<<k+1<<endl;
//        for(int i=0; i<5; i++){
//            for(int j=0; j<5; j++){
//                cout<<arr[k][i][j]<<' ';
//            }
//            cout<<endl;
//        }
//        cout<<endl;
//    }

    //UNIST 조합 만들기
    for(int i=0; i<N; i++){
        UNIST(i,0);
    }

    cout<<ans%1000000007;

    return 0;
}
```

2. 2차 시도
* **DP**
* 재귀로 짠걸 DP로 바꾸려니 머리 아픔
* dp[i][j]: i번째 단어까지 사용하여 unist[j]까지 만드는 경우의 수
* &&로 표시한걸 *로 바꾸고 AC

```c++
#include <iostream>
#include <cstring>
using namespace std;
int N, ans=0;
string unist="UNIST";
int arr[100001][5][5]; //arr[k][i][j]: k번째 단어로 (UNIST 인덱스 i~j까지) 만들 수 있는 개수
int dp[100001][5]; // dp[i][j]: i번째 단어까지 사용하여 unist[j]까지 만드는 경우의 수
int main(){
    //UNIST 만들기
    string s;
    int idx=0;
    memset(arr, 0, sizeof(arr));
    memset(dp, 0, sizeof(dp));

    cin>>N;
    for(int i=0; i<N; i++){
        cin>>s;
        for(int j=0; j<5; j++){ //UNIST
            idx=0;
            for(int k=0; k<s.size(); k++){
                if(s[k]==unist[j+idx]){
                    arr[i][j][j+idx]=1;
                    idx++;
                }
                else break;
            }
        }
    }

    //UNIST 조합 만들기
    // dp[i][j]: i번째 단어까지 사용하여 unist[j]까지 만드는 경우의 수
    // dp[0][0] = arr[0][0][0] dp[0][1] = arr[0][0][1]

    // dp[1][0] = dp[0][0]+ arr[1][0][0]
    // dp[1][1] = (dp[0][0]&&arr[1][1][1]) + arr[1][0][1]
    // dp[1][2] = (dp[0][0]&&arr[1][1][2]) + (dp[0][1]&&arr[1][2][2]) + arr[1][0][2]
    // dp[1][3] = (dp[0][0]&&arr[1][1][3]) + (dp[0][1]&&arr[1][2][3]) + (dp[0][2]&&arr[1][3][3]) + arr[1][0][3]

    // dp[2][0] = dp[1][0] + arr[2][0][0]
    // dp[2][1] = (dp[1][0]&&arr[2][1][1]) + arr[2][0][1]
    // && 아니고 *

    for(int i=0; i<N; i++) dp[0][i] = arr[0][0][i];
    for(int i=1; i<N; i++){
        dp[i][0] = dp[i-1][0];
        dp[i][0] = (dp[i][0] + arr[i][0][0])%1000000007;
        for(int j=1; j<5; j++){
            dp[i][j] = dp[i-1][j];
            dp[i][j] = (dp[i][j] + arr[i][0][j])%1000000007;
            //split
            for(int k=0; k<j; k++){
                dp[i][j] = (dp[i][j]+(dp[i-1][k]*arr[i][k+1][j]))%1000000007;
                //cout<<"dp["<<i<<"]["<<j<<"] += (dp["<<i-1<<"]["<<k<<"]*arr["<<i<<"]["<<k+1<<"]["<<j<<"]);"<<endl;
            }
        }
    }

    cout<<dp[N-1][4]%1000000007;

    return 0;
}
```

# 도로의 개수

[백준 1577](https://www.acmicpc.net/problem/1577)

### Solution

```c++
#include <iostream>
#include <cstring>
using namespace std;

int N,M,K;
int a,b,c,d;
long long map[101][101];
long long road[101][101][2]; //공사중 도로 저장 [][][0]: 가로방향 공사, [][][1]: 세로방향 공사
void print(){
    for(int i=0; i<=M; i++) {
        for (int j = 0; j <= N; j++) {
            cout<<map[i][j]<<'\t';
        }
        cout<<endl;
    }
}

int main(){
    memset(map,0,sizeof(map));
    memset(road, 0, sizeof(road));

    cin>>N>>M>>K;

    //공사중인 도로
    for(int i=0; i<K; i++){
        cin>>b>>a>>d>>c;
        if(a==c){ //가로 끊김
            road[a][max(b,d)][0] = 1;
        }
        if(b==d){ //세로 끊김
            road[max(a,c)][b][1] = 1;
        }
    }

    //initialize
    map[0][0] = 1;
    for(int i=1; i<=N; i++){
        if(road[0][i][0]==0){
            map[0][i] = 1;
        }
        else{
            break;
        }
    }
    for(int i=1; i<=M; i++){
        if(road[i][0][1]==0){
            map[i][0] = 1;
        }
        else{
            break;
        }
    }

    //calc
    for(int i=1; i<=M; i++){
        for(int j=1; j<=N; j++){
            if(!road[i][j][0]) map[i][j] += map[i][j-1]; //왼
            if(!road[i][j][1]) map[i][j] += map[i-1][j]; //아래
        }
    }
    //print();

    cout<< map[M][N];

    return 0;
}

```

# 합분해

[백준 2225](https://www.acmicpc.net/problem/2225)

### Solution

```c++
#include <iostream>
#include <cstring>
using namespace std;

int N,K;
int dp[201][201]; //dp[i][j]: 숫자 j개로 i를 만들 수 있는 경우의 수
int main(){

    memset(dp,0,sizeof(dp));
    cin>>N>>K;
    for(int i=0; i<N+1; i++){
        dp[i][1] = 1;
    }

    for(int i=1; i<K+1; i++){ //개수
        for(int j=0; j<N+1; j++){ //만들어야 할 숫자
            //cout<<"dp["<<j<<"]["<<i<<"] ";
            for(int q=0; q<=j; q++){
                dp[j][i] = (dp[j][i] + dp[j-q][i-1]) % 1000000000;
            }
            //cout<<dp[j][i]<<endl;
        }
    }

    cout<<dp[N][K];

    return 0;
}
```