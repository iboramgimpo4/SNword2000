# 수능단어2000 (SNword2000)

수능 대비 영단어 2,000개 학습 웹앱 (PWA).

- 단어·뜻·영영 정의·예문: Supabase `words` 테이블 2,000행
- 예문 그림 `img/{번호 4자리} {단어}.jpg` 2,000장
- 음원 `audio/{번호 4자리} {단어}_word.mp3`, `audio/{번호 4자리} {단어}_defex.mp3`
- 로그인/진도/퀴즈 기록: Supabase Auth + `profiles`, `progress`, `quiz_results`, `day_done`

## 배포

GitHub Pages, `main` 브랜치 루트.

## 설정

`config.js`의 `SB_URL`, `SB_KEY`는 Supabase 프로젝트 URL과 anon public 키입니다(공개되어도 되는 키이며, RLS로 보호됩니다).
