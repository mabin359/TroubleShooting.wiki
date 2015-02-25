WinSxS폴더는 OS에서 사용하는 컴포넌트(DLL파일)의 버전관리에 사용됩니다.

윈도우 업데이트를 하게되면 DLL파일들이 바뀌는데, 업데이트마다 중복되는 DLL이 발생할 수 있는데, 이 중복DLL중 항상 최신 DLL을 유지 관리하면서 백업을 유지하기위함입니다. 

그런데 이를 구현하기 위해, 실제 사용하는 DLL파일과 이 폴더 안의 DLL파일을 중복해서 관리하는 것이 아닌, Windows Vista부터 부활한 파일링크 기능을 이용하여 관리하는 것이기때문에, WinSxS폴더의 용량만큼 중복되어 용량을 차지하지는 않습니다. 실제로 하드디스크의 사용공간과, 하드디스크 안 파일의 용량합이 맞지 않는데, 파일링크를 이용하기때문에 그렇게 됩니다.

아무튼 그럼에도 불구하고 백업하는 DLL양이 쌓이면 그 만큼 용량을 추가로 차지하게 되는데, 이를 제거하기 위해서는 다음 명령어를 이용하면 됩니다. 

관리자 권한을 사용해야하며, 시간이 꽤나 많이 걸립니다.

### WinSxS 폴더 분석
```
Dism.exe /Online /Cleanup-Image /AnalyzeComponentStore
```

### WinSxS 클린업
이 명령줄은 매달 자동실행되도록 기본스케줄링 되어있는 것 같습니다.
```
Dism.exe /online /Cleanup-Image /StartComponentCleanup 
```

### WinSxS 클린업 (더 많은 백업파일 제거)
클린 설치급으로 대부분의 백업파일이 제거되는 것 같습니다.
```
Dism.exe /online /Cleanup-Image /StartComponentCleanup /ResetBase
```

### WinSxS 클린업 (서비스팩 백업 제거)
```
Dism.exe /online /Cleanup-Image /SPSuperseded
```

Reference: https://technet.microsoft.com/en-us/library/dn251565.aspx