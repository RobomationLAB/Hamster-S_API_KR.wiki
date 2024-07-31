#### 이 문서의 내용


이 문서에서는 햄스터-S의 전방 LED를 이용하여 전방 LED의 색과 밝기등을 조절할 수 있고, 문자열을 이용하여 제공된 색을 활성화하여 프로그래밍할 수 있습니다.

<br>

# 전방 LED 설정

## rgbs()

햄스터-S의 양쪽 LED를 끕니다.

### 코드

```python
from roboid import *

hamster = HamsterS()

hamster.rgbs()
```
---

<br><br><br><br>


## rgbs(red, green, blue)

햄스터-S의 양쪽 LED 색상을 설정합니다. 

매개변수 `red`, `green`, `blue`를 사용하여 RGB값으로 색상을 지정할 수 있습니다.

### 파라미터

| Parameter | Description | Range | Demension |
| -------- | -------- | --- | --- |
| red | LED의 빨간색 성분의 강도 | 0~255 | - |
| green | LED의 초록색 성분의 강도 | 0~255 | - |
| blue | LED의 파란색 성분의 강도 | 0~255 | - |

### 코드

```python
from roboid import *

hamster = HamsterS()


hamster.rgbs(255,255,0)
# 햄스터-S의 양쪽 LED를 노란색으로 켭니다.
```

---

<br><br><br><br>


## rgbs(left_rgb, right_rgb)

햄스터-S의 양쪽 LED 색상을 각각 설정합니다.

매개변수 `left_rgb`, `right_rgb` 각각 `red`, `green`, `blue`를 사용하여 RGB값으로 색상을 지정할 수 있습니다.

### 파라미터

| Parameter | Description | Range | Demension |
| -------- | -------- | --- | --- |
| red | LED의 빨간색 성분의 강도 | 0~255 | - |
| green | LED의 초록색 성분의 강도 | 0~255 | - |
| blue | LED의 파란색 성분의 강도 | 0~255 | - |

### 코드

```python
from roboid import *

hamster = HamsterS()

hamster.rgbs(255,255,0,255,0,0)
# 왼쪽 LED는 노란색, 오른쪽 LED는 빨간색으로 설정
```
---

<br><br><br><br>



## left_rgb(red, green, blue)

햄스터-S의 왼쪽 LED 색상을 설정합니다. 

매개변수 `red`, `green`, `blue`를 사용하여 RGB값으로 색상을 지정할 수 있습니다.

### 파라미터

| Parameter | Description | Range | Demension |
| -------- | -------- | --- | --- |
| red | LED의 빨간색 성분의 강도 | 0~255 | - |
| green | LED의 초록색 성분의 강도 | 0~255 | - |
| blue | LED의 파란색 성분의 강도 | 0~255 | - |

### 코드

```python
from roboid import *

hamster = HamsterS()


hamster.left_rgb(255,255,0)
# 햄스터-S의 왼쪽 LED를 노란색으로 켭니다.
```

---

<br><br><br><br>




## right_rgbs(red, green, blue)

햄스터-S의 오른쪽 LED 색상을 설정합니다. 

매개변수 `red`, `green`, `blue`를 사용하여 RGB값으로 색상을 지정할 수 있습니다.

### 파라미터

| Parameter | Description | Range | Demension |
| -------- | -------- | --- | --- |
| red | LED의 빨간색 성분의 강도 | 0~255 | - |
| green | LED의 초록색 성분의 강도 | 0~255 | - |
| blue | LED의 파란색 성분의 강도 | 0~255 | - |

### 코드

```python
from roboid import *

hamster = HamsterS()


hamster.right_rgbs(255,255,0)
# 햄스터-S의 오른쪽 LED를 노란색으로 켭니다.
```

---

<br><br><br><br>




# 전방 LED 설정 (문자열 설정)

## leds()

햄스터-S의 양쪽 LED를 끕니다.

### 코드

```python
from roboid import *

hamster = HamsterS()

hamster.leds()
```
---

<br><br><br><br>


## leds(red, green, blue)

햄스터-S의 양쪽 LED 색상을 설정합니다. 

매개변수 `red`, `green`, `blue`를 사용하여 RGB값으로 색상을 지정할 수 있습니다.

**문자열**을 사용하여 색을 설정할 수 있습니다.

- `"off"` : (0, 0, 0)
- `"red"` : (255, 0, 0)
- `"orange"` : (255, 63, 0)
- `"yellow"` : (255, 255, 0)
- `"green"` : (0, 255, 0)
- `"sky_blue"` : (0, 255, 255)
- `"skyblue"` : (0, 255, 255)
- `"sky blue"` : (0, 255, 255)
- `"blue"` : (0, 0, 255)
- `"violet"` : (63, 0, 255)
- `"purple"` : (255, 0, 255)
- `"white"` : (255, 255, 255)

