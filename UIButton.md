[< Readme](https://github.com/kksoo0131/CreateSelectMap#readme)

# UIButton

UIButton 들의 상위클래스

# Code Summary

<details>


## Field

- OnClick
  - Button의 기능을 등록할 Action

## Method

- OnClicked()
  - Button 컴포넌트에 연결하여 사용할 메서드
  - OnClick?.Invoke()로 event에 연결된 메서드 들을 실행시킨다.

</details>

# Code

<details>

```cs
using System;

[Serializable]
public class UIButton : UIBase
{
    public event Action OnClick;

    public void OnClicked()
    {
        OnClick?.Invoke();
    }
}

```

</details>