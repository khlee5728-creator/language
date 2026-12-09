# 영어학 특강 (Topics in English Linguistics) — 작업 표준

경기대학교 2026-2학기 · 교재 *An Introduction to Language* 11th ed. (Fromkin·Rodman·Hyams, Ch.1–6)
공개 배포: https://khlee5728-creator.github.io/language/ (repo: khlee5728-creator/language, **public**)

이 문서는 이 저장소에서 작업하는 모든 세션이 지켜야 할 표준이다. 아래 규칙과 어긋나는 요청이
들어오면 실행 전에 충돌을 알릴 것.

## 1. 절대 규칙 (안전선)

- **push는 사용자가 명시적으로 요청할 때만.** 커밋도 요청 기반. 어떤 작업 완료도 push 승인을 함의하지 않는다.
- **시험·평가 자료는 원격에 절대 반영 금지.** `.gitignore`가 1차 방어(`exams/`, `*중간고사*`, `*기말고사*`, `*시험*`, `*정답*` 등)하지만, 스테이징 전 `git status`에서 시험 관련 파일이 없는지 항상 육안 확인한다. repo가 public임을 기억할 것.
- **교재 원문 축자 복제 금지.** 공개 자료에는 짧은 섹션 제목·예문+출처 표기만 허용, 본문 설명은 자체 표현으로 재구성. 출처 표기는 복제 허가가 아니다. 연습문제 번호 인용은 실물에서 검증된 것만(검증됨: Ch.1 p.28 Ex.2 · Ch.5 p.210 Ex.1·2, p.212 Ex.6, p.213 Ex.9·13).
- **교재 카툰(Herman, Peanuts 등)·기존 캐릭터·특정 작가 화풍 모사 금지** — 오리지널 창작만.

## 2. 인용 정책

- 쪽수는 **인쇄 교재의 쪽 번호**로 표기한다 (학생은 PDF가 아니라 인쇄본을 본다).
- PDF↔인쇄 쪽 매핑: 인쇄 p.1–26 → PDF 인덱스 +21, p.27/28 → PDF 50/51, p.29+ → +25.
- 페이지 인용을 새로 달 때는 scratchpad 추출본(`textbook_chN_bookA-B.txt`, `BOOK PAGE N` 마커)이나
  원본 PDF에서 검증 후 표기. 추정 인용 금지.

## 3. 에디토리얼 디자인 시스템 (전 덱 공통)

에셋: `slides/assets/editorial-theme.css` + `slides-editorial.js`(레일·킥커·폴리오 주입, v5부터 섹션 위계 경로·목차 들여쓰기, v3부터 휴대폰 세로 화면에만 '가로 전체화면' 버튼 — 터치·세로·폭 600px 미만 조건, 전체화면·방향 고정 미지원 브라우저(아이폰)에선 미생성) +
`slides-media.css/js`(TTS·영상·자막) + reveal.js 5.1.0 CDN, 스테이지 960×700, `center:false`.

- **헤더/타이틀은 교재 섹션 제목 그대로(verbatim).** 임의 요약·의역 금지. 히어로 워드(개념어 초대형 타이포) 금지 — 교재 정합성이 우선.
  한 섹션이 여러 장에 걸치면 **같은 섹션 제목을 반복**한다(서술형 제목·"제목 · 부연" 금지, 2026-09-28 전 덱 통일). 요약 슬라이드 제목은 `Summary`.
  h2가 섹션 X이면 X의 상위 섹션 경로(장 제목 제외, 교재 제목 그대로)를 `<section data-path="Phonemes: The Phonological Units of Language › Complementary Distribution">`로 단다(최상위 섹션은 생략).
  slides-editorial.js(v5+)가 킥커 같은 줄에 이탤릭으로 붙이며, 길어서 두 줄이 되면 맨 위부터 `…`로 접는다. 교재에 없는 번호는 쓰지 않는다. 예외: 영상·ENRICHMENT·NEXT WEEK 슬라이드.
  위계는 추측하지 않고 교재 차례(책 앞부분 Contents의 들여쓰기)와 본문 제목 서체(밑줄 있는 큰 제목 = 2단계, 밑줄 없는 작은 굵은 제목 = 3단계)로 확인한다. 내용상 하위로 보여도 교재가 같은 단계로 찍었으면 같은 단계다(W13 Feature Values, W7 Wh Questions, W11 Voiced and Voiceless Sounds 전례, 2026-11-21 전 덱 대조). 목차 슬라이드의 들여쓰기도 같은 위계를 따른다.
