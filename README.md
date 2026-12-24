# game-builder-assets

「게임 빌더」용 스프라이트·배경 에셋 모음 (정적 호스팅 / GitHub Pages).

## 구성

| 경로 | 내용 | 개수 | 규격 |
|---|---|---|---|
| `assets/{pixel,chibi,clay,fantasy}/chars/*.webp` | 4화풍 × 캐릭터 36종 | 144 | 256×256 RGBA WebP |
| `assets/{pixel,chibi,clay,fantasy}/castles/*.webp` | 4화풍 × 성/타워 9종 | 36 | 256×256 RGBA WebP |
| `manifest.json` | 캐릭터 36 + 성 9 목록, 스타일 4종 | — | JSON |
| `backgrounds/*.webp` | 배경 58종 | 58 | 1024×576 RGB WebP |
| `backgrounds-manifest.json` | 배경 58종 메타데이터(id·한글명·카테고리·파일) | — | JSON |
| `assets/retro8bit/chars/*.webp` | **확장 화풍 `retro8bit`** 캐릭터·몹·보스 36종 (hero·mob·mid·boss 각 9) | 36 | 256×256 RGBA WebP |
| `assets/retro8bit/castles/*.webp` | **확장 화풍 `retro8bit`** 성·타워 9종 (castle 3·tower 6) | 9 | 256×256 RGBA WebP |
| `backgrounds/retro8bit_*.webp` | **확장 화풍 `retro8bit`** 배경 12종 (`retro8bit_` 접두사) | 12 | 1024×576 RGB WebP |

합계 **238개 WebP** (캐릭터·성 180 + 배경 58) + **확장 57개** (retro8bit 스프라이트 45 + 배경 12) = **295개**.

## 확장 화풍: `retro8bit` (클래식 8비트 레트로)

기존 4화풍(`styles`)·36종 이름 체계는 그대로 두고, 별도 세트로 추가했다. 목록은 `manifest.json`의
`retro8bit` 객체(슬롯별 `name`/`ko`, 배경 `items`)에 있다.

```js
const RETRO8BIT_IMG_BASE = 'https://waveopen.github.io/game-builder-assets/assets/retro8bit/';
// 사용법: RETRO8BIT_IMG_BASE + folder + '/' + name + '.webp'
//   folder: hero/mob/mid/boss → 'chars', castle/tower → 'castles'
//   예) https://waveopen.github.io/game-builder-assets/assets/retro8bit/chars/knight.webp

const RETRO8BIT_BG_BASE = 'https://waveopen.github.io/game-builder-assets/backgrounds/';
// 사용법: RETRO8BIT_BG_BASE + id + '.webp'
//   예) https://waveopen.github.io/game-builder-assets/backgrounds/retro8bit_meadow_day.webp
```

## 사용 주소 (GitHub Pages)

```js
const ASSET_IMG_BASE = 'https://waveopen.github.io/game-builder-assets/assets/';
// 사용법: ASSET_IMG_BASE + style + '/' + (chars|castles) + '/' + name + '.webp'
//   예) https://waveopen.github.io/game-builder-assets/assets/pixel/chars/knight.webp

const BG_IMG_BASE = 'https://waveopen.github.io/game-builder-assets/backgrounds/';
// 사용법: BG_IMG_BASE + id + '.webp'
//   예) https://waveopen.github.io/game-builder-assets/backgrounds/meadow.webp
```

- 매니페스트: `https://waveopen.github.io/game-builder-assets/manifest.json`,
  `https://waveopen.github.io/game-builder-assets/backgrounds-manifest.json`
- raw 경로(백업): `https://raw.githubusercontent.com/waveopen/game-builder-assets/main/assets/...`

## 알파 처리 메모 (retro8bit)

- 스프라이트 45종은 3×3 원본 시트(1024×1024)에서 64×64 네이티브 픽셀 그리드로 줄여 16색 팔레트로 양자화한 뒤 4배 최근접(nearest) 업스케일한 256×256 RGBA WebP입니다. 흰 배경 제거·경계 프린지 정리·중앙 정렬(여백 16px)을 적용했습니다.
- 배경 12종은 512×288 네이티브 그리드에서 32색 팔레트로 양자화한 뒤 2배 최근접 업스케일한 1024×576 RGB WebP입니다.

## 알파 처리 메모

- 스프라이트 180종은 원본 화이트 배경 시트(1024×1024)에서 배경 제거·내부 배경 구멍(활 고리·다리 사이 등) 제거·3px 경계 디프린지·접지 그림자 제거 후 256×256으로 리샘플한 RGBA WebP입니다.
- 배경 58종은 원본 RGB WebP(1024×576)를 그대로 포함합니다.
