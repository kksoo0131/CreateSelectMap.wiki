[< Readme](https://github.com/kksoo0131/CreateSelectMap#readme)

# RunEventSO

도망치는 이벤트의 구현부 EventFuncSO를 상속받는다

# Code Summary

<details>

## Field

- useMp
  - 도망치는데 사용될 마나를 정해줘야함

## Method

- OnUse()
  - GameManager를 통해서 플레이어의 마나를 useMp만큼 소모시킨다.

</details>

# Code

<details>

```cs
using UnityEngine;

[CreateAssetMenu(fileName = "RunEvent", menuName = "Data/EventFuncData/RunEvent", order = 3)]
public class RunEventSO : EventFuncSO
{
    public int useMp;
    public override void OnUse()
    {
        GameManager.Instance.player.CurrentStat.Mp -= useMp;
        UIManager.Instance.CloseUI();
    }
}

```

</details>