- **제목 크기 규칙(v15)**: 제목 글자 수로만 정한다. ≤30자 기본 46px(인라인 지정 없음) · 31–42자 `font-size:40px` · 43자 이상 `font-size:36px`.
  두 줄이 되면 테마의 `text-wrap: balance`가 고르게 나눈다. 본문 공간이 부족하다고 제목을 임의로 줄이지 말고 본문을 조정한다.
- **섹션 완전성**: 주차 범위의 교재 섹션은 하나도 건너뛰지 않는다. 덱 신설·개편 시 챕터 헤딩 목록을 추출해 체크리스트로 대조.
- **킥커 문법**: 내용 `CH.n P.{시작쪽}`(쪽수만, 상위 섹션은 data-path로) / 미디어 `… · FIGURE|CARTOON|VIDEO|3D MODEL` / 퀴즈 `CH.n · PRACTICE|EXERCISE nn` / 요약 `CH.n · SUMMARY` / 목차 `WEEK n · CONTENTS · CH.n PP.a–b` / 교재 밖 보충 `ENRICHMENT · BEYOND THE TEXTBOOK`. 구분자는 ` · `.
- **목차 슬라이드**: 책 차례식(`recap tight outline` + `.pg` 시작 쪽수). 하위 섹션은 `<li class="lv2|lv3">`로 들여 쓰고 순번은 숨긴다(목차에 보이는 상위 항목 수만큼 한 단계씩).
- **폴리오**: `N / total` (slides-editorial.js 자동) — 코스명 등 다른 텍스트 금지.
- **챕터 악센트**: W1 `#2b3a67` · Ch.1 `#7a2e2e` · Ch.2 `#2e5941` · Ch.3 `#4a2e5c` · Ch.4 `#8a5a20` · Ch.5 `#24513f` · Ch.6 `#6e1f28`.
- 이모지·색 상자·그라데이션 금지. 헤어라인과 타이포그래피로만 위계 표현.
- **서체 역할**: Playfair Display=제목 · Lora=영문 본문/예문(예문·인용은 이탤릭) · Space Grotesk=킥커/라벨/번호 · Noto Serif KR=국문.
  국문 혼용 블록(.lead/.def/.tr/.mcq-opt/.mcq-explain/.recap)은 `'Lora','Noto Serif KR'` 순으로 지정해 영문은 항상 Lora로 찍히게 한다(굵기 400 통일). 영문에 Noto Serif KR을 직접 지정하지 않는다. 필기체 그림 전용: Playwrite US Trad(W13 17번 — 교재 p.226 손글씨 그림은 복제하지 않고 같은 낱말 쌍을 글꼴로 새로 조판).
- **요점 목록(.quote-stack) 규칙(v11)**: 재구성한 요점은 **정체** + 줄 사이 헤어라인(불릿 기호 없음). 줄 안에서 언급되는 예문·단어(use–mention)는 `<i>`, 강조어는 `<b>`. 예문 자체를 나열하는 블록(This is the house that Jack built…, 최소대립쌍 등)만 `quote-stack ex`로 표시해 이탤릭 유지. 요점 문장을 이탤릭으로 쓰지 않는다(이탤릭=예문·인용 전용).
- **예시 묶음(.gloss-set) 규칙(v17)**: 대표 예시 줄(`.sent`)은 **24px 하나로** 쓴다(인라인 크기 지정 금지 — 길면 줄을 나누거나 단 폭을 조정).
  문장 예문은 `.sent` 그대로(문장 전체 이탤릭), 낱말·형태 예시는 `.sent pair`: 인용된 형태만 `<i>`, 발음 표기 `[ ]`·뜻풀이 `" "`·화살표·설명은 정체.
  뜻풀이가 딸린 낱말 쌍이 여러 줄이면 `.pairs2`(두 열, 18px)로 모두 같은 크기로 놓는다 — 첫 쌍만 크게, 나머지를 작은 부연 줄에 넣지 않는다(W13 22번·W14 26번 전례).
