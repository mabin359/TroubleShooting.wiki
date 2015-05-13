### 적용 방법

- 다음 명령어를 이용하여 '사용자SID'를 구합니다.
```
wmic useraccount get name,sid
```

- 레지스트리 편집기로 다음 경로에 사용자SID를 이름으로, 동기화할 폴더를 데이터로 하는 String 값을 입력합니다.
```
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\SyncRootManager\SkyDrive\UserSyncRoots
```

- skydrive.exe 를 실행합니다.

출처: http://forum.forensit.com/forum_posts.asp?TID=1157&PID=2995&SID=4145c94f6f713ce3b31e8cbe7cz4f578#2995