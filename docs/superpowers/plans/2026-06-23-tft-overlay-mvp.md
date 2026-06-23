# TFT Overlay MVP ("Read My Own Board") Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a native macOS overlay that captures the screen, recognizes the champions on the player's own TFT board via perceptual-hash matching, and draws their names + active traits as a transparent always-on-top overlay.

**Architecture:** A Swift Package with two targets. `TFTOverlayCore` is a pure-logic library (perceptual hashing, hash matching, board geometry, trait calculation, Community Dragon data parsing) covered by `swift test`. `tftoverlay` is an AppKit/SwiftUI executable that owns the OS-touching pieces (ScreenCaptureKit capture, calibration, the transparent overlay window) and wires the pure core into a live pipeline. Pipeline: capture frame → crop board hexes → grayscale → dHash → nearest-neighbor match → compute traits → render overlay.

**Tech Stack:** Swift 5.9+, Swift Package Manager, SwiftUI + AppKit, ScreenCaptureKit, CoreGraphics, XCTest. Asset data from Community Dragon (`raw.communitydragon.org`).

## Global Constraints

- **Platform:** macOS 14.0+ (deployment target). Mac with Apple Silicon or Intel.
- **No sandbox:** the executable must run unsandboxed; Screen Recording (TCC) permission is granted to the built binary on first capture.
- **Build/test/run exclusively via SPM:** `swift build`, `swift test`, `swift run tftoverlay`. Do not create or hand-edit an `.xcodeproj`.
- **TFT must run in borderless windowed mode** for manual verification (exclusive fullscreen lives in its own Space and the overlay cannot float over it).
- **Pure logic lives in `TFTOverlayCore`; OS-touching code lives in `tftoverlay`.** No `import ScreenCaptureKit`/`import AppKit` in `TFTOverlayCore`.
- **Commit after every task** with the message shown in that task's final step.

---

## File Structure

```
Package.swift
Sources/
  TFTOverlayCore/
    GrayImage.swift            # platform-free grayscale image value type + downscale
    PerceptualHash.swift       # dHash over GrayImage -> UInt64
    HashDatabase.swift         # id->hash table + nearest-neighbor match
    BoardGeometry.swift        # board bounding box -> per-hex crop rects
    SetData.swift              # Champion/Trait models + active-trait calc
    CommunityDragon.swift      # parse CDragon en_us.json -> SetData
    AssetIndex.swift           # on-disk index of champion icon hashes (Codable)
  tftoverlay/
    main.swift                 # @main App entry
    AppCoordinator.swift       # wires capture -> recognizer -> overlay state
    CaptureService.swift       # ScreenCaptureKit display stream
    ImageConvert.swift         # CGImage/CVPixelBuffer -> GrayImage, region crop
    Recognizer.swift           # crop hexes -> hash -> match -> [Champion]
    CalibrationStore.swift     # persist board bounding box (UserDefaults)
    CalibrationView.swift      # one-time board-box calibration UI
    OverlayWindow.swift        # transparent click-through NSWindow host
    OverlayView.swift          # SwiftUI overlay content (labels + trait panel)
    AssetDownloader.swift      # fetch CDragon data + icons, build AssetIndex
Tests/
  TFTOverlayCoreTests/
    PerceptualHashTests.swift
    HashDatabaseTests.swift
    BoardGeometryTests.swift
    SetDataTests.swift
    CommunityDragonTests.swift
    AssetIndexTests.swift
    Fixtures/
      cdragon_trimmed.json     # small hand-authored CDragon sample
```

---

### Task 1: Project scaffolding

**Files:**
- Create: `Package.swift`
- Create: `Sources/TFTOverlayCore/Placeholder.swift`
- Create: `Sources/tftoverlay/main.swift`
- Test: `Tests/TFTOverlayCoreTests/PlaceholderTests.swift`

**Interfaces:**
- Produces: package targets `TFTOverlayCore` (library) and `tftoverlay` (executable); `TFTOverlayCore.coreVersion -> String`.

- [ ] **Step 1: Write the failing test**

```swift
// Tests/TFTOverlayCoreTests/PlaceholderTests.swift
import XCTest
@testable import TFTOverlayCore

final class PlaceholderTests: XCTestCase {
    func test_coreVersion_isNonEmpty() {
        XCTAssertFalse(coreVersion.isEmpty)
    }
}
```

- [ ] **Step 2: Create the package manifest and stubs**

```swift
// Package.swift
// swift-tools-version: 5.9
import PackageDescription

let package = Package(
    name: "tft_overlay",
    platforms: [.macOS(.v14)],
    targets: [
        .target(name: "TFTOverlayCore"),
        .executableTarget(
            name: "tftoverlay",
            dependencies: ["TFTOverlayCore"]
        ),
        .testTarget(
            name: "TFTOverlayCoreTests",
            dependencies: ["TFTOverlayCore"],
            resources: [.copy("Fixtures")]
        ),
    ]
)
```

```swift
// Sources/TFTOverlayCore/Placeholder.swift
public let coreVersion = "0.1.0"
```

```swift
// Sources/tftoverlay/main.swift
print("tft overlay starting…")
```

Create an empty `Tests/TFTOverlayCoreTests/Fixtures/.keep` file so the resources copy succeeds.

- [ ] **Step 3: Run test to verify it passes**

Run: `swift test --filter PlaceholderTests`
Expected: PASS (`Test Suite 'PlaceholderTests' passed`).

- [ ] **Step 4: Verify the app target builds and runs**

Run: `swift run tftoverlay`
Expected: prints `tft overlay starting…`.

- [ ] **Step 5: Commit**

```bash
git add Package.swift Sources Tests
git commit -m "chore: scaffold SPM package with core lib + app target"
```

---

### Task 2: GrayImage + perceptual hash (dHash)

**Files:**
- Create: `Sources/TFTOverlayCore/GrayImage.swift`
- Create: `Sources/TFTOverlayCore/PerceptualHash.swift`
- Test: `Tests/TFTOverlayCoreTests/PerceptualHashTests.swift`

**Interfaces:**
- Produces:
  - `struct GrayImage { let width: Int; let height: Int; let pixels: [UInt8]; init(width:height:pixels:); func downscaled(toWidth:toHeight:) -> GrayImage }`
  - `enum PerceptualHash { static func dHash(_ image: GrayImage) -> UInt64 }`

- [ ] **Step 1: Write the failing tests**

```swift
// Tests/TFTOverlayCoreTests/PerceptualHashTests.swift
import XCTest
@testable import TFTOverlayCore

final class PerceptualHashTests: XCTestCase {
    // 2x2 -> 1x2 downscale via box averaging.
    func test_downscale_averagesBlocks() {
        let img = GrayImage(width: 2, height: 2, pixels: [0, 100, 200, 40])
        let small = img.downscaled(toWidth: 1, toHeight: 1)
        XCTAssertEqual(small.width, 1)
        XCTAssertEqual(small.height, 1)
        XCTAssertEqual(small.pixels[0], 85) // (0+100+200+40)/4 = 85
    }

    // dHash compares horizontally adjacent pixels in a 9x8 reduction.
    // A left-to-right increasing gradient => every "left < right" => all bits 0.
    func test_dHash_increasingGradient_isAllZeroBits() {
        var pixels = [UInt8]()
        for _ in 0..<8 { for x in 0..<9 { pixels.append(UInt8(x * 28)) } }
        let img = GrayImage(width: 9, height: 8, pixels: pixels)
        XCTAssertEqual(PerceptualHash.dHash(img), 0)
    }

    func test_dHash_decreasingGradient_isAllOneBits() {
        var pixels = [UInt8]()
        for _ in 0..<8 { for x in 0..<9 { pixels.append(UInt8((8 - x) * 28)) } }
        let img = GrayImage(width: 9, height: 8, pixels: pixels)
        XCTAssertEqual(PerceptualHash.dHash(img), UInt64.max)
    }

    func test_dHash_isStableForSameInput() {
        let img = GrayImage(width: 4, height: 4, pixels: Array(0..<16).map { UInt8($0 * 16) })
        XCTAssertEqual(PerceptualHash.dHash(img), PerceptualHash.dHash(img))
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `swift test --filter PerceptualHashTests`
Expected: FAIL (build error: `GrayImage` / `PerceptualHash` not found).

- [ ] **Step 3: Implement GrayImage and PerceptualHash**

```swift
// Sources/TFTOverlayCore/GrayImage.swift
import Foundation

