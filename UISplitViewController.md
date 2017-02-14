# [UISplitViewController](https://developer.apple.com/reference/uikit/uisplitviewcontroller)

UISplitViewController 클래스는 마스터-디테일 인터페이스를 표현하는 컨테이너 뷰컨트롤러입니다.
마스터-디테일 인터페이스란, 주 뷰컨트롤러(마스터)의 변화가 보조 뷰컨트롤러(디테일)의 변화을 가져옵니다.
두 뷰컨트롤러는 나란히 배치될 수 있고, 한번에 모두 보거나 부분적으로 다른 것을 숨길 수 있습니다.
iOS 8 이후부터 UISplitViewController 클래스는 모든 디바이스에서 사용할 수 있습니다.
이번 버전에서는 iPad 에서만 가능합니다.

## 개요

사용자 인터페이스를 만들때, 스플릿뷰컨트롤러는 일반적으로 앱 윈도우의 루트 뷰컨트롤러입니다.
스플릿뷰컨틀러는 고유한 모양을 가지고 있지 않습니다.
대부분의 모양은 설치된 자식 뷰컨트롤러에 의해 정의됩니다.
인터페이스 빌더를 사용하거나, [viewControllers](https://developer.apple.com/reference/uikit/uisplitviewcontroller/1623181-viewcontrollers) 속성을 코드에서 지정하여 자식 뷰컨트롤러를 설정할 수 있습니다.
커스텀 된 뷰컨트롤러나 네비게이션 컨트롤러와 같은 컨테이너 뷰컨트롤러도 자식 뷰컨트롤러가 될 수 있습니다.

>
Note
---
네비게이션 스텍에 스플릿뷰컨트롤러를 푸쉬할 수는 없습니다. 
스플릿뷰컨트롤러를 다른 컨테이너 뷰컨트롤러의 자식으로 넣는게 가능할지라도, 이는 대부분의 케이스에서 권장되지 않습니다.
스플릿뷰컨트롤러는 보통 윈도우의 루트뷰컨트롤러로 설정됩니다.
인터페이스 구현 방법에 대한 팁과 안내는 [iOS 휴먼 인터페이스 가이드 라인](https://developer.apple.com/ios/human-interface-guidelines/)을 참조하십시오.
>

스플릿뷰컨트롤러는 사용 가능한 공간을 기준으로 하위 뷰 컨트롤러의 배열을 결정합니다.
수평적 레귤러(Horizontally Regular) 환경에서 스플릿뷰컨트롤러는 가능할 때마다 뷰컨트롤러를 나란히 배치합니다.
수평적 컴팩트(Horizontally compact) 환경에서 스플릿뷰컨트롤러는 처음에는 주 뷰컨트롤러를 표시하고, 필요에 따라 보조 뷰컨트롤러를 푸시/팝하는 네비게이션 컨트롤러와 같은 역할을 합니다. 
또한 [splitDirectionMode](https://developer.apple.com/reference/uikit/uisplitviewcontroller/1623170-preferreddisplaymode) 속성에 값을 할당하여, 특정 정렬을 선호하도록 스플릿뷰컨트롤러에 요청할 수 있습니다.

화면에 표시 될 때 스플릿뷰컨트롤러는 [Delegation](https://developer.apple.com/library/content/documentation/General/Conceptual/DevPedia-CocoaCore/Delegation.html#//apple_ref/doc/uid/TP40008195-CH14) 객체와 함께 작동하여 자식 뷰컨트롤러의 프레젠테이션을 관리합니다. 
위임은 [UISplitViewControllerDelegate](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdelegate) 프로토콜을 채택하는 사용자가 제공하는 객체입니다. 
변경 사항이 발생하면 해당 프로토콜의 메소드를 사용하여 스플릿뷰 인터페이스의 동작을 사용자 정의하십시오. 
프로토콜 메서드에 대한 자세한 내용은 [UISplitViewControllerDelegate](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdelegate)를 참조하십시오.

## 스플릿뷰 인터페이스의 모양 구성

스플릿뷰컨트롤러의 시각적 구성은 현재 표시 모드로 제어됩니다. 
디스플레이 모드를 직접 설정하지 마십시오. 
대신 [preferredDisplayMode](https://developer.apple.com/reference/uikit/uisplitviewcontroller/1623170-preferreddisplaymode) 속성을 사용하여 간접적으로 설정합니다. 
스플릿뷰컨트롤러는 지정한 디스플레이 모드를 준수하기 위해 모든 노력을 기울이지만 공간 제약으로 인해 해당 모드를 시각적으로 수용하지 못할 수 있습니다. 
예를 들어, 스플릿뷰컨트롤러는 수평적 컴팩트(Horizontally compact) 환경에서 자식 뷰컨트롤러를 나란히 표시 할 수 없습니다.

표 1은 사용 가능한 디스플레이 모드를 나열하고 뷰컨트롤러가 화면 상에 배열되는 방법을 설명합니다. 
또한, 표에는 지정된 디스플레이 모드를 요청하는 데 사용하는 상수가 나열되어 있습니다.

표 1

| 모드 | 설명 |
|---|---|
| 나란히 | 두 뷰컨트롤러는 동시에 화면에 표시됩니다. 주 뷰컨트롤러는 왼쪽에 표시되며 일반적으로 보조 뷰컨트롤러보다 좁습니다. [preferredPrimaryColumnWidthFraction](https://developer.apple.com/reference/uikit/uisplitviewcontroller/1623183-preferredprimarycolumnwidthfract) 속성을 사용하여 주 뷰컨트롤러의 너비를 조정할 수 있습니다.<br />이 표시 모드는 [isCollapsed](https://developer.apple.com/reference/uikit/uisplitviewcontroller/1623185-iscollapsed) 속성이 참일 때 적용되지 않습니다. 축소된 인터페이스에서는 한 번에 하나의 뷰컨트롤러만 볼 수 있습니다.<br />이 모드는 [allVisible](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdisplaymode/1623190-allvisible) 상수로 표시됩니다. |
| 숨김 | 보조 뷰컨트롤러가 화면에 표시되고 주 뷰컨트롤러가 화면에서 사라집니다.<br />주 컨트롤러를 표시하려면 모달로 표시하거나 표시 모드를 변경해야합니다.<br />이 모드는 [primaryHidden](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdisplaymode/1623205-primaryhidden) 상수로 표시됩니다. |
| 오버레이 | 보조 뷰컨트롤러는 화면 상에 있으며 주 뷰컨트롤러는 그 위에 레이어되어 있습니다.<br />이 모드에서 주 뷰컨트롤러는 보조 뷰컨트롤러를 부분적으로 가립니다.<br />이 모드는 [primaryOverlay](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdisplaymode/1623195-primaryoverlay) 상수로 표시됩니다. |

