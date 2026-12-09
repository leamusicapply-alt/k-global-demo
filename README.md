# k-global-demo

K-브랜드 글로벌 로컬라이징 샘플 페이지 (B2B). GitHub Pages로 배포되는 정적 1페이지 데모입니다.

- 라이브(배포본): https://leamusicapply-alt.github.io/k-global-demo/
  — 실제 서비스는 `leamusicapply-alt.github.io` 저장소의 `k-global-demo/` 폴더에서 배포됩니다.
  이 저장소는 같은 파일의 사본입니다(새 저장소로 Pages를 켤 수 없어 서브폴더 배포로 전환).
- 브랜드별: `?b=anoetic`, `?b=haruhuga`, `?b=ondo`, `?b=orlic`, `?b=danha`
- 문의 CTA: `mailto:haewonlim.w@gmail.com`

## 구성

```
index.html                 단일 페이지 (CSS/JS 인라인, 외부 의존성 없음 · GA4 제외)
assets/demo-short.mp4      15초 9:16 샘플 숏폼 (독일어 VO + 자막, 1080×1920, h264/aac)
assets/demo-short-poster.jpg  영상 포스터
assets/og.jpg              링크 미리보기 이미지 (1200×630)
```

## 샘플 숏폼 제작

`?b=` 파라미터와 무관하게 모든 브랜드에 동일한 형식 샘플 1편이 노출됩니다.
범용(브랜드 미지정) 데모 제품으로 제작했고, 페이지 하단에 그 사실을 명시했습니다.

- 15.2초 / 1080×1920 / 30fps / h264 CRF25 / aac 128k / 3.0MB
- 독일어 보이스오버: de-DE-TanjaNeural (edge-tts), 독일어 자막 번인
- 배경음: 생성형 미니멀 앰비언트 (15초 구간 사용, -15 LUFS)

## GA4

`G-1G6L2NN3GH` / gtag.js. 발생 이벤트:

| 이벤트 | 파라미터 | 발생 시점 |
| --- | --- | --- |
| `demo_view` | `brand`(anoetic/…/default), `market`, `category`, `page_path` | 페이지 로드 |
| `cta_click` | `brand`, `cta`(nav/hero/sample/final) | 메일 CTA 클릭 |
| `brand_switch` | `brand`, `target` | 상단 브랜드 탭 클릭 |
| `video_play` / `video_complete` | `brand`, `video` | 샘플 영상 재생/완주 |

브랜드별 유입은 GA4 > 보고서 > 참여도 > 이벤트에서 `demo_view`를 `brand`로 나눠 확인합니다.
