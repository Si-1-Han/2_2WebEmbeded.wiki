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