- **작은 회색 주석 규칙(v16)**: 작은 회색 **이탤릭**은 (1) 출처 표기 `(cf. textbook Ch.n, p.x)`·표나 그림의 원전 표시, (2) 그림 캡션(`.tree-cap`)과 읽는 법 범례(`? = odd`, `Rows = manner…`)에만 쓴다.
  언어에 관한 **내용이 있는 주석은 작은 회색 정체**로 쓰고(`.fnote`·`.fn`·`.ex-note`·`.etym`은 정체), 그 안의 예문·언급된 낱말만 `<i>`, 뒤에 붙는 출처만 `<i>(cf. …)</i>`.
  교재의 핵심 정의·요점은 주석으로 내리지 말고 본문(`.lead`·`.quote-stack`)에 둔다(W13 15·22번 전례). 국문(`.ko-supp`)은 어디에 들어가도 이탤릭이 되지 않는다(테마가 강제).
- **2단 구분선 규칙(v16)**: 세로줄은 2단 배치(`.cols`/`.cols-even`)의 것이다. 오른쪽 단에 무엇이 오든(요점 목록·표·예문·그림) 단 사이 한가운데에 긋고, 두 단 중 긴 쪽 높이까지 내려온다(테마가 자동으로 그림 — 덱에서 따로 넣지 않는다).
  요점 목록(`.quote-stack`) 자체에는 세로줄이 없다. 단 간격을 바꿀 때는 `gap`이 아니라 `--cols-gap`을 쓴다(`style="--cols-gap:36px;"`) — `gap`을 직접 쓰면 줄이 한가운데에서 벗어난다.
  왼쪽 단 내용이 290px을 넘으면 줄을 넘어가므로 `grid-template-columns: max-content minmax(0,1fr)` 등으로 단 폭을 맞춘다(W5 22번 전례).
- **표 규칙(v14)**: 기본 테마(linguistics-theme)의 `.reveal table th`는 색 헤더·격자·0.7em이라 에디토리얼과 충돌 → editorial-theme.css가 같은 특이도로 헤어라인 표로 재정의한다.
  덱별 표 스타일은 반드시 `.reveal table.xxx th/td` 형태로 써야 기본 테마를 이긴다(`.xxx th`만 쓰면 기본 테마가 이겨 색 헤더·큰 글자·헤더 겹침이 생김 — W9 s20 사고). 헤더는 `white-space: nowrap`.
- **국문 부연(.ko-supp) 규칙**: 본문은 영어가 기본이고 국문은 토글로 숨길 수 있으므로, 국문 줄은 **바로 위 영문의 요지 한 문장(의역)**으로 한정한다.
  영문에 없는 보충·심화 내용을 국문에만 두지 않는다(필요하면 영문 본문 또는 발표자 노트로). 국문 대응 용어는 괄호 병기 "파생(derivation)".
  예외로 허용: 목차·다음 주 범위·쪽수·카툰 출처 같은 메타 안내.
- **국문을 붙이는 자리(v16)**: (1) 내용 슬라이드마다 **중심 문장**(정의 칸 `.def`, 없으면 첫 도입 문장, 좌우로 나란한 두 단만 있는 장은 그 아래 결론 문장)에 국문 한 줄은 필수.
  (2) 맺음 문장에는 새 개념·용어나 결론이 담길 때만 붙이고, 앞 내용을 되풀이하거나 예만 드는 문장에는 붙이지 않는다.
  (3) 요점 목록 줄(`.quote-stack`), 좌우로 나란한 세부 문장, 표, 예문, 캡션에는 붙이지 않는다. (4) 화면의 국문은 모두 '가 한국어' 토글로 숨겨져야 한다:
  국문은 반드시 `.ko-supp`로 쓴다(예시 묶음 아래는 `<div class="tr ko-supp">`, 그림 안 글자도 `class="ko-supp"`). `.tr`에 국문을 그대로 쓰면 토글이 안 먹는다.
  예외: 목표·목차 같은 목록 슬라이드(W1 6번), 자리가 없어 중심 문장의 국문이 정의 칸 국문에 합쳐진 장(W7 4번), 언어 자료로 쓰인 한국어 낱말(W2 그림의 "개!", W13 23번).
  줄을 늘리면 넘침·쪽 번호 겹침이 생기기 쉬우니 추가 뒤 반드시 검증한다.
