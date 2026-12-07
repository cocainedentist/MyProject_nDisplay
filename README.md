# UE5 nDisplay Immersive Room
 
언리얼 엔진 5.6의 nDisplay로 정면, 왼쪽, 오른쪽, 천장 네 면에 화면을 띄우는 몰입형 공간(CAVE) 실습입니다.
하나의 가상 공간을 네 개의 화면으로 나눠 렌더링하고, 각 면에 영상 소스를 재생하는 것까지 구성했습니다.
 
<!-- 결과 영상이나 사진을 여기에 넣기 -->
 
## 개요
 
| 항목 | 내용 |
| --- | --- |
| 엔진 | Unreal Engine 5.6 |
| 사용 기능 | nDisplay, Switchboard, Level Sequencer, Media Plate, Movie Render Queue |
| 작업일 | 2025.11.05 |
 
## 구성
 
### nDisplay 클러스터 (`Content/NDC/NDC_251105`)
 
| 노드 | 뷰포트 | 화면 위치 |
| --- | --- | --- |
| Node_0 | VP_Front | 정면 |
| Node_1 | VP_Left | 왼쪽 |
| Node_2 | VP_Right | 오른쪽 |
| Node_3 | VP_Ceiling | 천장 |
 
- 클러스터 노드 4개에 뷰포트를 하나씩 배정
- 각 뷰포트는 실제 공간의 벽과 천장 위치에 맞춘 Screen 메시를 기준으로 원근 투영
- 실행할 때는 Switchboard로 클러스터 노드를 한 번에 실행
 
### 콘텐츠
 
- **영상 재생**: 네 면에 Media Plate를 하나씩 배치하고(`MediaPlate_F`, `_L`, `_R`, `_C`), 시퀀스(`Seq_MediaPlate`)로 각 면의 영상을 동시에 재생
- **3D 공간**: Megascans 지형 텍스처(눈, 모래, 바위)와 얼음 방 메시로 만든 장면
- **카메라 연출**: Cine Camera와 시퀀스(`Seq_251105`)로 카메라 이동
- **뷰포트별 렌더링**: Movie Render Queue로 뷰포트마다 따로 렌더링한 시퀀스(`Seq_251105_nDisplayLit_VP_*`)
 
### 참고용 설정
 
`Content/ExampleConfigs`에는 언리얼에서 제공하는 nDisplay 예제 설정(곡면 LED 월, CAVE, 듀얼 모니터, EasyBlend 등)이 들어 있습니다.
 
## 폴더 구조
 
```
Content
├── NDC              # nDisplay 설정, 시퀀스
├── Maps             # Main (메인 장면), Lvl_Test
├── ExampleConfigs   # nDisplay 예제 설정
└── Fab/Megascans    # 지형 텍스처
```
 
## 실행 방법
 
1. 언리얼 엔진 5.6 설치
2. `MyProject_nDisplay.uproject` 실행 후 `Content/Maps/Main` 열기
3. 에디터에서 확인할 때는 nDisplay Root Actor(`NDC_251105`)를 선택하고 **Preview** 활성화
4. 실제 화면 출력은 Switchboard에서 nDisplay 설정을 불러와 노드별로 실행
   - 클러스터 노드의 Host 주소를 실행할 PC 환경에 맞게 바꿔야 합니다.
 
## 사용한 에셋
 
- Megascans (Fab): Fresh Windswept Snow, Rippled Sand, Icelandic Rock Cliff
- nDisplay 예제 설정: Unreal Engine 기본 제공
 
