**Meta XR Simulator로 기기 없이 조작 시뮬레이션하기**

참고: [Meta XR Simulator Introduction](https://developer.oculus.com/documentation/unity/xrsim-intro/)

## 설치
### 유니티 에셋 스토어에서 설치(권장)
1. [Meta XR Simulator on Unity Asset Store](https://assetstore.unity.com/packages/tools/integration/meta-xr-simulator-266732)에서 내 에셋에 추가하기
2. 유니티 패키지 관리자에서 내 에셋으로 필터링하고 Meta XR Simulator를 찾아 설치
<img src="https://github.com/2024-Adoor/practice/assets/127279030/6a80a9c7-55de-45b3-83a4-5fa00fcab174" width="800">


### 수동 설치
1. 패키지 다운로드: [여기](https://npm.developer.oculus.com/-/web/detail/com.meta.xr.simulator)에서 오른쪽 구름 버튼을 눌러 다운로드


<img src="https://github.com/2024-Adoor/practice/assets/127279030/9589a7bb-0697-4c7c-b85f-7cc6cfcaf9ac" width="300">

2. 유니티 패키지 관리자에서 `타르볼에서 패키지 추가…`로 다운로드한 패키지 추가

<img src="https://github.com/2024-Adoor/practice/assets/127279030/dcbd9313-c01f-47d6-8015-4bf91eeff822" width="600">

3. 메뉴에서 `Oculus > Meta XR Simulator > 활성화`로 시뮬레이터 활성화

이제 플레이하면 Meta XR Simulator 창이 같이 실행되어 실제 기기 없이도 조작을 시뮬레이션 할 수 있게 된다.

조작법 바인딩은 실행했을 때 나타나는 메뉴에서 확인할 수 있다.

## 패스스루 시뮬레이션
참고: [Meta XR Simulator Passthrough Scenes](https://developer.oculus.com/documentation/unity/xrsim-heroscenes)

<img src="https://github.com/2024-Adoor/practice/assets/127279030/03f7bda3-70d2-4f81-9b84-786e91e48981" width="800">

여기서 이미 존재하는 세 개 중 하나를 시뮬레이션 할 수 있다.

## 기타
- [Use Scene Recorder in Meta XR Simulator](https://developer.oculus.com/documentation/unity/xrsim-scene-recorder)
<br>퀘스트에서 직접 방을 기록한 데이터를 통해 시뮬레이터에서 배경으로 활용할수 있다는것 같습니다.
- [XRSim Recorder JSON Format](https://developer.oculus.com/documentation/unity/xrsim-recorder-json)
<br>직접 JSON으로 공간 데이터를 건들 수 있다고도 합니다.


