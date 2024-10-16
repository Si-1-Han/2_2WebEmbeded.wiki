# DHT11

## python3, pip 설치하기

```Linux
sudo apt-get update
sudo apt-get upgrade
```
위의 리눅스 코드를 입력하면 라즈베리파이에 운영체제가 설치 및 업그레이드된다.
![image](https://github.com/user-attachments/assets/45f90ab1-97be-4a8c-82b0-a13cb65d1e97)

```Linux
python -v
```
위 코드를 입력해서 설치되어 있는 python의 버전을 확인 가능하다. 설치되어 있지 않다면 

```Linux
sudo apt-get install python3.8 python3-pip
sudo apt install build-essential python-dev python-openssl 
```
위의 명령어로 설치가 가능하다.

---
## DHT 실습 파이썬 코드 라이브러리 설치하기

git clone https://github.com/adafruit/Adafruit_Python_DHT.git

![image](https://github.com/user-attachments/assets/b8b5e0b2-5ff5-4c70-8997-cafdaec4ce1c)

라즈베리파이 내부의 프롬프트 창에서 해당 코드를 입력하면 깃 클론이 완료된다.

