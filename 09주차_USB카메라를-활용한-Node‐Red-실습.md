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











