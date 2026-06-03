# oh-my-mac — 개발 핸드오프 (Handoff)

> 목표: macOS 상단 메뉴바의 아이콘을 숨기고, **메뉴바 아이콘 위에 마우스를 올린 채 트랙패드
> 횡스크롤**을 하면 숨겨진 앱들이 **circular queue 처럼 한 칸씩 점진적으로 펼쳐졌다 접혔다**
> 순환하도록 보여주는 Bartender 류 유틸리티.

이 문서만으로 **Mac 터미널에서 바로** 프로젝트를 만들고 빌드/실행할 수 있도록, 모든 파일의
전체 소스를 포함했다. (Xcode 불필요 — Swift Package Manager CLI 사용)

---

## 0. 사전 요구사항 (Mac)
- macOS 13(Ventura) 이상
- Swift toolchain: `xcode-select --install` 로 Command Line Tools 설치 (Xcode 앱 자체는 불필요)
- 확인: `swift --version` 동작하면 OK

> 참고: 현재 이 저장소를 클론한 클라우드 컨테이너는 Linux + Swift 미설치라 빌드/검증이 불가능했다.
> 아래 코드는 작성·검토만 되었고, **실제 빌드/실행 검증은 Mac 에서 최초로 진행**해야 한다.

---

## 1. 설계 개요

### 인터랙션 (확정)
- **점진적 펼침(progressive reveal)** — Dozer / Hidden Bar 와 동일한 "확장 구분선" 트릭.
- 횡스크롤 delta 를 누적해 구분선(separator) `NSStatusItem` 의 `length` 를 조절.
- 길이가 크면 그 **왼쪽** 아이콘들이 화면 밖으로 밀려 숨겨지고, 줄이면 한 칸씩 다시 드러난다.
- 끝에 도달하면 처음으로 **순환(wraparound)** → circular queue 느낌.

### 왜 이 방식인가 (macOS 제약)
- macOS 는 **다른 앱의 메뉴바 아이콘을 개별적으로 제어/재배치할 수 없다.**
- 그래서 Ice / Dozer / dwarvesf-hidden 모두 "내가 만든 status item 의 length 를 키워 왼쪽
  아이콘을 화면 밖으로 밀어낸다"는 트릭을 쓴다. 본 프로젝트도 이를 따른다.
- 스크롤 감지는 **우리 앱 프로세스로 전달되는** status item 영역의 scroll 이벤트를 local 모니터로
  잡으므로 **접근성(Accessibility) 권한이 필요 없다.**

### 구조 (SwiftPM, 3 타깃)
| 타깃 | 종류 | 플랫폼 | 역할 |
|------|------|--------|------|
| `MenuBarCore` | 라이브러리 (Foundation 전용) | 무관 | 순환 펼침 상태 머신 `RevealController`. 단위 테스트 가능 |
| `OhMyMac` | 실행 파일 (AppKit) | macOS | 메뉴바 에이전트 앱 |
| `MenuBarCoreTests` | 테스트 | 무관 | 순환/클램프/감도 로직 검증 |

핵심 로직(`MenuBarCore`)을 AppKit 과 분리했기 때문에 `swift test` 로 GUI 없이 검증 가능하다.

---

## 2. 디렉터리 구조

```
oh-my-mac/
├── Package.swift
├── README.md
├── .gitignore
├── Sources/
│   ├── MenuBarCore/
│   │   └── RevealController.swift
│   └── OhMyMac/
│       ├── main.swift
│       ├── AppDelegate.swift
│       └── StatusBarController.swift
└── Tests/
    └── MenuBarCoreTests/
        └── RevealControllerTests.swift
```

---

## 3. 전체 소스

### `Package.swift`
```swift
// swift-tools-version:5.9
import PackageDescription

let package = Package(
    name: "oh-my-mac",
    platforms: [.macOS(.v13)],
    targets: [
        .target(name: "MenuBarCore"),
        .executableTarget(
            name: "OhMyMac",
            dependencies: ["MenuBarCore"]
        ),
        .testTarget(
            name: "MenuBarCoreTests",
            dependencies: ["MenuBarCore"]
        ),
    ]
)
```

