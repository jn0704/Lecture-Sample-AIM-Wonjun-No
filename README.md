# Lecture-Sample-AIM-Wonjun-No
이 프로젝트는 '모빌리티 인공지능' 학부강의 시연을 위한 실습코드입니다.

# 실습자료
### `notebook/W12_object_tracking_trajectory_generation.ipynb`

이번 시범강의를 위한 실습코드입니다.

# 실습환경
| 항목 | 실습 환경 |
|---|---|
| 운영체제(OS) | Windows 10/11, macOS, Linux |
| 프로그래밍 언어 | Python 3.11 |
| 환경 관리 | Anaconda |
| 실행 도구 | Jupyter Notebook |
| 딥러닝 프레임워크 | PyTorch |
| 객체검출 모델 | YOLO11n |
| 외형 특징 추출 모델 | ResNet-18 |
| 객체추적 알고리즘 | Custom Tracker, ByteTrack |
| 연산 장치 | CPU |
| GPU | 필요 없음 |

# 사용 파이썬 라이브러리
numpy  
pandas  
matplotlib  
scipy  
opencv-python  
pillow  
torch  
torchvision  
ultralytics  
lap  
jupyter  

# 환경구성
conda create -n mobility_ai python=3.11  
conda activate mobility_ai  
pip install numpy pandas matplotlib scipy pillow jupyter  
pip install torch torchvision  
pip install "ultralytics==8.3.203" "lap>=0.5.12" "opencv-python<5"  
jupyter notebook