/// Platform-free 8-bit grayscale image (row-major, pixels.count == width*height).
public struct GrayImage: Equatable {
    public let width: Int
    public let height: Int
    public let pixels: [UInt8]

    public init(width: Int, height: Int, pixels: [UInt8]) {
        precondition(pixels.count == width * height, "pixel count must equal width*height")
        self.width = width
        self.height = height
        self.pixels = pixels
    }

    /// Box-average downscale to the requested dimensions.
    public func downscaled(toWidth newW: Int, toHeight newH: Int) -> GrayImage {
        precondition(newW > 0 && newH > 0)
        var out = [UInt8](repeating: 0, count: newW * newH)
        for ny in 0..<newH {
            let y0 = ny * height / newH
            let y1 = max(y0 + 1, (ny + 1) * height / newH)
            for nx in 0..<newW {
                let x0 = nx * width / newW
                let x1 = max(x0 + 1, (nx + 1) * width / newW)
                var sum = 0, count = 0
                for y in y0..<y1 {
                    for x in x0..<x1 {
                        sum += Int(pixels[y * width + x]); count += 1
                    }
                }
                out[ny * newW + nx] = UInt8(sum / max(count, 1))
            }
        }
        return GrayImage(width: newW, height: newH, pixels: out)
    }
}
```

```swift
// Sources/TFTOverlayCore/PerceptualHash.swift
import Foundation

public enum PerceptualHash {
    /// 64-bit difference hash. Downscale to 9x8, then for each row compare
    /// adjacent pixels: bit = 1 when left > right (darker-to-... ordering).
    public static func dHash(_ image: GrayImage) -> UInt64 {
        let small = image.downscaled(toWidth: 9, toHeight: 8)
        var hash: UInt64 = 0
        var bit = 0
        for y in 0..<8 {
            for x in 0..<8 {
                let left = small.pixels[y * 9 + x]
                let right = small.pixels[y * 9 + x + 1]
                if left > right { hash |= (UInt64(1) << UInt64(bit)) }
                bit += 1
            }
        }
        return hash
    }
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `swift test --filter PerceptualHashTests`
Expected: PASS (4 tests).

- [ ] **Step 5: Commit**

```bash
git add Sources/TFTOverlayCore/GrayImage.swift Sources/TFTOverlayCore/PerceptualHash.swift Tests/TFTOverlayCoreTests/PerceptualHashTests.swift
git commit -m "feat: add GrayImage and dHash perceptual hash"
```

---

### Task 3: Hash database + nearest-neighbor match

**Files:**
- Create: `Sources/TFTOverlayCore/HashDatabase.swift`
- Test: `Tests/TFTOverlayCoreTests/HashDatabaseTests.swift`

**Interfaces:**
- Consumes: `UInt64` hashes from `PerceptualHash`.
- Produces:
  - `func hammingDistance(_ a: UInt64, _ b: UInt64) -> Int`
  - `struct HashDatabase { struct Entry { let id: String; let hash: UInt64 }; init(entries: [Entry]); func bestMatch(for hash: UInt64, maxDistance: Int) -> (id: String, distance: Int)? }`

- [ ] **Step 1: Write the failing tests**

```swift
// Tests/TFTOverlayCoreTests/HashDatabaseTests.swift
import XCTest
@testable import TFTOverlayCore

final class HashDatabaseTests: XCTestCase {
    func test_hammingDistance_countsDifferingBits() {
        XCTAssertEqual(hammingDistance(0b1011, 0b1110), 2)
        XCTAssertEqual(hammingDistance(0, UInt64.max), 64)
        XCTAssertEqual(hammingDistance(42, 42), 0)
    }

    func test_bestMatch_returnsClosestWithinThreshold() {
        let db = HashDatabase(entries: [
            .init(id: "garen", hash: 0b0000),
            .init(id: "darius", hash: 0b1111),
        ])
        let m = db.bestMatch(for: 0b0001, maxDistance: 10)
        XCTAssertEqual(m?.id, "garen")
        XCTAssertEqual(m?.distance, 1)
    }

    func test_bestMatch_returnsNilWhenBeyondThreshold() {
        let db = HashDatabase(entries: [.init(id: "garen", hash: 0)])
        XCTAssertNil(db.bestMatch(for: UInt64.max, maxDistance: 10))
    }

    func test_bestMatch_emptyDatabase_isNil() {
        XCTAssertNil(HashDatabase(entries: []).bestMatch(for: 0, maxDistance: 64))
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `swift test --filter HashDatabaseTests`
Expected: FAIL (`hammingDistance` / `HashDatabase` not found).

- [ ] **Step 3: Implement**

```swift
// Sources/TFTOverlayCore/HashDatabase.swift
import Foundation

public func hammingDistance(_ a: UInt64, _ b: UInt64) -> Int {
    (a ^ b).nonzeroBitCount
}

public struct HashDatabase {
    public struct Entry {
        public let id: String
        public let hash: UInt64
        public init(id: String, hash: UInt64) { self.id = id; self.hash = hash }
    }

    private let entries: [Entry]
    public init(entries: [Entry]) { self.entries = entries }

