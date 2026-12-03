# 모아노트 · Local Notes

기기에 저장되는 개인 로컬 노트 앱입니다. 폴더, 즐겨찾기, 검색, JSON 백업을 지원하고
모든 기록은 브라우저의 IndexedDB에만 보관됩니다.

- 앱: https://tarrypotter.github.io/localnotes/
- 설치: iPhone은 Safari 공유 → "홈 화면에 추가", Android·데스크톱은 주소창의 설치 버튼
- 오프라인: 서비스 워커가 앱 셸을 캐시해 인터넷 없이도 열고 기록할 수 있습니다.

## 파일 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 전체 (UI·스타일·로직 단일 파일) |
| `manifest.webmanifest` | PWA 매니페스트 (standalone, 테마 컬러, 아이콘) |
| `sw.js` | 서비스 워커 (앱 셸 프리캐시, 오프라인 폴백, 구버전 캐시 정리) |
| `icons/` | 앱 아이콘 (192·512, maskable, apple-touch 180, favicon 32, SVG 원본) |