### `Sources/MenuBarCore/RevealController.swift`
```swift
import Foundation

/// 순환 펼침 동작 설정.
public struct RevealConfig {
    /// 숨김 영역의 최대 폭(px). separator 가 이 값일 때 "전부 숨김".
    /// 실사용 시, 본인이 숨기는 아이콘들의 총 가로폭에 가깝게 튜닝하면 자연스럽다.
    public var maxLength: Double
    /// 스크롤 deltaX → 펼침량 변환 계수 (감도).
    public var sensitivity: Double
    /// 끝에서 처음으로 순환할지 여부 (circular).
    public var wrap: Bool

    public init(maxLength: Double = 400, sensitivity: Double = 0.6, wrap: Bool = true) {
        self.maxLength = maxLength
        self.sensitivity = sensitivity
        self.wrap = wrap
    }
}

/// 횡스크롤 입력을 받아 "얼마나 펼쳤는지(revealAmount)"를 관리하는 상태 머신.
/// AppKit 비의존 → 단위 테스트 가능.
public final class RevealController {
    /// 0 = 전부 숨김, maxLength = 전부 표시. [0, maxLength] 범위.
    public private(set) var revealAmount: Double = 0
    public var config: RevealConfig

    public init(config: RevealConfig = RevealConfig()) {
        self.config = config
    }

    /// 횡스크롤 delta 를 누적 반영. 반환값 = 갱신된 revealAmount.
    @discardableResult
    public func advance(by deltaX: Double) -> Double {
        let span = config.maxLength
        guard span > 0 else { revealAmount = 0; return 0 }

        var next = revealAmount + deltaX * config.sensitivity
        if config.wrap {
            next = next.truncatingRemainder(dividingBy: span)
            if next < 0 { next += span }   // 음수 정규화 → [0, span)
        } else {
            next = min(max(next, 0), span)
        }
        revealAmount = next
        return revealAmount
    }

    public func reset()      { revealAmount = 0 }                 // 전부 숨김
    public func showAll()    { revealAmount = config.maxLength }  // 전부 표시
    public func hideAll()    { revealAmount = 0 }

    /// AppKit separator 에 적용할 실제 length.
    /// revealAmount 가 클수록(=많이 펼침) separator 는 짧아져 아이콘이 드러난다.
    public var separatorLength: Double {
        max(0, config.maxLength - revealAmount)
    }
}
```

### `Sources/OhMyMac/main.swift`
```swift
import AppKit

// Dock 아이콘/메뉴 없는 에이전트 앱 (LSUIElement 대체 — Info.plist 불필요).
let app = NSApplication.shared
let delegate = AppDelegate()
app.delegate = delegate
app.setActivationPolicy(.accessory)
app.run()
```

### `Sources/OhMyMac/AppDelegate.swift`
```swift
import AppKit

final class AppDelegate: NSObject, NSApplicationDelegate {
    private var statusBar: StatusBarController?

    func applicationDidFinishLaunching(_ notification: Notification) {
        statusBar = StatusBarController()
    }
}
```

