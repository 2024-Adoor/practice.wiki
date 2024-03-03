- [Interaction SDK Overview](https://developer.oculus.com/documentation/unity/unity-isdk-interaction-sdk-overview/)
- [Getting Started with Interaction SDK](https://developer.oculus.com/documentation/unity/unity-isdk-getting-started/)

### Comprehensive Rig - ISDK를 쓰기 위한 버전의 Rig?

두 가지가 있는데, **OVRCameraRigInteraction**는 카메라 리그와 OVRInteractionComprehensive를 모두 포함하며 권장되는 옵션이고, 나머지 **OVRInteractionComprehensive**는 이미 카메라가 있는 경우에 사용한다고 한다.

### Controllers as Hands
🔗 _이 부분은 [Set up Controllers as Hands](https://developer.oculus.com/documentation/unity/unity-isdk-getting-started/#controllers-as-hands)를 바탕으로 합니다._
> 컨트롤러가 손(controllers as hands라고도 함) 역할을 하도록 원하지 않는 한 이 섹션은 선택 사항입니다. 컨트롤러가 손 역할을 하면 앱에서 컨트롤러를 사용할 수 있지만 손으로 ​​표시됩니다. 이는 손의 몰입도 향상과 진동 및 물리적 피드백과 같은 컨트롤러의 이점을 결합합니다.

> 1. 프로젝트에서 OVRControllerHands를 검색하세요.
> 2. 검색 결과에서 OVRControllerHands 프리팹을 계층 구조의 OVRInteraction으로 드래그합니다.

~~_(OVRInteraction이 어디에 있는지 확인하지 못함.)_~~ OVRCameraRigInteraction > OVRCameraRig > OVRInteractionComprehensive를 지칭하는 듯함

### QuickActions로 인터랙션 추가하기 
[Add an Interaction with QuickActions](https://developer.oculus.com/documentation/unity/unity-isdk-quick-actions/)

> QuickActions는 씬에 일부 인터랙션을 자동으로 추가하는 v62 이상에서 사용할 수 있는 기능입니다. 이는 기존 씬 오브젝트와 카메라 리그에 변경 사항을 적용할 수 있는 마우스 오른쪽 버튼 클릭 마법사 세트의 형태를 취합니다. QuickActions는 프로젝트에 인터랙션을 추가하는 데 권장되는 방법입니다. 현재 QuickActions는 잡기<sup>grab</sup>, 멀리 잡기<sup>distance grab</sup>, 광선<sup>ray</sup>, 누르기<sup>poke</sup> 인터랙션을 추가할 수 있습니다. 다른 인터랙션을 추가하려면 사이드바의 튜토리얼 섹션을 참조하세요. 

<img src="https://github.com/2024-Adoor/practice/assets/127279030/76af89f6-48ff-4e97-a440-52bc90b10ca7" width="700">

> 해당 인터랙션에 필요한 컴포넌트는 카메라 리그와 GameObject에 자동으로 추가됩니다. <br>
> <img src="https://scontent-lax3-2.xx.fbcdn.net/v/t39.2365-6/426564950_1438844843712690_6617558242525136023_n.png?_nc_cat=101&ccb=1-7&_nc_sid=e280be&_nc_ohc=bT5mTOlkDSMAX9oUl_v&_nc_ht=scontent-lax3-2.xx&oh=00_AfB-hbMhjdmz2JLSjZRYBFMMRTVpsMDQ6Jzk404gPszWFA&oe=65FE8C22" width="300"> <br>
> 자동으로 추가된 GameObject들.