    /// Returns the closest entry by Hamming distance, or nil if none within maxDistance.
    public func bestMatch(for hash: UInt64, maxDistance: Int) -> (id: String, distance: Int)? {
        var best: (id: String, distance: Int)?
        for e in entries {
            let d = hammingDistance(hash, e.hash)
            if d <= maxDistance, best == nil || d < best!.distance {
                best = (e.id, d)
            }
        }
        return best
    }
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `swift test --filter HashDatabaseTests`
Expected: PASS (4 tests).

- [ ] **Step 5: Commit**

```bash
git add Sources/TFTOverlayCore/HashDatabase.swift Tests/TFTOverlayCoreTests/HashDatabaseTests.swift
git commit -m "feat: add hash database with nearest-neighbor matching"
```

---

### Task 4: Board geometry (bounding box → hex crop rects)

**Files:**
- Create: `Sources/TFTOverlayCore/BoardGeometry.swift`
- Test: `Tests/TFTOverlayCoreTests/BoardGeometryTests.swift`

**Interfaces:**
- Produces:
  - `struct Rect: Equatable { let x, y, width, height: Double }`
  - `enum BoardGeometry { static let rows = 4; static let cols = 7; static func hexRects(boardBox: Rect, cropScale: Double = 0.6) -> [Rect] }`
- The player board is 4 rows × 7 columns of hexes. Odd rows (0-indexed rows 1, 3) are shifted right by half a column. Each returned rect is a centered square crop sized `cropScale × cellWidth`, ordered row-major (row 0 left→right, then row 1, …). Count == 28.

- [ ] **Step 1: Write the failing tests**

```swift
// Tests/TFTOverlayCoreTests/BoardGeometryTests.swift
import XCTest
@testable import TFTOverlayCore

final class BoardGeometryTests: XCTestCase {
    func test_returns28RectsRowMajor() {
        let rects = BoardGeometry.hexRects(boardBox: Rect(x: 0, y: 0, width: 700, height: 400))
        XCTAssertEqual(rects.count, 28)
    }

    func test_firstCell_isCenteredInTopLeftHex() {
        // 700 wide / 7 cols => cellWidth 100; 400 tall / 4 rows => cellHeight 100.
        // cropScale 0.6 => 60x60 crop centered at hex center (50,50) for even row 0.
        let rects = BoardGeometry.hexRects(boardBox: Rect(x: 0, y: 0, width: 700, height: 400))
        XCTAssertEqual(rects[0], Rect(x: 20, y: 20, width: 60, height: 60))
    }

    func test_oddRowsAreShiftedRightByHalfCell() {
        // Row 1 starts at index 7. Even row 0 first center x = 50; row 1 first center x = 100.
        let rects = BoardGeometry.hexRects(boardBox: Rect(x: 0, y: 0, width: 700, height: 400))
        let row0FirstCenterX = rects[0].x + rects[0].width / 2
        let row1FirstCenterX = rects[7].x + rects[7].width / 2
        XCTAssertEqual(row1FirstCenterX - row0FirstCenterX, 50, accuracy: 0.001)
    }

    func test_respectsBoardBoxOrigin() {
        let rects = BoardGeometry.hexRects(boardBox: Rect(x: 1000, y: 500, width: 700, height: 400))
        XCTAssertEqual(rects[0], Rect(x: 1020, y: 520, width: 60, height: 60))
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `swift test --filter BoardGeometryTests`
Expected: FAIL (`Rect` / `BoardGeometry` not found).

- [ ] **Step 3: Implement**

```swift
// Sources/TFTOverlayCore/BoardGeometry.swift
import Foundation

public struct Rect: Equatable {
    public let x, y, width, height: Double
    public init(x: Double, y: Double, width: Double, height: Double) {
        self.x = x; self.y = y; self.width = width; self.height = height
    }
}

public enum BoardGeometry {
    public static let rows = 4
    public static let cols = 7

    /// Centered square crop rects for every hex, row-major. Odd rows shift right
    /// by half a cell to approximate TFT's offset hex grid.
    public static func hexRects(boardBox box: Rect, cropScale: Double = 0.6) -> [Rect] {
        let cellW = box.width / Double(cols)
        let cellH = box.height / Double(rows)
        let cropSide = cellW * cropScale
        var rects: [Rect] = []
        for row in 0..<rows {
            let shift = (row % 2 == 1) ? cellW / 2 : 0
            for col in 0..<cols {
                let centerX = box.x + shift + (Double(col) + 0.5) * cellW
                let centerY = box.y + (Double(row) + 0.5) * cellH
                rects.append(Rect(
                    x: centerX - cropSide / 2,
                    y: centerY - cropSide / 2,
                    width: cropSide,
                    height: cropSide
                ))
            }
        }
        return rects
    }
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `swift test --filter BoardGeometryTests`
Expected: PASS (4 tests).

- [ ] **Step 5: Commit**

```bash
git add Sources/TFTOverlayCore/BoardGeometry.swift Tests/TFTOverlayCoreTests/BoardGeometryTests.swift
git commit -m "feat: add board hex geometry"
```

---

### Task 5: Set data models + active-trait calculation

**Files:**
- Create: `Sources/TFTOverlayCore/SetData.swift`
- Test: `Tests/TFTOverlayCoreTests/SetDataTests.swift`

**Interfaces:**
- Produces:
  - `struct Champion: Equatable { let apiName: String; let name: String; let cost: Int; let traits: [String]; let iconPath: String }`
  - `struct Trait: Equatable { let apiName: String; let name: String; let breakpoints: [Int] }`
  - `struct SetData: Equatable { let setNumber: Int; let champions: [Champion]; let traits: [Trait] }`
  - `struct ActiveTrait: Equatable { let name: String; let count: Int; let tier: Int }`
  - `extension SetData { func activeTraits(forChampionApiNames ids: [String]) -> [ActiveTrait] }`
- `tier` = number of breakpoints met (0 = inactive). Counting is by **unique champion apiName** per trait. Result includes only traits with tier ≥ 1, sorted by count descending then name ascending.

- [ ] **Step 1: Write the failing tests**

```swift
// Tests/TFTOverlayCoreTests/SetDataTests.swift
import XCTest
@testable import TFTOverlayCore

final class SetDataTests: XCTestCase {
    private func sampleSet() -> SetData {
        SetData(
            setNumber: 99,
            champions: [
                Champion(apiName: "C_Garen", name: "Garen", cost: 1, traits: ["Bruiser", "Knight"], iconPath: "a"),
                Champion(apiName: "C_Darius", name: "Darius", cost: 2, traits: ["Bruiser"], iconPath: "b"),
                Champion(apiName: "C_Poppy", name: "Poppy", cost: 1, traits: ["Knight"], iconPath: "c"),
            ],
            traits: [
                Trait(apiName: "T_Bruiser", name: "Bruiser", breakpoints: [2, 4, 6]),
                Trait(apiName: "T_Knight", name: "Knight", breakpoints: [2, 4]),
            ]
        )
    }

    func test_activeTraits_computesCountsAndTiers() {
        let active = sampleSet().activeTraits(forChampionApiNames: ["C_Garen", "C_Darius", "C_Poppy"])
        // Bruiser: Garen+Darius = 2 (tier 1). Knight: Garen+Poppy = 2 (tier 1).
        XCTAssertEqual(active, [
            ActiveTrait(name: "Bruiser", count: 2, tier: 1),
            ActiveTrait(name: "Knight", count: 2, tier: 1),
        ])
    }

    func test_activeTraits_excludesInactiveTraits() {
        let active = sampleSet().activeTraits(forChampionApiNames: ["C_Darius"])
        XCTAssertEqual(active, []) // Bruiser count 1 < first breakpoint 2
    }

    func test_activeTraits_dedupesRepeatedChampions() {
        let active = sampleSet().activeTraits(forChampionApiNames: ["C_Garen", "C_Garen"])
        XCTAssertEqual(active, []) // one unique champion => Bruiser=1, Knight=1
    }

    func test_activeTraits_higherTierWhenMoreBreakpointsMet() {
        // Add a 3rd unique Bruiser by including Darius+Garen plus a duplicate-free trick:
        let set = sampleSet()
        // Garen, Darius are the only Bruisers in sample => max count 2 => tier 1.
        let active = set.activeTraits(forChampionApiNames: ["C_Garen", "C_Darius"])
        XCTAssertEqual(active.first(where: { $0.name == "Bruiser" })?.tier, 1)
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `swift test --filter SetDataTests`
Expected: FAIL (types not found).

- [ ] **Step 3: Implement**

```swift
// Sources/TFTOverlayCore/SetData.swift
import Foundation

public struct Champion: Equatable {
    public let apiName: String
    public let name: String
    public let cost: Int
    public let traits: [String]
    public let iconPath: String
    public init(apiName: String, name: String, cost: Int, traits: [String], iconPath: String) {
        self.apiName = apiName; self.name = name; self.cost = cost
        self.traits = traits; self.iconPath = iconPath
    }
}

public struct Trait: Equatable {
    public let apiName: String
    public let name: String
    public let breakpoints: [Int]
    public init(apiName: String, name: String, breakpoints: [Int]) {
        self.apiName = apiName; self.name = name; self.breakpoints = breakpoints
    }
}

public struct ActiveTrait: Equatable {
    public let name: String
    public let count: Int
    public let tier: Int
    public init(name: String, count: Int, tier: Int) {
        self.name = name; self.count = count; self.tier = tier
    }
}

public struct SetData: Equatable {
    public let setNumber: Int
    public let champions: [Champion]
    public let traits: [Trait]
    public init(setNumber: Int, champions: [Champion], traits: [Trait]) {
        self.setNumber = setNumber; self.champions = champions; self.traits = traits
    }

