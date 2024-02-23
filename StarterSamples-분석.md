# CustomController
커스텀 컨트롤러가 보이고 버튼 눌릴때 애니메이션되는 걸 보여주는 샘플 같다.
# Passthrough
🔗 [Passthrough Samples Overview](https://developer.oculus.com/documentation/unity/unity-sf-passthrough/)
## Passthrough Multiple-Feature Scene
📂`.\Assets\StarterSamples\Usage\Passthrough.unity`
## Augmented Objects Scene
📂`.\Assets\StarterSamples\Usage\Passthrough\Scenes\AugmentedObject.unity`
## Lighting Scene
📂`.\Assets\StarterSamples\Usage\Passthrough\Scenes\Lighting.unity`

## Overlay Passthrough Scene

📂`.\Assets\StarterSamples\Usage\Passthrough\Scenes\OverlayPassthrough.unity` <br>
🔗 [Passthrough Overlay Sample](https://developer.oculus.com/documentation/unity/unity-sf-passthrough-overlay-passthrough/)

오른쪽 조이스틱으로 패스스루의 투명도를 조절하는 샘플

문서의 Details에서는 이 샘플은 단순히 OVRPassthroughLayer를 Overlay로 설정했다고 하며 대안으로는 Edge Rendering을 켤 수 있다고 하는데(Unity 위에 렌더링 된다고 함), 무슨 의미가 있는지 잘 모르겠다.

__주요 코드__ 
```csharp
// OverlayPassthrough.cs
void Update()
    {
        if (OVRInput.GetDown(OVRInput.Button.One, OVRInput.Controller.RTouch))
        {
            passthroughLayer.hidden = !passthroughLayer.hidden;
        }

        float thumbstickX = OVRInput.Get(OVRInput.Axis2D.PrimaryThumbstick, OVRInput.Controller.RTouch).x;
        passthroughLayer.textureOpacity = thumbstickX * 0.5f + 0.5f;
    }
```


## Passthrough Hands Scene
📂`.\Assets\StarterSamples\Usage\Passthrough\Scenes\PassthroughHands.unity`
## Passthrough Style Scene
📂`.\Assets\StarterSamples\Usage\Passthrough\Scenes\PassthroughStyles.unity`
## Selective Passthrough Scene
📂`.\Assets\StarterSamples\Usage\Passthrough\Scenes\SelectivePassthrough.unity`
## Surface Projected Passthrough Scene
📂`.\Assets\StarterSamples\Usage\Passthrough\Scenes\SurfaceProjectedPassthrough.unity`


# Scene 

🔗 [Unity Scene Samples Overview](https://developer.oculus.com/documentation/unity/unity-scene-samples-overview/)

## Scene Manager Scene

📂`.\Assets\StarterSamples\Usage\SceneManager.unity`

## Bouncing Ball Scene

📂`.\Assets\StarterSamples\Usage\SceneManager\Scenes\BouncingBall.unity`

## Virtual Furniture Scene

📂`.\Assets\StarterSamples\Usage\SceneManager\Scenes\VirtualFurniture.unity`

## Custom Scene Manager Scene

📂`.\Assets\StarterSamples\Usage\SceneManager\Scenes\CustomSceneManager.unity`

# _문제가 있는 샘플_

샘플을 실행하면 이상한 로딩 모래시계가 뜨거나 화면이 깨진다. 확인해 보니 ArrayIndexOutOfRange 예외가 발생 중, 안에서 어떻게 돌아가는진 모르겠지만 Bones 배열이 0개인 상황인데 []로 접근하는 경우가 있다. 그냥 예외처리만 추가해봤는데 이래도 되는진 모르겠지만 눈에 띄는 문제는 없어 보이니 임시방편으로 쓰자...

**수정 방법**
1. ***Assets/StarterSamples/Usage/Passthrough/Scenes/Lighting.unity*** 
<br> <img src="https://github.com/2024-Adoor/practice/assets/127279030/93ac71e5-77cb-4620-9b4f-fd0883acf271" width="600"> <br>
`FlashlightController.cs`의 `void AlignWithHand(OVRHand hand, OVRSkeleton skeleton)` 148번째 줄 추가
2. ***Assets/StarterSamples/Usage/Passthrough/Scenes/PassthroughHands.unity***
<br> <img src="https://github.com/2024-Adoor/practice/assets/127279030/652d146b-3ad9-4d31-9240-0e406c97cb17" width="600"> <br>
`HandMeshUI.cs`의 `void Update()` 53번째 줄 추가 <br>
<br> <img src="https://github.com/2024-Adoor/practice/assets/127279030/7ca33b0e-59c8-48db-bb0c-1b68c72992c7" width="600"> <br>
`HandMeshMask.cs`의 `void CreateHandMesh()` 144번째 줄 추가