### `Sources/OhMyMac/StatusBarController.swift`
```swift
import AppKit
import MenuBarCore

final class StatusBarController {
    private let statusBar = NSStatusBar.system
    private let separatorItem: NSStatusItem   // length 가 변하는 "확장 구분선"
    private let handleItem: NSStatusItem       // 항상 보이는 손잡이(스크롤 타깃 + 메뉴)
    private let reveal: RevealController
    private var scrollMonitor: Any?

    init() {
        reveal = RevealController(config: RevealConfig(maxLength: 400, sensitivity: 0.6, wrap: true))

        // 1) 확장 구분선: 처음엔 "전부 숨김" 상태.
        separatorItem = statusBar.statusItem(withLength: 0)
        separatorItem.autosaveName = "oh-my-mac.separator"   // 위치/순서 영구 저장
        separatorItem.button?.title = ""

        // 2) 손잡이: chevron 아이콘. 클릭 시 메뉴(전체표시/종료).
        handleItem = statusBar.statusItem(withLength: NSStatusItem.variableLength)
        handleItem.autosaveName = "oh-my-mac.handle"
        if let b = handleItem.button {
            b.image = NSImage(systemSymbolName: "chevron.left.2",
                              accessibilityDescription: "oh-my-mac")
            b.imagePosition = .imageOnly
        }
        handleItem.menu = makeMenu()

        applyLength(animated: false)
        installScrollMonitor()
    }

    deinit {
        if let m = scrollMonitor { NSEvent.removeMonitor(m) }
    }

    // MARK: 스크롤 감지 (접근성 권한 불필요)
    private func installScrollMonitor() {
        // local 모니터: 우리 앱으로 전달되는 이벤트만 관찰. status item 위 스크롤이 여기로 온다.
        scrollMonitor = NSEvent.addLocalMonitorForEvents(matching: .scrollWheel) { [weak self] event in
            guard let self else { return event }
            // 손잡이 또는 구분선의 status window 위에서 일어난 스크롤만 처리.
            let targets = [self.handleItem.button?.window, self.separatorItem.button?.window]
            guard let win = event.window, targets.contains(where: { $0 === win }) else {
                return event
            }

            let dx = event.hasPreciseScrollingDeltas ? event.scrollingDeltaX : event.deltaX
            let dy = event.hasPreciseScrollingDeltas ? event.scrollingDeltaY : event.deltaY
            guard abs(dx) > abs(dy) else { return event }   // 횡스크롤만

            self.reveal.advance(by: Double(dx))
            self.applyLength(animated: false)
            return nil   // 이벤트 소비 → 밑 콘텐츠가 스크롤되지 않음
        }
    }

    private func applyLength(animated: Bool) {
        // NSStatusItem.length 는 애니메이션 대상이 아니므로 직접 설정.
        separatorItem.length = CGFloat(reveal.separatorLength)
    }

    // MARK: 메뉴
    private func makeMenu() -> NSMenu {
        let menu = NSMenu()
        menu.addItem(withTitle: "전부 표시", action: #selector(showAll), keyEquivalent: "")
            .target = self
        menu.addItem(withTitle: "전부 숨김", action: #selector(hideAll), keyEquivalent: "")
            .target = self
        menu.addItem(.separator())
        menu.addItem(withTitle: "종료", action: #selector(quit), keyEquivalent: "q")
            .target = self
        return menu
    }

    @objc private func showAll() { reveal.showAll(); applyLength(animated: true) }
    @objc private func hideAll() { reveal.hideAll(); applyLength(animated: true) }
    @objc private func quit()    { NSApp.terminate(nil) }
}

private extension NSMenu {
    @discardableResult
    func addItem(withTitle t: String, action: Selector, keyEquivalent k: String) -> NSMenuItem {
        let item = NSMenuItem(title: t, action: action, keyEquivalent: k)
        addItem(item)
        return item
    }
}
```

### `Tests/MenuBarCoreTests/RevealControllerTests.swift`
```swift
import XCTest
@testable import MenuBarCore

final class RevealControllerTests: XCTestCase {
    func testClampWithoutWrap() {
        let c = RevealController(config: RevealConfig(maxLength: 100, sensitivity: 1, wrap: false))
        c.advance(by: -50)
        XCTAssertEqual(c.revealAmount, 0, accuracy: 1e-6)
        c.advance(by: 250)
        XCTAssertEqual(c.revealAmount, 100, accuracy: 1e-6)
    }

    func testWrapAround() {
        let c = RevealController(config: RevealConfig(maxLength: 100, sensitivity: 1, wrap: true))
        c.advance(by: 120)
        XCTAssertEqual(c.revealAmount, 20, accuracy: 1e-6)   // 100 넘어 순환
        c.advance(by: -40)
        XCTAssertEqual(c.revealAmount, 80, accuracy: 1e-6)   // 음수 방향도 순환
    }

    func testSensitivity() {
        let c = RevealController(config: RevealConfig(maxLength: 100, sensitivity: 2, wrap: false))
        c.advance(by: 10)
        XCTAssertEqual(c.revealAmount, 20, accuracy: 1e-6)
    }

    func testSeparatorLengthMapping() {
        let c = RevealController(config: RevealConfig(maxLength: 100, sensitivity: 1, wrap: false))
        XCTAssertEqual(c.separatorLength, 100, accuracy: 1e-6)  // revealAmount 0 → 전부 숨김
        c.advance(by: 100)
        XCTAssertEqual(c.separatorLength, 0, accuracy: 1e-6)    // 전부 표시
    }
}
```

