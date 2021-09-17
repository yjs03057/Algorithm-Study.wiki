## 목차

* [메모이제이션](#메모이제이션)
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


# 메모이제이션
### 정의
메모이제이션(Memoization) : 컴퓨터 프로그램이 동일한 계산을 반복해야 할 때, 이전에 계산한 값을 메모리에 저장함으로써 동일한 계산의 반복 수행을 제거하여 프로그램 실행 속도를 빠르게 하는 기술 
-> 동적 계획법의 핵심이 되는 기술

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

### 문제
상담원으로 일하고 있는 백준이는 퇴사를 하려고 한다.

오늘부터 N+1일째 되는 날 퇴사를 하기 위해서, 남은 N일 동안 최대한 많은 상담을 하려고 한다.

백준이는 비서에게 최대한 많은 상담을 잡으라고 부탁을 했고, 비서는 하루에 하나씩 서로 다른 사람의 상담을 잡아놓았다.

각각의 상담은 상담을 완료하는데 걸리는 기간 Ti와 상담을 했을 때 받을 수 있는 금액 Pi로 이루어져 있다.

N = 7인 경우에 다음과 같은 상담 일정표를 보자.

 	1일	2일	3일	4일	5일	6일	7일
Ti	3	5	1	1	2	4	2
Pi	10	20	10	20	15	40	200
1일에 잡혀있는 상담은 총 3일이 걸리며, 상담했을 때 받을 수 있는 금액은 10이다. 5일에 잡혀있는 상담은 총 2일이 걸리며, 받을 수 있는 금액은 15이다.

상담을 하는데 필요한 기간은 1일보다 클 수 있기 때문에, 모든 상담을 할 수는 없다. 예를 들어서 1일에 상담을 하게 되면, 2일, 3일에 있는 상담은 할 수 없게 된다. 2일에 있는 상담을 하게 되면, 3, 4, 5, 6일에 잡혀있는 상담은 할 수 없다.

또한, N+1일째에는 회사에 없기 때문에, 6, 7일에 있는 상담을 할 수 없다.

퇴사 전에 할 수 있는 상담의 최대 이익은 1일, 4일, 5일에 있는 상담을 하는 것이며, 이때의 이익은 10+20+15=45이다.

상담을 적절히 했을 때, 백준이가 얻을 수 있는 최대 수익을 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에 N (1 ≤ N ≤ 15)이 주어진다.

둘째 줄부터 N개의 줄에 Ti와 Pi가 공백으로 구분되어서 주어지며, 1일부터 N일까지 순서대로 주어진다. (1 ≤ Ti ≤ 5, 1 ≤ Pi ≤ 1,000)

### 출력
첫째 줄에 백준이가 얻을 수 있는 최대 이익을 출력한다.

### Solution
* **다이나믹 프로그래밍**
* 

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

### 문제
어떤 동물원에 가로로 두칸 세로로 N칸인 아래와 같은 우리가 있다.
![](https://www.acmicpc.net/upload/201004/dnfl.JPG)
이 동물원에는 사자들이 살고 있는데 사자들을 우리에 가둘 때, 가로로도 세로로도 붙어 있게 배치할 수는 없다. 이 동물원 조련사는 사자들의 배치 문제 때문에 골머리를 앓고 있다.

동물원 조련사의 머리가 아프지 않도록 우리가 2*N 배열에 사자를 배치하는 경우의 수가 몇 가지인지를 알아내는 프로그램을 작성해 주도록 하자. 사자를 한 마리도 배치하지 않는 경우도 하나의 경우의 수로 친다고 가정한다.

### 입력
첫째 줄에 우리의 크기 N(1≤N≤100,000)이 주어진다.

### 출력
첫째 줄에 사자를 배치하는 경우의 수를 9901로 나눈 나머지를 출력하여라.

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

### 문제
정육면체 모양의 상자가 일렬로 늘어서 있다. 상자마다 크기가 주어져 있는데, 앞에 있는 상자의 크기가 뒤에 있는 상자의 크기보다 작으면, 앞에 있는 상자를 뒤에 있는 상자 안에 넣을 수가 있다. 예를 들어 앞에서부터 순서대로 크기가 (1, 5, 2, 3, 7)인 5개의 상자가 있다면, 크기 1인 상자를 크기 5인 상자에 넣고, 다시 이 상자를 크기 7인 상자 안에 넣을 수 있다. 하지만 이렇게 상자를 넣을 수 있는 방법은 여러 가지가 있을 수 있다. 앞의 예에서 차례대로 크기가 1, 2, 3, 7인 상자를 선택하면 총 4개의 상자가 한 개의 상자에 들어가게 된다.

상자의 크기가 주어질 때, 한 번에 넣을 수 있는 최대의 상자 개수를 출력하는 프로그램을 작성하시오.

### 입력
파일의 첫 번째 줄은 상자의 개수 n (1 ≤ n ≤ 1000)을 나타낸다. 두 번째 줄에는 각 상자의 크기가 순서대로 주어진다. 상자의 크기는 1,000을 넘지 않는 자연수이다.

### 출력
첫째 줄에 한 줄에 넣을 수 있는 최대의 상자 개수를 출력한다.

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

### 문제
KOI 어린이집에는 N명의 아이들이 있다. 오늘은 소풍을 가는 날이다. 선생님은 1번부터 N번까지 번호가 적혀있는 번호표를 아이들의 가슴에 붙여주었다. 선생님은 아이들을 효과적으로 보호하기 위해 목적지까지 번호순서대로 일렬로 서서 걸어가도록 하였다. 이동 도중에 보니 아이들의 번호순서가 바뀌었다. 그래서 선생님은 다시 번호 순서대로 줄을 세우기 위해서 아이들의 위치를 옮기려고 한다. 그리고 아이들이 혼란스러워하지 않도록 하기 위해 위치를 옮기는 아이들의 수를 최소로 하려고 한다.

예를 들어, 7명의 아이들이 다음과 같은 순서대로 줄을 서 있다고 하자.

3 7 5 2 6 1 4

아이들을 순서대로 줄을 세우기 위해, 먼저 4번 아이를 7번 아이의 뒤로 옮겨보자. 그러면 다음과 같은 순서가 된다.

3 7 4 5 2 6 1

이제, 7번 아이를 맨 뒤로 옮긴다.

3 4 5 2 6 1 7

다음 1번 아이를 맨 앞으로 옮긴다.

1 3 4 5 2 6 7

마지막으로 2번 아이를 1번 아이의 뒤로 옮기면 번호 순서대로 배치된다.

1 2 3 4 5 6 7

위의 방법으로 모두 4명의 아이를 옮겨 번호 순서대로 줄을 세운다. 위의 예에서 3명의 아이만을 옮겨서는 순서대로 배치할 수가 없다. 따라서, 4명을 옮기는 것이 가장 적은 수의 아이를 옮기는 것이다.

N명의 아이들이 임의의 순서로 줄을 서 있을 때, 번호 순서대로 배치하기 위해 옮겨지는 아이의 최소 수를 구하는 프로그램을 작성하시오.

### 입력
첫째 줄에는 아이들의 수 N이 주어진다. 둘째 줄부터는 1부터 N까지의 숫자가 한 줄에 하나씩 주어진다. N은 2 이상 200 이하의 정수이다.

### 출력
첫째 줄에는 번호 순서대로 줄을 세우는데 옮겨지는 아이들의 최소 수를 출력한다.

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

### 문제
소설가인 김대전은 소설을 여러 장(chapter)으로 나누어 쓰는데, 각 장은 각각 다른 파일에 저장하곤 한다. 소설의 모든 장을 쓰고 나서는 각 장이 쓰여진 파일을 합쳐서 최종적으로 소설의 완성본이 들어있는 한 개의 파일을 만든다. 이 과정에서 두 개의 파일을 합쳐서 하나의 임시파일을 만들고, 이 임시파일이나 원래의 파일을 계속 두 개씩 합쳐서 소설의 여러 장들이 연속이 되도록 파일을 합쳐나가고, 최종적으로는 하나의 파일로 합친다. 두 개의 파일을 합칠 때 필요한 비용(시간 등)이 두 파일 크기의 합이라고 가정할 때, 최종적인 한 개의 파일을 완성하는데 필요한 비용의 총 합을 계산하시오.

예를 들어, C1, C2, C3, C4가 연속적인 네 개의 장을 수록하고 있는 파일이고, 파일 크기가 각각 40, 30, 30, 50 이라고 하자. 이 파일들을 합치는 과정에서, 먼저 C2와 C3를 합쳐서 임시파일 X1을 만든다. 이때 비용 60이 필요하다. 그 다음으로 C1과 X1을 합쳐 임시파일 X2를 만들면 비용 100이 필요하다. 최종적으로 X2와 C4를 합쳐 최종파일을 만들면 비용 150이 필요하다. 따라서, 최종의 한 파일을 만드는데 필요한 비용의 합은 60+100+150=310 이다. 다른 방법으로 파일을 합치면 비용을 줄일 수 있다. 먼저 C1과 C2를 합쳐 임시파일 Y1을 만들고, C3와 C4를 합쳐 임시파일 Y2를 만들고, 최종적으로 Y1과 Y2를 합쳐 최종파일을 만들 수 있다. 이때 필요한 총 비용은 70+80+150=300 이다.

소설의 각 장들이 수록되어 있는 파일의 크기가 주어졌을 때, 이 파일들을 하나의 파일로 합칠 때 필요한 최소비용을 계산하는 프로그램을 작성하시오.

### 입력
프로그램은 표준 입력에서 입력 데이터를 받는다. 프로그램의 입력은 T개의 테스트 데이터로 이루어져 있는데, T는 입력의 맨 첫 줄에 주어진다.각 테스트 데이터는 두 개의 행으로 주어지는데, 첫 행에는 소설을 구성하는 장의 수를 나타내는 양의 정수 K (3 ≤ K ≤ 500)가 주어진다. 두 번째 행에는 1장부터 K장까지 수록한 파일의 크기를 나타내는 양의 정수 K개가 주어진다. 파일의 크기는 10,000을 초과하지 않는다.

### 출력
프로그램은 표준 출력에 출력한다. 각 테스트 데이터마다 정확히 한 행에 출력하는데, 모든 장을 합치는데 필요한 최소비용을 출력한다.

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
