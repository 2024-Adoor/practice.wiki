◼️[깃허브 리포지토리 링크](https://github.com/oculus-samples/Unity-TheWorldBeyond)

## NOTE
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