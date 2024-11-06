# USB Camera

## 가상 환경을 이용한 카메라 이용 환경 구축

* Raspberrypi 4에는 pip(Picture in Picture, 플로팅 비디오 플레이어) 가 존재하지 않으므로 다음과 같이 가상 환경을 구축해준다.

```Linux
python3 -m pip install --user --upgrade pip
python3 -m pip --version
python3 -m pip install --user virtualenv
```

* 가상 환경 구축이 완료되었다면 사용 중인 작업 환경으로 돌아가서 가상 환경을 설정한다.

```Linux
cd <my_working_directory>
python3 -m venv tflite_env
source tflite_env/bin/activate
```

* USB 카메라로 사진을 찍으려면 fswebcam을 설치해야 한다.

```Linux
sudo apt install fswebcam
```

* 미디어 장치를 처리하기 위한 패키지 v4l-utils와 OpenCv 패키지를 가져온다.

```Linux
sudo apt-get install v4l-utils
pip install opencv-python==4.5.3.56
```

* 다음 명령어를 입력하여 fswebcam로 내 장치에 연결된 카메라를 검색한다. 인식에 성공하면 아래와 같은 내용이 출력된다.

```Linux
v4l2-ctl --list devices
```

<img src="https://github.com/user-attachments/assets/ee20b2de-d5ad-46b3-b34f-f97c375e2301" width="600" height="400">

> 따라서 장치에 연결된 카메라는 **/dev/video0** 이다.

---

## Node-Red 실습

* 다음 Node 를 인스톨한다.

<img src="https://github.com/user-attachments/assets/423b4458-7f51-44a1-ae32-893390ae895a" width="600" height="120">

<img src="https://github.com/user-attachments/assets/291c10c3-d174-41fe-aa91-dff8ad8bf72d" width="600" height="120">

* 위 Node 를 인스톨하면 해당 블럭들이 활성화된다.

<img src="https://github.com/user-attachments/assets/97d00180-0962-47bf-896d-098072abd630" width="600" height="200">

<img src="https://github.com/user-attachments/assets/7b78d9a3-3633-42cc-92ef-cf0a0cd9c4f1" width="600" height="200">

---

### Node 구성

<img src="https://github.com/user-attachments/assets/44f7ba20-26fa-4e54-8a44-34af4463bf74" width="600" height="400">

---

### Node 설명

* Gauge Node

<img src="https://github.com/user-attachments/assets/049a4a51-0bb2-4db2-8ad9-807de02ee745" width="300" height="440">

* Chart Node

<img src="https://github.com/user-attachments/assets/11c75ed8-ac65-4dcf-8bff-8f0afbeb4cdd" width="300" height="440">

* image preview Node

<img src="https://github.com/user-attachments/assets/903bf76c-3691-400a-becb-5714bb4f3ff9" width="300" height="440">

* usbcamera Node

<img src="https://github.com/user-attachments/assets/39606adc-8045-48bd-abaa-5aa4608cecbc" width="500" height="350">

* base64 Node

<img src="https://github.com/user-attachments/assets/0f98653a-387a-4bbd-bbd1-5941f53a25b5" width="500" height="350">

* output template Node

> Syntax Highlight: HTML 

```HTML
<img src="data:image/jpeg; base64, {{payload}}" alt="Image" style="max-width: 100%;">
```

* dashboard template Node

<img src="https://github.com/user-attachments/assets/6ffc90a3-545c-4dc1-8506-69118d2e973c" width="500" height="600">

```HTML
<div ng-bind-html="msg.payload"></div>
```

* dashboard Layout

<img src="https://github.com/user-attachments/assets/9b24fa6e-b526-48bf-afca-bca37bf45b96" width="300" height="300">

---

### DashBoard 출력 결과

<img src="https://github.com/user-attachments/assets/64fcb01a-1282-4368-b076-bd795fe768b0" width="1000" height="600">

---

# 개별프로젝트 - 전자 초인종 제작

## 개요

* 택배, 혹은 배달 등을 수령할 시 당장 문을 열 수 없는 상황이거나 부재중일 때 일정 레벨 이상의 소리를 감지하여 자동으로 사진을 찍어 저장하며, DB를 활용하여 해당 자료를 집 주인에게 넘겨주는 기능을 담을 계획이다.

## 기능

* 문 밖에서 확인 가능한 부재중 / 대기중 의 2가지 상태를 표시하며, 집 내부에서 버튼을 누를 때마다 상태가 전환된다.

* 카메라 장치는 문 너머에 설치하며, 일정 수치 이상의 소리를 감지하거나 문 밖에서 버튼을 눌렀을 때 반응하여 사진을 찍는다.

* 부재중일 시 발생한 일은 DB에 저장되어 정해진 수신자에게 송신된다.

## 구성

- Raspberry pi 4

<img src="https://github.com/user-attachments/assets/8b2856c1-1c6b-40c6-9515-4775d9b3364a" width="500" height="250">

***


- Sound Sensor KY-037

> RPi.GPIO Library 사용

<img src="https://github.com/user-attachments/assets/40c38c57-8e56-45ef-94f1-ad7233dac520" width="500" height="250">

***

- RGB LEDs

> RPi.GPIO Library 사용

<img src="https://github.com/user-attachments/assets/2d05bbcc-cdd8-4ea5-91f0-778e6c55fbce" width="400" height="500">

***

- Buttons with 2 X pin-socket Jumper wires

> RPi.GPIO Library 사용

<img src="https://github.com/user-attachments/assets/d6b76c3c-b78b-4dd5-8d85-e227bb8b03e6" width="300" height="500">

***

- USB Camera for Raspberry Pi 3/2/B/B+

> fswebcam package 사용

<img src="https://github.com/user-attachments/assets/1c6f4457-61fc-42e0-a806-4723e1d01bdc" width="500" height="300">
