https://developer.oculus.com/documentation/unity/unity-mr-utility-kit-overview

Scene API 관련 기능을 더 편하게 쓰게 해준다는 것 같은데 아직은 무슨 의도로 분리해놓은지 잘 모르겠다.

MRUK 프리팹에 있는 Scene Loaded Event - [[Scene API]]를 사용할 때 보통 공간 정보를 불러올 때까지 기다려야 하므로 그런 경우에 이 이벤트를 구독할 수 있다. 본 키트의 다른 프리팹에서는 가끔 MRUKStart라는 컴포넌트가 달려 있는데 그것 또한 공간이 다 생길때까지 기다리기 위해 존재한다. 주의해야할 점은 만약 이러한 초기화에 순서가 중요한 것이 있다면 각 프리팹에 있어 순서를 결정할 수 없는 MRUKStart에 의존하지 말고 초기화하는 내용을 MRUK 프리팹에 있는 Scene Loaded Event로 옮기는 것이 좋다고 한다.

> [!NOTE]  
> MRUK 프리팹의 Room Prefabs에는 에셋에 이미 포함되어 있는 가상 룸을 참고하여 직접 자신만의 룸을 추가할 수 있다고 합니다. 전시 공간이 어느정도 확정되면, 룸 프리팹을 만든 뒤에 Room Index를 그걸로 설정해서 실제 전시 공간과 유사한 환경에서 테스트해볼 수 있을 것 같습니다.

