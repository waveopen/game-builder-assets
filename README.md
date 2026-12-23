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

합계 **238개 WebP** (캐릭터·성 180 + 배경 58).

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

## 알파 처리 메모

- 스프라이트 180종은 원본 화이트 배경 시트(1024×1024)에서 배경 제거·내부 배경 구멍(활 고리·다리 사이 등) 제거·3px 경계 디프린지·접지 그림자 제거 후 256×256으로 리샘플한 RGBA WebP입니다.
- 배경 58종은 원본 RGB WebP(1024×576)를 그대로 포함합니다.
