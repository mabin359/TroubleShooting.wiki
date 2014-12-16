### 기본 적용 방법
환경 변수에 'LIBGL_DRI3_DISABLE=1'를 추가한 후 프로그램을 실행합니다.

### 특정 프로그램만 적용
다음 예와 같이 기존의 실행 명령줄 앞에 'LIBGL_DRI3_DISABLE=1 '를 추가합니다.
> LIBGL_DRI3_DISABLE=1 chromium

### 특정 사용자에게 전역 설정
~/.profile의 가장 아래줄에 다음 줄을 추가합니다.
> export LIBGL_DRI3_DISABLE=1

### 시스템 전체 전역 설정
#### /etc/profile.d/ 폴더가 있는 경우
/etc/profile.d/intel_gpu.sh 파일에 다음 내용을 기재합니다.
> \#!/bin/sh
>
> export LIBGL_DRI3_DISABLE=1

#### /etc/profile.d/ 폴더가 없는 경우
/etc/.profile의 가장 아래줄에 다음 줄을 추가합니다.
> export LIBGL_DRI3_DISABLE=1

### 부작용
14.04에서 Intel 내장 그래픽카드 사용 시 모니터 추가/제거할 때 UI가 멈춰버리는 증상이 나타났었는데 14.10에서 이 현상은 사라졌습니다. 하지만 위 설정을 적용하면 이 증상이 부활(...)합니다. 이 증상을 임시적으로 해결하려면 [Compiz의 Framebuffer Object 옵션 해제](Compiz의-Framebuffer-Object-옵션-해제)를 추가로 적용해주세요.