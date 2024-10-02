# 기초전기전자 개념

## 전압과 전류
![image](https://github.com/user-attachments/assets/e20eaeed-8098-4b25-9630-fdc1d7dbef3a)

**전압** : 전기를 공급하기 위해 사용되는 전기적인 차이를 의미 [단위 : 볼트(V)]
**전류** : 흐르는 전기의 양을 나타냄, 전압에 의해 유도 [단위 : 암페어(A)]

## 옴의 법칙

![image](https://github.com/user-attachments/assets/11171e48-4e87-46b4-b850-b9c8ed2e250a)

**V = IR**

옴의 법칙은 전압(V), 전류(I), 저항(R) 간의 관계를 설명하는 법칙

전압이 커질수록 전류의 세기는 증가하고, 일정한 전압을 인가했을 때 저항이 클수록 전류의 세기가 약해짐

## 아날로그와 디지털

![image](https://github.com/user-attachments/assets/b2b1d40f-5b45-48b2-b2d6-552981a081de)

**아날로그** : 연속 신호, 사인파

> 어떤 양 또는 데이터를 연속적으로 변환하는 물리량(전압, 전류 등)으로 표현하는 것

**디지털** : 이산 신호, 구형

> 어떤 양 또는 데이터를 2진수로 표현하는 것

## 직류(DC)와 교류(AC)

![image](https://github.com/user-attachments/assets/81c69f91-8241-4760-aa74-5af7f76ef955)

**직류**는 전압의 크기와 방향이 일정하게 유지되는 전류의 형태를 말함

**교류**는 시간에 따라 전압의 크기와 방향이 주기적으로 변하는 전류의 형태를 말함

---
# 리눅스 명령어

## 라즈베리파이 환경 설정

명령어: sudo raspi-config

설명: 라즈베리파이의 설정 메뉴를 열어 시스템 환경을 설정합니다.

사용 예:

  sudo raspi-config

## 시스템 재부팅 및 종료

명령어: sudo reboot, sudo shutdown -r now, sudo halt

설명: 라즈베리파이 운영체제를 재부팅하거나 종료하는 명령어


사용 예:
  sudo reboot           # 재부팅

  sudo shutdown -r now  # 재부팅 (즉시)

  sudo halt             # 종료

  sudo shutdown -h now  # 종료 (즉시)

## 패키지 업데이트 및 업그레이드

명령어: sudo apt update, sudo apt upgrade

설명: 패키지 리스트를 업데이트하고, 패키지를 최신 버전으로 업그레이드합니다.

사용 예:

  sudo apt update      # 패키지 리스트 업데이트

  sudo apt upgrade     # 패키지 업그레이드

## 패키지 설치

명령어: sudo apt-get install

설명: 새로운 패키지를 설치합니다.

사용 예:

  sudo apt-get install 패키지이름

  sudo apt-get install scrot   # 예: 스크린샷 도구 설치

## ls

명령어: ls

설명: 현재 디렉토리의 파일과 디렉토리 목록을 출력

사용 예:

  ls

  ls -l   # 상세 정보 출력

## cd

명령어: cd

설명: 디렉토리 변경

사용 예:

  cd /home/pi  # 홈 디렉토리로 이동

  cd ..        # 상위 디렉토리로 이동

## pwd

명령어: pwd

설명: 현재 디렉토리 경로 출력

사용 예:

  pwd

## mkdir

명령어: mkdir

설명: 새 디렉토리 생성

사용 예:

  mkdir test

## rm

명령어: rm

설명: 파일 또는 디렉토리 삭제

사용 예:

  rm file.txt          # 파일 삭제

  rm -r directory/     # 디렉토리 삭제

## touch

명령어: touch

설명: 빈 파일 생성 또는 파일 수정 시간 업데이트

사용 예:

  touch newfile.txt

## cp

명령어: cp

설명: 파일 또는 디렉토리 복사

사용 예:

  cp source.txt destination.txt

## mv

명령어: mv

설명: 파일 또는 디렉토리 이동 또는 이름 변경

사용 예:

  mv oldname.txt newname.txt

  mv file.txt /home/pi/destination/

## cat

명령어: cat

설명: 파일 내용을 출력

사용 예:

  cat file.txt

## nano

명령어: nano

설명: 텍스트 편집기 실행

사용 예:

  nano file.txt

## echo

명령어: echo

설명: 문자열 출력 또는 파일에 내용 추가

사용 예:

  echo "Hello World!"

  echo "New Line" >> file.txt

## df

명령어: df

설명: 파일 시스템의 디스크 공간 사용량 확인

사용 예:

  df -h

## du

명령어: du

설명: 디렉토리와 파일의 크기 확인

사용 예:

  du -sh

## ps

명령어: ps

설명: 실행 중인 프로세스 목록 확인

사용 예:

  ps aux

## top

명령어: top

설명: 실시간 시스템 성능 및 프로세스 모니터링

사용 예:

  top

## chmod

명령어: chmod

설명: 파일 또는 디렉토리의 권한 변경

사용 예:

  chmod 755 file.txt

## chown

명령어: chown

설명: 파일 또는 디렉토리의 소유자 변경

사용 예:

  chown user:group file.txt

## grep

명령어: grep

설명: 파일에서 특정 문자열 검색

사용 예:

  grep "pattern" file.txt

## find

명령어: find

설명: 특정 조건에 맞는 파일이나 디렉토리 검색

사용 예:

  find /home/pi -name "file.txt"

## exit

명령어: exit

설명: 현재 세션 종료

사용 예:

  exit

---
# 라즈베리파이에서의 파이썬 사용

![image](https://github.com/user-attachments/assets/507b168f-dfa8-4dfc-8d19-275f09e58202)

라즈베리파이에서는 기본적으로 설치되어 있는 앱인 Thonny로 파이썬 코딩이 가능하다.

![image](https://github.com/user-attachments/assets/be81f889-688f-46ba-9aac-e91f55d35f8d)

아래는 파이썬의 기본적인 if문을 활용한 코드이다.

![image](https://github.com/user-attachments/assets/7e257cf9-47f3-4ebb-973d-add3f625cba0)


---
## GPIO 실습

### 코드

```python

from gpiozero import LED

led = LED(12)

while True:
    number_input = int(input("Enter 0 or 1: "))

    if number_input == 1:
        led.on()
        print('P1 on -> led1 on')
    if number_input == 0:
        led_off()
        print('P1 off -> led1 off')

```

### 회로도

![image](https://github.com/user-attachments/assets/84dbd4c2-5952-4297-b9f5-c215a79e05b7)

### 실습 결과

https://github.com/user-attachments/assets/077ab738-111d-462d-b332-6c0ff1c35057



## PullUp 실습

### 코드

```python

from gpiozero import LED
from gpiozero import Button
from time import sleep

led = LED(21)
switch = Button(20)
pullup = LED(16)

while True:
    pullup.on()
    sleep(0.5)

    if switch.is_pressed:
        led.on()
        print("switch: on")
    else:
        led.off()
        print("switch: off")

```

### 회로도

![image](https://github.com/user-attachments/assets/687f2836-a2b7-487b-a1c4-197a4ed863e3)

### 실습 결과

https://github.com/user-attachments/assets/b19984f8-4bf4-4f5e-a3de-2b637e14dae8


## PullDown 실습

### 코드

```python

from gpiozero import LED
from gpiozero import Button
from time import sleep

led = LED(21)
switch = Button(20)
pulldown = LED(16)

while True:
    pulldown.off()
    sleep(0.5)
    
    if switch.is_pressed:
        led.off()
        print("switch: off")
    else:
        led.on()
        print("switch: on")
```

### 회로도

![image](https://github.com/user-attachments/assets/e8cf3443-2341-42a6-9c6c-07b9481528c5)

### 실습결과

https://github.com/user-attachments/assets/3d3c3c61-b12f-4548-8511-030408513a83


