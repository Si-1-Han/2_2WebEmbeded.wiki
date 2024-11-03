# MariaDB

![image](https://github.com/user-attachments/assets/e8d27740-e377-4992-9b29-584a5ed067b8)

## Maria DB의 특징

* 데이터와 테이블 정의 파일(.frm) 파일이 바이너리 호환이 된다.
* 모든 클라이언트 API, 프로토콜 그리고 구조가 동일하다.
* 모든 파일이름과 바이너리, 경로, 포트, 소켓 그리고 기타 등등이 동일하다.
* 모든 MySQL 커넥터(PHP, Perl, 파이썬, 자바, .NET, MyODBC, Ruby, MySQL C 코넥터 등)가 마리아 DB와 동일하게 작동한다.



## DB 실습

> 아래 코드를 입력하여 Maria DB를 다운로드 받는다.

```Linux
sudo apt-get install mariadb-server
```

![image](https://github.com/user-attachments/assets/43ffe83f-036d-4872-b9bd-943d2924fe39)

>  아래 코드를 입력하여 mysql 서비스를 시작한다.

```Linux
sudo service mysql start
sudo service mysql status
```

![image](https://github.com/user-attachments/assets/5b0bebd2-9278-475b-8cfd-cda60a741270)

초록색 **active (running)** 이 출력되면 서비스가 정상적으로 실행되는 것이다.

> 아래 코드를 입력하여 mysql의 root에 접속한다. Enter password: 가 출력되면 엔터키를 눌러 무시하고 접속할 수 있다.

```Linux
sudo mysql -u root -p
```
![image](https://github.com/user-attachments/assets/d517dca8-a058-4207-9921-eca3698707a7)

> 아래 코드를 입력하여 현재 저장된 데이터베이스의 목록을 호출한다.

```Linux
show databases;
```
![image](https://github.com/user-attachments/assets/7198eef5-d63d-4ff2-8285-ff6d52ef75d5)

>이중에 raspi_dht11이 없다면 새로운 database를 만들어야 한다.
>
> 아래 코드를 입력하여 raspi_dht11 데이터베이스를 만들고 해당 데이터베이스를 사용해준다.

```Linux
create database raspi_dht11
character set utf8 collate utf8_general_ci;
use raspi_dht11
```

![image](https://github.com/user-attachments/assets/2544349c-4117-44ac-a86c-a020e40162a8)

> 아래 코드를 입력하여 테이블을 생성해 준다.

```Linux
create table collect_data(
sensor varchar(30) not null,
collect_time datetime not null,
temp_c float,
temp_f float,
humidity float);
```

![image](https://github.com/user-attachments/assets/59810d92-81e3-4550-833b-cc34da487df7)

> show tables 를 입력하면 만들어진 테이블을 확인할 수 있다.

![image](https://github.com/user-attachments/assets/c9f0a86d-b96f-4c65-9d57-cb7f11a9d71c)

> 아래 코드를 입력하여 유저를 생성해준다.

```Linux
create user 'username' identified by 'password';
```
![image](https://github.com/user-attachments/assets/dc24dcfa-7df8-4fd8-a5f0-71775caf1399)

> 아래 코드를 입력하여 생성한 유저에게 권한을 부여한다.

```Linux
grant all privileges on raspi_dht11.* to 'Si-1-Han'@'%';
```

![image](https://github.com/user-attachments/assets/6f730465-f409-444e-898e-c3d83755f7dd)

> 유저 로그인과 DB 접속을 확인한다.

```Linux
exit
sudo mysql -u Si-1-Han -p

use raspi_dht11
```
![image](https://github.com/user-attachments/assets/7b9747e2-a10c-4376-9cfb-9093d5fc4e04)

# Node-Red를 활용한 DHT-11 실습

* 회로도

* DHT11 핀은 7로 설정한다.

![image](https://github.com/user-attachments/assets/a764daea-de39-4653-99bf-68e4def547e1)

* 온도(섭씨)를 출력하는 Gauge이다.

<img src="https://github.com/user-attachments/assets/b03c0793-4f7b-4a72-a274-025751ba54eb" width="400" height="400"/>

* 습도(%)를 출력하는 Gauge이다.

<img src="https://github.com/user-attachments/assets/0f4bccbd-7d0e-4049-b7c5-daf1b34811b9" width="400" height="400"/>

* humidity Gauge에 값을 전달하고 리턴하는 함수이다.

<img src="https://github.com/user-attachments/assets/c83f0676-bc2c-4125-beaf-70ee25b1df7c" width="400" height="400"/>

* 실행 결과는 Node-Red Dashboard를 통해 확인 가능하다.

> localhost:1880/ui 를 URL에 입력하면 Dashboard를 불러올 수 있다.

<img src="https://github.com/user-attachments/assets/c5d475c5-9291-4905-b7d5-6fed11836716" width="400" height="400"/>

# DB활용

## MariaDB 추가 설정

위에서 collect_data 테이블을 생성했으니 이를 살짝 변경 할 것이다.

```Linux
INSERT INTO collect_data VALUES('dht11','2024-11-03 15:12:14',27.4,77,50);
```

> SELECT * FROM collect_data; 를 입력하면 넣어진 정보를 확인할 수 있다.

<img src="https://github.com/user-attachments/assets/e8ef2a54-aa16-4e0e-9e01-000a2c94bd7f" width="600" height="400"/>


* 다음 명령어를 실행해서 column명을 수정해준다.

```Linux
ALTER TABLE collect_data CHANGE COLUMN collect_time time DATETIME;
ALTER TABLE collect_data CHANGE COLUMN sensor sensor_id varchar(30);
```

<img src="https://github.com/user-attachments/assets/0ac9e66d-c510-4d64-b668-2ee6446f79cd" width="600" height="100"/>

<img src="https://github.com/user-attachments/assets/01fad656-4bee-4612-ba80-35983adb8249" width="600" height="100"/>

* 다음 명령어를 실행해서 time column의 순서를 humidity column 뒤로 보내준다.

```Linux
ALTER TABLE collect_data MODIFY COLUMN time datetime AFTER humidity;
```

<img src="https://github.com/user-attachments/assets/8bacd7f3-fe57-4845-9133-94eda89cb7de" width="600" height="100"/>

* describe collect_data; 를 명령하면 현재 테이블의 속성을 확인할 수 있다.

<img src="https://github.com/user-attachments/assets/2f82a948-7b18-4738-b0c7-73178a2f8743" width="500" height="150"/>

* 위에서 넣은 데이터도 바뀐 column에 맞게 출력된다.

<img src="https://github.com/user-attachments/assets/0ceff91b-5000-4356-b6e9-b80a0de44c4d" width="500" height="150"/>


## 노드 구성

* 우선 pallete에서 node-red-node-mysql 또는 node-red-node-mysql-test를 설치한다. 나는 전자가 충돌해서 후자로 진행했다.

<img src="https://github.com/user-attachments/assets/28e406f5-986b-41d1-b5d8-af562d8e69b8" width="400" height="400"/>

* mysql 노드를 꺼내준 뒤 다음과 같이 설정해준다.

<img src="https://github.com/user-attachments/assets/fceb54ec-2621-4c66-84c2-c060df70a2df" width="400" height="400"/>

> User : Si-1-Han
>
> Password : ***
>
> Database : raspi_dht11

* 설정이 완료되면 Deploy 버튼을 클릭해 정상적으로 연결되었는지 확인해 준다.

<img src="https://github.com/user-attachments/assets/ddba967f-df92-40b0-8454-ee700ff84d8f" width="400" height="400"/>

> 정상적으로 연결되었다.

* 그 다음으로, 위에서 사용한 DHT11 센서를 활용해 줄 것이다.

<img src="https://github.com/user-attachments/assets/7c064ef0-3c89-4d04-960e-c3395ef04815" width="400" height="400"/>

> Sensor model : DHT11
>
> Pin numbering : BCM GPIO
>
> Pin number : 4

* 마지막으로, function을 설정해 줄 것이다.

* function 노드에는 INSERT 쿼리를 작성하여 DB에 전달하는 코드를 담아 줄 예정이다.

<img src="https://github.com/user-attachments/assets/3492d4c0-0002-4a89-88e6-ee7d8664cbf1" width="400" height="400"/>

```python
var sensor = "'" + msg.topic+"'"; 

var timezoneOffset = new Date().getTimezoneOffset() * 60000; 
var timezoneDate = new Date(Date.now() - timezoneOffset);
var time = timezoneDate.toISOString().slice(0, 19).replace('T', ' ');

var temp_c = msg.payload;
var temp_f = temp_c * (9/5) +32;
var humid = msg.humidity;
msg.topic="INSERT INTO collect_data (`sensor_id`,`temp_c`,`temp_f`,`humidity`,`time`)";
msg.topic=msg.topic+"VALUES("+sensor+",\'"+temp_c+"\'"+",\'"+temp_f+"\'"+",\'"+humid+"\'"+",\'"+time+"\'"+")";
return msg;

```

### 노드 연결

* 위에서 설정한 노드들을 다음과 같이 배치해준다.

<img src="https://github.com/user-attachments/assets/7bf1d1b6-9ed4-4b41-adf2-2c99b3ce5a39" width="500" height="400"/>

## 실습 결과

* truncate collect_data 로 테이블을 비워주고 

select * from collect_data 로 DB를 불러왔다.

<img src="https://github.com/user-attachments/assets/048624a3-f43a-48a1-be31-3fab2ef138b4" width="700" height="500"/>