# Overview
🔗 _이 부분은 [Features](https://developer.oculus.com/documentation/unity/unity-mr-utility-kit-overview#overview)를 바탕으로 합니다._

MR 유틸리티 키트는 공간 인식 앱을 구축할 때 필요한 일반적 작업을 수행하기 위해 [Scene API](https://developer.oculus.com/documentation/unity/unity-scene-overview/) 위에 풍부한 유틸리티 및 도구 세트를 제공합니다. 이를 통해 실제 세계에 대해 프로그래밍하기가 더 쉬워지고 개발자는 앱을 독특하게 만드는 요소에 집중할 수 있습니다.

우리가 제공하는 유틸리티는 크게 3가지 범주로 나뉩니다: 

### 씬 쿼리
- 빌트인 물리 엔진을 사용하지 않고 레이캐스트 쿼리하기.
- 바닥, 벽, 표면에서 유효한 스폰 위치 찾기.
- 레이캐스트를 사용하여 콘텐츠를 배치하기 위한 최적의 표면 위치를 찾기.
- 어떤 위치가 방 안에 있는지 확인하기.
- 방의 바운딩 박스 가져오기.
- 앵커 간의 부모/자식 관계 가져오기(예: 서로의 위에 쌓인 볼륨 또는 벽에 부착된 액자).

### 그래픽 도우미
- 텍스처를 모델의 크기에 따라 늘어나거나 변형되지 않도록 이음매 없이 래핑하여 벽을 렌더링합니다. 이는 혼합 현실 세계의 스킨 바꿔 입히기에 중요합니다.
- 실제 물체와 일치하는 방향, 크기, 비율의 다양한 옵션을 사용하여 실제 물체를 대체할 수 있도록 가상의 오브젝트와 가구를 쉽게 배치하게 해줍니다.
- 사용자를 안전하게 보호하기 위해 애플리케이션에 구현된 방 바운더리.

### 개발 도구
- 디버거를 사용하면 앵커를 시각적으로 검사하여 위치, 방향, 레이블 등을 얻을 수 있습니다.
- 애플리케이션이 다양한 환경에서 작동하는지 확인할 수 있도록 하는 30개의 테스트용 방 프리팹 선택지.






# Features

🔗 _이 부분은 [Features](https://developer.oculus.com/documentation/unity/unity-mr-utility-kit-overview#features)를 바탕으로 합니다._

MR 유틸리티 키트를 사용하는 방법에는 두 가지가 있습니다: 코드를 통한 엔지니어링, 또는 Unity Inspector 내 프리팹 도구의 매개변수 조정.

## 코드

> 엔지니어링할 때 주로 `MRUK`, `MRUKRoom`, `MRUKAnchor` 클래스를 다루게 될 것입니다. `MRUK`는 싱글톤 클래스이므로 장면에 `MRUK` 인스턴스는 하나만 있어야 합니다. 방 당 하나의 `MRUKRoom` 인스턴스가 있으며 모든 이 인스턴스들의 자식에는 `MRUKAnchor` 컴포넌트가 있습니다. 이 구조는 [OVRSceneManager](https://developer.oculus.com/documentation/unity/unity-scene-use-scene-anchors/)를 사용할 때의 `OVRSceneRoom` 및 `OVRSceneAnchor`와 유사합니다.

<sub>_아래는 공식 문서에 있는 명세 번역입니다._</sub>

### MRUK
- `LoadSceneFromDevice()`: 퀘스트 디바이스에서 씬 데이터를 로드합니다.
- `LoadSceneFromPrefab()`: 제공된 프리팹 중 하나 또는 당신의 씬을 로드합니다.
- `ClearScene()`: 씬 데이터 지우기
- `GetRooms()`: 현재 로드된 방의 리스트를 가져옵니다.
- `GetCurrentRoom()`: 사용자가 현재 위치한 방을 가져옵니다.

### MRUKRoom
- `GetRoomAnchors()`: 방의 모든 MRUKAnchor에 접근합니다(방 자체의 앵커는 포함하지 않음).
- `GetFloorAnchor()`: 바닥 MRUKAnchor에 접근합니다.
- `GetCeilingAnchor()`: 천장 MRUKAnchor에 접근합니다.
- `GetGlobalMeshAnchor()`: 글로벌 메시 MRUKAnchor에 접근합니다.
- `GetWallAnchors()`: 방의 모든 벽 MRUKAnchor에 접근합니다.
- `GetRoomOutline()`: 방의 아랫면 모서리 점을 시계 방향 순서로 가져옵니다(위에서 아래로 볼 때).
- `GetKeyWall()`: 방에서 뒤에 다른 방 모서리가 없는 가장 긴 벽을 가져옵니다(허용 오차 범위 내).
- `Raycast()/RaycastAll()`: 방의 앵커만을 대상으로 충돌 없이 레이캐스트; 충돌 순서는 보장되지 않음에 유의하세요.
- `GetBestPoseFromRaycast()`: 레이캐스트에서 추천 포즈를 가져옵니다. 컨트롤러로 AR 콘텐츠를 배치할 때 유용합니다.
- `IsPositionInRoom()`: 위치가 방 아웃라인 내인지 확인합니다.
- `GetRoomBounds()`: 매크로 기능을 위한 월드 정렬 바운딩 박스
- `GetFacingDirection()`: 볼륨에 대해, 가장 가까운 벽면의 방향에 따라 Y-forward 벡터(일 가능성이 높은)를 구합니다.
- `IsPositionInSceneVolume()`: 위치가 방의 아무 볼륨 내인지 확인합니다.
- `TryGetClosestSeatPose()`: 광선에서 모든 소파 오브젝트에서 가장 가까운 좌석 포즈를 반환합니다.
- `GetSeatPoses()`: 방의 모든 좌석 포즈를 반환합니다 (방에 소파 오브젝트가 없는 경우 0).
- `TryGetAnchorParent()`: 플랫 씬 계층구조(방과 앵커)가 있으므로, 논리적인 부모를 찾으려고 시도합니다. 예를 들어 문이 어느 벽에 붙어 있는지, 또는 볼륨이 다른 볼륨에 쌓여 있는지
- `TryGetAnchorChildren()`: 위와 비슷하지만 반대 관계의 경우
- `DoesRoomHave(): 방에 시맨틱 레이블이 있는 객체가 있는지 확인하기 위한 한 줄 액세스
- `TryGetClosestSurfacePosition()`: 주로 RoomGuardian 프리팹에 사용되며, 아무 씬 표면에서 가장 가까운 지점을 반환합니다.
- `FindLargestSurface()`: 사용 가능한 표면적이 가장 큰 앵커를 반환합니다.
- `GenerateRandomPositionInRoom()`: 볼륨 씬 오브젝트와 표면에 너무 가까운 점을 피하면서 방에 임의의 위치를 생성합니다.
- `GenerateRandomPositionOnSurface()`: 방의 아무 유효한 표면에 위치를 생성합니다.

### MRUKAnchor
- `Raycast()`: this 앵커에 대해 충돌 없는 레이캐스트
- `IsPositionInBoundary()`: 위치가 plane의 2D 경계 내에 있는지 확인합니다(오브젝트에 plane이 없는 경우 false).
- `GetDistanceToSurface()`: 한 점에서 이 앵커의 표면까지의 최단 거리를 구합니다.
- `GetClosestSurfacePosition()`: 앵커의 표면에서 주어진 점과 가장 가까운 위치를 구합니다.
- `GetAnchorCenter()`: 위치가 볼륨의 상단에 있기 때문에 Scene API 볼륨에서 transform.position을 사용하는 것은 올바르지 않습니다. 이것이 중심을 반환합니다.
- `GetAnchorSize()`: 볼륨을 우선으로 앵커의 Vector3 스케일을 가져옵니다. 일부 앵커에는 2D 및 3D 바운드가 모두 있으므로 특정한 스케일을 원하는 경우 참고하세요:
  - `PlaneRect.Value.size`: (Vector2를 반환합니다: 먼저 HasPlane이 참인지 확인하세요.)
  - `VolumeBounds.Value.size`: (Vector3를 반환합니다: 먼저 HasVolume이 참인지 확인하세요.)
- `AnchorLabels`: 이 앵커에 어떤 시맨틱 레이블이 있는지 파악하려면 이것을 쿼리하세요.
- `GetBoundsFaceCenters()` -> `Vector3`: 각 표면의 중심점(평면인 경우 1개, 볼륨인 경우 6개)을 가져옵니다.
- `IsPositionInVolume(Vector3 worldPosition, bool testVerticalBounds, float distanceBuffer = 0.0f)` -> `bool`: 위치가 이 볼륨 안에 있는지 테스트합니다.
- `HasLabel(string label)` -> `bool`: 앵커에 특정 시맨틱 레이블이 있는지 확인합니다.
- `GetLabelsAsEnum()` -> `SceneLabels`: 이 오브젝트의 모든 시맨틱 라벨을 가져옵니다.

패키지에서 직접 스크립트를 확인해 보면 공식 문서에 없는 함수도 보이니 실제로 사용할 때는 확인을 한 번 더 하기