- **대시 규칙**: 제목·라벨·버튼 구분자 ` · ` / "용어: 설명"은 콜론 / 삽입·부연은 쉼표(대등절은 세미콜론) / 국문은 콜론·마침표(국문에 em dash 금지) / 범위는 en dash(pp.1–15) / 어두 연쇄 표기는 하이픈(nk-).
  em dash( — )는 **진짜 끊김·수사적 전환에만, 슬라이드당 최대 1개**. 예외: 서지 표기(11TH ED. — 저자), 카툰 대사·자막 큐 원문.

## 4. 미디어 표준

### AI 카툰 영상 (상세: docs/AI영상_제작가이드.md)
- 고정 출연진: 파랑 후드 남(갈색 머리)·보라 티 남(은발)·민트 자켓 여(단발)·주황 스웨트 여(긴 머리)·갈색 토이푸들. 화풍: W3–W7 한국 웹툰 2D / W9–W14 파스텔 3D.
- **시안은 반드시 기준 프레임을 참조 이미지로** 생성(P1: W2 시작프레임 job `720de8f0-51c2-4d62-b63c-37cbdc5845ed` / P2: W9 시안 job `8e15f312-64f9-4952-8148-ba5140ea1499`). 참조 없이 만들면 캐릭터가 달라진다(W11 사고 전례).
- **컷 경계는 OpenCV 프레임 차분, 발화 구간은 오디오 RMS로 실측**(scratchpad `contact_sheet.py`, `measure_speech.py`). 화면 추정 금지.
- **자막 표준**: 들리는 대사는 `.cue.sub`에 **말한 문장 그대로** 전사 + 키워드 `<b>` 강조 + 필요 시 `.gl` 주석. 말풍선(shout/think)은 **무성 채널 전용**(강아지 think 펀치라인, 동물 SFX). 음성과 다른 텍스트를 화면에 띄우지 않는다.
- **한글 병기(v6)**: 자막·think 큐마다 `<span class="ko">의역 한 줄</span>`을 원문 뒤(.gl 앞)에 둔다. 우상단 '가 한국어' 토글(.hide-ko)로 함께 숨겨짐. 릴스 빌더는 덱의 `.ko`를 번역 원본으로 읽으므로 번역은 덱에서만 고친다. think 말풍선은 자막과 같은 반투명 다크(화면 가림 최소화).
- 노출 부족 시 `data-slow`(슬로모) — 완전 정지(hold)는 금지. 대사 길이∝노출: 최소 max(1.6s, 글자수÷12s).
  마지막 think 펀치라인은 `data-end`를 영상 길이보다 크게 두어 재생 종료 후 마지막 프레임에도 남긴다(v7, W3·W5). 말장난은 `<b>`로 강조(think 안의 `<b>`도 앰버).
- 재생은 수동 ▶ Play(자동재생 금지), 소리 기본 ON(차단 시 음소거 폴백). **1회 재생 후 자동 종료** — `loop` 속성 금지(슬로모 배속은 ended 시 원복, Play 재클릭 시 처음부터).
- **AI 생성 표시 의무**: 카툰 영상마다 "AI-generated animation & voices" 크레딧 — slides-media.js가 자동 주입(v10)하므로 개별 덱에 넣지 않는다.

