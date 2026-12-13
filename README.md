# 👋 Hi, I'm WooSeung00!

**AI · Computer Vision · Robotics**

컴퓨터 비전과 음성 처리 모델을 개발하고, 로봇 제어와 실시간 번역 시스템에 연결합니다.

## 🚀 Featured Projects

### Smart Lab | 검체 분류·이송 자동화

**2026 · 팀 프로젝트 · 객체 탐지 담당**

- YOLO11n으로 랙과 튜브를 차례로 검출하고, OpenCV로 랙의 회전각과 12개 슬롯의 상태를 판정했습니다.
- 검증 이미지 144장에서 랙 회전각 오차(P95)를 비교해 **YOLO11n AABB + OpenCV**를 채택했습니다. 이 조합의 오차는 **0.10°**, OBB 후보 중 최저값은 **2.85°**였습니다.
- 45° 회전한 랙에서 빨간 튜브 2개, 파란 튜브 2개, 빈 슬롯 8개를 실시간으로 구분하고 검출 결과를 ROS 2 기반 로봇 제어에 연동했습니다.

[팀 저장소](https://github.com/kyhak98-cell/lab_ws) · [객체 탐지 개발 기록과 코드](https://github.com/kyhak98-cell/lab_ws/blob/main/ai/specimen_detection/development/README.md)

### HearAI | 실시간 수어·음성 감정 융합 번역

**2025 · 팀 프로젝트 · 음성 감정 분석 담당**

- Librosa로 음성에서 MFCC 특징을 추출하고, PyTorch로 CNN-GRU 모델을 구현해 시간에 따른 감정 변화를 분석했습니다.
- **감정 분류 정확도 68.5%**를 기록했습니다. 모델을 ONNX로 변환하고 모바일 환경에 맞게 최적화해 실시간 번역 시스템에 통합했습니다.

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
    <td><img alt="ROS 2" src="https://img.shields.io/badge/ROS_2-22314E?style=flat-square&amp;logo=ros&amp;logoColor=white"> <img alt="Isaac Sim" src="https://img.shields.io/badge/Isaac_Sim-477B09?style=flat-square&amp;logo=nvidia&amp;logoColor=white"> <img alt="Replicator" src="https://img.shields.io/badge/Replicator-477B09?style=flat-square&amp;logo=nvidia&amp;logoColor=white"></td>
  </tr>
  <tr>
    <td><strong>Development Tools</strong></td>
    <td><img alt="Git" src="https://img.shields.io/badge/Git-C34225?style=flat-square&amp;logo=git&amp;logoColor=white"> <img alt="GitHub" src="https://img.shields.io/badge/GitHub-343941?style=flat-square&amp;logo=github&amp;logoColor=white"> <img alt="VS Code" src="https://img.shields.io/badge/VS_Code-007ACC?style=flat-square"></td>
  </tr>
</table>

## 📫 Contact

<dlatmddn5584@naver.com>
