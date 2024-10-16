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

```Lunux
cd Adafruit_Python_DHT
sudo python setup.py install
```
해당 코드를 프롬프트 창에 입력하면 Adafruit DHT라이브러리가 설치 완료된다.

아래 코드를 프롬프트 창에 입력해 libgpiod를 설치해준다.

```Linux
sudo apt-get install -y libgpiod-dev
```

라즈베리파이의 메인 화면에서 라즈베리파이 아이콘 클릭 -> Programming -> Geany Programmer's Editor를 열고 /home/pi/Adafruit_Python_DHT 폴더에 simpletest.py파일을 만들어 준다.

## 코드

![image](https://github.com/user-attachments/assets/1413aff6-e74b-418a-b0f4-9a893c621b74)

## 회로

![KakaoTalk_20241016_210958740](https://github.com/user-attachments/assets/db856ccc-e05d-4057-a340-a534a494748b)

## 실습 결과

지속적으로 Board 를 찾을 수 없다는 에러가 발생해서 가상 환경을 사용했다.

```Linux
python3 -m venv ~/dht11_env
source ~/dht11_env/bin/activate
pip3 install adafruit-circuitpython-dht
```

### 가상 환경 사용 시 실습 결과

![image](https://github.com/user-attachments/assets/7f1a5721-3e0c-4a8e-a6f6-72939bc155b1)

DHT 센서를 감지할 수 없다는 오류가 지속적으로 발생했다.

libgpiod 를 수동으로 설치한다면 오류가 해결된다고 한다.

```Linux
sudo apt-get update
sudo apt-get install -y git build-essential autoconf automake libtool pkg-config
git clone https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git
cd libgpiod
```
![image](https://github.com/user-attachments/assets/6ef1a9b1-8b79-4152-ab49-bd173f4cbb52)

위 명령을 순서대로 입력하여 libgpiod 소스 코드를 다운로드했다.

그런데 ./autogen.sh 를 명령하면 해당 오류가 발생했다.

![image](https://github.com/user-attachments/assets/a45be64b-04d5-4155-a9a7-1bb4c67fc554)

여기서부터 진행에 차질이 생겨, 돌아오는 강의 시간에 문제를 해결 할 예정이다.