### `.gitignore`
```
.build/
.swiftpm/
*.xcodeproj
DerivedData/
.DS_Store
```

### `README.md` (간단 버전)
```markdown
# oh-my-mac
메뉴바 아이콘을 숨기고 트랙패드 횡스크롤로 순환 탐색하는 macOS 유틸리티.

## 빌드 & 실행
    swift build
    swift run OhMyMac

## 사용법
1. 실행하면 메뉴바에 `«` 손잡이 아이콘이 생긴다.
2. `⌘` 를 누른 채 손잡이/구분선을 드래그해, 숨기고 싶은 아이콘들이 구분선 **왼쪽**에 오도록 배치.
3. 손잡이 위에 마우스를 올리고 두 손가락 **횡스크롤** → 왼쪽 아이콘이 한 칸씩 숨겨졌다/펼쳐졌다 순환.
4. 손잡이 클릭 → 전부 표시 / 전부 숨김 / 종료 메뉴.
```

---

## 4. 빌드 · 실행 · 검증 (Mac)

```bash
# 1) 핵심 로직 단위 테스트 (GUI 불필요, 가장 먼저 확인)
swift test

# 2) 컴파일
swift build

# 3) 실행 (메뉴바에 손잡이 아이콘 등장)
swift run OhMyMac
```

### 수동 검증 체크리스트
- [ ] `swift test` 통과 (순환/클램프/감도/length 매핑).
- [ ] `swift run OhMyMac` 시 메뉴바에 `«` 아이콘 표시.
- [ ] `⌘`-드래그로 구분선을 옮겨 숨길 아이콘을 그 왼쪽에 배치.
- [ ] 손잡이 위에서 횡스크롤 → 왼쪽 아이콘이 점진적으로 숨김/표시되고 끝에서 순환.
- [ ] 손잡이 클릭 메뉴의 전부 표시/숨김/종료 동작.

---

## 5. 튜닝 포인트
- `RevealConfig.maxLength`: 본인이 숨기는 아이콘들의 총 가로폭에 맞추면 스크롤 한 바퀴가 자연스럽다.
  너무 크면 "변화 없는 구간"이 길어지고, 너무 작으면 일부만 숨겨진다. 기본 400 에서 시작해 조정.
- `RevealConfig.sensitivity`: 스크롤 한 번에 얼마나 펼칠지. 기본 0.6.
- 추후 UserDefaults 로 노출해 설정 메뉴에서 조절 가능.

---

## 6. 알려진 한계 / 폴백
- **미서명 실행 파일**: 개발 단계는 `swift run` 으로 충분. 배포용 `.app` 번들/코드서명/공증은 후속 작업.
- **개별 아이콘 제어 불가**: macOS 제약상 "구분선 왼쪽을 연속으로 펼친다"만 가능 (개별 앱 임의 순서
  지정·단일 표시는 불가). 점진적 펼침 모델이 이 제약과 맞물린다.
- **scroll local 모니터**: status item 위 스크롤이 우리 앱으로 전달되는 것을 이용한다. 특정 macOS
  버전에서 불안정하면 폴백:
  1. status item 에 커스텀 `NSView` 를 올리고 `scrollWheel(with:)` 직접 오버라이드, 또는
  2. `CGEventTap` 사용 (단, **접근성 권한** 필요).

---

## 7. 다음 단계 (로드맵)
1. **MVP**: 위 코드로 점진적 펼침 + 순환 동작 확보. ← 우선
2. 설정 UI: 감도/maxLength/순환 토글, 로그인 시 자동 실행.
3. 호버 자동 펼침, 단축키 토글.
4. 배포: `.app` 번들 + 코드서명/공증, 자동 업데이트.

---

## 8. Git
작업 브랜치: `claude/gifted-babbage-1GAKt`

```bash
git checkout claude/gifted-babbage-1GAKt   # 없으면 -b 로 생성
# 위 파일들 생성 후
git add -A
git commit -m "Scaffold oh-my-mac menu bar reveal utility"
git push -u origin claude/gifted-babbage-1GAKt
```
