# Anoma run 후원증서 발급

이름을 입력하면 **Anoma run 2026 후원증서**를 PDF로 즉시 발급·다운로드하는 정적 사이트.

## 동작
- 후원자 이름 입력 → 실시간 미리보기
- `증서 다운로드 (PDF)` → `Anomarun_후원증서_{이름}.pdf` 저장
- 100% 브라우저 처리 (서버 불필요)

## 구조
```
index.html                  # 전체 (HTML/CSS/JS, 바닐라)
assets/certificate-bg.png   # 증서 배경 (Figma)
assets/seal.png             # 도장 레이어
assets/anoma-logo.png       # 로고 (배경 투명)
```

증서 텍스트 위치는 Figma 프레임(595×842) 좌표 기준이며 `index.html`의 `NAME` 상수로 조정한다.

## 로컬 실행
```bash
npx serve . -l 4173
```
