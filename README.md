# 👋 Hi, I'm WooSeung00!

**AI · Computer Vision · Robotics**

협동로봇의 작업 공정을 자동화하고, 컴퓨터 비전과 음성 처리 모델을 로봇 제어와 실시간 번역에 활용합니다.

## 🚀 Featured Projects

### 랩퍼(Labper) | 협동로봇을 이용한 시약 배합 자동화

**2026 · D-2 팀(4인) · 팀장(PM) · 예외 처리 및 혼합통 전달 담당**

- 팀원들과 함께 두산 M0609 협동로봇의 정량 투입·혼합·전달 동작을 하나의 공정으로 통합
- Modbus TCP로 RG2 그리퍼의 파지 상태와 폭을 읽어 컵과 혼합통을 확인하고, 용기가 없으면 작업자 확인 후 누락된 위치만 재검사
- 제어기가 충돌을 감지해 로봇을 멈추면 웹과 HMI에 대기 사유를 알리고, 작업자 승인 후 ROS 2 서비스로 복구해 중단된 단계부터 재시도
- 로봇 손목의 수직 힘 변화를 측정해 작업자가 혼합통 무게의 **50% 이상**을 **0.6초** 동안 받쳐 들면 그리퍼를 열도록 구현 (최소 지지력 3 N)

[팀 저장소](https://github.com/kswoo02/R_D2) · [용기 확인 및 재검사](https://github.com/kswoo02/R_D2/blob/main/labper/src/labper/labper/full_test.py#L219-L266) · [충돌 복구](https://github.com/kswoo02/R_D2/blob/main/labper/src/labper/labper/collision.py) · [혼합통 전달](https://github.com/kswoo02/R_D2/blob/main/labper/src/labper/labper/handover.py)

### Smart Lab | 검체 분류·이송 자동화

**2026 · 4인 팀 프로젝트 · 객체 탐지 담당**

- YOLO11n으로 랙과 튜브를 2단계로 검출하고 OpenCV로 랙 회전각 추정
- 검증 이미지 144장에서 모델을 비교해 회전각 오차 P95 **0.10°**를 기록한 AABB + OpenCV 조합 채택
- 12개 슬롯의 상태를 판정하고 결과를 ROS 2 기반 로봇 제어에 연동

[팀 저장소](https://github.com/kyhak98-cell/lab_ws) · [객체 탐지 개발 기록과 코드](https://github.com/kyhak98-cell/lab_ws/blob/main/ai/specimen_detection/development/README.md)

### HearAI | 실시간 수어·음성 감정 융합 번역

**2025 · 3인 팀 프로젝트 · 2학기 팀장 (Team Lead) · 음성 감정 분석 담당**

- 2학기 일정 관리, 역할 분담 및 기술 선정 주도
- CNN-GRU 기반 음성 감정 분석 모델을 개발해 분류 정확도 **68.5%** 달성
- 모델을 ONNX로 변환하고 모바일 환경에서 실시간 추론이 가능하도록 최적화
- 캡스톤디자인 최종 발표 담당 · 팀 **교내 장려상 수상**

[1학기 저장소](https://github.com/2025HearAI/System) · [2학기 프로젝트](https://github.com/2025HearAIFall)

## 🏆 Awards

**2025 소프트웨어중심대학 캡스톤디자인 교내 장려상**  
HearAI · 실시간 수어·음성 감정 융합 번역 시스템

## 🛠️ Tech Stack

<table>
  <tr>
    <td><strong>Language</strong></td>
    <td><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white"></td>
  </tr>
  <tr>
    <td><strong>AI &amp; Deep Learning</strong></td>
    <td><img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-C83E25?style=flat-square&amp;logo=pytorch&amp;logoColor=white"> <img alt="ONNX" src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&amp;logo=onnx&amp;logoColor=white"> <img alt="ONNX Runtime" src="https://img.shields.io/badge/ONNX_Runtime-374151?style=flat-square&amp;logo=onnx&amp;logoColor=white"></td>
  </tr>
  <tr>
    <td><strong>Computer Vision</strong></td>
    <td><img alt="YOLO11n" src="https://img.shields.io/badge/YOLO11n-4338CA?style=flat-square&amp;logo=yolo&amp;logoColor=white"> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&amp;logo=opencv&amp;logoColor=white"></td>
  </tr>
  <tr>
    <td><strong>Speech Processing</strong></td>
    <td><img alt="Librosa" src="https://img.shields.io/badge/Librosa-B45309?style=flat-square"> <img alt="Whisper" src="https://img.shields.io/badge/Whisper-412991?style=flat-square"></td>
  </tr>
  <tr>
    <td><strong>Robotics &amp; Simulation</strong></td>
    <td><img alt="ROS 2" src="https://img.shields.io/badge/ROS_2-22314E?style=flat-square&amp;logo=ros&amp;logoColor=white"> <img alt="Modbus TCP" src="https://img.shields.io/badge/Modbus_TCP-23665B?style=flat-square"> <img alt="Isaac Sim" src="https://img.shields.io/badge/Isaac_Sim-477B09?style=flat-square&amp;logo=nvidia&amp;logoColor=white"> <img alt="Replicator" src="https://img.shields.io/badge/Replicator-477B09?style=flat-square&amp;logo=nvidia&amp;logoColor=white"></td>
  </tr>
  <tr>
    <td><strong>Development Tools</strong></td>
    <td><img alt="Git" src="https://img.shields.io/badge/Git-C34225?style=flat-square&amp;logo=git&amp;logoColor=white"> <img alt="GitHub" src="https://img.shields.io/badge/GitHub-343941?style=flat-square&amp;logo=github&amp;logoColor=white"> <img alt="VS Code" src="https://img.shields.io/badge/VS_Code-007ACC?style=flat-square"></td>
  </tr>
</table>

## 📫 Contact

<dlatmddn5584@naver.com>