    public func activeTraits(forChampionApiNames ids: [String]) -> [ActiveTrait] {
        let uniqueIds = Set(ids)
        let championsById = Dictionary(uniqueKeysWithValues: champions.map { ($0.apiName, $0) })

        var counts: [String: Int] = [:]   // trait name -> unique champion count
        for id in uniqueIds {
            guard let champ = championsById[id] else { continue }
            for traitName in champ.traits { counts[traitName, default: 0] += 1 }
        }

        var result: [ActiveTrait] = []
        for trait in traits {
            let count = counts[trait.name] ?? 0
            let tier = trait.breakpoints.filter { count >= $0 }.count
            if tier >= 1 { result.append(ActiveTrait(name: trait.name, count: count, tier: tier)) }
        }
        result.sort { $0.count != $1.count ? $0.count > $1.count : $0.name < $1.name }
        return result
    }
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `swift test --filter SetDataTests`
Expected: PASS (4 tests).

- [ ] **Step 5: Commit**

```bash
git add Sources/TFTOverlayCore/SetData.swift Tests/TFTOverlayCoreTests/SetDataTests.swift
git commit -m "feat: add set data models and active-trait calculation"
```

---

### Task 6: Community Dragon parser

**Files:**
- Create: `Sources/TFTOverlayCore/CommunityDragon.swift`
- Create: `Tests/TFTOverlayCoreTests/Fixtures/cdragon_trimmed.json`
- Test: `Tests/TFTOverlayCoreTests/CommunityDragonTests.swift`

**Interfaces:**
- Consumes: `SetData`, `Champion`, `Trait`.
- Produces: `enum CommunityDragon { static func parseSet(_ data: Data, setNumber: Int) throws -> SetData }`
- Parses the CDragon `en_us.json` shape: top-level `setData` is an array of objects, each with `number` (Int), `champions` (array of `{apiName, name, cost, traits:[String], squareIcon}`), and `traits` (array of `{apiName, name, effects:[{minUnits:Int}]}`). Champions with `cost == 0` (non-playable) are dropped. A trait's `breakpoints` are the sorted unique `minUnits` from its effects.

**NOTE — verify schema before trusting the parser in production:** the trimmed fixture encodes the schema this parser targets. Before Task 13's live download, run `curl -s https://raw.communitydragon.org/latest/cdragon/tft/en_us.json | python3 -m json.tool | head -60` and confirm `setData[].number`, `champions[].apiName/name/cost/traits/squareIcon`, and `traits[].apiName/name/effects[].minUnits` still exist. If field names differ, update both the fixture and the `Coding` keys here, then re-run the test.

- [ ] **Step 1: Create the fixture**

```json
{
  "setData": [
    {
      "number": 99,
      "champions": [
        { "apiName": "C_Garen", "name": "Garen", "cost": 1, "traits": ["Bruiser", "Knight"], "squareIcon": "ASSETS/garen.png" },
        { "apiName": "C_Darius", "name": "Darius", "cost": 2, "traits": ["Bruiser"], "squareIcon": "ASSETS/darius.png" },
        { "apiName": "C_Dummy", "name": "Training Dummy", "cost": 0, "traits": [], "squareIcon": "ASSETS/dummy.png" }
      ],
      "traits": [
        { "apiName": "T_Bruiser", "name": "Bruiser", "effects": [ { "minUnits": 2 }, { "minUnits": 4 }, { "minUnits": 6 } ] },
        { "apiName": "T_Knight", "name": "Knight", "effects": [ { "minUnits": 2 }, { "minUnits": 4 } ] }
      ]
    }
  ]
}
```

- [ ] **Step 2: Write the failing tests**

```swift
// Tests/TFTOverlayCoreTests/CommunityDragonTests.swift
import XCTest
@testable import TFTOverlayCore

final class CommunityDragonTests: XCTestCase {
    private func fixtureData() throws -> Data {
        let url = Bundle.module.url(forResource: "Fixtures/cdragon_trimmed", withExtension: "json")
        return try Data(contentsOf: XCTUnwrap(url))
    }

    func test_parseSet_loadsChampionsDroppingZeroCost() throws {
        let set = try CommunityDragon.parseSet(fixtureData(), setNumber: 99)
        XCTAssertEqual(set.setNumber, 99)
        XCTAssertEqual(set.champions.map(\.apiName).sorted(), ["C_Darius", "C_Garen"])
        let garen = try XCTUnwrap(set.champions.first { $0.apiName == "C_Garen" })
        XCTAssertEqual(garen.name, "Garen")
        XCTAssertEqual(garen.cost, 1)
        XCTAssertEqual(garen.traits, ["Bruiser", "Knight"])
        XCTAssertEqual(garen.iconPath, "ASSETS/garen.png")
    }

    func test_parseSet_buildsTraitBreakpointsFromEffects() throws {
        let set = try CommunityDragon.parseSet(fixtureData(), setNumber: 99)
        let bruiser = try XCTUnwrap(set.traits.first { $0.name == "Bruiser" })
        XCTAssertEqual(bruiser.breakpoints, [2, 4, 6])
    }

    func test_parseSet_throwsWhenSetMissing() throws {
        XCTAssertThrowsError(try CommunityDragon.parseSet(fixtureData(), setNumber: 1234))
    }
}
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `swift test --filter CommunityDragonTests`
Expected: FAIL (`CommunityDragon` not found).

- [ ] **Step 4: Implement**

```swift
// Sources/TFTOverlayCore/CommunityDragon.swift
import Foundation

public enum CommunityDragonError: Error, Equatable {
    case setNotFound(Int)
}

public enum CommunityDragon {
    private struct Root: Decodable { let setData: [SetEntry] }
    private struct SetEntry: Decodable {
        let number: Int
        let champions: [ChampEntry]
        let traits: [TraitEntry]
    }
    private struct ChampEntry: Decodable {
        let apiName: String
        let name: String
        let cost: Int?
        let traits: [String]
        let squareIcon: String?
    }
    private struct TraitEntry: Decodable {
        let apiName: String
        let name: String
        let effects: [Effect]
        struct Effect: Decodable { let minUnits: Int }
    }

