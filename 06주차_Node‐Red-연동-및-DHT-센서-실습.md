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

### 오류 해결

[라즈베리파이](Blinka 설치https://learn.adafruit.com/circuitpython-on-raspberrypi-linux/installing-circuitpython-on-raspberry-pi)

가상 환경을 설정해주고 raspi-blinka를 다운로드해준다.

```Linux
sudo apt install python3-venv
python3 -m venv env --system-site-packages
source env/bin/activate
pip3 install --upgrade adafruit-python-shell
wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/raspi-blinka.py
sudo -E env PATH=$PATH python3 raspi-blinka.py
```

Blinka 설치가 완료되었다면 아래 코드를 입력하여 가상 환경을 재구축하고 adafruit-circuitpython-dht 를 설치해 준다.

![image](https://github.com/user-attachments/assets/2231f49e-522b-4113-add9-f7a9af37777a)

이제 실습 준비가 완료되었다.

### 해결 결과

아래 코드를 입력하여 simpletest.py 코드를 실행시켜주면 온습도 센서로부터 결괏값을 얻을 수 있다.

```Linux
cd Adafruit_Python_DHT
python3 simpletest.py
```

![image](https://github.com/user-attachments/assets/300849a0-0bff-42a2-99d6-ff24580a8e02)

---
# Node-Red

최신 버전의 Node.js와 Node-RED 파일을 라즈베리 파이 내부의 프롬프트 창에서 다운로드한다.

```Linux
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```

최신 버전의 Node-RED가 설치 완료되었다.

![image](https://github.com/user-attachments/assets/9e708f7d-40da-4454-ab4a-fbd2ae1baad6)

프롬프트 창에 ```Linux node-red``` 를 입력하면 여러 정보들을 출력하는데, 그 중에서 현재 사용 중인 서버의 정보를 사용한다.

![image](https://github.com/user-attachments/assets/6f88c2a7-6bc5-4bc0-9a7e-1fe5eab17365)

위의 서버 주소에 들어가서 Node-RED 다운로드 시 설정했던 UserName과 Password를 입력하면 Node-RED 실행이 가능하다.

![image](https://github.com/user-attachments/assets/f085a927-e3ec-40fd-abc4-f4833400c558)

아래의 
```Linux
cd ~/.node-red
npm install node-red-node-pi-gpio
```

![image](https://github.com/user-attachments/assets/cdb9688d-3abf-48fb-bed5-71b09597cad2)

Node-RED 팔레트에서 **iiot2k/node-red-gpiox** 를 Install한다.

![image](https://github.com/user-attachments/assets/00e24fe4-c39c-445b-b1c5-4fd6a72aa2e2)

## 실습 결과

https://github.com/user-attachments/assets/835e018d-ad53-4407-8521-0cc566b47fa7

1(ON) 신호를 Inject 시 :

![image](https://github.com/user-attachments/assets/d03d4197-fd01-4bb9-89b8-68e3098eb045)

0(ON) 신호를 Inject 시 : 

![image](https://github.com/user-attachments/assets/f95a022e-8d0c-4e15-8fb0-9857ade4d811)


