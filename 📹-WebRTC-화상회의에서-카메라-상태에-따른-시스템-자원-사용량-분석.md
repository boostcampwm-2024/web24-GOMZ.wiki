## 데이터 측정 환경

- Apple M1 (4E + 4P + 7CPU 8GB)
- 맥북 내장 FaceTime 카메라 사용
- WebRTC로 연결되는 피어(같은 공유기 환경, 다른 기기에서 접속)가 1명 있는 경우
- [macmon](https://github.com/vladkens/macmon)을 사용하여 각 조건 별로 약 20분 동안 1초 간격으로 측정
    - Baseline: 공부방 리스트 페이지 접속, WebRTC Off
    - Mic On + Camera Off
    - Mic On + Camera On (Not Recording)
    - Mic On + Camera On (Recording)
- 평균값은 측정 시작 10분 이후 값만으로 계산
- 나머지 조건을 최대한 동일하도록(밝기 0으로 유지 등)

## 시스템 소비 전력 측정

![Sys-Power](https://github.com/user-attachments/assets/cbf651f6-4a3c-4681-a814-773b5f6674fc)

| 상태                          | 소비 전력                 |
|-------------------------------|------------------------|
| 1. WebRTC Off (Baseline)         | 2.31W ± 0.35W         |
| 2. Mic On + Camera Off           | 3.30W ± 0.27W         |
| 3. Mic On + Camera On (Not Recording) | 5.52W ± 0.26W         |
| 4. Mic On + Camera On (Recording)     | 5.62W ± 0.19W         |


**1과 2를 비교하면 마이크가 켜지면 대략 1W 추가로 소모하는 것을 확인할 수 있다.**

**2와 3, 4를 비교하면 카메라가 켜지면 대략 2W 추가로 소모하는 것을 확인할 수 있다.**

**카메라를 비활성 시키면 0.1W 덜 사용하고 있지만 거의 차이가 없다.**

## CPU/GPU 온도 측정

![CPU_Temp](https://github.com/user-attachments/assets/e45138f7-f682-48ca-b2bd-41db7958df18)

| 상태                          | CPU 온도               |
|-------------------------------|------------------------|
| 1. WebRTC Off (Baseline)         | 34.61°C ± 0.61°C      |
| 2. Mic On + Camera Off           | 35.57°C ± 0.58°C      |
| 3. Mic On + Camera On (Not Recording) | 46.67°C ± 0.65°C      |
| 4. Mic On + Camera On (Recording)     | 46.61°C ± 0.57°C      |

**1과 2를 비교하면 마이크가 켜지면 대략 1도 증가하는 것을 확인할 수 있다.**

**2와 3, 4를 비교하면 카메라가 켜지면 대략 11도 증가하는 것을 확인할 수 있다. → 생각보다 온도 증가폭이 크다.**

**카메라 비활성 여부는 아예 차이가 없는 수준이다.**

![GPU_Temp](https://github.com/user-attachments/assets/3a49dbd2-78e1-4c98-8454-80e55e1ea9bb)

| 상태                          | GPU 온도               |
|-------------------------------|------------------------|
| 1. WebRTC Off (Baseline)         | 35.03°C ± 0.31°C      |
| 2. Mic On + Camera Off           | 35.63°C ± 0.25°C      |
| 3. Mic On + Camera On (Not Recording) | 45.49°C ± 0.23°C      |
| 4. Mic On + Camera On (Recording)     | 45.18°C ± 0.31°C      |

**CPU의 경우와 거의 비슷한 양상을 보인다.**

## 그외 측정값

<details>
<summary>CPU/GPU 소비 전력</summary>

![CPU_Power](https://github.com/user-attachments/assets/70c61ba6-6fdf-40b2-a48d-376a05c8a509)

| 상태                          | CPU 소비 전력                 |
|-------------------------------|------------------------|
| WebRTC Off (Baseline)         | 0.03W ± 0.05W         |
| Mic On + Camera Off           | 0.07W ± 0.07W         |
| Mic On + Camera On (Not Recording) | 0.55W ± 0.14W         |
| Mic On + Camera On (Recording)     | 0.60W ± 0.09W         |

    
![GPU_Power](https://github.com/user-attachments/assets/ce5598b9-4c6a-443b-850a-e28c33c95689)
    
| 상태                          | GPU 소비 전력                 |
|-------------------------------|------------------------|
| WebRTC Off (Baseline)         | 0.04W ± 0.01W         |
| Mic On + Camera Off           | 0.04W ± 0.01W         |
| Mic On + Camera On (Not Recording) | 0.14W ± 0.01W         |
| Mic On + Camera On (Recording)     | 0.14W ± 0.01W         |

</details>

<details>
<summary>CPU/GPU 점유율 측정</summary>

![E-CPU_Usage](https://github.com/user-attachments/assets/35906a85-6025-4fc3-b2e6-1c188854022a)

| 상태                          | E-CPU 점유율           |
|-------------------------------|------------------------|
| WebRTC Off (Baseline)         | 0.025% ± 0.021%       |
| Mic On + Camera Off           | 0.074% ± 0.031%       |
| Mic On + Camera On (Not Recording) | 0.094% ± 0.036%       |
| Mic On + Camera On (Recording)     | 0.088% ± 0.026%       |
    
![P-CPU_Usage](https://github.com/user-attachments/assets/c21b9c18-34d2-41b6-a7c0-1f4b316e5bb2)

| 상태                          | P-CPU 점유율           |
|-------------------------------|------------------------|
| WebRTC Off (Baseline)         | 0.002% ± 0.006%       |
| Mic On + Camera Off           | 0.002% ± 0.007%       |
| Mic On + Camera On (Not Recording) | 0.069% ± 0.013%       |
| Mic On + Camera On (Recording)     | 0.074% ± 0.010%       |

![GPU](https://github.com/user-attachments/assets/1a692bf9-e1d5-45da-a31d-26c6f0f45375)

| 상태                          | GPU 점유율             |
|-------------------------------|------------------------|
| WebRTC Off (Baseline)         | 0.013% ± 0.007%       |
| Mic On + Camera Off           | 0.013% ± 0.007%       |
| Mic On + Camera On (Not Recording) | 0.118% ± 0.008%       |
| Mic On + Camera On (Recording)     | 0.117% ± 0.007%       |

</details>


