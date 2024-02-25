◼️[깃허브 리포지토리 링크](https://github.com/oculus-samples/Unity-TheWorldBeyond)

## NOTE
### 볼륨과 플레인 스위치
[VolumeAndPlaneSwitcher.cs#L81-L92](https://github.com/oculus-samples/Unity-TheWorldBeyond/blob/eb932108fb58088be9e39cc23c8f0dda360cd99a/Assets/Oculus/SampleFramework/Usage/SceneManager/Scripts/VolumeAndPlaneSwitcher.cs#L81-L92)

```csharp
            Debug.Log($"IN Plane Position {transform.position}, Dimensions: {plane.Dimensions}");
            // This object is a plane, but we want a volume instead.
            GetVolumeFromTopPlane(
              transform,
              plane.Dimensions,
              transform.position.y,
              out position,
              out rotation,
              out localScale);
            Debug.Log($"OUT Volume Position {position}, Dimensions: {localScale}");
            ReplaceAnchor(volumePrefab, position, rotation, localScale);
            break;
```
[[Scene API]]에서 봤던 것처럼 2D 경계 박스를 가진 앵커를 충돌 처리를 위해 볼륨으로 바꾸기도 하는 것 같다. 

### 오클루전
> **[Passthrough Pet](https://github.com/oculus-samples/Unity-TheWorldBeyond?tab=readme-ov-file#passthrough-pet)** <br>
> 증강된 펫 행동을 탐색해보고 싶다면 여기에서 시작해볼 수 있습니다. 이 예제는 Scene 요소를 가리는 역할을 하는 콜라이더로 제공하므로 Oppy는 설득력 있게 가구 뒤로 렌더링되며 가구를 피합니다. Oppy가 걸을 수 있도록 NavMesh가 생성되고 오른쪽 컨트롤러의 검지 버튼을 누르면 Oppy가 탐색할 타겟이 설정됩니다. Unity의 내비게이션 시스템에 대한 자세한 내용은 Unity의 [문서](https://docs.unity3d.com/kr/2022.3/Manual/nav-NavigationSystem.html)에서 확인해볼 수 있습니다.

<sup>원문에서는 유니티 문서 링크가 안 열린다.</sup>

이 게임에 등장하는 캐릭터(Oopy)에는 오클루전이 적용되어 있다고 한다. [[Scene API]]를 통해 각 가구 뒤에 숨는 것만 처리하고 [[Depth API]]는 쓰지 않는듯...?