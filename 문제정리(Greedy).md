
## 목차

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
* [백준 과제](#과제)


***

# 전구와 스위치

[백준2138](https://www.acmicpc.net/problem/2138)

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

# 저울

[백준2437](https://www.acmicpc.net/problem/2437)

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

[백준1092](https://www.acmicpc.net/problem/1092)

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

[백준16120](https://www.acmicpc.net/problem/16120)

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

[백준11501](https://www.acmicpc.net/problem/11501)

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

[백준2212](https://www.acmicpc.net/problem/2212)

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

# 공항

[백준10775](https://www.acmicpc.net/problem/10775)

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

# 택배

[백준8980](https://www.acmicpc.net/problem/8980)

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

# 과제

[백준13904](https://www.acmicpc.net/problem/13904)

### Solution
* **그리디 알고리즘**
* priority_queue -> 자동정렬
* 처음에 set을 썼는데 , 중복된 점수는 얻지 못하는 문제가 있었음

```c++
#include <iostream>
#include <queue>
#include <algorithm>
using namespace std;

int N,d,w,ans=0, max_day=0;
priority_queue<int> pq[1001];
priority_queue<int> scores; //획득한 점수들
int cur, spare_day=0;

int main(){

    cin>>N;
    for(int i=0; i<N; i++){
        cin>>d>>w; // 마감일, 점수
        max_day = max(max_day,d);
        pq[d].push(w);
    }

    spare_day=0;
    for(int i=1; i<=max_day; i++){
        // i 일차
        spare_day++;
        //
        while(!pq[i].empty()){
            cur = pq[i].top();
            pq[i].pop();
            //cout<<cur<<" push\n";
            scores.push(-cur);
            spare_day--;
        }
        while(scores.size() > i){ //과제 하루에 하나 완료 맞춰주기 위함
            //cout<<scores.top()<<" pop\n";
            scores.pop();
        }
    }

    while (!scores.empty()){
        ans += -scores.top();
        scores.pop();
    }

    cout<<ans;

    return 0;
}
```