### 파라미터

| Parameter | Description | Range | Demension |
| -------- | -------- | --- | --- |
| red | LED의 빨간색 성분의 강도 | 0~255 | - |
| green | LED의 초록색 성분의 강도 | 0~255 | - |
| blue | LED의 파란색 성분의 강도 | 0~255 | - |

### 코드

```python
from roboid import *

hamster = HamsterS()

hamster.leds("yellow")
# 햄스터-S의 양쪽 LED를 노란색으로 켭니다.
```

---

<br><br><br><br>


## leds(left_rgb, right_rgb)

햄스터-S의 양쪽 LED 색상을 각각 설정합니다. 

매개변수 `red`, `green`, `blue`를 사용하여 RGB값으로 색상을 지정할 수 있습니다.

**문자열**을 사용하여 색을 설정할 수 있습니다.

- `"off"` : (0, 0, 0)
- `"red"` : (255, 0, 0)
- `"orange"` : (255, 63, 0)
- `"yellow"` : (255, 255, 0)
- `"green"` : (0, 255, 0)
- `"sky_blue"` : (0, 255, 255)
- `"skyblue"` : (0, 255, 255)
- `"sky blue"` : (0, 255, 255)
- `"blue"` : (0, 0, 255)
- `"violet"` : (63, 0, 255)
- `"purple"` : (255, 0, 255)
- `"white"` : (255, 255, 255)

### 파라미터

| Parameter | Description | Range | Demension |
| -------- | -------- | --- | --- |
| red | LED의 빨간색 성분의 강도 | 0~255 | - |
| green | LED의 초록색 성분의 강도 | 0~255 | - |
| blue | LED의 파란색 성분의 강도 | 0~255 | - |

### 코드

```python
from roboid import *

hamster = HamsterS()

hamster.leds("yellow", "blue")
# 왼쪽 LED를 노란색, 오른쪽 LED를 파란색으로 설정합니다.
```

---

<br><br><br><br>



## left_led(red, green, blue)

햄스터-S의 왼쪽 LED 색상을 설정합니다. 

매개변수 `red`, `green`, `blue`를 사용하여 RGB값으로 색상을 지정할 수 있습니다.

**문자열**을 사용하여 색을 설정할 수 있습니다.

- `"off"` : (0, 0, 0)
- `"red"` : (255, 0, 0)
- `"orange"` : (255, 63, 0)
- `"yellow"` : (255, 255, 0)
- `"green"` : (0, 255, 0)
- `"sky_blue"` : (0, 255, 255)
- `"skyblue"` : (0, 255, 255)
- `"sky blue"` : (0, 255, 255)
- `"blue"` : (0, 0, 255)
- `"violet"` : (63, 0, 255)
- `"purple"` : (255, 0, 255)
- `"white"` : (255, 255, 255)

### 파라미터

| Parameter | Description | Range | Demension |
| -------- | -------- | --- | --- |
| red | LED의 빨간색 성분의 강도 | 0~255 | - |
| green | LED의 초록색 성분의 강도 | 0~255 | - |
| blue | LED의 파란색 성분의 강도 | 0~255 | - |

### 코드

```python
from roboid import *

hamster = HamsterS()


hamster.left_led("yellow")
# 햄스터-S의 왼쪽 LED를 노란색으로 켭니다.
```

---

<br><br><br><br>




## right_led(red, green, blue)

햄스터-S의 오른쪽 LED 색상을 설정합니다. 

매개변수 `red`, `green`, `blue`를 사용하여 RGB값으로 색상을 지정할 수 있습니다.

**문자열**을 사용하여 색을 설정할 수 있습니다.

- `"off"` : (0, 0, 0)
- `"red"` : (255, 0, 0)
- `"orange"` : (255, 63, 0)
- `"yellow"` : (255, 255, 0)
- `"green"` : (0, 255, 0)
- `"sky_blue"` : (0, 255, 255)
- `"skyblue"` : (0, 255, 255)
- `"sky blue"` : (0, 255, 255)
- `"blue"` : (0, 0, 255)
- `"violet"` : (63, 0, 255)
- `"purple"` : (255, 0, 255)
- `"white"` : (255, 255, 255)

### 파라미터

| Parameter | Description | Range | Demension |
| -------- | -------- | --- | --- |
| red | LED의 빨간색 성분의 강도 | 0~255 | - |
| green | LED의 초록색 성분의 강도 | 0~255 | - |
| blue | LED의 파란색 성분의 강도 | 0~255 | - |

### 코드

```python
from roboid import *

hamster = HamsterS()


hamster.right_led("yellow")
# 햄스터-S의 오른쪽 LED를 노란색으로 켭니다.
```

---

<br><br><br><br>