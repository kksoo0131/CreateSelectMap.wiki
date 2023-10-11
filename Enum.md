[< Readme](https://github.com/kksoo0131/CreateSelectMap#readme)

# Enum

Enum 들을 한곳에서 관리하기 위한 스크립트 파일입니다.

# Code Summary

<details>

- UIName
  - UIManager로 관리할 UI들의 이름을 Enum으로 관리합니다

- EventType
  - 각각의 LocationInfo가 가질 EventType 입니다.

</details>

# Code

<details>

```cs
public enum UIName
{
    UIMap,
    UIButton,
    UIStartMenu,
    UIEventWindow,
}
public enum EventType
{
    Battle,
    Chest,
    Potion,
    Elite,
    EndPoint,
}
```

</details>