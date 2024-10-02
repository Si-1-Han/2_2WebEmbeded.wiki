# 기초전기전자 개념



---
# 리눅스 명령어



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