### 외부 강연 영상 (TED)
- **조건부 표준: 주차당 최대 1편, 교재 주제 직결 + 공식 임베드 확인될 때만.** 억지 채움 금지(W14는 의도적 공백).
  예외: **W11은 사용자 결정으로 2편**(2026-11-09) — Okrent "Why is English so confusing?"(TED-Ed, The Phonetic Alphabet 뒤) + Thum·Broadhurst "What happens in your throat when you beatbox?"(내시경, 성도 그림 바로 뒤 · 2026-11-09 이동). 수업 활용은 교수 재량.
  W7: Cameron Morin "What do all languages have in common?"(TED-Ed지만 ted.com/talks에 있어 임베드 가능) · W6: Emma Bryce "Buffalo buffalo…"(TED-Ed 링크 전용) — 2026-10-05 추가.
  W13: Gina Cooke "Why is there a 'b' in doubt?"(TED-Ed지만 ted.com/talks에 있어 임베드) — 링크 전용·연습 문제 뒤에서 도입 절 뒤 5번으로 이동(2026-11-21, sign/signal 직후).
  W12: Julian Treasure TED 슬라이드는 사용자 결정으로 3D 조음 모형 임베드 슬라이드로 대체(2026-11-15, 모음 절 끝 13번) — W12는 TED 없음.
  3D 조음 모형(별도 저장소 khlee5728-creator/vocal3d, 배포 주소 https://khlee5728-creator.github.io/vocal3d/): 임베드는 `data-src` iframe(해당 슬라이드에서만 로드) + `max-width:none`(Reveal의 iframe 95% 제한 해제) + 125% 크기를 0.8배로 축소(넓은 배치 유지) + 새 탭 버튼 + `video-print-note`. 슬라이드 안에서 모형이 받는 창은 893×588(탭 배치)이라, 먼저 열 탭을 주소로 정한다: W12 13번 임베드와 W12 5번·13번의 새 탭 버튼은 `?tab=vowels`(2026-12-09), 자음을 다루는 W11 10번 버튼은 옵션 없이.
- 패턴: `embed.ted.com` iframe + "Watch with subtitles (EN·한국어) · ted.com ↗" 새 탭 버튼 + `video-print-note` + 발표자 노트에 수업 시청 추천 구간.
- 임베드는 자막 제어 불가(파라미터 무시) — 자막 필요 시 ted.com 새 탭이 유일한 방법.
- TED-Ed(유튜브 호스팅)는 임베드 차단(오류 153) — 링크 전용 슬라이드로만. 단, ted.com/talks에도 올라간 TED-Ed는 TED 자체 플레이어(hls.ted.com)로 재생돼 임베드 가능 — embed 페이지에 `<video>`가 있는지로 판별.
- 삽입 전 슬러그·임베드 URL이 200인지 검증한다.

## 5. 검증 의무

덱을 수정하면 `/verify-decks`(.claude/skills/verify-decks)를 실행해 통과시킨 뒤 보고한다.
통과 기준: 세로 오버플로우 0(MCQ 해설 열림 포함) · 가로 넘침 0 · 쪽 번호 겹침 0(쪽 번호는 648px 고정, 700px 기준으로는 안 잡힘) · 영상 메타데이터 로드 · 큐 존재.
커스텀 CSS/JS 수정 시 참조하는 모든 덱의 `?v=N`을 올린다(브라우저 캐시).

## 6. 기술 노트 (함정 목록)

- 로컬 서버: `preview_start`의 "English Linguistics"(launch.json, python http.server 8130).
  **Range 미지원 → 영상 시킹 불가** — 위치 확인은 실재생 또는 OpenCV 프레임으로.
- 숨김 브라우저 팬: 스크롤 후 리페인트 안 됨(빈 스크린샷) → body zoom 축소 캡처나 JS 기하값으로 검증.
  백그라운드 탭은 setTimeout 스로틀링 → 순회 스캔은 대기 없는 동기 루프로.
- `preload="metadata"`는 `loadeddata`를 안 쏨 → `loadedmetadata` + readyState로 판정.
- Higgsfield 프리셋 알림 → 안내된 `declined_preset_id`로 즉시 재제출.

## 7. 문서 맵

| 문서 | 내용 |
|---|---|
| `docs/TRD.md` | 기술 아키텍처·에디토리얼 시스템 명세 |
| `docs/AI영상_제작가이드.md` | 영상 파이프라인·화풍·자막/말풍선·파일 규격 |
| `docs/AI영상_스토리보드_W3-W14.md` | 클립별 샷 테이블·프롬프트·변경 이력 |
| `docs/PRD.md` | 과목·산출물 요구사항 |