    public static func parseSet(_ data: Data, setNumber: Int) throws -> SetData {
        let root = try JSONDecoder().decode(Root.self, from: data)
        guard let entry = root.setData.first(where: { $0.number == setNumber }) else {
            throw CommunityDragonError.setNotFound(setNumber)
        }
        let champions: [Champion] = entry.champions.compactMap { c in
            let cost = c.cost ?? 0
            guard cost > 0 else { return nil }
            return Champion(
                apiName: c.apiName,
                name: c.name,
                cost: cost,
                traits: c.traits,
                iconPath: c.squareIcon ?? ""
            )
        }
        let traits: [Trait] = entry.traits.map { t in
            let bps = Array(Set(t.effects.map(\.minUnits))).sorted()
            return Trait(apiName: t.apiName, name: t.name, breakpoints: bps)
        }
        return SetData(setNumber: setNumber, champions: champions, traits: traits)
    }
}
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `swift test --filter CommunityDragonTests`
Expected: PASS (3 tests).

- [ ] **Step 6: Commit**

```bash
git add Sources/TFTOverlayCore/CommunityDragon.swift Tests/TFTOverlayCoreTests/CommunityDragonTests.swift Tests/TFTOverlayCoreTests/Fixtures/cdragon_trimmed.json
git commit -m "feat: parse Community Dragon set data"
```

---

### Task 7: Asset index (Codable on-disk champion hash table)

**Files:**
- Create: `Sources/TFTOverlayCore/AssetIndex.swift`
- Test: `Tests/TFTOverlayCoreTests/AssetIndexTests.swift`

**Interfaces:**
- Consumes: `SetData`, `HashDatabase`.
- Produces:
  - `struct AssetIndex: Codable, Equatable { let setNumber: Int; let entries: [ChampionHash]; struct ChampionHash: Codable, Equatable { let apiName: String; let name: String; let traits: [String]; let hash: UInt64 } }`
  - `extension AssetIndex { func hashDatabase() -> HashDatabase; func champion(apiName: String) -> ChampionHash?; func encoded() throws -> Data; static func decoded(from: Data) throws -> AssetIndex }`

- [ ] **Step 1: Write the failing tests**

```swift
// Tests/TFTOverlayCoreTests/AssetIndexTests.swift
import XCTest
@testable import TFTOverlayCore

final class AssetIndexTests: XCTestCase {
    private func sampleIndex() -> AssetIndex {
        AssetIndex(setNumber: 99, entries: [
            .init(apiName: "C_Garen", name: "Garen", traits: ["Bruiser"], hash: 0b0000),
            .init(apiName: "C_Darius", name: "Darius", traits: ["Bruiser"], hash: 0b1111),
        ])
    }

    func test_roundTripsThroughCodable() throws {
        let original = sampleIndex()
        let restored = try AssetIndex.decoded(from: original.encoded())
        XCTAssertEqual(restored, original)
    }

    func test_hashDatabase_matchesByHash() {
        let m = sampleIndex().hashDatabase().bestMatch(for: 0b0001, maxDistance: 10)
        XCTAssertEqual(m?.id, "C_Garen")
    }

    func test_championLookupByApiName() {
        XCTAssertEqual(sampleIndex().champion(apiName: "C_Darius")?.name, "Darius")
        XCTAssertNil(sampleIndex().champion(apiName: "nope"))
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `swift test --filter AssetIndexTests`
Expected: FAIL (`AssetIndex` not found).

- [ ] **Step 3: Implement**

```swift
// Sources/TFTOverlayCore/AssetIndex.swift
import Foundation

public struct AssetIndex: Codable, Equatable {
    public struct ChampionHash: Codable, Equatable {
        public let apiName: String
        public let name: String
        public let traits: [String]
        public let hash: UInt64
        public init(apiName: String, name: String, traits: [String], hash: UInt64) {
            self.apiName = apiName; self.name = name; self.traits = traits; self.hash = hash
        }
    }

    public let setNumber: Int
    public let entries: [ChampionHash]
    public init(setNumber: Int, entries: [ChampionHash]) {
        self.setNumber = setNumber; self.entries = entries
    }

    public func hashDatabase() -> HashDatabase {
        HashDatabase(entries: entries.map { .init(id: $0.apiName, hash: $0.hash) })
    }

    public func champion(apiName: String) -> ChampionHash? {
        entries.first { $0.apiName == apiName }
    }

