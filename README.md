# 상세페이지 메이커

**🔗 라이브 사이트:** [https://doowoki1.github.io/detail-page-maker/](https://doowoki1.github.io/detail-page-maker/)

상품 사진과 장점을 넣으면 쇼핑몰용 세로 상세페이지 이미지를 브라우저에서 무료로 만드는 정적 사이트입니다.

- 로그인 없음 · 워터마크 없음 · 횟수 제한 없음
- 사진은 서버로 전송되지 않음 (브라우저 Canvas 처리)
- 분량 선택: 짧은 / 중간 / 긴 길이
- 저장 폭: 860 / 848 / 1000 / 750px, PNG·JPG·분할 저장

## 배포 (GitHub Pages)

1. GitHub에 새 저장소를 만듭니다. (이름 후보: `detail-page-maker`, `sangse-feather`, `page-feather`)
2. 이 폴더 파일 전체를 저장소 루트에 올립니다.
3. Settings → Pages → Branch `main` / `(root)` 로 켭니다.
4. 도메인을 연결하면 `index.html`의 canonical과 `sitemap.xml`의 `REPLACE-WITH-DOMAIN`을 실제 도메인으로 바꿉니다.

## 2026-12-31 아임웹·카페24 비교 후 추가
- 섹션 켜기/끄기 (문제·장점·설명·정보표·사용법·FAQ·배송교환·구매유도)
- 상품 정보 표, 배송/교환 안내 섹션
- 템플릿 색상 스와치 미리보기, 포인트 색상 직접 선택, 글자 크기
- 판매처 프리셋: 쿠팡·스마트스토어 860 / 카페24 1000 / 아임웹·자사몰 1200 / 모바일 750
- 미리보기 확대, 상품명·설명 문구 복사, 작업 JSON 저장/불러오기
