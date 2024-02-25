## 주요 개념<br>
**Scene Model** - 사용자의 공간 모델 <br>
**Scene Anchors** - 공간에 있는 물체(벽, 천장, 가구 등)의 정보를 보유함, Space Setup에 의해 생성됨, 시스템이 관리 <br>
**Spatial Anchors** - 우리 프로그램에 의해 생성된 정보 <br>
**Space Setup** - Scene Model을 캡처하는 프로세스, 퀘스트에서 플레이 공간 인식하는거

애플리케이션은 Spatial Anchors만 만들수 있지만 Scene Anchor도 쿼리할 수는 있다.

## Scene Anchors가 가질 수 있는 컴포넌트
🔗 _이 부분은 [What components can Scene Anchors have?](https://developer.oculus.com/documentation/unity/unity-scene-build-mixed-reality/#what-components-can-scene-anchors-have)을 바탕으로 합니다._
- **Locatable** 
  > 이 앵커를 추적할 수 있음을 시스템에 알려줍니다. 활성화되면 앱은 앵커의 포즈 정보를 지속적으로 조회할 수 있습니다. 앵커의 수명에 따른 추적 정확도 차이로 인해 이는 달라질 수 있습니다.
- **RoomLayout**
  >  벽, 천장 및 바닥을 구성하는 앵커에 대한 참조가 포함되어 있습니다.
- **AnchorContainer**
  > 자식 앵커 리스트에 대한 참조가 포함되어 있습니다.
- **Bounded2D** 및 **Bounded3D**
  > 앵커의 치수에 대한 정보를 제공합니다. dimension을 캡처하는 `size` 프로퍼티와, Locatable 컴포넌트에 의해 정의된 앵커의 원점과  2D/3D 바운딩 박스의 원점간의 차이를 나타내는 `offset` 프로퍼티가 있습니다.
- **TriangleMesh**
  > 앵커를 위해 색인화된 삼각형 메시를 제공합니다.
- **SemanticClassification**
  > 앵커를 여러 가지 분류로 분류합니다.

> Storable 컴포넌트와 Sharable 컴포넌트는 모두 Spatial Anchors에만 적용됩니다.

## 보통의 Scene Anchors
🔗 _이 부분은 [Common Scene Anchors](https://developer.oculus.com/documentation/unity/unity-scene-build-mixed-reality/#common-scene-anchors)을 바탕으로 합니다._

> 방에 대한 Scene Anchors는 천장, 벽, 바닥을 참조하는 **RoomLayout** 컴포넌트,  방의 모든 Scene Anchor를 들고 있는 **AnchorContainer** 컴포넌트를 가집니다.

> 2D 요소(예: 벽, 천장, 바닥, 창문, 벽면 아트)에 대한 Scene Anchor는 Scene Anchor의 위치를 가져오는 **Locatable** 컴포넌트, 라벨링을 위한 **Semantic Classification** 컴포넌트, 경계 박스 치수를 위한 **Boundary2D** 컴포넌트를 가집니다.

> 3D 전용 Scene Anchor(예: 선반, 스크린, 화분 등)에는 2D Scene Anchor의 **Bounded2D**와 비슷하게 대신 **Bounded3D** 컴포넌트가 있습니다.

> 어떤 Scene Anchor들은 2D인 동시에 3D(예: 테이블, 소파)인데, 여기서 3D 컴포넌트는 경계 볼륨을 나타내고 2D 컴포넌트는 관심 영역에 해당합니다. 이러한 앵커들은 2D 앵커와 유사하지만 **Bounded3D** 컴포넌트도 포함합니다.

## NOTE

<img src="https://github.com/2024-Adoor/practice/assets/127279030/bcf6d81c-5560-425a-89a8-a2272b1f2a7d" width="400">

Space Setup 할 때 설정할 수 있는 오브젝트들이 목록으로 나타나는 것을 확인한 모습. 해당 가구에 대해 설정된 Scene Anchors가 생성되는 것 같다.


[[Building Blocks]]에서 Room Model을 추가하면 OVRSceneManager와 OVRSceneModelLoader가 부착된 게임오브젝트가 나오는데, 이 두 스크립트가 Scene과 관련된 기본적인 건 다 해주는 것 같다. Bouncing Ball Tutorial을 따라할 때 이 두 컴포넌트를 추가하는 것 말고는 외부에서 추가로 해야 하는 것이 없었다.

공식 문서의 [Unity Custom Scene Manager Sample](https://developer.oculus.com/documentation/unity/unity-scene-sample-customscenemanager/)에 따르면 [OVRAnchor API](https://developer.oculus.com/documentation/unity/unity-scene-ovranchor/)에 대해 잘 알면 커스텀 Scene Manager를 직접 만들 수도 있다고 한다. 어디에 필요한지는 잘 모르겠다.