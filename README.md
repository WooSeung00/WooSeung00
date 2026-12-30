# 👋 Hi, I'm WooSeung00!

**Robotics · Computer Vision · AI**

컴퓨터 비전과 딥러닝을 활용해 로봇의 물체 인식과 작업 제어 기능을 개발합니다.<br>
시뮬레이션에서 학습 데이터를 생성하고, 모델의 인식 결과를 ROS 2로 로봇 제어에 연동했습니다. 실물 협동로봇으로는 충돌 복구와 물체 전달 동작을 검증했습니다.

## 🚀 Featured Projects

### 랩퍼(Labper) | 협동로봇을 이용한 시약 배합 자동화

**2026 · D-2 팀(4인) · 팀장(PM) · 예외 처리 및 혼합통 전달 초기 구현·검증**

- 개발 일정과 역할 분담을 조율하고, 팀원들과 두산 M0609의 정량 투입·혼합·전달 동작을 하나의 공정으로 통합
- Modbus TCP로 RG2 그리퍼의 파지 상태와 폭을 읽어 용기 누락을 감지하고 공정 시작을 차단
- 충돌 정지 후 작업자가 확인하면 중단된 동작부터 재개하도록 구현. 실물 로봇 혼합 시험에서 **정지 4회를 거쳐 26단계 완료**
- 로봇 손목의 수직 힘 변화로 작업자가 혼합통을 받쳐 드는 시점을 판단. **모의 시험 160회 통과** 후 실물 로봇으로 전달 동작 검증

[팀 저장소](https://github.com/kswoo02/Labper) · [시연 영상](https://github.com/kswoo02/Labper#-시연-영상-60초) · [개발 기록 및 시험 결과](https://github.com/kswoo02/Labper/blob/main/docs/임승우_개발기록.md)

### Smart Lab | 검체 분류·이송 자동화

**2026 · 4인 팀 프로젝트 · 객체 탐지 담당**

- Isaac Sim Replicator로 랙의 각도와 위치를 바꿔 가며 학습 이미지 **864장**과 검증 이미지 **360장** 생성
- YOLO11n으로 랙과 튜브를 두 단계로 검출하고 OpenCV로 랙 회전각 추정
- 검증 이미지 144장에서 모델 5종을 비교해 YOLO11n AABB + OpenCV 채택. 회전각 오차 P95 **0.10°** 기록(OBB 후보 최저 2.85°)
- 랙의 12개 슬롯별로 튜브 색상과 빈자리를 판정하고 ROS 2로 로봇 제어기에 전달

[팀 저장소](https://github.com/kyhak98-cell/lab_ws) · [시연 영상](https://github.com/kyhak98-cell/lab_ws#최종-통합-시연-영상) · [객체 탐지 개발 기록과 코드](https://github.com/kyhak98-cell/lab_ws/blob/main/ai/specimen_detection/development/README.md)

### HearAI | 실시간 수어·음성 감정 융합 번역

**2025 · 3인 팀 프로젝트 · 2학기 팀장 · 음성 감정 분석 및 모델 통합**

- 2학기 개발 일정과 역할 분담을 조율하고 기술 선정과 캡스톤디자인 최종 발표를 담당
- 화자 100명의 음성 10,351건을 화자별로 나눠 7가지 감정을 분류하는 CNN-GRU 모델 개발
- CNN-GRU 모델은 **테스트 정확도 68.51%**, 어텐션을 추가한 개선 모델은 같은 테스트 세트에서 **테스트 정확도 87.9%** 기록
- HandBridge 웹 채팅에서 Whisper가 받아쓴 문장에 ONNX 모델의 감정 분석 결과를 함께 표시하도록 팀원과 통합
- 별도 경량화 실험에서 GRU와 Linear 계층에 동적 INT8 양자화를 적용해 PyTorch 가중치를 **15.71 MiB에서 4.64 MiB로 축소**

[1학기 저장소](https://github.com/2025HearAI/System) · [2학기 저장소](https://github.com/2025HearAIFall) · [음성 감정 분석 개발 기록](https://github.com/2025HearAIFall/System) · [웹 통합 코드](https://github.com/2025HearAIFall/Model_pipeline)

## 🏆 Awards

**동아대학교 SW중심대학사업 2025년 FairDay(졸업작품전) 장려상**  
HearAI · 실시간 수어·음성 감정 융합 번역 시스템

## 🛠️ Tech Stack

<table>
  <tr>
    <td><strong>Language</strong></td>
    <td><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white"></td>
  </tr>
  <tr>
    <td><strong>Robotics</strong></td>
    <td><img alt="ROS 2" src="https://img.shields.io/badge/ROS_2-22314E?style=flat-square&amp;logo=ros&amp;logoColor=white"> <img alt="Modbus TCP" src="https://img.shields.io/badge/Modbus_TCP-23665B?style=flat-square"> <img alt="RViz" src="https://img.shields.io/badge/RViz-285A82?style=flat-square"></td>
  </tr>
  <tr>
    <td><strong>Simulation</strong></td>
    <td><img alt="Isaac Sim" src="https://img.shields.io/badge/Isaac_Sim-477B09?style=flat-square&amp;logo=nvidia&amp;logoColor=white"> <img alt="Replicator" src="https://img.shields.io/badge/Replicator-477B09?style=flat-square&amp;logo=nvidia&amp;logoColor=white"></td>
  </tr>
  <tr>
    <td><strong>Computer Vision</strong></td>
    <td><img alt="YOLO" src="https://img.shields.io/badge/YOLO-4338CA?style=flat-square&amp;logo=yolo&amp;logoColor=white"> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&amp;logo=opencv&amp;logoColor=white"></td>
  </tr>
  <tr>
    <td><strong>Deep Learning</strong></td>
    <td><img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-C83E25?style=flat-square&amp;logo=pytorch&amp;logoColor=white"> <img alt="ONNX" src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&amp;logo=onnx&amp;logoColor=white"> <img alt="ONNX Runtime" src="https://img.shields.io/badge/ONNX_Runtime-374151?style=flat-square&amp;logo=onnx&amp;logoColor=white"></td>
  </tr>
  <tr>
    <td><strong>Speech Processing</strong></td>
    <td><img alt="Librosa" src="https://img.shields.io/badge/Librosa-B45309?style=flat-square"> <img alt="Whisper" src="https://img.shields.io/badge/Whisper-412991?style=flat-square"></td>
  </tr>
  <tr>
    <td><strong>Development Tools</strong></td>
    <td><img alt="Git" src="https://img.shields.io/badge/Git-C34225?style=flat-square&amp;logo=git&amp;logoColor=white"> <img alt="GitHub" src="https://img.shields.io/badge/GitHub-343941?style=flat-square&amp;logo=github&amp;logoColor=white"> <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&amp;logo=linux&amp;logoColor=black"> <img alt="VS Code" src="https://img.shields.io/badge/VS_Code-007ACC?style=flat-square"></td>
  </tr>
</table>

## 📫 Contact

<dlatmddn5584@naver.com>
