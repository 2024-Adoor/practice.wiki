인터랙션 SDK의 개념 **Active State**에 대한 정리.
# NOTE
# 공식 문서 번역
## Active State 개요
🔗 _이 부분은 [Active State Overview](https://developer.oculus.com/documentation/unity/unity-isdk-active-state/)를 바탕으로 합니다._

당신의 손이 큐브를 잡고 있는지 또는 컨트롤러가 활성화되어 있는지 알고 싶다고 상상해보십시오. Active State 컴포넌트는 이러한 일이 일어나면 알려줍니다. Active State 컴포넌는 GameObject나 다른 컴포넌트를 관찰하고 규칙 집합을 사용하여 이를 해석하고 true 또는 false를 반환합니다. Active State 컴포넌트는 자신이 가진 내부 논리나 Active State 컴포넌트의 속성에 정의된 규칙을 사용하여 최종 값을 결정할 것입니다. 여러 Active State를 연결함으로서 상호 작용 간의 충돌을 방지하고, 포즈를 감지하고, 필요하지 않은 경우 상호 작용을 비활성화할 수 있습니다. Active State를 사용하는 방법을 알아보려면 [Use Active State](https://developer.oculus.com/documentation/unity/unity-isdk-use-active-state)를 참고하세요. 사전 구축된 씬에서 커스텀 포즈를 감지하는 Active State를 보려면 [DebugGesture feature scene](https://developer.oculus.com/documentation/unity/unity-isdk-feature-scenes/)를 참고하세요.

### 관련 주제
- Active State를 사용하는 방법을 알아보려면 [Use Active State](https://developer.oculus.com/documentation/unity/unity-isdk-use-active-state)를 참고하세요.
- Active State를 사용하여 커스텀 손 포즈를 구축하려면 [Build a Custom Hand Pose](https://developer.oculus.com/documentation/unity/unity-isdk-building-hand-pose-recognizer/)를 참고하세요.

## Active State 사용하기
🔗 _이 부분은 [Use Active State](https://developer.oculus.com/documentation/unity/unity-isdk-use-active-state)를 바탕으로 합니다._

이 튜토리얼에서는 두 가지 시나리오에서 [Active State](https://developer.oculus.com/documentation/unity/unity-isdk-active-state/)를 사용하는 방법을 알아봅니다. 시나리오는 순서대로 완료해는 것이 좋습니다. Active State는 컴포넌트의 프로퍼티를 관찰하고 해석하여 불리언으로 노출합니다. 손이나 컨트롤러, GameObject, 인터랙터와 같은 요소들의 Active State를 확인할 수 있습니다. 시나리오는 다음과 같습니다.

- [Check State of One Element](https://developer.oculus.com/documentation/unity/unity-isdk-use-active-state#check-state-one-element)
- [Check State of Multiple Elements](https://developer.oculus.com/documentation/unity/unity-isdk-use-active-state#check-state-multiple-elements)

### 한 요소의 상태 확인하기

어떤 요소의 상태를 확인하려면, 그에 상응하는 **...Active State** 구성 요소를 사용하세요. 예를 들어 손은 [HandActiveState](https://developer.oculus.com/reference/unity/latest/class_oculus_interaction_hand_active_state)를 사용하고, GameObject는 [GameObjectActiveState](https://developer.oculus.com/reference/unity/latest/)를 사용합니다. class_oculus_interaction_game_object_active_state), 인터랙터는 [InteractorActiveState](https://developer.oculus.com/reference/unity/latest/class_oculus_interaction_interactor_active_state)를 사용합니다. 이 시나리오에서는 왼손에 대해 잡기 인터랙터의 상태를 확인합니다.

1. **HandGrabExamples** 씬을 엽니다.
2. Hierarchy에서, 활성 상태를 시각적으로 표시해줄 **Cube** GameObject를 만니다.
3. 큐브를 씬의 잡을 수 있는 오브젝트와 상호 작용하는 도중에 볼 수 있는 아무 데로 위치시킵니다.
4. Hierarchy에서 Cube를 선택합니다.
5. Inspector에서 Grab 인터랙터의 상태를 추적하는 **Interactor Active State** 컴포넌트를 추가합니다.
6. 해당 컴포넌트에서 **Interactor** 프로퍼티를 OVRCameraRig > OVRInteraction > OVRHands > LeftHand > HandInteractorsLeft > HandGrabInteractor로 설정합니다.
7. 이 튜토리얼에서는 손이 잡는 시기의 감지만 필요할 것이므로 **Property** 프로퍼티를 **Is Selecting**으로 설정합니다.
8. 활성 상태가 변경되는 시점을 확인할 수 있도록 **Active State Debug Visual** 컴포넌트를 추가합니다.
9. 해당 컴포넌트에서 **Active State**와 **Target** 프로퍼티를 **Cube** GameObject로 설정합니다.
10. 빌드하고 씬을 실행합니다. <br> 씬의 아무 아이템을 잡아보면 왼손이 active state를 활성화시켜 큐브가 녹색으로 빛나게 합니다.

### 여러 요소의 상태 확인하기

이 시나리오에서는 왼손뿐만 아니라 양손의 active state를 확인하여 이전 시나리오에 추가합니다. 요소 그룹의 상태를 확인하기 위해서는 **Active State Group** 컴포넌트를 사용합니다. **Active State Group**에서는 개별 요소가 평가된 다음 불리언 연산자를 사용하여 그룹이 평가되어 true 또는 false인 최종 값을 반환합니다. 

1. 이전 시나리오에서 수정된 **HandGrabExample**s 씬을 엽니다.
2. Hierarchy에서 **Cube**를 선택합니다.
3. Inspector에서 두 번째 **Interactor Active State** 컴포넌트를 추가합니다.
4. 해당 컴포넌트에서 Interactor 프로퍼티를 OVRCameraRig > OVRInteraction > OVRHands > RightHand > HandInteractorsRight > HandGrabInteractor로 설정합니다.
5. 손이 잡는 시점를 감지하기 위해 **Property** 프로퍼티를 **Is Selecting**으로 설정하세요.
6. **Active State Group** 컴포넌트를 추가합니다.
7. 해당 컴포넌트에서 **Active States** 리스트에 요소 두 개를 추가합니다.
8. 요소를 두 개의 각 **Interactor Active State** 컴포넌트로 설정합니다.
9. 양손 모두 Active State를 활성화시킬 수 있도록 **Logic Operator** 프로퍼티를 **OR**로 설정합니다.
10. **Active State Debug Visual** 컴포넌에서 **Active State** 프로퍼티를 **Active State Group** 컴포넌트로 설정합니다. 이로 인해 큐브는 **Active State Group**의 최종 상태를 모니터링하고 표시하게 됩니다.
11. 빌드하고 씬을 실행합니다. <br> 한 손이나 양손으로 씬의 아무 아이템을 잡아보면 손이 active state를 활성화시켜 큐브가 녹색으로 빛나게 합니다.

### 관련 주제
- active state의 개념에 대해 알아보려면 [Active State Overview](https://developer.oculus.com/documentation/unity/unity-isdk-active-state/)를 참고하세요.
- 어떻게 포즈가 감지되는 지 이해하려면 [Hand Pose Detection](https://developer.oculus.com/documentation/unity/unity-isdk-hand-pose-Detection/)를 참고하세요.
- 커스텀 손 포즈를 만드는 방법을 알아보려면 [Build a Custom Hand Pose](https://developer.oculus.com/documentation/unity/unity-isdk-building-hand-pose-recognizer/)를 참고하세요.