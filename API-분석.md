# Scene
# Passthrough

관련 공식 문서 링크:
- [Passthrough API Overview](https://developer.oculus.com/documentation/unity/unity-passthrough/)
- [Get Started with Passthrough
](https://developer.oculus.com/documentation/unity/unity-passthrough-gs/)
### 사용하기 위해 유니티 프로젝트에서 할 일
🔗 _이 부분은 [Configure Unity Project](https://developer.oculus.com/documentation/unity/unity-passthrough-gs/#configure-unity-project)을 바탕으로 합니다._
1. OVRCameraRig의 인스펙터에서...
   1. OVRManager 컴포넌트 > Quest Features > General > Passthroguh Support에서 Required 또는 Supported 선택 <br> <img src="https://github.com/2024-Adoor/practice/assets/127279030/3484b192-6bb8-46e7-913d-66c2ac1abc7f" width="300">
   2. Insight Passthrough에서 Enable Passthrough 활성화 <br> (나중에 C# 스크립트를 통해 패스스루를 initialize하려면 `OVRManager.isInsightPassthroughEnabled`를 이용 가능) <br> <img src="https://github.com/2024-Adoor/practice/assets/127279030/29ddcdf9-538e-484d-abd7-1d01f592a1ad" width="300">
   3. 컴포넌트 추가 > **OVRPassthroughLayer** 스크립트를 추가
   4. OVRPassthroughLayer에서 Projection Surface 설정을 선택하여 패스스루 렌더링이 자동 환경 Depth 재구성`Reconsturcted`을 사용할지, 아니면 사용자 정의 표면`User Defiend`을 사용할지 정합니다. _(무슨말?)_
2. > 다음에 수행할 작업은 원하는 패스스루 유형에 따라 다릅니다.

   가상 콘텐츠 위에 패스스루를 그리려면 Placement를 `Overlay`로, 아래에 그리려면 `Underlay`로 설정. 여러 레이어가 있는 경우 Composition Depth 설정을 사용하여 레이어 간의 순서를 정의한다. Composition Depth가 작은 레이어는 우선 순위가 더 높으며 값이 더 큰 레이어보다 앞에 나타난다. 
   <br> <img src="https://github.com/2024-Adoor/practice/assets/127279030/1823c812-e4ff-4afc-aa42-4af722183ecc" width="400">

> 패스스루를 더 많이 실험하려면 먼저 기본적인 [Basic Passthrough Tutorial](https://developer.oculus.com/documentation/unity/unity-passthrough-tutorial/) 또는 [Basic Passthrough Tutorial with Building Blocks](https://developer.oculus.com/documentation/unity/unity-passthrough-tutorial-with-blocks/)를 수행하세요. 그런 다음 이 문서 내의 패스스루 샘플을 확인할 수 있습니다. 고급 쇼케이스 프로젝트를 보려면 GitHub 리포지토리를 참조하세요. Unity-Discover 및 Unity-TheWorldBeyord 프로젝트는 모두 Passthrough를 사용합니다.
