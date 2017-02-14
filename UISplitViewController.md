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
가로 레귤러(Horizontally Regular) 환경에서 스플릿뷰컨트롤러는 가능할 때마다 뷰컨트롤러를 나란히 배치합니다.
가로 컴팩트(Horizontally compact) 환경에서 스플릿뷰컨트롤러는 처음에는 주 뷰컨트롤러를 표시하고, 필요에 따라 보조 뷰컨트롤러를 푸시/팝하는 네비게이션 컨트롤러와 같은 역할을 합니다. 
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
예를 들어, 스플릿뷰컨트롤러는 가로 컴팩트(Horizontally compact) 환경에서 자식 뷰컨트롤러를 나란히 표시 할 수 없습니다.

표 1은 사용 가능한 디스플레이 모드를 나열하고 뷰컨트롤러가 화면 상에 배열되는 방법을 설명합니다. 
또한, 표에는 지정된 디스플레이 모드를 요청하는 데 사용하는 상수가 나열되어 있습니다.

표 1

| 모드 | 설명 |
|---|---|
| 나란히 | 두 뷰컨트롤러는 동시에 화면에 표시됩니다. 주 뷰컨트롤러는 왼쪽에 표시되며 일반적으로 보조 뷰컨트롤러보다 좁습니다. [preferredPrimaryColumnWidthFraction](https://developer.apple.com/reference/uikit/uisplitviewcontroller/1623183-preferredprimarycolumnwidthfract) 속성을 사용하여 주 뷰컨트롤러의 너비를 조정할 수 있습니다.<br />이 표시 모드는 [isCollapsed](https://developer.apple.com/reference/uikit/uisplitviewcontroller/1623185-iscollapsed) 속성이 참일 때 적용되지 않습니다. 축소된 인터페이스에서는 한 번에 하나의 뷰컨트롤러만 볼 수 있습니다.<br />이 모드는 [allVisible](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdisplaymode/1623190-allvisible) 상수로 표시됩니다. |
| 숨김 | 보조 뷰컨트롤러가 화면에 표시되고 주 뷰컨트롤러가 화면에서 사라집니다.<br />주 컨트롤러를 표시하려면 모달로 표시하거나 표시 모드를 변경해야합니다.<br />이 모드는 [primaryHidden](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdisplaymode/1623205-primaryhidden) 상수로 표시됩니다. |
| 오버레이 | 보조 뷰컨트롤러는 화면 상에 있으며 주 뷰컨트롤러는 그 위에 레이어되어 있습니다.<br />이 모드에서 주 뷰컨트롤러는 보조 뷰컨트롤러를 부분적으로 가립니다.<br />이 모드는 [primaryOverlay](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdisplaymode/1623195-primaryoverlay) 상수로 표시됩니다. |

선호하는 디스플레이 모드를 설정하면, 스플릿뷰컨트롤러가 자체적으로 업데이트되고 실제 디스플레이 모드를 [displayMode](https://developer.apple.com/reference/uikit/uisplitviewcontroller/1623194-displaymode) 속성에 반영합니다.
원하는 디스플레이 모드를 언제든지 변경할 수 있으며, 스플릿뷰컨트롤러가 그에 따라 자동으로 조정됩니다. 
스플릿뷰컨트롤러는 또한 사용자가 스와이프를 사용하여 표시 모드를 변경할 수있는 제스처레코그나이져를 내장하고 있습니다. 
[presentWithGesture](https://developer.apple.com/reference/uikit/uisplitviewcontroller/1623171-presentswithgesture) 속성을 거짓으로 설정하여이 제스처레코그나이져를 표시하지 않을 수 있습니다.

[displayModeButtonItem](https://developer.apple.com/reference/uikit/uisplitviewcontroller/1623196-displaymodebuttonitem) 메서드는 앱의 사용자 인터페이스에 통합 할 수있는 표시 모드를 변경하기위한 특수 막대 버튼 항목을 반환합니다. 
스플릿뷰컨트롤러는 이 항목의 동작 및 모양을 관리합니다. 인터페이스의 해당 네비게이션바나 툴바에 추가하면됩니다. 
탭하면, 현재 디스플레이 모드를 스플릿뷰컨트롤러의 위임의 [targetDisplayModeForAction(in:)](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdelegate/1623192-targetdisplaymodeforaction) 메서드에 의해 지정된 모드로 변경하라는 작업을 보냅니다. 
자동 표시 모드를 지정하면 (또는 위임 메서드를 전혀 구현하지 않은 경우) 스플릿뷰컨트롤러가 현재 사이즈 클래스(Size class)에 적합한 동작을 구현하게됩니다. 
예를 들어 세로 방향의 iPad에서는 분할보기 컨트롤러가 숨김 모드와 오버레이 모드를 전환합니다. 
제스처 기반 작업은 위임 메서드를 사용하여 사용할 디스플레이 모드를 결정합니다.

## 스플릿뷰 인터페이스에서 자식 뷰컨트롤러 변경

스플릿뷰 인터페이스를 설계 할 때는 변경되지 않는 주 뷰컨트롤러와 보조 뷰컨트롤러를 설치하는 것이 가장 좋습니다.
일반적인 기술은 두 위치에 네비게이션 컨트롤러를 설치한 다음 필요에 따라 새 콘텐츠를 푸시하고 팝하는 것입니다. 
이러한 유형의 앵커 뷰 컨트롤러를 사용하면 콘텐츠에 집중하는 것이 쉬워지고 스플릿뷰컨트롤러가 전체 인터페이스에 기본 동작을 적용 할 수 있습니다.

주/보조 뷰컨트롤러를 변경해야 하는 경우 [show(_:sender:)](https://developer.apple.com/reference/uikit/uisplitviewcontroller/1623199-show) 및 [showDetailViewController(_:sender:)](https://developer.apple.com/reference/uikit/uisplitviewcontroller/1623182-showdetailviewcontroller) 메소드를 사용하는 것이 좋습니다. 
`viewControllers` 속성을 직접 수정하는 대신 이러한 메서드를 사용하면 스플릿뷰컨트롤러가 현재 표시 모드 및 사이즈 클래스(Size class)에 가장 적합한 방식으로 지정된 뷰컨트롤러를 표시 할 수 있습니다. 
스플릿뷰컨트롤러는 보다 직관적인 방식으로 인터페이스를 조정하는 방법을 알고 있습니다. 
심지어 뷰컨트롤러를 제공하기 위해 다른 컨테이너 뷰컨트롤러(예:네비게이션 컨트롤러)와도 작동합니다. 
예를 들어 주 뷰컨트롤러가 네비게이션 컨트롤러인 소형(Compact) 환경에서 `showDetailViewController(_:sender:)` 호출은 보조 뷰컨트롤러를 대체하지 않습니다. 
대신 주 네비게이션 컨트롤러는 뷰컨트롤러를 네비게이션 스택에 푸시합니다.

## 스플릿뷰 인터페이스 축소 및 확장

스플릿뷰컨트롤러는 사이즈 클래스가 가로 및 세로로 전환할 때 축소 및 확장 전환을 수행합니다.
이러한 전환 중에 스플릿뷰컨트롤러는 자식 뷰컨트롤러를 표시하는 방법을 변경합니다.
가로 레귤러에서 가로 컴팩트로 변경하는 경우, 스플릿뷰컨트롤러는 하나의 뷰컨트롤러를 다른 뷰컨트롤러로 축소합니다. 
가로 컴팩트에서 가로 레귤러로 되돌아오면, 인터페이스가 다시 확장되어 표시 모드에 따라 자식보기 컨트롤러 중 하나 또는 둘 모두가 표시됩니다.

축소된 인터페이스로 전환 할 때, 스플릿뷰컨트롤러는 위임과 함께 전환을 관리합니다.
축소 전환이 끝나면, 스플릿뷰컨트롤러는 일반적으로 주 뷰컨트롤러의 콘텐츠만 표시합니다.
위임에서 [primaryViewController(forCollapsing:)](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdelegate/1623197-primaryviewcontroller) 메서드를 구현하여이 동작을 변경할 수 있습니다.
이 방법을 사용하여 보조 뷰컨트롤러 또는 전혀 다른 뷰컨트롤러(가로 컴팩트 환경에서 더 잘 표시되는 컨트롤러)를 지정할 수 있습니다.
뷰컨트롤러 및 뷰 계층을 추가로 조정하려는 경우 위임에서 [splitViewController(_:collapseSecondary:onto:)](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdelegate/1623184-splitviewcontroller) 메서드를 구현할 수도 있습니다.

확장 프로세스는 위임에게 어떤 뷰컨트롤러가 주 뷰컨트롤러가 되는지 지정하고, 위임에게 전환 자체를 수행할 기회를 제공하도록 요청하여 축소 프로세스를 되돌립니다.
스플릿뷰 인터페이스를 축소하기 위한 위임 메소드를 구현하는 경우 해당 인터페이스를 확장하기 위해 [primaryViewController(forExpanding :)](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdelegate/1623188-primaryviewcontroller) 및 [splitViewController(_:separateSecondaryFrom:)](splitViewController(_:separateSecondaryFrom:)) 메소드도 구현해야 합니다.
메소드를 구현하지 않으면 스플릿뷰 컨트롤러가 제공하는 기본 동작에 따라 축소 및 확장 전환을 처리합니다.

축소와 확장 전환을 관리하는데 사용하는 메서드에 대한 자세한 내용은 [UISplitViewControllerDelegate](https://developer.apple.com/reference/uikit/uisplitviewcontrollerdelegate)를 참조하십시오.

## 자식 뷰컨트롤러에 대한 메시지 전달

스플릿뷰컨트롤러는 응용 프로그램의 윈도우와 자식 뷰컨트롤러 사이에 삽입됩니다.
결과적으로 자식 뷰컨트롤러에 대한 모든 메시지는 스플릿뷰컨트롤러를 통과하여야 합니다.
이는 일번적으로 예상대로 작동하며, 메시지의 흐름은 상대적으로 직관적이여야 합니다.
예를 들어, 뷰의 표시 및 사라짐 메시지는 해당 자식 뷰 컨트롤러가 실제로 화면에 나타날 때만 보내집니다.

## 상태 보존

iOS 6 이상에서, 스플릿뷰컨트롤러의 [restorationIdentifier](https://developer.apple.com/reference/uikit/uiviewcontroller/1621499-restorationidentifier) 속성에 값을 할당하면 고유한 유효한 복원 식별자가 있는 자식 뷰컨트롤러가 보존됩니다.
다음 실행주기 동안 스플릿뷰컨트롤러는 보존된 뷰컨트롤러를 이전 상태로 복원합니다.
스플릿뷰컨트롤러의 자식 뷰컨트롤러는 동일한 복원 식별자를 사용할 수 있습니다.
스플릿뷰컨트롤러는 각 하위의 복구 경로가 고유한지 확인하기 위해 추가 정보를 자동으로 저장합니다.

상태 보존 및 복원 작동 방식에 대한 자세한 내용은 [iOS 용 앱 프로그래밍 가이드](https://developer.apple.com/library/content/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Introduction/Introduction.html#//apple_ref/doc/uid/TP40007072)를 참조하십시오.