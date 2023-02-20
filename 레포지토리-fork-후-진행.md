# 1. fork (최초 한 번만 진행)

### drown-ed/Algorithm_Study를 fork 합니다.

![image](https://user-images.githubusercontent.com/87066883/219983227-686430c3-57a5-4383-b584-cdc9a7200012.png)

 이 과정을 진행하시면 이 레포지토리가 본인 레포지토리로 복사됩니다. 확인하시면 `본인계정이름/Algorithm_Study`가 생성되어있음을 알 수 있습니다. 레포지토리 합류 후 처음 한 번만 진행하시면 되며 아래부터는 업로드할 때마다 반복하면 됩니다.

# 2. 파일 업로드
파일을 본인 레포지토리에 업로드합니다.  
업로드하는 방법은 여러 갈래가 있습니다. 본인이 편하신 방법으로 진행해주세요.  
#### 1. 아래와 같이 '본인' 레포지토리에서 Upolad files를 통해 파일을 업로드한다.  
![image](https://user-images.githubusercontent.com/87066883/219983379-e763ea27-e9e3-488a-b5b4-6f06152b4890.png)
#### 2. Git Desktop 혹은 Git Bash를 통해 업로드한다.

# 3. Pull Request(PR)
 이 과정은 본인 레포지토리의 변경 사항을 메인 레포지토리에 반영하는 과정입니다.
### 1. `drown-ed/Algorithm_Study` 레포지토리에 들어가 Pull Request를 누릅니다.
![image](https://user-images.githubusercontent.com/87066883/219983481-ec385ad2-a329-447d-8267-e2559b795bfb.png)
![image](https://user-images.githubusercontent.com/87066883/219983499-332856e3-4fb0-4c57-80bd-4a50e672b4e4.png)
#### 1-1. 아래처럼 본인 레포에서 저 반영사항을 누르면 RP 페이지로 들어갈 수 있습니다.
![image](https://user-images.githubusercontent.com/87066883/219985564-1bc6a359-d222-427d-b677-5162760db50d.png)


### 2. fork한 `본인아이디` 레포에서 `drown-ed` 레포로 PR을 날리기 때문에 `compare across forks`를 눌러줍니다. base 레포에 `drown-ed`가, head 레포에 `본인아이디`가 기재돼 있으면 됩니다.
![image](https://user-images.githubusercontent.com/87066883/219983536-bff5ac59-cda9-4afe-96ca-bdb06a22b306.png)
### 3. 마지막으로 `Creat Pull Request`를 눌러 머지를 요청하는 PR을 날립니다.

# 4. 끝
PR에서 Merge 되길 기다립니다. 아래를 눌러 직접 Merge하셔도 무방합니다.  
![image](https://user-images.githubusercontent.com/87066883/219985485-e65ec639-ff59-42c8-b6f5-99dd46ef5cf6.png)


# 5. 최신 사항 반영
본인 레포의 변경사항은 main 레포에 반영했지만, main 레포의 변경사항은 본인 레포에 반영되지 않았습니다.  
업로드 이전에 main 레포 변경사항이 있는지 먼저 확인해주시고, 먼저 본인 레포에 반영한 후 업로드, PR, Merge를 해주셔야 합니다.  

### 1. 현 상태
`drown-ed` main 브랜치는 늘 최신으로 유지되나 `본인 레포`의 main 브랜치는 직접 업데이트 해주셔야 합니다.  
로컬의 main 브랜치를 업데이트 해봅시다. (아래부터 본인 레포는 본인 아이디를 대치해 생각하시면 됩니다.)  
참고) `drown-ed 레포`를 `upstream`, `본인 레포`는 `origin`이라 부릅니다.  

![image](https://user-images.githubusercontent.com/87066883/219984692-b16c12a0-7815-436b-85d8-24d46ffd5d4f.png)  
위가 현 상태입니다. drown-ed 브랜치는 최신 상태이지만, 본인의 main 브랜치는 업데이트 돼 있지 않습니다.  
업데이트 하는 법은 쉽습니다. 일단 `본인` 레포지토리는 `drown-ed` 레포지토리의 존재를 모르기 때문에 `upstream`을 지정해 `drown-ed` 레포 정보를 가져올 수 있습니다.  
![image](https://user-images.githubusercontent.com/87066883/219984921-683aec4d-15b2-4514-8dc6-50db3484c4c9.png)  
  
위처럼 말이죠. 

### 2. 반영 방법
#### Github 사이트
반영은 아래와 같이 `본인` 레포지토리에서 Sync fork > Update brunch를 통해 할 수 있습니다.  
![image](https://user-images.githubusercontent.com/87066883/219985676-09f046c5-6802-4111-9d66-d19918f75c9b.png)

#### Git bash
```
git remote add upstream https://github.com/drown-ed/Algorithm_Study.git
```
`drown-ed` 레포는 remote로 지정할 수 있습니다.
git remote 명령으로 `drown-ed` 레포를 upstream으로 연결합니다. (최초 한 번만 연결하면 됩니다.)  
다음으로 `drown-ed` 브랜치를 로컬(본인)에 업데이트 합니다.
```
git pull upstream main
```
upstream main을 `본인` main에 업데이트한다는 뜻입니다.

### 3. 이후
remote로 연결된 상태이면 이후 업데이트가 있을 때마다 아래 명령어만 반복하시면 됩니다.

```
git fetch upstream main // upstream(drown-ed) main(브랜치) 변경사항을 본인 레포에 업데이트
git rebase upstream/main // upstream/main (drown-ed의 main)으로 내 main 브랜치 업데이트
```

참고로 rebase는 main 브랜치에서 진행해주세요.