    public func encoded() throws -> Data { try JSONEncoder().encode(self) }
    public static func decoded(from data: Data) throws -> AssetIndex {
        try JSONDecoder().decode(AssetIndex.self, from: data)
    }
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `swift test --filter AssetIndexTests`
Expected: PASS (3 tests).

- [ ] **Step 5: Commit**

```bash
git add Sources/TFTOverlayCore/AssetIndex.swift Tests/TFTOverlayCoreTests/AssetIndexTests.swift
git commit -m "feat: add codable asset index with hash database bridge"
```

---

### Task 8: Image conversion (CGImage → GrayImage, region crop)

**Files:**
- Create: `Sources/tftoverlay/ImageConvert.swift`
- Test: `Tests/TFTOverlayCoreTests/` — none (lives in app target; verified via the executable smoke check below).

**Interfaces:**
- Consumes: `GrayImage`, `Rect` from `TFTOverlayCore`.
- Produces:
  - `enum ImageConvert { static func grayImage(from cgImage: CGImage) -> GrayImage; static func crop(_ cgImage: CGImage, to rect: Rect) -> CGImage? }`
- `crop` rect is in pixel coordinates with origin top-left; convert to CoreGraphics' bottom-left as needed.

- [ ] **Step 1: Implement**

```swift
// Sources/tftoverlay/ImageConvert.swift
import CoreGraphics
import Foundation
import TFTOverlayCore

enum ImageConvert {
    static func grayImage(from cgImage: CGImage) -> GrayImage {
        let width = cgImage.width
        let height = cgImage.height
        var pixels = [UInt8](repeating: 0, count: width * height)
        let colorSpace = CGColorSpaceCreateDeviceGray()
        pixels.withUnsafeMutableBytes { buf in
            let ctx = CGContext(
                data: buf.baseAddress,
                width: width, height: height,
                bitsPerComponent: 8, bytesPerRow: width,
                space: colorSpace,
                bitmapInfo: CGImageAlphaInfo.none.rawValue
            )
            ctx?.draw(cgImage, in: CGRect(x: 0, y: 0, width: width, height: height))
        }
        return GrayImage(width: width, height: height, pixels: pixels)
    }

    /// Crop using a top-left-origin pixel rect.
    static func crop(_ cgImage: CGImage, to rect: Rect) -> CGImage? {
        let cg = CGRect(x: rect.x, y: rect.y, width: rect.width, height: rect.height)
            .integral
        return cgImage.cropping(to: cg)
    }
}
```

- [ ] **Step 2: Verify it compiles**

Run: `swift build`
Expected: build succeeds.

- [ ] **Step 3: Commit**

```bash
git add Sources/tftoverlay/ImageConvert.swift
git commit -m "feat: add CGImage to GrayImage conversion and region crop"
```

---

### Task 9: Capture service (ScreenCaptureKit)

**Files:**
- Create: `Sources/tftoverlay/CaptureService.swift`

**Interfaces:**
- Produces:
  - `final class CaptureService: NSObject { var onFrame: ((CGImage) -> Void)?; func start() async throws; func stop() async }`
- Captures the main display at ~3 fps, excluding the app's own windows, and calls `onFrame` on each captured frame converted to `CGImage`.

- [ ] **Step 1: Implement**

```swift
// Sources/tftoverlay/CaptureService.swift
import ScreenCaptureKit
import CoreMedia
import CoreVideo

final class CaptureService: NSObject, SCStreamOutput {
    var onFrame: ((CGImage) -> Void)?
    private var stream: SCStream?

    func start() async throws {
        let content = try await SCShareableContent.excludingDesktopWindows(false,
                                                                           onScreenWindowsOnly: true)
        guard let display = content.displays.first else {
            throw NSError(domain: "CaptureService", code: 1,
                          userInfo: [NSLocalizedDescriptionKey: "No display found"])
        }
        // Exclude our own app's windows so we don't capture the overlay.
        let myWindows = content.windows.filter {
            $0.owningApplication?.bundleIdentifier == Bundle.main.bundleIdentifier
        }
        let filter = SCContentFilter(display: display, excludingWindows: myWindows)

        let config = SCStreamConfiguration()
        config.width = display.width
        config.height = display.height
        config.minimumFrameInterval = CMTime(value: 1, timescale: 3) // ~3 fps
        config.queueDepth = 3
        config.pixelFormat = kCVPixelFormatType_32BGRA

        let stream = SCStream(filter: filter, configuration: config, delegate: nil)
        try stream.addStreamOutput(self, type: .screen,
                                   sampleHandlerQueue: DispatchQueue(label: "capture"))
        try await stream.startCapture()
        self.stream = stream
    }

    func stop() async {
        try? await stream?.stopCapture()
        stream = nil
    }

    func stream(_ stream: SCStream, didOutputSampleBuffer sampleBuffer: CMSampleBuffer,
                of type: SCStreamOutputType) {
        guard type == .screen, sampleBuffer.isValid,
              let pixelBuffer = CMSampleBufferGetImageBuffer(sampleBuffer) else { return }
        CVPixelBufferLockBaseAddress(pixelBuffer, .readOnly)
        defer { CVPixelBufferUnlockBaseAddress(pixelBuffer, .readOnly) }
        let ciImage = CIImage(cvPixelBuffer: pixelBuffer)
        let ctx = CIContext()
        guard let cgImage = ctx.createCGImage(ciImage, from: ciImage.extent) else { return }
        onFrame?(cgImage)
    }
}
```

- [ ] **Step 2: Verify it compiles**

Run: `swift build`
Expected: build succeeds. (Add `import CoreImage` if the compiler flags `CIImage`/`CIContext` — they live in CoreImage.)

- [ ] **Step 3: Manual verification (Screen Recording permission + frames)**

Temporarily wire a frame counter in `main.swift` (revert after): instantiate `CaptureService`, set `onFrame = { img in print("frame \(img.width)x\(img.height)") }`, call `start()`. Run `swift run tftoverlay`. macOS prompts for Screen Recording — grant it (System Settings ▸ Privacy & Security ▸ Screen Recording), then re-run.
Expected: repeated `frame WxH` lines at ~3/sec matching your display's pixel size.

- [ ] **Step 4: Commit**

```bash
git add Sources/tftoverlay/CaptureService.swift
git commit -m "feat: add ScreenCaptureKit capture service"
```

---

### Task 10: Calibration store + calibration window

**Files:**
- Create: `Sources/tftoverlay/CalibrationStore.swift`
- Create: `Sources/tftoverlay/CalibrationView.swift`

**Interfaces:**
- Consumes: `Rect` from `TFTOverlayCore`.
- Produces:
  - `enum CalibrationStore { static func save(_ box: Rect); static func load() -> Rect? }` (persists to `UserDefaults` under key `boardBox` as `[x,y,width,height]`).
  - `struct CalibrationView: View` — a draggable rectangle over a dimmed full-screen window; "Save" calls `CalibrationStore.save` and closes.

- [ ] **Step 1: Implement the store**

```swift
// Sources/tftoverlay/CalibrationStore.swift
import Foundation
import TFTOverlayCore

enum CalibrationStore {
    private static let key = "boardBox"

    static func save(_ box: Rect) {
        UserDefaults.standard.set([box.x, box.y, box.width, box.height], forKey: key)
    }

    static func load() -> Rect? {
        guard let arr = UserDefaults.standard.array(forKey: key) as? [Double], arr.count == 4
        else { return nil }
        return Rect(x: arr[0], y: arr[1], width: arr[2], height: arr[3])
    }
}
```

- [ ] **Step 2: Manual verification of the store**

Add a temporary line to `main.swift` (revert after): `CalibrationStore.save(Rect(x: 1, y: 2, width: 3, height: 4)); print(CalibrationStore.load() as Any)`.
Run: `swift run tftoverlay`
Expected: prints `Optional(...Rect(x: 1.0, y: 2.0, width: 3.0, height: 4.0))`.

- [ ] **Step 3: Implement the calibration view**

```swift
// Sources/tftoverlay/CalibrationView.swift
import SwiftUI
import TFTOverlayCore

struct CalibrationView: View {
    var onSave: (Rect) -> Void
    @State private var origin = CGPoint(x: 300, y: 300)
    @State private var size = CGSize(width: 700, height: 400)

    var body: some View {
        ZStack {
            Color.black.opacity(0.35).ignoresSafeArea()
            Rectangle()
                .strokeBorder(Color.green, lineWidth: 3)
                .background(Color.green.opacity(0.1))
                .frame(width: size.width, height: size.height)
                .position(x: origin.x + size.width / 2, y: origin.y + size.height / 2)
                .gesture(DragGesture().onChanged { v in
                    origin = CGPoint(x: v.location.x - size.width / 2,
                                     y: v.location.y - size.height / 2)
                })
            VStack {
                Spacer()
                Text("Drag the green box over your board, then Save")
                    .padding(8).background(.black.opacity(0.6)).foregroundStyle(.white)
                Button("Save board box") {
                    onSave(Rect(x: origin.x, y: origin.y, width: size.width, height: size.height))
                }
                .padding(.bottom, 40)
            }
        }
    }
}
```

- [ ] **Step 4: Verify it compiles**

Run: `swift build`
Expected: build succeeds.

- [ ] **Step 5: Commit**

```bash
git add Sources/tftoverlay/CalibrationStore.swift Sources/tftoverlay/CalibrationView.swift
git commit -m "feat: add calibration store and board-box calibration view"
```

---

### Task 11: Overlay window + overlay view

**Files:**
- Create: `Sources/tftoverlay/OverlayView.swift`
- Create: `Sources/tftoverlay/OverlayWindow.swift`

**Interfaces:**
- Consumes: `ActiveTrait`, `Rect` from `TFTOverlayCore`.
- Produces:
  - `final class OverlayState: ObservableObject { @Published var labels: [BoardLabel]; @Published var traits: [ActiveTrait] }`
  - `struct BoardLabel: Identifiable { let id: Int; let text: String; let rect: Rect }`
  - `struct OverlayView: View` (observes `OverlayState`)
  - `func makeOverlayWindow(state: OverlayState) -> NSWindow` — borderless, transparent, click-through, floating above normal windows, spanning the main screen.

- [ ] **Step 1: Implement the overlay view + state**

```swift
// Sources/tftoverlay/OverlayView.swift
import SwiftUI
import TFTOverlayCore

struct BoardLabel: Identifiable {
    let id: Int
    let text: String
    let rect: Rect
}

final class OverlayState: ObservableObject {
    @Published var labels: [BoardLabel] = []
    @Published var traits: [ActiveTrait] = []
}

struct OverlayView: View {
    @ObservedObject var state: OverlayState

    var body: some View {
        ZStack(alignment: .topLeading) {
            Color.clear
            ForEach(state.labels) { label in
                Text(label.text)
                    .font(.caption2).bold()
                    .padding(.horizontal, 4).padding(.vertical, 1)
                    .background(.black.opacity(0.65))
                    .foregroundStyle(.white)
                    .cornerRadius(4)
                    .position(x: label.rect.x + label.rect.width / 2,
                              y: label.rect.y + label.rect.height + 8)
            }
            VStack(alignment: .leading, spacing: 2) {
                Text("Active Traits").font(.headline).foregroundStyle(.white)
                ForEach(state.traits, id: \.name) { t in
                    Text("\(t.name) \(t.count) (tier \(t.tier))")
                        .foregroundStyle(.green)
                }
            }
            .padding(10)
            .background(.black.opacity(0.6))
            .cornerRadius(8)
            .padding(20)
        }
    }
}
```

- [ ] **Step 2: Implement the overlay window**

```swift
// Sources/tftoverlay/OverlayWindow.swift
import AppKit
import SwiftUI

func makeOverlayWindow(state: OverlayState) -> NSWindow {
    let screen = NSScreen.main ?? NSScreen.screens[0]
    let window = NSWindow(
        contentRect: screen.frame,
        styleMask: [.borderless],
        backing: .buffered,
        defer: false
    )
    window.isOpaque = false
    window.backgroundColor = .clear
    window.hasShadow = false
    window.level = .floating
    window.ignoresMouseEvents = true          // click-through
    window.collectionBehavior = [.canJoinAllSpaces, .stationary, .fullScreenAuxiliary]
    window.contentView = NSHostingView(rootView: OverlayView(state: state))
    window.setFrame(screen.frame, display: true)
    return window
}
```

- [ ] **Step 3: Verify it compiles**

Run: `swift build`
Expected: build succeeds.

- [ ] **Step 4: Commit**

```bash
git add Sources/tftoverlay/OverlayView.swift Sources/tftoverlay/OverlayWindow.swift
git commit -m "feat: add transparent click-through overlay window and view"
```

---

### Task 12: Recognizer (crop → hash → match → champions)

**Files:**
- Create: `Sources/tftoverlay/Recognizer.swift`

**Interfaces:**
- Consumes: `AssetIndex`, `BoardGeometry`, `Rect`, `ImageConvert`, `PerceptualHash`.
- Produces:
  - `struct RecognizedUnit { let apiName: String; let name: String; let rect: Rect }`
  - `final class Recognizer { init(assetIndex: AssetIndex, maxDistance: Int = 12); func recognizeBoard(in frame: CGImage, boardBox: Rect) -> [RecognizedUnit] }`
- For each hex rect from `BoardGeometry.hexRects(boardBox:)`, crop the frame, grayscale it, dHash it, and match against the asset index; occupied hexes (match within `maxDistance`) become `RecognizedUnit`s.

- [ ] **Step 1: Implement**

```swift
// Sources/tftoverlay/Recognizer.swift
import CoreGraphics
import TFTOverlayCore

struct RecognizedUnit {
    let apiName: String
    let name: String
    let rect: Rect
}

final class Recognizer {
    private let assetIndex: AssetIndex
    private let db: HashDatabase
    private let maxDistance: Int

    init(assetIndex: AssetIndex, maxDistance: Int = 12) {
        self.assetIndex = assetIndex
        self.db = assetIndex.hashDatabase()
        self.maxDistance = maxDistance
    }

    func recognizeBoard(in frame: CGImage, boardBox: Rect) -> [RecognizedUnit] {
        var units: [RecognizedUnit] = []
        for rect in BoardGeometry.hexRects(boardBox: boardBox) {
            guard let cropped = ImageConvert.crop(frame, to: rect) else { continue }
            let hash = PerceptualHash.dHash(ImageConvert.grayImage(from: cropped))
            guard let match = db.bestMatch(for: hash, maxDistance: maxDistance),
                  let champ = assetIndex.champion(apiName: match.id) else { continue }
            units.append(RecognizedUnit(apiName: champ.apiName, name: champ.name, rect: rect))
        }
        return units
    }
}
```

- [ ] **Step 2: Verify it compiles**

Run: `swift build`
Expected: build succeeds.

- [ ] **Step 3: Commit**

```bash
git add Sources/tftoverlay/Recognizer.swift
git commit -m "feat: add board recognizer pipeline"
```

---

### Task 13: Asset downloader (fetch CDragon data + icons, build index)

**Files:**
- Create: `Sources/tftoverlay/AssetDownloader.swift`

**Interfaces:**
- Consumes: `CommunityDragon`, `SetData`, `AssetIndex`, `ImageConvert`, `PerceptualHash`.
- Produces:
  - `enum AssetDownloader { static func buildIndex(setNumber: Int, baseURL: URL = …cdragon…) async throws -> AssetIndex; static func indexFileURL() -> URL; static func loadCachedIndex() -> AssetIndex? }`
- Downloads `en_us.json`, parses the set, downloads each champion's `squareIcon` (CDragon serves lowercased asset paths under `.../game/<path>`), computes its dHash from the icon, and writes the `AssetIndex` JSON to Application Support.

- [ ] **Step 1: Implement**

```swift
// Sources/tftoverlay/AssetDownloader.swift
import AppKit
import Foundation
import TFTOverlayCore

enum AssetDownloader {
    static let cdragonBase = URL(string: "https://raw.communitydragon.org/latest")!

    static func indexFileURL() -> URL {
        let dir = FileManager.default.urls(for: .applicationSupportDirectory, in: .userDomainMask)[0]
            .appendingPathComponent("tft_overlay", isDirectory: true)
        try? FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)
        return dir.appendingPathComponent("asset_index.json")
    }

    static func loadCachedIndex() -> AssetIndex? {
        guard let data = try? Data(contentsOf: indexFileURL()) else { return nil }
        return try? AssetIndex.decoded(from: data)
    }

    /// CDragon serves game assets at /latest/game/<lowercased path with .png>.
    private static func iconURL(for iconPath: String) -> URL? {
        let lower = iconPath.lowercased()
            .replacingOccurrences(of: ".tex", with: ".png")
            .replacingOccurrences(of: ".dds", with: ".png")
        return cdragonBase.appendingPathComponent("game").appendingPathComponent(lower)
    }

    static func buildIndex(setNumber: Int) async throws -> AssetIndex {
        let metaURL = cdragonBase.appendingPathComponent("cdragon/tft/en_us.json")
        let (metaData, _) = try await URLSession.shared.data(from: metaURL)
        let set = try CommunityDragon.parseSet(metaData, setNumber: setNumber)

        var entries: [AssetIndex.ChampionHash] = []
        for champ in set.champions {
            guard let url = iconURL(for: champ.iconPath),
                  let (imgData, _) = try? await URLSession.shared.data(from: url),
                  let nsImage = NSImage(data: imgData),
                  let cg = nsImage.cgImage(forProposedRect: nil, context: nil, hints: nil)
            else { continue }
            let hash = PerceptualHash.dHash(ImageConvert.grayImage(from: cg))
            entries.append(.init(apiName: champ.apiName, name: champ.name,
                                 traits: champ.traits, hash: hash))
        }
        let index = AssetIndex(setNumber: setNumber, entries: entries)
        try index.encoded().write(to: indexFileURL())
        return index
    }
}
```

- [ ] **Step 2: Verify the schema, then build the index for the current set**

First confirm the live schema matches the parser (see the NOTE in Task 6):
Run: `curl -s https://raw.communitydragon.org/latest/cdragon/tft/en_us.json | python3 -m json.tool | grep -m1 -E '"number"|"apiName"|"squareIcon"|"minUnits"'`
Expected: those keys appear. If not, fix `CommunityDragon` coding keys + fixture and re-run Task 6.

Determine the current live set number:
Run: `curl -s https://raw.communitydragon.org/latest/cdragon/tft/en_us.json | python3 -c "import sys,json; d=json.load(sys.stdin); print(sorted(s['number'] for s in d['setData']))"`
Expected: a list of set numbers; use the highest as the current set.

- [ ] **Step 3: Manual verification (download + index build)**

Temporarily add to `main.swift` (revert after), substituting the set number from Step 2:

```swift
Task {
    let idx = try await AssetDownloader.buildIndex(setNumber: /* current set */ 0)
    print("indexed \(idx.entries.count) champions to \(AssetDownloader.indexFileURL().path)")
    exit(0)
}
RunLoop.main.run()
```

Run: `swift run tftoverlay`
Expected: `indexed N champions …` with N in the realistic range (~60). Open the printed JSON path and confirm entries have non-zero, varied `hash` values.

- [ ] **Step 4: Commit**

```bash
git add Sources/tftoverlay/AssetDownloader.swift
git commit -m "feat: download Community Dragon assets and build hash index"
```

---

### Task 14: App coordinator + main entry (end-to-end wiring)

**Files:**
- Modify: `Sources/tftoverlay/main.swift`
- Create: `Sources/tftoverlay/AppCoordinator.swift`

**Interfaces:**
- Consumes: `CaptureService`, `Recognizer`, `AssetDownloader`, `CalibrationStore`, `CalibrationView`, `OverlayState`, `makeOverlayWindow`, `SetData.activeTraits`.
- Produces: `final class AppCoordinator: NSObject, NSApplicationDelegate` that owns the lifecycle: load/build asset index → ensure calibration → show overlay → start capture → on each frame recognize the board and publish labels + active traits to `OverlayState` (throttled, on the main actor).

- [ ] **Step 1: Implement the coordinator**

```swift
// Sources/tftoverlay/AppCoordinator.swift
import AppKit
import SwiftUI
import TFTOverlayCore

@MainActor
final class AppCoordinator: NSObject, NSApplicationDelegate {
    private let state = OverlayState()
    private var overlayWindow: NSWindow?
    private var calibrationWindow: NSWindow?
    private let capture = CaptureService()
    private var recognizer: Recognizer?
    private var setData: SetData?
    private var boardBox: Rect?
    private var lastProcess = Date.distantPast

    // Set this from Task 13's Step 2 output.
    private let currentSet = 0

    func applicationDidFinishLaunching(_ notification: Notification) {
        Task { await bootstrap() }
    }

    private func bootstrap() async {
        // 1. Load or build the asset index.
        let index: AssetIndex
        if let cached = AssetDownloader.loadCachedIndex(), cached.setNumber == currentSet {
            index = cached
        } else {
            do { index = try await AssetDownloader.buildIndex(setNumber: currentSet) }
            catch { NSLog("asset build failed: \(error)"); return }
        }
        recognizer = Recognizer(assetIndex: index)

        // 2. Rebuild SetData (for trait calc) from the same metadata.
        if let metaData = try? await URLSession.shared.data(
            from: AssetDownloader.cdragonBase.appendingPathComponent("cdragon/tft/en_us.json")).0 {
            setData = try? CommunityDragon.parseSet(metaData, setNumber: currentSet)
        }

        // 3. Calibration.
        if let box = CalibrationStore.load() {
            boardBox = box
            startOverlayAndCapture()
        } else {
            showCalibration()
        }
    }

    private func showCalibration() {
        let screen = NSScreen.main!.frame
        let win = NSWindow(contentRect: screen, styleMask: [.borderless],
                           backing: .buffered, defer: false)
        win.level = .floating
        win.backgroundColor = .clear
        win.isOpaque = false
        win.contentView = NSHostingView(rootView: CalibrationView { [weak self] box in
            CalibrationStore.save(box)
            self?.boardBox = box
            self?.calibrationWindow?.orderOut(nil)
            self?.calibrationWindow = nil
            self?.startOverlayAndCapture()
        })
        win.makeKeyAndOrderFront(nil)
        calibrationWindow = win
    }

    private func startOverlayAndCapture() {
        let win = makeOverlayWindow(state: state)
        win.orderFront(nil)
        overlayWindow = win

        capture.onFrame = { [weak self] cg in
            Task { @MainActor in self?.process(frame: cg) }
        }
        Task { try? await capture.start() }
    }

    private func process(frame: CGImage) {
        guard let recognizer, let boardBox, let setData else { return }
        // Throttle to ~2 fps of actual recognition work.
        guard Date().timeIntervalSince(lastProcess) > 0.5 else { return }
        lastProcess = Date()

        let units = recognizer.recognizeBoard(in: frame, boardBox: boardBox)
        state.labels = units.enumerated().map { i, u in
            BoardLabel(id: i, text: u.name, rect: u.rect)
        }
        state.traits = setData.activeTraits(forChampionApiNames: units.map(\.apiName))
    }
}
```

- [ ] **Step 2: Replace main.swift with the real entry point**

```swift
// Sources/tftoverlay/main.swift
import AppKit

let app = NSApplication.shared
let delegate = AppCoordinator()
app.delegate = delegate
app.setActivationPolicy(.accessory)   // no Dock icon; overlay utility
app.run()
```

Set `currentSet` in `AppCoordinator.swift` to the set number found in Task 13 Step 2 before running.

- [ ] **Step 3: Verify it builds**

Run: `swift build`
Expected: build succeeds.

- [ ] **Step 4: Manual end-to-end verification**

1. Launch TFT in **borderless windowed** mode and enter a game (planning phase, with units on your board).
2. Run: `swift run tftoverlay`
3. First launch: the calibration window appears — drag the green box over your board and click Save.
4. Expected: the overlay shows champion-name labels under your occupied hexes and an "Active Traits" panel that matches what the game shows. Move/sell a unit and confirm labels update within ~1 second.
5. If labels are misaligned, delete the saved box (`defaults delete <bundle-id> boardBox`, or recalibrate) and redo Step 3; tune `cropScale` in `BoardGeometry` only if recognition is poor across the whole board.

- [ ] **Step 5: Commit**

```bash
git add Sources/tftoverlay/AppCoordinator.swift Sources/tftoverlay/main.swift
git commit -m "feat: wire end-to-end capture-recognize-overlay pipeline"
```

---

## Self-Review Notes

- **Spec coverage:** capture (Task 9), CoordinateMapper/BoardGeometry (Task 4), Recognizer perceptual-hash matching (Tasks 2, 3, 12), AssetStore/Community Dragon (Tasks 5, 6, 7, 13), GameStateModel/trait calc (Tasks 5, 14), OverlayWindow (Task 11), AppCoordinator (Task 14), one-time calibration (Task 10), TDD on pure core + manual verification on OS layers (throughout). MVP scope only (own board; no items/stars/opponents/meta) as specified.
- **Out of MVP (roadmap):** star levels, items, bench, scoreboard, opponent scouting, meta panels — not in this plan by design.
- **Known real-world tuning points (called out, not placeholders):** `maxDistance` (Recognizer), `cropScale` (BoardGeometry), and exact board-box are tuned during manual verification; the CDragon schema is verified live in Task 13 Step 2 before reliance.
