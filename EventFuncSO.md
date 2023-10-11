[< Readme](https://github.com/kksoo0131/CreateSelectMap#readme)

# EventFuncSO

Event의 메서드들의 추상클래스

# Code Summary

<details>

- OnUse()
  - EventFuncSO를 상속받은 클래스들은 OnUse()메서드를 구현해야한다.
  - EventInfoSO에서 EventFuncSO를 상속받은 클래스들을 리스트로 관리한다.
  - UIEventWindow에서 UIButton에 OnUse메서드를 연결해서 버튼을 누르면 OnUse()메서드가 실행된다.

</details>

# Code

<details>

```cs
using UnityEngine;

public abstract class EventFuncSO : ScriptableObject
{
    public abstract void OnUse();
}


```

</details>