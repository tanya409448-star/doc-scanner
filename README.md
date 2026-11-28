# 수료증 스캔 (doc-scanner)

휴대폰으로 수료증·자격증을 찍으면 **서류 스캔처럼 반듯하게 보정**해 **한 장짜리 PDF**로 만들고,
안드로이드 공유 화면을 거쳐 **Gmail에 PDF가 첨부된 채로** 열리게 하는 정적 PWA입니다.

- 배포: https://tanya409448-star.github.io/doc-scanner/
- 앱 v1.1.0 / 서비스워커 캐시 `doc-scan-v2`
- 외부 라이브러리·CDN 없음(모두 오프라인 동작), 로그인·서버 없음

## 만든 방식

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 전체(화면·카메라·문서 검출·원근 보정·PDF 생성) |
| `sw.js` | 앱 껍데기 캐시(오프라인 실행). 파일을 고치면 `CACHE_VERSION`을 올립니다 |
| `manifest.webmanifest` | 설치(홈 화면에 추가) 정보 |
| `icon-192.png` / `icon-512.png` | 아이콘 (`tools/make_icons.py`로 생성) |
| `tools/e2e_mobile.py` | 헤드리스 크롬 390×844 실기기 흐름 검증(96항목) |
| `tools/e2e_live.py` | 배포된 실제 주소 검증(HTTP·SW·설치 가능성·오프라인·PDF) |
| `preview/` | 화면 캡처 |

## 동작 요약

1. **촬영** — 앱 안 `getUserMedia` 카메라(권한 거부·미지원이면 파일 입력으로 폴백).
   외부 카메라 앱을 띄우면 안드로이드가 백그라운드 PWA를 회수하는 문제가 있어 앱 안에서 찍습니다.
   촬영본은 긴 변 2400px JPEG(품질 0.9).
2. **자동 문서 검출** — 축소본(360px)에서 Otsu 이진화 → 가장 큰 밝은 연결 요소 →
   볼록 껍질의 최소 면적 사각형 + 사방 극점 사각형(사다리꼴 대응). 실패하면 화면 전체.
   네 모서리 핸들(터치 영역 52px)을 끌어 미세 조정.
3. **스캔 보정** — 원근 변환(호모그래피 + 쌍선형 보간) → 조명 얼룩 제거(지역 최대 밝기 지도) →
   백분위 대비 스트레치 → 약한 언샤프 마스크. `깔끔한 스캔`(흑백·흰 배경) 기본, `원본 색 유지` 선택.
4. **PDF 1장** — A4(595.28×841.89pt)에 여백 16pt로 맞춰 JPEG(DCTDecode) 삽입, 직접 쓴 최소 PDF.
   파일 이름 `수료증-YYYYMMDD-HHMMSS.pdf`.
5. **전달** — `navigator.share({files:[pdf]})`로 공유 시트 → Gmail 첨부. 미지원이면 다운로드 + 안내.
6. **보관함** — IndexedDB(`doc-scanner` DB의 `scans`)에 PDF·JPG·썸네일 보관, 다시 보내기·PDF 저장·이미지(JPG) 저장·크게 보기·삭제.
7. **이미지 저장** — 미리보기·보관함·크게 보기 화면의 `🖼️ 이미지로 저장`이 `수료증-YYYYMMDD-HHMMSS.jpg`를 다운로드 폴더로 내려보내 갤러리 앱에서도 열립니다(안드로이드 크롬은 처음 한 번 '여러 파일 다운로드 허용'을 물을 수 있음).

## 고칠 때

```bash
# 로컬 확인
python3 -m http.server 8000 --directory apps/doc-scanner   # http://localhost:8000/

# 검증 (playwright chromium 필요)
LD_LIBRARY_PATH=/workspace/tmp/libs python3 apps/doc-scanner/tools/e2e_mobile.py
LD_LIBRARY_PATH=/workspace/tmp/libs python3 apps/doc-scanner/tools/e2e_live.py

# 아이콘 다시 만들기
python3 apps/doc-scanner/tools/make_icons.py
```

고친 뒤에는 `sw.js`의 `CACHE_VERSION`을 올리고, GitHub `tanya409448-star/doc-scanner`
저장소(main)에 올리면 Pages가 자동으로 다시 배포합니다.
