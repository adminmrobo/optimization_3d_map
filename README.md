**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 좌표축 위의 그릇 — 3D 지도로 본 모델 최적화

가중치를 좌표축으로, 오차를 높이로 세운 3D 지도 위에서 모델 최적화를 보는 연구실 해설입니다. 미분이 처음인 분을 위한 입문 세 편 **「최적화 첫걸음」**(⓪ 인공지능 모델에서의 최적화 → ① 혹시… 미분 좋아하세요? → ② 공장에서 인공지능까지)도 함께 있습니다. 연구실 스킬 ai-lab-explainer v1.14("낮의 연구실", 흰 배경)를 따릅니다. 박사·조수 하루·초파리 연구원·주판봇과 인턴 시아·모아가 진행합니다.

- 사이트: https://adminmrobo.github.io/optimization_3d_map/
- 글 · 안상선 ((주)M-Robo 대표) · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 편 | 파일 | 내용 | 대결 |
|---|---|---|---|
| 목차 | `index.html` | 맨 위 "미분이 처음이라면 → 최적화 첫걸음" 띠와 난이도 얼굴표(하루 표정 4단계: 산책·오르막·등산·암벽), 그 아래 그릇 1~3편. 카드 여섯 장 모두 미리보기 그림과 난이도 배지 | — |
| 최적화 첫걸음 ⓪ (도입) | `first_step_0.html` | 인공지능 모델에서의 최적화 — 0.1 뉴런 하나 계산, 0.2 반복 학습 대시보드, 0.3 훈련·검증 성적표, 0.4 공장 B에서 다시 정비하기(피봇팅) → "고칠 방향은 누가 알려 주나?"로 ① 편에 연결 | — |
| 최적화 첫걸음 ① (입문) | `first_step_1.html` | 혹시… 미분 좋아하세요? — 프롤로그 → 준비운동(기울기 복습) → 1장 왜 쓰나(순간 변화·한계·기울기 0·편미분/전미분) → 2장 역사(연표·극한·한계혁명) → 3장 빵 공장(수입·비용·이윤, MR = MC, 조업중단점) | 많이 구울수록 이익일까? → 초파리 승 (F) |
| 최적화 첫걸음 ② (입문) | `first_step_2.html` | 4장 공장(사람 한 명 더, 라그랑지안과 λ = 한계비용, 오일러 정리, 미분방정식) → 5장 인공지능(경사하강과 미니 게임 「그릇에 공 넣기」, 연쇄법칙·역전파, 특성공학의 비선형성 vs 상호작용, 규제항) → 에필로그(시간·비용은 제조업 편) | 제곱항만 넣으면 다 될까? → 초파리 승 (F) |
| 1편 수학 편 | `1_math_map.html` | ① 단면과 한 걸음 ② 그래디언트와 법선(깃대와 그림자) ③ 헤시안·고유값·보폭 한계 ④ 안장점(감자칩) ⑤ 야코비안과 역전파 ⑥ 울타리를 따라 걷기(라그랑주 승수, 그림자 가격) | 기울기 0이면 바닥인가? → 초파리 승 (F) |
| 2편 실험실 편 | `2_experiment_lab.html` | ① 배치 크기(공 세 개 경주) ② 학습률 한계 ③ 가중치 4,416개 신경망의 단면 ④ 에포크와 과적합 | 작은 배치냐, 풀배치냐 → 조건부 (C) |
| 3편 화살표 밭 편 (입문) | `3_arrow_field.html` | 진짜 x·y·z 세 축 공간에서 ① 편미분(온도계) ② 그래디언트(나침반·등위면) ③ 발산(그물 상자·물감) ④ 회전(바람개비) ⑤ 라플라시안(이웃 여섯 집) | 겉모양으로 바람개비가 도는지 알 수 있나? → 초파리 승 (F) |

일곱 페이지 모두 흰 배경의 단일 HTML 파일입니다(외부 요청은 글꼴 하나). 3D는 Canvas 2D로 직접 그렸고, 끌거나 시점 버튼·화살표 키로 돌릴 수 있습니다. 페이지 끝에 지식 색인(`#kg`)과 온톨로지·서지 꾸러미(`#export`)가 있습니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 바탕 자료와 저작권

- matharium 인포그래픽 4장(곡면 감자칩의 기하, 벡터 미분 연산자, 나블라(Del) 연산자 — 3편의 바탕, 그래디언트·야코비안·헤시안), matheorems 영상(그래프 곡면의 야코비안과 법선), Machine Learning from Scratch 39편·43편(Facebook 릴스) — 사용자가 제공한 자료입니다. 원본 그림·영상·코드는 이 저장소에 넣지 않았고, 3D와 그래프는 모두 새로 그렸습니다.
- 39편·43편 설명글의 숫자는 영상 속 코드를 옮겨 실행해 그대로 재현되는 것을 확인했습니다(2편 정리의 검증 상자). 페이지의 실험은 같은 아이디어로 새로 짠 코드라 숫자가 조금 다릅니다.
- 논문: Dauphin 외(2014), Li 외(2018), Rumelhart·Hinton·Williams(1986), Goodfellow·Bengio·Courville(2016), Goyal 외(2017), He 외(2016), Ioffe·Szegedy(2015), Polyak(1964), Kingma·Ba(2015), Song·Ermon(2019), Gonzalez·Woods(2018), Knott(1911). 첫걸음 편: Leibniz(1684), Bussotti(2003), Lemaréchal(2012), Hoerl·Kennard(1970), Flux(1894)·HET website, 미적분 역사 자료(Il Giardino di Archimede, Wikipedia).
- 사용자 제공 자료(인포그래픽·영상)의 원 게시물 주소·게시일은 아직 받지 못해 "미확인"으로 적었습니다.
- 캐릭터 이름·설정·그림은 저작권자 안상선의 허락 없이 사용할 수 없습니다.

## 폴더

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

다시 만들기: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 주요 수치 (설명용 모형, 시드 고정)

| 실험 | 값 |
|---|---|
| 뉴런 하나 그릇의 바닥 (w, b), 오차 | (2.00, 1.01), 1.037 |
| 헤시안 고유값 · 학습률 한계 2/λmax | 1.99 · 5.99 · 0.334 |
| 카드 1,000장 본 뒤 오차: 풀배치 / 배치 10 | 8.020 / 1.068 |
| 100걸음 뒤 오차: 풀배치 / 배치 100 / 배치 10 | 1.037 / 1.039 / 1.068 |
| 안장 대결 멈춘 곳 오차: 초파리 / 주판봇 | 0.000 / 1.000 |
| 신경망(4·64·64·1, 가중치 4,416개) 20 에포크 검증 오차: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 과적합(훈련 40개): 검증 최저 에포크 · 1,500 에포크 뒤 훈련 / 검증 | 5 · 0.0002 / 0.243 |

## 표지

세 페이지 모두 표지 그림이 들어가 있습니다(`img/`, WebP 1600·960). 원본 PNG는 `img/src/`에 있고, 지시문은 `COVER_PROMPTS_optimization_3d_map.md`입니다.

## 고친 내역

- v2.8 (2026-11-22): 그릇 1~3편에 "AI 판단 코너 — 이 답을 그대로 믿어도 될까?" 추가(대결 뒤, 정리 앞, 상단 차례에 "AI 판단"). 설명용으로 꾸민 AI 답변 하나에 틀린 주장 셋 → 먼저 스스로 판단 → 접기 상자에서 박사의 판정과 근거 숫자. 1편: 학습률 0.5(한계 2 ÷ 5.99 ≈ 0.334, 배율 약 −2.0)·기울기 0 = 바닥?·음수 고유값. 2편: 훈련 오차만 보고 마지막 모델 고르기(조기 종료)·큰 배치는 무조건?·"보통 0.1". 3편: (y, x, 0) 바람개비·샘 발산 1?(실제 3)·원통 각도 기울기 그대로?(거리로 나눔).
- v2.7 (2026-11-22): 그릇 1~3편에 연구실 확장 2차 적용 — 수식이 많다는 의견에 따라 "말로 먼저, 숫자로 한 번, 식은 접기". ① 1편 ②~⑥·3편 ①~⑥의 수식 문장을 말로 다시 쓰고 원래 식은 「식으로 보면 (몰라도 됩니다)」 접기 상자로(1편 ② 접선·외적 풀이, ③ 헤시안 대칭·뉴턴, ④ 쌍곡포물면, ⑤ 야코비안, ⑥ 라그랑주 조건·그림자 가격, 대결 지형 / 3편 ⑥ 세 좌표계 그래디언트 등). ② 주황색 「수학 수식을 어려워하는 조수가 대신 물어봅니다」 상자 12개(1편 ①~⑥, 3편 ①·③·④·⑤·⑥) — 조수 질문 → 말로 먼저 → 학교 수학 단원 → 숫자로 한 번 해 보기(번호 단계) → 식 조각 표(접기) → 조수 정리. 숫자는 모두 다시 계산해 확인(예: 보폭 0.25·0.75·1.1의 배율 0.5·−0.5·−1.2, 원 위 x + y 최대 1.414·λ 0.707, 샘 상자 0.024 ÷ 0.008 = 3). ③ 30초 복습(1편 기울기·편미분, 3편 ∇·∂), 2편 3줄 상자에 "수식을 몰라도 됩니다". ④ 실험 표시 이름을 우리말로("∂f/∂u" → "u 쪽 경사", "λ₁" → "굽음 1 (λ₁)", "6 × (평균 − 가운데) ÷ h² ≈ ∇²f" → "이웃 평균으로 잰 값"), ∇ 표와 3편 태그를 이름 먼저로. ⑤ 줄 간격 1.8. 퀴즈 수·지식 색인 노드 수는 그대로.
- v2.6 (2026-11-22): 페르소나 재검사 보완 과제 1~5 반영 — ② 정리 표를 "말로 하면" 먼저·식은 뒤로, 미니 게임 규칙·에필로그 Σ·오일러–라그랑주 앞에 말 한 줄, 5.4 볼록·4.2 등량선/등비용선 풀이, 「왜 이 방법을 쓰나」 상자는 휴대폰(760px 이하)에서 접힘으로 시작, 업무 상자 2곳(① 3.3 비수기 라인 가동, ② 4.2 납품량이 정해진 견적). ⓪ 픽셀풍 표지 fs_cover_00 반영(말풍선 "매번 어느 쪽으로 고쳐요?"는 HTML 글자).
- v2.5 (2026-11-22): 첫걸음 ⓪(v1.2)·①(v1.6)·②(v1.4)에 연구실 확장(ai-lab-extend) 적용 — 머리 뒤 「처음 오신 분께 — 이 페이지를 3줄로」(무엇·왜·업무 + 약어·기호 풀이), 수식이 있는 단계 20곳에 「왜 이 방법을 쓰나」와 「수학 수식을 어려워하는 조수가 대신 물어봅니다」(학교 수학 단원, 식 조각 표, 검산한 숫자 예), 단계 대화 20곳(주판봇의 성급한 결론을 확인하는 박사 질문 포함). 문구는 `build/extend_data.py` → `build/extend.json`에 모아 `build.js`가 끼움. 시리즈 전체에서 구획 단위어·사다리 표현을 단계·자리·항목으로 바꿈(지식 색인 모듈 kgx.js 문구 포함), "아래에서 뚫고 올라가는" → "아래에서 올라와 위로 넘어가는". ② 아래 링크 이름을 「혹시… 미분 좋아하세요?」로.
- v2.4 (2026-11-19): 첫걸음 ⓪(v1.1)·① 페르소나 평가 반영 — ⓪ 매개변수 규모를 "수천억 개 이상"으로 바로잡음, 0.2 계산줄을 말("w를 올린다/내린다")로 바꾸고 ∂식은 "수식으로 보기"로 접음, 학습률·교차 엔트로피·분포 이동·오경보 풀이, 0.3 성적표에 오경보 행과 "검증으로 고른 점수는 낙관적" 한 줄, 등장인물 띠, 배치와 무관한 그림 제목. ①(v1.5) 첫머리에 ⓪ 한 줄 요약. LECTURE_GUIDE를 입문 3차시(⓪ 차시표·퀴즈 정답표)로, ⓪ 표지 지시문 fs_cover_00 추가.
- v2.3 (2026-11-18): 첫걸음 ①의 0장 서론(0.1~0.4)을 떼어 도입편 **⓪ 인공지능 모델에서의 최적화**(`first_step_0.html`, `build/p6.src.html`, 지식 색인 kg_6·refs_6·meta_6) 신설. ①(v1.4)은 제목을 「혹시… 미분 좋아하세요?」로 바꾸고 프롤로그부터 시작, ②는 제목을 「공장에서 인공지능까지」로 정리. 시리즈 이름은 "최적화 첫걸음". 목차에 ⓪ 카드(훈련 오차 지도와 학습 경로 미리보기, 산책) 추가.
- v2.1 (2026-11-18): 첫걸음 ② 5.1에 미니 게임 「보폭 하나로 공을 그릇 바닥에 넣어라」 신설 — θ ← θ − η∇L 한 줄로 하는 4판 구성: 1 둥근 그릇(L = w₁² + w₂², 10걸음, 거리 (1 − 2η)배 — η = 0.5면 한 번에, η > 1이면 튀어 나감), 2 길쭉한 그릇(0.5w₁² + 4w₂², 25걸음, 가파른 축이 η < 0.25를 정하고 완만한 축이 걸음 수를 정함, 최고 14걸음), 3 안개(같은 그릇, 그릇·구멍 숨김, 발밑 −∇L 화살표와 손실만, 걸음 도중 η 변경 가능), 4 모멘텀 공(0.5w₁² + 12.5w₂², 20걸음, β = 0이면 불가, η = 0.06·β = 0.7이면 11걸음). 별 3단계(최대 12개, 브라우저에 저장), 판정마다 하루·모아·박사 해설, 걸음마다 식 기록. 퀴즈 1문항(가파른 축이 보폭 한계를 정함), code/check_game51.js 검산, LECTURE_GUIDE 정답표 갱신.
- v2.0 (2026-11-18): 3편(v1.2) ⑥ "자가 휘는 좌표 — 원통·구면에서의 ∇" 신설, 시리즈 최고 난이도 "헬게이트"(하루 E21 폭포 눈물, img/diff_haru_5.webp). 3D 실험 — 직교·원통·구면을 바꿔도 ∇V 화살표는 그대로(차이 0°), 단위벡터와 성분만 바뀜, 배율을 빼먹은 화살표(주황 점선)가 틀어지는 각도. 호 길이 r·Δθ 실험, 배율(1, r, 1)·(1, r, r sin θ), 표기 주의(θ: 원통은 방위각, 구면은 극각, 책마다 θ·φ 바뀜), r = 0·sin θ = 0 가정, 특성 스케일링·자연 그래디언트 연결, 퀴즈 2문항, 출처 [6] @matheorems(구성만 참고, 새로 그림). 목차: 3편 카드에 헬게이트 배지, 난이도 설명에 헬게이트 한 줄. code/check_numbers3.js에 ⑥ 검산 추가.
- v1.9 (2026-11-16): 1편(v1.5) ⑥ "울타리를 따라 걷기 — 라그랑주 승수" 신설 — 3D 곡면 위에 원 모양 제약 곡선(빨강)과 최적점, 위에서 본 등고선에서 ∇f·∇g 각도 실험(굽은 땅 / 예제 f = x + y), 후보 두 개(최대·최소)와 ∇g ≠ 0 가정, n + 1개 식, λ = 그림자 가격(울타리를 넓히면 df*/dc = λ) 실험, 표기 주의(③의 고유값 λ와 구분), 퀴즈 2문항, 출처 [19] matharium 「Lagrange Multipliers」(구성만 참고, 새로 그림). 첫걸음 ② 4.2·5.4에서 1편 ⑥으로 다리. code/check_numbers.js에 ⑥ 검산 추가.
- v1.8.2 (2026-11-16): 첫걸음 ①·② 카드 미리보기를 1~3편과 같은 3D 지도로 교체 — ① 언덕 곡면의 접선과 기울기 0인 꼭대기, ② 생산량 곡면 Q = 2√(LK) 위 기계 4대 단면과 L = 16명.
- v1.8.1 (2026-11-16): 난이도 배지 재배정 — 그릇 1편 오르막, 2편 등산, 3편 암벽(편 번호가 클수록 어렵게). 3편 카드의 "입문" 표기 삭제.
- v1.8 (2026-11-16): 첫걸음 이름을 "최적화 첫걸음 — 미분부터 시작하기"로 변경. 첫걸음 ① v1.3 — 0장 서론 신설: 0.1 신경망 큰 그림과 뉴런 하나(0.2·0.5·0.43 → 0.608, 인포그래픽은 순서만 참고하고 새로 그림), 0.2 배터리 셀 불량 뉴런의 반복 학습 대시보드(3D 오차 지도 위 경로, 훈련·검증 오차, 걸음마다 기울기와 고친 양), 0.3 여러 측면 성적표(검증 최저 16걸음 vs 300걸음 — 훈련 오차는 낮지만 불량 1개 놓침), 0.4 피봇팅 = 되돌아가 다시 정비(공장 B: 그대로·처음부터·이어서 고치기), 퀴즈 3문항, 출처 [10]·[11]. 기울기 복습은 "준비운동"으로. 목차: 첫걸음 카드 두 장에 미리보기 그림, 다섯 장 모두에 하루 표정 난이도 배지(img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): 그래디언트·야코비안·헤시안 반영 — 1편(v1.4) 정리에 셋 비교표와 "셋을 잇는 줄"(전치·헤시안 = 그래디언트의 야코비안·정부호 판정·표기), ③ 헤시안 대칭(클레로·슈바르츠)·헤세와 실베스터·뉴턴 방법과 "뉴턴 한 걸음" 단추(안장에서도 멈춤)·퀴즈 1문항, ⑤ JVP·VJP, ② ∇ 상자에 ∇² 표기 주의, 출처 [14]~[18]. 3편(v1.1) 라플라시안 자리 표기 주의, 첫걸음 ②(v1.2) 5.3 → 헤시안 다리. 지식 색인 주장 6개 추가, 깨진 출처 저자명(Wikipedia) 수정.
- v1.6.3 (2026-11-16): ahnboat.xyz 카드가 목차(index.html)로 열리게 변경. 첫걸음 ① v1.2 — 3.1 뒤에 "많이 팔았는데 왜 남는 돈이 줄지?" 장면(시아·모아·하루 → 주판봇 "몇 판이 가장 많이 남는지 골라야죠!"), 3.1에 "수입보다 비용이 더 빨리 늘면 이윤이 준다" 설명, 대결을 "손해 나는 날에도 문을 열까?"(조업중단점)로 바꿔 주판봇의 깨달음과 이어지게 함.
- v1.6.2 (2026-11-16): 최적화 첫걸음 ①·② 페르소나 감사 반영(두 페이지 v1.1) — 에필로그의 "오일러 방정식"을 변분법의 오일러–라그랑주 방정식·최적제어의 최대원리로 바로잡고 "오일러 세 번" 구분 안내, 5.1 학습률 0.95·0.5 판정 문구 수정, 5.4 λ와 울타리 반지름 c의 짝 명시, 4.4 경사하강 = 관성 없는 미끄러짐, 5.1 "기울기 0을 한 번에 푸는 공식이 없다"로 이유 수정, 5.3 비선형성 문장 다듬기, ① 1684년을 "처음 출판"으로 통일, 1.2 할선 간격 h = 1 명시, 슬라이더·대결 표 단위 표기(천 원·만 원·원), 빵 공장 대결의 "둘 다 손해" 판정 해설.
- v1.3 (2026-11-14): 표지 그림 세 장 반영(목차·1편·2편).
- v1.2 (2026-11-14): 연구실 스킬 v1.14 적용 — 8-2 색 토큰(흰 배경·-soft 채움·캐릭터 색), 단추 규칙, 캔버스 격자·도장 색, 지식 색인 모듈 v1.14 판, 표지 지시문을 v1.14 시즌 구절로.
- v1.1 (2026-11-14): 페르소나 감사 반영 — 흰 배경, 퀴즈 정답 위치 분산, 3D 시점 버튼·화살표 키, 야코비안 점 슬라이더, 안장 대결의 비켜 서기를 음의 고유벡터 방향으로 일반화, 생성 AI 상자 출처 보강, 2편 숫자 요약에 걸음 수 표기, 입문자 순서 안내·한 줄 직관, 단면 크기 맞춤 방식 주석, 모바일 카드 격자, 실무 상자(모멘텀·Adam·학습률 일정), 강의자용 가이드, 대체 표지 배지 숨김.

## 3편 주요 수치 (설명용 모형)

| 실험 | 값 |
|---|---|
| 샘 (x, y, z): 상자 셈 (나감 − 들어옴) ÷ 부피 · 식 ∇·F | 3.00 · 3 |
| 빨라지는 흐름 (x, 0, 0): 화살표가 나란해도 발산 | 1.00 |
| 소용돌이 (−y, x, 0): z축 바람개비 빠르기 · 회전 | 1.00 · (0, 0, 2) |
| 물감 상자 부피, 샘에서 0.5초 뒤 | 4.48배 = e^(3 × 0.5) |
| 라플라시안: 그릇 · 돔 · 안장 x² + y² − 2z² | 6 · −6 · 0 |
| 대결 맞힌 수: 초파리(회전 계산) · 주판봇(겉모양) | 4/4 · 2/4 |

## 최적화 첫걸음 주요 수치 (설명용 예시값)

| 실험 | 값 |
|---|---|
| ① 빵 공장(가격 2만 원): 최선 생산량 · 이윤 | 10판 · 4만 원 (15판이면 −6만 원) |
| ① 조업중단점(AVC 최저) · 손익분기점(ATC 최저) | 8.75 · 15.85 (천 원) |
| ① 대결 세 날 이윤 합: 초파리(MR = MC + 중단) · 주판봇(MR = MC, 늘 연다) | −36.8 · −49.3 (3일째 −60.0 vs −72.6) |
| ② 공장(기계 4대): 사람 수 · 생산 · 이윤 | 16명 · 16톤 · 40만 원 |
| ② 16톤 최소 비용 · λ = 한계비용 | 113.14 · 7.07 (1톤 더 비용과 일치) |
| ② 대결 검증 오차: 일차항 · 주판봇(x₂²) · 초파리(x₁·x₂) | 2.228 · 1.209 · 0.094 |

계획 문서: `plan/최적화첫걸음_구성안_v3.md`, 표지 지시문: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="en"></a>

# Bowls on Coordinate Axes — Model Optimization on a 3D Map

A lab commentary on model optimization on a 3D map with weights on the coordinate axes and error as height. It also includes the introductory three-part series **"First steps in optimization"** (⓪ Optimization in AI models → ① Do you like derivatives? → ② From the factory to AI) for people new to derivatives. It follows the ai-lab-explainer skill v1.14 ("Daytime lab", white background). The Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot, with interns Sia and Moa, guide the way.

- Site: https://adminmrobo.github.io/optimization_3d_map/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | At the top, the band "New to derivatives? → First steps in optimization" and the difficulty faces (Haru's expressions in four levels: stroll, uphill, mountain climb, rock climb), then Parts 1–3 of the bowl. All six cards have preview pictures and difficulty badges. | — |
| First steps ⓪ (intro) | `first_step_0.html` | Optimization in AI models — 0.1 computing one neuron, 0.2 the repeat-learning dashboard, 0.3 the training/validation report card, 0.4 re-planning (pivoting) at Factory B → connects to ① with "Who tells us which way to fix it?" | — |
| First steps ① (intro) | `first_step_1.html` | Do you like derivatives? — prologue → warm-up (slope review) → Chapter 1 why use them (instantaneous change, marginal, zero slope, partial/total derivatives) → Chapter 2 history (timeline, limits, the marginal revolution) → Chapter 3 bakery (revenue, cost, profit, MR = MC, shutdown point) | Is baking more always more profit? → Fruit Fly wins (F) |
| First steps ② (intro) | `first_step_2.html` | Chapter 4 factory (one more worker, Lagrangians and λ = marginal cost, Euler's theorem, differential equations) → Chapter 5 AI (gradient descent and the mini game "put the ball in the bowl", the chain rule and backpropagation, feature engineering nonlinearity vs interaction, regularization) → epilogue (time and cost are in the manufacturing part) | Will just adding squared terms do? → Fruit Fly wins (F) |
| Part 1 · Math | `1_math_map.html` | ① Cross-section and one step ② Gradient and normal (flagpole and shadow) ③ Hessian, eigenvalues and step-size limits ④ Saddle point (potato chip) ⑤ Jacobian and backpropagation ⑥ Walking along a fence (Lagrange multipliers, shadow prices) | Is zero slope always the bottom? → Fruit Fly wins (F) |
| Part 2 · Lab | `2_experiment_lab.html` | ① Batch size (the three-ball race) ② Limits of the learning rate ③ Cross-section of a neural network with 4,416 weights ④ Epochs and overfitting | Small batches or full batch? → Conditional (C) |
| Part 3 · Arrow field (intro) | `3_arrow_field.html` | In a real x·y·z three-axis space: ① partial derivatives (thermometer) ② gradient (compass and level surfaces) ③ divergence (net box, ink) ④ curl (pinwheel) ⑤ Laplacian (six neighbours) | Can you tell from appearance whether the pinwheel spins? → Fruit Fly wins (F) |

All seven pages are single HTML files on a white background (one external request for the font). The 3D is drawn directly with Canvas 2D; drag it or use the view buttons and arrow keys to rotate. At the end of the page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it moves you to that language version. Opening a translated address just opens it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and copyright

- Four matharium infographics (geometry of a curved potato chip, vector calculus operators, the nabla (Del) operator — the basis for Part 3; gradient, Jacobian, Hessian), a matheorems video (Jacobian and normal of a graph surface), and Machine Learning from Scratch episodes 39 and 43 (Facebook Reels) — these are materials provided by the user. The original drawings, videos and code are not included in this repository; the 3D and graphs were all newly drawn.
- The numbers in the descriptions of episodes 39 and 43 were checked by copying and running the code from the videos and confirming they reproduce exactly (the verification box in the Part 2 section). The experiments on the page are code newly written with the same ideas, so the numbers differ slightly.
- Papers: Dauphin et al. (2014), Li et al. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal et al. (2017), He et al. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). First-steps section: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894)·HET website, calculus history sources (Il Giardino di Archimede, Wikipedia).
- For the user-provided materials (infographics and videos), the original post URLs and dates have not yet been received, so they are recorded as "unconfirmed."
- Character names, settings and drawings may not be used without permission from the copyright holder, Ahn Sangsun.

## Folder

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

To rebuild: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Key figures (explanatory model, fixed seed)

| Experiment | Value |
|---|---|
| Bottom of a single-neuron bowl (w, b), error | (2.00, 1.01), 1.037 |
| Hessian eigenvalue · learning-rate limit 2/λmax | 1.99 · 5.99 · 0.334 |
| Error after seeing 1,000 cards: full batch / batch of 10 | 8.020 / 1.068 |
| Error after 100 steps: full batch / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Error where the saddle showdown stopped: Fruit Fly / AbaBot | 0.000 / 1.000 |
| Validation error after 20 epochs for the neural network (4·64·64·1, 4,416 weights): η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Overfitting (40 training samples): epoch of lowest validation · training / validation after 1,500 epochs | 5 · 0.0002 / 0.243 |

## Covers

All three pages have cover pictures (`img/`, WebP 1600·960). The original PNGs are in `img/src/`, and the prompts are in `COVER_PROMPTS_optimization_3d_map.md`.

## Changes

- v2.8 (2026-11-22): Added an "AI judgment corner — can you take this answer at face value?" to Parts 1–3 of the bowl (after the showdown, before the summary; "AI judgment" added to the top contents). One AI answer staged for explanation with three false claims → judge it yourself first → the Doctor's verdict and the numbers behind it in a collapsible box. Part 1: learning rate 0.5 (limit 2 ÷ 5.99 ≈ 0.334, factor about −2.0) · zero slope = bottom? · negative eigenvalue. Part 2: choosing the final model from training error alone (early stopping) · is a large batch always best? · "usually 0.1". Part 3: (y, x, 0) pinwheel · sphere divergence 1? (actually 3) · is the angle-only slope in cylindrical coordinates unchanged? (divide by distance).
- v2.7 (2026-11-22): Second round of lab expansion applied to bowl parts 1–3 — following feedback that there are too many formulas, "plain words first, numbers once, formulas collapsed." ① Rewrote the formula sentences in parts 1 ②–⑥ and 3 ①–⑥ in plain words, with the original formulas in a collapsible box "In formulas (you don't need to know this)" (Part 1 ②: tangent and cross product; ③: Hessian symmetry and Newton; ④: hyperbolic paraboloid; ⑤: Jacobian; ⑥: Lagrange conditions and shadow price; Showdown landscape / Part 3 ⑥: gradients in three coordinate systems, etc.). ② Added 12 orange "Ask the assistant, who struggles with math formulas" boxes (Part 1 ①–⑥, Part 3 ①·③·④·⑤·⑥): assistant's question → plain words first → school math unit → try it once with numbers (numbered steps) → table of formula pieces (collapsed) → assistant's summary. All numbers recalculated for verification (e.g., step size 0.25·0.75·1.1 multipliers 0.5·−0.5·−1.2, max of x + y on the circle 1.414, λ 0.707, sample box 0.024 ÷ 0.008 = 3). ③ 30-second review (Part 1 slope and partial derivatives, Part 3 ∇ and ∂), and added "you don't need to know formulas" to the Part 2 three-line box. ④ Translated experiment display names into plain words ("∂f/∂u" → "slope in the u direction", "λ₁" → "bend 1 (λ₁)", "6 × (average − center) ÷ h² ≈ ∇²f" → "value measured from neighbor averages"), with the ∇ table and Part 3 tags leading with names. ⑤ Line spacing 1.8. Number of quiz questions and knowledge-index nodes unchanged.
- v2.6 (2026-11-22): Reflected follow-up tasks 1–5 from the persona re-review — ② summary table now puts "in words" first and formulas after, a one-line plain explanation before the mini-game rules and the epilogue's Σ and Euler–Lagrange, a worked explanation of 5.4 convexity and 4.2 isoquant/isocost, the "why this method?" box starts collapsed on phones (760px and below), and two business boxes (① 3.3 running the line in the off-season, ② 4.2 a quote where the delivery quantity is fixed). ⓪ Pixel-style cover fs_cover_00 applied (the speech bubble "which way do you fix it each time?" is HTML text).
- v2.5 (2026-11-22): First Steps ⓪ (v1.2), ① (v1.6), and ② (v1.4) get the lab extension (ai-lab-extend). After the header, a "First time here? This page in 3 lines" block (what, why, use, plus abbreviation and symbol key). At 20 steps that involve formulas, a "Why this method?" block and a "Ask the assistant who struggles with math" block (school-math unit, formula-piece table, worked numbers checked). 20 step dialogues, including a Doctor question that checks AbaBot's hasty conclusion. Lab-extension copy is gathered in `build/extend_data.py` → `build/extend.json`, which `build.js` injects. Across the series, unit terms for sections are changed to stage, position, and item (including text in the knowledge-index module kgx.js), and "climbing up through the bottom" becomes "coming up from below and passing over the top." The ② bottom link is renamed to "Wait… do you like derivatives?"
- v2.4 (2026-11-19): First Steps ⓪ (v1.1) and ① get the persona review. ⓪: the parameter scale is corrected to "hundreds of billions or more"; the 0.2 calculation line is recast as words ("raise w / lower w") with the ∂ formula folded under "view the formula"; learning rate, cross-entropy, distribution shift, and false-alarm explanations added; the 0.3 scorecard gets a false-alarm row and a line saying a score chosen by validation is optimistic; a character band is added; and the figure caption no longer depends on layout. ①(v1.5): a one-line ⓪ summary at the top. LECTURE_GUIDE becomes the three-session intro guide (⓪ session table and quiz answer key), and the ⓪ cover-direction text fs_cover_00 is added.
- v2.3 (2026-11-18): The 0.1–0.4 introduction is split out of First Steps ① (the 0th chapter) into the new prelude **⓪ Optimization in AI Models** (`first_step_0.html`, `build/p6.src.html`, knowledge index kg_6, refs_6, meta_6). ① (v1.4) is retitled "Wait… do you like derivatives?" and starts at the prologue; ② is retitled "From the factory to AI." The series name becomes "First Steps in Optimization." The index gets a ⓪ card (training-error map and learning-path preview, a walk-through).
- v2.1 (2026-11-18): A mini game, "Get the ball to the bowl's bottom with one step size," is added to First Steps ② section 5.1, built on θ ← θ − η∇L in four panels: 1 round bowl (L = w₁² + w₂², 10 steps, distance shrinks by (1 − 2η) per step; η = 0.5 arrives in one, η > 1 bounces out); 2 elongated bowl (0.5w₁² + 4w₂², 25 steps, the steep axis sets η < 0.25 and the gentle axis sets the step count, best 14 steps); 3 fog (same bowl with the bowl and hole hidden, only a −∇L arrow at the feet and the loss, η can be changed mid-walk); 4 momentum ball (0.5w₁² + 12.5w₂², 20 steps, impossible with β = 0, 11 steps at η = 0.06 and β = 0.7). Three star levels (up to 12, saved in the browser), with a Haru, Moa, and Doctor commentary on each verdict and the formula logged at each step. Quiz of one question (the steep axis sets the step-size limit), verified by code/check_game51.js, and the LECTURE_GUIDE answer key is updated.
- v2.0 (2026-11-18): Volume 3 (v1.2) gets ⑥ "Self-bending coordinates — ∇ on cylinders and spheres," the series' hardest, "hell-gate" level, with Haru as E21 Waterfall Tears (img/diff_haru_5.webp). 3D experiment: switch between Cartesian, cylindrical, and spherical and the ∇V arrow stays the same (0° difference), only the unit vectors and components change; a dashed orange arrow that forgets the scale factor tilts at the wrong angle. Arc-length experiment r·Δθ, scale factors (1, r, 1) and (1, r, r sin θ), notation warning (θ is the azimuth on cylinders and the polar angle on spheres; books swap θ and φ), the r = 0 and sin θ = 0 assumptions, and links to feature scaling and natural gradient. Quiz of two questions, source [6] @matheorems (structure only, drawn new). Index: the Volume 3 card gets a hell-gate badge, and the difficulty text gets a hell-gate line. code/check_numbers3.js adds the ⑥ check.
- v1.9 (2026-11-16): Volume 1 (v1.5) gets ⑥ "Walking along the fence — Lagrange multipliers." On a 3D surface, a circular constraint curve (red) and the optimum; from a top-down contour map, a ∇f·∇g angle experiment (uneven ground / example f = x + y); two candidates (max and min) and the ∇g ≠ 0 assumption; the n + 1 equations; the experiment λ = shadow price (widening the fence gives df*/dc = λ); a notation warning (distinct from the eigenvalue λ in ③); quiz of two questions; source [19] matharium "Lagrange Multipliers" (structure only, drawn new). First Steps ② 4.2 and 5.4 link to Volume 1 ⑥. code/check_numbers.js adds the ⑥ check.
- v1.8.2 (2026-11-16): The First Steps ① and ② card previews are replaced with the same 3D maps as volumes 1–3. ①: the tangent on a hill surface and the top where the slope is 0. ②: the cross-section of four machines on the production surface Q = 2√(LK), with L = 16 people.
- v1.8.1 (2026-11-16): Difficulty badges are reassigned: bowl volume 1 uphill, volume 2 mountain climbing, volume 3 rock face (the higher the volume number, the harder). The "Intro" label on the volume 3 card is removed.
- v1.8 (2026-11-16): The First Steps title becomes "First Steps in Optimization — Starting from Derivatives." First Steps ① v1.3: a new 0th chapter. 0.1 the big picture of a neural network and a single neuron (0.2·0.5·0.43 → 0.608; the infographic gives only the order, redrawn new). 0.2 a repeated-learning dashboard for a faulty battery-cell neuron (path over a 3D error map, training and validation error, slope and correction per step). 0.3 multi-aspect scorecard (validation minimum at 16 steps vs 300 steps: training error is lower but one defect is missed). 0.4 pivoting = go back and re-plan (factory B: as-is, from scratch, or keep fixing). Three quiz questions, sources [10] and [11]. The gradient review is recast as "warm-up." Index: the two First Steps cards get preview pictures, and all five cards get Haru-expression difficulty badges (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01, E09, E20, E24).
- v1.7 (2026-11-16): Gradient, Jacobian, and Hessian are added. Volume 1 (v1.4) summary gets a comparison table of the three and a "line that ties them together" (transpose, the Hessian as the Jacobian of the gradient, definiteness tests, notation). ③ Hessian symmetry (Clairaut, Schwarz), Hesse and Sylvester, Newton's method with a "Newton step" button (it stops at saddles too), and one quiz question. ⑤ JVP and VJP. ② ∇ box gets a ∇² notation warning. Sources [14]–[18]. Volume 3 (v1.1): a Laplacian notation warning. First Steps ② (v1.2): section 5.3 links to the Hessian. The knowledge index adds six claims, and the broken source author name (Wikipedia) is fixed.
- v1.6.3 (2026-11-16): The ahnboat.xyz card opens the index (index.html). First Steps ① v1.2: after 3.1, a scene "Sales went up, so why is the profit shrinking?" (Sia, Moa, and Haru → AbaBot: "We just need to pick the number of batches with the most profit!"). Section 3.1 gets the line "If costs rise faster than revenue, profit falls." The showdown is changed to "Will we open even on a loss-making day?" (the shutdown point), tying it to AbaBot's realization.
- v1.6.2 (2026-11-16): First Steps ① and ② get the persona-audit fixes (both pages v1.1). The epilogue's "Euler equation" is corrected to the Euler–Lagrange equation of the calculus of variations and the maximum principle of optimal control, with a note on the three different "Eulers." 5.1 learning-rate 0.95 and 0.5 verdict wording is fixed; 5.4 makes the pairing of λ and fence radius c explicit; 4.4 gradient descent is explained as sliding without momentum; 5.1 the reason is fixed to "there is no formula that solves the zero-gradient condition in one step"; 5.3 nonlinearity sentence is tidied; ① unifies 1684 as "first published"; 1.2 states the secant interval h = 1; slider and showdown units are labeled (thousand won, ten thousand won, won); and the bread-factory showdown's "both lose money" verdict is explained.
- v1.3 (2026-11-14): Three cover pictures are applied (index, Volume 1, Volume 2).
- v1.2 (2026-11-14): Lab skill v1.14 applied. 8-2 color tokens (white background, -soft fills, character colors), button rules, canvas grid and stamp colors, the knowledge-index module at v1.14, and the cover directions rewritten with the v1.14 season phrase.
- v1.1 (2026-11-14): Persona audit applied. White background; quiz answer positions spread out; 3D viewpoint buttons and arrow keys; saddle-showdown sidestep generalized to the negative-eigenvector direction; Generative AI box sources strengthened; step count shown in the Volume 2 numeric summary; beginner order guide and one-line intuition; comment on the method for fitting cross-section size; mobile card grid; practical boxes (momentum, Adam, learning-rate schedules); instructor guide; cover badge hidden on the alternate cover.

## Volume 3 key figures (illustrative model)

| Experiment | Value |
|---|---|
| Source (x, y, z): box count (out − in) ÷ volume · formula ∇·F | 3.00 · 3 |
| Accelerating flow (x, 0, 0): divergence even though the arrows are parallel | 1.00 |
| Vortex (−y, x, 0): spin speed on the z-axis windmill · curl | 1.00 · (0, 0, 2) |
| Volume of a dye box, 0.5 s after the source | 4.48× = e^(3 × 0.5) |
| Laplacian: bowl · dome · saddle x² + y² − 2z² | 6 · −6 · 0 |
| Showdown correct: fruit fly (curl calculation) · AbaBot (surface appearance) | 4/4 · 2/4 |

## First Steps in Optimization key figures (illustrative example values)

| Experiment | Value |
|---|---|
| ① Bread factory (price 20,000 won): best output · profit | 10 batches · 40,000 won (at 15 batches, −60,000 won) |
| ① Shutdown point (AVC minimum) · break-even point (ATC minimum) | 8.75 · 15.85 (thousand won) |
| ① Showdown three-day profit total: fruit fly (MR = MC + shutdown) · AbaBot (MR = MC, always open) | −36.8 · −49.3 (day 3 −60.0 vs −72.6) |
| ② Factory (4 machines): number of people · output · profit | 16 people · 16 tons · 400,000 won |
| ② Minimum cost for 16 tons · λ = marginal cost | 113.14 · 7.07 (matches the extra cost of one more ton) |
| ② Showdown validation error: linear term · AbaBot (x₂²) · fruit fly (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Planning document: `plan/optimization_first_step_outline_v3.md`, cover prompts: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="zh"></a>

# 坐标轴上的碗——用 3D 地图看模型最优化

以坐标轴表示权重、以高度表示误差的 3D 地图，是观看模型优化的研究室解说。也包含为初学微分者准备的入门三篇**「优化入门」**（⓪ 人工智能模型中的优化 → ① 你喜欢微分吗？ → ② 从工厂到人工智能）。遵循研究室技能 ai-lab-explainer v1.14（"白天的研究室"，白色背景）。由博士、助手小哈鲁、果蝇研究员、算盘宝与实习生西娅、茉雅主持。

- 网站：https://adminmrobo.github.io/optimization_3d_map/index.zh.html
- 作者 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 顶部"微分刚入门？→ 优化入门"横幅与难度表情（小哈鲁表情四级：散步·上坡·登山·攀岩），其下是碗形第1–3篇。六张卡片均附预览图与难度徽章。 | — |
| 优化入门 ⓪（导入） | `first_step_0.html` | 人工智能模型中的优化 — 0.1 计算一个神经元，0.2 反复学习仪表盘，0.3 训练与验证成绩单，0.4 在工厂 B 重新调整（转向）→ 以"修正方向由谁告诉我们？"连接到 ① 篇 | — |
| 优化入门 ①（入门） | `first_step_1.html` | 你喜欢微分吗？ — 序幕 → 热身（斜率复习）→ 第1章 为什么用（瞬时变化、边际、斜率为 0、偏微分/全微分）→ 第2章 历史（年表、极限、边际革命）→ 第3章 面包工厂（收入、成本、利润，MR = MC，停业点） | 烤得越多利润越高吗？→ 果蝇胜 (F) |
| 优化入门 ②（入门） | `first_step_2.html` | 第4章 工厂（多雇一人，拉格朗日与 λ = 边际成本，欧拉定理，微分方程）→ 第5章 人工智能（梯度下降与小游戏"把球放进碗里"，链式法则与反向传播，特征工程的非线性 vs 交互，正则项）→ 尾声（时间与成本见制造业篇） | 只加平方项就够了吗？→ 果蝇胜 (F) |
| 第1篇 数学篇 | `1_math_map.html` | ① 切面与一步 ② 梯度与法线（旗杆与影子） ③ 海森矩阵、特征值与步长极限 ④ 鞍点（薯片） ⑤ 雅可比与反向传播 ⑥ 沿围栏行走（拉格朗日乘数，影子价格） | 梯度为 0 就是谷底吗？→ 果蝇胜 (F) |
| 第2篇 实验室篇 | `2_experiment_lab.html` | ① 批量大小（三球赛跑） ② 学习率的极限 ③ 有 4,416 个权重的神经网络剖面 ④ Epoch 与过拟合 | 小批量还是全批量？→ 有条件 (C) |
| 第3篇 箭头场篇（入门） | `3_arrow_field.html` | 在真正的 x·y·z 三维空间中：① 偏导数（温度计） ② 梯度（指南针·等值面） ③ 散度（网格盒·颜料） ④ 旋度（风车） ⑤ 拉普拉斯算子（六个邻居） | 只看外形能知道风车是否在转吗？→ 果蝇胜 (F) |

七个页面均为白底单一 HTML 文件（外部请求仅一个字体）。3D 用 Canvas 2D 直接绘制，可拖动或用视角按钮与方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献导出包（`#export`）。

## 语言

本系列提供韩语原文与六种外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权

- matharium 信息图四张（曲面薯片的几何、向量微分算子、纳布拉（Del）算子——第3篇的基础，梯度·雅可比·海森矩阵）、matheorems 视频（图形曲面的雅可比与法线）、Machine Learning from Scratch 第39集·第43集（Facebook 短视频）——均为用户提供的资料。原始图片、视频与代码未放入本仓库，3D 与图形均为新绘制。
- 第39集·第43集说明文字中的数字，经运行视频中的代码确认可复现（第2篇定理的验证框）。页面中的实验是用相同思路新写的代码，因此数字略有不同。
- 论文：Dauphin 等（2014）、Li 等（2018）、Rumelhart·Hinton·Williams（1986）、Goodfellow·Bengio·Courville（2016）、Goyal 等（2017）、He 等（2016）、Ioffe·Szegedy（2015）、Polyak（1964）、Kingma·Ba（2015）、Song·Ermon（2019）、Gonzalez·Woods（2018）、Knott（1911）。入门篇：Leibniz（1684）、Bussotti（2003）、Lemaréchal（2012）、Hoerl·Kennard（1970）、Flux（1894）·HET website、微积分历史资料（Il Giardino di Archimede、Wikipedia）。
- 用户提供资料（信息图·视频）的原帖地址与发布日期尚未收到，故标注为"未确认"。
- 角色名称、设定与插图未经版权持有人安尚善许可，不得使用。

## 文件夹

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

重新生成：`python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主要数值（说明用模型，固定随机种子）

| 实验 | 数值 |
|---|---|
| 一个神经元碗底 (w, b)、误差 | (2.00, 1.01), 1.037 |
| 海森矩阵特征值 · 学习率极限 2/λmax | 1.99 · 5.99 · 0.334 |
| 看完 1,000 张卡后的误差：全批量 / 批量 10 | 8.020 / 1.068 |
| 100 步后的误差：全批量 / 批量 100 / 批量 10 | 1.037 / 1.039 / 1.068 |
| 鞍点对决停下处的误差：果蝇 / 算盘宝 | 0.000 / 1.000 |
| 神经网络（4·64·64·1，4,416 个权重）20 epoch 验证误差：η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 过拟合（训练 40 个）：验证误差最低轮数 · 1,500 轮后的训练 / 验证 | 5 · 0.0002 / 0.243 |

## 封面

三个页面均附有封面图（`img/`，WebP 1600·960）。原始 PNG 位于 `img/src/`，提示词见 `COVER_PROMPTS_optimization_3d_map.md`。

## 修改记录

- v2.8 (2026-11-22)：在碗 1–3 篇中加入"AI 判断角落——能直接相信这个答案吗？"（对决后、总结前，顶部目录加入"AI 判断"）。一个为说明设计的 AI 回答含三处错误论断 → 先自行判断 → 折叠框中给出博士的判定与依据数字。第1篇：学习率 0.5（极限 2 ÷ 5.99 ≈ 0.334，倍率约 −2.0）·斜率 0 = 谷底？·负特征值。第2篇：只看训练误差选最终模型（早停）·大批量必定更好？·"通常是 0.1"。第3篇：(y, x, 0) 风车·沙盒散度 1？（实际为 3）·圆柱角度斜率不变？（需除以距离）。
- v2.7 (2026-11-22)：在碗 1–3 篇中应用研究室扩展第 2 次——因公式较多，采用"先用语言、再用数字一次、公式折叠"。① 第1篇 ②~⑥ 与第3篇 ①~⑥ 的公式句子改用语言重写，原公式放入「用公式看（不懂也没关系）」折叠框（第1篇②切线·外积、③海森矩阵对称·牛顿、④双曲抛物面、⑤雅可比、⑥拉格朗日条件·影子价格、对决地形；第3篇⑥三种坐标系梯度等）。② 12 个橙色「不擅长数学的助手替你提问」框（第1篇 ①~⑥、第3篇 ①·③·④·⑤·⑥）——助手提问 → 先用语言 → 学校数学单元 → 用数字试算一次（编号步骤）→ 公式碎片表（折叠）→ 助手总结。数字全部重新计算确认（如步长 0.25·0.75·1.1 的倍率 0.5·−0.5·−1.2，圆上 x + y 最大 1.414·λ 0.707，沙盒 0.024 ÷ 0.008 = 3）。③ 30 秒复习（第1篇斜率·偏导，第3篇 ∇·∂），第2篇 3 行框加上"不懂公式也没关系"。④ 实验标签改为韩文说明（"∂f/∂u" → "u 方向斜率"，"λ₁" → "弯曲 1 (λ₁)"，"6 × (平均 − 中心) ÷ h² ≈ ∇²f" → "邻居平均算出的值"），∇ 表与第3篇标签改为先写名称。⑤ 行距 1.8。测验题数与知识索引节点数不变。
- v2.6 (2026-11-22)：反映人物复核的补充任务 1–5——② 总结表改为"先用语言"、公式移到后面；小游戏规则、尾声 Σ、欧拉–拉格朗日前加一句语言说明；5.4 凸性·4.2 等量线/等成本线的解释；「为什么用这个方法」框在手机（760px 以下）上默认折叠；两处业务框（① 3.3 淡季开工线，② 4.2 产量已定的报价）。⓪ 像素风封面 fs_cover_00 已应用（对话气泡"每次往哪边修改？"为 HTML 文字）。
- v2.5 (2026-11-22)：第一步 ⓪(v1.2)·①(v1.6)·②(v1.4) 套用实验室扩展（ai-lab-extend）——标题后加「第一次来的朋友——用三行看这一页」（是什么·为什么·用在哪里 + 缩写与符号解释），含公式的 20 个步骤加「为什么用这种方法」和「替不擅长数学的助手问一问」（中学数学单元、式子分解表、验算过的数字示例），20 处步骤对话（包括博士追问算盘宝草率的结论）。文案汇集于 `build/extend_data.py` → `build/extend.json`，由 `build.js` 嵌入。全系列将区块单位词与阶梯表达改为阶段·位置·项目（包括知识索引模块 kgx.js 文案），「从下往上穿过」→「从下方爬升并越过」。② 底部链接名改为「或许……你喜欢微分吗？」。
- v2.4 (2026-11-19)：第一步 ⓪(v1.1)·① 吸收角色评审——⓪ 参数规模改为「数千亿个以上」，0.2 计算行改为口语（「把 w 调高/调低」），∂ 式折叠为「以公式查看」，学习率·交叉熵·分布偏移·误报的解释，0.3 成绩单加入误报行和「用验证挑出的分数是乐观的」一句，人物标签，与排版无关的图标题。①(v1.5) 开头加 ⓪ 一句话摘要。LECTURE_GUIDE 改为入门 3 课时（⓪ 课时表·测验答案表），新增 ⓪ 封面说明 fs_cover_00。
- v2.3 (2026-11-18)：第一步 ① 的 0 章导论（0.1~0.4）拆出，新增导论篇 **⓪ 人工智能模型中的优化**（`first_step_0.html`、`build/p6.src.html`、知识索引 kg_6·refs_6·meta_6）。①(v1.4) 标题改为「或许……你喜欢微分吗？」，从序言开始，②标题整理为「从工厂到人工智能」。系列名称为「优化第一步」。目录新增 ⓪ 卡片（训练误差地图与学习路径预览，散步）。
- v2.1 (2026-11-18)：第一步 ② 5.1 新增小游戏「用一个步长把球放进碗底」——θ ← θ − η∇L 一行公式的四个版本：1 圆碗（L = w₁² + w₂²，10 步，距离乘以 (1 − 2η)——η = 0.5 一步到位，η > 1 会弹出），2 扁碗（0.5w₁² + 4w₂²，25 步，陡峭方向决定 η < 0.25，平缓方向决定步数，最少 14 步），3 雾（同一碗，隐藏碗与洞，脚下显示 −∇L 箭头与损失，途中可改 η），4 动量球（0.5w₁² + 12.5w₂²，20 步，β = 0 不可行，η = 0.06·β = 0.7 时 11 步）。三星评级（最多 12 颗，保存在浏览器），每次判定都有夏天·莫雅·博士解说，每步记录算式。测验 1 题（陡峭方向决定步长上限），code/check_game51.js 验算，LECTURE_GUIDE 更新答案表。
- v2.0 (2026-11-18)：第 3 篇(v1.2) 新增 ⑥「自弯曲的坐标——柱坐标与球坐标中的 ∇」，系列最高难度「地狱关」，夏天 E21 瀑布泪（img/diff_haru_5.webp）。3D 实验——切换直角、柱、球坐标，∇V 箭头不变（夹角 0°），只有单位向量与分量改变，漏掉倍率的箭头（橙色虚线）会因角度偏离。弧长 r·Δθ 实验，倍率 (1, r, 1)·(1, r, r sin θ)，记号注意（θ：柱坐标为方位角，球坐标为极角，各书 θ·φ 不同），r = 0·sin θ = 0 假设，连接特征缩放·自然梯度，测验 2 题，来源 [6] @matheorems（仅参考结构，重新绘制）。目录：第 3 篇卡片加地狱徽章，难度说明加一句地狱。code/check_numbers3.js 新增 ⑥ 验算。
- v1.9 (2026-11-16)：第 1 篇(v1.5) 新增 ⑥「沿着围栏走——拉格朗日乘子」——3D 曲面上的圆形约束曲线（红色）与最优点，俯视等高线中 ∇f·∇g 夹角实验（弯曲的土地 / 示例 f = x + y），两个候选点（最大·最小）与 ∇g ≠ 0 假设，n + 1 个方程，λ = 影子价格（放宽围栏时 df*/dc = λ），记号注意（区别于 ③ 的特征值 λ），测验 2 题，来源 [19] matharium「Lagrange Multipliers」（仅参考结构，重新绘制）。第一步 ② 4.2·5.4 与第 1 篇 ⑥ 衔接。code/check_numbers.js 新增 ⑥ 验算。
- v1.8.2 (2026-11-16)：第一步 ①·② 卡片预览更换为与第 1~3 篇相同的 3D 地图——① 山丘曲面的切线与斜率为 0 的山顶，② 生产量曲面 Q = 2√(LK) 上 4 台机器的截面与 L = 16 人。
- v1.8.1 (2026-11-16)：难度徽章重新分配——碗第 1 篇上坡、第 2 篇登山、第 3 篇攀岩（篇号越大越难）。删除第 3 篇卡片上的「入门」标注。
- v1.8 (2026-11-16)：第一步名称改为「优化第一步——从微分开始」。第一步 ① v1.3——新增 0 章导论：0.1 神经网络大图与单个神经元（0.2·0.5·0.43 → 0.608，信息图仅参考顺序，重新绘制），0.2 电池电芯不良神经元的反复学习仪表盘（3D 误差地图上的路径，训练与验证误差，每步的梯度与修改量），0.3 多方面成绩单（验证最低 16 步 vs 300 步——训练误差低但漏掉 1 个不良品），0.4 枢轴 = 回头重新调整（工厂 B：照旧·从头·接着修改），测验 3 题，来源 [10]·[11]。梯度复习改为「热身运动」。目录：第一步两张卡片加预览图，五张卡片都加夏天表情难度徽章（img/diff_haru_1~4.webp，fruitfly-lab-expressions E01·E09·E20·E24）。
- v1.7 (2026-11-16)：反映梯度·雅可比·海森矩阵——第 1 篇(v1.4) 总结加入三者对比表与「连接三者的线」（转置·海森 = 梯度的雅可比，正定判定，记号），③ 海森矩阵对称（克莱罗·施瓦茨）、海森与西尔维斯特·牛顿法及「牛顿一步」按钮（鞍点也会停下）、测验 1 题，⑤ JVP·VJP，② ∇ 框加 ∇² 记号注意，来源 [14]~[18]。第 3 篇(v1.1) 拉普拉斯算子位置记号注意，第一步 ②(v1.2) 5.3 → 海森桥接。知识索引新增 6 条主张，修正损坏来源的作者名（Wikipedia）。
- v1.6.3 (2026-11-16)：ahnboat.xyz 卡片改为通过目录（index.html）打开。第一步 ① v1.2——3.1 之后加「卖得很多，为什么剩下的钱反而变少？」场景（夏天·莫雅·Haru → 算盘宝「要选出赚得最多的那几批！」），3.1 加「成本增长快于收入则利润减少」的说明，把对决改为「亏损的日子还开门吗？」（停业点），与算盘宝的领悟衔接。
- v1.6.2 (2026-11-16)：优化第一步 ①·② 角色评审修正（两页 v1.1）——尾声中的「欧拉方程」更正为变分法的欧拉–拉格朗日方程·最优控制的最大值原理，并加入「欧拉三次」区分说明，5.1 学习率 0.95·0.5 判定文字修正，5.4 明确 λ 与围栏半径 c 的对应，4.4 梯度下降 = 无惯性的滑动，5.1 修正原因为「没有一次求出梯度为 0 的公式」，5.3 非线性句子润色，① 统一 1684 年为「首次出版」，1.2 明确割线间距 h = 1，滑块与对决表的单位标注（千元·万元·元），面包工厂对决「双方亏损」判定的解说。
- v1.3 (2026-11-14)：反映封面三张图（目录·第 1 篇·第 2 篇）。
- v1.2 (2026-11-14)：实验室技能 v1.14 套用——8-2 颜色令牌（白底·-soft 填充·角色色），按钮规则，画布网格与印章颜色，知识索引模块 v1.14 版，封面说明改为 v1.14 季节语句。
- v1.1 (2026-11-14)：反映角色评审——白底，测验答案位置分散，3D 视角按钮与方向键，鞍点滑块，鞍点对决的侧身闪避推广为负特征向量方向，生成式 AI 框补充来源，第 2 篇数字摘要标注步数，初学者阅读顺序说明与一句话直觉，单元尺寸适配方式注释，移动端卡片网格，实务框（动量·Adam·学习率计划），讲师用指南，替代封面徽章隐藏。

## 第 3 篇主要数值（说明用模型）

| 实验 | 数值 |
|---|---|
| 源 (x, y, z)：盒子计数（流出 − 流入）÷ 体积 · 公式 ∇·F | 3.00 · 3 |
| 加速流 (x, 0, 0)：箭头平行也会发散 | 1.00 |
| 漩涡 (−y, x, 0)：z 轴风车速度 · 旋度 | 1.00 · (0, 0, 2) |
| 从源头 0.5 秒后的颜料盒体积 | 4.48 倍 = e^(3 × 0.5) |
| 拉普拉斯算子：碗 · 圆顶 · 鞍面 x² + y² − 2z² | 6 · −6 · 0 |
| 对决猜对次数：果蝇（计算旋度）· 算盘宝（看外形） | 4/4 · 2/4 |

## 优化第一步主要数值（说明用示例值）

| 实验 | 数值 |
|---|---|
| ① 面包工厂（价格 2 万元）：最优产量 · 利润 | 10 批 · 4 万元（15 批则 −6 万元） |
| ① 停业点（AVC 最低）· 盈亏平衡点（ATC 最低） | 8.75 · 15.85（千元） |
| ① 对决三天利润合计：果蝇（MR = MC + 停业）· 算盘宝（MR = MC，总是开门） | −36.8 · −49.3（第 3 天 −60.0 vs −72.6） |
| ② 工厂（4 台机器）：人数 · 产量 · 利润 | 16 人 · 16 吨 · 40 万元 |
| ② 16 吨的最小成本 · λ = 边际成本 | 113.14 · 7.07（与多 1 吨的成本一致） |
| ② 对决验证误差：一次项 · 算盘宝（x₂²）· 果蝇（x₁·x₂） | 2.228 · 1.209 · 0.094 |

计划文档：`plan/最优化第一步_构成方案_v3.md`，封面说明：`plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ja"></a>

# 座標軸の上の器 ― 3Dマップで見るモデルの最適化

重みを座標軸に、誤差を高さにした3D地図の上でモデル最適化を見る研究室の解説です。微分が初めての方のための入門3編「最適化はじめの一歩」(⓪ 人工知能モデルでの最適化 → ① もしかして…微分がお好きですか? → ② 工場から人工知能まで)もあります。研究室スキル ai-lab-explainer v1.14(「昼の研究室」、白background)に従います。博士・助手のハル、ショウジョウバエ研究員、アバボットと、インターンのシア・モアが進行します。

- サイト: https://adminmrobo.github.io/optimization_3d_map/index.ja.html
- 執筆 安相善((株)M-Robo 代表)・[著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 一番上の「微分が初めてなら → 最適化はじめの一歩」の帯と難易度の顔表(ハルの表情4段階: 散歩・坂道・登山・岩壁)、その下に器の1〜3編。カード6枚すべてに予告の絵と難易度バッジ | — |
| 最適化はじめの一歩 ⓪(導入) | `first_step_0.html` | 人工知能モデルでの最適化 — 0.1 ニューロン一つの計算、0.2 反復学習ダッシュボード、0.3 訓練・検証の成績表、0.4 工場Bで立て直し(ピボッティング) → 「どちらに直すかは誰が教えてくれる?」で①編へつながる | — |
| 最適化はじめの一歩 ①(入門) | `first_step_1.html` | もしかして…微分がお好きですか? — プロローグ → 準備運動(傾きの復習) → 1章 なぜ使うか(瞬間の変化・限界・傾き0・偏微分/全微分) → 2章 歴史(年表・極限・限界革命) → 3章 パン工場(収入・費用・利益、MR = MC、操業停止点) | たくさん焼くほど利益は増える? → ショウジョウバエ勝ち (F) |
| 最適化はじめの一歩 ②(入門) | `first_step_2.html` | 4章 工場(人を一人増やす、ラグランジアンとλ = 限界費用、オイラーの定理、微分方程式) → 5章 人工知能(勾配降下とミニゲーム「器にボールを入れる」、連鎖律・誤差逆伝播、特徴量設計の非線形性 vs 相互作用、正則化項) → エピローグ(時間・費用は製造業編) | 二乗項を入れれば全部うまくいく? → ショウジョウバエ勝ち (F) |
| 第1編 数学編 | `1_math_map.html` | ① 断面と一歩 ② 勾配と法線(旗竿と影) ③ ヘッセ行列・固有値・歩幅の限界 ④ 鞍点(ポテトチップス) ⑤ ヤコビアンと誤差逆伝播 ⑥ 囲いに沿って歩く(ラグランジュの未定乗数、影の価格) | 傾き0なら底? → ショウジョウバエ勝ち (F) |
| 第2編 実験室編 | `2_experiment_lab.html` | ① バッチサイズ(ボール三つの競走) ② 学習率の限界 ③ 重み4,416個のネットワークの断面 ④ エポックと過学習 | 小さいバッチか、全部のバッチか → 条件付き (C) |
| 第3編 矢印の畑編(入門) | `3_arrow_field.html` | 本物のx・y・z三軸空間で ① 偏微分(温度計) ② 勾配(羅針盤・等位面) ③ 発散(網の箱・インク) ④ 回転(風車) ⑤ ラプラシアン(隣の六軒) | 見た目で風車が回るか分かる? → ショウジョウバエ勝ち (F) |

七つのページはすべて白背景の単一HTMLファイルです(外部リクエストはフォント一つ)。3Dは Canvas 2D で直接描いており、ドラッグや視点ボタン・矢印キーで回せます。ページ末尾に知識索引(`#kg`)とオントロジー・書誌パッケージ(`#export`)があります。

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方: 画面上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 元になった資料と著作権

- matharium のインフォグラフィック4枚(曲面ポテトチップスの幾何、ベクトル微分演算子、ナブラ(Del)演算子 — 第3編の下地、勾配・ヤコビアン・ヘッセ行列)、matheorems の動画(グラフ曲面のヤコビアンと法線)、Machine Learning from Scratch 第39話・第43話(Facebookリール) — ユーザーが提供した資料です。原本の図・動画・コードはこのリポジトリに入れておらず、3Dとグラフはすべて新しく描きました。
- 第39話・第43話の説明文の数値は、動画内のコードを移して実行し、そのまま再現されることを確認しました(第2編の定理の検証ボックス)。ページの実験は同じ発想で新しく書いたコードなので、数値は少し違います。
- 論文: Dauphin ほか(2014)、Li ほか(2018)、Rumelhart・Hinton・Williams(1986)、Goodfellow・Bengio・Courville(2016)、Goyal ほか(2017)、He ほか(2016)、Ioffe・Szegedy(2015)、Polyak(1964)、Kingma・Ba(2015)、Song・Ermon(2019)、Gonzalez・Woods(2018)、Knott(1911)。はじめの一歩編: Leibniz(1684)、Bussotti(2003)、Lemaréchal(2012)、Hoerl・Kennard(1970)、Flux(1894)・HET website、微積分の歴史資料(Il Giardino di Archimede、Wikipedia)。
- ユーザー提供資料(インフォグラフィック・動画)の元の投稿アドレス・投稿日は、まだ受け取れていないため「未確認」と記しました。
- キャラクター名・設定・絵は著作権者の安相善の許可なく使用できません。

## フォルダ

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

作り直し: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主な数値 (説明用モデル、シード固定)

| 実験 | 値 |
|---|---|
| ニューロン一つの器の底 (w, b)、誤差 | (2.00, 1.01), 1.037 |
| ヘッセ行列の固有値 · 学習率の限界 2/λmax | 1.99 · 5.99 · 0.334 |
| カード1,000枚を見た後の誤差: 全バッチ / バッチ10 | 8.020 / 1.068 |
| 100歩後の誤差: 全バッチ / バッチ100 / バッチ10 | 1.037 / 1.039 / 1.068 |
| 鞍点対決で止まった場所の誤差: ショウジョウバエ / アバボット | 0.000 / 1.000 |
| ニューラルネット(4·64·64·1、重み4,416個)20エポック後の検証誤差: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 過学習（訓練40個）：検証の最低エポック · 1,500エポック後の訓練 / 検証 | 5 · 0.0002 / 0.243 |

## 表紙

三つのページすべてに表紙の絵が入っています(`img/`、WebP 1600·960)。原本PNGは `img/src/` にあり、指示文は `COVER_PROMPTS_optimization_3d_map.md` です。

## 修正の内訳

- v2.8 (2026-11-22): 器の1〜3編に「AI判断コーナー — この答えをそのまま信じてよい?」を追加(対決の後、整理の前、上の目次に「AI判断」)。説明用に作ったAIの回答一つに誤った主張が3つ → まず自分で判断 → 折りたたみボックスで博士の判定と根拠の数字。1編: 学習率0.5(限界2 ÷ 5.99 ≈ 0.334、倍率約−2.0)・傾き0 = 底?・負の固有値。2編: 訓練誤差だけで最後のモデルを選ぶ(早期終了)・大きいバッチは常に良い?・「普通は0.1」。3編: (y, x, 0) の風車・サンプルの発散1?(実際は3)・円筒の角度の傾きはそのまま?(距離で割る)。
- v2.7 (2026-11-22): 器の1〜3編に研究室の拡張2次適用 — 数式が多いという意見を受け「言葉でまず、数字で一度、式は折りたたみ」。① 1編 ②〜⑥・3編 ①〜⑥の数式文を言葉で書き直し、元の式は「式で見ると(分からなくても大丈夫です)」折りたたみボックスへ(1編 ② 接線・外積、③ ヘッセ行列の対称・ニュートン、④ 双曲放物面、⑤ ヤコビアン、⑥ ラグランジュ条件・影の価格、対決の地形 / 3編 ⑥ 三つの座標系の勾配 など)。② オレンジの「数学の式が苦手な助手が代わりに聞きます」ボックス12個(1編 ①〜⑥、3編 ①・③・④・⑤・⑥) — 助手の質問 → 言葉でまず → 学校の数学の単元 → 数字で一度やってみる(番号つきの段階) → 式の部品の表(折りたたみ) → 助手のまとめ。数字はすべて計算し直して確認(例: 歩幅0.25・0.75・1.1の倍率0.5・−0.5・−1.2、円の上の x + y の最大1.414・λ 0.707、サンプルのボックス 0.024 ÷ 0.008 = 3)。③ 30秒の復習(1編 傾き・偏微分、3編 ∇・∂)、2編の3行ボックスに「式が分からなくても大丈夫です」。④ 実験の表示名を日本語に(「∂f/∂u」→「u方向の傾き」、「λ₁」→「曲がり1 (λ₁)」、「6 × (平均 − 中心) ÷ h² ≈ ∇²f」→「隣の平均で測った値」)、∇の表と3編のタグを名前が先に。⑤ 行間1.8。クイズ数・知識索引のノード数はそのまま。
- v2.6 (2026-11-22): ペルソナ再検査の補完課題1〜5を反映 — ② 整理の表を「言葉で言うと」を先に・式は後ろへ、ミニゲームのルール・エピローグのΣ・オイラー–ラグランジュの前に一言、5.4 凸性・4.2 等量線/等費用線の解説、「なぜこの方法を使うか」ボックスは携帯(760px以下)では折りたたみで開始、業務ボックス2か所(① 3.3 閑散期のライン稼働、② 4.2 納品量が決まった見積もり)。⓪ ピクセル風の表紙 fs_cover_00 を反映(吹き出し「毎回どちらに直すの?」はHTMLの文字)。
- v2.5 (2026-11-22): 最初の一歩 ⓪(v1.2)・①(v1.6)・②(v1.4)に研究室拡張(ai-lab-extend)を適用 — 冒頭の「初めての方へ — このページを3行で」（何・なぜ・業務 + 略語・記号の解説）、数式のある段階20か所に「なぜこの方法を使うのか」と「数式が苦手な助手が代わりに聞きます」（学校数学の単元、式の部品表、検算した数字の例）、段階の対話20か所（アバボットの早まった結論を確かめる博士の質問を含む）。文言は `build/extend_data.py` → `build/extend.json` にまとめ、`build.js` が差し込みます。シリーズ全体で区画の単位語や梯子の表現を段階・位置・項目に変更（知識索引モジュール kgx.js の文言を含む）、「下から突き抜けて上る」→「下から上がって上へ越える」。② 下のリンク名を「もしかして… 微分好きですか？」に。
- v2.4 (2026-11-19): 第1歩 ⓪(v1.1)·①ペルソナ評価を反映 — ⓪ パラメータ規模を「数千億個以上」に修正、0.2の計算行を言葉（「wを上げる/下げる」）に変え、∂式は「数式で見る」で畳む、学習率・交差エントロピー・分布のずれ・誤報の解説、0.3の成績表に誤報の行と「検証で選んだ点数は楽観的」の一行、登場人物の帯、配置と無関係な図のタイトル。①(v1.5)の冒頭に ⓪ の一行要約。LECTURE_GUIDE を入門3時限（⓪ 時限表・クイズ正答表）に、⓪ 表紙の指示文 fs_cover_00 を追加。
- v2.3 (2026-11-18): 第1歩 ①の0章・序論（0.1〜0.4）を切り出し、導入編 **⓪ 人工知能モデルにおける最適化**（`first_step_0.html`、`build/p6.src.html`、知識索引 kg_6・refs_6・meta_6）を新設。①(v1.4)はタイトルを「もしかして… 微分はお好きですか？」に変え、プロローグから開始、②はタイトルを「工場から人工知能まで」に整理。シリーズ名は「最適化の第1歩」。目次に ⓪ カード（訓練誤差の地図と学習経路の予告、散歩）を追加。
- v2.1 (2026-11-18): 第1歩 ② 5.1にミニゲーム「歩幅ひとつでボールを器の底に入れろ」を新設 — θ ← θ − η∇L 一行で行う4判構成：1 丸い器（L = w₁² + w₂²、10歩、距離 (1 − 2η)倍 — η = 0.5 なら一度で、η > 1 なら跳ね出す）、2 細長い器（0.5w₁² + 4w₂²、25歩、急な軸が η < 0.25 を決め、緩やかな軸が歩数を決める、最高14歩）、3 霧（同じ器、器と穴を隠す、足元の −∇L 矢印と損失のみ、歩きの途中で η を変更可）、4 モメンタムのボール（0.5w₁² + 12.5w₂²、20歩、β = 0 では不可、η = 0.06・β = 0.7 で11歩）。星3段階（最大12個、ブラウザに保存）、判定ごとにハル・モア・博士の解説、歩ごとに式を記録。クイズ1問（急な軸が歩幅の限界を決める）、code/check_game51.js で検算、LECTURE_GUIDE の正答表を更新。
- v2.0 (2026-11-18): 3編(v1.2) ⑥「自ら曲がる座標 — 円柱・球面での ∇」を新設、シリーズ最高難度「ヘルゲート」（ハル E21 滝の涙、img/diff_haru_5.webp）。3Dの実験 — 直交・円柱・球面を切り替えても ∇V の矢印はそのまま（差 0°）、単位ベクトルと成分だけが変わり、倍率を忘れた矢印（橙の点線）が狂う角度。弧長 r·Δθ の実験、倍率 (1, r, 1)・(1, r, r sin θ)、表記の注意（θ：円柱は方位角、球面は極角、本ごとに θ・φ が変わる）、r = 0・sin θ = 0 の仮定、特性スケーリング・自然勾配への接続、クイズ2問、出典 [6] @matheorems（構成のみ参考、新たに描画）。目次：3編カードにヘルゲートのバッジ、難度説明にヘルゲートの一行。code/check_numbers3.js に ⑥ の検算を追加。
- v1.9 (2026-11-16): 1編(v1.5) ⑥「囲いに沿って歩く — ラグランジュの乗数」を新設 — 3Dの曲面上に円形の制約曲線（赤）と最適点、上から見た等高線での ∇f・∇g の角度実験（曲がった地面 / 例題 f = x + y）、候補2つ（最大・最小）と ∇g ≠ 0 の仮定、n + 1 個の式、λ = 影の価格（囲いを広げると df*/dc = λ）の実験、表記の注意（③の固有値 λ と区別）、クイズ2問、出典 [19] matharium「Lagrange Multipliers」（構成のみ参考、新たに描画）。第1歩 ② 4.2・5.4 から1編 ⑥ への橋渡し。code/check_numbers.js に ⑥ の検算を追加。
- v1.8.2 (2026-11-16): 第1歩 ①・② のカードのプレビューを1〜3編と同じ3Dの地図に差し替え — ① 丘の曲面の接線と傾きゼロの頂上、② 生産量の曲面 Q = 2√(LK) 上の機械4台の断面と L = 16人。
- v1.8.1 (2026-11-16): 難度バッジの再配分 — 器の1編は坂道、2編は登山、3編は岩壁（編の番号が大きいほど難しく）。3編カードの「入門」表記を削除。
- v1.8 (2026-11-16): 第1歩の名前を「最適化の第1歩 — 微分から始めよう」に変更。第1歩 ① v1.3 — 0章・序論を新設: 0.1 ニューラルネットワークの大きな絵と神経細胞1つ（0.2・0.5・0.43 → 0.608、インフォグラフィックは順序のみ参考にし新たに描画）、0.2 バッテリーセルの不良ニューロンの反復学習ダッシュボード（3D誤差地図上の経路、訓練・検証誤差、歩ごとの傾きと直した量）、0.3 複数の側面の成績表（検証の最低は16歩 vs 300歩 — 訓練誤差は低いが不良1個を見逃す）、0.4 ピボッティング = 戻って整え直す（工場B: そのまま・最初から・続きから直す）、クイズ3問、出典 [10]・[11]。勾配の復習は「準備運動」に。目次：第1歩カード2枚にプレビュー図、5枚すべてにハルの表情による難度バッジ（img/diff_haru_1〜4.webp、fruitfly-lab-expressions E01・E09・E20・E24）。
- v1.7 (2026-11-16): 勾配・ヤコビアン・ヘシアンを反映 — 1編(v1.4)のまとめに3つの比較表と「3つをつなぐ線」（転置・ヘシアン = 勾配のヤコビアン・定符号の判定・表記）、③ ヘシアンの対称性（クレロー・シュワルツ）・ヘッセと シルヴェスター・ニュートン法と「ニュートンの一歩」ボタン（鞍点でも止まる）・クイズ1問、⑤ JVP・VJP、② ∇ の箱に ∇² の表記の注意、出典 [14]〜[18]。3編(v1.1) のラプラシアンの位置の表記の注意、第1歩 ②(v1.2) 5.3 → ヘシアンへの橋渡し。知識索引に主張を6つ追加、壊れていた出典の著者名（Wikipedia）を修正。
- v1.6.3 (2026-11-16): ahnboat.xyz のカードが目次（index.html）で開くように変更。第1歩 ① v1.2 — 3.1 の後に「たくさん売ったのに、なぜ残るお金が減るの？」の場面（シア・モア・ハル → アバボット「何判が一番儲かるか選ぶんですよ！」）、3.1 に「収入より費用が速く増えると利益は減る」の説明、対決を「損の出る日にも店を開けるか？」（操業停止点）に変えて、アバボットの気づきとつながるように。
- v1.6.2 (2026-11-16): 最適化の第1歩 ①・② のペルソナ監査を反映（両ページ v1.1）— エピローグの「オイラー方程式」を変分法のオイラー–ラグランジュ方程式・最適制御の最大原理に修正し「オイラーが3回」の区別を案内、5.1 学習率 0.95・0.5 の判定文を修正、5.4 λ と囲いの半径 c の対応を明記、4.4 勾配降下 = 慣性のない滑り、5.1 「傾き0を一度に解く公式がない」に理由を修正、5.3 非線形性の文の推敲、① 1684年を「初めて出版」に統一、1.2 割線の間隔 h = 1 を明記、スライダーと対決表の単位表記（千円・万円・円）、パン工場対決の「両方損」の判定の解説。
- v1.3 (2026-11-14): 表紙の絵3枚を反映（目次・1編・2編）。
- v1.2 (2026-11-14): 研究室スキル v1.14 を適用 — 8-2 色トークン（白背景・-soft の塗り・キャラクターの色）、ボタン規則、キャンバスの格子・スタンプの色、知識索引モジュール v1.14 版、表紙の指示文を v1.14 シーズンの一節に。
- v1.1 (2026-11-14): ペルソナ監査を反映 — 白背景、クイズの正答位置の分散、3D視点ボタン・矢印キー、ヤコビアンの点スライダー、鞍点対決の身を引く動きを負の固有ベクトル方向へ一般化、生成AI箱の出典補強、2編の数値要約に歩数の表記、入門者の順序案内・一行の直観、断面の大きさ合わせ方式の注釈、モバイルのカード格子、実務箱（モメンタム・Adam・学習率スケジュール）、講師用ガイド、代替表紙のバッジ非表示。

## 3編 主要数値（説明用モデル）

| 実験 | 値 |
|---|---|
| 湧き出し (x, y, z): 箱の収支 (出る − 入る) ÷ 体積 · 式 ∇·F | 3.00 · 3 |
| 加速する流れ (x, 0, 0): 矢印が平行でも発散 | 1.00 |
| 渦 (−y, x, 0): z軸の風車の速さ · 回転 | 1.00 · (0, 0, 2) |
| インクの箱の体積、湧き出しから0.5秒後 | 4.48倍 = e^(3 × 0.5) |
| ラプラシアン: お椀 · ドーム · 鞍 x² + y² − 2z² | 6 · −6 · 0 |
| 対決の正解数: 初期ショウジョウバエ（回転を計算） · アバボット（見た目） | 4/4 · 2/4 |

## 最適化の第1歩 主要数値（説明用の例示値）

| 実験 | 値 |
|---|---|
| ① パン工場（価格2万円）: 最適生産量 · 利益 | 10判 · 4万円（15判なら −6万円） |
| ① 操業停止点（AVC最低） · 損益分岐点（ATC最低） | 8.75 · 15.85（千円） |
| ① 対決3日の利益合計: ショウジョウバエ（MR = MC + 停止） · アバボット（MR = MC、常に開店） | −36.8 · −49.3（3日目 −60.0 vs −72.6） |
| ② 工場（機械4台）: 人数 · 生産 · 利益 | 16人 · 16トン · 40万円 |
| ② 16トンの最小費用 · λ = 限界費用 | 113.14 · 7.07（1トン増の費用と一致） |
| ② 対決の検証誤差: 一次の項 · アバボット（x₂²） · ショウジョウバエ（x₁·x₂） | 2.228 · 1.209 · 0.094 |

企画文書: `plan/最適化第一歩_構成案_v3.md`、表紙の指示文: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="uz"></a>

# Koordinata oʻqlaridagi idish — 3D xarita orqali model optimallashtirish

Og‘irliklarni koordinata o‘qlari, xatoni balandlik qilib olingan 3D xarita ustida model optimallashtirishni ko‘rsatadigan laboratoriya sharhi. Hosilani endi boshlaganlar uchun mo‘ljallangan uch qismli **«Optimallashtirish birinchi qadam»** (⓪ Sun’iy intellekt modelida optimallashtirish → ① Hosila yoqadimi? → ② Fabrikadan sun’iy intellektgacha) ham bor. Laboratoriya ko‘nikmasi ai-lab-explainer v1.14 («Kunduzgi laboratoriya», oq fon)ga amal qiladi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot, shuningdek stajyorlar Sia va Moa olib boradi.

- Sayt: https://adminmrobo.github.io/optimization_3d_map/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Tepadagi "Hosila birinchi marta bo‘lsa → Optimallashtirish birinchi qadam" tasmasi va Haruning yuz ifodasi bilan qiyinlik jadvali (sayr, ko‘tarilish, tog‘ tirmashish, qoya), undan keyin idish 1–3 qismlari. Oltita kartaning hammasida oldindan ko‘rish rasmi va qiyinlik belgisi bor | — |
| Optimallashtirish birinchi qadam ⓪ (kirish) | `first_step_0.html` | Sun’iy intellekt modelida optimallashtirish — 0.1 bitta neyronni hisoblash, 0.2 takroriy o‘rganish boshqaruv paneli, 0.3 mashq/tekshiruv baho varaqasi, 0.4 fabrika B da qayta yo‘nalish (pivot) → «Qaysi tomonga tuzatishni kim aytadi?» savoli bilan ① qismga bog‘lanadi | — |
| Optimallashtirish birinchi qadam ① (kirish) | `first_step_1.html` | Hosila yoqadimi? — prolog → isitish mashqi (qiyalikni takrorlash) → 1-bob nega kerak (lahzali o‘zgarish, chegara, qiyalik 0, xususiy/to‘liq hosila) → 2-bob tarix (xronologiya, limit, chegaraviy inqilob) → 3-bob non fabrikasi (daromad, xarajat, foyda, MR = MC, ishlab chiqarishni to‘xtatish nuqtasi) | Ko‘proq pishirsak foyda ko‘payadimi? → Pashsha g‘olib (F) |
| Optimallashtirish birinchi qadam ② (kirish) | `first_step_2.html` | 4-bob fabrika (yana bir odam, Lagranjian va λ = chegaraviy xarajat, Eyler teoremasi, differensial tenglamalar) → 5-bob sun’iy intellekt (pastga tushish va «idishga to‘p solish» mini o‘yini, zanjir qoidasi va teskari tarqalish, xususiyat muhandisligi: nochiziqlilik va o‘zaro ta’sir, muntazamlashtirish) → epilog (vaqt va xarajat — ishlab chiqarish qismida) | Faqat kvadrat had qo‘shsak hammasi hal bo‘ladimi? → Pashsha g‘olib (F) |
| 1-qism matematika | `1_math_map.html` | ① Kesim va bir qadam ② Gradiyent va normal (bayroq va soya) ③ Gessian, xos qiymatlar va qadam chegarasi ④ Egar nuqtasi (kartoshka chipsi) ⑤ Yakobian va teskari tarqalish ⑥ To‘siq bo‘ylab yurish (Lagranj ko‘paytuvchisi, soya narxi) | Gradiyent 0 bo‘lsa tubmi? → Pashsha g‘olib (F) |
| 2-qism tajriba laboratoriyasi | `2_experiment_lab.html` | ① Paket oʻlchami (uchta toʻp poygasi) ② Oʻrganish tezligi chegarasi ③ 4416 vaznli neyron tarmoq kesimi ④ Davr va haddan tashqari moslashish | Kichik paketmi, to‘liq paketmi → shartli (C) |
| 3-qism o‘q maydoni (kirish) | `3_arrow_field.html` | Haqiqiy x·y·z uch o‘qli fazoda ① xususiy hosila (termometr) ② gradiyent (kompas, sath yuzasi) ③ divergensiya (to‘r qutisi, bo‘yoq) ④ rotor (parrak) ⑤ Laplasian (oltita qo‘shni uy) | Tashqi ko‘rinishdan parrak aylanayotganini bilsa bo‘ladimi? → Pashsha g‘olib (F) |

Yetti sahifaning hammasi oq fonli yagona HTML fayl (tashqi so‘rov — bitta shrift). 3D Canvas 2D bilan chizilgan, sudrab yoki ko‘rinish tugmalari va o‘q tugmalari bilan aylantiriladi. Sahifa oxirida bilim indeksi (`#kg`) va ontologiya-bibliografiya to‘plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili bilan kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tarjima fayli `nom.til_kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Asos materiallar va mualliflik huquqi

- matharium infografika 4 varaq (egri chipsning geometriyasi, vektor differensial operatorlari, nabla (Del) operatori — 3-qismning asosi, gradiyent·Yakobian·Gessian), matheorems video (grafik sirtining Yakobiani va normali), Machine Learning from Scratch 39 va 43-qismlar (Facebook rilslari) — foydalanuvchi taqdim etgan materiallar. Asl rasm, video va kod bu omborga joylanmagan, 3D va grafiklarning hammasi qayta chizilgan.
- 39 va 43-qism tavsifidagi sonlar videodagi kod ko‘chirilib ishga tushirilganda aynan takrorlangani tekshirilgan (2-qism xulosasidagi tekshiruv qutisi). Sahifadagi tajribalar xuddi shu g‘oya bo‘yicha qayta yozilgan kod bilan, shuning uchun sonlar biroz farq qiladi.
- Maqolalar: Dauphin va boshq. (2014), Li va boshq. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal va boshq. (2017), He va boshq. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Birinchi qadam qismi: Leybnits (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) va HET veb-sayti, hisob tarixi manbalari (Il Giardino di Archimede, Wikipedia).
- Foydalanuvchi taqdim etgan materiallarning (infografika va video) asl post manzili va sanasi hali olinmagan, shuning uchun "aniqlanmagan" deb yozilgan.
- Qahramon nomlari, sozlamalari va rasmlardan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

## Papka

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Qayta yaratish: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Asosiy sonlar (tushuntirish modeli, tasodif qiymati belgilangan)

| Tajriba | Qiymat |
|---|---|
| Bitta neyron idishi tubi (w, b), xato | (2.00, 1.01), 1.037 |
| Gessian xos qiymatlari · o‘rganish tezligi chegarasi 2/λmax | 1.99 · 5.99 · 0.334 |
| 1000 karta koʻrilgandan keyingi xato: toʻliq paket / paket 10 | 8.020 / 1.068 |
| 100 qadamdan keyin xato: to‘liq paket / paket 100 / paket 10 | 1.037 / 1.039 / 1.068 |
| Egar bellashuvida to‘xtagan joy xatosi: pashsha / AbaBot | 0.000 / 1.000 |
| Neyron tarmoq (4·64·64·1, 4416 ta vazn) 20 davrdan keyin tekshiruv xatosi: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Ortiqcha moslashish (mashq 40 ta): tekshiruv eng past davr · 1 500 davrdan keyin mashq / tekshiruv | 5 · 0.0002 / 0.243 |

## Muqova

Uchala sahifada ham muqova rasmi bor (`img/`, WebP 1600·960). Asl PNG fayllar `img/src/` da, ko‘rsatma `COVER_PROMPTS_optimization_3d_map.md` da.

## Tuzatishlar tarixi

- v2.8 (2026-11-22): 1–3 qismlarga "AI hukmi — bu javobga shunchaki ishonsa bo‘ladimi?" bo‘limi qo‘shildi (bellashuvdan keyin, xulosadan oldin, yuqori mundarijada "AI hukmi"). Tuzilgan AI javobida uchta noto‘g‘ri da’vo → avval o‘zingiz hukm qiling → yig‘iladigan qutida doktor hukmi va raqamli asos. 1-qism: o‘rganish tezligi 0.5 (chegara 2 ÷ 5.99 ≈ 0.334, koeffitsient taxminan −2.0), gradiyent 0 = tub?, manfiy xos qiymat. 2-qism: faqat mashq xatosiga qarab oxirgi modelni tanlash (erta to‘xtash), katta paket har doim yaxshimi?, "odatda 0.1". 3-qism: (y, x, 0) parrak, manba divergensiyasi 1? (aslida 3), silindrik burchak gradiyentni o‘zgartiradimi? (masofaga bo‘linadi).
- v2.7 (2026-11-22): 1–3 qismlarga laboratoriyaning ikkinchi kengaytirilishi qo‘llandi — formulalar ko‘p degan fikrga ko‘ra "avval so‘z, keyin bir marta raqam, formula yig‘iladigan bo‘limda". ① 1-qism ②–⑥ va 3-qism ①–⑥ dagi formula gaplari so‘z bilan qayta yozildi, asl formulalar «Formula bilan (bilmasangiz ham bo‘ladi)» yig‘iladigan qutida (1-qism ② urinma va tashqi ko‘paytma, ③ Gessian simmetriyasi va Nyuton, ④ giperbolik paraboloid, ⑤ Yakobian, ⑥ Lagranj sharti va soya narxi, bellashuv xaritasi; 3-qism ⑥ uch koordinata tizimidagi gradiyent va b.). ② Sariq "yordamchi formula so‘rasa, doktor javob beradi" qutilari 12 ta (1-qism ①–⑥, 3-qism ①, ③, ④, ⑤, ⑥) — yordamchi savoli → avval so‘z bilan → maktab matematikasi mavzusi → raqam bilan bir marta sinab ko‘rish (raqamlangan bosqichlar) → formula bo‘laklari jadvali (yig‘iladigan) → yordamchining xulosasi. Barcha raqamlar qayta hisoblab tekshirildi (masalan, qadam 0.25·0.75·1.1 koeffitsientlari 0.5·−0.5·−1.2, aylanadagi x + y maksimumi 1.414·λ 0.707, manba qutisi 0.024 ÷ 0.008 = 3). ③ 30 soniyalik takrorlash (1-qism gradiyent va qisman hosila, 3-qism ∇ va ∂), 2-qismning 3 qatorli qutisiga "formulani bilmasangiz ham bo‘ladi" qo‘shildi. ④ Tajriba belgilari o‘zbekchada ("∂f/∂u" → "u yo‘nalishidagi qiyalik", "λ₁" → "egrilik 1 (λ₁)", "6 × (o‘rta − markaz) ÷ h² ≈ ∇²f" → "qo‘shnilar o‘rtachasi bilan o‘lchangan qiymat"), ∇ jadvali va 3-qism teglari avval nom bilan. ⑤ Qator oralig‘i 1.8. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v2.6 (2026-11-22): shaxs tekshiruvi bo‘yicha 1–5 vazifalar kiritildi — ② jadvallar avval "so‘z bilan", formulalar keyin; mini o‘yin qoidasi, epilog Σ va Eyler–Lagranj oldiga bir qator so‘z; 5.4 qavariqlik; 4.2 tekislik/xarajat chizig‘i izohi; "Nega bu usul" qutisi telefonda (760px dan kichik) yig‘ilgan holda ochiladi; ikkita ish qutisi (① 3.3 past mavsumda liniyani ishga tushirish, ② 4.2 yetkazib berish hajmi belgilangan taklif). ⓪ piksel uslubidagi muqova fs_cover_00 qo‘llandi (nutq pufagi "har safar qaysi tomonga tuzatasiz?" HTML matni).
- v2.5 (2026-11-22): birinchi qadamlar ⓪(v1.2)·①(v1.6)·②(v1.4) ga laboratoriya kengaytmasi (ai-lab-extend) qoʻllandi — sarlavha ostidagi «Birinchi marta kelganlar uchun — bu sahifa 3 qatorda» (nima·nega·ish, qisqartma va belgilar izohi), formula bor 20 bosqichning har birida «Nega bu usul?» va «Matematikadan qiynalayotgan yordamchi oʻrniga soʻraydi» (maktab matematikasi boʻlimi, formula boʻlaklari jadvali, tekshirilgan raqamli misol), 20 ta bosqich muloqoti (AbaBot shoshqaloq xulosasini tekshiruvchi doktor savoli bilan). Matnlar `build/extend_data.py` → `build/extend.json` ga yigʻilib `build.js` tomonidan qoʻyiladi. Butun seriyada boʻlim birliklari va pogʻona iboralari bosqich, oʻrin, band bilan almashtirildi (bilimlar indeksi moduli kgx.js matnlari ham), "pastdan teshib chiqib" → "pastdan chiqib yuqoriga oʻtib". ② Quyidagi havola nomi «Balki… hosila yoqadimi?» deb oʻzgartirildi.
- v2.4 (2026-11-19): Birinchi qadam ⓪ (v1.1) · ① persona bahosi aks ettirildi — ⓪ parametrlar miqyosi «yuz milliardlab» deb toʻgʻrilandi, 0.2 hisob qatori soʻzga aylantirildi («w ni koʻtaramiz/tushiramiz»), ∂ formulasi «formula sifatida koʻrish» ga yigʻildi, oʻrganish tezligi, kross-entropiya, taqsimot siljishi va yolgʻon signal izohlari, 0.3 natijalar jadvaliga yolgʻon signal qatori va «tekshiruv bilan tanlangan ball optimistik» degan bir qator, qahramonlar belgisi, joylashuvga bogʻliq boʻlmagan rasm sarlavhasi. ① (v1.5) boshiga ⓪ ning bir qatorli xulosasi. LECTURE_GUIDE kirish 3 darsga (⓪ dars jadvali, test javoblari jadvali) aylantirildi, ⓪ muqova koʻrsatmasi fs_cover_00 qoʻshildi.
- v2.3 (2026-11-18): Birinchi qadam ① ning 0-bob kirishi (0.1–0.4) ajratilib, kirish qismi **⓪ Sun'iy intellekt modellarida optimallashtirish** (`first_step_0.html`, `build/p6.src.html`, bilimlar indeksi kg_6 · refs_6 · meta_6) sifatida yaratildi. ① (v1.4) sarlavhasi «Balki… hosilani yoqtirasizmi?» ga oʻzgartirildi va prologdan boshlanadi, ② sarlavhasi «Fabrikadan sun'iy intellektgacha» qilib tartiblandi. Seriya nomi «Optimallashtirish birinchi qadam». Mundarijaga ⓪ kartasi qoʻshildi (oʻquv xato xaritasi va oʻrganish yoʻlini oldindan koʻrish, sayohat).
- v2.1 (2026-11-18): Birinchi qadam ② 5.1 ga mini o'yin «Bitta qadam bilan to'pni idish tubiga tushiring» qo'shildi — θ ← θ − η∇L bir qatorda 4 bosqichli tuzilma: 1 Dumaloq idish (L = w₁² + w₂², 10 qadam, masofa (1 − 2η) marta — η = 0.5 bo'lsa bir zumda, η > 1 bo'lsa sakrab chiqadi), 2 Cho'zinchoq idish (0.5w₁² + 4w₂², 25 qadam, tik o'q η < 0.25 ni belgilaydi, yassi o'q qadam sonini belgilaydi, eng yaxshi 14 qadam), 3 Tuman (xuddi shu idish, idish va teshik yashirin, oyoq ostida −∇L o'qi va faqat yo'qotish, qadam davomida η ni o'zgartirish mumkin), 4 Momentum to'p (0.5w₁² + 12.5w₂², 20 qadam, β = 0 bo'lsa imkonsiz, η = 0.06·β = 0.7 bo'lsa 11 qadam). 3 bosqichli yulduz (12 tagacha, brauzerda saqlanadi), har bir hukmda Haru, Moa va doktor sharhi, har qadamda formula yozuvi. Test 1 savol (tik o'q qadam chegarasini belgilaydi), code/check_game51.js tekshiruvi, LECTURE_GUIDE javoblar jadvali yangilandi.
- v2.0 (2026-11-18): 3-qism (v1.2) ⑥ «O'z-o'zidan egiluvchi koordinatalar — silindr va sferada ∇» qo'shildi, seriyaning eng qiyin «Jahannam darvozasi» darajasi (Haru E21 sharshara ko'z yoshlari, img/diff_haru_5.webp). 3D tajriba — dekart, silindrik va sferik almashtirilganda ham ∇V o'qi o'zgarmaydi (farq 0°), faqat birlik vektorlar va komponentlar o'zgaradi, miqyosni unutgan o'q (sariq nuqtali chiziq) burchagi buziladi. Yoy uzunligi r·Δθ tajribasi, miqyos (1, r, 1)·(1, r, r sin θ), belgilar haqida ogohlantirish (θ: silindrda azimut, sferada qutb burchagi, kitoblarda θ·φ almashinadi), r = 0 · sin θ = 0 taxmini, xususiyat masshtablash va tabiiy gradiyent bilan bog'lanish, 2 savol test, manba [6] @matheorems (faqat tuzilishi, yangidan chizilgan). Mundarija: 3-qism kartasida «Jahannam darvozasi» nishoni, qiyinlik tavsifida bir qator. code/check_numbers3.js ga ⑥ tekshiruvi qo'shildi.
- v1.9 (2026-11-16): 1-qism (v1.5) ⑥ «Devor bo'ylab yurish — Lagranj ko'paytuvchisi» qo'shildi — 3D sirt ustida aylana shakldagi cheklov egri chizig'i (qizil) va optimal nuqta, tepadan ko'ringan sath chiziqlarida ∇f va ∇g orasidagi burchak tajribasi (egri yer / misol f = x + y), ikki nomzod (maksimum va minimum) va ∇g ≠ 0 taxmini, n + 1 tenglama, λ = soya narxi (devorni kengaytirsangiz df*/dc = λ) tajribasi, belgilar haqida ogohlantirish (③ dagi xos qiymat λ dan farqi), 2 savol test, manba [19] matharium «Lagrange Multipliers» (faqat tuzilishi, yangidan chizilgan). Birinchi qadam ② 4.2 va 5.4 dan 1-qism ⑥ ga ko'prik. code/check_numbers.js ga ⑥ tekshiruvi qo'shildi.
- v1.8.2 (2026-11-16): Birinchi qadam ①·② kartalaridagi oldindan ko'rish 1–3 qismlar bilan bir xil 3D xaritaga almashtirildi — ① tepalik sirtining urinmasi va nol qiyalikli cho'qqi, ② Q = 2√(LK) ishlab chiqarish sirti ustida 4 mashina kesimi va L = 16 kishi.
- v1.8.1 (2026-11-16): Qiyinlik nishonlari qayta taqsimlandi — idish 1-qism ko'tarilish, 2-qism tog' ko'tarilishi, 3-qism qoyaga chiqish (qism raqami katta bo'lsa qiyinroq). 3-qism kartasidagi «boshlang'ich» yozuvi olib tashlandi.
- v1.8 (2026-11-16): Birinchi qadam nomi «Optimallashtirish birinchi qadam — hosiladan boshlash» deb o'zgartirildi. Birinchi qadam ① v1.3 — 0-bob kirish qo'shildi: 0.1 neyron tarmoqning katta manzarasi va bitta neyron (0.2·0.5·0.43 → 0.608, infografikadan faqat ketma-ketlik olindi, yangidan chizilgan), 0.2 batareya xujayrasidagi nosoz neyronning takroriy o'rganish boshqaruv paneli (3D xato xaritasi ustidagi yo'l, o'quv va tekshiruv xatosi, har qadamda gradiyent va tuzatilgan miqdor), 0.3 ko'p tomonli natijalar jadvali (tekshiruv minimumi 16 qadam va 300 qadam — o'quv xatosi past, lekin 1 ta nosozni o'tkazib yuborgan), 0.4 Pivoting = orqaga qaytib qayta sozlash (3-fabrika: o'sha holda, boshidan, davom ettirib tuzatish), test 3 savol, manba [10]·[11]. Gradiyent takrori «isitish mashqi» deb nomlandi. Mundarija: birinchi qadam ikki kartasida oldindan ko'rish rasmi, besh kartaning hammasida Haru yuz ifodasi qiyinlik nishoni (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Gradiyent, Yakobian va Gessian aks ettirildi — 1-qism (v1.4) xulosasiga uchta taqqoslash jadvali va «uchalasini bog'lovchi chiziq» (transpozitsiya · Gessian = gradiyentning Yakobiani · musbat aniqlik aniqlash · belgilar), ③ Gessian simmetriyasi (Klero · Shvarts) · Gessian va Sylvester · Nyuton usuli «Nyuton qadami» tugmasi (egarda ham to'xtaydi) · 1 savol test, ⑤ JVP·VJP, ② ∇ qutisiga ∇² belgisi haqida ogohlantirish, manbalar [14]~[18]. 3-qism (v1.1) Laplasian joyi belgisi haqida ogohlantirish, birinchi qadam ② (v1.2) 5.3 → Gessian ko'prigi. Bilimlar indeksiga 6 ta da'vo qo'shildi, buzilgan manba muallifi (Wikipedia) tuzatildi.
- v1.6.3 (2026-11-16): ahnboat.xyz kartasi mundarija (index.html) sifatida ochiladigan qilindi. Birinchi qadam ① v1.2 — 3.1 dan keyin «Ko'p sotdik, lekin qo'lga tushgan pul nega kamaydi?» sahnasi (Siya · Moa · Haru → AbaBot «Eng ko'p foyda beradigan sonni tanlaymiz!»), 3.1 ga «Daromad xarajatdan tezroq o'ssa foyda kamayadi» tushuntirishi, bellashuv «Zarar ko'rgan kunlarda ham eshikni ochamizmi?» (ishlab chiqarishni to'xtatish nuqtasi) qilib o'zgartirildi, AbaBot ning anglashi bilan bog'landi.
- v1.6.2 (2026-11-16): Optimallashtirish birinchi qadam ①·② persona auditi aks ettirildi (ikki sahifa v1.1) — epilogdagi «Eyler tenglamasi» variatsion hisobning Eyler–Lagranj tenglamasi va optimal boshqaruvning maksimal printsipi deb tuzatildi, «Eyler uch marta» farqi izohlandi, 5.1 o'rganish tezligi 0.95 va 0.5 hukm matni tuzatildi, 5.4 λ va devor radiusi c juftligi aniq qilindi, 4.4 gradiyent tushishi = inertsiyasiz sirpanish, 5.1 «gradiyent nolini bir zumda topadigan formula yo'q» deb sabab tuzatildi, 5.3 chiziqsizlik jumlasi silliqlandi, ① 1684 «birinchi nashr» deb birxillashtirildi, 1.2 vatar oralig'i h = 1 aniqlandi, sürgichlar va bellashuv jadvali birliklari belgilandi (ming von · o'n ming von · von), non fabrikasi bellashuvidagi «ikkalasi ham zarar» hukmi sharhlandi.
- v1.3 (2026-11-14): Muqova uchta rasm aks ettirildi (mundarija, 1-qism va 2-qism).
- v1.2 (2026-11-14): Laboratoriya ko'nikmasi v1.14 qo'llandi — 8-2 rang tokenlari (oq fon · -soft to'ldirish · qahramon ranglari), tugma qoidalari, kanvas to'ri va muhr ranglari, bilimlar indeksi moduli v1.14 varianti, muqova ko'rsatmasi v1.14 mavsum iborasiga.
- v1.1 (2026-11-14): persona auditi aks ettirildi — oq fon, test javoblarini tarqatish, 3D ko'rinish tugmalari va o'q tugmalari, nuqta sürgichi yakobian, egar bellashuvining chetga chiqishi manfiy xos vektor yo'nalishiga umumlashtirildi, generativ AI qutisi manbalari kuchaytirildi, 2-qism raqamli xulosasiga qadamlar soni yozuvi, yangi boshlovchilar tartibi va bir qatorli intuitsiya, kesim o'lchami moslash usuli izohi, mobil karta to'ri, amaliy qutilar (momentum · Adam · o'rganish tezligi jadvali), o'qituvchi uchun qo'llanma, zaxira muqova nishoni yashirildi.

## 3-qism asosiy raqamlari (tushuntirish modeli)

| Tajriba | Qiymat |
|---|---|
| Manba (x, y, z): quti hisobi (chiqqan − kirgan) ÷ hajm · formula ∇·F | 3.00 · 3 |
| Tezlashuvchi oqim (x, 0, 0): o'qlar parallel bo'lsa ham tarqalish | 1.00 |
| Girdob (−y, x, 0): z o'qi shamol g'ildiragi tezligi · aylanish | 1.00 · (0, 0, 2) |
| Bo'yoq qutisi hajmi, manbadan 0.5 soniya keyin | 4.48 marta = e^(3 × 0.5) |
| Laplasian: idish · gumbaz · egar x² + y² − 2z² | 6 · −6 · 0 |
| Bellashuvda to'g'ri topilgan: drozofila (aylanish hisobi) · AbaBot (tashqi ko'rinish) | 4/4 · 2/4 |

## Birinchi qadam asosiy raqamlari (tushuntirish uchun misol qiymatlar)

| Tajriba | Qiymat |
|---|---|
| ① Non fabrikasi (narx 20 ming von): eng yaxshi ishlab chiqarish · foyda | 10 partiya · 40 ming von (15 partiya bo'lsa −60 ming von) |
| ① Ishlab chiqarishni to'xtatish nuqtasi (AVC minimum) · Zarar-foyda tenglik nuqtasi (ATC minimum) | 8.75 · 15.85 (ming von) |
| ① Uch kunlik bellashuv foydasi yig'indisi: drozofila (MR = MC + to'xtatish) · AbaBot (MR = MC, doim ochiq) | −36.8 · −49.3 (3-kuni −60.0 va −72.6) |
| ② Fabrika (4 mashina): odamlar soni · ishlab chiqarish · foyda | 16 kishi · 16 tonna · 400 ming von |
| ② 16 tonnaning eng kam xarajati · λ = chegaraviy xarajat | 113.14 · 7.07 (qo'shimcha 1 tonna xarajatiga mos) |
| ② Bellashuvda tekshiruv xatosi: birinchi tartib hadi · AbaBot (x₂²) · drozofila (x₁·x₂) | 2.228 · 1.209 · 0.094 |

계획 문서: `plan/최적화첫걸음_구성안_v3.md`, 표지 지시문: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ru"></a>

# Чаша на осях координат — оптимизация модели на 3D-карте

Комментарии лаборатории: оптимизация модели на 3D-карте, где веса — оси, а ошибка — высота. Есть также вводная серия **«Первый шаг к оптимизации»** для тех, кто впервые видит производные: ⓪ Оптимизация в моделях ИИ → ① А вы любите производные? → ② От фабрики до ИИ. Следует стилю ai-lab-explainer v1.14 («дневная лаборатория», белый фон). Ведут доктор, помощник Хару, исследователь-дрозофила, АбаБот и стажёры Сия и Моа.

- Сайт: https://adminmrobo.github.io/optimization_3d_map/index.ru.html
- Автор: Ан Санъсун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Сверху полоса «Впервые с производными? → Первый шаг к оптимизации» и значки сложности (лица Хару в четырёх степенях: прогулка, подъём, восхождение, скалолазание), ниже части 1–3 с карточками. Все шесть карточек имеют превью и значок сложности. | — |
| Первый шаг ⓪ (введение) | `first_step_0.html` | Оптимизация в моделях ИИ — 0.1 расчёт одного нейрона, 0.2 панель повторного обучения, 0.3 табель обучения и проверки, 0.4 перенастройка на фабрике B → «Как понять, куда исправлять?» ведёт к ① | — |
| Первый шаг ① (введение) | `first_step_1.html` | А вы любите производные? — пролог → разминка (повторение наклона) → глава 1 зачем (мгновенное изменение, предел, нулевой наклон, частная/полная производная) → глава 2 история (хронология, предел, предельная революция) → глава 3 хлебная фабрика (выручка, издержки, прибыль, MR = MC, точка остановки) | Чем больше печь, тем выгоднее? → дрозофила выигрывает (F) |
| Первый шаг ② (введение) | `first_step_2.html` | Глава 4 фабрика (ещё один работник, лагранжиан и λ = предельные издержки, теорема Эйлера, дифференциальные уравнения) → глава 5 ИИ (градиентный спуск и мини-игра «шарик в чашу», цепное правило и обратное распространение, конструирование признаков, регуляризация) → эпилог (время и издержки — в серии о производстве) | Достаточно ли добавить квадраты? → дрозофила выигрывает (F) |
| Часть 1 · Математика | `1_math_map.html` | ① Сечение и один шаг ② Градиент и нормаль (флагшток и тень) ③ Гессиан, собственные значения и предел шага ④ Седловая точка (чипсы) ⑤ Якобиан и обратное распространение ⑥ Идти вдоль ограды (множители Лагранжа, теневая цена) | Нулевой наклон — это дно? → дрозофила выигрывает (F) |
| Часть 2 · Лаборатория | `2_experiment_lab.html` | ① Размер батча (гонка трёх шариков) ② Предел скорости обучения ③ Срез нейросети с 4416 весами ④ Эпохи и переобучение | Маленький батч или полный? → условно (C) |
| Часть 3 · Поле стрелок (введение) | `3_arrow_field.html` | Настоящее пространство x, y, z: ① частная производная (термометр) ② градиент (компас, поверхности уровня) ③ дивергенция (коробка-сетка, краска) ④ ротор (флюгер) ⑤ лапласиан (шесть соседей) | Можно ли по виду понять, крутится ли флюгер? → дрозофила выигрывает (F) |

Все семь страниц — один HTML-файл на белом фоне (внешний запрос — только шрифт). 3D нарисован на Canvas 2D; можно тянуть мышью или крутить кнопками вида и стрелками. Внизу страницы — указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Язык

Эта серия доступна в оригинале на корейском и в шести иностранных версиях.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется его версия. Если вы зашли по адресу перевода, страница откроется как есть.
- Можно добавить `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права

- Четыре инфографики matharium (геометрия поверхности «чипсы», векторные операторы дифференцирования, оператор набла — основа части 3, градиент·якобиан·гессиан), видео matheorems (якобиан и нормаль графа поверхности), Machine Learning from Scratch эпизоды 39 и 43 (Facebook Reels) — материалы, предоставленные пользователем. Исходные рисунки, видео и код в репозиторий не включены; все 3D-карты и графики нарисованы заново.
- Цифры из описаний эпизодов 39 и 43 проверены запуском кода из видео (сверка в блоке проверки части 2). Эксперименты на странице — новый код с теми же идеями, поэтому цифры немного отличаются.
- Статьи: Dauphin и др. (2014), Li и др. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal и др. (2017), He и др. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Вводная серия: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894), HET website, материалы по истории анализа (Il Giardino di Archimede, Wikipedia).
- Адреса и даты исходных публикаций инфографик и видео, предоставленных пользователем, пока не получены, поэтому указано «не подтверждено».
- Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ahn Sangsun.

## Папка

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Пересборка: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Основные числа (пояснительная модель, фиксированное зерно)

| Эксперимент | Значение |
|---|---|
| Дно чаши одного нейрона (w, b), ошибка | (2.00, 1.01), 1.037 |
| Собственные значения гессиана · предел скорости обучения 2/λmax | 1.99 · 5.99 · 0.334 |
| Ошибка после просмотра 1000 карточек: полный батч / батч 10 | 8.020 / 1.068 |
| Ошибка после 100 шагов: полный батч / батч 100 / батч 10 | 1.037 / 1.039 / 1.068 |
| Ошибка в точке остановки у седла: дрозофила / АбаБот | 0.000 / 1.000 |
| Ошибка на валидации нейросети (4·64·64·1, 4416 весов) за 20 эпох: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Переобучение (40 примеров для обучения): эпоха минимума проверки · после 1 500 эпох обучение / проверка | 5 · 0.0002 / 0.243 |

## Обложки

У всех трёх страниц есть обложки (`img/`, WebP 1600·960). Исходные PNG лежат в `img/src/`, описание промптов — в `COVER_PROMPTS_optimization_3d_map.md`.

## Изменения

- v2.8 (2026-11-22): в главах 1–3 добавлен «Угол ИИ — можно ли верить этому ответу?» (после поединка, перед итогами; в оглавлении вверху — «ИИ-суждение»). Один ответ ИИ, оформленный для объяснения, содержит три ложных утверждения → сначала свой вывод → в раскрывающемся блоке вердикт Доктора и числа-обоснования. Глава 1: шаг 0.5 (предел 2 ÷ 5.99 ≈ 0.334, множитель около −2.0), нулевой наклон = дно?, отрицательные собственные значения. Глава 2: выбор последней модели только по ошибке на обучении (ранняя остановка), «большой батч всегда лучше?», «обычно 0.1». Глава 3: спираль (y, x, 0), расходимость Сэма 1? (на самом деле 3), наклон цилиндра по углу без изменений? (делится на расстояние).
- v2.7 (2026-11-22): вторая волна расширения в главах 1–3 — по замечанию «формул много» принцип «сначала словами, потом числом, формулы в раскрывающемся блоке». ① Формулы в главах 1 и 3 (①–⑥) переписаны словами, исходные формулы убраны в «Если нужны формулы (можно пропустить)» (глава 1 ②: касательная и внешнее произведение, ③: симметрия гессиана и Ньютон, ④: гиперболический параболоид, ⑤: якобиан, ⑥: условие Лагранжа и теневая цена, поединок рельефа / глава 3 ⑥: три системы координат для градиента и т.д.). ② 12 оранжевых блоков «Ассистент спросит за тех, кто не любит формулы» (глава 1 ①–⑥, глава 3 ①, ③, ④, ⑤, ⑥): вопрос ассистента → сначала словами → раздел школьной математики → «Попробуем на числах» (нумерованные шаги) → таблица частей формулы (раскрывается) → итог ассистента. Все числа пересчитаны: шаги 0.25, 0.75, 1.1 с множителями 0.5, −0.5, −1.2; x + y на окружности максимум 1.414, λ 0.707; коробка Сэма 0.024 ÷ 0.008 = 3. ③ Повторение за 30 секунд (наклон и частные производные в главе 1, ∇ и ∂ в главе 3), в трёх строках главы 2 добавлено «формулы знать не обязательно». ④ Названия экспериментальных меток переведены на понятный язык («∂f/∂u» → «наклон по u», «λ₁» → «кривизна 1 (λ₁)», «6 × (среднее − центр) ÷ h² ≈ ∇²f» → «значение по среднему соседей»), в таблице ∇ и тегах главы 3 название идёт первым. ⑤ Межстрочный интервал 1.8. Число вопросов в викторине и узлов индекса знаний не изменилось.
- v2.6 (2026-11-22): учтены замечания персоны по 1–5 — ② в таблице итогов сначала «словами», формулы после; перед мини-игрой, Σ в эпилоге и уравнением Эйлера–Лагранжа добавлена фраза простыми словами; в 5.4 пояснение выпуклости, в 4.2 разбор линий равного объёма и равных издержек; блок «Почему выбираем этот метод» на телефоне (до 760px) свёрнут по умолчанию; два рабочих блока (① 3.3 работа в межсезонье, ② 4.2 смета с заданным объёмом поставки). ⓪ Добавлена обложка в стиле пиксель-арт fs_cover_00 (подпись в облачке «каждый раз в какую сторону поворачиваем?» — текст в HTML).
- v2.5 (2026-11-22): Первые шаги ⓪ (v1.2) · ① (v1.6) · ② (v1.4) получили расширение «Лаборатория» (ai-lab-extend): после заголовка добавлен блок «Для тех, кто здесь впервые — три строки об этой странице» (что это, зачем и для какой работы, плюс расшифровка сокращений и знаков), в 20 шагах с формулами добавлены «Зачем нужен этот метод» и «Ассистент, которому трудно даются формулы, спрашивает сам» (школьный раздел математики, таблица частей формулы, проверенные численные примеры), а также 20 диалогов по шагам (включая уточняющий вопрос Доктора, проверяющий поспешный вывод АбаБота). Тексты собраны в `build/extend_data.py` → `build/extend.json` и вставляются `build.js`. По всей серии слова для разделов заменены на «шаг», «место», «пункт» (включая текст модуля указателя знаний kgx.js), «пробиваясь снизу вверх» → «поднимаясь снизу и переваливая наверх». В ссылке внизу ② название изменено на «А вы любите производные?».
- v2.4 (2026-11-19): Первые шаги ⓪ (v1.1) и ① — учтены замечания персоны-оценщика: в ⓪ величина числа параметров исправлена на «сотни миллиардов и более», строка вычисления 0.2 переписана словами («увеличиваем w / уменьшаем w»), формула ∂ свёрнута в «Посмотреть формулу»; добавлены пояснения о скорости обучения, кросс-энтропии, сдвиге распределения и ложной тревоге; в табеле 0.3 — строка ложной тревоги и фраза «точность, выбранная по валидации, оптимистична»; добавлена полоска с персонажами; подпись к рисунку больше не зависит от раскладки. ① (v1.5) — в начале краткое резюме ⓪. LECTURE_GUIDE переписан как 3 занятия по вводному курсу (план занятий ⓪ и таблица ответов на викторину), добавлена инструкция к обложке fs_cover_00.
- v2.3 (2026-11-18): Вводную часть 0 (0.1–0.4) первого шага ① вынесли в новую вступительную часть **⓪ Оптимизация в моделях искусственного интеллекта** (`first_step_0.html`, `build/p6.src.html`, указатель знаний kg_6, refs_6, meta_6). ① (v1.4) переименован в «А вы любите производные?» и начинается с пролога; ② переименован в «От завода до искусственного интеллекта». Название серии: «Первые шаги оптимизации». В оглавление добавлена карточка ⓪ (предпросмотр карты ошибок обучения и траектории, прогулка).
- v2.1 (2026-11-18): В пункт 5.1 первого шага ② добавлена мини-игра «Одним шагом заведи мяч на дно чаши»: θ ← θ − η∇L в четырёх вариантах. 1 Круглая чаша (L = w₁² + w₂², 10 шагов, расстояние (1 − 2η) раз — при η = 0.5 сразу, при η > 1 выпрыгивает). 2 Вытянутая чаша (0.5w₁² + 4w₂², 25 шагов: крутая ось задаёт η < 0.25, пологая определяет число шагов, рекорд 14). 3 Туман (та же чаша, но скрыты контуры и дно, видны только стрелка −∇L под ногами и потеря, η можно менять на ходу). 4 Шар с инерцией (0.5w₁² + 12.5w₂², 20 шагов; при β = 0 невозможно, при η = 0.06, β = 0.7 — 11 шагов). Три звезды на уровень (до 12, сохраняются в браузере), после каждого результата — пояснения Рауля, Моа и Доктора, каждый шаг записывается формулой. Вопрос викторины (крутая ось задаёт предел шага), проверка code/check_game51.js, в LECTURE_GUIDE обновлена таблица ответов.
- v2.0 (2026-11-18): В части 3 (v1.2) добавлен пункт ⑥ «Криволинейные координаты сами меняются — ∇ на цилиндре и сфере». Это самый сложный уровень серии, «адский», Рауль на рисунке E21 с водопадом слёз (img/diff_haru_5.webp). 3D-эксперимент: при переключении декартовых, цилиндрических и сферических координат стрелка ∇V остаётся на месте (отклонение 0°), меняются только базисные векторы и компоненты; стрелка, в которой забыли масштабный множитель (оранжевый пунктир), отклоняется на угол. Эксперимент с длиной дуги r·Δθ, множители (1, r, 1) и (1, r, r sin θ), предупреждение о нотации (θ — азимут у цилиндра, полярный угол у сферы, в разных книгах θ и φ меняются местами), допущение r = 0, sin θ = 0, связь с масштабированием признаков и естественным градиентом, два вопроса викторины, источник [6] @matheorems (только композиция, рисунки новые). В оглавлении на карточке части 3 добавлен значок «адский», в описании сложности — строка про адский уровень. В code/check_numbers3.js добавлена проверка ⑥.
- v1.9 (2026-11-16): В части 1 (v1.5) добавлен пункт ⑥ «Идти вдоль ограды — множители Лагранжа». На 3D-поверхности показана кривая ограничения в форме окружности (красным) и оптимальная точка, на контурной карте сверху — эксперимент с углом между ∇f и ∇g (неровный участок / пример f = x + y), два кандидата (максимум и минимум) и допущение ∇g ≠ 0, система из n + 1 уравнения, λ = теневая цена (при расширении ограды df*/dc = λ), предупреждение о нотации (отличать от собственного значения λ в ③), два вопроса викторины, источник [19] matharium «Lagrange Multipliers» (только композиция, рисунки новые). В первых шагах ② в пп. 4.2 и 5.4 добавлен мост к ⑥ части 1. В code/check_numbers.js добавлена проверка ⑥.
- v1.8.2 (2026-11-16): Превью карточек ① и ② в первых шагах заменены на такие же 3D-карты, как в частях 1–3: ① — касательная к холму и вершина с нулевым наклоном; ② — сечения четырёх станков на поверхности выпуска Q = 2√(LK), при L = 16 рабочих.
- v1.8.1 (2026-11-16): Переназначены значки сложности — часть 1 «Спуск» (чаша), часть 2 «Восхождение», часть 3 «Скалолазание» (чем больше номер части, тем сложнее). Надпись «Вводный» на карточке части 3 удалена.
- v1.8 (2026-11-16): Название первых шагов изменено на «Первые шаги оптимизации — начиная с производных». Первые шаги ① v1.3 — добавлена вводная часть 0: 0.1 Общая картина нейросети и один нейрон (0.2 · 0.5 · 0.43 → 0.608; инфографика взята только как образец порядка, рисунок новый), 0.2 Динамическая панель обучения нейрона, отвечающего за бракованную ячейку батареи (траектория на 3D-карте ошибки, ошибка обучения и валидации, на каждом шаге — градиент и поправка), 0.3 Табель по нескольким показателям (минимум на валидации на 16-м шаге против 300-го — ошибка обучения низкая, но один брак пропущен), 0.4 «Пивотинг» = вернуться и перенастроиться заново (завод B: как есть, с нуля, продолжить с исправлением), три вопроса викторины, источники [10] и [11]. Повторение градиента переименовано в «разминку». В оглавлении на двух карточках первых шагов — превью-рисунки, на всех пяти карточках — значок сложности с мимикой Рауля (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Добавлены градиент, якобиан и гессиан — в части 1 (v1.4) в резюме добавлена таблица сравнения трёх объектов и «нить, связывающая их» (транспонирование и гессиан = якобиан градиента, определённость, обозначения), в ③ — симметрия гессиана (теоремы Клеро и Шварца), гессиан и метод Ньютона с кнопкой «шаг Ньютона» (останавливается и в седловой точке), один вопрос викторины; в ⑤ — JVP и VJP; в блоке ② — предупреждение о нотации ∇² для ∇, источники [14]–[18]. В части 3 (v1.1) — предупреждение о обозначении лапласиана, в первых шагах ② (v1.2) — мост от 5.3 к гессиану. В указатель знаний добавлено 6 утверждений, исправлено неверное имя автора в источнике (Wikipedia).
- v1.6.3 (2026-11-16): Карточка ahnboat.xyz теперь открывает оглавление (index.html). Первые шаги ① v1.2 — после пункта 3.1 добавлена сцена «Продали много, почему прибыль упала?» (Сия, Моа, Рауль → АбаБот: «Надо выбрать, какой выпуск даёт самую большую прибыль!»), в 3.1 добавлено объяснение «если затраты растут быстрее выручки, прибыль падает», а сражение переформулировано как «откроем ли завод в день, когда он работает в убыток?» (точка остановки производства), чтобы оно связывалось с открытием АбаБота.
- v1.6.2 (2026-11-16): Учтены замечания персоны-оценщика для первых шагов ① и ② (обе страницы v1.1): в эпилоге «уравнение Эйлера» исправлено на уравнение Эйлера–Лагранжа вариационного исчисления и принцип максимума для оптимального управления, добавлено пояснение о трёх разных «Эйлерах»; в 5.1 исправлены формулировки для скорости обучения 0.95 и 0.5; в 5.4 явно указана пара λ и радиус ограды c; в 4.4 градиентный спуск = скольжение без инерции; в 5.1 причина изменена на «нет формулы, которая сразу даёт решение для нулевого градиента»; в 5.3 доработано предложение о нелинейности; в ① 1684 год везде заменён на «первое издание»; в 1.2 явно указано h = 1 для секущей; в ползунках и таблицах сражений добавлены единицы (тыс. won, млн won, won); в сражении хлебного завода добавлено объяснение вердикта «оба в убытке».
- v1.3 (2026-11-14): Учтены три обложки (оглавление, часть 1 и часть 2).
- v1.2 (2026-11-14): Применён навык лаборатории v1.14 — цветовые токены раздела 8-2 (белый фон, заливка -soft, цвета персонажей), правила кнопок, сетка канваса и цвета отметок, модуль указателя знаний v1.14, инструкция к обложке в сезонной формулировке v1.14.
- v1.1 (2026-11-14): Учтены замечания персоны-оценщика — белый фон, распределение правильных ответов викторины по позициям, кнопки ракурса 3D и управление стрелками, ползунок точки для якобиана, обобщение «отхода» в седловом сражении на направление собственного вектора с отрицательным собственным значением, усиление источников в блоке генеративного ИИ, пояснение о количестве шагов в числовом резюме части 2, рекомендация порядка чтения для новичков и однострочная интуиция, комментарий о способе подгонки масштаба сечения, сетка карточек на мобильных, блоки практики (момент, Adam, расписания скорости обучения), методичка для преподавателя, скрытие значка на запасной обложке.

## Основные числа части 3 (поясняющая модель)

| Эксперимент | Значение |
|---|---|
| Источник (x, y, z): (вытекает − втекает) ÷ объём в ячейке · формула ∇·F | 3.00 · 3 |
| Ускоряющийся поток (x, 0, 0): стрелки параллельны, но дивергенция ненулевая | 1.00 |
| Вихрь (−y, x, 0): скорость вращения вокруг оси z · ротор | 1.00 · (0, 0, 2) |
| Объём капли краски, через 0.5 с от источника | в 4.48 раза = e^(3 × 0.5) |
| Лапласиан: чаша · купол · седло x² + y² − 2z² | 6 · −6 · 0 |
| Угаданных сражений: Моа (вычисление ротора) · АбаБот (по внешнему виду) | 4/4 · 2/4 |

## Основные числа первых шагов оптимизации (поясняющие примерные значения)

| Эксперимент | Значение |
|---|---|
| ① Хлебный завод (цена 20 тыс. won): оптимальный выпуск · прибыль | 10 штук · 40 тыс. won (при 15 штуках −60 тыс. won) |
| ① Точка остановки производства (минимум AVC) · точка безубыточности (минимум ATC) | 8.75 · 15.85 (тыс. won) |
| ① Сумма прибыли за три дня сражения: Моа (MR = MC + остановка) · АбаБот (MR = MC, всегда открыт) | −36.8 · −49.3 (на 3-й день −60.0 против −72.6) |
| ② Завод (4 станка): число рабочих · выпуск · прибыль | 16 рабочих · 16 т · 400 тыс. won |
| ② Минимальные издержки при 16 т · λ = предельные издержки | 113.14 · 7.07 (совпадает с добавочными издержками на 1 т) |
| ② Ошибка валидации в сражении: линейный член · АбаБот (x₂²) · Моа (x₁·x₂) | 2.228 · 1.209 · 0.094 |

계획 문서: `plan/최적화첫걸음_구성안_v3.md`, 표지 지시문: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="vi"></a>

# Cái bát trên hệ trục — tối ưu mô hình qua bản đồ 3D

Đây là bài giải thích của phòng thí nghiệm nhìn tối ưu mô hình trên bản đồ 3D với trọng số là trục tọa độ và sai số là độ cao. Cũng có **“Bước đầu tối ưu”** — ba phần nhập môn cho người mới về đạo hàm (⓪ Tối ưu trong mô hình AI → ① Bạn có thích đạo hàm không? → ② Từ xưởng đến AI). Theo kỹ năng ai-lab-explainer v1.14 (“Phòng thí nghiệm ban ngày”, nền trắng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot cùng thực tập sinh Sia và Moa dẫn dắt.

- Trang: https://adminmrobo.github.io/optimization_3d_map/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Băng “Nếu đạo hàm còn mới với bạn → Bước đầu tối ưu” ở đầu trang và bảng khuôn mặt độ khó (bốn cấp biểu cảm của Haru: đi dạo, dốc lên, leo núi, vách đá), bên dưới là phần 1–3 bát. Sáu thẻ đều có ảnh xem trước và huy hiệu độ khó | — |
| Bước đầu tối ưu ⓪ (mở đầu) | `first_step_0.html` | Tối ưu trong mô hình AI — 0.1 tính một nơ-ron, 0.2 bảng điều khiển học lặp, 0.3 bảng điểm huấn luyện/kiểm định, 0.4 chỉnh lại hướng ở xưởng B (pivot) → nối sang ① bằng “Sửa theo hướng nào thì ai chỉ?” | — |
| Bước đầu tối ưu ① (nhập môn) | `first_step_1.html` | Bạn có thích đạo hàm không? — Lời mở đầu → khởi động (ôn độ dốc) → chương 1 vì sao dùng (biến thiên tức thời, cận biên, độ dốc 0, đạo hàm riêng/toàn phần) → chương 2 lịch sử (dòng thời gian, giới hạn, cách mạng cận biên) → chương 3 xưởng bánh (doanh thu, chi phí, lợi nhuận, MR = MC, điểm ngừng sản xuất) | Nướng càng nhiều thì lãi càng cao? → Ruồi giấm thắng (F) |
| Bước đầu tối ưu ② (nhập môn) | `first_step_2.html` | Chương 4 xưởng (thêm một người, Lagrangian và λ = chi phí cận biên, định lý Euler, phương trình vi phân) → chương 5 AI (hạ gradient và trò chơi nhỏ “thả bóng vào bát”, quy tắc dây chuyền và lan truyền ngược, kỹ thuật đặc trưng phi tuyến vs tương tác, số hạng điều chuẩn) → hậu ký (thời gian và chi phí thuộc phần sản xuất) | Chỉ thêm số hạng bình phương là đủ? → Ruồi giấm thắng (F) |
| Phần 1 Toán | `1_math_map.html` | ① Mặt cắt và một bước ② Gradient và pháp tuyến (cờ và bóng) ③ Hessian, trị riêng và giới hạn bước ④ Điểm yên ngựa (khoai tây chiên) ⑤ Jacobian và lan truyền ngược ⑥ Đi dọc hàng rào (nhân tử Lagrange, giá bóng) | Độ dốc 0 có phải đáy không? → Ruồi giấm thắng (F) |
| Phần 2 Phòng thí nghiệm | `2_experiment_lab.html` | ① Kích thước batch (đua ba quả bóng) ② Giới hạn tốc độ học ③ Mặt cắt mạng nơ-ron 4.416 trọng số ④ Epoch và quá khớp | Batch nhỏ hay batch đầy? → Có điều kiện (C) |
| Phần 3 Cánh đồng mũi tên (nhập môn) | `3_arrow_field.html` | Trong không gian ba trục x·y·z thật: ① đạo hàm riêng (nhiệt kế) ② gradient (la bàn và mặt đẳng trị) ③ phân kỳ (hộp lưới và mực) ④ xoáy (chong chóng) ⑤ Laplacian (sáu nhà hàng xóm) | Nhìn hình dạng có biết chong chóng có quay không? → Ruồi giấm thắng (F) |

Cả bảy trang đều là một file HTML nền trắng (ngoài một phông chữ). 3D vẽ trực tiếp bằng Canvas 2D; kéo hoặc dùng nút góc nhìn và phím mũi tên để xoay. Cuối trang có chỉ mục tri thức (`#kg`) và gói xuất ontology/thư mục (`#export`).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền

- Bốn infographic matharium (hình học yên khoai tây chiên bề mặt cong, toán tử đạo hàm vector, toán tử nabla (Del) — nền của phần 3, gradient–Jacobian–Hessian), video matheorems (Jacobian và pháp tuyến của mặt đồ thị), Machine Learning from Scratch tập 39 và 43 (Facebook Reels) — là tài liệu do người dùng cung cấp. Không đưa hình, video hay mã gốc vào kho này; 3D và đồ thị đều vẽ lại mới.
- Các con số trong phần mô tả tập 39 và 43 được xác nhận bằng cách chạy lại đúng mã trong video (hộp kiểm chứng phần 2). Thí nghiệm trên trang là mã viết lại theo cùng ý tưởng nên số hơi khác.
- Bài báo: Dauphin và cộng sự (2014), Li và cộng sự (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal và cộng sự (2017), He và cộng sự (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Bước đầu: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) và trang HET, tài liệu lịch sử giải tích (Il Giardino di Archimede, Wikipedia).
- Địa chỉ và ngày đăng gốc của các tài liệu do người dùng cung cấp (infographic, video) chưa nhận được nên ghi là “chưa xác minh”.
- Tên nhân vật, thiết lập và hình ảnh thuộc về tác giả Ahn Sangsun, không được dùng nếu không có sự cho phép.

## Thư mục

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Tạo lại: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Các số liệu chính (mô hình minh họa, hạt giống cố định)

| Thí nghiệm | Giá trị |
|---|---|
| Đáy bát của một nơ-ron (w, b), sai số | (2.00, 1.01), 1.037 |
| Trị riêng Hessian · giới hạn tốc độ học 2/λmax | 1.99 · 5.99 · 0.334 |
| Sai số sau 1.000 thẻ: batch đầy / batch 10 | 8.020 / 1.068 |
| Sai số sau 100 bước: batch đầy / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Sai số nơi dừng ở điểm yên ngựa: Ruồi giấm / AbaBot | 0.000 / 1.000 |
| Sai số kiểm định mạng nơ-ron (4·64·64·1, 4.416 trọng số) sau 20 epoch: η 0,00001 / 0,1 / 10 | 0.261 / 0.0083 / 0.393 |
| Quá khớp (40 dữ liệu huấn luyện): epoch có sai số kiểm định thấp nhất · huấn luyện / kiểm định sau 1,500 epoch | 5 · 0.0002 / 0.243 |

## Ảnh bìa

Cả ba trang đều có ảnh bìa (`img/`, WebP 1600·960). Ảnh PNG gốc nằm trong `img/src/`, và chỉ dẫn là `COVER_PROMPTS_optimization_3d_map.md`.

## Nội dung đã sửa

- v2.8 (2026-11-22): Thêm "Góc phán đoán AI — có thể tin nguyên câu trả lời này không?" vào bát 1~3 (sau phần đối đầu, trước phần tóm tắt, mục "Phán đoán AI" trong mục lục đầu trang). Một câu trả lời AI mô phỏng chứa ba khẳng định sai → tự phán đoán trước → phán quyết của tiến sĩ và số liệu trong hộp gập. Phần 1: tốc độ học 0.5 (giới hạn 2 ÷ 5.99 ≈ 0.334, hệ số khoảng −2.0)·gradient 0 = đáy?·trị riêng âm. Phần 2: chọn mô hình chỉ bằng sai số huấn luyện (dừng sớm)·batch lớn luôn tốt?·"thường là 0.1". Phần 3: trường (y, x, 0) hình chong chóng·phân kỳ của nguồn là 1? (thực tế 3)·độ dốc theo góc trụ giữ nguyên? (chia cho quãng đường).
- v2.7 (2026-11-22): Áp dụng đợt mở rộng lab thứ 2 cho Bát 1~3 — theo ý kiến rằng có quá nhiều công thức, nên làm theo nguyên tắc "nói bằng lời trước, cho một lần bằng số, phần công thức thì gấp lại". ① Đã viết lại câu chứa công thức trong Bát 1 ②~⑥ và Bát 3 ①~⑥ thành lời; công thức gốc đưa vào hộp gấp có nhãn 「Nếu xem bằng công thức (không biết cũng được)」 (Bát 1 ②: giải thích tiếp tuyến và tích ngoài; ③: đối xứng Hessian và Newton; ④: mặt parabol hypebol; ⑤: Jacobian; ⑥: điều kiện Lagrange và giá bóng; Địa hình đối đầu / Bát 3 ⑥: gradient trong ba hệ tọa độ, v.v.). ② Đã thêm 12 hộp màu cam 「Trợ lý không giỏi toán công thức sẽ hỏi thay bạn」 (Bát 1 ①~⑥, Bát 3 ①·③·④·⑤·⑥) — câu hỏi của trợ lý → nói bằng lời trước → đơn vị toán ở trường → thử làm một lần bằng số (các bước đánh số) → bảng mảnh công thức (gấp) → trợ lý tóm tắt. Mọi con số đã được tính lại để kiểm tra (ví dụ: bước 0.25·0.75·1.1 có hệ số 0.5·−0.5·−1.2; giá trị x + y lớn nhất trên đường tròn 1.414, λ 0.707; hộp mẫu 0.024 ÷ 0.008 = 3). ③ Thêm 「Ôn tập 30 giây」 (Bát 1 về độ dốc và đạo hàm riêng, Bát 3 về ∇ và ∂); hộp 3 dòng của Bát 2 ghi thêm 「không cần biết công thức cũng được」. ④ Đổi tên ký hiệu thí nghiệm sang tiếng Việt: "∂f/∂u" → "độ dốc theo u", "λ₁" → "độ cong 1 (λ₁)", "6 × (trung bình − giữa) ÷ h² ≈ ∇²f" → "giá trị tính từ trung bình các điểm lân cận"; bảng ∇ và nhãn Bát 3 đưa tên lên trước. ⑤ Giãn dòng 1.8. Số câu đố và số nút trong chỉ mục tri thức giữ nguyên.
- v2.6 (2026-11-22): Phản hồi kiểm tra persona bổ sung nhiệm vụ 1–5 — ② đưa bảng tóm tắt “nói bằng lời” lên trước, công thức xuống sau; thêm một dòng lời trước luật trò chơi nhỏ, Σ hậu ký và Euler–Lagrange; giải thích 5.4 lồi, 4.2 đường đẳng lượng/đẳng phí; hộp “Vì sao dùng phương pháp này” mở ở trạng thái thu gọn trên điện thoại (≤760px); 2 hộp nghiệp vụ (① 3.3 vận hành dây chuyền mùa thấp điểm, ② 4.2 báo giá có sản lượng giao cố định). ⓪ Áp dụng bìa pixel fs_cover_00 (bong bóng “Mỗi lần sửa theo hướng nào?” là chữ HTML).
- v2.5 (2026-11-22): Mở rộng Bước đầu tiên ⓪(v1.2)·①(v1.6)·②(v1.4) bằng phần mở rộng phòng thí nghiệm (ai-lab-extend) — sau phần đầu có "Dành cho người mới — 3 dòng cho trang này" (nội dung·lý do·ứng dụng + giải thích viết tắt và ký hiệu), 20 bước có công thức có "Vì sao dùng phương pháp này" và "Trợ lý ngại toán sẽ hỏi thay bạn" (đơn vị toán phổ thông, bảng mảnh công thức, ví dụ số đã kiểm tra lại), và 20 đoạn hội thoại theo bước (có câu hỏi của Tiến sĩ kiểm tra kết luận vội vàng của AbaBot). Đưa lời thoại vào `build/extend_data.py` → `build/extend.json` và `build.js` chèn vào. Trong toàn bộ loạt, thay từ chỉ đơn vị phân mục và cách nói thang bậc bằng bước·vị trí·mục (kể cả văn bản mô-đun chỉ mục tri thức kgx.js), "đâm xuyên từ dưới lên" → "đi lên từ dưới và vượt qua". Đổi tên liên kết dưới ② thành "Hả… bạn có thích đạo hàm không?".
- v2.4 (2026-11-19): Bước đầu tiên ⓪(v1.1)·①(v1.5) phản ánh đánh giá persona — ⓪ sửa quy mô tham số thành "hàng trăm tỷ trở lên", đổi dòng tính 0.2 thành lời ("tăng/giảm w") và gập công thức ∂ vào "xem công thức", giải thích tốc độ học, cross-entropy, dịch chuyển phân phối và báo động giả, thêm dòng báo động giả vào bảng điểm 0.3 cùng một dòng "điểm chọn theo xác thực thường lạc quan", dải nhân vật, tiêu đề hình không phụ thuộc bố cục. ①(v1.5) thêm một dòng tóm tắt ⓪ ở đầu. Đưa LECTURE_GUIDE thành 3 tiết nhập môn (bảng tiết ⓪·bảng đáp án quiz), thêm chỉ dẫn bìa fs_cover_00 cho ⓪.
- v2.3 (2026-11-18): Tách 0 chương mở đầu (0.1~0.4) của ① Bước đầu tiên khỏi bài và lập **⓪ Tối ưu hóa trong mô hình trí tuệ nhân tạo** (`first_step_0.html`, `build/p6.src.html`, chỉ mục tri thức kg_6·refs_6·meta_6). ①(v1.4) đổi tiêu đề thành "Hả… bạn có thích đạo hàm không?" và bắt đầu từ phần mở đầu, ② đổi tiêu đề thành "Từ nhà máy đến trí tuệ nhân tạo". Tên loạt là "Bước đầu tiên tối ưu hóa". Thêm thẻ ⓪ vào mục lục (xem trước bản đồ sai số huấn luyện và đường học, dạo chơi).
- v2.1 (2026-11-18): Thêm trò chơi nhỏ "Đưa quả bóng vào đáy bát bằng một bước" vào mục 5.1 của ② — cấu trúc 4 phần với θ ← θ − η∇L: 1 Bát tròn (L = w₁² + w₂², 10 bước, khoảng cách (1 − 2η) lần — η = 0.5 thì một bước, η > 1 thì bật ra ngoài), 2 Bát dài (0.5w₁² + 4w₂², 25 bước, trục dốc quyết định η < 0.25 và trục thoải quyết định số bước, tối đa 14 bước), 3 Sương mù (cùng bát nhưng ẩn bát và lỗ, chỉ hiện mũi tên −∇L dưới chân và mất mát, có thể đổi η giữa chừng), 4 Quả bóng có đà (0.5w₁² + 12.5w₂², 20 bước, β = 0 thì không thể, η = 0.06·β = 0.7 thì 11 bước). Ba cấp sao (tối đa 12 sao, lưu trong trình duyệt), mỗi lần phán đoán có giải thích của Haru·Moa·Tiến sĩ, mỗi bước ghi lại công thức. Thêm 1 câu quiz (trục dốc quyết định giới hạn bước), kiểm tra bằng code/check_game51.js, cập nhật bảng đáp án LECTURE_GUIDE.
- v2.0 (2026-11-18): Thêm ⑥ "Tọa độ tự uốn — ∇ trên hình trụ·mặt cầu" vào Tập 3(v1.2), bài khó nhất loạt "Hell Gate" với E21 Haru thác nước đẫm nước mắt (img/diff_haru_5.webp). Thí nghiệm 3D — đổi giữa Descartes·trụ·cầu mà mũi tên ∇V vẫn y nguyên (chênh 0°), chỉ có vectơ đơn vị và thành phần thay đổi, mũi tên bỏ quên hệ số (nét đứt cam) lệch góc. Thí nghiệm độ dài cung r·Δθ, hệ số (1, r, 1)·(1, r, r sin θ), lưu ý ký hiệu (θ: hình trụ là góc phương vị, hình cầu là góc cực, mỗi sách đổi θ·φ), giả định r = 0·sin θ = 0, liên hệ với chuẩn hóa đặc trưng·gradient tự nhiên, 2 câu quiz, nguồn [6] @matheorems (chỉ tham khảo cấu trúc, vẽ mới). Mục lục: thẻ Tập 3 có huy hiệu Hell Gate, mô tả độ khó có một dòng Hell Gate. Thêm kiểm tra ⑥ vào code/check_numbers3.js.
- v1.9 (2026-11-16): Thêm ⑥ "Đi dọc hàng rào — nhân tử Lagrange" vào Tập 1(v1.5) — đường cong ràng buộc hình tròn (đỏ) và điểm tối ưu trên mặt cong 3D, thí nghiệm góc giữa ∇f·∇g trên đường đồng mức nhìn từ trên (đất cong / ví dụ f = x + y), hai ứng viên (cực đại·cực tiểu) và giả định ∇g ≠ 0, hệ n + 1 phương trình, thí nghiệm λ = giá bóng (nới hàng rào thì df*/dc = λ), lưu ý ký hiệu (phân biệt với trị riêng λ ở ③), 2 câu quiz, nguồn [19] matharium "Lagrange Multipliers" (chỉ tham khảo cấu trúc, vẽ mới). Bắc cầu từ ② 4.2·5.4 đến ⑥ Tập 1. Thêm kiểm tra ⑥ vào code/check_numbers.js.
- v1.8.2 (2026-11-16): Thay ảnh xem trước thẻ ①·② Bước đầu tiên bằng bản đồ 3D giống Tập 1~3 — ① tiếp tuyến trên mặt đồi và đỉnh có độ dốc 0, ② bốn máy cắt ngang mặt sản lượng Q = 2√(LK) với L = 16 người.
- v1.8.1 (2026-11-16): Gán lại huy hiệu độ khó — Tập 1 bát là Dốc xuống, Tập 2 là Leo núi, Tập 3 là Vách đá (số tập càng lớn càng khó). Xóa chữ "Nhập môn" trên thẻ Tập 3.
- v1.8 (2026-11-16): Đổi tên Bước đầu tiên thành "Tối ưu hóa — Bắt đầu từ đạo hàm". Bước đầu tiên ① v1.3 — thêm chương mở đầu 0: 0.1 bức tranh lớn về mạng nơ-ron và một nơ-ron (0.2·0.5·0.43 → 0.608, lấy thứ tự từ infographic nhưng vẽ mới), 0.2 bảng điều khiển học lặp của nơ-ron pin lỗi (đường đi trên bản đồ sai số 3D, sai số huấn luyện·xác thực, độ dốc và lượng sửa mỗi bước), 0.3 bảng điểm nhiều mặt (điểm xác thực thấp nhất ở 16 bước vs 300 bước — sai số huấn luyện thấp nhưng bỏ sót 1 pin lỗi), 0.4 Pivoting = quay lại chỉnh đốn (nhà máy B: giữ nguyên·làm lại từ đầu·sửa tiếp), 3 câu quiz, nguồn [10]·[11]. Ôn tập độ dốc thành "khởi động". Mục lục: hai thẻ Bước đầu tiên có ảnh xem trước, cả năm thẻ có huy hiệu độ khó với biểu cảm Haru (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Phản ánh gradient·Jacobian·Hessian — tổng kết Tập 1(v1.4) có bảng so sánh ba khái niệm và "dòng nối ba khái niệm" (chuyển vị·Hessian = Jacobian của gradient·phân loại xác định dấu·ký hiệu), ③ đối xứng Hessian (Clairaut·Schwarz) và Hesse với tiêu chuẩn Sylvester·phương pháp Newton và nút "Một bước Newton" (dừng cả trên yên ngựa)·1 câu quiz, ⑤ JVP·VJP, lưu ý ký hiệu ∇² trong hộp ∇ ở ②, nguồn [14]~[18]. Lưu ý ký hiệu cho chỗ Laplacian ở Tập 3(v1.1), Bước đầu tiên ②(v1.2) 5.3 làm cầu nối đến Hessian. Thêm 6 chủ đề vào chỉ mục tri thức, sửa tên tác giả nguồn bị lỗi (Wikipedia).
- v1.6.3 (2026-11-16): Thẻ ahnboat.xyz mở ra mục lục (index.html). Bước đầu tiên ① v1.2 — sau 3.1 thêm cảnh "Bán nhiều mà sao tiền lãi lại giảm?" (Sia·Moa·Haru → AbaBot "Phải chọn số lượng nào lãi nhiều nhất đây!"), 3.1 thêm giải thích "nếu chi phí tăng nhanh hơn doanh thu thì lợi nhuận giảm", đổi phần đối đầu thành "Ngày lỗ có nên vẫn mở cửa không?" (điểm ngừng sản xuất) để nối với nhận thức của AbaBot.
- v1.6.2 (2026-11-16): Phản ánh đánh giá persona cho Bước đầu tiên ①·② (v1.1 mỗi trang) — sửa "phương trình Euler" trong phần kết thành phương trình Euler–Lagrange của phép biến phân·nguyên lý cực đại của điều khiển tối ưu, thêm chú thích phân biệt "ba lần Euler", sửa lời phán đoán tốc độ học 0.95·0.5 ở 5.1, ghi rõ cặp λ và bán kính hàng rào c ở 5.4, 4.4 làm rõ gradient descent = trượt không quán tính, 5.1 sửa lý do thành "không có công thức giải đạo hàm bằng 0 một lần", làm rõ câu phi tuyến ở 5.3, ① thống nhất 1684 là "lần xuất bản đầu", ghi h = 1 cho cát tuyến ở 1.2, ghi đơn vị cho thanh trượt và bảng đối đầu (nghìn won·vạn won·won), giải thích phán đoán "cả hai đều lỗ" của đối đầu nhà máy bánh.
- v1.3 (2026-11-14): Phản ánh ba hình bìa (mục lục·Tập 1·Tập 2).
- v1.2 (2026-11-14): Áp dụng kỹ năng phòng thí nghiệm v1.14 — mã màu 8-2 (nền trắng·nền -soft·màu nhân vật), quy tắc nút, lưới canvas và màu con dấu, bản mô-đun chỉ mục tri thức v1.14, chỉ dẫn bìa đổi thành câu mùa v1.14.
- v1.1 (2026-11-14): Phản ánh đánh giá persona — nền trắng, phân tán vị trí đáp án quiz, nút góc nhìn 3D và phím mũi tên, thanh trượt điểm Jacobian, khái quát hóa việc né theo hướng vectơ riêng âm cho đối đầu yên ngựa, bổ sung nguồn cho hộp AI tạo sinh, ghi số bước trong tóm tắt số của Tập 2, hướng dẫn thứ tự cho người mới·trực giác một dòng, chú thích cách khớp kích thước tiết diện, lưới thẻ di động, hộp thực hành (momentum·Adam·lịch tốc độ học), hướng dẫn giảng viên, ẩn huy hiệu bìa thay thế.

## Số liệu chính Tập 3 (mô hình minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| Mẫu (x, y, z): tính hộp (ra − vào) ÷ thể tích · công thức ∇·F | 3.00 · 3 |
| Dòng nhanh dần (x, 0, 0): mũi tên song song nhưng vẫn phân kỳ | 1.00 |
| Xoáy (−y, x, 0): tốc độ cánh quạt trục z · độ xoáy | 1.00 · (0, 0, 2) |
| Thể tích hộp mực, 0.5 giây sau nguồn | 4.48 lần = e^(3 × 0.5) |
| Laplacian: bát · vòm · yên ngựa x² + y² − 2z² | 6 · −6 · 0 |
| Số đáp án đúng đối đầu: ruồi giấm (tính độ xoáy) · AbaBot (nhìn hình dạng) | 4/4 · 2/4 |

## Số liệu chính Bước đầu tiên tối ưu hóa (ví dụ minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| ① Nhà máy bánh (giá 20 nghìn won): sản lượng tối ưu · lợi nhuận | 10 mẻ · 40,000 won (15 mẻ thì −60,000 won) |
| ① Điểm ngừng sản xuất (AVC thấp nhất) · điểm hòa vốn (ATC thấp nhất) | 8.75 · 15.85 (nghìn won) |
| ① Tổng lợi nhuận ba ngày đối đầu: ruồi giấm (MR = MC + ngừng) · AbaBot (MR = MC, luôn mở) | −36.8 · −49.3 (ngày 3: −60.0 vs −72.6) |
| ② Nhà máy (4 máy): số người · sản lượng · lợi nhuận | 16 người · 16 tấn · 400,000 won |
| ② Chi phí tối thiểu cho 16 tấn · λ = chi phí biên | 113.14 · 7.07 (khớp với chi phí thêm 1 tấn) |
| ② Sai số xác thực đối đầu: số hạng bậc nhất · AbaBot (x₂²) · ruồi giấm (x₁·x₂) | 2.228 · 1.209 · 0.094 |

계획 문서: `plan/최적화첫걸음_구성안_v3.md`, 표지 지시문: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bowls on Coordinate Axes — Model Optimization on a 3D Map

A lab commentary on model optimization on a 3D map with weights on the coordinate axes and error as height. It also includes the introductory three-part series **"First steps in optimization"** (⓪ Optimization in AI models → ① Do you like derivatives? → ② From the factory to AI) for people new to derivatives. It follows the ai-lab-explainer skill v1.14 ("Daytime lab", white background). The Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot, with interns Sia and Moa, guide the way.

- Site: https://adminmrobo.github.io/optimization_3d_map/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | At the top, the band "New to derivatives? → First steps in optimization" and the difficulty faces (Haru's expressions in four levels: stroll, uphill, mountain climb, rock climb), then Parts 1–3 of the bowl. All six cards have preview pictures and difficulty badges. | — |
| First steps ⓪ (intro) | `first_step_0.html` | Optimization in AI models — 0.1 computing one neuron, 0.2 the repeat-learning dashboard, 0.3 the training/validation report card, 0.4 re-planning (pivoting) at Factory B → connects to ① with "Who tells us which way to fix it?" | — |
| First steps ① (intro) | `first_step_1.html` | Do you like derivatives? — prologue → warm-up (slope review) → Chapter 1 why use them (instantaneous change, marginal, zero slope, partial/total derivatives) → Chapter 2 history (timeline, limits, the marginal revolution) → Chapter 3 bakery (revenue, cost, profit, MR = MC, shutdown point) | Is baking more always more profit? → Fruit Fly wins (F) |
| First steps ② (intro) | `first_step_2.html` | Chapter 4 factory (one more worker, Lagrangians and λ = marginal cost, Euler's theorem, differential equations) → Chapter 5 AI (gradient descent and the mini game "put the ball in the bowl", the chain rule and backpropagation, feature engineering nonlinearity vs interaction, regularization) → epilogue (time and cost are in the manufacturing part) | Will just adding squared terms do? → Fruit Fly wins (F) |
| Part 1 · Math | `1_math_map.html` | ① Cross-section and one step ② Gradient and normal (flagpole and shadow) ③ Hessian, eigenvalues and step-size limits ④ Saddle point (potato chip) ⑤ Jacobian and backpropagation ⑥ Walking along a fence (Lagrange multipliers, shadow prices) | Is zero slope always the bottom? → Fruit Fly wins (F) |
| Part 2 · Lab | `2_experiment_lab.html` | ① Batch size (the three-ball race) ② Limits of the learning rate ③ Cross-section of a neural network with 4,416 weights ④ Epochs and overfitting | Small batches or full batch? → Conditional (C) |
| Part 3 · Arrow field (intro) | `3_arrow_field.html` | In a real x·y·z three-axis space: ① partial derivatives (thermometer) ② gradient (compass and level surfaces) ③ divergence (net box, ink) ④ curl (pinwheel) ⑤ Laplacian (six neighbours) | Can you tell from appearance whether the pinwheel spins? → Fruit Fly wins (F) |

All seven pages are single HTML files on a white background (one external request for the font). The 3D is drawn directly with Canvas 2D; drag it or use the view buttons and arrow keys to rotate. At the end of the page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it moves you to that language version. Opening a translated address just opens it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and copyright

- Four matharium infographics (geometry of a curved potato chip, vector calculus operators, the nabla (Del) operator — the basis for Part 3; gradient, Jacobian, Hessian), a matheorems video (Jacobian and normal of a graph surface), and Machine Learning from Scratch episodes 39 and 43 (Facebook Reels) — these are materials provided by the user. The original drawings, videos and code are not included in this repository; the 3D and graphs were all newly drawn.
- The numbers in the descriptions of episodes 39 and 43 were checked by copying and running the code from the videos and confirming they reproduce exactly (the verification box in the Part 2 section). The experiments on the page are code newly written with the same ideas, so the numbers differ slightly.
- Papers: Dauphin et al. (2014), Li et al. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal et al. (2017), He et al. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). First-steps section: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894)·HET website, calculus history sources (Il Giardino di Archimede, Wikipedia).
- For the user-provided materials (infographics and videos), the original post URLs and dates have not yet been received, so they are recorded as "unconfirmed."
- Character names, settings and drawings may not be used without permission from the copyright holder, Ahn Sangsun.

## Folder

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

To rebuild: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Key figures (explanatory model, fixed seed)

| Experiment | Value |
|---|---|
| Bottom of a single-neuron bowl (w, b), error | (2.00, 1.01), 1.037 |
| Hessian eigenvalue · learning-rate limit 2/λmax | 1.99 · 5.99 · 0.334 |
| Error after seeing 1,000 cards: full batch / batch of 10 | 8.020 / 1.068 |
| Error after 100 steps: full batch / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Error where the saddle showdown stopped: Fruit Fly / AbaBot | 0.000 / 1.000 |
| Validation error after 20 epochs for the neural network (4·64·64·1, 4,416 weights): η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Overfitting (40 training samples): epoch of lowest validation · training / validation after 1,500 epochs | 5 · 0.0002 / 0.243 |

## Covers

All three pages have cover pictures (`img/`, WebP 1600·960). The original PNGs are in `img/src/`, and the prompts are in `COVER_PROMPTS_optimization_3d_map.md`.

## Changes

- v2.8 (2026-11-22): Added an "AI judgment corner — can you take this answer at face value?" to Parts 1–3 of the bowl (after the showdown, before the summary; "AI judgment" added to the top contents). One AI answer staged for explanation with three false claims → judge it yourself first → the Doctor's verdict and the numbers behind it in a collapsible box. Part 1: learning rate 0.5 (limit 2 ÷ 5.99 ≈ 0.334, factor about −2.0) · zero slope = bottom? · negative eigenvalue. Part 2: choosing the final model from training error alone (early stopping) · is a large batch always best? · "usually 0.1". Part 3: (y, x, 0) pinwheel · sphere divergence 1? (actually 3) · is the angle-only slope in cylindrical coordinates unchanged? (divide by distance).
- v2.7 (2026-11-22): Second round of lab expansion applied to bowl parts 1–3 — following feedback that there are too many formulas, "plain words first, numbers once, formulas collapsed." ① Rewrote the formula sentences in parts 1 ②–⑥ and 3 ①–⑥ in plain words, with the original formulas in a collapsible box "In formulas (you don't need to know this)" (Part 1 ②: tangent and cross product; ③: Hessian symmetry and Newton; ④: hyperbolic paraboloid; ⑤: Jacobian; ⑥: Lagrange conditions and shadow price; Showdown landscape / Part 3 ⑥: gradients in three coordinate systems, etc.). ② Added 12 orange "Ask the assistant, who struggles with math formulas" boxes (Part 1 ①–⑥, Part 3 ①·③·④·⑤·⑥): assistant's question → plain words first → school math unit → try it once with numbers (numbered steps) → table of formula pieces (collapsed) → assistant's summary. All numbers recalculated for verification (e.g., step size 0.25·0.75·1.1 multipliers 0.5·−0.5·−1.2, max of x + y on the circle 1.414, λ 0.707, sample box 0.024 ÷ 0.008 = 3). ③ 30-second review (Part 1 slope and partial derivatives, Part 3 ∇ and ∂), and added "you don't need to know formulas" to the Part 2 three-line box. ④ Translated experiment display names into plain words ("∂f/∂u" → "slope in the u direction", "λ₁" → "bend 1 (λ₁)", "6 × (average − center) ÷ h² ≈ ∇²f" → "value measured from neighbor averages"), with the ∇ table and Part 3 tags leading with names. ⑤ Line spacing 1.8. Number of quiz questions and knowledge-index nodes unchanged.
- v2.6 (2026-11-22): Reflected follow-up tasks 1–5 from the persona re-review — ② summary table now puts "in words" first and formulas after, a one-line plain explanation before the mini-game rules and the epilogue's Σ and Euler–Lagrange, a worked explanation of 5.4 convexity and 4.2 isoquant/isocost, the "why this method?" box starts collapsed on phones (760px and below), and two business boxes (① 3.3 running the line in the off-season, ② 4.2 a quote where the delivery quantity is fixed). ⓪ Pixel-style cover fs_cover_00 applied (the speech bubble "which way do you fix it each time?" is HTML text).
- v2.5 (2026-11-22): First Steps ⓪ (v1.2), ① (v1.6), and ② (v1.4) get the lab extension (ai-lab-extend). After the header, a "First time here? This page in 3 lines" block (what, why, use, plus abbreviation and symbol key). At 20 steps that involve formulas, a "Why this method?" block and a "Ask the assistant who struggles with math" block (school-math unit, formula-piece table, worked numbers checked). 20 step dialogues, including a Doctor question that checks AbaBot's hasty conclusion. Lab-extension copy is gathered in `build/extend_data.py` → `build/extend.json`, which `build.js` injects. Across the series, unit terms for sections are changed to stage, position, and item (including text in the knowledge-index module kgx.js), and "climbing up through the bottom" becomes "coming up from below and passing over the top." The ② bottom link is renamed to "Wait… do you like derivatives?"
- v2.4 (2026-11-19): First Steps ⓪ (v1.1) and ① get the persona review. ⓪: the parameter scale is corrected to "hundreds of billions or more"; the 0.2 calculation line is recast as words ("raise w / lower w") with the ∂ formula folded under "view the formula"; learning rate, cross-entropy, distribution shift, and false-alarm explanations added; the 0.3 scorecard gets a false-alarm row and a line saying a score chosen by validation is optimistic; a character band is added; and the figure caption no longer depends on layout. ①(v1.5): a one-line ⓪ summary at the top. LECTURE_GUIDE becomes the three-session intro guide (⓪ session table and quiz answer key), and the ⓪ cover-direction text fs_cover_00 is added.
- v2.3 (2026-11-18): The 0.1–0.4 introduction is split out of First Steps ① (the 0th chapter) into the new prelude **⓪ Optimization in AI Models** (`first_step_0.html`, `build/p6.src.html`, knowledge index kg_6, refs_6, meta_6). ① (v1.4) is retitled "Wait… do you like derivatives?" and starts at the prologue; ② is retitled "From the factory to AI." The series name becomes "First Steps in Optimization." The index gets a ⓪ card (training-error map and learning-path preview, a walk-through).
- v2.1 (2026-11-18): A mini game, "Get the ball to the bowl's bottom with one step size," is added to First Steps ② section 5.1, built on θ ← θ − η∇L in four panels: 1 round bowl (L = w₁² + w₂², 10 steps, distance shrinks by (1 − 2η) per step; η = 0.5 arrives in one, η > 1 bounces out); 2 elongated bowl (0.5w₁² + 4w₂², 25 steps, the steep axis sets η < 0.25 and the gentle axis sets the step count, best 14 steps); 3 fog (same bowl with the bowl and hole hidden, only a −∇L arrow at the feet and the loss, η can be changed mid-walk); 4 momentum ball (0.5w₁² + 12.5w₂², 20 steps, impossible with β = 0, 11 steps at η = 0.06 and β = 0.7). Three star levels (up to 12, saved in the browser), with a Haru, Moa, and Doctor commentary on each verdict and the formula logged at each step. Quiz of one question (the steep axis sets the step-size limit), verified by code/check_game51.js, and the LECTURE_GUIDE answer key is updated.
- v2.0 (2026-11-18): Volume 3 (v1.2) gets ⑥ "Self-bending coordinates — ∇ on cylinders and spheres," the series' hardest, "hell-gate" level, with Haru as E21 Waterfall Tears (img/diff_haru_5.webp). 3D experiment: switch between Cartesian, cylindrical, and spherical and the ∇V arrow stays the same (0° difference), only the unit vectors and components change; a dashed orange arrow that forgets the scale factor tilts at the wrong angle. Arc-length experiment r·Δθ, scale factors (1, r, 1) and (1, r, r sin θ), notation warning (θ is the azimuth on cylinders and the polar angle on spheres; books swap θ and φ), the r = 0 and sin θ = 0 assumptions, and links to feature scaling and natural gradient. Quiz of two questions, source [6] @matheorems (structure only, drawn new). Index: the Volume 3 card gets a hell-gate badge, and the difficulty text gets a hell-gate line. code/check_numbers3.js adds the ⑥ check.
- v1.9 (2026-11-16): Volume 1 (v1.5) gets ⑥ "Walking along the fence — Lagrange multipliers." On a 3D surface, a circular constraint curve (red) and the optimum; from a top-down contour map, a ∇f·∇g angle experiment (uneven ground / example f = x + y); two candidates (max and min) and the ∇g ≠ 0 assumption; the n + 1 equations; the experiment λ = shadow price (widening the fence gives df*/dc = λ); a notation warning (distinct from the eigenvalue λ in ③); quiz of two questions; source [19] matharium "Lagrange Multipliers" (structure only, drawn new). First Steps ② 4.2 and 5.4 link to Volume 1 ⑥. code/check_numbers.js adds the ⑥ check.
- v1.8.2 (2026-11-16): The First Steps ① and ② card previews are replaced with the same 3D maps as volumes 1–3. ①: the tangent on a hill surface and the top where the slope is 0. ②: the cross-section of four machines on the production surface Q = 2√(LK), with L = 16 people.
- v1.8.1 (2026-11-16): Difficulty badges are reassigned: bowl volume 1 uphill, volume 2 mountain climbing, volume 3 rock face (the higher the volume number, the harder). The "Intro" label on the volume 3 card is removed.
- v1.8 (2026-11-16): The First Steps title becomes "First Steps in Optimization — Starting from Derivatives." First Steps ① v1.3: a new 0th chapter. 0.1 the big picture of a neural network and a single neuron (0.2·0.5·0.43 → 0.608; the infographic gives only the order, redrawn new). 0.2 a repeated-learning dashboard for a faulty battery-cell neuron (path over a 3D error map, training and validation error, slope and correction per step). 0.3 multi-aspect scorecard (validation minimum at 16 steps vs 300 steps: training error is lower but one defect is missed). 0.4 pivoting = go back and re-plan (factory B: as-is, from scratch, or keep fixing). Three quiz questions, sources [10] and [11]. The gradient review is recast as "warm-up." Index: the two First Steps cards get preview pictures, and all five cards get Haru-expression difficulty badges (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01, E09, E20, E24).
- v1.7 (2026-11-16): Gradient, Jacobian, and Hessian are added. Volume 1 (v1.4) summary gets a comparison table of the three and a "line that ties them together" (transpose, the Hessian as the Jacobian of the gradient, definiteness tests, notation). ③ Hessian symmetry (Clairaut, Schwarz), Hesse and Sylvester, Newton's method with a "Newton step" button (it stops at saddles too), and one quiz question. ⑤ JVP and VJP. ② ∇ box gets a ∇² notation warning. Sources [14]–[18]. Volume 3 (v1.1): a Laplacian notation warning. First Steps ② (v1.2): section 5.3 links to the Hessian. The knowledge index adds six claims, and the broken source author name (Wikipedia) is fixed.
- v1.6.3 (2026-11-16): The ahnboat.xyz card opens the index (index.html). First Steps ① v1.2: after 3.1, a scene "Sales went up, so why is the profit shrinking?" (Sia, Moa, and Haru → AbaBot: "We just need to pick the number of batches with the most profit!"). Section 3.1 gets the line "If costs rise faster than revenue, profit falls." The showdown is changed to "Will we open even on a loss-making day?" (the shutdown point), tying it to AbaBot's realization.
- v1.6.2 (2026-11-16): First Steps ① and ② get the persona-audit fixes (both pages v1.1). The epilogue's "Euler equation" is corrected to the Euler–Lagrange equation of the calculus of variations and the maximum principle of optimal control, with a note on the three different "Eulers." 5.1 learning-rate 0.95 and 0.5 verdict wording is fixed; 5.4 makes the pairing of λ and fence radius c explicit; 4.4 gradient descent is explained as sliding without momentum; 5.1 the reason is fixed to "there is no formula that solves the zero-gradient condition in one step"; 5.3 nonlinearity sentence is tidied; ① unifies 1684 as "first published"; 1.2 states the secant interval h = 1; slider and showdown units are labeled (thousand won, ten thousand won, won); and the bread-factory showdown's "both lose money" verdict is explained.
- v1.3 (2026-11-14): Three cover pictures are applied (index, Volume 1, Volume 2).
- v1.2 (2026-11-14): Lab skill v1.14 applied. 8-2 color tokens (white background, -soft fills, character colors), button rules, canvas grid and stamp colors, the knowledge-index module at v1.14, and the cover directions rewritten with the v1.14 season phrase.
- v1.1 (2026-11-14): Persona audit applied. White background; quiz answer positions spread out; 3D viewpoint buttons and arrow keys; saddle-showdown sidestep generalized to the negative-eigenvector direction; Generative AI box sources strengthened; step count shown in the Volume 2 numeric summary; beginner order guide and one-line intuition; comment on the method for fitting cross-section size; mobile card grid; practical boxes (momentum, Adam, learning-rate schedules); instructor guide; cover badge hidden on the alternate cover.

## Volume 3 key figures (illustrative model)

| Experiment | Value |
|---|---|
| Source (x, y, z): box count (out − in) ÷ volume · formula ∇·F | 3.00 · 3 |
| Accelerating flow (x, 0, 0): divergence even though the arrows are parallel | 1.00 |
| Vortex (−y, x, 0): spin speed on the z-axis windmill · curl | 1.00 · (0, 0, 2) |
| Volume of a dye box, 0.5 s after the source | 4.48× = e^(3 × 0.5) |
| Laplacian: bowl · dome · saddle x² + y² − 2z² | 6 · −6 · 0 |
| Showdown correct: fruit fly (curl calculation) · AbaBot (surface appearance) | 4/4 · 2/4 |

## First Steps in Optimization key figures (illustrative example values)

| Experiment | Value |
|---|---|
| ① Bread factory (price 20,000 won): best output · profit | 10 batches · 40,000 won (at 15 batches, −60,000 won) |
| ① Shutdown point (AVC minimum) · break-even point (ATC minimum) | 8.75 · 15.85 (thousand won) |
| ① Showdown three-day profit total: fruit fly (MR = MC + shutdown) · AbaBot (MR = MC, always open) | −36.8 · −49.3 (day 3 −60.0 vs −72.6) |
| ② Factory (4 machines): number of people · output · profit | 16 people · 16 tons · 400,000 won |
| ② Minimum cost for 16 tons · λ = marginal cost | 113.14 · 7.07 (matches the extra cost of one more ton) |
| ② Showdown validation error: linear term · AbaBot (x₂²) · fruit fly (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Planning document: `plan/optimization_first_step_outline_v3.md`, cover prompts: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="en"></a>

# Bowls on Coordinate Axes — Model Optimization on a 3D Map

A lab commentary on model optimization on a 3D map with weights on the coordinate axes and error as height. It also includes the introductory three-part series **"First steps in optimization"** (⓪ Optimization in AI models → ① Do you like derivatives? → ② From the factory to AI) for people new to derivatives. It follows the ai-lab-explainer skill v1.14 ("Daytime lab", white background). The Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot, with interns Sia and Moa, guide the way.

- Site: https://adminmrobo.github.io/optimization_3d_map/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | At the top, the band "New to derivatives? → First steps in optimization" and the difficulty faces (Haru's expressions in four levels: stroll, uphill, mountain climb, rock climb), then Parts 1–3 of the bowl. All six cards have preview pictures and difficulty badges. | — |
| First steps ⓪ (intro) | `first_step_0.html` | Optimization in AI models — 0.1 computing one neuron, 0.2 the repeat-learning dashboard, 0.3 the training/validation report card, 0.4 re-planning (pivoting) at Factory B → connects to ① with "Who tells us which way to fix it?" | — |
| First steps ① (intro) | `first_step_1.html` | Do you like derivatives? — prologue → warm-up (slope review) → Chapter 1 why use them (instantaneous change, marginal, zero slope, partial/total derivatives) → Chapter 2 history (timeline, limits, the marginal revolution) → Chapter 3 bakery (revenue, cost, profit, MR = MC, shutdown point) | Is baking more always more profit? → Fruit Fly wins (F) |
| First steps ② (intro) | `first_step_2.html` | Chapter 4 factory (one more worker, Lagrangians and λ = marginal cost, Euler's theorem, differential equations) → Chapter 5 AI (gradient descent and the mini game "put the ball in the bowl", the chain rule and backpropagation, feature engineering nonlinearity vs interaction, regularization) → epilogue (time and cost are in the manufacturing part) | Will just adding squared terms do? → Fruit Fly wins (F) |
| Part 1 · Math | `1_math_map.html` | ① Cross-section and one step ② Gradient and normal (flagpole and shadow) ③ Hessian, eigenvalues and step-size limits ④ Saddle point (potato chip) ⑤ Jacobian and backpropagation ⑥ Walking along a fence (Lagrange multipliers, shadow prices) | Is zero slope always the bottom? → Fruit Fly wins (F) |
| Part 2 · Lab | `2_experiment_lab.html` | ① Batch size (the three-ball race) ② Limits of the learning rate ③ Cross-section of a neural network with 4,416 weights ④ Epochs and overfitting | Small batches or full batch? → Conditional (C) |
| Part 3 · Arrow field (intro) | `3_arrow_field.html` | In a real x·y·z three-axis space: ① partial derivatives (thermometer) ② gradient (compass and level surfaces) ③ divergence (net box, ink) ④ curl (pinwheel) ⑤ Laplacian (six neighbours) | Can you tell from appearance whether the pinwheel spins? → Fruit Fly wins (F) |

All seven pages are single HTML files on a white background (one external request for the font). The 3D is drawn directly with Canvas 2D; drag it or use the view buttons and arrow keys to rotate. At the end of the page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it moves you to that language version. Opening a translated address just opens it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and copyright

- Four matharium infographics (geometry of a curved potato chip, vector calculus operators, the nabla (Del) operator — the basis for Part 3; gradient, Jacobian, Hessian), a matheorems video (Jacobian and normal of a graph surface), and Machine Learning from Scratch episodes 39 and 43 (Facebook Reels) — these are materials provided by the user. The original drawings, videos and code are not included in this repository; the 3D and graphs were all newly drawn.
- The numbers in the descriptions of episodes 39 and 43 were checked by copying and running the code from the videos and confirming they reproduce exactly (the verification box in the Part 2 section). The experiments on the page are code newly written with the same ideas, so the numbers differ slightly.
- Papers: Dauphin et al. (2014), Li et al. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal et al. (2017), He et al. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). First-steps section: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894)·HET website, calculus history sources (Il Giardino di Archimede, Wikipedia).
- For the user-provided materials (infographics and videos), the original post URLs and dates have not yet been received, so they are recorded as "unconfirmed."
- Character names, settings and drawings may not be used without permission from the copyright holder, Ahn Sangsun.

## Folder

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

To rebuild: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Key figures (explanatory model, fixed seed)

| Experiment | Value |
|---|---|
| Bottom of a single-neuron bowl (w, b), error | (2.00, 1.01), 1.037 |
| Hessian eigenvalue · learning-rate limit 2/λmax | 1.99 · 5.99 · 0.334 |
| Error after seeing 1,000 cards: full batch / batch of 10 | 8.020 / 1.068 |
| Error after 100 steps: full batch / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Error where the saddle showdown stopped: Fruit Fly / AbaBot | 0.000 / 1.000 |
| Validation error after 20 epochs for the neural network (4·64·64·1, 4,416 weights): η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Overfitting (40 training samples): epoch of lowest validation · training / validation after 1,500 epochs | 5 · 0.0002 / 0.243 |

## Covers

All three pages have cover pictures (`img/`, WebP 1600·960). The original PNGs are in `img/src/`, and the prompts are in `COVER_PROMPTS_optimization_3d_map.md`.

## Changes

- v2.8 (2026-11-22): Added an "AI judgment corner — can you take this answer at face value?" to Parts 1–3 of the bowl (after the showdown, before the summary; "AI judgment" added to the top contents). One AI answer staged for explanation with three false claims → judge it yourself first → the Doctor's verdict and the numbers behind it in a collapsible box. Part 1: learning rate 0.5 (limit 2 ÷ 5.99 ≈ 0.334, factor about −2.0) · zero slope = bottom? · negative eigenvalue. Part 2: choosing the final model from training error alone (early stopping) · is a large batch always best? · "usually 0.1". Part 3: (y, x, 0) pinwheel · sphere divergence 1? (actually 3) · is the angle-only slope in cylindrical coordinates unchanged? (divide by distance).
- v2.7 (2026-11-22): Second round of lab expansion applied to bowl parts 1–3 — following feedback that there are too many formulas, "plain words first, numbers once, formulas collapsed." ① Rewrote the formula sentences in parts 1 ②–⑥ and 3 ①–⑥ in plain words, with the original formulas in a collapsible box "In formulas (you don't need to know this)" (Part 1 ②: tangent and cross product; ③: Hessian symmetry and Newton; ④: hyperbolic paraboloid; ⑤: Jacobian; ⑥: Lagrange conditions and shadow price; Showdown landscape / Part 3 ⑥: gradients in three coordinate systems, etc.). ② Added 12 orange "Ask the assistant, who struggles with math formulas" boxes (Part 1 ①–⑥, Part 3 ①·③·④·⑤·⑥): assistant's question → plain words first → school math unit → try it once with numbers (numbered steps) → table of formula pieces (collapsed) → assistant's summary. All numbers recalculated for verification (e.g., step size 0.25·0.75·1.1 multipliers 0.5·−0.5·−1.2, max of x + y on the circle 1.414, λ 0.707, sample box 0.024 ÷ 0.008 = 3). ③ 30-second review (Part 1 slope and partial derivatives, Part 3 ∇ and ∂), and added "you don't need to know formulas" to the Part 2 three-line box. ④ Translated experiment display names into plain words ("∂f/∂u" → "slope in the u direction", "λ₁" → "bend 1 (λ₁)", "6 × (average − center) ÷ h² ≈ ∇²f" → "value measured from neighbor averages"), with the ∇ table and Part 3 tags leading with names. ⑤ Line spacing 1.8. Number of quiz questions and knowledge-index nodes unchanged.
- v2.6 (2026-11-22): Reflected follow-up tasks 1–5 from the persona re-review — ② summary table now puts "in words" first and formulas after, a one-line plain explanation before the mini-game rules and the epilogue's Σ and Euler–Lagrange, a worked explanation of 5.4 convexity and 4.2 isoquant/isocost, the "why this method?" box starts collapsed on phones (760px and below), and two business boxes (① 3.3 running the line in the off-season, ② 4.2 a quote where the delivery quantity is fixed). ⓪ Pixel-style cover fs_cover_00 applied (the speech bubble "which way do you fix it each time?" is HTML text).
- v2.5 (2026-11-22): First Steps ⓪ (v1.2), ① (v1.6), and ② (v1.4) get the lab extension (ai-lab-extend). After the header, a "First time here? This page in 3 lines" block (what, why, use, plus abbreviation and symbol key). At 20 steps that involve formulas, a "Why this method?" block and a "Ask the assistant who struggles with math" block (school-math unit, formula-piece table, worked numbers checked). 20 step dialogues, including a Doctor question that checks AbaBot's hasty conclusion. Lab-extension copy is gathered in `build/extend_data.py` → `build/extend.json`, which `build.js` injects. Across the series, unit terms for sections are changed to stage, position, and item (including text in the knowledge-index module kgx.js), and "climbing up through the bottom" becomes "coming up from below and passing over the top." The ② bottom link is renamed to "Wait… do you like derivatives?"
- v2.4 (2026-11-19): First Steps ⓪ (v1.1) and ① get the persona review. ⓪: the parameter scale is corrected to "hundreds of billions or more"; the 0.2 calculation line is recast as words ("raise w / lower w") with the ∂ formula folded under "view the formula"; learning rate, cross-entropy, distribution shift, and false-alarm explanations added; the 0.3 scorecard gets a false-alarm row and a line saying a score chosen by validation is optimistic; a character band is added; and the figure caption no longer depends on layout. ①(v1.5): a one-line ⓪ summary at the top. LECTURE_GUIDE becomes the three-session intro guide (⓪ session table and quiz answer key), and the ⓪ cover-direction text fs_cover_00 is added.
- v2.3 (2026-11-18): The 0.1–0.4 introduction is split out of First Steps ① (the 0th chapter) into the new prelude **⓪ Optimization in AI Models** (`first_step_0.html`, `build/p6.src.html`, knowledge index kg_6, refs_6, meta_6). ① (v1.4) is retitled "Wait… do you like derivatives?" and starts at the prologue; ② is retitled "From the factory to AI." The series name becomes "First Steps in Optimization." The index gets a ⓪ card (training-error map and learning-path preview, a walk-through).
- v2.1 (2026-11-18): A mini game, "Get the ball to the bowl's bottom with one step size," is added to First Steps ② section 5.1, built on θ ← θ − η∇L in four panels: 1 round bowl (L = w₁² + w₂², 10 steps, distance shrinks by (1 − 2η) per step; η = 0.5 arrives in one, η > 1 bounces out); 2 elongated bowl (0.5w₁² + 4w₂², 25 steps, the steep axis sets η < 0.25 and the gentle axis sets the step count, best 14 steps); 3 fog (same bowl with the bowl and hole hidden, only a −∇L arrow at the feet and the loss, η can be changed mid-walk); 4 momentum ball (0.5w₁² + 12.5w₂², 20 steps, impossible with β = 0, 11 steps at η = 0.06 and β = 0.7). Three star levels (up to 12, saved in the browser), with a Haru, Moa, and Doctor commentary on each verdict and the formula logged at each step. Quiz of one question (the steep axis sets the step-size limit), verified by code/check_game51.js, and the LECTURE_GUIDE answer key is updated.
- v2.0 (2026-11-18): Volume 3 (v1.2) gets ⑥ "Self-bending coordinates — ∇ on cylinders and spheres," the series' hardest, "hell-gate" level, with Haru as E21 Waterfall Tears (img/diff_haru_5.webp). 3D experiment: switch between Cartesian, cylindrical, and spherical and the ∇V arrow stays the same (0° difference), only the unit vectors and components change; a dashed orange arrow that forgets the scale factor tilts at the wrong angle. Arc-length experiment r·Δθ, scale factors (1, r, 1) and (1, r, r sin θ), notation warning (θ is the azimuth on cylinders and the polar angle on spheres; books swap θ and φ), the r = 0 and sin θ = 0 assumptions, and links to feature scaling and natural gradient. Quiz of two questions, source [6] @matheorems (structure only, drawn new). Index: the Volume 3 card gets a hell-gate badge, and the difficulty text gets a hell-gate line. code/check_numbers3.js adds the ⑥ check.
- v1.9 (2026-11-16): Volume 1 (v1.5) gets ⑥ "Walking along the fence — Lagrange multipliers." On a 3D surface, a circular constraint curve (red) and the optimum; from a top-down contour map, a ∇f·∇g angle experiment (uneven ground / example f = x + y); two candidates (max and min) and the ∇g ≠ 0 assumption; the n + 1 equations; the experiment λ = shadow price (widening the fence gives df*/dc = λ); a notation warning (distinct from the eigenvalue λ in ③); quiz of two questions; source [19] matharium "Lagrange Multipliers" (structure only, drawn new). First Steps ② 4.2 and 5.4 link to Volume 1 ⑥. code/check_numbers.js adds the ⑥ check.
- v1.8.2 (2026-11-16): The First Steps ① and ② card previews are replaced with the same 3D maps as volumes 1–3. ①: the tangent on a hill surface and the top where the slope is 0. ②: the cross-section of four machines on the production surface Q = 2√(LK), with L = 16 people.
- v1.8.1 (2026-11-16): Difficulty badges are reassigned: bowl volume 1 uphill, volume 2 mountain climbing, volume 3 rock face (the higher the volume number, the harder). The "Intro" label on the volume 3 card is removed.
- v1.8 (2026-11-16): The First Steps title becomes "First Steps in Optimization — Starting from Derivatives." First Steps ① v1.3: a new 0th chapter. 0.1 the big picture of a neural network and a single neuron (0.2·0.5·0.43 → 0.608; the infographic gives only the order, redrawn new). 0.2 a repeated-learning dashboard for a faulty battery-cell neuron (path over a 3D error map, training and validation error, slope and correction per step). 0.3 multi-aspect scorecard (validation minimum at 16 steps vs 300 steps: training error is lower but one defect is missed). 0.4 pivoting = go back and re-plan (factory B: as-is, from scratch, or keep fixing). Three quiz questions, sources [10] and [11]. The gradient review is recast as "warm-up." Index: the two First Steps cards get preview pictures, and all five cards get Haru-expression difficulty badges (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01, E09, E20, E24).
- v1.7 (2026-11-16): Gradient, Jacobian, and Hessian are added. Volume 1 (v1.4) summary gets a comparison table of the three and a "line that ties them together" (transpose, the Hessian as the Jacobian of the gradient, definiteness tests, notation). ③ Hessian symmetry (Clairaut, Schwarz), Hesse and Sylvester, Newton's method with a "Newton step" button (it stops at saddles too), and one quiz question. ⑤ JVP and VJP. ② ∇ box gets a ∇² notation warning. Sources [14]–[18]. Volume 3 (v1.1): a Laplacian notation warning. First Steps ② (v1.2): section 5.3 links to the Hessian. The knowledge index adds six claims, and the broken source author name (Wikipedia) is fixed.
- v1.6.3 (2026-11-16): The ahnboat.xyz card opens the index (index.html). First Steps ① v1.2: after 3.1, a scene "Sales went up, so why is the profit shrinking?" (Sia, Moa, and Haru → AbaBot: "We just need to pick the number of batches with the most profit!"). Section 3.1 gets the line "If costs rise faster than revenue, profit falls." The showdown is changed to "Will we open even on a loss-making day?" (the shutdown point), tying it to AbaBot's realization.
- v1.6.2 (2026-11-16): First Steps ① and ② get the persona-audit fixes (both pages v1.1). The epilogue's "Euler equation" is corrected to the Euler–Lagrange equation of the calculus of variations and the maximum principle of optimal control, with a note on the three different "Eulers." 5.1 learning-rate 0.95 and 0.5 verdict wording is fixed; 5.4 makes the pairing of λ and fence radius c explicit; 4.4 gradient descent is explained as sliding without momentum; 5.1 the reason is fixed to "there is no formula that solves the zero-gradient condition in one step"; 5.3 nonlinearity sentence is tidied; ① unifies 1684 as "first published"; 1.2 states the secant interval h = 1; slider and showdown units are labeled (thousand won, ten thousand won, won); and the bread-factory showdown's "both lose money" verdict is explained.
- v1.3 (2026-11-14): Three cover pictures are applied (index, Volume 1, Volume 2).
- v1.2 (2026-11-14): Lab skill v1.14 applied. 8-2 color tokens (white background, -soft fills, character colors), button rules, canvas grid and stamp colors, the knowledge-index module at v1.14, and the cover directions rewritten with the v1.14 season phrase.
- v1.1 (2026-11-14): Persona audit applied. White background; quiz answer positions spread out; 3D viewpoint buttons and arrow keys; saddle-showdown sidestep generalized to the negative-eigenvector direction; Generative AI box sources strengthened; step count shown in the Volume 2 numeric summary; beginner order guide and one-line intuition; comment on the method for fitting cross-section size; mobile card grid; practical boxes (momentum, Adam, learning-rate schedules); instructor guide; cover badge hidden on the alternate cover.

## Volume 3 key figures (illustrative model)

| Experiment | Value |
|---|---|
| Source (x, y, z): box count (out − in) ÷ volume · formula ∇·F | 3.00 · 3 |
| Accelerating flow (x, 0, 0): divergence even though the arrows are parallel | 1.00 |
| Vortex (−y, x, 0): spin speed on the z-axis windmill · curl | 1.00 · (0, 0, 2) |
| Volume of a dye box, 0.5 s after the source | 4.48× = e^(3 × 0.5) |
| Laplacian: bowl · dome · saddle x² + y² − 2z² | 6 · −6 · 0 |
| Showdown correct: fruit fly (curl calculation) · AbaBot (surface appearance) | 4/4 · 2/4 |

## First Steps in Optimization key figures (illustrative example values)

| Experiment | Value |
|---|---|
| ① Bread factory (price 20,000 won): best output · profit | 10 batches · 40,000 won (at 15 batches, −60,000 won) |
| ① Shutdown point (AVC minimum) · break-even point (ATC minimum) | 8.75 · 15.85 (thousand won) |
| ① Showdown three-day profit total: fruit fly (MR = MC + shutdown) · AbaBot (MR = MC, always open) | −36.8 · −49.3 (day 3 −60.0 vs −72.6) |
| ② Factory (4 machines): number of people · output · profit | 16 people · 16 tons · 400,000 won |
| ② Minimum cost for 16 tons · λ = marginal cost | 113.14 · 7.07 (matches the extra cost of one more ton) |
| ② Showdown validation error: linear term · AbaBot (x₂²) · fruit fly (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Planning document: `plan/optimization_first_step_outline_v3.md`, cover prompts: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="zh"></a>

# 坐标轴上的碗——用 3D 地图看模型最优化

以坐标轴表示权重、以高度表示误差的 3D 地图，是观看模型优化的研究室解说。也包含为初学微分者准备的入门三篇**「优化入门」**（⓪ 人工智能模型中的优化 → ① 你喜欢微分吗？ → ② 从工厂到人工智能）。遵循研究室技能 ai-lab-explainer v1.14（"白天的研究室"，白色背景）。由博士、助手小哈鲁、果蝇研究员、算盘宝与实习生西娅、茉雅主持。

- 网站：https://adminmrobo.github.io/optimization_3d_map/index.zh.html
- 作者 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 顶部"微分刚入门？→ 优化入门"横幅与难度表情（小哈鲁表情四级：散步·上坡·登山·攀岩），其下是碗形第1–3篇。六张卡片均附预览图与难度徽章。 | — |
| 优化入门 ⓪（导入） | `first_step_0.html` | 人工智能模型中的优化 — 0.1 计算一个神经元，0.2 反复学习仪表盘，0.3 训练与验证成绩单，0.4 在工厂 B 重新调整（转向）→ 以"修正方向由谁告诉我们？"连接到 ① 篇 | — |
| 优化入门 ①（入门） | `first_step_1.html` | 你喜欢微分吗？ — 序幕 → 热身（斜率复习）→ 第1章 为什么用（瞬时变化、边际、斜率为 0、偏微分/全微分）→ 第2章 历史（年表、极限、边际革命）→ 第3章 面包工厂（收入、成本、利润，MR = MC，停业点） | 烤得越多利润越高吗？→ 果蝇胜 (F) |
| 优化入门 ②（入门） | `first_step_2.html` | 第4章 工厂（多雇一人，拉格朗日与 λ = 边际成本，欧拉定理，微分方程）→ 第5章 人工智能（梯度下降与小游戏"把球放进碗里"，链式法则与反向传播，特征工程的非线性 vs 交互，正则项）→ 尾声（时间与成本见制造业篇） | 只加平方项就够了吗？→ 果蝇胜 (F) |
| 第1篇 数学篇 | `1_math_map.html` | ① 切面与一步 ② 梯度与法线（旗杆与影子） ③ 海森矩阵、特征值与步长极限 ④ 鞍点（薯片） ⑤ 雅可比与反向传播 ⑥ 沿围栏行走（拉格朗日乘数，影子价格） | 梯度为 0 就是谷底吗？→ 果蝇胜 (F) |
| 第2篇 实验室篇 | `2_experiment_lab.html` | ① 批量大小（三球赛跑） ② 学习率的极限 ③ 有 4,416 个权重的神经网络剖面 ④ Epoch 与过拟合 | 小批量还是全批量？→ 有条件 (C) |
| 第3篇 箭头场篇（入门） | `3_arrow_field.html` | 在真正的 x·y·z 三维空间中：① 偏导数（温度计） ② 梯度（指南针·等值面） ③ 散度（网格盒·颜料） ④ 旋度（风车） ⑤ 拉普拉斯算子（六个邻居） | 只看外形能知道风车是否在转吗？→ 果蝇胜 (F) |

七个页面均为白底单一 HTML 文件（外部请求仅一个字体）。3D 用 Canvas 2D 直接绘制，可拖动或用视角按钮与方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献导出包（`#export`）。

## 语言

本系列提供韩语原文与六种外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权

- matharium 信息图四张（曲面薯片的几何、向量微分算子、纳布拉（Del）算子——第3篇的基础，梯度·雅可比·海森矩阵）、matheorems 视频（图形曲面的雅可比与法线）、Machine Learning from Scratch 第39集·第43集（Facebook 短视频）——均为用户提供的资料。原始图片、视频与代码未放入本仓库，3D 与图形均为新绘制。
- 第39集·第43集说明文字中的数字，经运行视频中的代码确认可复现（第2篇定理的验证框）。页面中的实验是用相同思路新写的代码，因此数字略有不同。
- 论文：Dauphin 等（2014）、Li 等（2018）、Rumelhart·Hinton·Williams（1986）、Goodfellow·Bengio·Courville（2016）、Goyal 等（2017）、He 等（2016）、Ioffe·Szegedy（2015）、Polyak（1964）、Kingma·Ba（2015）、Song·Ermon（2019）、Gonzalez·Woods（2018）、Knott（1911）。入门篇：Leibniz（1684）、Bussotti（2003）、Lemaréchal（2012）、Hoerl·Kennard（1970）、Flux（1894）·HET website、微积分历史资料（Il Giardino di Archimede、Wikipedia）。
- 用户提供资料（信息图·视频）的原帖地址与发布日期尚未收到，故标注为"未确认"。
- 角色名称、设定与插图未经版权持有人安尚善许可，不得使用。

## 文件夹

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

重新生成：`python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主要数值（说明用模型，固定随机种子）

| 实验 | 数值 |
|---|---|
| 一个神经元碗底 (w, b)、误差 | (2.00, 1.01), 1.037 |
| 海森矩阵特征值 · 学习率极限 2/λmax | 1.99 · 5.99 · 0.334 |
| 看完 1,000 张卡后的误差：全批量 / 批量 10 | 8.020 / 1.068 |
| 100 步后的误差：全批量 / 批量 100 / 批量 10 | 1.037 / 1.039 / 1.068 |
| 鞍点对决停下处的误差：果蝇 / 算盘宝 | 0.000 / 1.000 |
| 神经网络（4·64·64·1，4,416 个权重）20 epoch 验证误差：η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 过拟合（训练 40 个）：验证误差最低轮数 · 1,500 轮后的训练 / 验证 | 5 · 0.0002 / 0.243 |

## 封面

三个页面均附有封面图（`img/`，WebP 1600·960）。原始 PNG 位于 `img/src/`，提示词见 `COVER_PROMPTS_optimization_3d_map.md`。

## 修改记录

- v2.8 (2026-11-22)：在碗 1–3 篇中加入"AI 判断角落——能直接相信这个答案吗？"（对决后、总结前，顶部目录加入"AI 判断"）。一个为说明设计的 AI 回答含三处错误论断 → 先自行判断 → 折叠框中给出博士的判定与依据数字。第1篇：学习率 0.5（极限 2 ÷ 5.99 ≈ 0.334，倍率约 −2.0）·斜率 0 = 谷底？·负特征值。第2篇：只看训练误差选最终模型（早停）·大批量必定更好？·"通常是 0.1"。第3篇：(y, x, 0) 风车·沙盒散度 1？（实际为 3）·圆柱角度斜率不变？（需除以距离）。
- v2.7 (2026-11-22)：在碗 1–3 篇中应用研究室扩展第 2 次——因公式较多，采用"先用语言、再用数字一次、公式折叠"。① 第1篇 ②~⑥ 与第3篇 ①~⑥ 的公式句子改用语言重写，原公式放入「用公式看（不懂也没关系）」折叠框（第1篇②切线·外积、③海森矩阵对称·牛顿、④双曲抛物面、⑤雅可比、⑥拉格朗日条件·影子价格、对决地形；第3篇⑥三种坐标系梯度等）。② 12 个橙色「不擅长数学的助手替你提问」框（第1篇 ①~⑥、第3篇 ①·③·④·⑤·⑥）——助手提问 → 先用语言 → 学校数学单元 → 用数字试算一次（编号步骤）→ 公式碎片表（折叠）→ 助手总结。数字全部重新计算确认（如步长 0.25·0.75·1.1 的倍率 0.5·−0.5·−1.2，圆上 x + y 最大 1.414·λ 0.707，沙盒 0.024 ÷ 0.008 = 3）。③ 30 秒复习（第1篇斜率·偏导，第3篇 ∇·∂），第2篇 3 行框加上"不懂公式也没关系"。④ 实验标签改为韩文说明（"∂f/∂u" → "u 方向斜率"，"λ₁" → "弯曲 1 (λ₁)"，"6 × (平均 − 中心) ÷ h² ≈ ∇²f" → "邻居平均算出的值"），∇ 表与第3篇标签改为先写名称。⑤ 行距 1.8。测验题数与知识索引节点数不变。
- v2.6 (2026-11-22)：反映人物复核的补充任务 1–5——② 总结表改为"先用语言"、公式移到后面；小游戏规则、尾声 Σ、欧拉–拉格朗日前加一句语言说明；5.4 凸性·4.2 等量线/等成本线的解释；「为什么用这个方法」框在手机（760px 以下）上默认折叠；两处业务框（① 3.3 淡季开工线，② 4.2 产量已定的报价）。⓪ 像素风封面 fs_cover_00 已应用（对话气泡"每次往哪边修改？"为 HTML 文字）。
- v2.5 (2026-11-22)：第一步 ⓪(v1.2)·①(v1.6)·②(v1.4) 套用实验室扩展（ai-lab-extend）——标题后加「第一次来的朋友——用三行看这一页」（是什么·为什么·用在哪里 + 缩写与符号解释），含公式的 20 个步骤加「为什么用这种方法」和「替不擅长数学的助手问一问」（中学数学单元、式子分解表、验算过的数字示例），20 处步骤对话（包括博士追问算盘宝草率的结论）。文案汇集于 `build/extend_data.py` → `build/extend.json`，由 `build.js` 嵌入。全系列将区块单位词与阶梯表达改为阶段·位置·项目（包括知识索引模块 kgx.js 文案），「从下往上穿过」→「从下方爬升并越过」。② 底部链接名改为「或许……你喜欢微分吗？」。
- v2.4 (2026-11-19)：第一步 ⓪(v1.1)·① 吸收角色评审——⓪ 参数规模改为「数千亿个以上」，0.2 计算行改为口语（「把 w 调高/调低」），∂ 式折叠为「以公式查看」，学习率·交叉熵·分布偏移·误报的解释，0.3 成绩单加入误报行和「用验证挑出的分数是乐观的」一句，人物标签，与排版无关的图标题。①(v1.5) 开头加 ⓪ 一句话摘要。LECTURE_GUIDE 改为入门 3 课时（⓪ 课时表·测验答案表），新增 ⓪ 封面说明 fs_cover_00。
- v2.3 (2026-11-18)：第一步 ① 的 0 章导论（0.1~0.4）拆出，新增导论篇 **⓪ 人工智能模型中的优化**（`first_step_0.html`、`build/p6.src.html`、知识索引 kg_6·refs_6·meta_6）。①(v1.4) 标题改为「或许……你喜欢微分吗？」，从序言开始，②标题整理为「从工厂到人工智能」。系列名称为「优化第一步」。目录新增 ⓪ 卡片（训练误差地图与学习路径预览，散步）。
- v2.1 (2026-11-18)：第一步 ② 5.1 新增小游戏「用一个步长把球放进碗底」——θ ← θ − η∇L 一行公式的四个版本：1 圆碗（L = w₁² + w₂²，10 步，距离乘以 (1 − 2η)——η = 0.5 一步到位，η > 1 会弹出），2 扁碗（0.5w₁² + 4w₂²，25 步，陡峭方向决定 η < 0.25，平缓方向决定步数，最少 14 步），3 雾（同一碗，隐藏碗与洞，脚下显示 −∇L 箭头与损失，途中可改 η），4 动量球（0.5w₁² + 12.5w₂²，20 步，β = 0 不可行，η = 0.06·β = 0.7 时 11 步）。三星评级（最多 12 颗，保存在浏览器），每次判定都有夏天·莫雅·博士解说，每步记录算式。测验 1 题（陡峭方向决定步长上限），code/check_game51.js 验算，LECTURE_GUIDE 更新答案表。
- v2.0 (2026-11-18)：第 3 篇(v1.2) 新增 ⑥「自弯曲的坐标——柱坐标与球坐标中的 ∇」，系列最高难度「地狱关」，夏天 E21 瀑布泪（img/diff_haru_5.webp）。3D 实验——切换直角、柱、球坐标，∇V 箭头不变（夹角 0°），只有单位向量与分量改变，漏掉倍率的箭头（橙色虚线）会因角度偏离。弧长 r·Δθ 实验，倍率 (1, r, 1)·(1, r, r sin θ)，记号注意（θ：柱坐标为方位角，球坐标为极角，各书 θ·φ 不同），r = 0·sin θ = 0 假设，连接特征缩放·自然梯度，测验 2 题，来源 [6] @matheorems（仅参考结构，重新绘制）。目录：第 3 篇卡片加地狱徽章，难度说明加一句地狱。code/check_numbers3.js 新增 ⑥ 验算。
- v1.9 (2026-11-16)：第 1 篇(v1.5) 新增 ⑥「沿着围栏走——拉格朗日乘子」——3D 曲面上的圆形约束曲线（红色）与最优点，俯视等高线中 ∇f·∇g 夹角实验（弯曲的土地 / 示例 f = x + y），两个候选点（最大·最小）与 ∇g ≠ 0 假设，n + 1 个方程，λ = 影子价格（放宽围栏时 df*/dc = λ），记号注意（区别于 ③ 的特征值 λ），测验 2 题，来源 [19] matharium「Lagrange Multipliers」（仅参考结构，重新绘制）。第一步 ② 4.2·5.4 与第 1 篇 ⑥ 衔接。code/check_numbers.js 新增 ⑥ 验算。
- v1.8.2 (2026-11-16)：第一步 ①·② 卡片预览更换为与第 1~3 篇相同的 3D 地图——① 山丘曲面的切线与斜率为 0 的山顶，② 生产量曲面 Q = 2√(LK) 上 4 台机器的截面与 L = 16 人。
- v1.8.1 (2026-11-16)：难度徽章重新分配——碗第 1 篇上坡、第 2 篇登山、第 3 篇攀岩（篇号越大越难）。删除第 3 篇卡片上的「入门」标注。
- v1.8 (2026-11-16)：第一步名称改为「优化第一步——从微分开始」。第一步 ① v1.3——新增 0 章导论：0.1 神经网络大图与单个神经元（0.2·0.5·0.43 → 0.608，信息图仅参考顺序，重新绘制），0.2 电池电芯不良神经元的反复学习仪表盘（3D 误差地图上的路径，训练与验证误差，每步的梯度与修改量），0.3 多方面成绩单（验证最低 16 步 vs 300 步——训练误差低但漏掉 1 个不良品），0.4 枢轴 = 回头重新调整（工厂 B：照旧·从头·接着修改），测验 3 题，来源 [10]·[11]。梯度复习改为「热身运动」。目录：第一步两张卡片加预览图，五张卡片都加夏天表情难度徽章（img/diff_haru_1~4.webp，fruitfly-lab-expressions E01·E09·E20·E24）。
- v1.7 (2026-11-16)：反映梯度·雅可比·海森矩阵——第 1 篇(v1.4) 总结加入三者对比表与「连接三者的线」（转置·海森 = 梯度的雅可比，正定判定，记号），③ 海森矩阵对称（克莱罗·施瓦茨）、海森与西尔维斯特·牛顿法及「牛顿一步」按钮（鞍点也会停下）、测验 1 题，⑤ JVP·VJP，② ∇ 框加 ∇² 记号注意，来源 [14]~[18]。第 3 篇(v1.1) 拉普拉斯算子位置记号注意，第一步 ②(v1.2) 5.3 → 海森桥接。知识索引新增 6 条主张，修正损坏来源的作者名（Wikipedia）。
- v1.6.3 (2026-11-16)：ahnboat.xyz 卡片改为通过目录（index.html）打开。第一步 ① v1.2——3.1 之后加「卖得很多，为什么剩下的钱反而变少？」场景（夏天·莫雅·Haru → 算盘宝「要选出赚得最多的那几批！」），3.1 加「成本增长快于收入则利润减少」的说明，把对决改为「亏损的日子还开门吗？」（停业点），与算盘宝的领悟衔接。
- v1.6.2 (2026-11-16)：优化第一步 ①·② 角色评审修正（两页 v1.1）——尾声中的「欧拉方程」更正为变分法的欧拉–拉格朗日方程·最优控制的最大值原理，并加入「欧拉三次」区分说明，5.1 学习率 0.95·0.5 判定文字修正，5.4 明确 λ 与围栏半径 c 的对应，4.4 梯度下降 = 无惯性的滑动，5.1 修正原因为「没有一次求出梯度为 0 的公式」，5.3 非线性句子润色，① 统一 1684 年为「首次出版」，1.2 明确割线间距 h = 1，滑块与对决表的单位标注（千元·万元·元），面包工厂对决「双方亏损」判定的解说。
- v1.3 (2026-11-14)：反映封面三张图（目录·第 1 篇·第 2 篇）。
- v1.2 (2026-11-14)：实验室技能 v1.14 套用——8-2 颜色令牌（白底·-soft 填充·角色色），按钮规则，画布网格与印章颜色，知识索引模块 v1.14 版，封面说明改为 v1.14 季节语句。
- v1.1 (2026-11-14)：反映角色评审——白底，测验答案位置分散，3D 视角按钮与方向键，鞍点滑块，鞍点对决的侧身闪避推广为负特征向量方向，生成式 AI 框补充来源，第 2 篇数字摘要标注步数，初学者阅读顺序说明与一句话直觉，单元尺寸适配方式注释，移动端卡片网格，实务框（动量·Adam·学习率计划），讲师用指南，替代封面徽章隐藏。

## 第 3 篇主要数值（说明用模型）

| 实验 | 数值 |
|---|---|
| 源 (x, y, z)：盒子计数（流出 − 流入）÷ 体积 · 公式 ∇·F | 3.00 · 3 |
| 加速流 (x, 0, 0)：箭头平行也会发散 | 1.00 |
| 漩涡 (−y, x, 0)：z 轴风车速度 · 旋度 | 1.00 · (0, 0, 2) |
| 从源头 0.5 秒后的颜料盒体积 | 4.48 倍 = e^(3 × 0.5) |
| 拉普拉斯算子：碗 · 圆顶 · 鞍面 x² + y² − 2z² | 6 · −6 · 0 |
| 对决猜对次数：果蝇（计算旋度）· 算盘宝（看外形） | 4/4 · 2/4 |

## 优化第一步主要数值（说明用示例值）

| 实验 | 数值 |
|---|---|
| ① 面包工厂（价格 2 万元）：最优产量 · 利润 | 10 批 · 4 万元（15 批则 −6 万元） |
| ① 停业点（AVC 最低）· 盈亏平衡点（ATC 最低） | 8.75 · 15.85（千元） |
| ① 对决三天利润合计：果蝇（MR = MC + 停业）· 算盘宝（MR = MC，总是开门） | −36.8 · −49.3（第 3 天 −60.0 vs −72.6） |
| ② 工厂（4 台机器）：人数 · 产量 · 利润 | 16 人 · 16 吨 · 40 万元 |
| ② 16 吨的最小成本 · λ = 边际成本 | 113.14 · 7.07（与多 1 吨的成本一致） |
| ② 对决验证误差：一次项 · 算盘宝（x₂²）· 果蝇（x₁·x₂） | 2.228 · 1.209 · 0.094 |

计划文档：`plan/最优化第一步_构成方案_v3.md`，封面说明：`plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ja"></a>

# 座標軸の上の器 ― 3Dマップで見るモデルの最適化

重みを座標軸に、誤差を高さにした3D地図の上でモデル最適化を見る研究室の解説です。微分が初めての方のための入門3編「最適化はじめの一歩」(⓪ 人工知能モデルでの最適化 → ① もしかして…微分がお好きですか? → ② 工場から人工知能まで)もあります。研究室スキル ai-lab-explainer v1.14(「昼の研究室」、白background)に従います。博士・助手のハル、ショウジョウバエ研究員、アバボットと、インターンのシア・モアが進行します。

- サイト: https://adminmrobo.github.io/optimization_3d_map/index.ja.html
- 執筆 安相善((株)M-Robo 代表)・[著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 一番上の「微分が初めてなら → 最適化はじめの一歩」の帯と難易度の顔表(ハルの表情4段階: 散歩・坂道・登山・岩壁)、その下に器の1〜3編。カード6枚すべてに予告の絵と難易度バッジ | — |
| 最適化はじめの一歩 ⓪(導入) | `first_step_0.html` | 人工知能モデルでの最適化 — 0.1 ニューロン一つの計算、0.2 反復学習ダッシュボード、0.3 訓練・検証の成績表、0.4 工場Bで立て直し(ピボッティング) → 「どちらに直すかは誰が教えてくれる?」で①編へつながる | — |
| 最適化はじめの一歩 ①(入門) | `first_step_1.html` | もしかして…微分がお好きですか? — プロローグ → 準備運動(傾きの復習) → 1章 なぜ使うか(瞬間の変化・限界・傾き0・偏微分/全微分) → 2章 歴史(年表・極限・限界革命) → 3章 パン工場(収入・費用・利益、MR = MC、操業停止点) | たくさん焼くほど利益は増える? → ショウジョウバエ勝ち (F) |
| 最適化はじめの一歩 ②(入門) | `first_step_2.html` | 4章 工場(人を一人増やす、ラグランジアンとλ = 限界費用、オイラーの定理、微分方程式) → 5章 人工知能(勾配降下とミニゲーム「器にボールを入れる」、連鎖律・誤差逆伝播、特徴量設計の非線形性 vs 相互作用、正則化項) → エピローグ(時間・費用は製造業編) | 二乗項を入れれば全部うまくいく? → ショウジョウバエ勝ち (F) |
| 第1編 数学編 | `1_math_map.html` | ① 断面と一歩 ② 勾配と法線(旗竿と影) ③ ヘッセ行列・固有値・歩幅の限界 ④ 鞍点(ポテトチップス) ⑤ ヤコビアンと誤差逆伝播 ⑥ 囲いに沿って歩く(ラグランジュの未定乗数、影の価格) | 傾き0なら底? → ショウジョウバエ勝ち (F) |
| 第2編 実験室編 | `2_experiment_lab.html` | ① バッチサイズ(ボール三つの競走) ② 学習率の限界 ③ 重み4,416個のネットワークの断面 ④ エポックと過学習 | 小さいバッチか、全部のバッチか → 条件付き (C) |
| 第3編 矢印の畑編(入門) | `3_arrow_field.html` | 本物のx・y・z三軸空間で ① 偏微分(温度計) ② 勾配(羅針盤・等位面) ③ 発散(網の箱・インク) ④ 回転(風車) ⑤ ラプラシアン(隣の六軒) | 見た目で風車が回るか分かる? → ショウジョウバエ勝ち (F) |

七つのページはすべて白背景の単一HTMLファイルです(外部リクエストはフォント一つ)。3Dは Canvas 2D で直接描いており、ドラッグや視点ボタン・矢印キーで回せます。ページ末尾に知識索引(`#kg`)とオントロジー・書誌パッケージ(`#export`)があります。

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方: 画面上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 元になった資料と著作権

- matharium のインフォグラフィック4枚(曲面ポテトチップスの幾何、ベクトル微分演算子、ナブラ(Del)演算子 — 第3編の下地、勾配・ヤコビアン・ヘッセ行列)、matheorems の動画(グラフ曲面のヤコビアンと法線)、Machine Learning from Scratch 第39話・第43話(Facebookリール) — ユーザーが提供した資料です。原本の図・動画・コードはこのリポジトリに入れておらず、3Dとグラフはすべて新しく描きました。
- 第39話・第43話の説明文の数値は、動画内のコードを移して実行し、そのまま再現されることを確認しました(第2編の定理の検証ボックス)。ページの実験は同じ発想で新しく書いたコードなので、数値は少し違います。
- 論文: Dauphin ほか(2014)、Li ほか(2018)、Rumelhart・Hinton・Williams(1986)、Goodfellow・Bengio・Courville(2016)、Goyal ほか(2017)、He ほか(2016)、Ioffe・Szegedy(2015)、Polyak(1964)、Kingma・Ba(2015)、Song・Ermon(2019)、Gonzalez・Woods(2018)、Knott(1911)。はじめの一歩編: Leibniz(1684)、Bussotti(2003)、Lemaréchal(2012)、Hoerl・Kennard(1970)、Flux(1894)・HET website、微積分の歴史資料(Il Giardino di Archimede、Wikipedia)。
- ユーザー提供資料(インフォグラフィック・動画)の元の投稿アドレス・投稿日は、まだ受け取れていないため「未確認」と記しました。
- キャラクター名・設定・絵は著作権者の安相善の許可なく使用できません。

## フォルダ

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

作り直し: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主な数値 (説明用モデル、シード固定)

| 実験 | 値 |
|---|---|
| ニューロン一つの器の底 (w, b)、誤差 | (2.00, 1.01), 1.037 |
| ヘッセ行列の固有値 · 学習率の限界 2/λmax | 1.99 · 5.99 · 0.334 |
| カード1,000枚を見た後の誤差: 全バッチ / バッチ10 | 8.020 / 1.068 |
| 100歩後の誤差: 全バッチ / バッチ100 / バッチ10 | 1.037 / 1.039 / 1.068 |
| 鞍点対決で止まった場所の誤差: ショウジョウバエ / アバボット | 0.000 / 1.000 |
| ニューラルネット(4·64·64·1、重み4,416個)20エポック後の検証誤差: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 過学習（訓練40個）：検証の最低エポック · 1,500エポック後の訓練 / 検証 | 5 · 0.0002 / 0.243 |

## 表紙

三つのページすべてに表紙の絵が入っています(`img/`、WebP 1600·960)。原本PNGは `img/src/` にあり、指示文は `COVER_PROMPTS_optimization_3d_map.md` です。

## 修正の内訳

- v2.8 (2026-11-22): 器の1〜3編に「AI判断コーナー — この答えをそのまま信じてよい?」を追加(対決の後、整理の前、上の目次に「AI判断」)。説明用に作ったAIの回答一つに誤った主張が3つ → まず自分で判断 → 折りたたみボックスで博士の判定と根拠の数字。1編: 学習率0.5(限界2 ÷ 5.99 ≈ 0.334、倍率約−2.0)・傾き0 = 底?・負の固有値。2編: 訓練誤差だけで最後のモデルを選ぶ(早期終了)・大きいバッチは常に良い?・「普通は0.1」。3編: (y, x, 0) の風車・サンプルの発散1?(実際は3)・円筒の角度の傾きはそのまま?(距離で割る)。
- v2.7 (2026-11-22): 器の1〜3編に研究室の拡張2次適用 — 数式が多いという意見を受け「言葉でまず、数字で一度、式は折りたたみ」。① 1編 ②〜⑥・3編 ①〜⑥の数式文を言葉で書き直し、元の式は「式で見ると(分からなくても大丈夫です)」折りたたみボックスへ(1編 ② 接線・外積、③ ヘッセ行列の対称・ニュートン、④ 双曲放物面、⑤ ヤコビアン、⑥ ラグランジュ条件・影の価格、対決の地形 / 3編 ⑥ 三つの座標系の勾配 など)。② オレンジの「数学の式が苦手な助手が代わりに聞きます」ボックス12個(1編 ①〜⑥、3編 ①・③・④・⑤・⑥) — 助手の質問 → 言葉でまず → 学校の数学の単元 → 数字で一度やってみる(番号つきの段階) → 式の部品の表(折りたたみ) → 助手のまとめ。数字はすべて計算し直して確認(例: 歩幅0.25・0.75・1.1の倍率0.5・−0.5・−1.2、円の上の x + y の最大1.414・λ 0.707、サンプルのボックス 0.024 ÷ 0.008 = 3)。③ 30秒の復習(1編 傾き・偏微分、3編 ∇・∂)、2編の3行ボックスに「式が分からなくても大丈夫です」。④ 実験の表示名を日本語に(「∂f/∂u」→「u方向の傾き」、「λ₁」→「曲がり1 (λ₁)」、「6 × (平均 − 中心) ÷ h² ≈ ∇²f」→「隣の平均で測った値」)、∇の表と3編のタグを名前が先に。⑤ 行間1.8。クイズ数・知識索引のノード数はそのまま。
- v2.6 (2026-11-22): ペルソナ再検査の補完課題1〜5を反映 — ② 整理の表を「言葉で言うと」を先に・式は後ろへ、ミニゲームのルール・エピローグのΣ・オイラー–ラグランジュの前に一言、5.4 凸性・4.2 等量線/等費用線の解説、「なぜこの方法を使うか」ボックスは携帯(760px以下)では折りたたみで開始、業務ボックス2か所(① 3.3 閑散期のライン稼働、② 4.2 納品量が決まった見積もり)。⓪ ピクセル風の表紙 fs_cover_00 を反映(吹き出し「毎回どちらに直すの?」はHTMLの文字)。
- v2.5 (2026-11-22): 最初の一歩 ⓪(v1.2)・①(v1.6)・②(v1.4)に研究室拡張(ai-lab-extend)を適用 — 冒頭の「初めての方へ — このページを3行で」（何・なぜ・業務 + 略語・記号の解説）、数式のある段階20か所に「なぜこの方法を使うのか」と「数式が苦手な助手が代わりに聞きます」（学校数学の単元、式の部品表、検算した数字の例）、段階の対話20か所（アバボットの早まった結論を確かめる博士の質問を含む）。文言は `build/extend_data.py` → `build/extend.json` にまとめ、`build.js` が差し込みます。シリーズ全体で区画の単位語や梯子の表現を段階・位置・項目に変更（知識索引モジュール kgx.js の文言を含む）、「下から突き抜けて上る」→「下から上がって上へ越える」。② 下のリンク名を「もしかして… 微分好きですか？」に。
- v2.4 (2026-11-19): 第1歩 ⓪(v1.1)·①ペルソナ評価を反映 — ⓪ パラメータ規模を「数千億個以上」に修正、0.2の計算行を言葉（「wを上げる/下げる」）に変え、∂式は「数式で見る」で畳む、学習率・交差エントロピー・分布のずれ・誤報の解説、0.3の成績表に誤報の行と「検証で選んだ点数は楽観的」の一行、登場人物の帯、配置と無関係な図のタイトル。①(v1.5)の冒頭に ⓪ の一行要約。LECTURE_GUIDE を入門3時限（⓪ 時限表・クイズ正答表）に、⓪ 表紙の指示文 fs_cover_00 を追加。
- v2.3 (2026-11-18): 第1歩 ①の0章・序論（0.1〜0.4）を切り出し、導入編 **⓪ 人工知能モデルにおける最適化**（`first_step_0.html`、`build/p6.src.html`、知識索引 kg_6・refs_6・meta_6）を新設。①(v1.4)はタイトルを「もしかして… 微分はお好きですか？」に変え、プロローグから開始、②はタイトルを「工場から人工知能まで」に整理。シリーズ名は「最適化の第1歩」。目次に ⓪ カード（訓練誤差の地図と学習経路の予告、散歩）を追加。
- v2.1 (2026-11-18): 第1歩 ② 5.1にミニゲーム「歩幅ひとつでボールを器の底に入れろ」を新設 — θ ← θ − η∇L 一行で行う4判構成：1 丸い器（L = w₁² + w₂²、10歩、距離 (1 − 2η)倍 — η = 0.5 なら一度で、η > 1 なら跳ね出す）、2 細長い器（0.5w₁² + 4w₂²、25歩、急な軸が η < 0.25 を決め、緩やかな軸が歩数を決める、最高14歩）、3 霧（同じ器、器と穴を隠す、足元の −∇L 矢印と損失のみ、歩きの途中で η を変更可）、4 モメンタムのボール（0.5w₁² + 12.5w₂²、20歩、β = 0 では不可、η = 0.06・β = 0.7 で11歩）。星3段階（最大12個、ブラウザに保存）、判定ごとにハル・モア・博士の解説、歩ごとに式を記録。クイズ1問（急な軸が歩幅の限界を決める）、code/check_game51.js で検算、LECTURE_GUIDE の正答表を更新。
- v2.0 (2026-11-18): 3編(v1.2) ⑥「自ら曲がる座標 — 円柱・球面での ∇」を新設、シリーズ最高難度「ヘルゲート」（ハル E21 滝の涙、img/diff_haru_5.webp）。3Dの実験 — 直交・円柱・球面を切り替えても ∇V の矢印はそのまま（差 0°）、単位ベクトルと成分だけが変わり、倍率を忘れた矢印（橙の点線）が狂う角度。弧長 r·Δθ の実験、倍率 (1, r, 1)・(1, r, r sin θ)、表記の注意（θ：円柱は方位角、球面は極角、本ごとに θ・φ が変わる）、r = 0・sin θ = 0 の仮定、特性スケーリング・自然勾配への接続、クイズ2問、出典 [6] @matheorems（構成のみ参考、新たに描画）。目次：3編カードにヘルゲートのバッジ、難度説明にヘルゲートの一行。code/check_numbers3.js に ⑥ の検算を追加。
- v1.9 (2026-11-16): 1編(v1.5) ⑥「囲いに沿って歩く — ラグランジュの乗数」を新設 — 3Dの曲面上に円形の制約曲線（赤）と最適点、上から見た等高線での ∇f・∇g の角度実験（曲がった地面 / 例題 f = x + y）、候補2つ（最大・最小）と ∇g ≠ 0 の仮定、n + 1 個の式、λ = 影の価格（囲いを広げると df*/dc = λ）の実験、表記の注意（③の固有値 λ と区別）、クイズ2問、出典 [19] matharium「Lagrange Multipliers」（構成のみ参考、新たに描画）。第1歩 ② 4.2・5.4 から1編 ⑥ への橋渡し。code/check_numbers.js に ⑥ の検算を追加。
- v1.8.2 (2026-11-16): 第1歩 ①・② のカードのプレビューを1〜3編と同じ3Dの地図に差し替え — ① 丘の曲面の接線と傾きゼロの頂上、② 生産量の曲面 Q = 2√(LK) 上の機械4台の断面と L = 16人。
- v1.8.1 (2026-11-16): 難度バッジの再配分 — 器の1編は坂道、2編は登山、3編は岩壁（編の番号が大きいほど難しく）。3編カードの「入門」表記を削除。
- v1.8 (2026-11-16): 第1歩の名前を「最適化の第1歩 — 微分から始めよう」に変更。第1歩 ① v1.3 — 0章・序論を新設: 0.1 ニューラルネットワークの大きな絵と神経細胞1つ（0.2・0.5・0.43 → 0.608、インフォグラフィックは順序のみ参考にし新たに描画）、0.2 バッテリーセルの不良ニューロンの反復学習ダッシュボード（3D誤差地図上の経路、訓練・検証誤差、歩ごとの傾きと直した量）、0.3 複数の側面の成績表（検証の最低は16歩 vs 300歩 — 訓練誤差は低いが不良1個を見逃す）、0.4 ピボッティング = 戻って整え直す（工場B: そのまま・最初から・続きから直す）、クイズ3問、出典 [10]・[11]。勾配の復習は「準備運動」に。目次：第1歩カード2枚にプレビュー図、5枚すべてにハルの表情による難度バッジ（img/diff_haru_1〜4.webp、fruitfly-lab-expressions E01・E09・E20・E24）。
- v1.7 (2026-11-16): 勾配・ヤコビアン・ヘシアンを反映 — 1編(v1.4)のまとめに3つの比較表と「3つをつなぐ線」（転置・ヘシアン = 勾配のヤコビアン・定符号の判定・表記）、③ ヘシアンの対称性（クレロー・シュワルツ）・ヘッセと シルヴェスター・ニュートン法と「ニュートンの一歩」ボタン（鞍点でも止まる）・クイズ1問、⑤ JVP・VJP、② ∇ の箱に ∇² の表記の注意、出典 [14]〜[18]。3編(v1.1) のラプラシアンの位置の表記の注意、第1歩 ②(v1.2) 5.3 → ヘシアンへの橋渡し。知識索引に主張を6つ追加、壊れていた出典の著者名（Wikipedia）を修正。
- v1.6.3 (2026-11-16): ahnboat.xyz のカードが目次（index.html）で開くように変更。第1歩 ① v1.2 — 3.1 の後に「たくさん売ったのに、なぜ残るお金が減るの？」の場面（シア・モア・ハル → アバボット「何判が一番儲かるか選ぶんですよ！」）、3.1 に「収入より費用が速く増えると利益は減る」の説明、対決を「損の出る日にも店を開けるか？」（操業停止点）に変えて、アバボットの気づきとつながるように。
- v1.6.2 (2026-11-16): 最適化の第1歩 ①・② のペルソナ監査を反映（両ページ v1.1）— エピローグの「オイラー方程式」を変分法のオイラー–ラグランジュ方程式・最適制御の最大原理に修正し「オイラーが3回」の区別を案内、5.1 学習率 0.95・0.5 の判定文を修正、5.4 λ と囲いの半径 c の対応を明記、4.4 勾配降下 = 慣性のない滑り、5.1 「傾き0を一度に解く公式がない」に理由を修正、5.3 非線形性の文の推敲、① 1684年を「初めて出版」に統一、1.2 割線の間隔 h = 1 を明記、スライダーと対決表の単位表記（千円・万円・円）、パン工場対決の「両方損」の判定の解説。
- v1.3 (2026-11-14): 表紙の絵3枚を反映（目次・1編・2編）。
- v1.2 (2026-11-14): 研究室スキル v1.14 を適用 — 8-2 色トークン（白背景・-soft の塗り・キャラクターの色）、ボタン規則、キャンバスの格子・スタンプの色、知識索引モジュール v1.14 版、表紙の指示文を v1.14 シーズンの一節に。
- v1.1 (2026-11-14): ペルソナ監査を反映 — 白背景、クイズの正答位置の分散、3D視点ボタン・矢印キー、ヤコビアンの点スライダー、鞍点対決の身を引く動きを負の固有ベクトル方向へ一般化、生成AI箱の出典補強、2編の数値要約に歩数の表記、入門者の順序案内・一行の直観、断面の大きさ合わせ方式の注釈、モバイルのカード格子、実務箱（モメンタム・Adam・学習率スケジュール）、講師用ガイド、代替表紙のバッジ非表示。

## 3編 主要数値（説明用モデル）

| 実験 | 値 |
|---|---|
| 湧き出し (x, y, z): 箱の収支 (出る − 入る) ÷ 体積 · 式 ∇·F | 3.00 · 3 |
| 加速する流れ (x, 0, 0): 矢印が平行でも発散 | 1.00 |
| 渦 (−y, x, 0): z軸の風車の速さ · 回転 | 1.00 · (0, 0, 2) |
| インクの箱の体積、湧き出しから0.5秒後 | 4.48倍 = e^(3 × 0.5) |
| ラプラシアン: お椀 · ドーム · 鞍 x² + y² − 2z² | 6 · −6 · 0 |
| 対決の正解数: 初期ショウジョウバエ（回転を計算） · アバボット（見た目） | 4/4 · 2/4 |

## 最適化の第1歩 主要数値（説明用の例示値）

| 実験 | 値 |
|---|---|
| ① パン工場（価格2万円）: 最適生産量 · 利益 | 10判 · 4万円（15判なら −6万円） |
| ① 操業停止点（AVC最低） · 損益分岐点（ATC最低） | 8.75 · 15.85（千円） |
| ① 対決3日の利益合計: ショウジョウバエ（MR = MC + 停止） · アバボット（MR = MC、常に開店） | −36.8 · −49.3（3日目 −60.0 vs −72.6） |
| ② 工場（機械4台）: 人数 · 生産 · 利益 | 16人 · 16トン · 40万円 |
| ② 16トンの最小費用 · λ = 限界費用 | 113.14 · 7.07（1トン増の費用と一致） |
| ② 対決の検証誤差: 一次の項 · アバボット（x₂²） · ショウジョウバエ（x₁·x₂） | 2.228 · 1.209 · 0.094 |

企画文書: `plan/最適化第一歩_構成案_v3.md`、表紙の指示文: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="uz"></a>

# Koordinata oʻqlaridagi idish — 3D xarita orqali model optimallashtirish

Og‘irliklarni koordinata o‘qlari, xatoni balandlik qilib olingan 3D xarita ustida model optimallashtirishni ko‘rsatadigan laboratoriya sharhi. Hosilani endi boshlaganlar uchun mo‘ljallangan uch qismli **«Optimallashtirish birinchi qadam»** (⓪ Sun’iy intellekt modelida optimallashtirish → ① Hosila yoqadimi? → ② Fabrikadan sun’iy intellektgacha) ham bor. Laboratoriya ko‘nikmasi ai-lab-explainer v1.14 («Kunduzgi laboratoriya», oq fon)ga amal qiladi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot, shuningdek stajyorlar Sia va Moa olib boradi.

- Sayt: https://adminmrobo.github.io/optimization_3d_map/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Tepadagi "Hosila birinchi marta bo‘lsa → Optimallashtirish birinchi qadam" tasmasi va Haruning yuz ifodasi bilan qiyinlik jadvali (sayr, ko‘tarilish, tog‘ tirmashish, qoya), undan keyin idish 1–3 qismlari. Oltita kartaning hammasida oldindan ko‘rish rasmi va qiyinlik belgisi bor | — |
| Optimallashtirish birinchi qadam ⓪ (kirish) | `first_step_0.html` | Sun’iy intellekt modelida optimallashtirish — 0.1 bitta neyronni hisoblash, 0.2 takroriy o‘rganish boshqaruv paneli, 0.3 mashq/tekshiruv baho varaqasi, 0.4 fabrika B da qayta yo‘nalish (pivot) → «Qaysi tomonga tuzatishni kim aytadi?» savoli bilan ① qismga bog‘lanadi | — |
| Optimallashtirish birinchi qadam ① (kirish) | `first_step_1.html` | Hosila yoqadimi? — prolog → isitish mashqi (qiyalikni takrorlash) → 1-bob nega kerak (lahzali o‘zgarish, chegara, qiyalik 0, xususiy/to‘liq hosila) → 2-bob tarix (xronologiya, limit, chegaraviy inqilob) → 3-bob non fabrikasi (daromad, xarajat, foyda, MR = MC, ishlab chiqarishni to‘xtatish nuqtasi) | Ko‘proq pishirsak foyda ko‘payadimi? → Pashsha g‘olib (F) |
| Optimallashtirish birinchi qadam ② (kirish) | `first_step_2.html` | 4-bob fabrika (yana bir odam, Lagranjian va λ = chegaraviy xarajat, Eyler teoremasi, differensial tenglamalar) → 5-bob sun’iy intellekt (pastga tushish va «idishga to‘p solish» mini o‘yini, zanjir qoidasi va teskari tarqalish, xususiyat muhandisligi: nochiziqlilik va o‘zaro ta’sir, muntazamlashtirish) → epilog (vaqt va xarajat — ishlab chiqarish qismida) | Faqat kvadrat had qo‘shsak hammasi hal bo‘ladimi? → Pashsha g‘olib (F) |
| 1-qism matematika | `1_math_map.html` | ① Kesim va bir qadam ② Gradiyent va normal (bayroq va soya) ③ Gessian, xos qiymatlar va qadam chegarasi ④ Egar nuqtasi (kartoshka chipsi) ⑤ Yakobian va teskari tarqalish ⑥ To‘siq bo‘ylab yurish (Lagranj ko‘paytuvchisi, soya narxi) | Gradiyent 0 bo‘lsa tubmi? → Pashsha g‘olib (F) |
| 2-qism tajriba laboratoriyasi | `2_experiment_lab.html` | ① Paket oʻlchami (uchta toʻp poygasi) ② Oʻrganish tezligi chegarasi ③ 4416 vaznli neyron tarmoq kesimi ④ Davr va haddan tashqari moslashish | Kichik paketmi, to‘liq paketmi → shartli (C) |
| 3-qism o‘q maydoni (kirish) | `3_arrow_field.html` | Haqiqiy x·y·z uch o‘qli fazoda ① xususiy hosila (termometr) ② gradiyent (kompas, sath yuzasi) ③ divergensiya (to‘r qutisi, bo‘yoq) ④ rotor (parrak) ⑤ Laplasian (oltita qo‘shni uy) | Tashqi ko‘rinishdan parrak aylanayotganini bilsa bo‘ladimi? → Pashsha g‘olib (F) |

Yetti sahifaning hammasi oq fonli yagona HTML fayl (tashqi so‘rov — bitta shrift). 3D Canvas 2D bilan chizilgan, sudrab yoki ko‘rinish tugmalari va o‘q tugmalari bilan aylantiriladi. Sahifa oxirida bilim indeksi (`#kg`) va ontologiya-bibliografiya to‘plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili bilan kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tarjima fayli `nom.til_kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Asos materiallar va mualliflik huquqi

- matharium infografika 4 varaq (egri chipsning geometriyasi, vektor differensial operatorlari, nabla (Del) operatori — 3-qismning asosi, gradiyent·Yakobian·Gessian), matheorems video (grafik sirtining Yakobiani va normali), Machine Learning from Scratch 39 va 43-qismlar (Facebook rilslari) — foydalanuvchi taqdim etgan materiallar. Asl rasm, video va kod bu omborga joylanmagan, 3D va grafiklarning hammasi qayta chizilgan.
- 39 va 43-qism tavsifidagi sonlar videodagi kod ko‘chirilib ishga tushirilganda aynan takrorlangani tekshirilgan (2-qism xulosasidagi tekshiruv qutisi). Sahifadagi tajribalar xuddi shu g‘oya bo‘yicha qayta yozilgan kod bilan, shuning uchun sonlar biroz farq qiladi.
- Maqolalar: Dauphin va boshq. (2014), Li va boshq. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal va boshq. (2017), He va boshq. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Birinchi qadam qismi: Leybnits (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) va HET veb-sayti, hisob tarixi manbalari (Il Giardino di Archimede, Wikipedia).
- Foydalanuvchi taqdim etgan materiallarning (infografika va video) asl post manzili va sanasi hali olinmagan, shuning uchun "aniqlanmagan" deb yozilgan.
- Qahramon nomlari, sozlamalari va rasmlardan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

## Papka

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Qayta yaratish: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Asosiy sonlar (tushuntirish modeli, tasodif qiymati belgilangan)

| Tajriba | Qiymat |
|---|---|
| Bitta neyron idishi tubi (w, b), xato | (2.00, 1.01), 1.037 |
| Gessian xos qiymatlari · o‘rganish tezligi chegarasi 2/λmax | 1.99 · 5.99 · 0.334 |
| 1000 karta koʻrilgandan keyingi xato: toʻliq paket / paket 10 | 8.020 / 1.068 |
| 100 qadamdan keyin xato: to‘liq paket / paket 100 / paket 10 | 1.037 / 1.039 / 1.068 |
| Egar bellashuvida to‘xtagan joy xatosi: pashsha / AbaBot | 0.000 / 1.000 |
| Neyron tarmoq (4·64·64·1, 4416 ta vazn) 20 davrdan keyin tekshiruv xatosi: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Ortiqcha moslashish (mashq 40 ta): tekshiruv eng past davr · 1 500 davrdan keyin mashq / tekshiruv | 5 · 0.0002 / 0.243 |

## Muqova

Uchala sahifada ham muqova rasmi bor (`img/`, WebP 1600·960). Asl PNG fayllar `img/src/` da, ko‘rsatma `COVER_PROMPTS_optimization_3d_map.md` da.

## Tuzatishlar tarixi

- v2.8 (2026-11-22): 1–3 qismlarga "AI hukmi — bu javobga shunchaki ishonsa bo‘ladimi?" bo‘limi qo‘shildi (bellashuvdan keyin, xulosadan oldin, yuqori mundarijada "AI hukmi"). Tuzilgan AI javobida uchta noto‘g‘ri da’vo → avval o‘zingiz hukm qiling → yig‘iladigan qutida doktor hukmi va raqamli asos. 1-qism: o‘rganish tezligi 0.5 (chegara 2 ÷ 5.99 ≈ 0.334, koeffitsient taxminan −2.0), gradiyent 0 = tub?, manfiy xos qiymat. 2-qism: faqat mashq xatosiga qarab oxirgi modelni tanlash (erta to‘xtash), katta paket har doim yaxshimi?, "odatda 0.1". 3-qism: (y, x, 0) parrak, manba divergensiyasi 1? (aslida 3), silindrik burchak gradiyentni o‘zgartiradimi? (masofaga bo‘linadi).
- v2.7 (2026-11-22): 1–3 qismlarga laboratoriyaning ikkinchi kengaytirilishi qo‘llandi — formulalar ko‘p degan fikrga ko‘ra "avval so‘z, keyin bir marta raqam, formula yig‘iladigan bo‘limda". ① 1-qism ②–⑥ va 3-qism ①–⑥ dagi formula gaplari so‘z bilan qayta yozildi, asl formulalar «Formula bilan (bilmasangiz ham bo‘ladi)» yig‘iladigan qutida (1-qism ② urinma va tashqi ko‘paytma, ③ Gessian simmetriyasi va Nyuton, ④ giperbolik paraboloid, ⑤ Yakobian, ⑥ Lagranj sharti va soya narxi, bellashuv xaritasi; 3-qism ⑥ uch koordinata tizimidagi gradiyent va b.). ② Sariq "yordamchi formula so‘rasa, doktor javob beradi" qutilari 12 ta (1-qism ①–⑥, 3-qism ①, ③, ④, ⑤, ⑥) — yordamchi savoli → avval so‘z bilan → maktab matematikasi mavzusi → raqam bilan bir marta sinab ko‘rish (raqamlangan bosqichlar) → formula bo‘laklari jadvali (yig‘iladigan) → yordamchining xulosasi. Barcha raqamlar qayta hisoblab tekshirildi (masalan, qadam 0.25·0.75·1.1 koeffitsientlari 0.5·−0.5·−1.2, aylanadagi x + y maksimumi 1.414·λ 0.707, manba qutisi 0.024 ÷ 0.008 = 3). ③ 30 soniyalik takrorlash (1-qism gradiyent va qisman hosila, 3-qism ∇ va ∂), 2-qismning 3 qatorli qutisiga "formulani bilmasangiz ham bo‘ladi" qo‘shildi. ④ Tajriba belgilari o‘zbekchada ("∂f/∂u" → "u yo‘nalishidagi qiyalik", "λ₁" → "egrilik 1 (λ₁)", "6 × (o‘rta − markaz) ÷ h² ≈ ∇²f" → "qo‘shnilar o‘rtachasi bilan o‘lchangan qiymat"), ∇ jadvali va 3-qism teglari avval nom bilan. ⑤ Qator oralig‘i 1.8. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v2.6 (2026-11-22): shaxs tekshiruvi bo‘yicha 1–5 vazifalar kiritildi — ② jadvallar avval "so‘z bilan", formulalar keyin; mini o‘yin qoidasi, epilog Σ va Eyler–Lagranj oldiga bir qator so‘z; 5.4 qavariqlik; 4.2 tekislik/xarajat chizig‘i izohi; "Nega bu usul" qutisi telefonda (760px dan kichik) yig‘ilgan holda ochiladi; ikkita ish qutisi (① 3.3 past mavsumda liniyani ishga tushirish, ② 4.2 yetkazib berish hajmi belgilangan taklif). ⓪ piksel uslubidagi muqova fs_cover_00 qo‘llandi (nutq pufagi "har safar qaysi tomonga tuzatasiz?" HTML matni).
- v2.5 (2026-11-22): birinchi qadamlar ⓪(v1.2)·①(v1.6)·②(v1.4) ga laboratoriya kengaytmasi (ai-lab-extend) qoʻllandi — sarlavha ostidagi «Birinchi marta kelganlar uchun — bu sahifa 3 qatorda» (nima·nega·ish, qisqartma va belgilar izohi), formula bor 20 bosqichning har birida «Nega bu usul?» va «Matematikadan qiynalayotgan yordamchi oʻrniga soʻraydi» (maktab matematikasi boʻlimi, formula boʻlaklari jadvali, tekshirilgan raqamli misol), 20 ta bosqich muloqoti (AbaBot shoshqaloq xulosasini tekshiruvchi doktor savoli bilan). Matnlar `build/extend_data.py` → `build/extend.json` ga yigʻilib `build.js` tomonidan qoʻyiladi. Butun seriyada boʻlim birliklari va pogʻona iboralari bosqich, oʻrin, band bilan almashtirildi (bilimlar indeksi moduli kgx.js matnlari ham), "pastdan teshib chiqib" → "pastdan chiqib yuqoriga oʻtib". ② Quyidagi havola nomi «Balki… hosila yoqadimi?» deb oʻzgartirildi.
- v2.4 (2026-11-19): Birinchi qadam ⓪ (v1.1) · ① persona bahosi aks ettirildi — ⓪ parametrlar miqyosi «yuz milliardlab» deb toʻgʻrilandi, 0.2 hisob qatori soʻzga aylantirildi («w ni koʻtaramiz/tushiramiz»), ∂ formulasi «formula sifatida koʻrish» ga yigʻildi, oʻrganish tezligi, kross-entropiya, taqsimot siljishi va yolgʻon signal izohlari, 0.3 natijalar jadvaliga yolgʻon signal qatori va «tekshiruv bilan tanlangan ball optimistik» degan bir qator, qahramonlar belgisi, joylashuvga bogʻliq boʻlmagan rasm sarlavhasi. ① (v1.5) boshiga ⓪ ning bir qatorli xulosasi. LECTURE_GUIDE kirish 3 darsga (⓪ dars jadvali, test javoblari jadvali) aylantirildi, ⓪ muqova koʻrsatmasi fs_cover_00 qoʻshildi.
- v2.3 (2026-11-18): Birinchi qadam ① ning 0-bob kirishi (0.1–0.4) ajratilib, kirish qismi **⓪ Sun'iy intellekt modellarida optimallashtirish** (`first_step_0.html`, `build/p6.src.html`, bilimlar indeksi kg_6 · refs_6 · meta_6) sifatida yaratildi. ① (v1.4) sarlavhasi «Balki… hosilani yoqtirasizmi?» ga oʻzgartirildi va prologdan boshlanadi, ② sarlavhasi «Fabrikadan sun'iy intellektgacha» qilib tartiblandi. Seriya nomi «Optimallashtirish birinchi qadam». Mundarijaga ⓪ kartasi qoʻshildi (oʻquv xato xaritasi va oʻrganish yoʻlini oldindan koʻrish, sayohat).
- v2.1 (2026-11-18): Birinchi qadam ② 5.1 ga mini o'yin «Bitta qadam bilan to'pni idish tubiga tushiring» qo'shildi — θ ← θ − η∇L bir qatorda 4 bosqichli tuzilma: 1 Dumaloq idish (L = w₁² + w₂², 10 qadam, masofa (1 − 2η) marta — η = 0.5 bo'lsa bir zumda, η > 1 bo'lsa sakrab chiqadi), 2 Cho'zinchoq idish (0.5w₁² + 4w₂², 25 qadam, tik o'q η < 0.25 ni belgilaydi, yassi o'q qadam sonini belgilaydi, eng yaxshi 14 qadam), 3 Tuman (xuddi shu idish, idish va teshik yashirin, oyoq ostida −∇L o'qi va faqat yo'qotish, qadam davomida η ni o'zgartirish mumkin), 4 Momentum to'p (0.5w₁² + 12.5w₂², 20 qadam, β = 0 bo'lsa imkonsiz, η = 0.06·β = 0.7 bo'lsa 11 qadam). 3 bosqichli yulduz (12 tagacha, brauzerda saqlanadi), har bir hukmda Haru, Moa va doktor sharhi, har qadamda formula yozuvi. Test 1 savol (tik o'q qadam chegarasini belgilaydi), code/check_game51.js tekshiruvi, LECTURE_GUIDE javoblar jadvali yangilandi.
- v2.0 (2026-11-18): 3-qism (v1.2) ⑥ «O'z-o'zidan egiluvchi koordinatalar — silindr va sferada ∇» qo'shildi, seriyaning eng qiyin «Jahannam darvozasi» darajasi (Haru E21 sharshara ko'z yoshlari, img/diff_haru_5.webp). 3D tajriba — dekart, silindrik va sferik almashtirilganda ham ∇V o'qi o'zgarmaydi (farq 0°), faqat birlik vektorlar va komponentlar o'zgaradi, miqyosni unutgan o'q (sariq nuqtali chiziq) burchagi buziladi. Yoy uzunligi r·Δθ tajribasi, miqyos (1, r, 1)·(1, r, r sin θ), belgilar haqida ogohlantirish (θ: silindrda azimut, sferada qutb burchagi, kitoblarda θ·φ almashinadi), r = 0 · sin θ = 0 taxmini, xususiyat masshtablash va tabiiy gradiyent bilan bog'lanish, 2 savol test, manba [6] @matheorems (faqat tuzilishi, yangidan chizilgan). Mundarija: 3-qism kartasida «Jahannam darvozasi» nishoni, qiyinlik tavsifida bir qator. code/check_numbers3.js ga ⑥ tekshiruvi qo'shildi.
- v1.9 (2026-11-16): 1-qism (v1.5) ⑥ «Devor bo'ylab yurish — Lagranj ko'paytuvchisi» qo'shildi — 3D sirt ustida aylana shakldagi cheklov egri chizig'i (qizil) va optimal nuqta, tepadan ko'ringan sath chiziqlarida ∇f va ∇g orasidagi burchak tajribasi (egri yer / misol f = x + y), ikki nomzod (maksimum va minimum) va ∇g ≠ 0 taxmini, n + 1 tenglama, λ = soya narxi (devorni kengaytirsangiz df*/dc = λ) tajribasi, belgilar haqida ogohlantirish (③ dagi xos qiymat λ dan farqi), 2 savol test, manba [19] matharium «Lagrange Multipliers» (faqat tuzilishi, yangidan chizilgan). Birinchi qadam ② 4.2 va 5.4 dan 1-qism ⑥ ga ko'prik. code/check_numbers.js ga ⑥ tekshiruvi qo'shildi.
- v1.8.2 (2026-11-16): Birinchi qadam ①·② kartalaridagi oldindan ko'rish 1–3 qismlar bilan bir xil 3D xaritaga almashtirildi — ① tepalik sirtining urinmasi va nol qiyalikli cho'qqi, ② Q = 2√(LK) ishlab chiqarish sirti ustida 4 mashina kesimi va L = 16 kishi.
- v1.8.1 (2026-11-16): Qiyinlik nishonlari qayta taqsimlandi — idish 1-qism ko'tarilish, 2-qism tog' ko'tarilishi, 3-qism qoyaga chiqish (qism raqami katta bo'lsa qiyinroq). 3-qism kartasidagi «boshlang'ich» yozuvi olib tashlandi.
- v1.8 (2026-11-16): Birinchi qadam nomi «Optimallashtirish birinchi qadam — hosiladan boshlash» deb o'zgartirildi. Birinchi qadam ① v1.3 — 0-bob kirish qo'shildi: 0.1 neyron tarmoqning katta manzarasi va bitta neyron (0.2·0.5·0.43 → 0.608, infografikadan faqat ketma-ketlik olindi, yangidan chizilgan), 0.2 batareya xujayrasidagi nosoz neyronning takroriy o'rganish boshqaruv paneli (3D xato xaritasi ustidagi yo'l, o'quv va tekshiruv xatosi, har qadamda gradiyent va tuzatilgan miqdor), 0.3 ko'p tomonli natijalar jadvali (tekshiruv minimumi 16 qadam va 300 qadam — o'quv xatosi past, lekin 1 ta nosozni o'tkazib yuborgan), 0.4 Pivoting = orqaga qaytib qayta sozlash (3-fabrika: o'sha holda, boshidan, davom ettirib tuzatish), test 3 savol, manba [10]·[11]. Gradiyent takrori «isitish mashqi» deb nomlandi. Mundarija: birinchi qadam ikki kartasida oldindan ko'rish rasmi, besh kartaning hammasida Haru yuz ifodasi qiyinlik nishoni (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Gradiyent, Yakobian va Gessian aks ettirildi — 1-qism (v1.4) xulosasiga uchta taqqoslash jadvali va «uchalasini bog'lovchi chiziq» (transpozitsiya · Gessian = gradiyentning Yakobiani · musbat aniqlik aniqlash · belgilar), ③ Gessian simmetriyasi (Klero · Shvarts) · Gessian va Sylvester · Nyuton usuli «Nyuton qadami» tugmasi (egarda ham to'xtaydi) · 1 savol test, ⑤ JVP·VJP, ② ∇ qutisiga ∇² belgisi haqida ogohlantirish, manbalar [14]~[18]. 3-qism (v1.1) Laplasian joyi belgisi haqida ogohlantirish, birinchi qadam ② (v1.2) 5.3 → Gessian ko'prigi. Bilimlar indeksiga 6 ta da'vo qo'shildi, buzilgan manba muallifi (Wikipedia) tuzatildi.
- v1.6.3 (2026-11-16): ahnboat.xyz kartasi mundarija (index.html) sifatida ochiladigan qilindi. Birinchi qadam ① v1.2 — 3.1 dan keyin «Ko'p sotdik, lekin qo'lga tushgan pul nega kamaydi?» sahnasi (Siya · Moa · Haru → AbaBot «Eng ko'p foyda beradigan sonni tanlaymiz!»), 3.1 ga «Daromad xarajatdan tezroq o'ssa foyda kamayadi» tushuntirishi, bellashuv «Zarar ko'rgan kunlarda ham eshikni ochamizmi?» (ishlab chiqarishni to'xtatish nuqtasi) qilib o'zgartirildi, AbaBot ning anglashi bilan bog'landi.
- v1.6.2 (2026-11-16): Optimallashtirish birinchi qadam ①·② persona auditi aks ettirildi (ikki sahifa v1.1) — epilogdagi «Eyler tenglamasi» variatsion hisobning Eyler–Lagranj tenglamasi va optimal boshqaruvning maksimal printsipi deb tuzatildi, «Eyler uch marta» farqi izohlandi, 5.1 o'rganish tezligi 0.95 va 0.5 hukm matni tuzatildi, 5.4 λ va devor radiusi c juftligi aniq qilindi, 4.4 gradiyent tushishi = inertsiyasiz sirpanish, 5.1 «gradiyent nolini bir zumda topadigan formula yo'q» deb sabab tuzatildi, 5.3 chiziqsizlik jumlasi silliqlandi, ① 1684 «birinchi nashr» deb birxillashtirildi, 1.2 vatar oralig'i h = 1 aniqlandi, sürgichlar va bellashuv jadvali birliklari belgilandi (ming von · o'n ming von · von), non fabrikasi bellashuvidagi «ikkalasi ham zarar» hukmi sharhlandi.
- v1.3 (2026-11-14): Muqova uchta rasm aks ettirildi (mundarija, 1-qism va 2-qism).
- v1.2 (2026-11-14): Laboratoriya ko'nikmasi v1.14 qo'llandi — 8-2 rang tokenlari (oq fon · -soft to'ldirish · qahramon ranglari), tugma qoidalari, kanvas to'ri va muhr ranglari, bilimlar indeksi moduli v1.14 varianti, muqova ko'rsatmasi v1.14 mavsum iborasiga.
- v1.1 (2026-11-14): persona auditi aks ettirildi — oq fon, test javoblarini tarqatish, 3D ko'rinish tugmalari va o'q tugmalari, nuqta sürgichi yakobian, egar bellashuvining chetga chiqishi manfiy xos vektor yo'nalishiga umumlashtirildi, generativ AI qutisi manbalari kuchaytirildi, 2-qism raqamli xulosasiga qadamlar soni yozuvi, yangi boshlovchilar tartibi va bir qatorli intuitsiya, kesim o'lchami moslash usuli izohi, mobil karta to'ri, amaliy qutilar (momentum · Adam · o'rganish tezligi jadvali), o'qituvchi uchun qo'llanma, zaxira muqova nishoni yashirildi.

## 3-qism asosiy raqamlari (tushuntirish modeli)

| Tajriba | Qiymat |
|---|---|
| Manba (x, y, z): quti hisobi (chiqqan − kirgan) ÷ hajm · formula ∇·F | 3.00 · 3 |
| Tezlashuvchi oqim (x, 0, 0): o'qlar parallel bo'lsa ham tarqalish | 1.00 |
| Girdob (−y, x, 0): z o'qi shamol g'ildiragi tezligi · aylanish | 1.00 · (0, 0, 2) |
| Bo'yoq qutisi hajmi, manbadan 0.5 soniya keyin | 4.48 marta = e^(3 × 0.5) |
| Laplasian: idish · gumbaz · egar x² + y² − 2z² | 6 · −6 · 0 |
| Bellashuvda to'g'ri topilgan: drozofila (aylanish hisobi) · AbaBot (tashqi ko'rinish) | 4/4 · 2/4 |

## Birinchi qadam asosiy raqamlari (tushuntirish uchun misol qiymatlar)

| Tajriba | Qiymat |
|---|---|
| ① Non fabrikasi (narx 20 ming von): eng yaxshi ishlab chiqarish · foyda | 10 partiya · 40 ming von (15 partiya bo'lsa −60 ming von) |
| ① Ishlab chiqarishni to'xtatish nuqtasi (AVC minimum) · Zarar-foyda tenglik nuqtasi (ATC minimum) | 8.75 · 15.85 (ming von) |
| ① Uch kunlik bellashuv foydasi yig'indisi: drozofila (MR = MC + to'xtatish) · AbaBot (MR = MC, doim ochiq) | −36.8 · −49.3 (3-kuni −60.0 va −72.6) |
| ② Fabrika (4 mashina): odamlar soni · ishlab chiqarish · foyda | 16 kishi · 16 tonna · 400 ming von |
| ② 16 tonnaning eng kam xarajati · λ = chegaraviy xarajat | 113.14 · 7.07 (qo'shimcha 1 tonna xarajatiga mos) |
| ② Bellashuvda tekshiruv xatosi: birinchi tartib hadi · AbaBot (x₂²) · drozofila (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Planning document: `plan/optimization_first_step_outline_v3.md`, cover prompts: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ru"></a>

# Чаша на осях координат — оптимизация модели на 3D-карте

Комментарии лаборатории: оптимизация модели на 3D-карте, где веса — оси, а ошибка — высота. Есть также вводная серия **«Первый шаг к оптимизации»** для тех, кто впервые видит производные: ⓪ Оптимизация в моделях ИИ → ① А вы любите производные? → ② От фабрики до ИИ. Следует стилю ai-lab-explainer v1.14 («дневная лаборатория», белый фон). Ведут доктор, помощник Хару, исследователь-дрозофила, АбаБот и стажёры Сия и Моа.

- Сайт: https://adminmrobo.github.io/optimization_3d_map/index.ru.html
- Автор: Ан Санъсун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Сверху полоса «Впервые с производными? → Первый шаг к оптимизации» и значки сложности (лица Хару в четырёх степенях: прогулка, подъём, восхождение, скалолазание), ниже части 1–3 с карточками. Все шесть карточек имеют превью и значок сложности. | — |
| Первый шаг ⓪ (введение) | `first_step_0.html` | Оптимизация в моделях ИИ — 0.1 расчёт одного нейрона, 0.2 панель повторного обучения, 0.3 табель обучения и проверки, 0.4 перенастройка на фабрике B → «Как понять, куда исправлять?» ведёт к ① | — |
| Первый шаг ① (введение) | `first_step_1.html` | А вы любите производные? — пролог → разминка (повторение наклона) → глава 1 зачем (мгновенное изменение, предел, нулевой наклон, частная/полная производная) → глава 2 история (хронология, предел, предельная революция) → глава 3 хлебная фабрика (выручка, издержки, прибыль, MR = MC, точка остановки) | Чем больше печь, тем выгоднее? → дрозофила выигрывает (F) |
| Первый шаг ② (введение) | `first_step_2.html` | Глава 4 фабрика (ещё один работник, лагранжиан и λ = предельные издержки, теорема Эйлера, дифференциальные уравнения) → глава 5 ИИ (градиентный спуск и мини-игра «шарик в чашу», цепное правило и обратное распространение, конструирование признаков, регуляризация) → эпилог (время и издержки — в серии о производстве) | Достаточно ли добавить квадраты? → дрозофила выигрывает (F) |
| Часть 1 · Математика | `1_math_map.html` | ① Сечение и один шаг ② Градиент и нормаль (флагшток и тень) ③ Гессиан, собственные значения и предел шага ④ Седловая точка (чипсы) ⑤ Якобиан и обратное распространение ⑥ Идти вдоль ограды (множители Лагранжа, теневая цена) | Нулевой наклон — это дно? → дрозофила выигрывает (F) |
| Часть 2 · Лаборатория | `2_experiment_lab.html` | ① Размер батча (гонка трёх шариков) ② Предел скорости обучения ③ Срез нейросети с 4416 весами ④ Эпохи и переобучение | Маленький батч или полный? → условно (C) |
| Часть 3 · Поле стрелок (введение) | `3_arrow_field.html` | Настоящее пространство x, y, z: ① частная производная (термометр) ② градиент (компас, поверхности уровня) ③ дивергенция (коробка-сетка, краска) ④ ротор (флюгер) ⑤ лапласиан (шесть соседей) | Можно ли по виду понять, крутится ли флюгер? → дрозофила выигрывает (F) |

Все семь страниц — один HTML-файл на белом фоне (внешний запрос — только шрифт). 3D нарисован на Canvas 2D; можно тянуть мышью или крутить кнопками вида и стрелками. Внизу страницы — указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Язык

Эта серия доступна в оригинале на корейском и в шести иностранных версиях.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется его версия. Если вы зашли по адресу перевода, страница откроется как есть.
- Можно добавить `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права

- Четыре инфографики matharium (геометрия поверхности «чипсы», векторные операторы дифференцирования, оператор набла — основа части 3, градиент·якобиан·гессиан), видео matheorems (якобиан и нормаль графа поверхности), Machine Learning from Scratch эпизоды 39 и 43 (Facebook Reels) — материалы, предоставленные пользователем. Исходные рисунки, видео и код в репозиторий не включены; все 3D-карты и графики нарисованы заново.
- Цифры из описаний эпизодов 39 и 43 проверены запуском кода из видео (сверка в блоке проверки части 2). Эксперименты на странице — новый код с теми же идеями, поэтому цифры немного отличаются.
- Статьи: Dauphin и др. (2014), Li и др. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal и др. (2017), He и др. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Вводная серия: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894), HET website, материалы по истории анализа (Il Giardino di Archimede, Wikipedia).
- Адреса и даты исходных публикаций инфографик и видео, предоставленных пользователем, пока не получены, поэтому указано «не подтверждено».
- Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ahn Sangsun.

## Папка

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Пересборка: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Основные числа (пояснительная модель, фиксированное зерно)

| Эксперимент | Значение |
|---|---|
| Дно чаши одного нейрона (w, b), ошибка | (2.00, 1.01), 1.037 |
| Собственные значения гессиана · предел скорости обучения 2/λmax | 1.99 · 5.99 · 0.334 |
| Ошибка после просмотра 1000 карточек: полный батч / батч 10 | 8.020 / 1.068 |
| Ошибка после 100 шагов: полный батч / батч 100 / батч 10 | 1.037 / 1.039 / 1.068 |
| Ошибка в точке остановки у седла: дрозофила / АбаБот | 0.000 / 1.000 |
| Ошибка на валидации нейросети (4·64·64·1, 4416 весов) за 20 эпох: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Переобучение (40 примеров для обучения): эпоха минимума проверки · после 1 500 эпох обучение / проверка | 5 · 0.0002 / 0.243 |

## Обложки

У всех трёх страниц есть обложки (`img/`, WebP 1600·960). Исходные PNG лежат в `img/src/`, описание промптов — в `COVER_PROMPTS_optimization_3d_map.md`.

## Изменения

- v2.8 (2026-11-22): в главах 1–3 добавлен «Угол ИИ — можно ли верить этому ответу?» (после поединка, перед итогами; в оглавлении вверху — «ИИ-суждение»). Один ответ ИИ, оформленный для объяснения, содержит три ложных утверждения → сначала свой вывод → в раскрывающемся блоке вердикт Доктора и числа-обоснования. Глава 1: шаг 0.5 (предел 2 ÷ 5.99 ≈ 0.334, множитель около −2.0), нулевой наклон = дно?, отрицательные собственные значения. Глава 2: выбор последней модели только по ошибке на обучении (ранняя остановка), «большой батч всегда лучше?», «обычно 0.1». Глава 3: спираль (y, x, 0), расходимость Сэма 1? (на самом деле 3), наклон цилиндра по углу без изменений? (делится на расстояние).
- v2.7 (2026-11-22): вторая волна расширения в главах 1–3 — по замечанию «формул много» принцип «сначала словами, потом числом, формулы в раскрывающемся блоке». ① Формулы в главах 1 и 3 (①–⑥) переписаны словами, исходные формулы убраны в «Если нужны формулы (можно пропустить)» (глава 1 ②: касательная и внешнее произведение, ③: симметрия гессиана и Ньютон, ④: гиперболический параболоид, ⑤: якобиан, ⑥: условие Лагранжа и теневая цена, поединок рельефа / глава 3 ⑥: три системы координат для градиента и т.д.). ② 12 оранжевых блоков «Ассистент спросит за тех, кто не любит формулы» (глава 1 ①–⑥, глава 3 ①, ③, ④, ⑤, ⑥): вопрос ассистента → сначала словами → раздел школьной математики → «Попробуем на числах» (нумерованные шаги) → таблица частей формулы (раскрывается) → итог ассистента. Все числа пересчитаны: шаги 0.25, 0.75, 1.1 с множителями 0.5, −0.5, −1.2; x + y на окружности максимум 1.414, λ 0.707; коробка Сэма 0.024 ÷ 0.008 = 3. ③ Повторение за 30 секунд (наклон и частные производные в главе 1, ∇ и ∂ в главе 3), в трёх строках главы 2 добавлено «формулы знать не обязательно». ④ Названия экспериментальных меток переведены на понятный язык («∂f/∂u» → «наклон по u», «λ₁» → «кривизна 1 (λ₁)», «6 × (среднее − центр) ÷ h² ≈ ∇²f» → «значение по среднему соседей»), в таблице ∇ и тегах главы 3 название идёт первым. ⑤ Межстрочный интервал 1.8. Число вопросов в викторине и узлов индекса знаний не изменилось.
- v2.6 (2026-11-22): учтены замечания персоны по 1–5 — ② в таблице итогов сначала «словами», формулы после; перед мини-игрой, Σ в эпилоге и уравнением Эйлера–Лагранжа добавлена фраза простыми словами; в 5.4 пояснение выпуклости, в 4.2 разбор линий равного объёма и равных издержек; блок «Почему выбираем этот метод» на телефоне (до 760px) свёрнут по умолчанию; два рабочих блока (① 3.3 работа в межсезонье, ② 4.2 смета с заданным объёмом поставки). ⓪ Добавлена обложка в стиле пиксель-арт fs_cover_00 (подпись в облачке «каждый раз в какую сторону поворачиваем?» — текст в HTML).
- v2.5 (2026-11-22): Первые шаги ⓪ (v1.2) · ① (v1.6) · ② (v1.4) получили расширение «Лаборатория» (ai-lab-extend): после заголовка добавлен блок «Для тех, кто здесь впервые — три строки об этой странице» (что это, зачем и для какой работы, плюс расшифровка сокращений и знаков), в 20 шагах с формулами добавлены «Зачем нужен этот метод» и «Ассистент, которому трудно даются формулы, спрашивает сам» (школьный раздел математики, таблица частей формулы, проверенные численные примеры), а также 20 диалогов по шагам (включая уточняющий вопрос Доктора, проверяющий поспешный вывод АбаБота). Тексты собраны в `build/extend_data.py` → `build/extend.json` и вставляются `build.js`. По всей серии слова для разделов заменены на «шаг», «место», «пункт» (включая текст модуля указателя знаний kgx.js), «пробиваясь снизу вверх» → «поднимаясь снизу и переваливая наверх». В ссылке внизу ② название изменено на «А вы любите производные?».
- v2.4 (2026-11-19): Первые шаги ⓪ (v1.1) и ① — учтены замечания персоны-оценщика: в ⓪ величина числа параметров исправлена на «сотни миллиардов и более», строка вычисления 0.2 переписана словами («увеличиваем w / уменьшаем w»), формула ∂ свёрнута в «Посмотреть формулу»; добавлены пояснения о скорости обучения, кросс-энтропии, сдвиге распределения и ложной тревоге; в табеле 0.3 — строка ложной тревоги и фраза «точность, выбранная по валидации, оптимистична»; добавлена полоска с персонажами; подпись к рисунку больше не зависит от раскладки. ① (v1.5) — в начале краткое резюме ⓪. LECTURE_GUIDE переписан как 3 занятия по вводному курсу (план занятий ⓪ и таблица ответов на викторину), добавлена инструкция к обложке fs_cover_00.
- v2.3 (2026-11-18): Вводную часть 0 (0.1–0.4) первого шага ① вынесли в новую вступительную часть **⓪ Оптимизация в моделях искусственного интеллекта** (`first_step_0.html`, `build/p6.src.html`, указатель знаний kg_6, refs_6, meta_6). ① (v1.4) переименован в «А вы любите производные?» и начинается с пролога; ② переименован в «От завода до искусственного интеллекта». Название серии: «Первые шаги оптимизации». В оглавление добавлена карточка ⓪ (предпросмотр карты ошибок обучения и траектории, прогулка).
- v2.1 (2026-11-18): В пункт 5.1 первого шага ② добавлена мини-игра «Одним шагом заведи мяч на дно чаши»: θ ← θ − η∇L в четырёх вариантах. 1 Круглая чаша (L = w₁² + w₂², 10 шагов, расстояние (1 − 2η) раз — при η = 0.5 сразу, при η > 1 выпрыгивает). 2 Вытянутая чаша (0.5w₁² + 4w₂², 25 шагов: крутая ось задаёт η < 0.25, пологая определяет число шагов, рекорд 14). 3 Туман (та же чаша, но скрыты контуры и дно, видны только стрелка −∇L под ногами и потеря, η можно менять на ходу). 4 Шар с инерцией (0.5w₁² + 12.5w₂², 20 шагов; при β = 0 невозможно, при η = 0.06, β = 0.7 — 11 шагов). Три звезды на уровень (до 12, сохраняются в браузере), после каждого результата — пояснения Рауля, Моа и Доктора, каждый шаг записывается формулой. Вопрос викторины (крутая ось задаёт предел шага), проверка code/check_game51.js, в LECTURE_GUIDE обновлена таблица ответов.
- v2.0 (2026-11-18): В части 3 (v1.2) добавлен пункт ⑥ «Криволинейные координаты сами меняются — ∇ на цилиндре и сфере». Это самый сложный уровень серии, «адский», Рауль на рисунке E21 с водопадом слёз (img/diff_haru_5.webp). 3D-эксперимент: при переключении декартовых, цилиндрических и сферических координат стрелка ∇V остаётся на месте (отклонение 0°), меняются только базисные векторы и компоненты; стрелка, в которой забыли масштабный множитель (оранжевый пунктир), отклоняется на угол. Эксперимент с длиной дуги r·Δθ, множители (1, r, 1) и (1, r, r sin θ), предупреждение о нотации (θ — азимут у цилиндра, полярный угол у сферы, в разных книгах θ и φ меняются местами), допущение r = 0, sin θ = 0, связь с масштабированием признаков и естественным градиентом, два вопроса викторины, источник [6] @matheorems (только композиция, рисунки новые). В оглавлении на карточке части 3 добавлен значок «адский», в описании сложности — строка про адский уровень. В code/check_numbers3.js добавлена проверка ⑥.
- v1.9 (2026-11-16): В части 1 (v1.5) добавлен пункт ⑥ «Идти вдоль ограды — множители Лагранжа». На 3D-поверхности показана кривая ограничения в форме окружности (красным) и оптимальная точка, на контурной карте сверху — эксперимент с углом между ∇f и ∇g (неровный участок / пример f = x + y), два кандидата (максимум и минимум) и допущение ∇g ≠ 0, система из n + 1 уравнения, λ = теневая цена (при расширении ограды df*/dc = λ), предупреждение о нотации (отличать от собственного значения λ в ③), два вопроса викторины, источник [19] matharium «Lagrange Multipliers» (только композиция, рисунки новые). В первых шагах ② в пп. 4.2 и 5.4 добавлен мост к ⑥ части 1. В code/check_numbers.js добавлена проверка ⑥.
- v1.8.2 (2026-11-16): Превью карточек ① и ② в первых шагах заменены на такие же 3D-карты, как в частях 1–3: ① — касательная к холму и вершина с нулевым наклоном; ② — сечения четырёх станков на поверхности выпуска Q = 2√(LK), при L = 16 рабочих.
- v1.8.1 (2026-11-16): Переназначены значки сложности — часть 1 «Спуск» (чаша), часть 2 «Восхождение», часть 3 «Скалолазание» (чем больше номер части, тем сложнее). Надпись «Вводный» на карточке части 3 удалена.
- v1.8 (2026-11-16): Название первых шагов изменено на «Первые шаги оптимизации — начиная с производных». Первые шаги ① v1.3 — добавлена вводная часть 0: 0.1 Общая картина нейросети и один нейрон (0.2 · 0.5 · 0.43 → 0.608; инфографика взята только как образец порядка, рисунок новый), 0.2 Динамическая панель обучения нейрона, отвечающего за бракованную ячейку батареи (траектория на 3D-карте ошибки, ошибка обучения и валидации, на каждом шаге — градиент и поправка), 0.3 Табель по нескольким показателям (минимум на валидации на 16-м шаге против 300-го — ошибка обучения низкая, но один брак пропущен), 0.4 «Пивотинг» = вернуться и перенастроиться заново (завод B: как есть, с нуля, продолжить с исправлением), три вопроса викторины, источники [10] и [11]. Повторение градиента переименовано в «разминку». В оглавлении на двух карточках первых шагов — превью-рисунки, на всех пяти карточках — значок сложности с мимикой Рауля (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Добавлены градиент, якобиан и гессиан — в части 1 (v1.4) в резюме добавлена таблица сравнения трёх объектов и «нить, связывающая их» (транспонирование и гессиан = якобиан градиента, определённость, обозначения), в ③ — симметрия гессиана (теоремы Клеро и Шварца), гессиан и метод Ньютона с кнопкой «шаг Ньютона» (останавливается и в седловой точке), один вопрос викторины; в ⑤ — JVP и VJP; в блоке ② — предупреждение о нотации ∇² для ∇, источники [14]–[18]. В части 3 (v1.1) — предупреждение о обозначении лапласиана, в первых шагах ② (v1.2) — мост от 5.3 к гессиану. В указатель знаний добавлено 6 утверждений, исправлено неверное имя автора в источнике (Wikipedia).
- v1.6.3 (2026-11-16): Карточка ahnboat.xyz теперь открывает оглавление (index.html). Первые шаги ① v1.2 — после пункта 3.1 добавлена сцена «Продали много, почему прибыль упала?» (Сия, Моа, Рауль → АбаБот: «Надо выбрать, какой выпуск даёт самую большую прибыль!»), в 3.1 добавлено объяснение «если затраты растут быстрее выручки, прибыль падает», а сражение переформулировано как «откроем ли завод в день, когда он работает в убыток?» (точка остановки производства), чтобы оно связывалось с открытием АбаБота.
- v1.6.2 (2026-11-16): Учтены замечания персоны-оценщика для первых шагов ① и ② (обе страницы v1.1): в эпилоге «уравнение Эйлера» исправлено на уравнение Эйлера–Лагранжа вариационного исчисления и принцип максимума для оптимального управления, добавлено пояснение о трёх разных «Эйлерах»; в 5.1 исправлены формулировки для скорости обучения 0.95 и 0.5; в 5.4 явно указана пара λ и радиус ограды c; в 4.4 градиентный спуск = скольжение без инерции; в 5.1 причина изменена на «нет формулы, которая сразу даёт решение для нулевого градиента»; в 5.3 доработано предложение о нелинейности; в ① 1684 год везде заменён на «первое издание»; в 1.2 явно указано h = 1 для секущей; в ползунках и таблицах сражений добавлены единицы (тыс. won, млн won, won); в сражении хлебного завода добавлено объяснение вердикта «оба в убытке».
- v1.3 (2026-11-14): Учтены три обложки (оглавление, часть 1 и часть 2).
- v1.2 (2026-11-14): Применён навык лаборатории v1.14 — цветовые токены раздела 8-2 (белый фон, заливка -soft, цвета персонажей), правила кнопок, сетка канваса и цвета отметок, модуль указателя знаний v1.14, инструкция к обложке в сезонной формулировке v1.14.
- v1.1 (2026-11-14): Учтены замечания персоны-оценщика — белый фон, распределение правильных ответов викторины по позициям, кнопки ракурса 3D и управление стрелками, ползунок точки для якобиана, обобщение «отхода» в седловом сражении на направление собственного вектора с отрицательным собственным значением, усиление источников в блоке генеративного ИИ, пояснение о количестве шагов в числовом резюме части 2, рекомендация порядка чтения для новичков и однострочная интуиция, комментарий о способе подгонки масштаба сечения, сетка карточек на мобильных, блоки практики (момент, Adam, расписания скорости обучения), методичка для преподавателя, скрытие значка на запасной обложке.

## Основные числа части 3 (поясняющая модель)

| Эксперимент | Значение |
|---|---|
| Источник (x, y, z): (вытекает − втекает) ÷ объём в ячейке · формула ∇·F | 3.00 · 3 |
| Ускоряющийся поток (x, 0, 0): стрелки параллельны, но дивергенция ненулевая | 1.00 |
| Вихрь (−y, x, 0): скорость вращения вокруг оси z · ротор | 1.00 · (0, 0, 2) |
| Объём капли краски, через 0.5 с от источника | в 4.48 раза = e^(3 × 0.5) |
| Лапласиан: чаша · купол · седло x² + y² − 2z² | 6 · −6 · 0 |
| Угаданных сражений: Моа (вычисление ротора) · АбаБот (по внешнему виду) | 4/4 · 2/4 |

## Основные числа первых шагов оптимизации (поясняющие примерные значения)

| Эксперимент | Значение |
|---|---|
| ① Хлебный завод (цена 20 тыс. won): оптимальный выпуск · прибыль | 10 штук · 40 тыс. won (при 15 штуках −60 тыс. won) |
| ① Точка остановки производства (минимум AVC) · точка безубыточности (минимум ATC) | 8.75 · 15.85 (тыс. won) |
| ① Сумма прибыли за три дня сражения: Моа (MR = MC + остановка) · АбаБот (MR = MC, всегда открыт) | −36.8 · −49.3 (на 3-й день −60.0 против −72.6) |
| ② Завод (4 станка): число рабочих · выпуск · прибыль | 16 рабочих · 16 т · 400 тыс. won |
| ② Минимальные издержки при 16 т · λ = предельные издержки | 113.14 · 7.07 (совпадает с добавочными издержками на 1 т) |
| ② Ошибка валидации в сражении: линейный член · АбаБот (x₂²) · Моа (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Planning document: `plan/optimization_first_step_outline_v3.md`, cover prompts: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="vi"></a>

# Cái bát trên hệ trục — tối ưu mô hình qua bản đồ 3D

Đây là bài giải thích của phòng thí nghiệm nhìn tối ưu mô hình trên bản đồ 3D với trọng số là trục tọa độ và sai số là độ cao. Cũng có **“Bước đầu tối ưu”** — ba phần nhập môn cho người mới về đạo hàm (⓪ Tối ưu trong mô hình AI → ① Bạn có thích đạo hàm không? → ② Từ xưởng đến AI). Theo kỹ năng ai-lab-explainer v1.14 (“Phòng thí nghiệm ban ngày”, nền trắng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot cùng thực tập sinh Sia và Moa dẫn dắt.

- Trang: https://adminmrobo.github.io/optimization_3d_map/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Băng “Nếu đạo hàm còn mới với bạn → Bước đầu tối ưu” ở đầu trang và bảng khuôn mặt độ khó (bốn cấp biểu cảm của Haru: đi dạo, dốc lên, leo núi, vách đá), bên dưới là phần 1–3 bát. Sáu thẻ đều có ảnh xem trước và huy hiệu độ khó | — |
| Bước đầu tối ưu ⓪ (mở đầu) | `first_step_0.html` | Tối ưu trong mô hình AI — 0.1 tính một nơ-ron, 0.2 bảng điều khiển học lặp, 0.3 bảng điểm huấn luyện/kiểm định, 0.4 chỉnh lại hướng ở xưởng B (pivot) → nối sang ① bằng “Sửa theo hướng nào thì ai chỉ?” | — |
| Bước đầu tối ưu ① (nhập môn) | `first_step_1.html` | Bạn có thích đạo hàm không? — Lời mở đầu → khởi động (ôn độ dốc) → chương 1 vì sao dùng (biến thiên tức thời, cận biên, độ dốc 0, đạo hàm riêng/toàn phần) → chương 2 lịch sử (dòng thời gian, giới hạn, cách mạng cận biên) → chương 3 xưởng bánh (doanh thu, chi phí, lợi nhuận, MR = MC, điểm ngừng sản xuất) | Nướng càng nhiều thì lãi càng cao? → Ruồi giấm thắng (F) |
| Bước đầu tối ưu ② (nhập môn) | `first_step_2.html` | Chương 4 xưởng (thêm một người, Lagrangian và λ = chi phí cận biên, định lý Euler, phương trình vi phân) → chương 5 AI (hạ gradient và trò chơi nhỏ “thả bóng vào bát”, quy tắc dây chuyền và lan truyền ngược, kỹ thuật đặc trưng phi tuyến vs tương tác, số hạng điều chuẩn) → hậu ký (thời gian và chi phí thuộc phần sản xuất) | Chỉ thêm số hạng bình phương là đủ? → Ruồi giấm thắng (F) |
| Phần 1 Toán | `1_math_map.html` | ① Mặt cắt và một bước ② Gradient và pháp tuyến (cờ và bóng) ③ Hessian, trị riêng và giới hạn bước ④ Điểm yên ngựa (khoai tây chiên) ⑤ Jacobian và lan truyền ngược ⑥ Đi dọc hàng rào (nhân tử Lagrange, giá bóng) | Độ dốc 0 có phải đáy không? → Ruồi giấm thắng (F) |
| Phần 2 Phòng thí nghiệm | `2_experiment_lab.html` | ① Kích thước batch (đua ba quả bóng) ② Giới hạn tốc độ học ③ Mặt cắt mạng nơ-ron 4.416 trọng số ④ Epoch và quá khớp | Batch nhỏ hay batch đầy? → Có điều kiện (C) |
| Phần 3 Cánh đồng mũi tên (nhập môn) | `3_arrow_field.html` | Trong không gian ba trục x·y·z thật: ① đạo hàm riêng (nhiệt kế) ② gradient (la bàn và mặt đẳng trị) ③ phân kỳ (hộp lưới và mực) ④ xoáy (chong chóng) ⑤ Laplacian (sáu nhà hàng xóm) | Nhìn hình dạng có biết chong chóng có quay không? → Ruồi giấm thắng (F) |

Cả bảy trang đều là một file HTML nền trắng (ngoài một phông chữ). 3D vẽ trực tiếp bằng Canvas 2D; kéo hoặc dùng nút góc nhìn và phím mũi tên để xoay. Cuối trang có chỉ mục tri thức (`#kg`) và gói xuất ontology/thư mục (`#export`).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền

- Bốn infographic matharium (hình học yên khoai tây chiên bề mặt cong, toán tử đạo hàm vector, toán tử nabla (Del) — nền của phần 3, gradient–Jacobian–Hessian), video matheorems (Jacobian và pháp tuyến của mặt đồ thị), Machine Learning from Scratch tập 39 và 43 (Facebook Reels) — là tài liệu do người dùng cung cấp. Không đưa hình, video hay mã gốc vào kho này; 3D và đồ thị đều vẽ lại mới.
- Các con số trong phần mô tả tập 39 và 43 được xác nhận bằng cách chạy lại đúng mã trong video (hộp kiểm chứng phần 2). Thí nghiệm trên trang là mã viết lại theo cùng ý tưởng nên số hơi khác.
- Bài báo: Dauphin và cộng sự (2014), Li và cộng sự (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal và cộng sự (2017), He và cộng sự (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Bước đầu: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) và trang HET, tài liệu lịch sử giải tích (Il Giardino di Archimede, Wikipedia).
- Địa chỉ và ngày đăng gốc của các tài liệu do người dùng cung cấp (infographic, video) chưa nhận được nên ghi là “chưa xác minh”.
- Tên nhân vật, thiết lập và hình ảnh thuộc về tác giả Ahn Sangsun, không được dùng nếu không có sự cho phép.

## Thư mục

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Tạo lại: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Các số liệu chính (mô hình minh họa, hạt giống cố định)

| Thí nghiệm | Giá trị |
|---|---|
| Đáy bát của một nơ-ron (w, b), sai số | (2.00, 1.01), 1.037 |
| Trị riêng Hessian · giới hạn tốc độ học 2/λmax | 1.99 · 5.99 · 0.334 |
| Sai số sau 1.000 thẻ: batch đầy / batch 10 | 8.020 / 1.068 |
| Sai số sau 100 bước: batch đầy / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Sai số nơi dừng ở điểm yên ngựa: Ruồi giấm / AbaBot | 0.000 / 1.000 |
| Sai số kiểm định mạng nơ-ron (4·64·64·1, 4.416 trọng số) sau 20 epoch: η 0,00001 / 0,1 / 10 | 0.261 / 0.0083 / 0.393 |
| Quá khớp (40 dữ liệu huấn luyện): epoch có sai số kiểm định thấp nhất · huấn luyện / kiểm định sau 1,500 epoch | 5 · 0.0002 / 0.243 |

## Ảnh bìa

Cả ba trang đều có ảnh bìa (`img/`, WebP 1600·960). Ảnh PNG gốc nằm trong `img/src/`, và chỉ dẫn là `COVER_PROMPTS_optimization_3d_map.md`.

## Nội dung đã sửa

- v2.8 (2026-11-22): Thêm "Góc phán đoán AI — có thể tin nguyên câu trả lời này không?" vào bát 1~3 (sau phần đối đầu, trước phần tóm tắt, mục "Phán đoán AI" trong mục lục đầu trang). Một câu trả lời AI mô phỏng chứa ba khẳng định sai → tự phán đoán trước → phán quyết của tiến sĩ và số liệu trong hộp gập. Phần 1: tốc độ học 0.5 (giới hạn 2 ÷ 5.99 ≈ 0.334, hệ số khoảng −2.0)·gradient 0 = đáy?·trị riêng âm. Phần 2: chọn mô hình chỉ bằng sai số huấn luyện (dừng sớm)·batch lớn luôn tốt?·"thường là 0.1". Phần 3: trường (y, x, 0) hình chong chóng·phân kỳ của nguồn là 1? (thực tế 3)·độ dốc theo góc trụ giữ nguyên? (chia cho quãng đường).
- v2.7 (2026-11-22): Áp dụng đợt mở rộng lab thứ 2 cho Bát 1~3 — theo ý kiến rằng có quá nhiều công thức, nên làm theo nguyên tắc "nói bằng lời trước, cho một lần bằng số, phần công thức thì gấp lại". ① Đã viết lại câu chứa công thức trong Bát 1 ②~⑥ và Bát 3 ①~⑥ thành lời; công thức gốc đưa vào hộp gấp có nhãn 「Nếu xem bằng công thức (không biết cũng được)」 (Bát 1 ②: giải thích tiếp tuyến và tích ngoài; ③: đối xứng Hessian và Newton; ④: mặt parabol hypebol; ⑤: Jacobian; ⑥: điều kiện Lagrange và giá bóng; Địa hình đối đầu / Bát 3 ⑥: gradient trong ba hệ tọa độ, v.v.). ② Đã thêm 12 hộp màu cam 「Trợ lý không giỏi toán công thức sẽ hỏi thay bạn」 (Bát 1 ①~⑥, Bát 3 ①·③·④·⑤·⑥) — câu hỏi của trợ lý → nói bằng lời trước → đơn vị toán ở trường → thử làm một lần bằng số (các bước đánh số) → bảng mảnh công thức (gấp) → trợ lý tóm tắt. Mọi con số đã được tính lại để kiểm tra (ví dụ: bước 0.25·0.75·1.1 có hệ số 0.5·−0.5·−1.2; giá trị x + y lớn nhất trên đường tròn 1.414, λ 0.707; hộp mẫu 0.024 ÷ 0.008 = 3). ③ Thêm 「Ôn tập 30 giây」 (Bát 1 về độ dốc và đạo hàm riêng, Bát 3 về ∇ và ∂); hộp 3 dòng của Bát 2 ghi thêm 「không cần biết công thức cũng được」. ④ Đổi tên ký hiệu thí nghiệm sang tiếng Việt: "∂f/∂u" → "độ dốc theo u", "λ₁" → "độ cong 1 (λ₁)", "6 × (trung bình − giữa) ÷ h² ≈ ∇²f" → "giá trị tính từ trung bình các điểm lân cận"; bảng ∇ và nhãn Bát 3 đưa tên lên trước. ⑤ Giãn dòng 1.8. Số câu đố và số nút trong chỉ mục tri thức giữ nguyên.
- v2.6 (2026-11-22): Phản hồi kiểm tra persona bổ sung nhiệm vụ 1–5 — ② đưa bảng tóm tắt “nói bằng lời” lên trước, công thức xuống sau; thêm một dòng lời trước luật trò chơi nhỏ, Σ hậu ký và Euler–Lagrange; giải thích 5.4 lồi, 4.2 đường đẳng lượng/đẳng phí; hộp “Vì sao dùng phương pháp này” mở ở trạng thái thu gọn trên điện thoại (≤760px); 2 hộp nghiệp vụ (① 3.3 vận hành dây chuyền mùa thấp điểm, ② 4.2 báo giá có sản lượng giao cố định). ⓪ Áp dụng bìa pixel fs_cover_00 (bong bóng “Mỗi lần sửa theo hướng nào?” là chữ HTML).
- v2.5 (2026-11-22): Mở rộng Bước đầu tiên ⓪(v1.2)·①(v1.6)·②(v1.4) bằng phần mở rộng phòng thí nghiệm (ai-lab-extend) — sau phần đầu có "Dành cho người mới — 3 dòng cho trang này" (nội dung·lý do·ứng dụng + giải thích viết tắt và ký hiệu), 20 bước có công thức có "Vì sao dùng phương pháp này" và "Trợ lý ngại toán sẽ hỏi thay bạn" (đơn vị toán phổ thông, bảng mảnh công thức, ví dụ số đã kiểm tra lại), và 20 đoạn hội thoại theo bước (có câu hỏi của Tiến sĩ kiểm tra kết luận vội vàng của AbaBot). Đưa lời thoại vào `build/extend_data.py` → `build/extend.json` và `build.js` chèn vào. Trong toàn bộ loạt, thay từ chỉ đơn vị phân mục và cách nói thang bậc bằng bước·vị trí·mục (kể cả văn bản mô-đun chỉ mục tri thức kgx.js), "đâm xuyên từ dưới lên" → "đi lên từ dưới và vượt qua". Đổi tên liên kết dưới ② thành "Hả… bạn có thích đạo hàm không?".
- v2.4 (2026-11-19): Bước đầu tiên ⓪(v1.1)·①(v1.5) phản ánh đánh giá persona — ⓪ sửa quy mô tham số thành "hàng trăm tỷ trở lên", đổi dòng tính 0.2 thành lời ("tăng/giảm w") và gập công thức ∂ vào "xem công thức", giải thích tốc độ học, cross-entropy, dịch chuyển phân phối và báo động giả, thêm dòng báo động giả vào bảng điểm 0.3 cùng một dòng "điểm chọn theo xác thực thường lạc quan", dải nhân vật, tiêu đề hình không phụ thuộc bố cục. ①(v1.5) thêm một dòng tóm tắt ⓪ ở đầu. Đưa LECTURE_GUIDE thành 3 tiết nhập môn (bảng tiết ⓪·bảng đáp án quiz), thêm chỉ dẫn bìa fs_cover_00 cho ⓪.
- v2.3 (2026-11-18): Tách 0 chương mở đầu (0.1~0.4) của ① Bước đầu tiên khỏi bài và lập **⓪ Tối ưu hóa trong mô hình trí tuệ nhân tạo** (`first_step_0.html`, `build/p6.src.html`, chỉ mục tri thức kg_6·refs_6·meta_6). ①(v1.4) đổi tiêu đề thành "Hả… bạn có thích đạo hàm không?" và bắt đầu từ phần mở đầu, ② đổi tiêu đề thành "Từ nhà máy đến trí tuệ nhân tạo". Tên loạt là "Bước đầu tiên tối ưu hóa". Thêm thẻ ⓪ vào mục lục (xem trước bản đồ sai số huấn luyện và đường học, dạo chơi).
- v2.1 (2026-11-18): Thêm trò chơi nhỏ "Đưa quả bóng vào đáy bát bằng một bước" vào mục 5.1 của ② — cấu trúc 4 phần với θ ← θ − η∇L: 1 Bát tròn (L = w₁² + w₂², 10 bước, khoảng cách (1 − 2η) lần — η = 0.5 thì một bước, η > 1 thì bật ra ngoài), 2 Bát dài (0.5w₁² + 4w₂², 25 bước, trục dốc quyết định η < 0.25 và trục thoải quyết định số bước, tối đa 14 bước), 3 Sương mù (cùng bát nhưng ẩn bát và lỗ, chỉ hiện mũi tên −∇L dưới chân và mất mát, có thể đổi η giữa chừng), 4 Quả bóng có đà (0.5w₁² + 12.5w₂², 20 bước, β = 0 thì không thể, η = 0.06·β = 0.7 thì 11 bước). Ba cấp sao (tối đa 12 sao, lưu trong trình duyệt), mỗi lần phán đoán có giải thích của Haru·Moa·Tiến sĩ, mỗi bước ghi lại công thức. Thêm 1 câu quiz (trục dốc quyết định giới hạn bước), kiểm tra bằng code/check_game51.js, cập nhật bảng đáp án LECTURE_GUIDE.
- v2.0 (2026-11-18): Thêm ⑥ "Tọa độ tự uốn — ∇ trên hình trụ·mặt cầu" vào Tập 3(v1.2), bài khó nhất loạt "Hell Gate" với E21 Haru thác nước đẫm nước mắt (img/diff_haru_5.webp). Thí nghiệm 3D — đổi giữa Descartes·trụ·cầu mà mũi tên ∇V vẫn y nguyên (chênh 0°), chỉ có vectơ đơn vị và thành phần thay đổi, mũi tên bỏ quên hệ số (nét đứt cam) lệch góc. Thí nghiệm độ dài cung r·Δθ, hệ số (1, r, 1)·(1, r, r sin θ), lưu ý ký hiệu (θ: hình trụ là góc phương vị, hình cầu là góc cực, mỗi sách đổi θ·φ), giả định r = 0·sin θ = 0, liên hệ với chuẩn hóa đặc trưng·gradient tự nhiên, 2 câu quiz, nguồn [6] @matheorems (chỉ tham khảo cấu trúc, vẽ mới). Mục lục: thẻ Tập 3 có huy hiệu Hell Gate, mô tả độ khó có một dòng Hell Gate. Thêm kiểm tra ⑥ vào code/check_numbers3.js.
- v1.9 (2026-11-16): Thêm ⑥ "Đi dọc hàng rào — nhân tử Lagrange" vào Tập 1(v1.5) — đường cong ràng buộc hình tròn (đỏ) và điểm tối ưu trên mặt cong 3D, thí nghiệm góc giữa ∇f·∇g trên đường đồng mức nhìn từ trên (đất cong / ví dụ f = x + y), hai ứng viên (cực đại·cực tiểu) và giả định ∇g ≠ 0, hệ n + 1 phương trình, thí nghiệm λ = giá bóng (nới hàng rào thì df*/dc = λ), lưu ý ký hiệu (phân biệt với trị riêng λ ở ③), 2 câu quiz, nguồn [19] matharium "Lagrange Multipliers" (chỉ tham khảo cấu trúc, vẽ mới). Bắc cầu từ ② 4.2·5.4 đến ⑥ Tập 1. Thêm kiểm tra ⑥ vào code/check_numbers.js.
- v1.8.2 (2026-11-16): Thay ảnh xem trước thẻ ①·② Bước đầu tiên bằng bản đồ 3D giống Tập 1~3 — ① tiếp tuyến trên mặt đồi và đỉnh có độ dốc 0, ② bốn máy cắt ngang mặt sản lượng Q = 2√(LK) với L = 16 người.
- v1.8.1 (2026-11-16): Gán lại huy hiệu độ khó — Tập 1 bát là Dốc xuống, Tập 2 là Leo núi, Tập 3 là Vách đá (số tập càng lớn càng khó). Xóa chữ "Nhập môn" trên thẻ Tập 3.
- v1.8 (2026-11-16): Đổi tên Bước đầu tiên thành "Tối ưu hóa — Bắt đầu từ đạo hàm". Bước đầu tiên ① v1.3 — thêm chương mở đầu 0: 0.1 bức tranh lớn về mạng nơ-ron và một nơ-ron (0.2·0.5·0.43 → 0.608, lấy thứ tự từ infographic nhưng vẽ mới), 0.2 bảng điều khiển học lặp của nơ-ron pin lỗi (đường đi trên bản đồ sai số 3D, sai số huấn luyện·xác thực, độ dốc và lượng sửa mỗi bước), 0.3 bảng điểm nhiều mặt (điểm xác thực thấp nhất ở 16 bước vs 300 bước — sai số huấn luyện thấp nhưng bỏ sót 1 pin lỗi), 0.4 Pivoting = quay lại chỉnh đốn (nhà máy B: giữ nguyên·làm lại từ đầu·sửa tiếp), 3 câu quiz, nguồn [10]·[11]. Ôn tập độ dốc thành "khởi động". Mục lục: hai thẻ Bước đầu tiên có ảnh xem trước, cả năm thẻ có huy hiệu độ khó với biểu cảm Haru (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Phản ánh gradient·Jacobian·Hessian — tổng kết Tập 1(v1.4) có bảng so sánh ba khái niệm và "dòng nối ba khái niệm" (chuyển vị·Hessian = Jacobian của gradient·phân loại xác định dấu·ký hiệu), ③ đối xứng Hessian (Clairaut·Schwarz) và Hesse với tiêu chuẩn Sylvester·phương pháp Newton và nút "Một bước Newton" (dừng cả trên yên ngựa)·1 câu quiz, ⑤ JVP·VJP, lưu ý ký hiệu ∇² trong hộp ∇ ở ②, nguồn [14]~[18]. Lưu ý ký hiệu cho chỗ Laplacian ở Tập 3(v1.1), Bước đầu tiên ②(v1.2) 5.3 làm cầu nối đến Hessian. Thêm 6 chủ đề vào chỉ mục tri thức, sửa tên tác giả nguồn bị lỗi (Wikipedia).
- v1.6.3 (2026-11-16): Thẻ ahnboat.xyz mở ra mục lục (index.html). Bước đầu tiên ① v1.2 — sau 3.1 thêm cảnh "Bán nhiều mà sao tiền lãi lại giảm?" (Sia·Moa·Haru → AbaBot "Phải chọn số lượng nào lãi nhiều nhất đây!"), 3.1 thêm giải thích "nếu chi phí tăng nhanh hơn doanh thu thì lợi nhuận giảm", đổi phần đối đầu thành "Ngày lỗ có nên vẫn mở cửa không?" (điểm ngừng sản xuất) để nối với nhận thức của AbaBot.
- v1.6.2 (2026-11-16): Phản ánh đánh giá persona cho Bước đầu tiên ①·② (v1.1 mỗi trang) — sửa "phương trình Euler" trong phần kết thành phương trình Euler–Lagrange của phép biến phân·nguyên lý cực đại của điều khiển tối ưu, thêm chú thích phân biệt "ba lần Euler", sửa lời phán đoán tốc độ học 0.95·0.5 ở 5.1, ghi rõ cặp λ và bán kính hàng rào c ở 5.4, 4.4 làm rõ gradient descent = trượt không quán tính, 5.1 sửa lý do thành "không có công thức giải đạo hàm bằng 0 một lần", làm rõ câu phi tuyến ở 5.3, ① thống nhất 1684 là "lần xuất bản đầu", ghi h = 1 cho cát tuyến ở 1.2, ghi đơn vị cho thanh trượt và bảng đối đầu (nghìn won·vạn won·won), giải thích phán đoán "cả hai đều lỗ" của đối đầu nhà máy bánh.
- v1.3 (2026-11-14): Phản ánh ba hình bìa (mục lục·Tập 1·Tập 2).
- v1.2 (2026-11-14): Áp dụng kỹ năng phòng thí nghiệm v1.14 — mã màu 8-2 (nền trắng·nền -soft·màu nhân vật), quy tắc nút, lưới canvas và màu con dấu, bản mô-đun chỉ mục tri thức v1.14, chỉ dẫn bìa đổi thành câu mùa v1.14.
- v1.1 (2026-11-14): Phản ánh đánh giá persona — nền trắng, phân tán vị trí đáp án quiz, nút góc nhìn 3D và phím mũi tên, thanh trượt điểm Jacobian, khái quát hóa việc né theo hướng vectơ riêng âm cho đối đầu yên ngựa, bổ sung nguồn cho hộp AI tạo sinh, ghi số bước trong tóm tắt số của Tập 2, hướng dẫn thứ tự cho người mới·trực giác một dòng, chú thích cách khớp kích thước tiết diện, lưới thẻ di động, hộp thực hành (momentum·Adam·lịch tốc độ học), hướng dẫn giảng viên, ẩn huy hiệu bìa thay thế.

## Số liệu chính Tập 3 (mô hình minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| Mẫu (x, y, z): tính hộp (ra − vào) ÷ thể tích · công thức ∇·F | 3.00 · 3 |
| Dòng nhanh dần (x, 0, 0): mũi tên song song nhưng vẫn phân kỳ | 1.00 |
| Xoáy (−y, x, 0): tốc độ cánh quạt trục z · độ xoáy | 1.00 · (0, 0, 2) |
| Thể tích hộp mực, 0.5 giây sau nguồn | 4.48 lần = e^(3 × 0.5) |
| Laplacian: bát · vòm · yên ngựa x² + y² − 2z² | 6 · −6 · 0 |
| Số đáp án đúng đối đầu: ruồi giấm (tính độ xoáy) · AbaBot (nhìn hình dạng) | 4/4 · 2/4 |

## Số liệu chính Bước đầu tiên tối ưu hóa (ví dụ minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| ① Nhà máy bánh (giá 20 nghìn won): sản lượng tối ưu · lợi nhuận | 10 mẻ · 40,000 won (15 mẻ thì −60,000 won) |
| ① Điểm ngừng sản xuất (AVC thấp nhất) · điểm hòa vốn (ATC thấp nhất) | 8.75 · 15.85 (nghìn won) |
| ① Tổng lợi nhuận ba ngày đối đầu: ruồi giấm (MR = MC + ngừng) · AbaBot (MR = MC, luôn mở) | −36.8 · −49.3 (ngày 3: −60.0 vs −72.6) |
| ② Nhà máy (4 máy): số người · sản lượng · lợi nhuận | 16 người · 16 tấn · 400,000 won |
| ② Chi phí tối thiểu cho 16 tấn · λ = chi phí biên | 113.14 · 7.07 (khớp với chi phí thêm 1 tấn) |
| ② Sai số xác thực đối đầu: số hạng bậc nhất · AbaBot (x₂²) · ruồi giấm (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Planning document: `plan/optimization_first_step_outline_v3.md`, cover prompts: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 坐标轴上的碗——用 3D 地图看模型最优化

以坐标轴表示权重、以高度表示误差的 3D 地图，是观看模型优化的研究室解说。也包含为初学微分者准备的入门三篇**「优化入门」**（⓪ 人工智能模型中的优化 → ① 你喜欢微分吗？ → ② 从工厂到人工智能）。遵循研究室技能 ai-lab-explainer v1.14（"白天的研究室"，白色背景）。由博士、助手小哈鲁、果蝇研究员、算盘宝与实习生西娅、茉雅主持。

- 网站：https://adminmrobo.github.io/optimization_3d_map/index.zh.html
- 作者 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 顶部"微分刚入门？→ 优化入门"横幅与难度表情（小哈鲁表情四级：散步·上坡·登山·攀岩），其下是碗形第1–3篇。六张卡片均附预览图与难度徽章。 | — |
| 优化入门 ⓪（导入） | `first_step_0.html` | 人工智能模型中的优化 — 0.1 计算一个神经元，0.2 反复学习仪表盘，0.3 训练与验证成绩单，0.4 在工厂 B 重新调整（转向）→ 以"修正方向由谁告诉我们？"连接到 ① 篇 | — |
| 优化入门 ①（入门） | `first_step_1.html` | 你喜欢微分吗？ — 序幕 → 热身（斜率复习）→ 第1章 为什么用（瞬时变化、边际、斜率为 0、偏微分/全微分）→ 第2章 历史（年表、极限、边际革命）→ 第3章 面包工厂（收入、成本、利润，MR = MC，停业点） | 烤得越多利润越高吗？→ 果蝇胜 (F) |
| 优化入门 ②（入门） | `first_step_2.html` | 第4章 工厂（多雇一人，拉格朗日与 λ = 边际成本，欧拉定理，微分方程）→ 第5章 人工智能（梯度下降与小游戏"把球放进碗里"，链式法则与反向传播，特征工程的非线性 vs 交互，正则项）→ 尾声（时间与成本见制造业篇） | 只加平方项就够了吗？→ 果蝇胜 (F) |
| 第1篇 数学篇 | `1_math_map.html` | ① 切面与一步 ② 梯度与法线（旗杆与影子） ③ 海森矩阵、特征值与步长极限 ④ 鞍点（薯片） ⑤ 雅可比与反向传播 ⑥ 沿围栏行走（拉格朗日乘数，影子价格） | 梯度为 0 就是谷底吗？→ 果蝇胜 (F) |
| 第2篇 实验室篇 | `2_experiment_lab.html` | ① 批量大小（三球赛跑） ② 学习率的极限 ③ 有 4,416 个权重的神经网络剖面 ④ Epoch 与过拟合 | 小批量还是全批量？→ 有条件 (C) |
| 第3篇 箭头场篇（入门） | `3_arrow_field.html` | 在真正的 x·y·z 三维空间中：① 偏导数（温度计） ② 梯度（指南针·等值面） ③ 散度（网格盒·颜料） ④ 旋度（风车） ⑤ 拉普拉斯算子（六个邻居） | 只看外形能知道风车是否在转吗？→ 果蝇胜 (F) |

七个页面均为白底单一 HTML 文件（外部请求仅一个字体）。3D 用 Canvas 2D 直接绘制，可拖动或用视角按钮与方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献导出包（`#export`）。

## 语言

本系列提供韩语原文与六种外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权

- matharium 信息图四张（曲面薯片的几何、向量微分算子、纳布拉（Del）算子——第3篇的基础，梯度·雅可比·海森矩阵）、matheorems 视频（图形曲面的雅可比与法线）、Machine Learning from Scratch 第39集·第43集（Facebook 短视频）——均为用户提供的资料。原始图片、视频与代码未放入本仓库，3D 与图形均为新绘制。
- 第39集·第43集说明文字中的数字，经运行视频中的代码确认可复现（第2篇定理的验证框）。页面中的实验是用相同思路新写的代码，因此数字略有不同。
- 论文：Dauphin 等（2014）、Li 等（2018）、Rumelhart·Hinton·Williams（1986）、Goodfellow·Bengio·Courville（2016）、Goyal 等（2017）、He 等（2016）、Ioffe·Szegedy（2015）、Polyak（1964）、Kingma·Ba（2015）、Song·Ermon（2019）、Gonzalez·Woods（2018）、Knott（1911）。入门篇：Leibniz（1684）、Bussotti（2003）、Lemaréchal（2012）、Hoerl·Kennard（1970）、Flux（1894）·HET website、微积分历史资料（Il Giardino di Archimede、Wikipedia）。
- 用户提供资料（信息图·视频）的原帖地址与发布日期尚未收到，故标注为"未确认"。
- 角色名称、设定与插图未经版权持有人安尚善许可，不得使用。

## 文件夹

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

重新生成：`python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主要数值（说明用模型，固定随机种子）

| 实验 | 数值 |
|---|---|
| 一个神经元碗底 (w, b)、误差 | (2.00, 1.01), 1.037 |
| 海森矩阵特征值 · 学习率极限 2/λmax | 1.99 · 5.99 · 0.334 |
| 看完 1,000 张卡后的误差：全批量 / 批量 10 | 8.020 / 1.068 |
| 100 步后的误差：全批量 / 批量 100 / 批量 10 | 1.037 / 1.039 / 1.068 |
| 鞍点对决停下处的误差：果蝇 / 算盘宝 | 0.000 / 1.000 |
| 神经网络（4·64·64·1，4,416 个权重）20 epoch 验证误差：η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 过拟合（训练 40 个）：验证误差最低轮数 · 1,500 轮后的训练 / 验证 | 5 · 0.0002 / 0.243 |

## 封面

三个页面均附有封面图（`img/`，WebP 1600·960）。原始 PNG 位于 `img/src/`，提示词见 `COVER_PROMPTS_optimization_3d_map.md`。

## 修改记录

- v2.8 (2026-11-22)：在碗 1–3 篇中加入"AI 判断角落——能直接相信这个答案吗？"（对决后、总结前，顶部目录加入"AI 判断"）。一个为说明设计的 AI 回答含三处错误论断 → 先自行判断 → 折叠框中给出博士的判定与依据数字。第1篇：学习率 0.5（极限 2 ÷ 5.99 ≈ 0.334，倍率约 −2.0）·斜率 0 = 谷底？·负特征值。第2篇：只看训练误差选最终模型（早停）·大批量必定更好？·"通常是 0.1"。第3篇：(y, x, 0) 风车·沙盒散度 1？（实际为 3）·圆柱角度斜率不变？（需除以距离）。
- v2.7 (2026-11-22)：在碗 1–3 篇中应用研究室扩展第 2 次——因公式较多，采用"先用语言、再用数字一次、公式折叠"。① 第1篇 ②~⑥ 与第3篇 ①~⑥ 的公式句子改用语言重写，原公式放入「用公式看（不懂也没关系）」折叠框（第1篇②切线·外积、③海森矩阵对称·牛顿、④双曲抛物面、⑤雅可比、⑥拉格朗日条件·影子价格、对决地形；第3篇⑥三种坐标系梯度等）。② 12 个橙色「不擅长数学的助手替你提问」框（第1篇 ①~⑥、第3篇 ①·③·④·⑤·⑥）——助手提问 → 先用语言 → 学校数学单元 → 用数字试算一次（编号步骤）→ 公式碎片表（折叠）→ 助手总结。数字全部重新计算确认（如步长 0.25·0.75·1.1 的倍率 0.5·−0.5·−1.2，圆上 x + y 最大 1.414·λ 0.707，沙盒 0.024 ÷ 0.008 = 3）。③ 30 秒复习（第1篇斜率·偏导，第3篇 ∇·∂），第2篇 3 行框加上"不懂公式也没关系"。④ 实验标签改为韩文说明（"∂f/∂u" → "u 方向斜率"，"λ₁" → "弯曲 1 (λ₁)"，"6 × (平均 − 中心) ÷ h² ≈ ∇²f" → "邻居平均算出的值"），∇ 表与第3篇标签改为先写名称。⑤ 行距 1.8。测验题数与知识索引节点数不变。
- v2.6 (2026-11-22)：反映人物复核的补充任务 1–5——② 总结表改为"先用语言"、公式移到后面；小游戏规则、尾声 Σ、欧拉–拉格朗日前加一句语言说明；5.4 凸性·4.2 等量线/等成本线的解释；「为什么用这个方法」框在手机（760px 以下）上默认折叠；两处业务框（① 3.3 淡季开工线，② 4.2 产量已定的报价）。⓪ 像素风封面 fs_cover_00 已应用（对话气泡"每次往哪边修改？"为 HTML 文字）。
- v2.5 (2026-11-22)：第一步 ⓪(v1.2)·①(v1.6)·②(v1.4) 套用实验室扩展（ai-lab-extend）——标题后加「第一次来的朋友——用三行看这一页」（是什么·为什么·用在哪里 + 缩写与符号解释），含公式的 20 个步骤加「为什么用这种方法」和「替不擅长数学的助手问一问」（中学数学单元、式子分解表、验算过的数字示例），20 处步骤对话（包括博士追问算盘宝草率的结论）。文案汇集于 `build/extend_data.py` → `build/extend.json`，由 `build.js` 嵌入。全系列将区块单位词与阶梯表达改为阶段·位置·项目（包括知识索引模块 kgx.js 文案），「从下往上穿过」→「从下方爬升并越过」。② 底部链接名改为「或许……你喜欢微分吗？」。
- v2.4 (2026-11-19)：第一步 ⓪(v1.1)·① 吸收角色评审——⓪ 参数规模改为「数千亿个以上」，0.2 计算行改为口语（「把 w 调高/调低」），∂ 式折叠为「以公式查看」，学习率·交叉熵·分布偏移·误报的解释，0.3 成绩单加入误报行和「用验证挑出的分数是乐观的」一句，人物标签，与排版无关的图标题。①(v1.5) 开头加 ⓪ 一句话摘要。LECTURE_GUIDE 改为入门 3 课时（⓪ 课时表·测验答案表），新增 ⓪ 封面说明 fs_cover_00。
- v2.3 (2026-11-18)：第一步 ① 的 0 章导论（0.1~0.4）拆出，新增导论篇 **⓪ 人工智能模型中的优化**（`first_step_0.html`、`build/p6.src.html`、知识索引 kg_6·refs_6·meta_6）。①(v1.4) 标题改为「或许……你喜欢微分吗？」，从序言开始，②标题整理为「从工厂到人工智能」。系列名称为「优化第一步」。目录新增 ⓪ 卡片（训练误差地图与学习路径预览，散步）。
- v2.1 (2026-11-18)：第一步 ② 5.1 新增小游戏「用一个步长把球放进碗底」——θ ← θ − η∇L 一行公式的四个版本：1 圆碗（L = w₁² + w₂²，10 步，距离乘以 (1 − 2η)——η = 0.5 一步到位，η > 1 会弹出），2 扁碗（0.5w₁² + 4w₂²，25 步，陡峭方向决定 η < 0.25，平缓方向决定步数，最少 14 步），3 雾（同一碗，隐藏碗与洞，脚下显示 −∇L 箭头与损失，途中可改 η），4 动量球（0.5w₁² + 12.5w₂²，20 步，β = 0 不可行，η = 0.06·β = 0.7 时 11 步）。三星评级（最多 12 颗，保存在浏览器），每次判定都有夏天·莫雅·博士解说，每步记录算式。测验 1 题（陡峭方向决定步长上限），code/check_game51.js 验算，LECTURE_GUIDE 更新答案表。
- v2.0 (2026-11-18)：第 3 篇(v1.2) 新增 ⑥「自弯曲的坐标——柱坐标与球坐标中的 ∇」，系列最高难度「地狱关」，夏天 E21 瀑布泪（img/diff_haru_5.webp）。3D 实验——切换直角、柱、球坐标，∇V 箭头不变（夹角 0°），只有单位向量与分量改变，漏掉倍率的箭头（橙色虚线）会因角度偏离。弧长 r·Δθ 实验，倍率 (1, r, 1)·(1, r, r sin θ)，记号注意（θ：柱坐标为方位角，球坐标为极角，各书 θ·φ 不同），r = 0·sin θ = 0 假设，连接特征缩放·自然梯度，测验 2 题，来源 [6] @matheorems（仅参考结构，重新绘制）。目录：第 3 篇卡片加地狱徽章，难度说明加一句地狱。code/check_numbers3.js 新增 ⑥ 验算。
- v1.9 (2026-11-16)：第 1 篇(v1.5) 新增 ⑥「沿着围栏走——拉格朗日乘子」——3D 曲面上的圆形约束曲线（红色）与最优点，俯视等高线中 ∇f·∇g 夹角实验（弯曲的土地 / 示例 f = x + y），两个候选点（最大·最小）与 ∇g ≠ 0 假设，n + 1 个方程，λ = 影子价格（放宽围栏时 df*/dc = λ），记号注意（区别于 ③ 的特征值 λ），测验 2 题，来源 [19] matharium「Lagrange Multipliers」（仅参考结构，重新绘制）。第一步 ② 4.2·5.4 与第 1 篇 ⑥ 衔接。code/check_numbers.js 新增 ⑥ 验算。
- v1.8.2 (2026-11-16)：第一步 ①·② 卡片预览更换为与第 1~3 篇相同的 3D 地图——① 山丘曲面的切线与斜率为 0 的山顶，② 生产量曲面 Q = 2√(LK) 上 4 台机器的截面与 L = 16 人。
- v1.8.1 (2026-11-16)：难度徽章重新分配——碗第 1 篇上坡、第 2 篇登山、第 3 篇攀岩（篇号越大越难）。删除第 3 篇卡片上的「入门」标注。
- v1.8 (2026-11-16)：第一步名称改为「优化第一步——从微分开始」。第一步 ① v1.3——新增 0 章导论：0.1 神经网络大图与单个神经元（0.2·0.5·0.43 → 0.608，信息图仅参考顺序，重新绘制），0.2 电池电芯不良神经元的反复学习仪表盘（3D 误差地图上的路径，训练与验证误差，每步的梯度与修改量），0.3 多方面成绩单（验证最低 16 步 vs 300 步——训练误差低但漏掉 1 个不良品），0.4 枢轴 = 回头重新调整（工厂 B：照旧·从头·接着修改），测验 3 题，来源 [10]·[11]。梯度复习改为「热身运动」。目录：第一步两张卡片加预览图，五张卡片都加夏天表情难度徽章（img/diff_haru_1~4.webp，fruitfly-lab-expressions E01·E09·E20·E24）。
- v1.7 (2026-11-16)：反映梯度·雅可比·海森矩阵——第 1 篇(v1.4) 总结加入三者对比表与「连接三者的线」（转置·海森 = 梯度的雅可比，正定判定，记号），③ 海森矩阵对称（克莱罗·施瓦茨）、海森与西尔维斯特·牛顿法及「牛顿一步」按钮（鞍点也会停下）、测验 1 题，⑤ JVP·VJP，② ∇ 框加 ∇² 记号注意，来源 [14]~[18]。第 3 篇(v1.1) 拉普拉斯算子位置记号注意，第一步 ②(v1.2) 5.3 → 海森桥接。知识索引新增 6 条主张，修正损坏来源的作者名（Wikipedia）。
- v1.6.3 (2026-11-16)：ahnboat.xyz 卡片改为通过目录（index.html）打开。第一步 ① v1.2——3.1 之后加「卖得很多，为什么剩下的钱反而变少？」场景（夏天·莫雅·Haru → 算盘宝「要选出赚得最多的那几批！」），3.1 加「成本增长快于收入则利润减少」的说明，把对决改为「亏损的日子还开门吗？」（停业点），与算盘宝的领悟衔接。
- v1.6.2 (2026-11-16)：优化第一步 ①·② 角色评审修正（两页 v1.1）——尾声中的「欧拉方程」更正为变分法的欧拉–拉格朗日方程·最优控制的最大值原理，并加入「欧拉三次」区分说明，5.1 学习率 0.95·0.5 判定文字修正，5.4 明确 λ 与围栏半径 c 的对应，4.4 梯度下降 = 无惯性的滑动，5.1 修正原因为「没有一次求出梯度为 0 的公式」，5.3 非线性句子润色，① 统一 1684 年为「首次出版」，1.2 明确割线间距 h = 1，滑块与对决表的单位标注（千元·万元·元），面包工厂对决「双方亏损」判定的解说。
- v1.3 (2026-11-14)：反映封面三张图（目录·第 1 篇·第 2 篇）。
- v1.2 (2026-11-14)：实验室技能 v1.14 套用——8-2 颜色令牌（白底·-soft 填充·角色色），按钮规则，画布网格与印章颜色，知识索引模块 v1.14 版，封面说明改为 v1.14 季节语句。
- v1.1 (2026-11-14)：反映角色评审——白底，测验答案位置分散，3D 视角按钮与方向键，鞍点滑块，鞍点对决的侧身闪避推广为负特征向量方向，生成式 AI 框补充来源，第 2 篇数字摘要标注步数，初学者阅读顺序说明与一句话直觉，单元尺寸适配方式注释，移动端卡片网格，实务框（动量·Adam·学习率计划），讲师用指南，替代封面徽章隐藏。

## 第 3 篇主要数值（说明用模型）

| 实验 | 数值 |
|---|---|
| 源 (x, y, z)：盒子计数（流出 − 流入）÷ 体积 · 公式 ∇·F | 3.00 · 3 |
| 加速流 (x, 0, 0)：箭头平行也会发散 | 1.00 |
| 漩涡 (−y, x, 0)：z 轴风车速度 · 旋度 | 1.00 · (0, 0, 2) |
| 从源头 0.5 秒后的颜料盒体积 | 4.48 倍 = e^(3 × 0.5) |
| 拉普拉斯算子：碗 · 圆顶 · 鞍面 x² + y² − 2z² | 6 · −6 · 0 |
| 对决猜对次数：果蝇（计算旋度）· 算盘宝（看外形） | 4/4 · 2/4 |

## 优化第一步主要数值（说明用示例值）

| 实验 | 数值 |
|---|---|
| ① 面包工厂（价格 2 万元）：最优产量 · 利润 | 10 批 · 4 万元（15 批则 −6 万元） |
| ① 停业点（AVC 最低）· 盈亏平衡点（ATC 最低） | 8.75 · 15.85（千元） |
| ① 对决三天利润合计：果蝇（MR = MC + 停业）· 算盘宝（MR = MC，总是开门） | −36.8 · −49.3（第 3 天 −60.0 vs −72.6） |
| ② 工厂（4 台机器）：人数 · 产量 · 利润 | 16 人 · 16 吨 · 40 万元 |
| ② 16 吨的最小成本 · λ = 边际成本 | 113.14 · 7.07（与多 1 吨的成本一致） |
| ② 对决验证误差：一次项 · 算盘宝（x₂²）· 果蝇（x₁·x₂） | 2.228 · 1.209 · 0.094 |

计划文档：`plan/最优化第一步_构成方案_v3.md`，封面说明：`plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="en"></a>

# Bowls on Coordinate Axes — Model Optimization on a 3D Map

A lab commentary on model optimization on a 3D map with weights on the coordinate axes and error as height. It also includes the introductory three-part series **"First steps in optimization"** (⓪ Optimization in AI models → ① Do you like derivatives? → ② From the factory to AI) for people new to derivatives. It follows the ai-lab-explainer skill v1.14 ("Daytime lab", white background). The Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot, with interns Sia and Moa, guide the way.

- Site: https://adminmrobo.github.io/optimization_3d_map/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | At the top, the band "New to derivatives? → First steps in optimization" and the difficulty faces (Haru's expressions in four levels: stroll, uphill, mountain climb, rock climb), then Parts 1–3 of the bowl. All six cards have preview pictures and difficulty badges. | — |
| First steps ⓪ (intro) | `first_step_0.html` | Optimization in AI models — 0.1 computing one neuron, 0.2 the repeat-learning dashboard, 0.3 the training/validation report card, 0.4 re-planning (pivoting) at Factory B → connects to ① with "Who tells us which way to fix it?" | — |
| First steps ① (intro) | `first_step_1.html` | Do you like derivatives? — prologue → warm-up (slope review) → Chapter 1 why use them (instantaneous change, marginal, zero slope, partial/total derivatives) → Chapter 2 history (timeline, limits, the marginal revolution) → Chapter 3 bakery (revenue, cost, profit, MR = MC, shutdown point) | Is baking more always more profit? → Fruit Fly wins (F) |
| First steps ② (intro) | `first_step_2.html` | Chapter 4 factory (one more worker, Lagrangians and λ = marginal cost, Euler's theorem, differential equations) → Chapter 5 AI (gradient descent and the mini game "put the ball in the bowl", the chain rule and backpropagation, feature engineering nonlinearity vs interaction, regularization) → epilogue (time and cost are in the manufacturing part) | Will just adding squared terms do? → Fruit Fly wins (F) |
| Part 1 · Math | `1_math_map.html` | ① Cross-section and one step ② Gradient and normal (flagpole and shadow) ③ Hessian, eigenvalues and step-size limits ④ Saddle point (potato chip) ⑤ Jacobian and backpropagation ⑥ Walking along a fence (Lagrange multipliers, shadow prices) | Is zero slope always the bottom? → Fruit Fly wins (F) |
| Part 2 · Lab | `2_experiment_lab.html` | ① Batch size (the three-ball race) ② Limits of the learning rate ③ Cross-section of a neural network with 4,416 weights ④ Epochs and overfitting | Small batches or full batch? → Conditional (C) |
| Part 3 · Arrow field (intro) | `3_arrow_field.html` | In a real x·y·z three-axis space: ① partial derivatives (thermometer) ② gradient (compass and level surfaces) ③ divergence (net box, ink) ④ curl (pinwheel) ⑤ Laplacian (six neighbours) | Can you tell from appearance whether the pinwheel spins? → Fruit Fly wins (F) |

All seven pages are single HTML files on a white background (one external request for the font). The 3D is drawn directly with Canvas 2D; drag it or use the view buttons and arrow keys to rotate. At the end of the page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it moves you to that language version. Opening a translated address just opens it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and copyright

- Four matharium infographics (geometry of a curved potato chip, vector calculus operators, the nabla (Del) operator — the basis for Part 3; gradient, Jacobian, Hessian), a matheorems video (Jacobian and normal of a graph surface), and Machine Learning from Scratch episodes 39 and 43 (Facebook Reels) — these are materials provided by the user. The original drawings, videos and code are not included in this repository; the 3D and graphs were all newly drawn.
- The numbers in the descriptions of episodes 39 and 43 were checked by copying and running the code from the videos and confirming they reproduce exactly (the verification box in the Part 2 section). The experiments on the page are code newly written with the same ideas, so the numbers differ slightly.
- Papers: Dauphin et al. (2014), Li et al. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal et al. (2017), He et al. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). First-steps section: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894)·HET website, calculus history sources (Il Giardino di Archimede, Wikipedia).
- For the user-provided materials (infographics and videos), the original post URLs and dates have not yet been received, so they are recorded as "unconfirmed."
- Character names, settings and drawings may not be used without permission from the copyright holder, Ahn Sangsun.

## Folder

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

To rebuild: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Key figures (explanatory model, fixed seed)

| Experiment | Value |
|---|---|
| Bottom of a single-neuron bowl (w, b), error | (2.00, 1.01), 1.037 |
| Hessian eigenvalue · learning-rate limit 2/λmax | 1.99 · 5.99 · 0.334 |
| Error after seeing 1,000 cards: full batch / batch of 10 | 8.020 / 1.068 |
| Error after 100 steps: full batch / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Error where the saddle showdown stopped: Fruit Fly / AbaBot | 0.000 / 1.000 |
| Validation error after 20 epochs for the neural network (4·64·64·1, 4,416 weights): η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Overfitting (40 training samples): epoch of lowest validation · training / validation after 1,500 epochs | 5 · 0.0002 / 0.243 |

## Covers

All three pages have cover pictures (`img/`, WebP 1600·960). The original PNGs are in `img/src/`, and the prompts are in `COVER_PROMPTS_optimization_3d_map.md`.

## Changes

- v2.8 (2026-11-22): Added an "AI judgment corner — can you take this answer at face value?" to Parts 1–3 of the bowl (after the showdown, before the summary; "AI judgment" added to the top contents). One AI answer staged for explanation with three false claims → judge it yourself first → the Doctor's verdict and the numbers behind it in a collapsible box. Part 1: learning rate 0.5 (limit 2 ÷ 5.99 ≈ 0.334, factor about −2.0) · zero slope = bottom? · negative eigenvalue. Part 2: choosing the final model from training error alone (early stopping) · is a large batch always best? · "usually 0.1". Part 3: (y, x, 0) pinwheel · sphere divergence 1? (actually 3) · is the angle-only slope in cylindrical coordinates unchanged? (divide by distance).
- v2.7 (2026-11-22): Second round of lab expansion applied to bowl parts 1–3 — following feedback that there are too many formulas, "plain words first, numbers once, formulas collapsed." ① Rewrote the formula sentences in parts 1 ②–⑥ and 3 ①–⑥ in plain words, with the original formulas in a collapsible box "In formulas (you don't need to know this)" (Part 1 ②: tangent and cross product; ③: Hessian symmetry and Newton; ④: hyperbolic paraboloid; ⑤: Jacobian; ⑥: Lagrange conditions and shadow price; Showdown landscape / Part 3 ⑥: gradients in three coordinate systems, etc.). ② Added 12 orange "Ask the assistant, who struggles with math formulas" boxes (Part 1 ①–⑥, Part 3 ①·③·④·⑤·⑥): assistant's question → plain words first → school math unit → try it once with numbers (numbered steps) → table of formula pieces (collapsed) → assistant's summary. All numbers recalculated for verification (e.g., step size 0.25·0.75·1.1 multipliers 0.5·−0.5·−1.2, max of x + y on the circle 1.414, λ 0.707, sample box 0.024 ÷ 0.008 = 3). ③ 30-second review (Part 1 slope and partial derivatives, Part 3 ∇ and ∂), and added "you don't need to know formulas" to the Part 2 three-line box. ④ Translated experiment display names into plain words ("∂f/∂u" → "slope in the u direction", "λ₁" → "bend 1 (λ₁)", "6 × (average − center) ÷ h² ≈ ∇²f" → "value measured from neighbor averages"), with the ∇ table and Part 3 tags leading with names. ⑤ Line spacing 1.8. Number of quiz questions and knowledge-index nodes unchanged.
- v2.6 (2026-11-22): Reflected follow-up tasks 1–5 from the persona re-review — ② summary table now puts "in words" first and formulas after, a one-line plain explanation before the mini-game rules and the epilogue's Σ and Euler–Lagrange, a worked explanation of 5.4 convexity and 4.2 isoquant/isocost, the "why this method?" box starts collapsed on phones (760px and below), and two business boxes (① 3.3 running the line in the off-season, ② 4.2 a quote where the delivery quantity is fixed). ⓪ Pixel-style cover fs_cover_00 applied (the speech bubble "which way do you fix it each time?" is HTML text).
- v2.5 (2026-11-22): First Steps ⓪ (v1.2), ① (v1.6), and ② (v1.4) get the lab extension (ai-lab-extend). After the header, a "First time here? This page in 3 lines" block (what, why, use, plus abbreviation and symbol key). At 20 steps that involve formulas, a "Why this method?" block and a "Ask the assistant who struggles with math" block (school-math unit, formula-piece table, worked numbers checked). 20 step dialogues, including a Doctor question that checks AbaBot's hasty conclusion. Lab-extension copy is gathered in `build/extend_data.py` → `build/extend.json`, which `build.js` injects. Across the series, unit terms for sections are changed to stage, position, and item (including text in the knowledge-index module kgx.js), and "climbing up through the bottom" becomes "coming up from below and passing over the top." The ② bottom link is renamed to "Wait… do you like derivatives?"
- v2.4 (2026-11-19): First Steps ⓪ (v1.1) and ① get the persona review. ⓪: the parameter scale is corrected to "hundreds of billions or more"; the 0.2 calculation line is recast as words ("raise w / lower w") with the ∂ formula folded under "view the formula"; learning rate, cross-entropy, distribution shift, and false-alarm explanations added; the 0.3 scorecard gets a false-alarm row and a line saying a score chosen by validation is optimistic; a character band is added; and the figure caption no longer depends on layout. ①(v1.5): a one-line ⓪ summary at the top. LECTURE_GUIDE becomes the three-session intro guide (⓪ session table and quiz answer key), and the ⓪ cover-direction text fs_cover_00 is added.
- v2.3 (2026-11-18): The 0.1–0.4 introduction is split out of First Steps ① (the 0th chapter) into the new prelude **⓪ Optimization in AI Models** (`first_step_0.html`, `build/p6.src.html`, knowledge index kg_6, refs_6, meta_6). ① (v1.4) is retitled "Wait… do you like derivatives?" and starts at the prologue; ② is retitled "From the factory to AI." The series name becomes "First Steps in Optimization." The index gets a ⓪ card (training-error map and learning-path preview, a walk-through).
- v2.1 (2026-11-18): A mini game, "Get the ball to the bowl's bottom with one step size," is added to First Steps ② section 5.1, built on θ ← θ − η∇L in four panels: 1 round bowl (L = w₁² + w₂², 10 steps, distance shrinks by (1 − 2η) per step; η = 0.5 arrives in one, η > 1 bounces out); 2 elongated bowl (0.5w₁² + 4w₂², 25 steps, the steep axis sets η < 0.25 and the gentle axis sets the step count, best 14 steps); 3 fog (same bowl with the bowl and hole hidden, only a −∇L arrow at the feet and the loss, η can be changed mid-walk); 4 momentum ball (0.5w₁² + 12.5w₂², 20 steps, impossible with β = 0, 11 steps at η = 0.06 and β = 0.7). Three star levels (up to 12, saved in the browser), with a Haru, Moa, and Doctor commentary on each verdict and the formula logged at each step. Quiz of one question (the steep axis sets the step-size limit), verified by code/check_game51.js, and the LECTURE_GUIDE answer key is updated.
- v2.0 (2026-11-18): Volume 3 (v1.2) gets ⑥ "Self-bending coordinates — ∇ on cylinders and spheres," the series' hardest, "hell-gate" level, with Haru as E21 Waterfall Tears (img/diff_haru_5.webp). 3D experiment: switch between Cartesian, cylindrical, and spherical and the ∇V arrow stays the same (0° difference), only the unit vectors and components change; a dashed orange arrow that forgets the scale factor tilts at the wrong angle. Arc-length experiment r·Δθ, scale factors (1, r, 1) and (1, r, r sin θ), notation warning (θ is the azimuth on cylinders and the polar angle on spheres; books swap θ and φ), the r = 0 and sin θ = 0 assumptions, and links to feature scaling and natural gradient. Quiz of two questions, source [6] @matheorems (structure only, drawn new). Index: the Volume 3 card gets a hell-gate badge, and the difficulty text gets a hell-gate line. code/check_numbers3.js adds the ⑥ check.
- v1.9 (2026-11-16): Volume 1 (v1.5) gets ⑥ "Walking along the fence — Lagrange multipliers." On a 3D surface, a circular constraint curve (red) and the optimum; from a top-down contour map, a ∇f·∇g angle experiment (uneven ground / example f = x + y); two candidates (max and min) and the ∇g ≠ 0 assumption; the n + 1 equations; the experiment λ = shadow price (widening the fence gives df*/dc = λ); a notation warning (distinct from the eigenvalue λ in ③); quiz of two questions; source [19] matharium "Lagrange Multipliers" (structure only, drawn new). First Steps ② 4.2 and 5.4 link to Volume 1 ⑥. code/check_numbers.js adds the ⑥ check.
- v1.8.2 (2026-11-16): The First Steps ① and ② card previews are replaced with the same 3D maps as volumes 1–3. ①: the tangent on a hill surface and the top where the slope is 0. ②: the cross-section of four machines on the production surface Q = 2√(LK), with L = 16 people.
- v1.8.1 (2026-11-16): Difficulty badges are reassigned: bowl volume 1 uphill, volume 2 mountain climbing, volume 3 rock face (the higher the volume number, the harder). The "Intro" label on the volume 3 card is removed.
- v1.8 (2026-11-16): The First Steps title becomes "First Steps in Optimization — Starting from Derivatives." First Steps ① v1.3: a new 0th chapter. 0.1 the big picture of a neural network and a single neuron (0.2·0.5·0.43 → 0.608; the infographic gives only the order, redrawn new). 0.2 a repeated-learning dashboard for a faulty battery-cell neuron (path over a 3D error map, training and validation error, slope and correction per step). 0.3 multi-aspect scorecard (validation minimum at 16 steps vs 300 steps: training error is lower but one defect is missed). 0.4 pivoting = go back and re-plan (factory B: as-is, from scratch, or keep fixing). Three quiz questions, sources [10] and [11]. The gradient review is recast as "warm-up." Index: the two First Steps cards get preview pictures, and all five cards get Haru-expression difficulty badges (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01, E09, E20, E24).
- v1.7 (2026-11-16): Gradient, Jacobian, and Hessian are added. Volume 1 (v1.4) summary gets a comparison table of the three and a "line that ties them together" (transpose, the Hessian as the Jacobian of the gradient, definiteness tests, notation). ③ Hessian symmetry (Clairaut, Schwarz), Hesse and Sylvester, Newton's method with a "Newton step" button (it stops at saddles too), and one quiz question. ⑤ JVP and VJP. ② ∇ box gets a ∇² notation warning. Sources [14]–[18]. Volume 3 (v1.1): a Laplacian notation warning. First Steps ② (v1.2): section 5.3 links to the Hessian. The knowledge index adds six claims, and the broken source author name (Wikipedia) is fixed.
- v1.6.3 (2026-11-16): The ahnboat.xyz card opens the index (index.html). First Steps ① v1.2: after 3.1, a scene "Sales went up, so why is the profit shrinking?" (Sia, Moa, and Haru → AbaBot: "We just need to pick the number of batches with the most profit!"). Section 3.1 gets the line "If costs rise faster than revenue, profit falls." The showdown is changed to "Will we open even on a loss-making day?" (the shutdown point), tying it to AbaBot's realization.
- v1.6.2 (2026-11-16): First Steps ① and ② get the persona-audit fixes (both pages v1.1). The epilogue's "Euler equation" is corrected to the Euler–Lagrange equation of the calculus of variations and the maximum principle of optimal control, with a note on the three different "Eulers." 5.1 learning-rate 0.95 and 0.5 verdict wording is fixed; 5.4 makes the pairing of λ and fence radius c explicit; 4.4 gradient descent is explained as sliding without momentum; 5.1 the reason is fixed to "there is no formula that solves the zero-gradient condition in one step"; 5.3 nonlinearity sentence is tidied; ① unifies 1684 as "first published"; 1.2 states the secant interval h = 1; slider and showdown units are labeled (thousand won, ten thousand won, won); and the bread-factory showdown's "both lose money" verdict is explained.
- v1.3 (2026-11-14): Three cover pictures are applied (index, Volume 1, Volume 2).
- v1.2 (2026-11-14): Lab skill v1.14 applied. 8-2 color tokens (white background, -soft fills, character colors), button rules, canvas grid and stamp colors, the knowledge-index module at v1.14, and the cover directions rewritten with the v1.14 season phrase.
- v1.1 (2026-11-14): Persona audit applied. White background; quiz answer positions spread out; 3D viewpoint buttons and arrow keys; saddle-showdown sidestep generalized to the negative-eigenvector direction; Generative AI box sources strengthened; step count shown in the Volume 2 numeric summary; beginner order guide and one-line intuition; comment on the method for fitting cross-section size; mobile card grid; practical boxes (momentum, Adam, learning-rate schedules); instructor guide; cover badge hidden on the alternate cover.

## Volume 3 key figures (illustrative model)

| Experiment | Value |
|---|---|
| Source (x, y, z): box count (out − in) ÷ volume · formula ∇·F | 3.00 · 3 |
| Accelerating flow (x, 0, 0): divergence even though the arrows are parallel | 1.00 |
| Vortex (−y, x, 0): spin speed on the z-axis windmill · curl | 1.00 · (0, 0, 2) |
| Volume of a dye box, 0.5 s after the source | 4.48× = e^(3 × 0.5) |
| Laplacian: bowl · dome · saddle x² + y² − 2z² | 6 · −6 · 0 |
| Showdown correct: fruit fly (curl calculation) · AbaBot (surface appearance) | 4/4 · 2/4 |

## First Steps in Optimization key figures (illustrative example values)

| Experiment | Value |
|---|---|
| ① Bread factory (price 20,000 won): best output · profit | 10 batches · 40,000 won (at 15 batches, −60,000 won) |
| ① Shutdown point (AVC minimum) · break-even point (ATC minimum) | 8.75 · 15.85 (thousand won) |
| ① Showdown three-day profit total: fruit fly (MR = MC + shutdown) · AbaBot (MR = MC, always open) | −36.8 · −49.3 (day 3 −60.0 vs −72.6) |
| ② Factory (4 machines): number of people · output · profit | 16 people · 16 tons · 400,000 won |
| ② Minimum cost for 16 tons · λ = marginal cost | 113.14 · 7.07 (matches the extra cost of one more ton) |
| ② Showdown validation error: linear term · AbaBot (x₂²) · fruit fly (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Planning document: `plan/optimization_first_step_outline_v3.md`, cover prompts: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="zh"></a>

# 坐标轴上的碗——用 3D 地图看模型最优化

以坐标轴表示权重、以高度表示误差的 3D 地图，是观看模型优化的研究室解说。也包含为初学微分者准备的入门三篇**「优化入门」**（⓪ 人工智能模型中的优化 → ① 你喜欢微分吗？ → ② 从工厂到人工智能）。遵循研究室技能 ai-lab-explainer v1.14（"白天的研究室"，白色背景）。由博士、助手小哈鲁、果蝇研究员、算盘宝与实习生西娅、茉雅主持。

- 网站：https://adminmrobo.github.io/optimization_3d_map/index.zh.html
- 作者 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 顶部"微分刚入门？→ 优化入门"横幅与难度表情（小哈鲁表情四级：散步·上坡·登山·攀岩），其下是碗形第1–3篇。六张卡片均附预览图与难度徽章。 | — |
| 优化入门 ⓪（导入） | `first_step_0.html` | 人工智能模型中的优化 — 0.1 计算一个神经元，0.2 反复学习仪表盘，0.3 训练与验证成绩单，0.4 在工厂 B 重新调整（转向）→ 以"修正方向由谁告诉我们？"连接到 ① 篇 | — |
| 优化入门 ①（入门） | `first_step_1.html` | 你喜欢微分吗？ — 序幕 → 热身（斜率复习）→ 第1章 为什么用（瞬时变化、边际、斜率为 0、偏微分/全微分）→ 第2章 历史（年表、极限、边际革命）→ 第3章 面包工厂（收入、成本、利润，MR = MC，停业点） | 烤得越多利润越高吗？→ 果蝇胜 (F) |
| 优化入门 ②（入门） | `first_step_2.html` | 第4章 工厂（多雇一人，拉格朗日与 λ = 边际成本，欧拉定理，微分方程）→ 第5章 人工智能（梯度下降与小游戏"把球放进碗里"，链式法则与反向传播，特征工程的非线性 vs 交互，正则项）→ 尾声（时间与成本见制造业篇） | 只加平方项就够了吗？→ 果蝇胜 (F) |
| 第1篇 数学篇 | `1_math_map.html` | ① 切面与一步 ② 梯度与法线（旗杆与影子） ③ 海森矩阵、特征值与步长极限 ④ 鞍点（薯片） ⑤ 雅可比与反向传播 ⑥ 沿围栏行走（拉格朗日乘数，影子价格） | 梯度为 0 就是谷底吗？→ 果蝇胜 (F) |
| 第2篇 实验室篇 | `2_experiment_lab.html` | ① 批量大小（三球赛跑） ② 学习率的极限 ③ 有 4,416 个权重的神经网络剖面 ④ Epoch 与过拟合 | 小批量还是全批量？→ 有条件 (C) |
| 第3篇 箭头场篇（入门） | `3_arrow_field.html` | 在真正的 x·y·z 三维空间中：① 偏导数（温度计） ② 梯度（指南针·等值面） ③ 散度（网格盒·颜料） ④ 旋度（风车） ⑤ 拉普拉斯算子（六个邻居） | 只看外形能知道风车是否在转吗？→ 果蝇胜 (F) |

七个页面均为白底单一 HTML 文件（外部请求仅一个字体）。3D 用 Canvas 2D 直接绘制，可拖动或用视角按钮与方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献导出包（`#export`）。

## 语言

本系列提供韩语原文与六种外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权

- matharium 信息图四张（曲面薯片的几何、向量微分算子、纳布拉（Del）算子——第3篇的基础，梯度·雅可比·海森矩阵）、matheorems 视频（图形曲面的雅可比与法线）、Machine Learning from Scratch 第39集·第43集（Facebook 短视频）——均为用户提供的资料。原始图片、视频与代码未放入本仓库，3D 与图形均为新绘制。
- 第39集·第43集说明文字中的数字，经运行视频中的代码确认可复现（第2篇定理的验证框）。页面中的实验是用相同思路新写的代码，因此数字略有不同。
- 论文：Dauphin 等（2014）、Li 等（2018）、Rumelhart·Hinton·Williams（1986）、Goodfellow·Bengio·Courville（2016）、Goyal 等（2017）、He 等（2016）、Ioffe·Szegedy（2015）、Polyak（1964）、Kingma·Ba（2015）、Song·Ermon（2019）、Gonzalez·Woods（2018）、Knott（1911）。入门篇：Leibniz（1684）、Bussotti（2003）、Lemaréchal（2012）、Hoerl·Kennard（1970）、Flux（1894）·HET website、微积分历史资料（Il Giardino di Archimede、Wikipedia）。
- 用户提供资料（信息图·视频）的原帖地址与发布日期尚未收到，故标注为"未确认"。
- 角色名称、设定与插图未经版权持有人安尚善许可，不得使用。

## 文件夹

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

重新生成：`python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主要数值（说明用模型，固定随机种子）

| 实验 | 数值 |
|---|---|
| 一个神经元碗底 (w, b)、误差 | (2.00, 1.01), 1.037 |
| 海森矩阵特征值 · 学习率极限 2/λmax | 1.99 · 5.99 · 0.334 |
| 看完 1,000 张卡后的误差：全批量 / 批量 10 | 8.020 / 1.068 |
| 100 步后的误差：全批量 / 批量 100 / 批量 10 | 1.037 / 1.039 / 1.068 |
| 鞍点对决停下处的误差：果蝇 / 算盘宝 | 0.000 / 1.000 |
| 神经网络（4·64·64·1，4,416 个权重）20 epoch 验证误差：η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 过拟合（训练 40 个）：验证误差最低轮数 · 1,500 轮后的训练 / 验证 | 5 · 0.0002 / 0.243 |

## 封面

三个页面均附有封面图（`img/`，WebP 1600·960）。原始 PNG 位于 `img/src/`，提示词见 `COVER_PROMPTS_optimization_3d_map.md`。

## 修改记录

- v2.8 (2026-11-22)：在碗 1–3 篇中加入"AI 判断角落——能直接相信这个答案吗？"（对决后、总结前，顶部目录加入"AI 判断"）。一个为说明设计的 AI 回答含三处错误论断 → 先自行判断 → 折叠框中给出博士的判定与依据数字。第1篇：学习率 0.5（极限 2 ÷ 5.99 ≈ 0.334，倍率约 −2.0）·斜率 0 = 谷底？·负特征值。第2篇：只看训练误差选最终模型（早停）·大批量必定更好？·"通常是 0.1"。第3篇：(y, x, 0) 风车·沙盒散度 1？（实际为 3）·圆柱角度斜率不变？（需除以距离）。
- v2.7 (2026-11-22)：在碗 1–3 篇中应用研究室扩展第 2 次——因公式较多，采用"先用语言、再用数字一次、公式折叠"。① 第1篇 ②~⑥ 与第3篇 ①~⑥ 的公式句子改用语言重写，原公式放入「用公式看（不懂也没关系）」折叠框（第1篇②切线·外积、③海森矩阵对称·牛顿、④双曲抛物面、⑤雅可比、⑥拉格朗日条件·影子价格、对决地形；第3篇⑥三种坐标系梯度等）。② 12 个橙色「不擅长数学的助手替你提问」框（第1篇 ①~⑥、第3篇 ①·③·④·⑤·⑥）——助手提问 → 先用语言 → 学校数学单元 → 用数字试算一次（编号步骤）→ 公式碎片表（折叠）→ 助手总结。数字全部重新计算确认（如步长 0.25·0.75·1.1 的倍率 0.5·−0.5·−1.2，圆上 x + y 最大 1.414·λ 0.707，沙盒 0.024 ÷ 0.008 = 3）。③ 30 秒复习（第1篇斜率·偏导，第3篇 ∇·∂），第2篇 3 行框加上"不懂公式也没关系"。④ 实验标签改为韩文说明（"∂f/∂u" → "u 方向斜率"，"λ₁" → "弯曲 1 (λ₁)"，"6 × (平均 − 中心) ÷ h² ≈ ∇²f" → "邻居平均算出的值"），∇ 表与第3篇标签改为先写名称。⑤ 行距 1.8。测验题数与知识索引节点数不变。
- v2.6 (2026-11-22)：反映人物复核的补充任务 1–5——② 总结表改为"先用语言"、公式移到后面；小游戏规则、尾声 Σ、欧拉–拉格朗日前加一句语言说明；5.4 凸性·4.2 等量线/等成本线的解释；「为什么用这个方法」框在手机（760px 以下）上默认折叠；两处业务框（① 3.3 淡季开工线，② 4.2 产量已定的报价）。⓪ 像素风封面 fs_cover_00 已应用（对话气泡"每次往哪边修改？"为 HTML 文字）。
- v2.5 (2026-11-22)：第一步 ⓪(v1.2)·①(v1.6)·②(v1.4) 套用实验室扩展（ai-lab-extend）——标题后加「第一次来的朋友——用三行看这一页」（是什么·为什么·用在哪里 + 缩写与符号解释），含公式的 20 个步骤加「为什么用这种方法」和「替不擅长数学的助手问一问」（中学数学单元、式子分解表、验算过的数字示例），20 处步骤对话（包括博士追问算盘宝草率的结论）。文案汇集于 `build/extend_data.py` → `build/extend.json`，由 `build.js` 嵌入。全系列将区块单位词与阶梯表达改为阶段·位置·项目（包括知识索引模块 kgx.js 文案），「从下往上穿过」→「从下方爬升并越过」。② 底部链接名改为「或许……你喜欢微分吗？」。
- v2.4 (2026-11-19)：第一步 ⓪(v1.1)·① 吸收角色评审——⓪ 参数规模改为「数千亿个以上」，0.2 计算行改为口语（「把 w 调高/调低」），∂ 式折叠为「以公式查看」，学习率·交叉熵·分布偏移·误报的解释，0.3 成绩单加入误报行和「用验证挑出的分数是乐观的」一句，人物标签，与排版无关的图标题。①(v1.5) 开头加 ⓪ 一句话摘要。LECTURE_GUIDE 改为入门 3 课时（⓪ 课时表·测验答案表），新增 ⓪ 封面说明 fs_cover_00。
- v2.3 (2026-11-18)：第一步 ① 的 0 章导论（0.1~0.4）拆出，新增导论篇 **⓪ 人工智能模型中的优化**（`first_step_0.html`、`build/p6.src.html`、知识索引 kg_6·refs_6·meta_6）。①(v1.4) 标题改为「或许……你喜欢微分吗？」，从序言开始，②标题整理为「从工厂到人工智能」。系列名称为「优化第一步」。目录新增 ⓪ 卡片（训练误差地图与学习路径预览，散步）。
- v2.1 (2026-11-18)：第一步 ② 5.1 新增小游戏「用一个步长把球放进碗底」——θ ← θ − η∇L 一行公式的四个版本：1 圆碗（L = w₁² + w₂²，10 步，距离乘以 (1 − 2η)——η = 0.5 一步到位，η > 1 会弹出），2 扁碗（0.5w₁² + 4w₂²，25 步，陡峭方向决定 η < 0.25，平缓方向决定步数，最少 14 步），3 雾（同一碗，隐藏碗与洞，脚下显示 −∇L 箭头与损失，途中可改 η），4 动量球（0.5w₁² + 12.5w₂²，20 步，β = 0 不可行，η = 0.06·β = 0.7 时 11 步）。三星评级（最多 12 颗，保存在浏览器），每次判定都有夏天·莫雅·博士解说，每步记录算式。测验 1 题（陡峭方向决定步长上限），code/check_game51.js 验算，LECTURE_GUIDE 更新答案表。
- v2.0 (2026-11-18)：第 3 篇(v1.2) 新增 ⑥「自弯曲的坐标——柱坐标与球坐标中的 ∇」，系列最高难度「地狱关」，夏天 E21 瀑布泪（img/diff_haru_5.webp）。3D 实验——切换直角、柱、球坐标，∇V 箭头不变（夹角 0°），只有单位向量与分量改变，漏掉倍率的箭头（橙色虚线）会因角度偏离。弧长 r·Δθ 实验，倍率 (1, r, 1)·(1, r, r sin θ)，记号注意（θ：柱坐标为方位角，球坐标为极角，各书 θ·φ 不同），r = 0·sin θ = 0 假设，连接特征缩放·自然梯度，测验 2 题，来源 [6] @matheorems（仅参考结构，重新绘制）。目录：第 3 篇卡片加地狱徽章，难度说明加一句地狱。code/check_numbers3.js 新增 ⑥ 验算。
- v1.9 (2026-11-16)：第 1 篇(v1.5) 新增 ⑥「沿着围栏走——拉格朗日乘子」——3D 曲面上的圆形约束曲线（红色）与最优点，俯视等高线中 ∇f·∇g 夹角实验（弯曲的土地 / 示例 f = x + y），两个候选点（最大·最小）与 ∇g ≠ 0 假设，n + 1 个方程，λ = 影子价格（放宽围栏时 df*/dc = λ），记号注意（区别于 ③ 的特征值 λ），测验 2 题，来源 [19] matharium「Lagrange Multipliers」（仅参考结构，重新绘制）。第一步 ② 4.2·5.4 与第 1 篇 ⑥ 衔接。code/check_numbers.js 新增 ⑥ 验算。
- v1.8.2 (2026-11-16)：第一步 ①·② 卡片预览更换为与第 1~3 篇相同的 3D 地图——① 山丘曲面的切线与斜率为 0 的山顶，② 生产量曲面 Q = 2√(LK) 上 4 台机器的截面与 L = 16 人。
- v1.8.1 (2026-11-16)：难度徽章重新分配——碗第 1 篇上坡、第 2 篇登山、第 3 篇攀岩（篇号越大越难）。删除第 3 篇卡片上的「入门」标注。
- v1.8 (2026-11-16)：第一步名称改为「优化第一步——从微分开始」。第一步 ① v1.3——新增 0 章导论：0.1 神经网络大图与单个神经元（0.2·0.5·0.43 → 0.608，信息图仅参考顺序，重新绘制），0.2 电池电芯不良神经元的反复学习仪表盘（3D 误差地图上的路径，训练与验证误差，每步的梯度与修改量），0.3 多方面成绩单（验证最低 16 步 vs 300 步——训练误差低但漏掉 1 个不良品），0.4 枢轴 = 回头重新调整（工厂 B：照旧·从头·接着修改），测验 3 题，来源 [10]·[11]。梯度复习改为「热身运动」。目录：第一步两张卡片加预览图，五张卡片都加夏天表情难度徽章（img/diff_haru_1~4.webp，fruitfly-lab-expressions E01·E09·E20·E24）。
- v1.7 (2026-11-16)：反映梯度·雅可比·海森矩阵——第 1 篇(v1.4) 总结加入三者对比表与「连接三者的线」（转置·海森 = 梯度的雅可比，正定判定，记号），③ 海森矩阵对称（克莱罗·施瓦茨）、海森与西尔维斯特·牛顿法及「牛顿一步」按钮（鞍点也会停下）、测验 1 题，⑤ JVP·VJP，② ∇ 框加 ∇² 记号注意，来源 [14]~[18]。第 3 篇(v1.1) 拉普拉斯算子位置记号注意，第一步 ②(v1.2) 5.3 → 海森桥接。知识索引新增 6 条主张，修正损坏来源的作者名（Wikipedia）。
- v1.6.3 (2026-11-16)：ahnboat.xyz 卡片改为通过目录（index.html）打开。第一步 ① v1.2——3.1 之后加「卖得很多，为什么剩下的钱反而变少？」场景（夏天·莫雅·Haru → 算盘宝「要选出赚得最多的那几批！」），3.1 加「成本增长快于收入则利润减少」的说明，把对决改为「亏损的日子还开门吗？」（停业点），与算盘宝的领悟衔接。
- v1.6.2 (2026-11-16)：优化第一步 ①·② 角色评审修正（两页 v1.1）——尾声中的「欧拉方程」更正为变分法的欧拉–拉格朗日方程·最优控制的最大值原理，并加入「欧拉三次」区分说明，5.1 学习率 0.95·0.5 判定文字修正，5.4 明确 λ 与围栏半径 c 的对应，4.4 梯度下降 = 无惯性的滑动，5.1 修正原因为「没有一次求出梯度为 0 的公式」，5.3 非线性句子润色，① 统一 1684 年为「首次出版」，1.2 明确割线间距 h = 1，滑块与对决表的单位标注（千元·万元·元），面包工厂对决「双方亏损」判定的解说。
- v1.3 (2026-11-14)：反映封面三张图（目录·第 1 篇·第 2 篇）。
- v1.2 (2026-11-14)：实验室技能 v1.14 套用——8-2 颜色令牌（白底·-soft 填充·角色色），按钮规则，画布网格与印章颜色，知识索引模块 v1.14 版，封面说明改为 v1.14 季节语句。
- v1.1 (2026-11-14)：反映角色评审——白底，测验答案位置分散，3D 视角按钮与方向键，鞍点滑块，鞍点对决的侧身闪避推广为负特征向量方向，生成式 AI 框补充来源，第 2 篇数字摘要标注步数，初学者阅读顺序说明与一句话直觉，单元尺寸适配方式注释，移动端卡片网格，实务框（动量·Adam·学习率计划），讲师用指南，替代封面徽章隐藏。

## 第 3 篇主要数值（说明用模型）

| 实验 | 数值 |
|---|---|
| 源 (x, y, z)：盒子计数（流出 − 流入）÷ 体积 · 公式 ∇·F | 3.00 · 3 |
| 加速流 (x, 0, 0)：箭头平行也会发散 | 1.00 |
| 漩涡 (−y, x, 0)：z 轴风车速度 · 旋度 | 1.00 · (0, 0, 2) |
| 从源头 0.5 秒后的颜料盒体积 | 4.48 倍 = e^(3 × 0.5) |
| 拉普拉斯算子：碗 · 圆顶 · 鞍面 x² + y² − 2z² | 6 · −6 · 0 |
| 对决猜对次数：果蝇（计算旋度）· 算盘宝（看外形） | 4/4 · 2/4 |

## 优化第一步主要数值（说明用示例值）

| 实验 | 数值 |
|---|---|
| ① 面包工厂（价格 2 万元）：最优产量 · 利润 | 10 批 · 4 万元（15 批则 −6 万元） |
| ① 停业点（AVC 最低）· 盈亏平衡点（ATC 最低） | 8.75 · 15.85（千元） |
| ① 对决三天利润合计：果蝇（MR = MC + 停业）· 算盘宝（MR = MC，总是开门） | −36.8 · −49.3（第 3 天 −60.0 vs −72.6） |
| ② 工厂（4 台机器）：人数 · 产量 · 利润 | 16 人 · 16 吨 · 40 万元 |
| ② 16 吨的最小成本 · λ = 边际成本 | 113.14 · 7.07（与多 1 吨的成本一致） |
| ② 对决验证误差：一次项 · 算盘宝（x₂²）· 果蝇（x₁·x₂） | 2.228 · 1.209 · 0.094 |

计划文档：`plan/最优化第一步_构成方案_v3.md`，封面说明：`plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ja"></a>

# 座標軸の上の器 ― 3Dマップで見るモデルの最適化

重みを座標軸に、誤差を高さにした3D地図の上でモデル最適化を見る研究室の解説です。微分が初めての方のための入門3編「最適化はじめの一歩」(⓪ 人工知能モデルでの最適化 → ① もしかして…微分がお好きですか? → ② 工場から人工知能まで)もあります。研究室スキル ai-lab-explainer v1.14(「昼の研究室」、白background)に従います。博士・助手のハル、ショウジョウバエ研究員、アバボットと、インターンのシア・モアが進行します。

- サイト: https://adminmrobo.github.io/optimization_3d_map/index.ja.html
- 執筆 安相善((株)M-Robo 代表)・[著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 一番上の「微分が初めてなら → 最適化はじめの一歩」の帯と難易度の顔表(ハルの表情4段階: 散歩・坂道・登山・岩壁)、その下に器の1〜3編。カード6枚すべてに予告の絵と難易度バッジ | — |
| 最適化はじめの一歩 ⓪(導入) | `first_step_0.html` | 人工知能モデルでの最適化 — 0.1 ニューロン一つの計算、0.2 反復学習ダッシュボード、0.3 訓練・検証の成績表、0.4 工場Bで立て直し(ピボッティング) → 「どちらに直すかは誰が教えてくれる?」で①編へつながる | — |
| 最適化はじめの一歩 ①(入門) | `first_step_1.html` | もしかして…微分がお好きですか? — プロローグ → 準備運動(傾きの復習) → 1章 なぜ使うか(瞬間の変化・限界・傾き0・偏微分/全微分) → 2章 歴史(年表・極限・限界革命) → 3章 パン工場(収入・費用・利益、MR = MC、操業停止点) | たくさん焼くほど利益は増える? → ショウジョウバエ勝ち (F) |
| 最適化はじめの一歩 ②(入門) | `first_step_2.html` | 4章 工場(人を一人増やす、ラグランジアンとλ = 限界費用、オイラーの定理、微分方程式) → 5章 人工知能(勾配降下とミニゲーム「器にボールを入れる」、連鎖律・誤差逆伝播、特徴量設計の非線形性 vs 相互作用、正則化項) → エピローグ(時間・費用は製造業編) | 二乗項を入れれば全部うまくいく? → ショウジョウバエ勝ち (F) |
| 第1編 数学編 | `1_math_map.html` | ① 断面と一歩 ② 勾配と法線(旗竿と影) ③ ヘッセ行列・固有値・歩幅の限界 ④ 鞍点(ポテトチップス) ⑤ ヤコビアンと誤差逆伝播 ⑥ 囲いに沿って歩く(ラグランジュの未定乗数、影の価格) | 傾き0なら底? → ショウジョウバエ勝ち (F) |
| 第2編 実験室編 | `2_experiment_lab.html` | ① バッチサイズ(ボール三つの競走) ② 学習率の限界 ③ 重み4,416個のネットワークの断面 ④ エポックと過学習 | 小さいバッチか、全部のバッチか → 条件付き (C) |
| 第3編 矢印の畑編(入門) | `3_arrow_field.html` | 本物のx・y・z三軸空間で ① 偏微分(温度計) ② 勾配(羅針盤・等位面) ③ 発散(網の箱・インク) ④ 回転(風車) ⑤ ラプラシアン(隣の六軒) | 見た目で風車が回るか分かる? → ショウジョウバエ勝ち (F) |

七つのページはすべて白背景の単一HTMLファイルです(外部リクエストはフォント一つ)。3Dは Canvas 2D で直接描いており、ドラッグや視点ボタン・矢印キーで回せます。ページ末尾に知識索引(`#kg`)とオントロジー・書誌パッケージ(`#export`)があります。

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方: 画面上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 元になった資料と著作権

- matharium のインフォグラフィック4枚(曲面ポテトチップスの幾何、ベクトル微分演算子、ナブラ(Del)演算子 — 第3編の下地、勾配・ヤコビアン・ヘッセ行列)、matheorems の動画(グラフ曲面のヤコビアンと法線)、Machine Learning from Scratch 第39話・第43話(Facebookリール) — ユーザーが提供した資料です。原本の図・動画・コードはこのリポジトリに入れておらず、3Dとグラフはすべて新しく描きました。
- 第39話・第43話の説明文の数値は、動画内のコードを移して実行し、そのまま再現されることを確認しました(第2編の定理の検証ボックス)。ページの実験は同じ発想で新しく書いたコードなので、数値は少し違います。
- 論文: Dauphin ほか(2014)、Li ほか(2018)、Rumelhart・Hinton・Williams(1986)、Goodfellow・Bengio・Courville(2016)、Goyal ほか(2017)、He ほか(2016)、Ioffe・Szegedy(2015)、Polyak(1964)、Kingma・Ba(2015)、Song・Ermon(2019)、Gonzalez・Woods(2018)、Knott(1911)。はじめの一歩編: Leibniz(1684)、Bussotti(2003)、Lemaréchal(2012)、Hoerl・Kennard(1970)、Flux(1894)・HET website、微積分の歴史資料(Il Giardino di Archimede、Wikipedia)。
- ユーザー提供資料(インフォグラフィック・動画)の元の投稿アドレス・投稿日は、まだ受け取れていないため「未確認」と記しました。
- キャラクター名・設定・絵は著作権者の安相善の許可なく使用できません。

## フォルダ

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

作り直し: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主な数値 (説明用モデル、シード固定)

| 実験 | 値 |
|---|---|
| ニューロン一つの器の底 (w, b)、誤差 | (2.00, 1.01), 1.037 |
| ヘッセ行列の固有値 · 学習率の限界 2/λmax | 1.99 · 5.99 · 0.334 |
| カード1,000枚を見た後の誤差: 全バッチ / バッチ10 | 8.020 / 1.068 |
| 100歩後の誤差: 全バッチ / バッチ100 / バッチ10 | 1.037 / 1.039 / 1.068 |
| 鞍点対決で止まった場所の誤差: ショウジョウバエ / アバボット | 0.000 / 1.000 |
| ニューラルネット(4·64·64·1、重み4,416個)20エポック後の検証誤差: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 過学習（訓練40個）：検証の最低エポック · 1,500エポック後の訓練 / 検証 | 5 · 0.0002 / 0.243 |

## 表紙

三つのページすべてに表紙の絵が入っています(`img/`、WebP 1600·960)。原本PNGは `img/src/` にあり、指示文は `COVER_PROMPTS_optimization_3d_map.md` です。

## 修正の内訳

- v2.8 (2026-11-22): 器の1〜3編に「AI判断コーナー — この答えをそのまま信じてよい?」を追加(対決の後、整理の前、上の目次に「AI判断」)。説明用に作ったAIの回答一つに誤った主張が3つ → まず自分で判断 → 折りたたみボックスで博士の判定と根拠の数字。1編: 学習率0.5(限界2 ÷ 5.99 ≈ 0.334、倍率約−2.0)・傾き0 = 底?・負の固有値。2編: 訓練誤差だけで最後のモデルを選ぶ(早期終了)・大きいバッチは常に良い?・「普通は0.1」。3編: (y, x, 0) の風車・サンプルの発散1?(実際は3)・円筒の角度の傾きはそのまま?(距離で割る)。
- v2.7 (2026-11-22): 器の1〜3編に研究室の拡張2次適用 — 数式が多いという意見を受け「言葉でまず、数字で一度、式は折りたたみ」。① 1編 ②〜⑥・3編 ①〜⑥の数式文を言葉で書き直し、元の式は「式で見ると(分からなくても大丈夫です)」折りたたみボックスへ(1編 ② 接線・外積、③ ヘッセ行列の対称・ニュートン、④ 双曲放物面、⑤ ヤコビアン、⑥ ラグランジュ条件・影の価格、対決の地形 / 3編 ⑥ 三つの座標系の勾配 など)。② オレンジの「数学の式が苦手な助手が代わりに聞きます」ボックス12個(1編 ①〜⑥、3編 ①・③・④・⑤・⑥) — 助手の質問 → 言葉でまず → 学校の数学の単元 → 数字で一度やってみる(番号つきの段階) → 式の部品の表(折りたたみ) → 助手のまとめ。数字はすべて計算し直して確認(例: 歩幅0.25・0.75・1.1の倍率0.5・−0.5・−1.2、円の上の x + y の最大1.414・λ 0.707、サンプルのボックス 0.024 ÷ 0.008 = 3)。③ 30秒の復習(1編 傾き・偏微分、3編 ∇・∂)、2編の3行ボックスに「式が分からなくても大丈夫です」。④ 実験の表示名を日本語に(「∂f/∂u」→「u方向の傾き」、「λ₁」→「曲がり1 (λ₁)」、「6 × (平均 − 中心) ÷ h² ≈ ∇²f」→「隣の平均で測った値」)、∇の表と3編のタグを名前が先に。⑤ 行間1.8。クイズ数・知識索引のノード数はそのまま。
- v2.6 (2026-11-22): ペルソナ再検査の補完課題1〜5を反映 — ② 整理の表を「言葉で言うと」を先に・式は後ろへ、ミニゲームのルール・エピローグのΣ・オイラー–ラグランジュの前に一言、5.4 凸性・4.2 等量線/等費用線の解説、「なぜこの方法を使うか」ボックスは携帯(760px以下)では折りたたみで開始、業務ボックス2か所(① 3.3 閑散期のライン稼働、② 4.2 納品量が決まった見積もり)。⓪ ピクセル風の表紙 fs_cover_00 を反映(吹き出し「毎回どちらに直すの?」はHTMLの文字)。
- v2.5 (2026-11-22): 最初の一歩 ⓪(v1.2)・①(v1.6)・②(v1.4)に研究室拡張(ai-lab-extend)を適用 — 冒頭の「初めての方へ — このページを3行で」（何・なぜ・業務 + 略語・記号の解説）、数式のある段階20か所に「なぜこの方法を使うのか」と「数式が苦手な助手が代わりに聞きます」（学校数学の単元、式の部品表、検算した数字の例）、段階の対話20か所（アバボットの早まった結論を確かめる博士の質問を含む）。文言は `build/extend_data.py` → `build/extend.json` にまとめ、`build.js` が差し込みます。シリーズ全体で区画の単位語や梯子の表現を段階・位置・項目に変更（知識索引モジュール kgx.js の文言を含む）、「下から突き抜けて上る」→「下から上がって上へ越える」。② 下のリンク名を「もしかして… 微分好きですか？」に。
- v2.4 (2026-11-19): 第1歩 ⓪(v1.1)·①ペルソナ評価を反映 — ⓪ パラメータ規模を「数千億個以上」に修正、0.2の計算行を言葉（「wを上げる/下げる」）に変え、∂式は「数式で見る」で畳む、学習率・交差エントロピー・分布のずれ・誤報の解説、0.3の成績表に誤報の行と「検証で選んだ点数は楽観的」の一行、登場人物の帯、配置と無関係な図のタイトル。①(v1.5)の冒頭に ⓪ の一行要約。LECTURE_GUIDE を入門3時限（⓪ 時限表・クイズ正答表）に、⓪ 表紙の指示文 fs_cover_00 を追加。
- v2.3 (2026-11-18): 第1歩 ①の0章・序論（0.1〜0.4）を切り出し、導入編 **⓪ 人工知能モデルにおける最適化**（`first_step_0.html`、`build/p6.src.html`、知識索引 kg_6・refs_6・meta_6）を新設。①(v1.4)はタイトルを「もしかして… 微分はお好きですか？」に変え、プロローグから開始、②はタイトルを「工場から人工知能まで」に整理。シリーズ名は「最適化の第1歩」。目次に ⓪ カード（訓練誤差の地図と学習経路の予告、散歩）を追加。
- v2.1 (2026-11-18): 第1歩 ② 5.1にミニゲーム「歩幅ひとつでボールを器の底に入れろ」を新設 — θ ← θ − η∇L 一行で行う4判構成：1 丸い器（L = w₁² + w₂²、10歩、距離 (1 − 2η)倍 — η = 0.5 なら一度で、η > 1 なら跳ね出す）、2 細長い器（0.5w₁² + 4w₂²、25歩、急な軸が η < 0.25 を決め、緩やかな軸が歩数を決める、最高14歩）、3 霧（同じ器、器と穴を隠す、足元の −∇L 矢印と損失のみ、歩きの途中で η を変更可）、4 モメンタムのボール（0.5w₁² + 12.5w₂²、20歩、β = 0 では不可、η = 0.06・β = 0.7 で11歩）。星3段階（最大12個、ブラウザに保存）、判定ごとにハル・モア・博士の解説、歩ごとに式を記録。クイズ1問（急な軸が歩幅の限界を決める）、code/check_game51.js で検算、LECTURE_GUIDE の正答表を更新。
- v2.0 (2026-11-18): 3編(v1.2) ⑥「自ら曲がる座標 — 円柱・球面での ∇」を新設、シリーズ最高難度「ヘルゲート」（ハル E21 滝の涙、img/diff_haru_5.webp）。3Dの実験 — 直交・円柱・球面を切り替えても ∇V の矢印はそのまま（差 0°）、単位ベクトルと成分だけが変わり、倍率を忘れた矢印（橙の点線）が狂う角度。弧長 r·Δθ の実験、倍率 (1, r, 1)・(1, r, r sin θ)、表記の注意（θ：円柱は方位角、球面は極角、本ごとに θ・φ が変わる）、r = 0・sin θ = 0 の仮定、特性スケーリング・自然勾配への接続、クイズ2問、出典 [6] @matheorems（構成のみ参考、新たに描画）。目次：3編カードにヘルゲートのバッジ、難度説明にヘルゲートの一行。code/check_numbers3.js に ⑥ の検算を追加。
- v1.9 (2026-11-16): 1編(v1.5) ⑥「囲いに沿って歩く — ラグランジュの乗数」を新設 — 3Dの曲面上に円形の制約曲線（赤）と最適点、上から見た等高線での ∇f・∇g の角度実験（曲がった地面 / 例題 f = x + y）、候補2つ（最大・最小）と ∇g ≠ 0 の仮定、n + 1 個の式、λ = 影の価格（囲いを広げると df*/dc = λ）の実験、表記の注意（③の固有値 λ と区別）、クイズ2問、出典 [19] matharium「Lagrange Multipliers」（構成のみ参考、新たに描画）。第1歩 ② 4.2・5.4 から1編 ⑥ への橋渡し。code/check_numbers.js に ⑥ の検算を追加。
- v1.8.2 (2026-11-16): 第1歩 ①・② のカードのプレビューを1〜3編と同じ3Dの地図に差し替え — ① 丘の曲面の接線と傾きゼロの頂上、② 生産量の曲面 Q = 2√(LK) 上の機械4台の断面と L = 16人。
- v1.8.1 (2026-11-16): 難度バッジの再配分 — 器の1編は坂道、2編は登山、3編は岩壁（編の番号が大きいほど難しく）。3編カードの「入門」表記を削除。
- v1.8 (2026-11-16): 第1歩の名前を「最適化の第1歩 — 微分から始めよう」に変更。第1歩 ① v1.3 — 0章・序論を新設: 0.1 ニューラルネットワークの大きな絵と神経細胞1つ（0.2・0.5・0.43 → 0.608、インフォグラフィックは順序のみ参考にし新たに描画）、0.2 バッテリーセルの不良ニューロンの反復学習ダッシュボード（3D誤差地図上の経路、訓練・検証誤差、歩ごとの傾きと直した量）、0.3 複数の側面の成績表（検証の最低は16歩 vs 300歩 — 訓練誤差は低いが不良1個を見逃す）、0.4 ピボッティング = 戻って整え直す（工場B: そのまま・最初から・続きから直す）、クイズ3問、出典 [10]・[11]。勾配の復習は「準備運動」に。目次：第1歩カード2枚にプレビュー図、5枚すべてにハルの表情による難度バッジ（img/diff_haru_1〜4.webp、fruitfly-lab-expressions E01・E09・E20・E24）。
- v1.7 (2026-11-16): 勾配・ヤコビアン・ヘシアンを反映 — 1編(v1.4)のまとめに3つの比較表と「3つをつなぐ線」（転置・ヘシアン = 勾配のヤコビアン・定符号の判定・表記）、③ ヘシアンの対称性（クレロー・シュワルツ）・ヘッセと シルヴェスター・ニュートン法と「ニュートンの一歩」ボタン（鞍点でも止まる）・クイズ1問、⑤ JVP・VJP、② ∇ の箱に ∇² の表記の注意、出典 [14]〜[18]。3編(v1.1) のラプラシアンの位置の表記の注意、第1歩 ②(v1.2) 5.3 → ヘシアンへの橋渡し。知識索引に主張を6つ追加、壊れていた出典の著者名（Wikipedia）を修正。
- v1.6.3 (2026-11-16): ahnboat.xyz のカードが目次（index.html）で開くように変更。第1歩 ① v1.2 — 3.1 の後に「たくさん売ったのに、なぜ残るお金が減るの？」の場面（シア・モア・ハル → アバボット「何判が一番儲かるか選ぶんですよ！」）、3.1 に「収入より費用が速く増えると利益は減る」の説明、対決を「損の出る日にも店を開けるか？」（操業停止点）に変えて、アバボットの気づきとつながるように。
- v1.6.2 (2026-11-16): 最適化の第1歩 ①・② のペルソナ監査を反映（両ページ v1.1）— エピローグの「オイラー方程式」を変分法のオイラー–ラグランジュ方程式・最適制御の最大原理に修正し「オイラーが3回」の区別を案内、5.1 学習率 0.95・0.5 の判定文を修正、5.4 λ と囲いの半径 c の対応を明記、4.4 勾配降下 = 慣性のない滑り、5.1 「傾き0を一度に解く公式がない」に理由を修正、5.3 非線形性の文の推敲、① 1684年を「初めて出版」に統一、1.2 割線の間隔 h = 1 を明記、スライダーと対決表の単位表記（千円・万円・円）、パン工場対決の「両方損」の判定の解説。
- v1.3 (2026-11-14): 表紙の絵3枚を反映（目次・1編・2編）。
- v1.2 (2026-11-14): 研究室スキル v1.14 を適用 — 8-2 色トークン（白背景・-soft の塗り・キャラクターの色）、ボタン規則、キャンバスの格子・スタンプの色、知識索引モジュール v1.14 版、表紙の指示文を v1.14 シーズンの一節に。
- v1.1 (2026-11-14): ペルソナ監査を反映 — 白背景、クイズの正答位置の分散、3D視点ボタン・矢印キー、ヤコビアンの点スライダー、鞍点対決の身を引く動きを負の固有ベクトル方向へ一般化、生成AI箱の出典補強、2編の数値要約に歩数の表記、入門者の順序案内・一行の直観、断面の大きさ合わせ方式の注釈、モバイルのカード格子、実務箱（モメンタム・Adam・学習率スケジュール）、講師用ガイド、代替表紙のバッジ非表示。

## 3編 主要数値（説明用モデル）

| 実験 | 値 |
|---|---|
| 湧き出し (x, y, z): 箱の収支 (出る − 入る) ÷ 体積 · 式 ∇·F | 3.00 · 3 |
| 加速する流れ (x, 0, 0): 矢印が平行でも発散 | 1.00 |
| 渦 (−y, x, 0): z軸の風車の速さ · 回転 | 1.00 · (0, 0, 2) |
| インクの箱の体積、湧き出しから0.5秒後 | 4.48倍 = e^(3 × 0.5) |
| ラプラシアン: お椀 · ドーム · 鞍 x² + y² − 2z² | 6 · −6 · 0 |
| 対決の正解数: 初期ショウジョウバエ（回転を計算） · アバボット（見た目） | 4/4 · 2/4 |

## 最適化の第1歩 主要数値（説明用の例示値）

| 実験 | 値 |
|---|---|
| ① パン工場（価格2万円）: 最適生産量 · 利益 | 10判 · 4万円（15判なら −6万円） |
| ① 操業停止点（AVC最低） · 損益分岐点（ATC最低） | 8.75 · 15.85（千円） |
| ① 対決3日の利益合計: ショウジョウバエ（MR = MC + 停止） · アバボット（MR = MC、常に開店） | −36.8 · −49.3（3日目 −60.0 vs −72.6） |
| ② 工場（機械4台）: 人数 · 生産 · 利益 | 16人 · 16トン · 40万円 |
| ② 16トンの最小費用 · λ = 限界費用 | 113.14 · 7.07（1トン増の費用と一致） |
| ② 対決の検証誤差: 一次の項 · アバボット（x₂²） · ショウジョウバエ（x₁·x₂） | 2.228 · 1.209 · 0.094 |

企画文書: `plan/最適化第一歩_構成案_v3.md`、表紙の指示文: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="uz"></a>

# Koordinata oʻqlaridagi idish — 3D xarita orqali model optimallashtirish

Og‘irliklarni koordinata o‘qlari, xatoni balandlik qilib olingan 3D xarita ustida model optimallashtirishni ko‘rsatadigan laboratoriya sharhi. Hosilani endi boshlaganlar uchun mo‘ljallangan uch qismli **«Optimallashtirish birinchi qadam»** (⓪ Sun’iy intellekt modelida optimallashtirish → ① Hosila yoqadimi? → ② Fabrikadan sun’iy intellektgacha) ham bor. Laboratoriya ko‘nikmasi ai-lab-explainer v1.14 («Kunduzgi laboratoriya», oq fon)ga amal qiladi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot, shuningdek stajyorlar Sia va Moa olib boradi.

- Sayt: https://adminmrobo.github.io/optimization_3d_map/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Tepadagi "Hosila birinchi marta bo‘lsa → Optimallashtirish birinchi qadam" tasmasi va Haruning yuz ifodasi bilan qiyinlik jadvali (sayr, ko‘tarilish, tog‘ tirmashish, qoya), undan keyin idish 1–3 qismlari. Oltita kartaning hammasida oldindan ko‘rish rasmi va qiyinlik belgisi bor | — |
| Optimallashtirish birinchi qadam ⓪ (kirish) | `first_step_0.html` | Sun’iy intellekt modelida optimallashtirish — 0.1 bitta neyronni hisoblash, 0.2 takroriy o‘rganish boshqaruv paneli, 0.3 mashq/tekshiruv baho varaqasi, 0.4 fabrika B da qayta yo‘nalish (pivot) → «Qaysi tomonga tuzatishni kim aytadi?» savoli bilan ① qismga bog‘lanadi | — |
| Optimallashtirish birinchi qadam ① (kirish) | `first_step_1.html` | Hosila yoqadimi? — prolog → isitish mashqi (qiyalikni takrorlash) → 1-bob nega kerak (lahzali o‘zgarish, chegara, qiyalik 0, xususiy/to‘liq hosila) → 2-bob tarix (xronologiya, limit, chegaraviy inqilob) → 3-bob non fabrikasi (daromad, xarajat, foyda, MR = MC, ishlab chiqarishni to‘xtatish nuqtasi) | Ko‘proq pishirsak foyda ko‘payadimi? → Pashsha g‘olib (F) |
| Optimallashtirish birinchi qadam ② (kirish) | `first_step_2.html` | 4-bob fabrika (yana bir odam, Lagranjian va λ = chegaraviy xarajat, Eyler teoremasi, differensial tenglamalar) → 5-bob sun’iy intellekt (pastga tushish va «idishga to‘p solish» mini o‘yini, zanjir qoidasi va teskari tarqalish, xususiyat muhandisligi: nochiziqlilik va o‘zaro ta’sir, muntazamlashtirish) → epilog (vaqt va xarajat — ishlab chiqarish qismida) | Faqat kvadrat had qo‘shsak hammasi hal bo‘ladimi? → Pashsha g‘olib (F) |
| 1-qism matematika | `1_math_map.html` | ① Kesim va bir qadam ② Gradiyent va normal (bayroq va soya) ③ Gessian, xos qiymatlar va qadam chegarasi ④ Egar nuqtasi (kartoshka chipsi) ⑤ Yakobian va teskari tarqalish ⑥ To‘siq bo‘ylab yurish (Lagranj ko‘paytuvchisi, soya narxi) | Gradiyent 0 bo‘lsa tubmi? → Pashsha g‘olib (F) |
| 2-qism tajriba laboratoriyasi | `2_experiment_lab.html` | ① Paket oʻlchami (uchta toʻp poygasi) ② Oʻrganish tezligi chegarasi ③ 4416 vaznli neyron tarmoq kesimi ④ Davr va haddan tashqari moslashish | Kichik paketmi, to‘liq paketmi → shartli (C) |
| 3-qism o‘q maydoni (kirish) | `3_arrow_field.html` | Haqiqiy x·y·z uch o‘qli fazoda ① xususiy hosila (termometr) ② gradiyent (kompas, sath yuzasi) ③ divergensiya (to‘r qutisi, bo‘yoq) ④ rotor (parrak) ⑤ Laplasian (oltita qo‘shni uy) | Tashqi ko‘rinishdan parrak aylanayotganini bilsa bo‘ladimi? → Pashsha g‘olib (F) |

Yetti sahifaning hammasi oq fonli yagona HTML fayl (tashqi so‘rov — bitta shrift). 3D Canvas 2D bilan chizilgan, sudrab yoki ko‘rinish tugmalari va o‘q tugmalari bilan aylantiriladi. Sahifa oxirida bilim indeksi (`#kg`) va ontologiya-bibliografiya to‘plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili bilan kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tarjima fayli `nom.til_kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Asos materiallar va mualliflik huquqi

- matharium infografika 4 varaq (egri chipsning geometriyasi, vektor differensial operatorlari, nabla (Del) operatori — 3-qismning asosi, gradiyent·Yakobian·Gessian), matheorems video (grafik sirtining Yakobiani va normali), Machine Learning from Scratch 39 va 43-qismlar (Facebook rilslari) — foydalanuvchi taqdim etgan materiallar. Asl rasm, video va kod bu omborga joylanmagan, 3D va grafiklarning hammasi qayta chizilgan.
- 39 va 43-qism tavsifidagi sonlar videodagi kod ko‘chirilib ishga tushirilganda aynan takrorlangani tekshirilgan (2-qism xulosasidagi tekshiruv qutisi). Sahifadagi tajribalar xuddi shu g‘oya bo‘yicha qayta yozilgan kod bilan, shuning uchun sonlar biroz farq qiladi.
- Maqolalar: Dauphin va boshq. (2014), Li va boshq. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal va boshq. (2017), He va boshq. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Birinchi qadam qismi: Leybnits (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) va HET veb-sayti, hisob tarixi manbalari (Il Giardino di Archimede, Wikipedia).
- Foydalanuvchi taqdim etgan materiallarning (infografika va video) asl post manzili va sanasi hali olinmagan, shuning uchun "aniqlanmagan" deb yozilgan.
- Qahramon nomlari, sozlamalari va rasmlardan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

## Papka

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Qayta yaratish: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Asosiy sonlar (tushuntirish modeli, tasodif qiymati belgilangan)

| Tajriba | Qiymat |
|---|---|
| Bitta neyron idishi tubi (w, b), xato | (2.00, 1.01), 1.037 |
| Gessian xos qiymatlari · o‘rganish tezligi chegarasi 2/λmax | 1.99 · 5.99 · 0.334 |
| 1000 karta koʻrilgandan keyingi xato: toʻliq paket / paket 10 | 8.020 / 1.068 |
| 100 qadamdan keyin xato: to‘liq paket / paket 100 / paket 10 | 1.037 / 1.039 / 1.068 |
| Egar bellashuvida to‘xtagan joy xatosi: pashsha / AbaBot | 0.000 / 1.000 |
| Neyron tarmoq (4·64·64·1, 4416 ta vazn) 20 davrdan keyin tekshiruv xatosi: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Ortiqcha moslashish (mashq 40 ta): tekshiruv eng past davr · 1 500 davrdan keyin mashq / tekshiruv | 5 · 0.0002 / 0.243 |

## Muqova

Uchala sahifada ham muqova rasmi bor (`img/`, WebP 1600·960). Asl PNG fayllar `img/src/` da, ko‘rsatma `COVER_PROMPTS_optimization_3d_map.md` da.

## Tuzatishlar tarixi

- v2.8 (2026-11-22): 1–3 qismlarga "AI hukmi — bu javobga shunchaki ishonsa bo‘ladimi?" bo‘limi qo‘shildi (bellashuvdan keyin, xulosadan oldin, yuqori mundarijada "AI hukmi"). Tuzilgan AI javobida uchta noto‘g‘ri da’vo → avval o‘zingiz hukm qiling → yig‘iladigan qutida doktor hukmi va raqamli asos. 1-qism: o‘rganish tezligi 0.5 (chegara 2 ÷ 5.99 ≈ 0.334, koeffitsient taxminan −2.0), gradiyent 0 = tub?, manfiy xos qiymat. 2-qism: faqat mashq xatosiga qarab oxirgi modelni tanlash (erta to‘xtash), katta paket har doim yaxshimi?, "odatda 0.1". 3-qism: (y, x, 0) parrak, manba divergensiyasi 1? (aslida 3), silindrik burchak gradiyentni o‘zgartiradimi? (masofaga bo‘linadi).
- v2.7 (2026-11-22): 1–3 qismlarga laboratoriyaning ikkinchi kengaytirilishi qo‘llandi — formulalar ko‘p degan fikrga ko‘ra "avval so‘z, keyin bir marta raqam, formula yig‘iladigan bo‘limda". ① 1-qism ②–⑥ va 3-qism ①–⑥ dagi formula gaplari so‘z bilan qayta yozildi, asl formulalar «Formula bilan (bilmasangiz ham bo‘ladi)» yig‘iladigan qutida (1-qism ② urinma va tashqi ko‘paytma, ③ Gessian simmetriyasi va Nyuton, ④ giperbolik paraboloid, ⑤ Yakobian, ⑥ Lagranj sharti va soya narxi, bellashuv xaritasi; 3-qism ⑥ uch koordinata tizimidagi gradiyent va b.). ② Sariq "yordamchi formula so‘rasa, doktor javob beradi" qutilari 12 ta (1-qism ①–⑥, 3-qism ①, ③, ④, ⑤, ⑥) — yordamchi savoli → avval so‘z bilan → maktab matematikasi mavzusi → raqam bilan bir marta sinab ko‘rish (raqamlangan bosqichlar) → formula bo‘laklari jadvali (yig‘iladigan) → yordamchining xulosasi. Barcha raqamlar qayta hisoblab tekshirildi (masalan, qadam 0.25·0.75·1.1 koeffitsientlari 0.5·−0.5·−1.2, aylanadagi x + y maksimumi 1.414·λ 0.707, manba qutisi 0.024 ÷ 0.008 = 3). ③ 30 soniyalik takrorlash (1-qism gradiyent va qisman hosila, 3-qism ∇ va ∂), 2-qismning 3 qatorli qutisiga "formulani bilmasangiz ham bo‘ladi" qo‘shildi. ④ Tajriba belgilari o‘zbekchada ("∂f/∂u" → "u yo‘nalishidagi qiyalik", "λ₁" → "egrilik 1 (λ₁)", "6 × (o‘rta − markaz) ÷ h² ≈ ∇²f" → "qo‘shnilar o‘rtachasi bilan o‘lchangan qiymat"), ∇ jadvali va 3-qism teglari avval nom bilan. ⑤ Qator oralig‘i 1.8. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v2.6 (2026-11-22): shaxs tekshiruvi bo‘yicha 1–5 vazifalar kiritildi — ② jadvallar avval "so‘z bilan", formulalar keyin; mini o‘yin qoidasi, epilog Σ va Eyler–Lagranj oldiga bir qator so‘z; 5.4 qavariqlik; 4.2 tekislik/xarajat chizig‘i izohi; "Nega bu usul" qutisi telefonda (760px dan kichik) yig‘ilgan holda ochiladi; ikkita ish qutisi (① 3.3 past mavsumda liniyani ishga tushirish, ② 4.2 yetkazib berish hajmi belgilangan taklif). ⓪ piksel uslubidagi muqova fs_cover_00 qo‘llandi (nutq pufagi "har safar qaysi tomonga tuzatasiz?" HTML matni).
- v2.5 (2026-11-22): birinchi qadamlar ⓪(v1.2)·①(v1.6)·②(v1.4) ga laboratoriya kengaytmasi (ai-lab-extend) qoʻllandi — sarlavha ostidagi «Birinchi marta kelganlar uchun — bu sahifa 3 qatorda» (nima·nega·ish, qisqartma va belgilar izohi), formula bor 20 bosqichning har birida «Nega bu usul?» va «Matematikadan qiynalayotgan yordamchi oʻrniga soʻraydi» (maktab matematikasi boʻlimi, formula boʻlaklari jadvali, tekshirilgan raqamli misol), 20 ta bosqich muloqoti (AbaBot shoshqaloq xulosasini tekshiruvchi doktor savoli bilan). Matnlar `build/extend_data.py` → `build/extend.json` ga yigʻilib `build.js` tomonidan qoʻyiladi. Butun seriyada boʻlim birliklari va pogʻona iboralari bosqich, oʻrin, band bilan almashtirildi (bilimlar indeksi moduli kgx.js matnlari ham), "pastdan teshib chiqib" → "pastdan chiqib yuqoriga oʻtib". ② Quyidagi havola nomi «Balki… hosila yoqadimi?» deb oʻzgartirildi.
- v2.4 (2026-11-19): Birinchi qadam ⓪ (v1.1) · ① persona bahosi aks ettirildi — ⓪ parametrlar miqyosi «yuz milliardlab» deb toʻgʻrilandi, 0.2 hisob qatori soʻzga aylantirildi («w ni koʻtaramiz/tushiramiz»), ∂ formulasi «formula sifatida koʻrish» ga yigʻildi, oʻrganish tezligi, kross-entropiya, taqsimot siljishi va yolgʻon signal izohlari, 0.3 natijalar jadvaliga yolgʻon signal qatori va «tekshiruv bilan tanlangan ball optimistik» degan bir qator, qahramonlar belgisi, joylashuvga bogʻliq boʻlmagan rasm sarlavhasi. ① (v1.5) boshiga ⓪ ning bir qatorli xulosasi. LECTURE_GUIDE kirish 3 darsga (⓪ dars jadvali, test javoblari jadvali) aylantirildi, ⓪ muqova koʻrsatmasi fs_cover_00 qoʻshildi.
- v2.3 (2026-11-18): Birinchi qadam ① ning 0-bob kirishi (0.1–0.4) ajratilib, kirish qismi **⓪ Sun'iy intellekt modellarida optimallashtirish** (`first_step_0.html`, `build/p6.src.html`, bilimlar indeksi kg_6 · refs_6 · meta_6) sifatida yaratildi. ① (v1.4) sarlavhasi «Balki… hosilani yoqtirasizmi?» ga oʻzgartirildi va prologdan boshlanadi, ② sarlavhasi «Fabrikadan sun'iy intellektgacha» qilib tartiblandi. Seriya nomi «Optimallashtirish birinchi qadam». Mundarijaga ⓪ kartasi qoʻshildi (oʻquv xato xaritasi va oʻrganish yoʻlini oldindan koʻrish, sayohat).
- v2.1 (2026-11-18): Birinchi qadam ② 5.1 ga mini o'yin «Bitta qadam bilan to'pni idish tubiga tushiring» qo'shildi — θ ← θ − η∇L bir qatorda 4 bosqichli tuzilma: 1 Dumaloq idish (L = w₁² + w₂², 10 qadam, masofa (1 − 2η) marta — η = 0.5 bo'lsa bir zumda, η > 1 bo'lsa sakrab chiqadi), 2 Cho'zinchoq idish (0.5w₁² + 4w₂², 25 qadam, tik o'q η < 0.25 ni belgilaydi, yassi o'q qadam sonini belgilaydi, eng yaxshi 14 qadam), 3 Tuman (xuddi shu idish, idish va teshik yashirin, oyoq ostida −∇L o'qi va faqat yo'qotish, qadam davomida η ni o'zgartirish mumkin), 4 Momentum to'p (0.5w₁² + 12.5w₂², 20 qadam, β = 0 bo'lsa imkonsiz, η = 0.06·β = 0.7 bo'lsa 11 qadam). 3 bosqichli yulduz (12 tagacha, brauzerda saqlanadi), har bir hukmda Haru, Moa va doktor sharhi, har qadamda formula yozuvi. Test 1 savol (tik o'q qadam chegarasini belgilaydi), code/check_game51.js tekshiruvi, LECTURE_GUIDE javoblar jadvali yangilandi.
- v2.0 (2026-11-18): 3-qism (v1.2) ⑥ «O'z-o'zidan egiluvchi koordinatalar — silindr va sferada ∇» qo'shildi, seriyaning eng qiyin «Jahannam darvozasi» darajasi (Haru E21 sharshara ko'z yoshlari, img/diff_haru_5.webp). 3D tajriba — dekart, silindrik va sferik almashtirilganda ham ∇V o'qi o'zgarmaydi (farq 0°), faqat birlik vektorlar va komponentlar o'zgaradi, miqyosni unutgan o'q (sariq nuqtali chiziq) burchagi buziladi. Yoy uzunligi r·Δθ tajribasi, miqyos (1, r, 1)·(1, r, r sin θ), belgilar haqida ogohlantirish (θ: silindrda azimut, sferada qutb burchagi, kitoblarda θ·φ almashinadi), r = 0 · sin θ = 0 taxmini, xususiyat masshtablash va tabiiy gradiyent bilan bog'lanish, 2 savol test, manba [6] @matheorems (faqat tuzilishi, yangidan chizilgan). Mundarija: 3-qism kartasida «Jahannam darvozasi» nishoni, qiyinlik tavsifida bir qator. code/check_numbers3.js ga ⑥ tekshiruvi qo'shildi.
- v1.9 (2026-11-16): 1-qism (v1.5) ⑥ «Devor bo'ylab yurish — Lagranj ko'paytuvchisi» qo'shildi — 3D sirt ustida aylana shakldagi cheklov egri chizig'i (qizil) va optimal nuqta, tepadan ko'ringan sath chiziqlarida ∇f va ∇g orasidagi burchak tajribasi (egri yer / misol f = x + y), ikki nomzod (maksimum va minimum) va ∇g ≠ 0 taxmini, n + 1 tenglama, λ = soya narxi (devorni kengaytirsangiz df*/dc = λ) tajribasi, belgilar haqida ogohlantirish (③ dagi xos qiymat λ dan farqi), 2 savol test, manba [19] matharium «Lagrange Multipliers» (faqat tuzilishi, yangidan chizilgan). Birinchi qadam ② 4.2 va 5.4 dan 1-qism ⑥ ga ko'prik. code/check_numbers.js ga ⑥ tekshiruvi qo'shildi.
- v1.8.2 (2026-11-16): Birinchi qadam ①·② kartalaridagi oldindan ko'rish 1–3 qismlar bilan bir xil 3D xaritaga almashtirildi — ① tepalik sirtining urinmasi va nol qiyalikli cho'qqi, ② Q = 2√(LK) ishlab chiqarish sirti ustida 4 mashina kesimi va L = 16 kishi.
- v1.8.1 (2026-11-16): Qiyinlik nishonlari qayta taqsimlandi — idish 1-qism ko'tarilish, 2-qism tog' ko'tarilishi, 3-qism qoyaga chiqish (qism raqami katta bo'lsa qiyinroq). 3-qism kartasidagi «boshlang'ich» yozuvi olib tashlandi.
- v1.8 (2026-11-16): Birinchi qadam nomi «Optimallashtirish birinchi qadam — hosiladan boshlash» deb o'zgartirildi. Birinchi qadam ① v1.3 — 0-bob kirish qo'shildi: 0.1 neyron tarmoqning katta manzarasi va bitta neyron (0.2·0.5·0.43 → 0.608, infografikadan faqat ketma-ketlik olindi, yangidan chizilgan), 0.2 batareya xujayrasidagi nosoz neyronning takroriy o'rganish boshqaruv paneli (3D xato xaritasi ustidagi yo'l, o'quv va tekshiruv xatosi, har qadamda gradiyent va tuzatilgan miqdor), 0.3 ko'p tomonli natijalar jadvali (tekshiruv minimumi 16 qadam va 300 qadam — o'quv xatosi past, lekin 1 ta nosozni o'tkazib yuborgan), 0.4 Pivoting = orqaga qaytib qayta sozlash (3-fabrika: o'sha holda, boshidan, davom ettirib tuzatish), test 3 savol, manba [10]·[11]. Gradiyent takrori «isitish mashqi» deb nomlandi. Mundarija: birinchi qadam ikki kartasida oldindan ko'rish rasmi, besh kartaning hammasida Haru yuz ifodasi qiyinlik nishoni (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Gradiyent, Yakobian va Gessian aks ettirildi — 1-qism (v1.4) xulosasiga uchta taqqoslash jadvali va «uchalasini bog'lovchi chiziq» (transpozitsiya · Gessian = gradiyentning Yakobiani · musbat aniqlik aniqlash · belgilar), ③ Gessian simmetriyasi (Klero · Shvarts) · Gessian va Sylvester · Nyuton usuli «Nyuton qadami» tugmasi (egarda ham to'xtaydi) · 1 savol test, ⑤ JVP·VJP, ② ∇ qutisiga ∇² belgisi haqida ogohlantirish, manbalar [14]~[18]. 3-qism (v1.1) Laplasian joyi belgisi haqida ogohlantirish, birinchi qadam ② (v1.2) 5.3 → Gessian ko'prigi. Bilimlar indeksiga 6 ta da'vo qo'shildi, buzilgan manba muallifi (Wikipedia) tuzatildi.
- v1.6.3 (2026-11-16): ahnboat.xyz kartasi mundarija (index.html) sifatida ochiladigan qilindi. Birinchi qadam ① v1.2 — 3.1 dan keyin «Ko'p sotdik, lekin qo'lga tushgan pul nega kamaydi?» sahnasi (Siya · Moa · Haru → AbaBot «Eng ko'p foyda beradigan sonni tanlaymiz!»), 3.1 ga «Daromad xarajatdan tezroq o'ssa foyda kamayadi» tushuntirishi, bellashuv «Zarar ko'rgan kunlarda ham eshikni ochamizmi?» (ishlab chiqarishni to'xtatish nuqtasi) qilib o'zgartirildi, AbaBot ning anglashi bilan bog'landi.
- v1.6.2 (2026-11-16): Optimallashtirish birinchi qadam ①·② persona auditi aks ettirildi (ikki sahifa v1.1) — epilogdagi «Eyler tenglamasi» variatsion hisobning Eyler–Lagranj tenglamasi va optimal boshqaruvning maksimal printsipi deb tuzatildi, «Eyler uch marta» farqi izohlandi, 5.1 o'rganish tezligi 0.95 va 0.5 hukm matni tuzatildi, 5.4 λ va devor radiusi c juftligi aniq qilindi, 4.4 gradiyent tushishi = inertsiyasiz sirpanish, 5.1 «gradiyent nolini bir zumda topadigan formula yo'q» deb sabab tuzatildi, 5.3 chiziqsizlik jumlasi silliqlandi, ① 1684 «birinchi nashr» deb birxillashtirildi, 1.2 vatar oralig'i h = 1 aniqlandi, sürgichlar va bellashuv jadvali birliklari belgilandi (ming von · o'n ming von · von), non fabrikasi bellashuvidagi «ikkalasi ham zarar» hukmi sharhlandi.
- v1.3 (2026-11-14): Muqova uchta rasm aks ettirildi (mundarija, 1-qism va 2-qism).
- v1.2 (2026-11-14): Laboratoriya ko'nikmasi v1.14 qo'llandi — 8-2 rang tokenlari (oq fon · -soft to'ldirish · qahramon ranglari), tugma qoidalari, kanvas to'ri va muhr ranglari, bilimlar indeksi moduli v1.14 varianti, muqova ko'rsatmasi v1.14 mavsum iborasiga.
- v1.1 (2026-11-14): persona auditi aks ettirildi — oq fon, test javoblarini tarqatish, 3D ko'rinish tugmalari va o'q tugmalari, nuqta sürgichi yakobian, egar bellashuvining chetga chiqishi manfiy xos vektor yo'nalishiga umumlashtirildi, generativ AI qutisi manbalari kuchaytirildi, 2-qism raqamli xulosasiga qadamlar soni yozuvi, yangi boshlovchilar tartibi va bir qatorli intuitsiya, kesim o'lchami moslash usuli izohi, mobil karta to'ri, amaliy qutilar (momentum · Adam · o'rganish tezligi jadvali), o'qituvchi uchun qo'llanma, zaxira muqova nishoni yashirildi.

## 3-qism asosiy raqamlari (tushuntirish modeli)

| Tajriba | Qiymat |
|---|---|
| Manba (x, y, z): quti hisobi (chiqqan − kirgan) ÷ hajm · formula ∇·F | 3.00 · 3 |
| Tezlashuvchi oqim (x, 0, 0): o'qlar parallel bo'lsa ham tarqalish | 1.00 |
| Girdob (−y, x, 0): z o'qi shamol g'ildiragi tezligi · aylanish | 1.00 · (0, 0, 2) |
| Bo'yoq qutisi hajmi, manbadan 0.5 soniya keyin | 4.48 marta = e^(3 × 0.5) |
| Laplasian: idish · gumbaz · egar x² + y² − 2z² | 6 · −6 · 0 |
| Bellashuvda to'g'ri topilgan: drozofila (aylanish hisobi) · AbaBot (tashqi ko'rinish) | 4/4 · 2/4 |

## Birinchi qadam asosiy raqamlari (tushuntirish uchun misol qiymatlar)

| Tajriba | Qiymat |
|---|---|
| ① Non fabrikasi (narx 20 ming von): eng yaxshi ishlab chiqarish · foyda | 10 partiya · 40 ming von (15 partiya bo'lsa −60 ming von) |
| ① Ishlab chiqarishni to'xtatish nuqtasi (AVC minimum) · Zarar-foyda tenglik nuqtasi (ATC minimum) | 8.75 · 15.85 (ming von) |
| ① Uch kunlik bellashuv foydasi yig'indisi: drozofila (MR = MC + to'xtatish) · AbaBot (MR = MC, doim ochiq) | −36.8 · −49.3 (3-kuni −60.0 va −72.6) |
| ② Fabrika (4 mashina): odamlar soni · ishlab chiqarish · foyda | 16 kishi · 16 tonna · 400 ming von |
| ② 16 tonnaning eng kam xarajati · λ = chegaraviy xarajat | 113.14 · 7.07 (qo'shimcha 1 tonna xarajatiga mos) |
| ② Bellashuvda tekshiruv xatosi: birinchi tartib hadi · AbaBot (x₂²) · drozofila (x₁·x₂) | 2.228 · 1.209 · 0.094 |

计划文档：`plan/最优化第一步_构成方案_v3.md`，封面说明：`plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ru"></a>

# Чаша на осях координат — оптимизация модели на 3D-карте

Комментарии лаборатории: оптимизация модели на 3D-карте, где веса — оси, а ошибка — высота. Есть также вводная серия **«Первый шаг к оптимизации»** для тех, кто впервые видит производные: ⓪ Оптимизация в моделях ИИ → ① А вы любите производные? → ② От фабрики до ИИ. Следует стилю ai-lab-explainer v1.14 («дневная лаборатория», белый фон). Ведут доктор, помощник Хару, исследователь-дрозофила, АбаБот и стажёры Сия и Моа.

- Сайт: https://adminmrobo.github.io/optimization_3d_map/index.ru.html
- Автор: Ан Санъсун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Сверху полоса «Впервые с производными? → Первый шаг к оптимизации» и значки сложности (лица Хару в четырёх степенях: прогулка, подъём, восхождение, скалолазание), ниже части 1–3 с карточками. Все шесть карточек имеют превью и значок сложности. | — |
| Первый шаг ⓪ (введение) | `first_step_0.html` | Оптимизация в моделях ИИ — 0.1 расчёт одного нейрона, 0.2 панель повторного обучения, 0.3 табель обучения и проверки, 0.4 перенастройка на фабрике B → «Как понять, куда исправлять?» ведёт к ① | — |
| Первый шаг ① (введение) | `first_step_1.html` | А вы любите производные? — пролог → разминка (повторение наклона) → глава 1 зачем (мгновенное изменение, предел, нулевой наклон, частная/полная производная) → глава 2 история (хронология, предел, предельная революция) → глава 3 хлебная фабрика (выручка, издержки, прибыль, MR = MC, точка остановки) | Чем больше печь, тем выгоднее? → дрозофила выигрывает (F) |
| Первый шаг ② (введение) | `first_step_2.html` | Глава 4 фабрика (ещё один работник, лагранжиан и λ = предельные издержки, теорема Эйлера, дифференциальные уравнения) → глава 5 ИИ (градиентный спуск и мини-игра «шарик в чашу», цепное правило и обратное распространение, конструирование признаков, регуляризация) → эпилог (время и издержки — в серии о производстве) | Достаточно ли добавить квадраты? → дрозофила выигрывает (F) |
| Часть 1 · Математика | `1_math_map.html` | ① Сечение и один шаг ② Градиент и нормаль (флагшток и тень) ③ Гессиан, собственные значения и предел шага ④ Седловая точка (чипсы) ⑤ Якобиан и обратное распространение ⑥ Идти вдоль ограды (множители Лагранжа, теневая цена) | Нулевой наклон — это дно? → дрозофила выигрывает (F) |
| Часть 2 · Лаборатория | `2_experiment_lab.html` | ① Размер батча (гонка трёх шариков) ② Предел скорости обучения ③ Срез нейросети с 4416 весами ④ Эпохи и переобучение | Маленький батч или полный? → условно (C) |
| Часть 3 · Поле стрелок (введение) | `3_arrow_field.html` | Настоящее пространство x, y, z: ① частная производная (термометр) ② градиент (компас, поверхности уровня) ③ дивергенция (коробка-сетка, краска) ④ ротор (флюгер) ⑤ лапласиан (шесть соседей) | Можно ли по виду понять, крутится ли флюгер? → дрозофила выигрывает (F) |

Все семь страниц — один HTML-файл на белом фоне (внешний запрос — только шрифт). 3D нарисован на Canvas 2D; можно тянуть мышью или крутить кнопками вида и стрелками. Внизу страницы — указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Язык

Эта серия доступна в оригинале на корейском и в шести иностранных версиях.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется его версия. Если вы зашли по адресу перевода, страница откроется как есть.
- Можно добавить `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права

- Четыре инфографики matharium (геометрия поверхности «чипсы», векторные операторы дифференцирования, оператор набла — основа части 3, градиент·якобиан·гессиан), видео matheorems (якобиан и нормаль графа поверхности), Machine Learning from Scratch эпизоды 39 и 43 (Facebook Reels) — материалы, предоставленные пользователем. Исходные рисунки, видео и код в репозиторий не включены; все 3D-карты и графики нарисованы заново.
- Цифры из описаний эпизодов 39 и 43 проверены запуском кода из видео (сверка в блоке проверки части 2). Эксперименты на странице — новый код с теми же идеями, поэтому цифры немного отличаются.
- Статьи: Dauphin и др. (2014), Li и др. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal и др. (2017), He и др. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Вводная серия: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894), HET website, материалы по истории анализа (Il Giardino di Archimede, Wikipedia).
- Адреса и даты исходных публикаций инфографик и видео, предоставленных пользователем, пока не получены, поэтому указано «не подтверждено».
- Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ahn Sangsun.

## Папка

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Пересборка: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Основные числа (пояснительная модель, фиксированное зерно)

| Эксперимент | Значение |
|---|---|
| Дно чаши одного нейрона (w, b), ошибка | (2.00, 1.01), 1.037 |
| Собственные значения гессиана · предел скорости обучения 2/λmax | 1.99 · 5.99 · 0.334 |
| Ошибка после просмотра 1000 карточек: полный батч / батч 10 | 8.020 / 1.068 |
| Ошибка после 100 шагов: полный батч / батч 100 / батч 10 | 1.037 / 1.039 / 1.068 |
| Ошибка в точке остановки у седла: дрозофила / АбаБот | 0.000 / 1.000 |
| Ошибка на валидации нейросети (4·64·64·1, 4416 весов) за 20 эпох: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Переобучение (40 примеров для обучения): эпоха минимума проверки · после 1 500 эпох обучение / проверка | 5 · 0.0002 / 0.243 |

## Обложки

У всех трёх страниц есть обложки (`img/`, WebP 1600·960). Исходные PNG лежат в `img/src/`, описание промптов — в `COVER_PROMPTS_optimization_3d_map.md`.

## Изменения

- v2.8 (2026-11-22): в главах 1–3 добавлен «Угол ИИ — можно ли верить этому ответу?» (после поединка, перед итогами; в оглавлении вверху — «ИИ-суждение»). Один ответ ИИ, оформленный для объяснения, содержит три ложных утверждения → сначала свой вывод → в раскрывающемся блоке вердикт Доктора и числа-обоснования. Глава 1: шаг 0.5 (предел 2 ÷ 5.99 ≈ 0.334, множитель около −2.0), нулевой наклон = дно?, отрицательные собственные значения. Глава 2: выбор последней модели только по ошибке на обучении (ранняя остановка), «большой батч всегда лучше?», «обычно 0.1». Глава 3: спираль (y, x, 0), расходимость Сэма 1? (на самом деле 3), наклон цилиндра по углу без изменений? (делится на расстояние).
- v2.7 (2026-11-22): вторая волна расширения в главах 1–3 — по замечанию «формул много» принцип «сначала словами, потом числом, формулы в раскрывающемся блоке». ① Формулы в главах 1 и 3 (①–⑥) переписаны словами, исходные формулы убраны в «Если нужны формулы (можно пропустить)» (глава 1 ②: касательная и внешнее произведение, ③: симметрия гессиана и Ньютон, ④: гиперболический параболоид, ⑤: якобиан, ⑥: условие Лагранжа и теневая цена, поединок рельефа / глава 3 ⑥: три системы координат для градиента и т.д.). ② 12 оранжевых блоков «Ассистент спросит за тех, кто не любит формулы» (глава 1 ①–⑥, глава 3 ①, ③, ④, ⑤, ⑥): вопрос ассистента → сначала словами → раздел школьной математики → «Попробуем на числах» (нумерованные шаги) → таблица частей формулы (раскрывается) → итог ассистента. Все числа пересчитаны: шаги 0.25, 0.75, 1.1 с множителями 0.5, −0.5, −1.2; x + y на окружности максимум 1.414, λ 0.707; коробка Сэма 0.024 ÷ 0.008 = 3. ③ Повторение за 30 секунд (наклон и частные производные в главе 1, ∇ и ∂ в главе 3), в трёх строках главы 2 добавлено «формулы знать не обязательно». ④ Названия экспериментальных меток переведены на понятный язык («∂f/∂u» → «наклон по u», «λ₁» → «кривизна 1 (λ₁)», «6 × (среднее − центр) ÷ h² ≈ ∇²f» → «значение по среднему соседей»), в таблице ∇ и тегах главы 3 название идёт первым. ⑤ Межстрочный интервал 1.8. Число вопросов в викторине и узлов индекса знаний не изменилось.
- v2.6 (2026-11-22): учтены замечания персоны по 1–5 — ② в таблице итогов сначала «словами», формулы после; перед мини-игрой, Σ в эпилоге и уравнением Эйлера–Лагранжа добавлена фраза простыми словами; в 5.4 пояснение выпуклости, в 4.2 разбор линий равного объёма и равных издержек; блок «Почему выбираем этот метод» на телефоне (до 760px) свёрнут по умолчанию; два рабочих блока (① 3.3 работа в межсезонье, ② 4.2 смета с заданным объёмом поставки). ⓪ Добавлена обложка в стиле пиксель-арт fs_cover_00 (подпись в облачке «каждый раз в какую сторону поворачиваем?» — текст в HTML).
- v2.5 (2026-11-22): Первые шаги ⓪ (v1.2) · ① (v1.6) · ② (v1.4) получили расширение «Лаборатория» (ai-lab-extend): после заголовка добавлен блок «Для тех, кто здесь впервые — три строки об этой странице» (что это, зачем и для какой работы, плюс расшифровка сокращений и знаков), в 20 шагах с формулами добавлены «Зачем нужен этот метод» и «Ассистент, которому трудно даются формулы, спрашивает сам» (школьный раздел математики, таблица частей формулы, проверенные численные примеры), а также 20 диалогов по шагам (включая уточняющий вопрос Доктора, проверяющий поспешный вывод АбаБота). Тексты собраны в `build/extend_data.py` → `build/extend.json` и вставляются `build.js`. По всей серии слова для разделов заменены на «шаг», «место», «пункт» (включая текст модуля указателя знаний kgx.js), «пробиваясь снизу вверх» → «поднимаясь снизу и переваливая наверх». В ссылке внизу ② название изменено на «А вы любите производные?».
- v2.4 (2026-11-19): Первые шаги ⓪ (v1.1) и ① — учтены замечания персоны-оценщика: в ⓪ величина числа параметров исправлена на «сотни миллиардов и более», строка вычисления 0.2 переписана словами («увеличиваем w / уменьшаем w»), формула ∂ свёрнута в «Посмотреть формулу»; добавлены пояснения о скорости обучения, кросс-энтропии, сдвиге распределения и ложной тревоге; в табеле 0.3 — строка ложной тревоги и фраза «точность, выбранная по валидации, оптимистична»; добавлена полоска с персонажами; подпись к рисунку больше не зависит от раскладки. ① (v1.5) — в начале краткое резюме ⓪. LECTURE_GUIDE переписан как 3 занятия по вводному курсу (план занятий ⓪ и таблица ответов на викторину), добавлена инструкция к обложке fs_cover_00.
- v2.3 (2026-11-18): Вводную часть 0 (0.1–0.4) первого шага ① вынесли в новую вступительную часть **⓪ Оптимизация в моделях искусственного интеллекта** (`first_step_0.html`, `build/p6.src.html`, указатель знаний kg_6, refs_6, meta_6). ① (v1.4) переименован в «А вы любите производные?» и начинается с пролога; ② переименован в «От завода до искусственного интеллекта». Название серии: «Первые шаги оптимизации». В оглавление добавлена карточка ⓪ (предпросмотр карты ошибок обучения и траектории, прогулка).
- v2.1 (2026-11-18): В пункт 5.1 первого шага ② добавлена мини-игра «Одним шагом заведи мяч на дно чаши»: θ ← θ − η∇L в четырёх вариантах. 1 Круглая чаша (L = w₁² + w₂², 10 шагов, расстояние (1 − 2η) раз — при η = 0.5 сразу, при η > 1 выпрыгивает). 2 Вытянутая чаша (0.5w₁² + 4w₂², 25 шагов: крутая ось задаёт η < 0.25, пологая определяет число шагов, рекорд 14). 3 Туман (та же чаша, но скрыты контуры и дно, видны только стрелка −∇L под ногами и потеря, η можно менять на ходу). 4 Шар с инерцией (0.5w₁² + 12.5w₂², 20 шагов; при β = 0 невозможно, при η = 0.06, β = 0.7 — 11 шагов). Три звезды на уровень (до 12, сохраняются в браузере), после каждого результата — пояснения Рауля, Моа и Доктора, каждый шаг записывается формулой. Вопрос викторины (крутая ось задаёт предел шага), проверка code/check_game51.js, в LECTURE_GUIDE обновлена таблица ответов.
- v2.0 (2026-11-18): В части 3 (v1.2) добавлен пункт ⑥ «Криволинейные координаты сами меняются — ∇ на цилиндре и сфере». Это самый сложный уровень серии, «адский», Рауль на рисунке E21 с водопадом слёз (img/diff_haru_5.webp). 3D-эксперимент: при переключении декартовых, цилиндрических и сферических координат стрелка ∇V остаётся на месте (отклонение 0°), меняются только базисные векторы и компоненты; стрелка, в которой забыли масштабный множитель (оранжевый пунктир), отклоняется на угол. Эксперимент с длиной дуги r·Δθ, множители (1, r, 1) и (1, r, r sin θ), предупреждение о нотации (θ — азимут у цилиндра, полярный угол у сферы, в разных книгах θ и φ меняются местами), допущение r = 0, sin θ = 0, связь с масштабированием признаков и естественным градиентом, два вопроса викторины, источник [6] @matheorems (только композиция, рисунки новые). В оглавлении на карточке части 3 добавлен значок «адский», в описании сложности — строка про адский уровень. В code/check_numbers3.js добавлена проверка ⑥.
- v1.9 (2026-11-16): В части 1 (v1.5) добавлен пункт ⑥ «Идти вдоль ограды — множители Лагранжа». На 3D-поверхности показана кривая ограничения в форме окружности (красным) и оптимальная точка, на контурной карте сверху — эксперимент с углом между ∇f и ∇g (неровный участок / пример f = x + y), два кандидата (максимум и минимум) и допущение ∇g ≠ 0, система из n + 1 уравнения, λ = теневая цена (при расширении ограды df*/dc = λ), предупреждение о нотации (отличать от собственного значения λ в ③), два вопроса викторины, источник [19] matharium «Lagrange Multipliers» (только композиция, рисунки новые). В первых шагах ② в пп. 4.2 и 5.4 добавлен мост к ⑥ части 1. В code/check_numbers.js добавлена проверка ⑥.
- v1.8.2 (2026-11-16): Превью карточек ① и ② в первых шагах заменены на такие же 3D-карты, как в частях 1–3: ① — касательная к холму и вершина с нулевым наклоном; ② — сечения четырёх станков на поверхности выпуска Q = 2√(LK), при L = 16 рабочих.
- v1.8.1 (2026-11-16): Переназначены значки сложности — часть 1 «Спуск» (чаша), часть 2 «Восхождение», часть 3 «Скалолазание» (чем больше номер части, тем сложнее). Надпись «Вводный» на карточке части 3 удалена.
- v1.8 (2026-11-16): Название первых шагов изменено на «Первые шаги оптимизации — начиная с производных». Первые шаги ① v1.3 — добавлена вводная часть 0: 0.1 Общая картина нейросети и один нейрон (0.2 · 0.5 · 0.43 → 0.608; инфографика взята только как образец порядка, рисунок новый), 0.2 Динамическая панель обучения нейрона, отвечающего за бракованную ячейку батареи (траектория на 3D-карте ошибки, ошибка обучения и валидации, на каждом шаге — градиент и поправка), 0.3 Табель по нескольким показателям (минимум на валидации на 16-м шаге против 300-го — ошибка обучения низкая, но один брак пропущен), 0.4 «Пивотинг» = вернуться и перенастроиться заново (завод B: как есть, с нуля, продолжить с исправлением), три вопроса викторины, источники [10] и [11]. Повторение градиента переименовано в «разминку». В оглавлении на двух карточках первых шагов — превью-рисунки, на всех пяти карточках — значок сложности с мимикой Рауля (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Добавлены градиент, якобиан и гессиан — в части 1 (v1.4) в резюме добавлена таблица сравнения трёх объектов и «нить, связывающая их» (транспонирование и гессиан = якобиан градиента, определённость, обозначения), в ③ — симметрия гессиана (теоремы Клеро и Шварца), гессиан и метод Ньютона с кнопкой «шаг Ньютона» (останавливается и в седловой точке), один вопрос викторины; в ⑤ — JVP и VJP; в блоке ② — предупреждение о нотации ∇² для ∇, источники [14]–[18]. В части 3 (v1.1) — предупреждение о обозначении лапласиана, в первых шагах ② (v1.2) — мост от 5.3 к гессиану. В указатель знаний добавлено 6 утверждений, исправлено неверное имя автора в источнике (Wikipedia).
- v1.6.3 (2026-11-16): Карточка ahnboat.xyz теперь открывает оглавление (index.html). Первые шаги ① v1.2 — после пункта 3.1 добавлена сцена «Продали много, почему прибыль упала?» (Сия, Моа, Рауль → АбаБот: «Надо выбрать, какой выпуск даёт самую большую прибыль!»), в 3.1 добавлено объяснение «если затраты растут быстрее выручки, прибыль падает», а сражение переформулировано как «откроем ли завод в день, когда он работает в убыток?» (точка остановки производства), чтобы оно связывалось с открытием АбаБота.
- v1.6.2 (2026-11-16): Учтены замечания персоны-оценщика для первых шагов ① и ② (обе страницы v1.1): в эпилоге «уравнение Эйлера» исправлено на уравнение Эйлера–Лагранжа вариационного исчисления и принцип максимума для оптимального управления, добавлено пояснение о трёх разных «Эйлерах»; в 5.1 исправлены формулировки для скорости обучения 0.95 и 0.5; в 5.4 явно указана пара λ и радиус ограды c; в 4.4 градиентный спуск = скольжение без инерции; в 5.1 причина изменена на «нет формулы, которая сразу даёт решение для нулевого градиента»; в 5.3 доработано предложение о нелинейности; в ① 1684 год везде заменён на «первое издание»; в 1.2 явно указано h = 1 для секущей; в ползунках и таблицах сражений добавлены единицы (тыс. won, млн won, won); в сражении хлебного завода добавлено объяснение вердикта «оба в убытке».
- v1.3 (2026-11-14): Учтены три обложки (оглавление, часть 1 и часть 2).
- v1.2 (2026-11-14): Применён навык лаборатории v1.14 — цветовые токены раздела 8-2 (белый фон, заливка -soft, цвета персонажей), правила кнопок, сетка канваса и цвета отметок, модуль указателя знаний v1.14, инструкция к обложке в сезонной формулировке v1.14.
- v1.1 (2026-11-14): Учтены замечания персоны-оценщика — белый фон, распределение правильных ответов викторины по позициям, кнопки ракурса 3D и управление стрелками, ползунок точки для якобиана, обобщение «отхода» в седловом сражении на направление собственного вектора с отрицательным собственным значением, усиление источников в блоке генеративного ИИ, пояснение о количестве шагов в числовом резюме части 2, рекомендация порядка чтения для новичков и однострочная интуиция, комментарий о способе подгонки масштаба сечения, сетка карточек на мобильных, блоки практики (момент, Adam, расписания скорости обучения), методичка для преподавателя, скрытие значка на запасной обложке.

## Основные числа части 3 (поясняющая модель)

| Эксперимент | Значение |
|---|---|
| Источник (x, y, z): (вытекает − втекает) ÷ объём в ячейке · формула ∇·F | 3.00 · 3 |
| Ускоряющийся поток (x, 0, 0): стрелки параллельны, но дивергенция ненулевая | 1.00 |
| Вихрь (−y, x, 0): скорость вращения вокруг оси z · ротор | 1.00 · (0, 0, 2) |
| Объём капли краски, через 0.5 с от источника | в 4.48 раза = e^(3 × 0.5) |
| Лапласиан: чаша · купол · седло x² + y² − 2z² | 6 · −6 · 0 |
| Угаданных сражений: Моа (вычисление ротора) · АбаБот (по внешнему виду) | 4/4 · 2/4 |

## Основные числа первых шагов оптимизации (поясняющие примерные значения)

| Эксперимент | Значение |
|---|---|
| ① Хлебный завод (цена 20 тыс. won): оптимальный выпуск · прибыль | 10 штук · 40 тыс. won (при 15 штуках −60 тыс. won) |
| ① Точка остановки производства (минимум AVC) · точка безубыточности (минимум ATC) | 8.75 · 15.85 (тыс. won) |
| ① Сумма прибыли за три дня сражения: Моа (MR = MC + остановка) · АбаБот (MR = MC, всегда открыт) | −36.8 · −49.3 (на 3-й день −60.0 против −72.6) |
| ② Завод (4 станка): число рабочих · выпуск · прибыль | 16 рабочих · 16 т · 400 тыс. won |
| ② Минимальные издержки при 16 т · λ = предельные издержки | 113.14 · 7.07 (совпадает с добавочными издержками на 1 т) |
| ② Ошибка валидации в сражении: линейный член · АбаБот (x₂²) · Моа (x₁·x₂) | 2.228 · 1.209 · 0.094 |

计划文档：`plan/最优化第一步_构成方案_v3.md`，封面说明：`plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="vi"></a>

# Cái bát trên hệ trục — tối ưu mô hình qua bản đồ 3D

Đây là bài giải thích của phòng thí nghiệm nhìn tối ưu mô hình trên bản đồ 3D với trọng số là trục tọa độ và sai số là độ cao. Cũng có **“Bước đầu tối ưu”** — ba phần nhập môn cho người mới về đạo hàm (⓪ Tối ưu trong mô hình AI → ① Bạn có thích đạo hàm không? → ② Từ xưởng đến AI). Theo kỹ năng ai-lab-explainer v1.14 (“Phòng thí nghiệm ban ngày”, nền trắng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot cùng thực tập sinh Sia và Moa dẫn dắt.

- Trang: https://adminmrobo.github.io/optimization_3d_map/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Băng “Nếu đạo hàm còn mới với bạn → Bước đầu tối ưu” ở đầu trang và bảng khuôn mặt độ khó (bốn cấp biểu cảm của Haru: đi dạo, dốc lên, leo núi, vách đá), bên dưới là phần 1–3 bát. Sáu thẻ đều có ảnh xem trước và huy hiệu độ khó | — |
| Bước đầu tối ưu ⓪ (mở đầu) | `first_step_0.html` | Tối ưu trong mô hình AI — 0.1 tính một nơ-ron, 0.2 bảng điều khiển học lặp, 0.3 bảng điểm huấn luyện/kiểm định, 0.4 chỉnh lại hướng ở xưởng B (pivot) → nối sang ① bằng “Sửa theo hướng nào thì ai chỉ?” | — |
| Bước đầu tối ưu ① (nhập môn) | `first_step_1.html` | Bạn có thích đạo hàm không? — Lời mở đầu → khởi động (ôn độ dốc) → chương 1 vì sao dùng (biến thiên tức thời, cận biên, độ dốc 0, đạo hàm riêng/toàn phần) → chương 2 lịch sử (dòng thời gian, giới hạn, cách mạng cận biên) → chương 3 xưởng bánh (doanh thu, chi phí, lợi nhuận, MR = MC, điểm ngừng sản xuất) | Nướng càng nhiều thì lãi càng cao? → Ruồi giấm thắng (F) |
| Bước đầu tối ưu ② (nhập môn) | `first_step_2.html` | Chương 4 xưởng (thêm một người, Lagrangian và λ = chi phí cận biên, định lý Euler, phương trình vi phân) → chương 5 AI (hạ gradient và trò chơi nhỏ “thả bóng vào bát”, quy tắc dây chuyền và lan truyền ngược, kỹ thuật đặc trưng phi tuyến vs tương tác, số hạng điều chuẩn) → hậu ký (thời gian và chi phí thuộc phần sản xuất) | Chỉ thêm số hạng bình phương là đủ? → Ruồi giấm thắng (F) |
| Phần 1 Toán | `1_math_map.html` | ① Mặt cắt và một bước ② Gradient và pháp tuyến (cờ và bóng) ③ Hessian, trị riêng và giới hạn bước ④ Điểm yên ngựa (khoai tây chiên) ⑤ Jacobian và lan truyền ngược ⑥ Đi dọc hàng rào (nhân tử Lagrange, giá bóng) | Độ dốc 0 có phải đáy không? → Ruồi giấm thắng (F) |
| Phần 2 Phòng thí nghiệm | `2_experiment_lab.html` | ① Kích thước batch (đua ba quả bóng) ② Giới hạn tốc độ học ③ Mặt cắt mạng nơ-ron 4.416 trọng số ④ Epoch và quá khớp | Batch nhỏ hay batch đầy? → Có điều kiện (C) |
| Phần 3 Cánh đồng mũi tên (nhập môn) | `3_arrow_field.html` | Trong không gian ba trục x·y·z thật: ① đạo hàm riêng (nhiệt kế) ② gradient (la bàn và mặt đẳng trị) ③ phân kỳ (hộp lưới và mực) ④ xoáy (chong chóng) ⑤ Laplacian (sáu nhà hàng xóm) | Nhìn hình dạng có biết chong chóng có quay không? → Ruồi giấm thắng (F) |

Cả bảy trang đều là một file HTML nền trắng (ngoài một phông chữ). 3D vẽ trực tiếp bằng Canvas 2D; kéo hoặc dùng nút góc nhìn và phím mũi tên để xoay. Cuối trang có chỉ mục tri thức (`#kg`) và gói xuất ontology/thư mục (`#export`).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền

- Bốn infographic matharium (hình học yên khoai tây chiên bề mặt cong, toán tử đạo hàm vector, toán tử nabla (Del) — nền của phần 3, gradient–Jacobian–Hessian), video matheorems (Jacobian và pháp tuyến của mặt đồ thị), Machine Learning from Scratch tập 39 và 43 (Facebook Reels) — là tài liệu do người dùng cung cấp. Không đưa hình, video hay mã gốc vào kho này; 3D và đồ thị đều vẽ lại mới.
- Các con số trong phần mô tả tập 39 và 43 được xác nhận bằng cách chạy lại đúng mã trong video (hộp kiểm chứng phần 2). Thí nghiệm trên trang là mã viết lại theo cùng ý tưởng nên số hơi khác.
- Bài báo: Dauphin và cộng sự (2014), Li và cộng sự (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal và cộng sự (2017), He và cộng sự (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Bước đầu: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) và trang HET, tài liệu lịch sử giải tích (Il Giardino di Archimede, Wikipedia).
- Địa chỉ và ngày đăng gốc của các tài liệu do người dùng cung cấp (infographic, video) chưa nhận được nên ghi là “chưa xác minh”.
- Tên nhân vật, thiết lập và hình ảnh thuộc về tác giả Ahn Sangsun, không được dùng nếu không có sự cho phép.

## Thư mục

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Tạo lại: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Các số liệu chính (mô hình minh họa, hạt giống cố định)

| Thí nghiệm | Giá trị |
|---|---|
| Đáy bát của một nơ-ron (w, b), sai số | (2.00, 1.01), 1.037 |
| Trị riêng Hessian · giới hạn tốc độ học 2/λmax | 1.99 · 5.99 · 0.334 |
| Sai số sau 1.000 thẻ: batch đầy / batch 10 | 8.020 / 1.068 |
| Sai số sau 100 bước: batch đầy / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Sai số nơi dừng ở điểm yên ngựa: Ruồi giấm / AbaBot | 0.000 / 1.000 |
| Sai số kiểm định mạng nơ-ron (4·64·64·1, 4.416 trọng số) sau 20 epoch: η 0,00001 / 0,1 / 10 | 0.261 / 0.0083 / 0.393 |
| Quá khớp (40 dữ liệu huấn luyện): epoch có sai số kiểm định thấp nhất · huấn luyện / kiểm định sau 1,500 epoch | 5 · 0.0002 / 0.243 |

## Ảnh bìa

Cả ba trang đều có ảnh bìa (`img/`, WebP 1600·960). Ảnh PNG gốc nằm trong `img/src/`, và chỉ dẫn là `COVER_PROMPTS_optimization_3d_map.md`.

## Nội dung đã sửa

- v2.8 (2026-11-22): Thêm "Góc phán đoán AI — có thể tin nguyên câu trả lời này không?" vào bát 1~3 (sau phần đối đầu, trước phần tóm tắt, mục "Phán đoán AI" trong mục lục đầu trang). Một câu trả lời AI mô phỏng chứa ba khẳng định sai → tự phán đoán trước → phán quyết của tiến sĩ và số liệu trong hộp gập. Phần 1: tốc độ học 0.5 (giới hạn 2 ÷ 5.99 ≈ 0.334, hệ số khoảng −2.0)·gradient 0 = đáy?·trị riêng âm. Phần 2: chọn mô hình chỉ bằng sai số huấn luyện (dừng sớm)·batch lớn luôn tốt?·"thường là 0.1". Phần 3: trường (y, x, 0) hình chong chóng·phân kỳ của nguồn là 1? (thực tế 3)·độ dốc theo góc trụ giữ nguyên? (chia cho quãng đường).
- v2.7 (2026-11-22): Áp dụng đợt mở rộng lab thứ 2 cho Bát 1~3 — theo ý kiến rằng có quá nhiều công thức, nên làm theo nguyên tắc "nói bằng lời trước, cho một lần bằng số, phần công thức thì gấp lại". ① Đã viết lại câu chứa công thức trong Bát 1 ②~⑥ và Bát 3 ①~⑥ thành lời; công thức gốc đưa vào hộp gấp có nhãn 「Nếu xem bằng công thức (không biết cũng được)」 (Bát 1 ②: giải thích tiếp tuyến và tích ngoài; ③: đối xứng Hessian và Newton; ④: mặt parabol hypebol; ⑤: Jacobian; ⑥: điều kiện Lagrange và giá bóng; Địa hình đối đầu / Bát 3 ⑥: gradient trong ba hệ tọa độ, v.v.). ② Đã thêm 12 hộp màu cam 「Trợ lý không giỏi toán công thức sẽ hỏi thay bạn」 (Bát 1 ①~⑥, Bát 3 ①·③·④·⑤·⑥) — câu hỏi của trợ lý → nói bằng lời trước → đơn vị toán ở trường → thử làm một lần bằng số (các bước đánh số) → bảng mảnh công thức (gấp) → trợ lý tóm tắt. Mọi con số đã được tính lại để kiểm tra (ví dụ: bước 0.25·0.75·1.1 có hệ số 0.5·−0.5·−1.2; giá trị x + y lớn nhất trên đường tròn 1.414, λ 0.707; hộp mẫu 0.024 ÷ 0.008 = 3). ③ Thêm 「Ôn tập 30 giây」 (Bát 1 về độ dốc và đạo hàm riêng, Bát 3 về ∇ và ∂); hộp 3 dòng của Bát 2 ghi thêm 「không cần biết công thức cũng được」. ④ Đổi tên ký hiệu thí nghiệm sang tiếng Việt: "∂f/∂u" → "độ dốc theo u", "λ₁" → "độ cong 1 (λ₁)", "6 × (trung bình − giữa) ÷ h² ≈ ∇²f" → "giá trị tính từ trung bình các điểm lân cận"; bảng ∇ và nhãn Bát 3 đưa tên lên trước. ⑤ Giãn dòng 1.8. Số câu đố và số nút trong chỉ mục tri thức giữ nguyên.
- v2.6 (2026-11-22): Phản hồi kiểm tra persona bổ sung nhiệm vụ 1–5 — ② đưa bảng tóm tắt “nói bằng lời” lên trước, công thức xuống sau; thêm một dòng lời trước luật trò chơi nhỏ, Σ hậu ký và Euler–Lagrange; giải thích 5.4 lồi, 4.2 đường đẳng lượng/đẳng phí; hộp “Vì sao dùng phương pháp này” mở ở trạng thái thu gọn trên điện thoại (≤760px); 2 hộp nghiệp vụ (① 3.3 vận hành dây chuyền mùa thấp điểm, ② 4.2 báo giá có sản lượng giao cố định). ⓪ Áp dụng bìa pixel fs_cover_00 (bong bóng “Mỗi lần sửa theo hướng nào?” là chữ HTML).
- v2.5 (2026-11-22): Mở rộng Bước đầu tiên ⓪(v1.2)·①(v1.6)·②(v1.4) bằng phần mở rộng phòng thí nghiệm (ai-lab-extend) — sau phần đầu có "Dành cho người mới — 3 dòng cho trang này" (nội dung·lý do·ứng dụng + giải thích viết tắt và ký hiệu), 20 bước có công thức có "Vì sao dùng phương pháp này" và "Trợ lý ngại toán sẽ hỏi thay bạn" (đơn vị toán phổ thông, bảng mảnh công thức, ví dụ số đã kiểm tra lại), và 20 đoạn hội thoại theo bước (có câu hỏi của Tiến sĩ kiểm tra kết luận vội vàng của AbaBot). Đưa lời thoại vào `build/extend_data.py` → `build/extend.json` và `build.js` chèn vào. Trong toàn bộ loạt, thay từ chỉ đơn vị phân mục và cách nói thang bậc bằng bước·vị trí·mục (kể cả văn bản mô-đun chỉ mục tri thức kgx.js), "đâm xuyên từ dưới lên" → "đi lên từ dưới và vượt qua". Đổi tên liên kết dưới ② thành "Hả… bạn có thích đạo hàm không?".
- v2.4 (2026-11-19): Bước đầu tiên ⓪(v1.1)·①(v1.5) phản ánh đánh giá persona — ⓪ sửa quy mô tham số thành "hàng trăm tỷ trở lên", đổi dòng tính 0.2 thành lời ("tăng/giảm w") và gập công thức ∂ vào "xem công thức", giải thích tốc độ học, cross-entropy, dịch chuyển phân phối và báo động giả, thêm dòng báo động giả vào bảng điểm 0.3 cùng một dòng "điểm chọn theo xác thực thường lạc quan", dải nhân vật, tiêu đề hình không phụ thuộc bố cục. ①(v1.5) thêm một dòng tóm tắt ⓪ ở đầu. Đưa LECTURE_GUIDE thành 3 tiết nhập môn (bảng tiết ⓪·bảng đáp án quiz), thêm chỉ dẫn bìa fs_cover_00 cho ⓪.
- v2.3 (2026-11-18): Tách 0 chương mở đầu (0.1~0.4) của ① Bước đầu tiên khỏi bài và lập **⓪ Tối ưu hóa trong mô hình trí tuệ nhân tạo** (`first_step_0.html`, `build/p6.src.html`, chỉ mục tri thức kg_6·refs_6·meta_6). ①(v1.4) đổi tiêu đề thành "Hả… bạn có thích đạo hàm không?" và bắt đầu từ phần mở đầu, ② đổi tiêu đề thành "Từ nhà máy đến trí tuệ nhân tạo". Tên loạt là "Bước đầu tiên tối ưu hóa". Thêm thẻ ⓪ vào mục lục (xem trước bản đồ sai số huấn luyện và đường học, dạo chơi).
- v2.1 (2026-11-18): Thêm trò chơi nhỏ "Đưa quả bóng vào đáy bát bằng một bước" vào mục 5.1 của ② — cấu trúc 4 phần với θ ← θ − η∇L: 1 Bát tròn (L = w₁² + w₂², 10 bước, khoảng cách (1 − 2η) lần — η = 0.5 thì một bước, η > 1 thì bật ra ngoài), 2 Bát dài (0.5w₁² + 4w₂², 25 bước, trục dốc quyết định η < 0.25 và trục thoải quyết định số bước, tối đa 14 bước), 3 Sương mù (cùng bát nhưng ẩn bát và lỗ, chỉ hiện mũi tên −∇L dưới chân và mất mát, có thể đổi η giữa chừng), 4 Quả bóng có đà (0.5w₁² + 12.5w₂², 20 bước, β = 0 thì không thể, η = 0.06·β = 0.7 thì 11 bước). Ba cấp sao (tối đa 12 sao, lưu trong trình duyệt), mỗi lần phán đoán có giải thích của Haru·Moa·Tiến sĩ, mỗi bước ghi lại công thức. Thêm 1 câu quiz (trục dốc quyết định giới hạn bước), kiểm tra bằng code/check_game51.js, cập nhật bảng đáp án LECTURE_GUIDE.
- v2.0 (2026-11-18): Thêm ⑥ "Tọa độ tự uốn — ∇ trên hình trụ·mặt cầu" vào Tập 3(v1.2), bài khó nhất loạt "Hell Gate" với E21 Haru thác nước đẫm nước mắt (img/diff_haru_5.webp). Thí nghiệm 3D — đổi giữa Descartes·trụ·cầu mà mũi tên ∇V vẫn y nguyên (chênh 0°), chỉ có vectơ đơn vị và thành phần thay đổi, mũi tên bỏ quên hệ số (nét đứt cam) lệch góc. Thí nghiệm độ dài cung r·Δθ, hệ số (1, r, 1)·(1, r, r sin θ), lưu ý ký hiệu (θ: hình trụ là góc phương vị, hình cầu là góc cực, mỗi sách đổi θ·φ), giả định r = 0·sin θ = 0, liên hệ với chuẩn hóa đặc trưng·gradient tự nhiên, 2 câu quiz, nguồn [6] @matheorems (chỉ tham khảo cấu trúc, vẽ mới). Mục lục: thẻ Tập 3 có huy hiệu Hell Gate, mô tả độ khó có một dòng Hell Gate. Thêm kiểm tra ⑥ vào code/check_numbers3.js.
- v1.9 (2026-11-16): Thêm ⑥ "Đi dọc hàng rào — nhân tử Lagrange" vào Tập 1(v1.5) — đường cong ràng buộc hình tròn (đỏ) và điểm tối ưu trên mặt cong 3D, thí nghiệm góc giữa ∇f·∇g trên đường đồng mức nhìn từ trên (đất cong / ví dụ f = x + y), hai ứng viên (cực đại·cực tiểu) và giả định ∇g ≠ 0, hệ n + 1 phương trình, thí nghiệm λ = giá bóng (nới hàng rào thì df*/dc = λ), lưu ý ký hiệu (phân biệt với trị riêng λ ở ③), 2 câu quiz, nguồn [19] matharium "Lagrange Multipliers" (chỉ tham khảo cấu trúc, vẽ mới). Bắc cầu từ ② 4.2·5.4 đến ⑥ Tập 1. Thêm kiểm tra ⑥ vào code/check_numbers.js.
- v1.8.2 (2026-11-16): Thay ảnh xem trước thẻ ①·② Bước đầu tiên bằng bản đồ 3D giống Tập 1~3 — ① tiếp tuyến trên mặt đồi và đỉnh có độ dốc 0, ② bốn máy cắt ngang mặt sản lượng Q = 2√(LK) với L = 16 người.
- v1.8.1 (2026-11-16): Gán lại huy hiệu độ khó — Tập 1 bát là Dốc xuống, Tập 2 là Leo núi, Tập 3 là Vách đá (số tập càng lớn càng khó). Xóa chữ "Nhập môn" trên thẻ Tập 3.
- v1.8 (2026-11-16): Đổi tên Bước đầu tiên thành "Tối ưu hóa — Bắt đầu từ đạo hàm". Bước đầu tiên ① v1.3 — thêm chương mở đầu 0: 0.1 bức tranh lớn về mạng nơ-ron và một nơ-ron (0.2·0.5·0.43 → 0.608, lấy thứ tự từ infographic nhưng vẽ mới), 0.2 bảng điều khiển học lặp của nơ-ron pin lỗi (đường đi trên bản đồ sai số 3D, sai số huấn luyện·xác thực, độ dốc và lượng sửa mỗi bước), 0.3 bảng điểm nhiều mặt (điểm xác thực thấp nhất ở 16 bước vs 300 bước — sai số huấn luyện thấp nhưng bỏ sót 1 pin lỗi), 0.4 Pivoting = quay lại chỉnh đốn (nhà máy B: giữ nguyên·làm lại từ đầu·sửa tiếp), 3 câu quiz, nguồn [10]·[11]. Ôn tập độ dốc thành "khởi động". Mục lục: hai thẻ Bước đầu tiên có ảnh xem trước, cả năm thẻ có huy hiệu độ khó với biểu cảm Haru (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Phản ánh gradient·Jacobian·Hessian — tổng kết Tập 1(v1.4) có bảng so sánh ba khái niệm và "dòng nối ba khái niệm" (chuyển vị·Hessian = Jacobian của gradient·phân loại xác định dấu·ký hiệu), ③ đối xứng Hessian (Clairaut·Schwarz) và Hesse với tiêu chuẩn Sylvester·phương pháp Newton và nút "Một bước Newton" (dừng cả trên yên ngựa)·1 câu quiz, ⑤ JVP·VJP, lưu ý ký hiệu ∇² trong hộp ∇ ở ②, nguồn [14]~[18]. Lưu ý ký hiệu cho chỗ Laplacian ở Tập 3(v1.1), Bước đầu tiên ②(v1.2) 5.3 làm cầu nối đến Hessian. Thêm 6 chủ đề vào chỉ mục tri thức, sửa tên tác giả nguồn bị lỗi (Wikipedia).
- v1.6.3 (2026-11-16): Thẻ ahnboat.xyz mở ra mục lục (index.html). Bước đầu tiên ① v1.2 — sau 3.1 thêm cảnh "Bán nhiều mà sao tiền lãi lại giảm?" (Sia·Moa·Haru → AbaBot "Phải chọn số lượng nào lãi nhiều nhất đây!"), 3.1 thêm giải thích "nếu chi phí tăng nhanh hơn doanh thu thì lợi nhuận giảm", đổi phần đối đầu thành "Ngày lỗ có nên vẫn mở cửa không?" (điểm ngừng sản xuất) để nối với nhận thức của AbaBot.
- v1.6.2 (2026-11-16): Phản ánh đánh giá persona cho Bước đầu tiên ①·② (v1.1 mỗi trang) — sửa "phương trình Euler" trong phần kết thành phương trình Euler–Lagrange của phép biến phân·nguyên lý cực đại của điều khiển tối ưu, thêm chú thích phân biệt "ba lần Euler", sửa lời phán đoán tốc độ học 0.95·0.5 ở 5.1, ghi rõ cặp λ và bán kính hàng rào c ở 5.4, 4.4 làm rõ gradient descent = trượt không quán tính, 5.1 sửa lý do thành "không có công thức giải đạo hàm bằng 0 một lần", làm rõ câu phi tuyến ở 5.3, ① thống nhất 1684 là "lần xuất bản đầu", ghi h = 1 cho cát tuyến ở 1.2, ghi đơn vị cho thanh trượt và bảng đối đầu (nghìn won·vạn won·won), giải thích phán đoán "cả hai đều lỗ" của đối đầu nhà máy bánh.
- v1.3 (2026-11-14): Phản ánh ba hình bìa (mục lục·Tập 1·Tập 2).
- v1.2 (2026-11-14): Áp dụng kỹ năng phòng thí nghiệm v1.14 — mã màu 8-2 (nền trắng·nền -soft·màu nhân vật), quy tắc nút, lưới canvas và màu con dấu, bản mô-đun chỉ mục tri thức v1.14, chỉ dẫn bìa đổi thành câu mùa v1.14.
- v1.1 (2026-11-14): Phản ánh đánh giá persona — nền trắng, phân tán vị trí đáp án quiz, nút góc nhìn 3D và phím mũi tên, thanh trượt điểm Jacobian, khái quát hóa việc né theo hướng vectơ riêng âm cho đối đầu yên ngựa, bổ sung nguồn cho hộp AI tạo sinh, ghi số bước trong tóm tắt số của Tập 2, hướng dẫn thứ tự cho người mới·trực giác một dòng, chú thích cách khớp kích thước tiết diện, lưới thẻ di động, hộp thực hành (momentum·Adam·lịch tốc độ học), hướng dẫn giảng viên, ẩn huy hiệu bìa thay thế.

## Số liệu chính Tập 3 (mô hình minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| Mẫu (x, y, z): tính hộp (ra − vào) ÷ thể tích · công thức ∇·F | 3.00 · 3 |
| Dòng nhanh dần (x, 0, 0): mũi tên song song nhưng vẫn phân kỳ | 1.00 |
| Xoáy (−y, x, 0): tốc độ cánh quạt trục z · độ xoáy | 1.00 · (0, 0, 2) |
| Thể tích hộp mực, 0.5 giây sau nguồn | 4.48 lần = e^(3 × 0.5) |
| Laplacian: bát · vòm · yên ngựa x² + y² − 2z² | 6 · −6 · 0 |
| Số đáp án đúng đối đầu: ruồi giấm (tính độ xoáy) · AbaBot (nhìn hình dạng) | 4/4 · 2/4 |

## Số liệu chính Bước đầu tiên tối ưu hóa (ví dụ minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| ① Nhà máy bánh (giá 20 nghìn won): sản lượng tối ưu · lợi nhuận | 10 mẻ · 40,000 won (15 mẻ thì −60,000 won) |
| ① Điểm ngừng sản xuất (AVC thấp nhất) · điểm hòa vốn (ATC thấp nhất) | 8.75 · 15.85 (nghìn won) |
| ① Tổng lợi nhuận ba ngày đối đầu: ruồi giấm (MR = MC + ngừng) · AbaBot (MR = MC, luôn mở) | −36.8 · −49.3 (ngày 3: −60.0 vs −72.6) |
| ② Nhà máy (4 máy): số người · sản lượng · lợi nhuận | 16 người · 16 tấn · 400,000 won |
| ② Chi phí tối thiểu cho 16 tấn · λ = chi phí biên | 113.14 · 7.07 (khớp với chi phí thêm 1 tấn) |
| ② Sai số xác thực đối đầu: số hạng bậc nhất · AbaBot (x₂²) · ruồi giấm (x₁·x₂) | 2.228 · 1.209 · 0.094 |

计划文档：`plan/最优化第一步_构成方案_v3.md`，封面说明：`plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 座標軸の上の器 ― 3Dマップで見るモデルの最適化

重みを座標軸に、誤差を高さにした3D地図の上でモデル最適化を見る研究室の解説です。微分が初めての方のための入門3編「最適化はじめの一歩」(⓪ 人工知能モデルでの最適化 → ① もしかして…微分がお好きですか? → ② 工場から人工知能まで)もあります。研究室スキル ai-lab-explainer v1.14(「昼の研究室」、白background)に従います。博士・助手のハル、ショウジョウバエ研究員、アバボットと、インターンのシア・モアが進行します。

- サイト: https://adminmrobo.github.io/optimization_3d_map/index.ja.html
- 執筆 安相善((株)M-Robo 代表)・[著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 一番上の「微分が初めてなら → 最適化はじめの一歩」の帯と難易度の顔表(ハルの表情4段階: 散歩・坂道・登山・岩壁)、その下に器の1〜3編。カード6枚すべてに予告の絵と難易度バッジ | — |
| 最適化はじめの一歩 ⓪(導入) | `first_step_0.html` | 人工知能モデルでの最適化 — 0.1 ニューロン一つの計算、0.2 反復学習ダッシュボード、0.3 訓練・検証の成績表、0.4 工場Bで立て直し(ピボッティング) → 「どちらに直すかは誰が教えてくれる?」で①編へつながる | — |
| 最適化はじめの一歩 ①(入門) | `first_step_1.html` | もしかして…微分がお好きですか? — プロローグ → 準備運動(傾きの復習) → 1章 なぜ使うか(瞬間の変化・限界・傾き0・偏微分/全微分) → 2章 歴史(年表・極限・限界革命) → 3章 パン工場(収入・費用・利益、MR = MC、操業停止点) | たくさん焼くほど利益は増える? → ショウジョウバエ勝ち (F) |
| 最適化はじめの一歩 ②(入門) | `first_step_2.html` | 4章 工場(人を一人増やす、ラグランジアンとλ = 限界費用、オイラーの定理、微分方程式) → 5章 人工知能(勾配降下とミニゲーム「器にボールを入れる」、連鎖律・誤差逆伝播、特徴量設計の非線形性 vs 相互作用、正則化項) → エピローグ(時間・費用は製造業編) | 二乗項を入れれば全部うまくいく? → ショウジョウバエ勝ち (F) |
| 第1編 数学編 | `1_math_map.html` | ① 断面と一歩 ② 勾配と法線(旗竿と影) ③ ヘッセ行列・固有値・歩幅の限界 ④ 鞍点(ポテトチップス) ⑤ ヤコビアンと誤差逆伝播 ⑥ 囲いに沿って歩く(ラグランジュの未定乗数、影の価格) | 傾き0なら底? → ショウジョウバエ勝ち (F) |
| 第2編 実験室編 | `2_experiment_lab.html` | ① バッチサイズ(ボール三つの競走) ② 学習率の限界 ③ 重み4,416個のネットワークの断面 ④ エポックと過学習 | 小さいバッチか、全部のバッチか → 条件付き (C) |
| 第3編 矢印の畑編(入門) | `3_arrow_field.html` | 本物のx・y・z三軸空間で ① 偏微分(温度計) ② 勾配(羅針盤・等位面) ③ 発散(網の箱・インク) ④ 回転(風車) ⑤ ラプラシアン(隣の六軒) | 見た目で風車が回るか分かる? → ショウジョウバエ勝ち (F) |

七つのページはすべて白背景の単一HTMLファイルです(外部リクエストはフォント一つ)。3Dは Canvas 2D で直接描いており、ドラッグや視点ボタン・矢印キーで回せます。ページ末尾に知識索引(`#kg`)とオントロジー・書誌パッケージ(`#export`)があります。

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方: 画面上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 元になった資料と著作権

- matharium のインフォグラフィック4枚(曲面ポテトチップスの幾何、ベクトル微分演算子、ナブラ(Del)演算子 — 第3編の下地、勾配・ヤコビアン・ヘッセ行列)、matheorems の動画(グラフ曲面のヤコビアンと法線)、Machine Learning from Scratch 第39話・第43話(Facebookリール) — ユーザーが提供した資料です。原本の図・動画・コードはこのリポジトリに入れておらず、3Dとグラフはすべて新しく描きました。
- 第39話・第43話の説明文の数値は、動画内のコードを移して実行し、そのまま再現されることを確認しました(第2編の定理の検証ボックス)。ページの実験は同じ発想で新しく書いたコードなので、数値は少し違います。
- 論文: Dauphin ほか(2014)、Li ほか(2018)、Rumelhart・Hinton・Williams(1986)、Goodfellow・Bengio・Courville(2016)、Goyal ほか(2017)、He ほか(2016)、Ioffe・Szegedy(2015)、Polyak(1964)、Kingma・Ba(2015)、Song・Ermon(2019)、Gonzalez・Woods(2018)、Knott(1911)。はじめの一歩編: Leibniz(1684)、Bussotti(2003)、Lemaréchal(2012)、Hoerl・Kennard(1970)、Flux(1894)・HET website、微積分の歴史資料(Il Giardino di Archimede、Wikipedia)。
- ユーザー提供資料(インフォグラフィック・動画)の元の投稿アドレス・投稿日は、まだ受け取れていないため「未確認」と記しました。
- キャラクター名・設定・絵は著作権者の安相善の許可なく使用できません。

## フォルダ

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

作り直し: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主な数値 (説明用モデル、シード固定)

| 実験 | 値 |
|---|---|
| ニューロン一つの器の底 (w, b)、誤差 | (2.00, 1.01), 1.037 |
| ヘッセ行列の固有値 · 学習率の限界 2/λmax | 1.99 · 5.99 · 0.334 |
| カード1,000枚を見た後の誤差: 全バッチ / バッチ10 | 8.020 / 1.068 |
| 100歩後の誤差: 全バッチ / バッチ100 / バッチ10 | 1.037 / 1.039 / 1.068 |
| 鞍点対決で止まった場所の誤差: ショウジョウバエ / アバボット | 0.000 / 1.000 |
| ニューラルネット(4·64·64·1、重み4,416個)20エポック後の検証誤差: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 過学習（訓練40個）：検証の最低エポック · 1,500エポック後の訓練 / 検証 | 5 · 0.0002 / 0.243 |

## 表紙

三つのページすべてに表紙の絵が入っています(`img/`、WebP 1600·960)。原本PNGは `img/src/` にあり、指示文は `COVER_PROMPTS_optimization_3d_map.md` です。

## 修正の内訳

- v2.8 (2026-11-22): 器の1〜3編に「AI判断コーナー — この答えをそのまま信じてよい?」を追加(対決の後、整理の前、上の目次に「AI判断」)。説明用に作ったAIの回答一つに誤った主張が3つ → まず自分で判断 → 折りたたみボックスで博士の判定と根拠の数字。1編: 学習率0.5(限界2 ÷ 5.99 ≈ 0.334、倍率約−2.0)・傾き0 = 底?・負の固有値。2編: 訓練誤差だけで最後のモデルを選ぶ(早期終了)・大きいバッチは常に良い?・「普通は0.1」。3編: (y, x, 0) の風車・サンプルの発散1?(実際は3)・円筒の角度の傾きはそのまま?(距離で割る)。
- v2.7 (2026-11-22): 器の1〜3編に研究室の拡張2次適用 — 数式が多いという意見を受け「言葉でまず、数字で一度、式は折りたたみ」。① 1編 ②〜⑥・3編 ①〜⑥の数式文を言葉で書き直し、元の式は「式で見ると(分からなくても大丈夫です)」折りたたみボックスへ(1編 ② 接線・外積、③ ヘッセ行列の対称・ニュートン、④ 双曲放物面、⑤ ヤコビアン、⑥ ラグランジュ条件・影の価格、対決の地形 / 3編 ⑥ 三つの座標系の勾配 など)。② オレンジの「数学の式が苦手な助手が代わりに聞きます」ボックス12個(1編 ①〜⑥、3編 ①・③・④・⑤・⑥) — 助手の質問 → 言葉でまず → 学校の数学の単元 → 数字で一度やってみる(番号つきの段階) → 式の部品の表(折りたたみ) → 助手のまとめ。数字はすべて計算し直して確認(例: 歩幅0.25・0.75・1.1の倍率0.5・−0.5・−1.2、円の上の x + y の最大1.414・λ 0.707、サンプルのボックス 0.024 ÷ 0.008 = 3)。③ 30秒の復習(1編 傾き・偏微分、3編 ∇・∂)、2編の3行ボックスに「式が分からなくても大丈夫です」。④ 実験の表示名を日本語に(「∂f/∂u」→「u方向の傾き」、「λ₁」→「曲がり1 (λ₁)」、「6 × (平均 − 中心) ÷ h² ≈ ∇²f」→「隣の平均で測った値」)、∇の表と3編のタグを名前が先に。⑤ 行間1.8。クイズ数・知識索引のノード数はそのまま。
- v2.6 (2026-11-22): ペルソナ再検査の補完課題1〜5を反映 — ② 整理の表を「言葉で言うと」を先に・式は後ろへ、ミニゲームのルール・エピローグのΣ・オイラー–ラグランジュの前に一言、5.4 凸性・4.2 等量線/等費用線の解説、「なぜこの方法を使うか」ボックスは携帯(760px以下)では折りたたみで開始、業務ボックス2か所(① 3.3 閑散期のライン稼働、② 4.2 納品量が決まった見積もり)。⓪ ピクセル風の表紙 fs_cover_00 を反映(吹き出し「毎回どちらに直すの?」はHTMLの文字)。
- v2.5 (2026-11-22): 最初の一歩 ⓪(v1.2)・①(v1.6)・②(v1.4)に研究室拡張(ai-lab-extend)を適用 — 冒頭の「初めての方へ — このページを3行で」（何・なぜ・業務 + 略語・記号の解説）、数式のある段階20か所に「なぜこの方法を使うのか」と「数式が苦手な助手が代わりに聞きます」（学校数学の単元、式の部品表、検算した数字の例）、段階の対話20か所（アバボットの早まった結論を確かめる博士の質問を含む）。文言は `build/extend_data.py` → `build/extend.json` にまとめ、`build.js` が差し込みます。シリーズ全体で区画の単位語や梯子の表現を段階・位置・項目に変更（知識索引モジュール kgx.js の文言を含む）、「下から突き抜けて上る」→「下から上がって上へ越える」。② 下のリンク名を「もしかして… 微分好きですか？」に。
- v2.4 (2026-11-19): 第1歩 ⓪(v1.1)·①ペルソナ評価を反映 — ⓪ パラメータ規模を「数千億個以上」に修正、0.2の計算行を言葉（「wを上げる/下げる」）に変え、∂式は「数式で見る」で畳む、学習率・交差エントロピー・分布のずれ・誤報の解説、0.3の成績表に誤報の行と「検証で選んだ点数は楽観的」の一行、登場人物の帯、配置と無関係な図のタイトル。①(v1.5)の冒頭に ⓪ の一行要約。LECTURE_GUIDE を入門3時限（⓪ 時限表・クイズ正答表）に、⓪ 表紙の指示文 fs_cover_00 を追加。
- v2.3 (2026-11-18): 第1歩 ①の0章・序論（0.1〜0.4）を切り出し、導入編 **⓪ 人工知能モデルにおける最適化**（`first_step_0.html`、`build/p6.src.html`、知識索引 kg_6・refs_6・meta_6）を新設。①(v1.4)はタイトルを「もしかして… 微分はお好きですか？」に変え、プロローグから開始、②はタイトルを「工場から人工知能まで」に整理。シリーズ名は「最適化の第1歩」。目次に ⓪ カード（訓練誤差の地図と学習経路の予告、散歩）を追加。
- v2.1 (2026-11-18): 第1歩 ② 5.1にミニゲーム「歩幅ひとつでボールを器の底に入れろ」を新設 — θ ← θ − η∇L 一行で行う4判構成：1 丸い器（L = w₁² + w₂²、10歩、距離 (1 − 2η)倍 — η = 0.5 なら一度で、η > 1 なら跳ね出す）、2 細長い器（0.5w₁² + 4w₂²、25歩、急な軸が η < 0.25 を決め、緩やかな軸が歩数を決める、最高14歩）、3 霧（同じ器、器と穴を隠す、足元の −∇L 矢印と損失のみ、歩きの途中で η を変更可）、4 モメンタムのボール（0.5w₁² + 12.5w₂²、20歩、β = 0 では不可、η = 0.06・β = 0.7 で11歩）。星3段階（最大12個、ブラウザに保存）、判定ごとにハル・モア・博士の解説、歩ごとに式を記録。クイズ1問（急な軸が歩幅の限界を決める）、code/check_game51.js で検算、LECTURE_GUIDE の正答表を更新。
- v2.0 (2026-11-18): 3編(v1.2) ⑥「自ら曲がる座標 — 円柱・球面での ∇」を新設、シリーズ最高難度「ヘルゲート」（ハル E21 滝の涙、img/diff_haru_5.webp）。3Dの実験 — 直交・円柱・球面を切り替えても ∇V の矢印はそのまま（差 0°）、単位ベクトルと成分だけが変わり、倍率を忘れた矢印（橙の点線）が狂う角度。弧長 r·Δθ の実験、倍率 (1, r, 1)・(1, r, r sin θ)、表記の注意（θ：円柱は方位角、球面は極角、本ごとに θ・φ が変わる）、r = 0・sin θ = 0 の仮定、特性スケーリング・自然勾配への接続、クイズ2問、出典 [6] @matheorems（構成のみ参考、新たに描画）。目次：3編カードにヘルゲートのバッジ、難度説明にヘルゲートの一行。code/check_numbers3.js に ⑥ の検算を追加。
- v1.9 (2026-11-16): 1編(v1.5) ⑥「囲いに沿って歩く — ラグランジュの乗数」を新設 — 3Dの曲面上に円形の制約曲線（赤）と最適点、上から見た等高線での ∇f・∇g の角度実験（曲がった地面 / 例題 f = x + y）、候補2つ（最大・最小）と ∇g ≠ 0 の仮定、n + 1 個の式、λ = 影の価格（囲いを広げると df*/dc = λ）の実験、表記の注意（③の固有値 λ と区別）、クイズ2問、出典 [19] matharium「Lagrange Multipliers」（構成のみ参考、新たに描画）。第1歩 ② 4.2・5.4 から1編 ⑥ への橋渡し。code/check_numbers.js に ⑥ の検算を追加。
- v1.8.2 (2026-11-16): 第1歩 ①・② のカードのプレビューを1〜3編と同じ3Dの地図に差し替え — ① 丘の曲面の接線と傾きゼロの頂上、② 生産量の曲面 Q = 2√(LK) 上の機械4台の断面と L = 16人。
- v1.8.1 (2026-11-16): 難度バッジの再配分 — 器の1編は坂道、2編は登山、3編は岩壁（編の番号が大きいほど難しく）。3編カードの「入門」表記を削除。
- v1.8 (2026-11-16): 第1歩の名前を「最適化の第1歩 — 微分から始めよう」に変更。第1歩 ① v1.3 — 0章・序論を新設: 0.1 ニューラルネットワークの大きな絵と神経細胞1つ（0.2・0.5・0.43 → 0.608、インフォグラフィックは順序のみ参考にし新たに描画）、0.2 バッテリーセルの不良ニューロンの反復学習ダッシュボード（3D誤差地図上の経路、訓練・検証誤差、歩ごとの傾きと直した量）、0.3 複数の側面の成績表（検証の最低は16歩 vs 300歩 — 訓練誤差は低いが不良1個を見逃す）、0.4 ピボッティング = 戻って整え直す（工場B: そのまま・最初から・続きから直す）、クイズ3問、出典 [10]・[11]。勾配の復習は「準備運動」に。目次：第1歩カード2枚にプレビュー図、5枚すべてにハルの表情による難度バッジ（img/diff_haru_1〜4.webp、fruitfly-lab-expressions E01・E09・E20・E24）。
- v1.7 (2026-11-16): 勾配・ヤコビアン・ヘシアンを反映 — 1編(v1.4)のまとめに3つの比較表と「3つをつなぐ線」（転置・ヘシアン = 勾配のヤコビアン・定符号の判定・表記）、③ ヘシアンの対称性（クレロー・シュワルツ）・ヘッセと シルヴェスター・ニュートン法と「ニュートンの一歩」ボタン（鞍点でも止まる）・クイズ1問、⑤ JVP・VJP、② ∇ の箱に ∇² の表記の注意、出典 [14]〜[18]。3編(v1.1) のラプラシアンの位置の表記の注意、第1歩 ②(v1.2) 5.3 → ヘシアンへの橋渡し。知識索引に主張を6つ追加、壊れていた出典の著者名（Wikipedia）を修正。
- v1.6.3 (2026-11-16): ahnboat.xyz のカードが目次（index.html）で開くように変更。第1歩 ① v1.2 — 3.1 の後に「たくさん売ったのに、なぜ残るお金が減るの？」の場面（シア・モア・ハル → アバボット「何判が一番儲かるか選ぶんですよ！」）、3.1 に「収入より費用が速く増えると利益は減る」の説明、対決を「損の出る日にも店を開けるか？」（操業停止点）に変えて、アバボットの気づきとつながるように。
- v1.6.2 (2026-11-16): 最適化の第1歩 ①・② のペルソナ監査を反映（両ページ v1.1）— エピローグの「オイラー方程式」を変分法のオイラー–ラグランジュ方程式・最適制御の最大原理に修正し「オイラーが3回」の区別を案内、5.1 学習率 0.95・0.5 の判定文を修正、5.4 λ と囲いの半径 c の対応を明記、4.4 勾配降下 = 慣性のない滑り、5.1 「傾き0を一度に解く公式がない」に理由を修正、5.3 非線形性の文の推敲、① 1684年を「初めて出版」に統一、1.2 割線の間隔 h = 1 を明記、スライダーと対決表の単位表記（千円・万円・円）、パン工場対決の「両方損」の判定の解説。
- v1.3 (2026-11-14): 表紙の絵3枚を反映（目次・1編・2編）。
- v1.2 (2026-11-14): 研究室スキル v1.14 を適用 — 8-2 色トークン（白背景・-soft の塗り・キャラクターの色）、ボタン規則、キャンバスの格子・スタンプの色、知識索引モジュール v1.14 版、表紙の指示文を v1.14 シーズンの一節に。
- v1.1 (2026-11-14): ペルソナ監査を反映 — 白背景、クイズの正答位置の分散、3D視点ボタン・矢印キー、ヤコビアンの点スライダー、鞍点対決の身を引く動きを負の固有ベクトル方向へ一般化、生成AI箱の出典補強、2編の数値要約に歩数の表記、入門者の順序案内・一行の直観、断面の大きさ合わせ方式の注釈、モバイルのカード格子、実務箱（モメンタム・Adam・学習率スケジュール）、講師用ガイド、代替表紙のバッジ非表示。

## 3編 主要数値（説明用モデル）

| 実験 | 値 |
|---|---|
| 湧き出し (x, y, z): 箱の収支 (出る − 入る) ÷ 体積 · 式 ∇·F | 3.00 · 3 |
| 加速する流れ (x, 0, 0): 矢印が平行でも発散 | 1.00 |
| 渦 (−y, x, 0): z軸の風車の速さ · 回転 | 1.00 · (0, 0, 2) |
| インクの箱の体積、湧き出しから0.5秒後 | 4.48倍 = e^(3 × 0.5) |
| ラプラシアン: お椀 · ドーム · 鞍 x² + y² − 2z² | 6 · −6 · 0 |
| 対決の正解数: 初期ショウジョウバエ（回転を計算） · アバボット（見た目） | 4/4 · 2/4 |

## 最適化の第1歩 主要数値（説明用の例示値）

| 実験 | 値 |
|---|---|
| ① パン工場（価格2万円）: 最適生産量 · 利益 | 10判 · 4万円（15判なら −6万円） |
| ① 操業停止点（AVC最低） · 損益分岐点（ATC最低） | 8.75 · 15.85（千円） |
| ① 対決3日の利益合計: ショウジョウバエ（MR = MC + 停止） · アバボット（MR = MC、常に開店） | −36.8 · −49.3（3日目 −60.0 vs −72.6） |
| ② 工場（機械4台）: 人数 · 生産 · 利益 | 16人 · 16トン · 40万円 |
| ② 16トンの最小費用 · λ = 限界費用 | 113.14 · 7.07（1トン増の費用と一致） |
| ② 対決の検証誤差: 一次の項 · アバボット（x₂²） · ショウジョウバエ（x₁·x₂） | 2.228 · 1.209 · 0.094 |

企画文書: `plan/最適化第一歩_構成案_v3.md`、表紙の指示文: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="en"></a>

# Bowls on Coordinate Axes — Model Optimization on a 3D Map

A lab commentary on model optimization on a 3D map with weights on the coordinate axes and error as height. It also includes the introductory three-part series **"First steps in optimization"** (⓪ Optimization in AI models → ① Do you like derivatives? → ② From the factory to AI) for people new to derivatives. It follows the ai-lab-explainer skill v1.14 ("Daytime lab", white background). The Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot, with interns Sia and Moa, guide the way.

- Site: https://adminmrobo.github.io/optimization_3d_map/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | At the top, the band "New to derivatives? → First steps in optimization" and the difficulty faces (Haru's expressions in four levels: stroll, uphill, mountain climb, rock climb), then Parts 1–3 of the bowl. All six cards have preview pictures and difficulty badges. | — |
| First steps ⓪ (intro) | `first_step_0.html` | Optimization in AI models — 0.1 computing one neuron, 0.2 the repeat-learning dashboard, 0.3 the training/validation report card, 0.4 re-planning (pivoting) at Factory B → connects to ① with "Who tells us which way to fix it?" | — |
| First steps ① (intro) | `first_step_1.html` | Do you like derivatives? — prologue → warm-up (slope review) → Chapter 1 why use them (instantaneous change, marginal, zero slope, partial/total derivatives) → Chapter 2 history (timeline, limits, the marginal revolution) → Chapter 3 bakery (revenue, cost, profit, MR = MC, shutdown point) | Is baking more always more profit? → Fruit Fly wins (F) |
| First steps ② (intro) | `first_step_2.html` | Chapter 4 factory (one more worker, Lagrangians and λ = marginal cost, Euler's theorem, differential equations) → Chapter 5 AI (gradient descent and the mini game "put the ball in the bowl", the chain rule and backpropagation, feature engineering nonlinearity vs interaction, regularization) → epilogue (time and cost are in the manufacturing part) | Will just adding squared terms do? → Fruit Fly wins (F) |
| Part 1 · Math | `1_math_map.html` | ① Cross-section and one step ② Gradient and normal (flagpole and shadow) ③ Hessian, eigenvalues and step-size limits ④ Saddle point (potato chip) ⑤ Jacobian and backpropagation ⑥ Walking along a fence (Lagrange multipliers, shadow prices) | Is zero slope always the bottom? → Fruit Fly wins (F) |
| Part 2 · Lab | `2_experiment_lab.html` | ① Batch size (the three-ball race) ② Limits of the learning rate ③ Cross-section of a neural network with 4,416 weights ④ Epochs and overfitting | Small batches or full batch? → Conditional (C) |
| Part 3 · Arrow field (intro) | `3_arrow_field.html` | In a real x·y·z three-axis space: ① partial derivatives (thermometer) ② gradient (compass and level surfaces) ③ divergence (net box, ink) ④ curl (pinwheel) ⑤ Laplacian (six neighbours) | Can you tell from appearance whether the pinwheel spins? → Fruit Fly wins (F) |

All seven pages are single HTML files on a white background (one external request for the font). The 3D is drawn directly with Canvas 2D; drag it or use the view buttons and arrow keys to rotate. At the end of the page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it moves you to that language version. Opening a translated address just opens it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and copyright

- Four matharium infographics (geometry of a curved potato chip, vector calculus operators, the nabla (Del) operator — the basis for Part 3; gradient, Jacobian, Hessian), a matheorems video (Jacobian and normal of a graph surface), and Machine Learning from Scratch episodes 39 and 43 (Facebook Reels) — these are materials provided by the user. The original drawings, videos and code are not included in this repository; the 3D and graphs were all newly drawn.
- The numbers in the descriptions of episodes 39 and 43 were checked by copying and running the code from the videos and confirming they reproduce exactly (the verification box in the Part 2 section). The experiments on the page are code newly written with the same ideas, so the numbers differ slightly.
- Papers: Dauphin et al. (2014), Li et al. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal et al. (2017), He et al. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). First-steps section: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894)·HET website, calculus history sources (Il Giardino di Archimede, Wikipedia).
- For the user-provided materials (infographics and videos), the original post URLs and dates have not yet been received, so they are recorded as "unconfirmed."
- Character names, settings and drawings may not be used without permission from the copyright holder, Ahn Sangsun.

## Folder

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

To rebuild: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Key figures (explanatory model, fixed seed)

| Experiment | Value |
|---|---|
| Bottom of a single-neuron bowl (w, b), error | (2.00, 1.01), 1.037 |
| Hessian eigenvalue · learning-rate limit 2/λmax | 1.99 · 5.99 · 0.334 |
| Error after seeing 1,000 cards: full batch / batch of 10 | 8.020 / 1.068 |
| Error after 100 steps: full batch / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Error where the saddle showdown stopped: Fruit Fly / AbaBot | 0.000 / 1.000 |
| Validation error after 20 epochs for the neural network (4·64·64·1, 4,416 weights): η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Overfitting (40 training samples): epoch of lowest validation · training / validation after 1,500 epochs | 5 · 0.0002 / 0.243 |

## Covers

All three pages have cover pictures (`img/`, WebP 1600·960). The original PNGs are in `img/src/`, and the prompts are in `COVER_PROMPTS_optimization_3d_map.md`.

## Changes

- v2.8 (2026-11-22): Added an "AI judgment corner — can you take this answer at face value?" to Parts 1–3 of the bowl (after the showdown, before the summary; "AI judgment" added to the top contents). One AI answer staged for explanation with three false claims → judge it yourself first → the Doctor's verdict and the numbers behind it in a collapsible box. Part 1: learning rate 0.5 (limit 2 ÷ 5.99 ≈ 0.334, factor about −2.0) · zero slope = bottom? · negative eigenvalue. Part 2: choosing the final model from training error alone (early stopping) · is a large batch always best? · "usually 0.1". Part 3: (y, x, 0) pinwheel · sphere divergence 1? (actually 3) · is the angle-only slope in cylindrical coordinates unchanged? (divide by distance).
- v2.7 (2026-11-22): Second round of lab expansion applied to bowl parts 1–3 — following feedback that there are too many formulas, "plain words first, numbers once, formulas collapsed." ① Rewrote the formula sentences in parts 1 ②–⑥ and 3 ①–⑥ in plain words, with the original formulas in a collapsible box "In formulas (you don't need to know this)" (Part 1 ②: tangent and cross product; ③: Hessian symmetry and Newton; ④: hyperbolic paraboloid; ⑤: Jacobian; ⑥: Lagrange conditions and shadow price; Showdown landscape / Part 3 ⑥: gradients in three coordinate systems, etc.). ② Added 12 orange "Ask the assistant, who struggles with math formulas" boxes (Part 1 ①–⑥, Part 3 ①·③·④·⑤·⑥): assistant's question → plain words first → school math unit → try it once with numbers (numbered steps) → table of formula pieces (collapsed) → assistant's summary. All numbers recalculated for verification (e.g., step size 0.25·0.75·1.1 multipliers 0.5·−0.5·−1.2, max of x + y on the circle 1.414, λ 0.707, sample box 0.024 ÷ 0.008 = 3). ③ 30-second review (Part 1 slope and partial derivatives, Part 3 ∇ and ∂), and added "you don't need to know formulas" to the Part 2 three-line box. ④ Translated experiment display names into plain words ("∂f/∂u" → "slope in the u direction", "λ₁" → "bend 1 (λ₁)", "6 × (average − center) ÷ h² ≈ ∇²f" → "value measured from neighbor averages"), with the ∇ table and Part 3 tags leading with names. ⑤ Line spacing 1.8. Number of quiz questions and knowledge-index nodes unchanged.
- v2.6 (2026-11-22): Reflected follow-up tasks 1–5 from the persona re-review — ② summary table now puts "in words" first and formulas after, a one-line plain explanation before the mini-game rules and the epilogue's Σ and Euler–Lagrange, a worked explanation of 5.4 convexity and 4.2 isoquant/isocost, the "why this method?" box starts collapsed on phones (760px and below), and two business boxes (① 3.3 running the line in the off-season, ② 4.2 a quote where the delivery quantity is fixed). ⓪ Pixel-style cover fs_cover_00 applied (the speech bubble "which way do you fix it each time?" is HTML text).
- v2.5 (2026-11-22): First Steps ⓪ (v1.2), ① (v1.6), and ② (v1.4) get the lab extension (ai-lab-extend). After the header, a "First time here? This page in 3 lines" block (what, why, use, plus abbreviation and symbol key). At 20 steps that involve formulas, a "Why this method?" block and a "Ask the assistant who struggles with math" block (school-math unit, formula-piece table, worked numbers checked). 20 step dialogues, including a Doctor question that checks AbaBot's hasty conclusion. Lab-extension copy is gathered in `build/extend_data.py` → `build/extend.json`, which `build.js` injects. Across the series, unit terms for sections are changed to stage, position, and item (including text in the knowledge-index module kgx.js), and "climbing up through the bottom" becomes "coming up from below and passing over the top." The ② bottom link is renamed to "Wait… do you like derivatives?"
- v2.4 (2026-11-19): First Steps ⓪ (v1.1) and ① get the persona review. ⓪: the parameter scale is corrected to "hundreds of billions or more"; the 0.2 calculation line is recast as words ("raise w / lower w") with the ∂ formula folded under "view the formula"; learning rate, cross-entropy, distribution shift, and false-alarm explanations added; the 0.3 scorecard gets a false-alarm row and a line saying a score chosen by validation is optimistic; a character band is added; and the figure caption no longer depends on layout. ①(v1.5): a one-line ⓪ summary at the top. LECTURE_GUIDE becomes the three-session intro guide (⓪ session table and quiz answer key), and the ⓪ cover-direction text fs_cover_00 is added.
- v2.3 (2026-11-18): The 0.1–0.4 introduction is split out of First Steps ① (the 0th chapter) into the new prelude **⓪ Optimization in AI Models** (`first_step_0.html`, `build/p6.src.html`, knowledge index kg_6, refs_6, meta_6). ① (v1.4) is retitled "Wait… do you like derivatives?" and starts at the prologue; ② is retitled "From the factory to AI." The series name becomes "First Steps in Optimization." The index gets a ⓪ card (training-error map and learning-path preview, a walk-through).
- v2.1 (2026-11-18): A mini game, "Get the ball to the bowl's bottom with one step size," is added to First Steps ② section 5.1, built on θ ← θ − η∇L in four panels: 1 round bowl (L = w₁² + w₂², 10 steps, distance shrinks by (1 − 2η) per step; η = 0.5 arrives in one, η > 1 bounces out); 2 elongated bowl (0.5w₁² + 4w₂², 25 steps, the steep axis sets η < 0.25 and the gentle axis sets the step count, best 14 steps); 3 fog (same bowl with the bowl and hole hidden, only a −∇L arrow at the feet and the loss, η can be changed mid-walk); 4 momentum ball (0.5w₁² + 12.5w₂², 20 steps, impossible with β = 0, 11 steps at η = 0.06 and β = 0.7). Three star levels (up to 12, saved in the browser), with a Haru, Moa, and Doctor commentary on each verdict and the formula logged at each step. Quiz of one question (the steep axis sets the step-size limit), verified by code/check_game51.js, and the LECTURE_GUIDE answer key is updated.
- v2.0 (2026-11-18): Volume 3 (v1.2) gets ⑥ "Self-bending coordinates — ∇ on cylinders and spheres," the series' hardest, "hell-gate" level, with Haru as E21 Waterfall Tears (img/diff_haru_5.webp). 3D experiment: switch between Cartesian, cylindrical, and spherical and the ∇V arrow stays the same (0° difference), only the unit vectors and components change; a dashed orange arrow that forgets the scale factor tilts at the wrong angle. Arc-length experiment r·Δθ, scale factors (1, r, 1) and (1, r, r sin θ), notation warning (θ is the azimuth on cylinders and the polar angle on spheres; books swap θ and φ), the r = 0 and sin θ = 0 assumptions, and links to feature scaling and natural gradient. Quiz of two questions, source [6] @matheorems (structure only, drawn new). Index: the Volume 3 card gets a hell-gate badge, and the difficulty text gets a hell-gate line. code/check_numbers3.js adds the ⑥ check.
- v1.9 (2026-11-16): Volume 1 (v1.5) gets ⑥ "Walking along the fence — Lagrange multipliers." On a 3D surface, a circular constraint curve (red) and the optimum; from a top-down contour map, a ∇f·∇g angle experiment (uneven ground / example f = x + y); two candidates (max and min) and the ∇g ≠ 0 assumption; the n + 1 equations; the experiment λ = shadow price (widening the fence gives df*/dc = λ); a notation warning (distinct from the eigenvalue λ in ③); quiz of two questions; source [19] matharium "Lagrange Multipliers" (structure only, drawn new). First Steps ② 4.2 and 5.4 link to Volume 1 ⑥. code/check_numbers.js adds the ⑥ check.
- v1.8.2 (2026-11-16): The First Steps ① and ② card previews are replaced with the same 3D maps as volumes 1–3. ①: the tangent on a hill surface and the top where the slope is 0. ②: the cross-section of four machines on the production surface Q = 2√(LK), with L = 16 people.
- v1.8.1 (2026-11-16): Difficulty badges are reassigned: bowl volume 1 uphill, volume 2 mountain climbing, volume 3 rock face (the higher the volume number, the harder). The "Intro" label on the volume 3 card is removed.
- v1.8 (2026-11-16): The First Steps title becomes "First Steps in Optimization — Starting from Derivatives." First Steps ① v1.3: a new 0th chapter. 0.1 the big picture of a neural network and a single neuron (0.2·0.5·0.43 → 0.608; the infographic gives only the order, redrawn new). 0.2 a repeated-learning dashboard for a faulty battery-cell neuron (path over a 3D error map, training and validation error, slope and correction per step). 0.3 multi-aspect scorecard (validation minimum at 16 steps vs 300 steps: training error is lower but one defect is missed). 0.4 pivoting = go back and re-plan (factory B: as-is, from scratch, or keep fixing). Three quiz questions, sources [10] and [11]. The gradient review is recast as "warm-up." Index: the two First Steps cards get preview pictures, and all five cards get Haru-expression difficulty badges (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01, E09, E20, E24).
- v1.7 (2026-11-16): Gradient, Jacobian, and Hessian are added. Volume 1 (v1.4) summary gets a comparison table of the three and a "line that ties them together" (transpose, the Hessian as the Jacobian of the gradient, definiteness tests, notation). ③ Hessian symmetry (Clairaut, Schwarz), Hesse and Sylvester, Newton's method with a "Newton step" button (it stops at saddles too), and one quiz question. ⑤ JVP and VJP. ② ∇ box gets a ∇² notation warning. Sources [14]–[18]. Volume 3 (v1.1): a Laplacian notation warning. First Steps ② (v1.2): section 5.3 links to the Hessian. The knowledge index adds six claims, and the broken source author name (Wikipedia) is fixed.
- v1.6.3 (2026-11-16): The ahnboat.xyz card opens the index (index.html). First Steps ① v1.2: after 3.1, a scene "Sales went up, so why is the profit shrinking?" (Sia, Moa, and Haru → AbaBot: "We just need to pick the number of batches with the most profit!"). Section 3.1 gets the line "If costs rise faster than revenue, profit falls." The showdown is changed to "Will we open even on a loss-making day?" (the shutdown point), tying it to AbaBot's realization.
- v1.6.2 (2026-11-16): First Steps ① and ② get the persona-audit fixes (both pages v1.1). The epilogue's "Euler equation" is corrected to the Euler–Lagrange equation of the calculus of variations and the maximum principle of optimal control, with a note on the three different "Eulers." 5.1 learning-rate 0.95 and 0.5 verdict wording is fixed; 5.4 makes the pairing of λ and fence radius c explicit; 4.4 gradient descent is explained as sliding without momentum; 5.1 the reason is fixed to "there is no formula that solves the zero-gradient condition in one step"; 5.3 nonlinearity sentence is tidied; ① unifies 1684 as "first published"; 1.2 states the secant interval h = 1; slider and showdown units are labeled (thousand won, ten thousand won, won); and the bread-factory showdown's "both lose money" verdict is explained.
- v1.3 (2026-11-14): Three cover pictures are applied (index, Volume 1, Volume 2).
- v1.2 (2026-11-14): Lab skill v1.14 applied. 8-2 color tokens (white background, -soft fills, character colors), button rules, canvas grid and stamp colors, the knowledge-index module at v1.14, and the cover directions rewritten with the v1.14 season phrase.
- v1.1 (2026-11-14): Persona audit applied. White background; quiz answer positions spread out; 3D viewpoint buttons and arrow keys; saddle-showdown sidestep generalized to the negative-eigenvector direction; Generative AI box sources strengthened; step count shown in the Volume 2 numeric summary; beginner order guide and one-line intuition; comment on the method for fitting cross-section size; mobile card grid; practical boxes (momentum, Adam, learning-rate schedules); instructor guide; cover badge hidden on the alternate cover.

## Volume 3 key figures (illustrative model)

| Experiment | Value |
|---|---|
| Source (x, y, z): box count (out − in) ÷ volume · formula ∇·F | 3.00 · 3 |
| Accelerating flow (x, 0, 0): divergence even though the arrows are parallel | 1.00 |
| Vortex (−y, x, 0): spin speed on the z-axis windmill · curl | 1.00 · (0, 0, 2) |
| Volume of a dye box, 0.5 s after the source | 4.48× = e^(3 × 0.5) |
| Laplacian: bowl · dome · saddle x² + y² − 2z² | 6 · −6 · 0 |
| Showdown correct: fruit fly (curl calculation) · AbaBot (surface appearance) | 4/4 · 2/4 |

## First Steps in Optimization key figures (illustrative example values)

| Experiment | Value |
|---|---|
| ① Bread factory (price 20,000 won): best output · profit | 10 batches · 40,000 won (at 15 batches, −60,000 won) |
| ① Shutdown point (AVC minimum) · break-even point (ATC minimum) | 8.75 · 15.85 (thousand won) |
| ① Showdown three-day profit total: fruit fly (MR = MC + shutdown) · AbaBot (MR = MC, always open) | −36.8 · −49.3 (day 3 −60.0 vs −72.6) |
| ② Factory (4 machines): number of people · output · profit | 16 people · 16 tons · 400,000 won |
| ② Minimum cost for 16 tons · λ = marginal cost | 113.14 · 7.07 (matches the extra cost of one more ton) |
| ② Showdown validation error: linear term · AbaBot (x₂²) · fruit fly (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Planning document: `plan/optimization_first_step_outline_v3.md`, cover prompts: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="zh"></a>

# 坐标轴上的碗——用 3D 地图看模型最优化

以坐标轴表示权重、以高度表示误差的 3D 地图，是观看模型优化的研究室解说。也包含为初学微分者准备的入门三篇**「优化入门」**（⓪ 人工智能模型中的优化 → ① 你喜欢微分吗？ → ② 从工厂到人工智能）。遵循研究室技能 ai-lab-explainer v1.14（"白天的研究室"，白色背景）。由博士、助手小哈鲁、果蝇研究员、算盘宝与实习生西娅、茉雅主持。

- 网站：https://adminmrobo.github.io/optimization_3d_map/index.zh.html
- 作者 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 顶部"微分刚入门？→ 优化入门"横幅与难度表情（小哈鲁表情四级：散步·上坡·登山·攀岩），其下是碗形第1–3篇。六张卡片均附预览图与难度徽章。 | — |
| 优化入门 ⓪（导入） | `first_step_0.html` | 人工智能模型中的优化 — 0.1 计算一个神经元，0.2 反复学习仪表盘，0.3 训练与验证成绩单，0.4 在工厂 B 重新调整（转向）→ 以"修正方向由谁告诉我们？"连接到 ① 篇 | — |
| 优化入门 ①（入门） | `first_step_1.html` | 你喜欢微分吗？ — 序幕 → 热身（斜率复习）→ 第1章 为什么用（瞬时变化、边际、斜率为 0、偏微分/全微分）→ 第2章 历史（年表、极限、边际革命）→ 第3章 面包工厂（收入、成本、利润，MR = MC，停业点） | 烤得越多利润越高吗？→ 果蝇胜 (F) |
| 优化入门 ②（入门） | `first_step_2.html` | 第4章 工厂（多雇一人，拉格朗日与 λ = 边际成本，欧拉定理，微分方程）→ 第5章 人工智能（梯度下降与小游戏"把球放进碗里"，链式法则与反向传播，特征工程的非线性 vs 交互，正则项）→ 尾声（时间与成本见制造业篇） | 只加平方项就够了吗？→ 果蝇胜 (F) |
| 第1篇 数学篇 | `1_math_map.html` | ① 切面与一步 ② 梯度与法线（旗杆与影子） ③ 海森矩阵、特征值与步长极限 ④ 鞍点（薯片） ⑤ 雅可比与反向传播 ⑥ 沿围栏行走（拉格朗日乘数，影子价格） | 梯度为 0 就是谷底吗？→ 果蝇胜 (F) |
| 第2篇 实验室篇 | `2_experiment_lab.html` | ① 批量大小（三球赛跑） ② 学习率的极限 ③ 有 4,416 个权重的神经网络剖面 ④ Epoch 与过拟合 | 小批量还是全批量？→ 有条件 (C) |
| 第3篇 箭头场篇（入门） | `3_arrow_field.html` | 在真正的 x·y·z 三维空间中：① 偏导数（温度计） ② 梯度（指南针·等值面） ③ 散度（网格盒·颜料） ④ 旋度（风车） ⑤ 拉普拉斯算子（六个邻居） | 只看外形能知道风车是否在转吗？→ 果蝇胜 (F) |

七个页面均为白底单一 HTML 文件（外部请求仅一个字体）。3D 用 Canvas 2D 直接绘制，可拖动或用视角按钮与方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献导出包（`#export`）。

## 语言

本系列提供韩语原文与六种外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权

- matharium 信息图四张（曲面薯片的几何、向量微分算子、纳布拉（Del）算子——第3篇的基础，梯度·雅可比·海森矩阵）、matheorems 视频（图形曲面的雅可比与法线）、Machine Learning from Scratch 第39集·第43集（Facebook 短视频）——均为用户提供的资料。原始图片、视频与代码未放入本仓库，3D 与图形均为新绘制。
- 第39集·第43集说明文字中的数字，经运行视频中的代码确认可复现（第2篇定理的验证框）。页面中的实验是用相同思路新写的代码，因此数字略有不同。
- 论文：Dauphin 等（2014）、Li 等（2018）、Rumelhart·Hinton·Williams（1986）、Goodfellow·Bengio·Courville（2016）、Goyal 等（2017）、He 等（2016）、Ioffe·Szegedy（2015）、Polyak（1964）、Kingma·Ba（2015）、Song·Ermon（2019）、Gonzalez·Woods（2018）、Knott（1911）。入门篇：Leibniz（1684）、Bussotti（2003）、Lemaréchal（2012）、Hoerl·Kennard（1970）、Flux（1894）·HET website、微积分历史资料（Il Giardino di Archimede、Wikipedia）。
- 用户提供资料（信息图·视频）的原帖地址与发布日期尚未收到，故标注为"未确认"。
- 角色名称、设定与插图未经版权持有人安尚善许可，不得使用。

## 文件夹

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

重新生成：`python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主要数值（说明用模型，固定随机种子）

| 实验 | 数值 |
|---|---|
| 一个神经元碗底 (w, b)、误差 | (2.00, 1.01), 1.037 |
| 海森矩阵特征值 · 学习率极限 2/λmax | 1.99 · 5.99 · 0.334 |
| 看完 1,000 张卡后的误差：全批量 / 批量 10 | 8.020 / 1.068 |
| 100 步后的误差：全批量 / 批量 100 / 批量 10 | 1.037 / 1.039 / 1.068 |
| 鞍点对决停下处的误差：果蝇 / 算盘宝 | 0.000 / 1.000 |
| 神经网络（4·64·64·1，4,416 个权重）20 epoch 验证误差：η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 过拟合（训练 40 个）：验证误差最低轮数 · 1,500 轮后的训练 / 验证 | 5 · 0.0002 / 0.243 |

## 封面

三个页面均附有封面图（`img/`，WebP 1600·960）。原始 PNG 位于 `img/src/`，提示词见 `COVER_PROMPTS_optimization_3d_map.md`。

## 修改记录

- v2.8 (2026-11-22)：在碗 1–3 篇中加入"AI 判断角落——能直接相信这个答案吗？"（对决后、总结前，顶部目录加入"AI 判断"）。一个为说明设计的 AI 回答含三处错误论断 → 先自行判断 → 折叠框中给出博士的判定与依据数字。第1篇：学习率 0.5（极限 2 ÷ 5.99 ≈ 0.334，倍率约 −2.0）·斜率 0 = 谷底？·负特征值。第2篇：只看训练误差选最终模型（早停）·大批量必定更好？·"通常是 0.1"。第3篇：(y, x, 0) 风车·沙盒散度 1？（实际为 3）·圆柱角度斜率不变？（需除以距离）。
- v2.7 (2026-11-22)：在碗 1–3 篇中应用研究室扩展第 2 次——因公式较多，采用"先用语言、再用数字一次、公式折叠"。① 第1篇 ②~⑥ 与第3篇 ①~⑥ 的公式句子改用语言重写，原公式放入「用公式看（不懂也没关系）」折叠框（第1篇②切线·外积、③海森矩阵对称·牛顿、④双曲抛物面、⑤雅可比、⑥拉格朗日条件·影子价格、对决地形；第3篇⑥三种坐标系梯度等）。② 12 个橙色「不擅长数学的助手替你提问」框（第1篇 ①~⑥、第3篇 ①·③·④·⑤·⑥）——助手提问 → 先用语言 → 学校数学单元 → 用数字试算一次（编号步骤）→ 公式碎片表（折叠）→ 助手总结。数字全部重新计算确认（如步长 0.25·0.75·1.1 的倍率 0.5·−0.5·−1.2，圆上 x + y 最大 1.414·λ 0.707，沙盒 0.024 ÷ 0.008 = 3）。③ 30 秒复习（第1篇斜率·偏导，第3篇 ∇·∂），第2篇 3 行框加上"不懂公式也没关系"。④ 实验标签改为韩文说明（"∂f/∂u" → "u 方向斜率"，"λ₁" → "弯曲 1 (λ₁)"，"6 × (平均 − 中心) ÷ h² ≈ ∇²f" → "邻居平均算出的值"），∇ 表与第3篇标签改为先写名称。⑤ 行距 1.8。测验题数与知识索引节点数不变。
- v2.6 (2026-11-22)：反映人物复核的补充任务 1–5——② 总结表改为"先用语言"、公式移到后面；小游戏规则、尾声 Σ、欧拉–拉格朗日前加一句语言说明；5.4 凸性·4.2 等量线/等成本线的解释；「为什么用这个方法」框在手机（760px 以下）上默认折叠；两处业务框（① 3.3 淡季开工线，② 4.2 产量已定的报价）。⓪ 像素风封面 fs_cover_00 已应用（对话气泡"每次往哪边修改？"为 HTML 文字）。
- v2.5 (2026-11-22)：第一步 ⓪(v1.2)·①(v1.6)·②(v1.4) 套用实验室扩展（ai-lab-extend）——标题后加「第一次来的朋友——用三行看这一页」（是什么·为什么·用在哪里 + 缩写与符号解释），含公式的 20 个步骤加「为什么用这种方法」和「替不擅长数学的助手问一问」（中学数学单元、式子分解表、验算过的数字示例），20 处步骤对话（包括博士追问算盘宝草率的结论）。文案汇集于 `build/extend_data.py` → `build/extend.json`，由 `build.js` 嵌入。全系列将区块单位词与阶梯表达改为阶段·位置·项目（包括知识索引模块 kgx.js 文案），「从下往上穿过」→「从下方爬升并越过」。② 底部链接名改为「或许……你喜欢微分吗？」。
- v2.4 (2026-11-19)：第一步 ⓪(v1.1)·① 吸收角色评审——⓪ 参数规模改为「数千亿个以上」，0.2 计算行改为口语（「把 w 调高/调低」），∂ 式折叠为「以公式查看」，学习率·交叉熵·分布偏移·误报的解释，0.3 成绩单加入误报行和「用验证挑出的分数是乐观的」一句，人物标签，与排版无关的图标题。①(v1.5) 开头加 ⓪ 一句话摘要。LECTURE_GUIDE 改为入门 3 课时（⓪ 课时表·测验答案表），新增 ⓪ 封面说明 fs_cover_00。
- v2.3 (2026-11-18)：第一步 ① 的 0 章导论（0.1~0.4）拆出，新增导论篇 **⓪ 人工智能模型中的优化**（`first_step_0.html`、`build/p6.src.html`、知识索引 kg_6·refs_6·meta_6）。①(v1.4) 标题改为「或许……你喜欢微分吗？」，从序言开始，②标题整理为「从工厂到人工智能」。系列名称为「优化第一步」。目录新增 ⓪ 卡片（训练误差地图与学习路径预览，散步）。
- v2.1 (2026-11-18)：第一步 ② 5.1 新增小游戏「用一个步长把球放进碗底」——θ ← θ − η∇L 一行公式的四个版本：1 圆碗（L = w₁² + w₂²，10 步，距离乘以 (1 − 2η)——η = 0.5 一步到位，η > 1 会弹出），2 扁碗（0.5w₁² + 4w₂²，25 步，陡峭方向决定 η < 0.25，平缓方向决定步数，最少 14 步），3 雾（同一碗，隐藏碗与洞，脚下显示 −∇L 箭头与损失，途中可改 η），4 动量球（0.5w₁² + 12.5w₂²，20 步，β = 0 不可行，η = 0.06·β = 0.7 时 11 步）。三星评级（最多 12 颗，保存在浏览器），每次判定都有夏天·莫雅·博士解说，每步记录算式。测验 1 题（陡峭方向决定步长上限），code/check_game51.js 验算，LECTURE_GUIDE 更新答案表。
- v2.0 (2026-11-18)：第 3 篇(v1.2) 新增 ⑥「自弯曲的坐标——柱坐标与球坐标中的 ∇」，系列最高难度「地狱关」，夏天 E21 瀑布泪（img/diff_haru_5.webp）。3D 实验——切换直角、柱、球坐标，∇V 箭头不变（夹角 0°），只有单位向量与分量改变，漏掉倍率的箭头（橙色虚线）会因角度偏离。弧长 r·Δθ 实验，倍率 (1, r, 1)·(1, r, r sin θ)，记号注意（θ：柱坐标为方位角，球坐标为极角，各书 θ·φ 不同），r = 0·sin θ = 0 假设，连接特征缩放·自然梯度，测验 2 题，来源 [6] @matheorems（仅参考结构，重新绘制）。目录：第 3 篇卡片加地狱徽章，难度说明加一句地狱。code/check_numbers3.js 新增 ⑥ 验算。
- v1.9 (2026-11-16)：第 1 篇(v1.5) 新增 ⑥「沿着围栏走——拉格朗日乘子」——3D 曲面上的圆形约束曲线（红色）与最优点，俯视等高线中 ∇f·∇g 夹角实验（弯曲的土地 / 示例 f = x + y），两个候选点（最大·最小）与 ∇g ≠ 0 假设，n + 1 个方程，λ = 影子价格（放宽围栏时 df*/dc = λ），记号注意（区别于 ③ 的特征值 λ），测验 2 题，来源 [19] matharium「Lagrange Multipliers」（仅参考结构，重新绘制）。第一步 ② 4.2·5.4 与第 1 篇 ⑥ 衔接。code/check_numbers.js 新增 ⑥ 验算。
- v1.8.2 (2026-11-16)：第一步 ①·② 卡片预览更换为与第 1~3 篇相同的 3D 地图——① 山丘曲面的切线与斜率为 0 的山顶，② 生产量曲面 Q = 2√(LK) 上 4 台机器的截面与 L = 16 人。
- v1.8.1 (2026-11-16)：难度徽章重新分配——碗第 1 篇上坡、第 2 篇登山、第 3 篇攀岩（篇号越大越难）。删除第 3 篇卡片上的「入门」标注。
- v1.8 (2026-11-16)：第一步名称改为「优化第一步——从微分开始」。第一步 ① v1.3——新增 0 章导论：0.1 神经网络大图与单个神经元（0.2·0.5·0.43 → 0.608，信息图仅参考顺序，重新绘制），0.2 电池电芯不良神经元的反复学习仪表盘（3D 误差地图上的路径，训练与验证误差，每步的梯度与修改量），0.3 多方面成绩单（验证最低 16 步 vs 300 步——训练误差低但漏掉 1 个不良品），0.4 枢轴 = 回头重新调整（工厂 B：照旧·从头·接着修改），测验 3 题，来源 [10]·[11]。梯度复习改为「热身运动」。目录：第一步两张卡片加预览图，五张卡片都加夏天表情难度徽章（img/diff_haru_1~4.webp，fruitfly-lab-expressions E01·E09·E20·E24）。
- v1.7 (2026-11-16)：反映梯度·雅可比·海森矩阵——第 1 篇(v1.4) 总结加入三者对比表与「连接三者的线」（转置·海森 = 梯度的雅可比，正定判定，记号），③ 海森矩阵对称（克莱罗·施瓦茨）、海森与西尔维斯特·牛顿法及「牛顿一步」按钮（鞍点也会停下）、测验 1 题，⑤ JVP·VJP，② ∇ 框加 ∇² 记号注意，来源 [14]~[18]。第 3 篇(v1.1) 拉普拉斯算子位置记号注意，第一步 ②(v1.2) 5.3 → 海森桥接。知识索引新增 6 条主张，修正损坏来源的作者名（Wikipedia）。
- v1.6.3 (2026-11-16)：ahnboat.xyz 卡片改为通过目录（index.html）打开。第一步 ① v1.2——3.1 之后加「卖得很多，为什么剩下的钱反而变少？」场景（夏天·莫雅·Haru → 算盘宝「要选出赚得最多的那几批！」），3.1 加「成本增长快于收入则利润减少」的说明，把对决改为「亏损的日子还开门吗？」（停业点），与算盘宝的领悟衔接。
- v1.6.2 (2026-11-16)：优化第一步 ①·② 角色评审修正（两页 v1.1）——尾声中的「欧拉方程」更正为变分法的欧拉–拉格朗日方程·最优控制的最大值原理，并加入「欧拉三次」区分说明，5.1 学习率 0.95·0.5 判定文字修正，5.4 明确 λ 与围栏半径 c 的对应，4.4 梯度下降 = 无惯性的滑动，5.1 修正原因为「没有一次求出梯度为 0 的公式」，5.3 非线性句子润色，① 统一 1684 年为「首次出版」，1.2 明确割线间距 h = 1，滑块与对决表的单位标注（千元·万元·元），面包工厂对决「双方亏损」判定的解说。
- v1.3 (2026-11-14)：反映封面三张图（目录·第 1 篇·第 2 篇）。
- v1.2 (2026-11-14)：实验室技能 v1.14 套用——8-2 颜色令牌（白底·-soft 填充·角色色），按钮规则，画布网格与印章颜色，知识索引模块 v1.14 版，封面说明改为 v1.14 季节语句。
- v1.1 (2026-11-14)：反映角色评审——白底，测验答案位置分散，3D 视角按钮与方向键，鞍点滑块，鞍点对决的侧身闪避推广为负特征向量方向，生成式 AI 框补充来源，第 2 篇数字摘要标注步数，初学者阅读顺序说明与一句话直觉，单元尺寸适配方式注释，移动端卡片网格，实务框（动量·Adam·学习率计划），讲师用指南，替代封面徽章隐藏。

## 第 3 篇主要数值（说明用模型）

| 实验 | 数值 |
|---|---|
| 源 (x, y, z)：盒子计数（流出 − 流入）÷ 体积 · 公式 ∇·F | 3.00 · 3 |
| 加速流 (x, 0, 0)：箭头平行也会发散 | 1.00 |
| 漩涡 (−y, x, 0)：z 轴风车速度 · 旋度 | 1.00 · (0, 0, 2) |
| 从源头 0.5 秒后的颜料盒体积 | 4.48 倍 = e^(3 × 0.5) |
| 拉普拉斯算子：碗 · 圆顶 · 鞍面 x² + y² − 2z² | 6 · −6 · 0 |
| 对决猜对次数：果蝇（计算旋度）· 算盘宝（看外形） | 4/4 · 2/4 |

## 优化第一步主要数值（说明用示例值）

| 实验 | 数值 |
|---|---|
| ① 面包工厂（价格 2 万元）：最优产量 · 利润 | 10 批 · 4 万元（15 批则 −6 万元） |
| ① 停业点（AVC 最低）· 盈亏平衡点（ATC 最低） | 8.75 · 15.85（千元） |
| ① 对决三天利润合计：果蝇（MR = MC + 停业）· 算盘宝（MR = MC，总是开门） | −36.8 · −49.3（第 3 天 −60.0 vs −72.6） |
| ② 工厂（4 台机器）：人数 · 产量 · 利润 | 16 人 · 16 吨 · 40 万元 |
| ② 16 吨的最小成本 · λ = 边际成本 | 113.14 · 7.07（与多 1 吨的成本一致） |
| ② 对决验证误差：一次项 · 算盘宝（x₂²）· 果蝇（x₁·x₂） | 2.228 · 1.209 · 0.094 |

计划文档：`plan/最优化第一步_构成方案_v3.md`，封面说明：`plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ja"></a>

# 座標軸の上の器 ― 3Dマップで見るモデルの最適化

重みを座標軸に、誤差を高さにした3D地図の上でモデル最適化を見る研究室の解説です。微分が初めての方のための入門3編「最適化はじめの一歩」(⓪ 人工知能モデルでの最適化 → ① もしかして…微分がお好きですか? → ② 工場から人工知能まで)もあります。研究室スキル ai-lab-explainer v1.14(「昼の研究室」、白background)に従います。博士・助手のハル、ショウジョウバエ研究員、アバボットと、インターンのシア・モアが進行します。

- サイト: https://adminmrobo.github.io/optimization_3d_map/index.ja.html
- 執筆 安相善((株)M-Robo 代表)・[著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 一番上の「微分が初めてなら → 最適化はじめの一歩」の帯と難易度の顔表(ハルの表情4段階: 散歩・坂道・登山・岩壁)、その下に器の1〜3編。カード6枚すべてに予告の絵と難易度バッジ | — |
| 最適化はじめの一歩 ⓪(導入) | `first_step_0.html` | 人工知能モデルでの最適化 — 0.1 ニューロン一つの計算、0.2 反復学習ダッシュボード、0.3 訓練・検証の成績表、0.4 工場Bで立て直し(ピボッティング) → 「どちらに直すかは誰が教えてくれる?」で①編へつながる | — |
| 最適化はじめの一歩 ①(入門) | `first_step_1.html` | もしかして…微分がお好きですか? — プロローグ → 準備運動(傾きの復習) → 1章 なぜ使うか(瞬間の変化・限界・傾き0・偏微分/全微分) → 2章 歴史(年表・極限・限界革命) → 3章 パン工場(収入・費用・利益、MR = MC、操業停止点) | たくさん焼くほど利益は増える? → ショウジョウバエ勝ち (F) |
| 最適化はじめの一歩 ②(入門) | `first_step_2.html` | 4章 工場(人を一人増やす、ラグランジアンとλ = 限界費用、オイラーの定理、微分方程式) → 5章 人工知能(勾配降下とミニゲーム「器にボールを入れる」、連鎖律・誤差逆伝播、特徴量設計の非線形性 vs 相互作用、正則化項) → エピローグ(時間・費用は製造業編) | 二乗項を入れれば全部うまくいく? → ショウジョウバエ勝ち (F) |
| 第1編 数学編 | `1_math_map.html` | ① 断面と一歩 ② 勾配と法線(旗竿と影) ③ ヘッセ行列・固有値・歩幅の限界 ④ 鞍点(ポテトチップス) ⑤ ヤコビアンと誤差逆伝播 ⑥ 囲いに沿って歩く(ラグランジュの未定乗数、影の価格) | 傾き0なら底? → ショウジョウバエ勝ち (F) |
| 第2編 実験室編 | `2_experiment_lab.html` | ① バッチサイズ(ボール三つの競走) ② 学習率の限界 ③ 重み4,416個のネットワークの断面 ④ エポックと過学習 | 小さいバッチか、全部のバッチか → 条件付き (C) |
| 第3編 矢印の畑編(入門) | `3_arrow_field.html` | 本物のx・y・z三軸空間で ① 偏微分(温度計) ② 勾配(羅針盤・等位面) ③ 発散(網の箱・インク) ④ 回転(風車) ⑤ ラプラシアン(隣の六軒) | 見た目で風車が回るか分かる? → ショウジョウバエ勝ち (F) |

七つのページはすべて白背景の単一HTMLファイルです(外部リクエストはフォント一つ)。3Dは Canvas 2D で直接描いており、ドラッグや視点ボタン・矢印キーで回せます。ページ末尾に知識索引(`#kg`)とオントロジー・書誌パッケージ(`#export`)があります。

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方: 画面上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 元になった資料と著作権

- matharium のインフォグラフィック4枚(曲面ポテトチップスの幾何、ベクトル微分演算子、ナブラ(Del)演算子 — 第3編の下地、勾配・ヤコビアン・ヘッセ行列)、matheorems の動画(グラフ曲面のヤコビアンと法線)、Machine Learning from Scratch 第39話・第43話(Facebookリール) — ユーザーが提供した資料です。原本の図・動画・コードはこのリポジトリに入れておらず、3Dとグラフはすべて新しく描きました。
- 第39話・第43話の説明文の数値は、動画内のコードを移して実行し、そのまま再現されることを確認しました(第2編の定理の検証ボックス)。ページの実験は同じ発想で新しく書いたコードなので、数値は少し違います。
- 論文: Dauphin ほか(2014)、Li ほか(2018)、Rumelhart・Hinton・Williams(1986)、Goodfellow・Bengio・Courville(2016)、Goyal ほか(2017)、He ほか(2016)、Ioffe・Szegedy(2015)、Polyak(1964)、Kingma・Ba(2015)、Song・Ermon(2019)、Gonzalez・Woods(2018)、Knott(1911)。はじめの一歩編: Leibniz(1684)、Bussotti(2003)、Lemaréchal(2012)、Hoerl・Kennard(1970)、Flux(1894)・HET website、微積分の歴史資料(Il Giardino di Archimede、Wikipedia)。
- ユーザー提供資料(インフォグラフィック・動画)の元の投稿アドレス・投稿日は、まだ受け取れていないため「未確認」と記しました。
- キャラクター名・設定・絵は著作権者の安相善の許可なく使用できません。

## フォルダ

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

作り直し: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主な数値 (説明用モデル、シード固定)

| 実験 | 値 |
|---|---|
| ニューロン一つの器の底 (w, b)、誤差 | (2.00, 1.01), 1.037 |
| ヘッセ行列の固有値 · 学習率の限界 2/λmax | 1.99 · 5.99 · 0.334 |
| カード1,000枚を見た後の誤差: 全バッチ / バッチ10 | 8.020 / 1.068 |
| 100歩後の誤差: 全バッチ / バッチ100 / バッチ10 | 1.037 / 1.039 / 1.068 |
| 鞍点対決で止まった場所の誤差: ショウジョウバエ / アバボット | 0.000 / 1.000 |
| ニューラルネット(4·64·64·1、重み4,416個)20エポック後の検証誤差: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 過学習（訓練40個）：検証の最低エポック · 1,500エポック後の訓練 / 検証 | 5 · 0.0002 / 0.243 |

## 表紙

三つのページすべてに表紙の絵が入っています(`img/`、WebP 1600·960)。原本PNGは `img/src/` にあり、指示文は `COVER_PROMPTS_optimization_3d_map.md` です。

## 修正の内訳

- v2.8 (2026-11-22): 器の1〜3編に「AI判断コーナー — この答えをそのまま信じてよい?」を追加(対決の後、整理の前、上の目次に「AI判断」)。説明用に作ったAIの回答一つに誤った主張が3つ → まず自分で判断 → 折りたたみボックスで博士の判定と根拠の数字。1編: 学習率0.5(限界2 ÷ 5.99 ≈ 0.334、倍率約−2.0)・傾き0 = 底?・負の固有値。2編: 訓練誤差だけで最後のモデルを選ぶ(早期終了)・大きいバッチは常に良い?・「普通は0.1」。3編: (y, x, 0) の風車・サンプルの発散1?(実際は3)・円筒の角度の傾きはそのまま?(距離で割る)。
- v2.7 (2026-11-22): 器の1〜3編に研究室の拡張2次適用 — 数式が多いという意見を受け「言葉でまず、数字で一度、式は折りたたみ」。① 1編 ②〜⑥・3編 ①〜⑥の数式文を言葉で書き直し、元の式は「式で見ると(分からなくても大丈夫です)」折りたたみボックスへ(1編 ② 接線・外積、③ ヘッセ行列の対称・ニュートン、④ 双曲放物面、⑤ ヤコビアン、⑥ ラグランジュ条件・影の価格、対決の地形 / 3編 ⑥ 三つの座標系の勾配 など)。② オレンジの「数学の式が苦手な助手が代わりに聞きます」ボックス12個(1編 ①〜⑥、3編 ①・③・④・⑤・⑥) — 助手の質問 → 言葉でまず → 学校の数学の単元 → 数字で一度やってみる(番号つきの段階) → 式の部品の表(折りたたみ) → 助手のまとめ。数字はすべて計算し直して確認(例: 歩幅0.25・0.75・1.1の倍率0.5・−0.5・−1.2、円の上の x + y の最大1.414・λ 0.707、サンプルのボックス 0.024 ÷ 0.008 = 3)。③ 30秒の復習(1編 傾き・偏微分、3編 ∇・∂)、2編の3行ボックスに「式が分からなくても大丈夫です」。④ 実験の表示名を日本語に(「∂f/∂u」→「u方向の傾き」、「λ₁」→「曲がり1 (λ₁)」、「6 × (平均 − 中心) ÷ h² ≈ ∇²f」→「隣の平均で測った値」)、∇の表と3編のタグを名前が先に。⑤ 行間1.8。クイズ数・知識索引のノード数はそのまま。
- v2.6 (2026-11-22): ペルソナ再検査の補完課題1〜5を反映 — ② 整理の表を「言葉で言うと」を先に・式は後ろへ、ミニゲームのルール・エピローグのΣ・オイラー–ラグランジュの前に一言、5.4 凸性・4.2 等量線/等費用線の解説、「なぜこの方法を使うか」ボックスは携帯(760px以下)では折りたたみで開始、業務ボックス2か所(① 3.3 閑散期のライン稼働、② 4.2 納品量が決まった見積もり)。⓪ ピクセル風の表紙 fs_cover_00 を反映(吹き出し「毎回どちらに直すの?」はHTMLの文字)。
- v2.5 (2026-11-22): 最初の一歩 ⓪(v1.2)・①(v1.6)・②(v1.4)に研究室拡張(ai-lab-extend)を適用 — 冒頭の「初めての方へ — このページを3行で」（何・なぜ・業務 + 略語・記号の解説）、数式のある段階20か所に「なぜこの方法を使うのか」と「数式が苦手な助手が代わりに聞きます」（学校数学の単元、式の部品表、検算した数字の例）、段階の対話20か所（アバボットの早まった結論を確かめる博士の質問を含む）。文言は `build/extend_data.py` → `build/extend.json` にまとめ、`build.js` が差し込みます。シリーズ全体で区画の単位語や梯子の表現を段階・位置・項目に変更（知識索引モジュール kgx.js の文言を含む）、「下から突き抜けて上る」→「下から上がって上へ越える」。② 下のリンク名を「もしかして… 微分好きですか？」に。
- v2.4 (2026-11-19): 第1歩 ⓪(v1.1)·①ペルソナ評価を反映 — ⓪ パラメータ規模を「数千億個以上」に修正、0.2の計算行を言葉（「wを上げる/下げる」）に変え、∂式は「数式で見る」で畳む、学習率・交差エントロピー・分布のずれ・誤報の解説、0.3の成績表に誤報の行と「検証で選んだ点数は楽観的」の一行、登場人物の帯、配置と無関係な図のタイトル。①(v1.5)の冒頭に ⓪ の一行要約。LECTURE_GUIDE を入門3時限（⓪ 時限表・クイズ正答表）に、⓪ 表紙の指示文 fs_cover_00 を追加。
- v2.3 (2026-11-18): 第1歩 ①の0章・序論（0.1〜0.4）を切り出し、導入編 **⓪ 人工知能モデルにおける最適化**（`first_step_0.html`、`build/p6.src.html`、知識索引 kg_6・refs_6・meta_6）を新設。①(v1.4)はタイトルを「もしかして… 微分はお好きですか？」に変え、プロローグから開始、②はタイトルを「工場から人工知能まで」に整理。シリーズ名は「最適化の第1歩」。目次に ⓪ カード（訓練誤差の地図と学習経路の予告、散歩）を追加。
- v2.1 (2026-11-18): 第1歩 ② 5.1にミニゲーム「歩幅ひとつでボールを器の底に入れろ」を新設 — θ ← θ − η∇L 一行で行う4判構成：1 丸い器（L = w₁² + w₂²、10歩、距離 (1 − 2η)倍 — η = 0.5 なら一度で、η > 1 なら跳ね出す）、2 細長い器（0.5w₁² + 4w₂²、25歩、急な軸が η < 0.25 を決め、緩やかな軸が歩数を決める、最高14歩）、3 霧（同じ器、器と穴を隠す、足元の −∇L 矢印と損失のみ、歩きの途中で η を変更可）、4 モメンタムのボール（0.5w₁² + 12.5w₂²、20歩、β = 0 では不可、η = 0.06・β = 0.7 で11歩）。星3段階（最大12個、ブラウザに保存）、判定ごとにハル・モア・博士の解説、歩ごとに式を記録。クイズ1問（急な軸が歩幅の限界を決める）、code/check_game51.js で検算、LECTURE_GUIDE の正答表を更新。
- v2.0 (2026-11-18): 3編(v1.2) ⑥「自ら曲がる座標 — 円柱・球面での ∇」を新設、シリーズ最高難度「ヘルゲート」（ハル E21 滝の涙、img/diff_haru_5.webp）。3Dの実験 — 直交・円柱・球面を切り替えても ∇V の矢印はそのまま（差 0°）、単位ベクトルと成分だけが変わり、倍率を忘れた矢印（橙の点線）が狂う角度。弧長 r·Δθ の実験、倍率 (1, r, 1)・(1, r, r sin θ)、表記の注意（θ：円柱は方位角、球面は極角、本ごとに θ・φ が変わる）、r = 0・sin θ = 0 の仮定、特性スケーリング・自然勾配への接続、クイズ2問、出典 [6] @matheorems（構成のみ参考、新たに描画）。目次：3編カードにヘルゲートのバッジ、難度説明にヘルゲートの一行。code/check_numbers3.js に ⑥ の検算を追加。
- v1.9 (2026-11-16): 1編(v1.5) ⑥「囲いに沿って歩く — ラグランジュの乗数」を新設 — 3Dの曲面上に円形の制約曲線（赤）と最適点、上から見た等高線での ∇f・∇g の角度実験（曲がった地面 / 例題 f = x + y）、候補2つ（最大・最小）と ∇g ≠ 0 の仮定、n + 1 個の式、λ = 影の価格（囲いを広げると df*/dc = λ）の実験、表記の注意（③の固有値 λ と区別）、クイズ2問、出典 [19] matharium「Lagrange Multipliers」（構成のみ参考、新たに描画）。第1歩 ② 4.2・5.4 から1編 ⑥ への橋渡し。code/check_numbers.js に ⑥ の検算を追加。
- v1.8.2 (2026-11-16): 第1歩 ①・② のカードのプレビューを1〜3編と同じ3Dの地図に差し替え — ① 丘の曲面の接線と傾きゼロの頂上、② 生産量の曲面 Q = 2√(LK) 上の機械4台の断面と L = 16人。
- v1.8.1 (2026-11-16): 難度バッジの再配分 — 器の1編は坂道、2編は登山、3編は岩壁（編の番号が大きいほど難しく）。3編カードの「入門」表記を削除。
- v1.8 (2026-11-16): 第1歩の名前を「最適化の第1歩 — 微分から始めよう」に変更。第1歩 ① v1.3 — 0章・序論を新設: 0.1 ニューラルネットワークの大きな絵と神経細胞1つ（0.2・0.5・0.43 → 0.608、インフォグラフィックは順序のみ参考にし新たに描画）、0.2 バッテリーセルの不良ニューロンの反復学習ダッシュボード（3D誤差地図上の経路、訓練・検証誤差、歩ごとの傾きと直した量）、0.3 複数の側面の成績表（検証の最低は16歩 vs 300歩 — 訓練誤差は低いが不良1個を見逃す）、0.4 ピボッティング = 戻って整え直す（工場B: そのまま・最初から・続きから直す）、クイズ3問、出典 [10]・[11]。勾配の復習は「準備運動」に。目次：第1歩カード2枚にプレビュー図、5枚すべてにハルの表情による難度バッジ（img/diff_haru_1〜4.webp、fruitfly-lab-expressions E01・E09・E20・E24）。
- v1.7 (2026-11-16): 勾配・ヤコビアン・ヘシアンを反映 — 1編(v1.4)のまとめに3つの比較表と「3つをつなぐ線」（転置・ヘシアン = 勾配のヤコビアン・定符号の判定・表記）、③ ヘシアンの対称性（クレロー・シュワルツ）・ヘッセと シルヴェスター・ニュートン法と「ニュートンの一歩」ボタン（鞍点でも止まる）・クイズ1問、⑤ JVP・VJP、② ∇ の箱に ∇² の表記の注意、出典 [14]〜[18]。3編(v1.1) のラプラシアンの位置の表記の注意、第1歩 ②(v1.2) 5.3 → ヘシアンへの橋渡し。知識索引に主張を6つ追加、壊れていた出典の著者名（Wikipedia）を修正。
- v1.6.3 (2026-11-16): ahnboat.xyz のカードが目次（index.html）で開くように変更。第1歩 ① v1.2 — 3.1 の後に「たくさん売ったのに、なぜ残るお金が減るの？」の場面（シア・モア・ハル → アバボット「何判が一番儲かるか選ぶんですよ！」）、3.1 に「収入より費用が速く増えると利益は減る」の説明、対決を「損の出る日にも店を開けるか？」（操業停止点）に変えて、アバボットの気づきとつながるように。
- v1.6.2 (2026-11-16): 最適化の第1歩 ①・② のペルソナ監査を反映（両ページ v1.1）— エピローグの「オイラー方程式」を変分法のオイラー–ラグランジュ方程式・最適制御の最大原理に修正し「オイラーが3回」の区別を案内、5.1 学習率 0.95・0.5 の判定文を修正、5.4 λ と囲いの半径 c の対応を明記、4.4 勾配降下 = 慣性のない滑り、5.1 「傾き0を一度に解く公式がない」に理由を修正、5.3 非線形性の文の推敲、① 1684年を「初めて出版」に統一、1.2 割線の間隔 h = 1 を明記、スライダーと対決表の単位表記（千円・万円・円）、パン工場対決の「両方損」の判定の解説。
- v1.3 (2026-11-14): 表紙の絵3枚を反映（目次・1編・2編）。
- v1.2 (2026-11-14): 研究室スキル v1.14 を適用 — 8-2 色トークン（白背景・-soft の塗り・キャラクターの色）、ボタン規則、キャンバスの格子・スタンプの色、知識索引モジュール v1.14 版、表紙の指示文を v1.14 シーズンの一節に。
- v1.1 (2026-11-14): ペルソナ監査を反映 — 白背景、クイズの正答位置の分散、3D視点ボタン・矢印キー、ヤコビアンの点スライダー、鞍点対決の身を引く動きを負の固有ベクトル方向へ一般化、生成AI箱の出典補強、2編の数値要約に歩数の表記、入門者の順序案内・一行の直観、断面の大きさ合わせ方式の注釈、モバイルのカード格子、実務箱（モメンタム・Adam・学習率スケジュール）、講師用ガイド、代替表紙のバッジ非表示。

## 3編 主要数値（説明用モデル）

| 実験 | 値 |
|---|---|
| 湧き出し (x, y, z): 箱の収支 (出る − 入る) ÷ 体積 · 式 ∇·F | 3.00 · 3 |
| 加速する流れ (x, 0, 0): 矢印が平行でも発散 | 1.00 |
| 渦 (−y, x, 0): z軸の風車の速さ · 回転 | 1.00 · (0, 0, 2) |
| インクの箱の体積、湧き出しから0.5秒後 | 4.48倍 = e^(3 × 0.5) |
| ラプラシアン: お椀 · ドーム · 鞍 x² + y² − 2z² | 6 · −6 · 0 |
| 対決の正解数: 初期ショウジョウバエ（回転を計算） · アバボット（見た目） | 4/4 · 2/4 |

## 最適化の第1歩 主要数値（説明用の例示値）

| 実験 | 値 |
|---|---|
| ① パン工場（価格2万円）: 最適生産量 · 利益 | 10判 · 4万円（15判なら −6万円） |
| ① 操業停止点（AVC最低） · 損益分岐点（ATC最低） | 8.75 · 15.85（千円） |
| ① 対決3日の利益合計: ショウジョウバエ（MR = MC + 停止） · アバボット（MR = MC、常に開店） | −36.8 · −49.3（3日目 −60.0 vs −72.6） |
| ② 工場（機械4台）: 人数 · 生産 · 利益 | 16人 · 16トン · 40万円 |
| ② 16トンの最小費用 · λ = 限界費用 | 113.14 · 7.07（1トン増の費用と一致） |
| ② 対決の検証誤差: 一次の項 · アバボット（x₂²） · ショウジョウバエ（x₁·x₂） | 2.228 · 1.209 · 0.094 |

企画文書: `plan/最適化第一歩_構成案_v3.md`、表紙の指示文: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="uz"></a>

# Koordinata oʻqlaridagi idish — 3D xarita orqali model optimallashtirish

Og‘irliklarni koordinata o‘qlari, xatoni balandlik qilib olingan 3D xarita ustida model optimallashtirishni ko‘rsatadigan laboratoriya sharhi. Hosilani endi boshlaganlar uchun mo‘ljallangan uch qismli **«Optimallashtirish birinchi qadam»** (⓪ Sun’iy intellekt modelida optimallashtirish → ① Hosila yoqadimi? → ② Fabrikadan sun’iy intellektgacha) ham bor. Laboratoriya ko‘nikmasi ai-lab-explainer v1.14 («Kunduzgi laboratoriya», oq fon)ga amal qiladi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot, shuningdek stajyorlar Sia va Moa olib boradi.

- Sayt: https://adminmrobo.github.io/optimization_3d_map/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Tepadagi "Hosila birinchi marta bo‘lsa → Optimallashtirish birinchi qadam" tasmasi va Haruning yuz ifodasi bilan qiyinlik jadvali (sayr, ko‘tarilish, tog‘ tirmashish, qoya), undan keyin idish 1–3 qismlari. Oltita kartaning hammasida oldindan ko‘rish rasmi va qiyinlik belgisi bor | — |
| Optimallashtirish birinchi qadam ⓪ (kirish) | `first_step_0.html` | Sun’iy intellekt modelida optimallashtirish — 0.1 bitta neyronni hisoblash, 0.2 takroriy o‘rganish boshqaruv paneli, 0.3 mashq/tekshiruv baho varaqasi, 0.4 fabrika B da qayta yo‘nalish (pivot) → «Qaysi tomonga tuzatishni kim aytadi?» savoli bilan ① qismga bog‘lanadi | — |
| Optimallashtirish birinchi qadam ① (kirish) | `first_step_1.html` | Hosila yoqadimi? — prolog → isitish mashqi (qiyalikni takrorlash) → 1-bob nega kerak (lahzali o‘zgarish, chegara, qiyalik 0, xususiy/to‘liq hosila) → 2-bob tarix (xronologiya, limit, chegaraviy inqilob) → 3-bob non fabrikasi (daromad, xarajat, foyda, MR = MC, ishlab chiqarishni to‘xtatish nuqtasi) | Ko‘proq pishirsak foyda ko‘payadimi? → Pashsha g‘olib (F) |
| Optimallashtirish birinchi qadam ② (kirish) | `first_step_2.html` | 4-bob fabrika (yana bir odam, Lagranjian va λ = chegaraviy xarajat, Eyler teoremasi, differensial tenglamalar) → 5-bob sun’iy intellekt (pastga tushish va «idishga to‘p solish» mini o‘yini, zanjir qoidasi va teskari tarqalish, xususiyat muhandisligi: nochiziqlilik va o‘zaro ta’sir, muntazamlashtirish) → epilog (vaqt va xarajat — ishlab chiqarish qismida) | Faqat kvadrat had qo‘shsak hammasi hal bo‘ladimi? → Pashsha g‘olib (F) |
| 1-qism matematika | `1_math_map.html` | ① Kesim va bir qadam ② Gradiyent va normal (bayroq va soya) ③ Gessian, xos qiymatlar va qadam chegarasi ④ Egar nuqtasi (kartoshka chipsi) ⑤ Yakobian va teskari tarqalish ⑥ To‘siq bo‘ylab yurish (Lagranj ko‘paytuvchisi, soya narxi) | Gradiyent 0 bo‘lsa tubmi? → Pashsha g‘olib (F) |
| 2-qism tajriba laboratoriyasi | `2_experiment_lab.html` | ① Paket oʻlchami (uchta toʻp poygasi) ② Oʻrganish tezligi chegarasi ③ 4416 vaznli neyron tarmoq kesimi ④ Davr va haddan tashqari moslashish | Kichik paketmi, to‘liq paketmi → shartli (C) |
| 3-qism o‘q maydoni (kirish) | `3_arrow_field.html` | Haqiqiy x·y·z uch o‘qli fazoda ① xususiy hosila (termometr) ② gradiyent (kompas, sath yuzasi) ③ divergensiya (to‘r qutisi, bo‘yoq) ④ rotor (parrak) ⑤ Laplasian (oltita qo‘shni uy) | Tashqi ko‘rinishdan parrak aylanayotganini bilsa bo‘ladimi? → Pashsha g‘olib (F) |

Yetti sahifaning hammasi oq fonli yagona HTML fayl (tashqi so‘rov — bitta shrift). 3D Canvas 2D bilan chizilgan, sudrab yoki ko‘rinish tugmalari va o‘q tugmalari bilan aylantiriladi. Sahifa oxirida bilim indeksi (`#kg`) va ontologiya-bibliografiya to‘plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili bilan kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tarjima fayli `nom.til_kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Asos materiallar va mualliflik huquqi

- matharium infografika 4 varaq (egri chipsning geometriyasi, vektor differensial operatorlari, nabla (Del) operatori — 3-qismning asosi, gradiyent·Yakobian·Gessian), matheorems video (grafik sirtining Yakobiani va normali), Machine Learning from Scratch 39 va 43-qismlar (Facebook rilslari) — foydalanuvchi taqdim etgan materiallar. Asl rasm, video va kod bu omborga joylanmagan, 3D va grafiklarning hammasi qayta chizilgan.
- 39 va 43-qism tavsifidagi sonlar videodagi kod ko‘chirilib ishga tushirilganda aynan takrorlangani tekshirilgan (2-qism xulosasidagi tekshiruv qutisi). Sahifadagi tajribalar xuddi shu g‘oya bo‘yicha qayta yozilgan kod bilan, shuning uchun sonlar biroz farq qiladi.
- Maqolalar: Dauphin va boshq. (2014), Li va boshq. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal va boshq. (2017), He va boshq. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Birinchi qadam qismi: Leybnits (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) va HET veb-sayti, hisob tarixi manbalari (Il Giardino di Archimede, Wikipedia).
- Foydalanuvchi taqdim etgan materiallarning (infografika va video) asl post manzili va sanasi hali olinmagan, shuning uchun "aniqlanmagan" deb yozilgan.
- Qahramon nomlari, sozlamalari va rasmlardan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

## Papka

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Qayta yaratish: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Asosiy sonlar (tushuntirish modeli, tasodif qiymati belgilangan)

| Tajriba | Qiymat |
|---|---|
| Bitta neyron idishi tubi (w, b), xato | (2.00, 1.01), 1.037 |
| Gessian xos qiymatlari · o‘rganish tezligi chegarasi 2/λmax | 1.99 · 5.99 · 0.334 |
| 1000 karta koʻrilgandan keyingi xato: toʻliq paket / paket 10 | 8.020 / 1.068 |
| 100 qadamdan keyin xato: to‘liq paket / paket 100 / paket 10 | 1.037 / 1.039 / 1.068 |
| Egar bellashuvida to‘xtagan joy xatosi: pashsha / AbaBot | 0.000 / 1.000 |
| Neyron tarmoq (4·64·64·1, 4416 ta vazn) 20 davrdan keyin tekshiruv xatosi: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Ortiqcha moslashish (mashq 40 ta): tekshiruv eng past davr · 1 500 davrdan keyin mashq / tekshiruv | 5 · 0.0002 / 0.243 |

## Muqova

Uchala sahifada ham muqova rasmi bor (`img/`, WebP 1600·960). Asl PNG fayllar `img/src/` da, ko‘rsatma `COVER_PROMPTS_optimization_3d_map.md` da.

## Tuzatishlar tarixi

- v2.8 (2026-11-22): 1–3 qismlarga "AI hukmi — bu javobga shunchaki ishonsa bo‘ladimi?" bo‘limi qo‘shildi (bellashuvdan keyin, xulosadan oldin, yuqori mundarijada "AI hukmi"). Tuzilgan AI javobida uchta noto‘g‘ri da’vo → avval o‘zingiz hukm qiling → yig‘iladigan qutida doktor hukmi va raqamli asos. 1-qism: o‘rganish tezligi 0.5 (chegara 2 ÷ 5.99 ≈ 0.334, koeffitsient taxminan −2.0), gradiyent 0 = tub?, manfiy xos qiymat. 2-qism: faqat mashq xatosiga qarab oxirgi modelni tanlash (erta to‘xtash), katta paket har doim yaxshimi?, "odatda 0.1". 3-qism: (y, x, 0) parrak, manba divergensiyasi 1? (aslida 3), silindrik burchak gradiyentni o‘zgartiradimi? (masofaga bo‘linadi).
- v2.7 (2026-11-22): 1–3 qismlarga laboratoriyaning ikkinchi kengaytirilishi qo‘llandi — formulalar ko‘p degan fikrga ko‘ra "avval so‘z, keyin bir marta raqam, formula yig‘iladigan bo‘limda". ① 1-qism ②–⑥ va 3-qism ①–⑥ dagi formula gaplari so‘z bilan qayta yozildi, asl formulalar «Formula bilan (bilmasangiz ham bo‘ladi)» yig‘iladigan qutida (1-qism ② urinma va tashqi ko‘paytma, ③ Gessian simmetriyasi va Nyuton, ④ giperbolik paraboloid, ⑤ Yakobian, ⑥ Lagranj sharti va soya narxi, bellashuv xaritasi; 3-qism ⑥ uch koordinata tizimidagi gradiyent va b.). ② Sariq "yordamchi formula so‘rasa, doktor javob beradi" qutilari 12 ta (1-qism ①–⑥, 3-qism ①, ③, ④, ⑤, ⑥) — yordamchi savoli → avval so‘z bilan → maktab matematikasi mavzusi → raqam bilan bir marta sinab ko‘rish (raqamlangan bosqichlar) → formula bo‘laklari jadvali (yig‘iladigan) → yordamchining xulosasi. Barcha raqamlar qayta hisoblab tekshirildi (masalan, qadam 0.25·0.75·1.1 koeffitsientlari 0.5·−0.5·−1.2, aylanadagi x + y maksimumi 1.414·λ 0.707, manba qutisi 0.024 ÷ 0.008 = 3). ③ 30 soniyalik takrorlash (1-qism gradiyent va qisman hosila, 3-qism ∇ va ∂), 2-qismning 3 qatorli qutisiga "formulani bilmasangiz ham bo‘ladi" qo‘shildi. ④ Tajriba belgilari o‘zbekchada ("∂f/∂u" → "u yo‘nalishidagi qiyalik", "λ₁" → "egrilik 1 (λ₁)", "6 × (o‘rta − markaz) ÷ h² ≈ ∇²f" → "qo‘shnilar o‘rtachasi bilan o‘lchangan qiymat"), ∇ jadvali va 3-qism teglari avval nom bilan. ⑤ Qator oralig‘i 1.8. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v2.6 (2026-11-22): shaxs tekshiruvi bo‘yicha 1–5 vazifalar kiritildi — ② jadvallar avval "so‘z bilan", formulalar keyin; mini o‘yin qoidasi, epilog Σ va Eyler–Lagranj oldiga bir qator so‘z; 5.4 qavariqlik; 4.2 tekislik/xarajat chizig‘i izohi; "Nega bu usul" qutisi telefonda (760px dan kichik) yig‘ilgan holda ochiladi; ikkita ish qutisi (① 3.3 past mavsumda liniyani ishga tushirish, ② 4.2 yetkazib berish hajmi belgilangan taklif). ⓪ piksel uslubidagi muqova fs_cover_00 qo‘llandi (nutq pufagi "har safar qaysi tomonga tuzatasiz?" HTML matni).
- v2.5 (2026-11-22): birinchi qadamlar ⓪(v1.2)·①(v1.6)·②(v1.4) ga laboratoriya kengaytmasi (ai-lab-extend) qoʻllandi — sarlavha ostidagi «Birinchi marta kelganlar uchun — bu sahifa 3 qatorda» (nima·nega·ish, qisqartma va belgilar izohi), formula bor 20 bosqichning har birida «Nega bu usul?» va «Matematikadan qiynalayotgan yordamchi oʻrniga soʻraydi» (maktab matematikasi boʻlimi, formula boʻlaklari jadvali, tekshirilgan raqamli misol), 20 ta bosqich muloqoti (AbaBot shoshqaloq xulosasini tekshiruvchi doktor savoli bilan). Matnlar `build/extend_data.py` → `build/extend.json` ga yigʻilib `build.js` tomonidan qoʻyiladi. Butun seriyada boʻlim birliklari va pogʻona iboralari bosqich, oʻrin, band bilan almashtirildi (bilimlar indeksi moduli kgx.js matnlari ham), "pastdan teshib chiqib" → "pastdan chiqib yuqoriga oʻtib". ② Quyidagi havola nomi «Balki… hosila yoqadimi?» deb oʻzgartirildi.
- v2.4 (2026-11-19): Birinchi qadam ⓪ (v1.1) · ① persona bahosi aks ettirildi — ⓪ parametrlar miqyosi «yuz milliardlab» deb toʻgʻrilandi, 0.2 hisob qatori soʻzga aylantirildi («w ni koʻtaramiz/tushiramiz»), ∂ formulasi «formula sifatida koʻrish» ga yigʻildi, oʻrganish tezligi, kross-entropiya, taqsimot siljishi va yolgʻon signal izohlari, 0.3 natijalar jadvaliga yolgʻon signal qatori va «tekshiruv bilan tanlangan ball optimistik» degan bir qator, qahramonlar belgisi, joylashuvga bogʻliq boʻlmagan rasm sarlavhasi. ① (v1.5) boshiga ⓪ ning bir qatorli xulosasi. LECTURE_GUIDE kirish 3 darsga (⓪ dars jadvali, test javoblari jadvali) aylantirildi, ⓪ muqova koʻrsatmasi fs_cover_00 qoʻshildi.
- v2.3 (2026-11-18): Birinchi qadam ① ning 0-bob kirishi (0.1–0.4) ajratilib, kirish qismi **⓪ Sun'iy intellekt modellarida optimallashtirish** (`first_step_0.html`, `build/p6.src.html`, bilimlar indeksi kg_6 · refs_6 · meta_6) sifatida yaratildi. ① (v1.4) sarlavhasi «Balki… hosilani yoqtirasizmi?» ga oʻzgartirildi va prologdan boshlanadi, ② sarlavhasi «Fabrikadan sun'iy intellektgacha» qilib tartiblandi. Seriya nomi «Optimallashtirish birinchi qadam». Mundarijaga ⓪ kartasi qoʻshildi (oʻquv xato xaritasi va oʻrganish yoʻlini oldindan koʻrish, sayohat).
- v2.1 (2026-11-18): Birinchi qadam ② 5.1 ga mini o'yin «Bitta qadam bilan to'pni idish tubiga tushiring» qo'shildi — θ ← θ − η∇L bir qatorda 4 bosqichli tuzilma: 1 Dumaloq idish (L = w₁² + w₂², 10 qadam, masofa (1 − 2η) marta — η = 0.5 bo'lsa bir zumda, η > 1 bo'lsa sakrab chiqadi), 2 Cho'zinchoq idish (0.5w₁² + 4w₂², 25 qadam, tik o'q η < 0.25 ni belgilaydi, yassi o'q qadam sonini belgilaydi, eng yaxshi 14 qadam), 3 Tuman (xuddi shu idish, idish va teshik yashirin, oyoq ostida −∇L o'qi va faqat yo'qotish, qadam davomida η ni o'zgartirish mumkin), 4 Momentum to'p (0.5w₁² + 12.5w₂², 20 qadam, β = 0 bo'lsa imkonsiz, η = 0.06·β = 0.7 bo'lsa 11 qadam). 3 bosqichli yulduz (12 tagacha, brauzerda saqlanadi), har bir hukmda Haru, Moa va doktor sharhi, har qadamda formula yozuvi. Test 1 savol (tik o'q qadam chegarasini belgilaydi), code/check_game51.js tekshiruvi, LECTURE_GUIDE javoblar jadvali yangilandi.
- v2.0 (2026-11-18): 3-qism (v1.2) ⑥ «O'z-o'zidan egiluvchi koordinatalar — silindr va sferada ∇» qo'shildi, seriyaning eng qiyin «Jahannam darvozasi» darajasi (Haru E21 sharshara ko'z yoshlari, img/diff_haru_5.webp). 3D tajriba — dekart, silindrik va sferik almashtirilganda ham ∇V o'qi o'zgarmaydi (farq 0°), faqat birlik vektorlar va komponentlar o'zgaradi, miqyosni unutgan o'q (sariq nuqtali chiziq) burchagi buziladi. Yoy uzunligi r·Δθ tajribasi, miqyos (1, r, 1)·(1, r, r sin θ), belgilar haqida ogohlantirish (θ: silindrda azimut, sferada qutb burchagi, kitoblarda θ·φ almashinadi), r = 0 · sin θ = 0 taxmini, xususiyat masshtablash va tabiiy gradiyent bilan bog'lanish, 2 savol test, manba [6] @matheorems (faqat tuzilishi, yangidan chizilgan). Mundarija: 3-qism kartasida «Jahannam darvozasi» nishoni, qiyinlik tavsifida bir qator. code/check_numbers3.js ga ⑥ tekshiruvi qo'shildi.
- v1.9 (2026-11-16): 1-qism (v1.5) ⑥ «Devor bo'ylab yurish — Lagranj ko'paytuvchisi» qo'shildi — 3D sirt ustida aylana shakldagi cheklov egri chizig'i (qizil) va optimal nuqta, tepadan ko'ringan sath chiziqlarida ∇f va ∇g orasidagi burchak tajribasi (egri yer / misol f = x + y), ikki nomzod (maksimum va minimum) va ∇g ≠ 0 taxmini, n + 1 tenglama, λ = soya narxi (devorni kengaytirsangiz df*/dc = λ) tajribasi, belgilar haqida ogohlantirish (③ dagi xos qiymat λ dan farqi), 2 savol test, manba [19] matharium «Lagrange Multipliers» (faqat tuzilishi, yangidan chizilgan). Birinchi qadam ② 4.2 va 5.4 dan 1-qism ⑥ ga ko'prik. code/check_numbers.js ga ⑥ tekshiruvi qo'shildi.
- v1.8.2 (2026-11-16): Birinchi qadam ①·② kartalaridagi oldindan ko'rish 1–3 qismlar bilan bir xil 3D xaritaga almashtirildi — ① tepalik sirtining urinmasi va nol qiyalikli cho'qqi, ② Q = 2√(LK) ishlab chiqarish sirti ustida 4 mashina kesimi va L = 16 kishi.
- v1.8.1 (2026-11-16): Qiyinlik nishonlari qayta taqsimlandi — idish 1-qism ko'tarilish, 2-qism tog' ko'tarilishi, 3-qism qoyaga chiqish (qism raqami katta bo'lsa qiyinroq). 3-qism kartasidagi «boshlang'ich» yozuvi olib tashlandi.
- v1.8 (2026-11-16): Birinchi qadam nomi «Optimallashtirish birinchi qadam — hosiladan boshlash» deb o'zgartirildi. Birinchi qadam ① v1.3 — 0-bob kirish qo'shildi: 0.1 neyron tarmoqning katta manzarasi va bitta neyron (0.2·0.5·0.43 → 0.608, infografikadan faqat ketma-ketlik olindi, yangidan chizilgan), 0.2 batareya xujayrasidagi nosoz neyronning takroriy o'rganish boshqaruv paneli (3D xato xaritasi ustidagi yo'l, o'quv va tekshiruv xatosi, har qadamda gradiyent va tuzatilgan miqdor), 0.3 ko'p tomonli natijalar jadvali (tekshiruv minimumi 16 qadam va 300 qadam — o'quv xatosi past, lekin 1 ta nosozni o'tkazib yuborgan), 0.4 Pivoting = orqaga qaytib qayta sozlash (3-fabrika: o'sha holda, boshidan, davom ettirib tuzatish), test 3 savol, manba [10]·[11]. Gradiyent takrori «isitish mashqi» deb nomlandi. Mundarija: birinchi qadam ikki kartasida oldindan ko'rish rasmi, besh kartaning hammasida Haru yuz ifodasi qiyinlik nishoni (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Gradiyent, Yakobian va Gessian aks ettirildi — 1-qism (v1.4) xulosasiga uchta taqqoslash jadvali va «uchalasini bog'lovchi chiziq» (transpozitsiya · Gessian = gradiyentning Yakobiani · musbat aniqlik aniqlash · belgilar), ③ Gessian simmetriyasi (Klero · Shvarts) · Gessian va Sylvester · Nyuton usuli «Nyuton qadami» tugmasi (egarda ham to'xtaydi) · 1 savol test, ⑤ JVP·VJP, ② ∇ qutisiga ∇² belgisi haqida ogohlantirish, manbalar [14]~[18]. 3-qism (v1.1) Laplasian joyi belgisi haqida ogohlantirish, birinchi qadam ② (v1.2) 5.3 → Gessian ko'prigi. Bilimlar indeksiga 6 ta da'vo qo'shildi, buzilgan manba muallifi (Wikipedia) tuzatildi.
- v1.6.3 (2026-11-16): ahnboat.xyz kartasi mundarija (index.html) sifatida ochiladigan qilindi. Birinchi qadam ① v1.2 — 3.1 dan keyin «Ko'p sotdik, lekin qo'lga tushgan pul nega kamaydi?» sahnasi (Siya · Moa · Haru → AbaBot «Eng ko'p foyda beradigan sonni tanlaymiz!»), 3.1 ga «Daromad xarajatdan tezroq o'ssa foyda kamayadi» tushuntirishi, bellashuv «Zarar ko'rgan kunlarda ham eshikni ochamizmi?» (ishlab chiqarishni to'xtatish nuqtasi) qilib o'zgartirildi, AbaBot ning anglashi bilan bog'landi.
- v1.6.2 (2026-11-16): Optimallashtirish birinchi qadam ①·② persona auditi aks ettirildi (ikki sahifa v1.1) — epilogdagi «Eyler tenglamasi» variatsion hisobning Eyler–Lagranj tenglamasi va optimal boshqaruvning maksimal printsipi deb tuzatildi, «Eyler uch marta» farqi izohlandi, 5.1 o'rganish tezligi 0.95 va 0.5 hukm matni tuzatildi, 5.4 λ va devor radiusi c juftligi aniq qilindi, 4.4 gradiyent tushishi = inertsiyasiz sirpanish, 5.1 «gradiyent nolini bir zumda topadigan formula yo'q» deb sabab tuzatildi, 5.3 chiziqsizlik jumlasi silliqlandi, ① 1684 «birinchi nashr» deb birxillashtirildi, 1.2 vatar oralig'i h = 1 aniqlandi, sürgichlar va bellashuv jadvali birliklari belgilandi (ming von · o'n ming von · von), non fabrikasi bellashuvidagi «ikkalasi ham zarar» hukmi sharhlandi.
- v1.3 (2026-11-14): Muqova uchta rasm aks ettirildi (mundarija, 1-qism va 2-qism).
- v1.2 (2026-11-14): Laboratoriya ko'nikmasi v1.14 qo'llandi — 8-2 rang tokenlari (oq fon · -soft to'ldirish · qahramon ranglari), tugma qoidalari, kanvas to'ri va muhr ranglari, bilimlar indeksi moduli v1.14 varianti, muqova ko'rsatmasi v1.14 mavsum iborasiga.
- v1.1 (2026-11-14): persona auditi aks ettirildi — oq fon, test javoblarini tarqatish, 3D ko'rinish tugmalari va o'q tugmalari, nuqta sürgichi yakobian, egar bellashuvining chetga chiqishi manfiy xos vektor yo'nalishiga umumlashtirildi, generativ AI qutisi manbalari kuchaytirildi, 2-qism raqamli xulosasiga qadamlar soni yozuvi, yangi boshlovchilar tartibi va bir qatorli intuitsiya, kesim o'lchami moslash usuli izohi, mobil karta to'ri, amaliy qutilar (momentum · Adam · o'rganish tezligi jadvali), o'qituvchi uchun qo'llanma, zaxira muqova nishoni yashirildi.

## 3-qism asosiy raqamlari (tushuntirish modeli)

| Tajriba | Qiymat |
|---|---|
| Manba (x, y, z): quti hisobi (chiqqan − kirgan) ÷ hajm · formula ∇·F | 3.00 · 3 |
| Tezlashuvchi oqim (x, 0, 0): o'qlar parallel bo'lsa ham tarqalish | 1.00 |
| Girdob (−y, x, 0): z o'qi shamol g'ildiragi tezligi · aylanish | 1.00 · (0, 0, 2) |
| Bo'yoq qutisi hajmi, manbadan 0.5 soniya keyin | 4.48 marta = e^(3 × 0.5) |
| Laplasian: idish · gumbaz · egar x² + y² − 2z² | 6 · −6 · 0 |
| Bellashuvda to'g'ri topilgan: drozofila (aylanish hisobi) · AbaBot (tashqi ko'rinish) | 4/4 · 2/4 |

## Birinchi qadam asosiy raqamlari (tushuntirish uchun misol qiymatlar)

| Tajriba | Qiymat |
|---|---|
| ① Non fabrikasi (narx 20 ming von): eng yaxshi ishlab chiqarish · foyda | 10 partiya · 40 ming von (15 partiya bo'lsa −60 ming von) |
| ① Ishlab chiqarishni to'xtatish nuqtasi (AVC minimum) · Zarar-foyda tenglik nuqtasi (ATC minimum) | 8.75 · 15.85 (ming von) |
| ① Uch kunlik bellashuv foydasi yig'indisi: drozofila (MR = MC + to'xtatish) · AbaBot (MR = MC, doim ochiq) | −36.8 · −49.3 (3-kuni −60.0 va −72.6) |
| ② Fabrika (4 mashina): odamlar soni · ishlab chiqarish · foyda | 16 kishi · 16 tonna · 400 ming von |
| ② 16 tonnaning eng kam xarajati · λ = chegaraviy xarajat | 113.14 · 7.07 (qo'shimcha 1 tonna xarajatiga mos) |
| ② Bellashuvda tekshiruv xatosi: birinchi tartib hadi · AbaBot (x₂²) · drozofila (x₁·x₂) | 2.228 · 1.209 · 0.094 |

企画文書: `plan/最適化第一歩_構成案_v3.md`、表紙の指示文: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ru"></a>

# Чаша на осях координат — оптимизация модели на 3D-карте

Комментарии лаборатории: оптимизация модели на 3D-карте, где веса — оси, а ошибка — высота. Есть также вводная серия **«Первый шаг к оптимизации»** для тех, кто впервые видит производные: ⓪ Оптимизация в моделях ИИ → ① А вы любите производные? → ② От фабрики до ИИ. Следует стилю ai-lab-explainer v1.14 («дневная лаборатория», белый фон). Ведут доктор, помощник Хару, исследователь-дрозофила, АбаБот и стажёры Сия и Моа.

- Сайт: https://adminmrobo.github.io/optimization_3d_map/index.ru.html
- Автор: Ан Санъсун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Сверху полоса «Впервые с производными? → Первый шаг к оптимизации» и значки сложности (лица Хару в четырёх степенях: прогулка, подъём, восхождение, скалолазание), ниже части 1–3 с карточками. Все шесть карточек имеют превью и значок сложности. | — |
| Первый шаг ⓪ (введение) | `first_step_0.html` | Оптимизация в моделях ИИ — 0.1 расчёт одного нейрона, 0.2 панель повторного обучения, 0.3 табель обучения и проверки, 0.4 перенастройка на фабрике B → «Как понять, куда исправлять?» ведёт к ① | — |
| Первый шаг ① (введение) | `first_step_1.html` | А вы любите производные? — пролог → разминка (повторение наклона) → глава 1 зачем (мгновенное изменение, предел, нулевой наклон, частная/полная производная) → глава 2 история (хронология, предел, предельная революция) → глава 3 хлебная фабрика (выручка, издержки, прибыль, MR = MC, точка остановки) | Чем больше печь, тем выгоднее? → дрозофила выигрывает (F) |
| Первый шаг ② (введение) | `first_step_2.html` | Глава 4 фабрика (ещё один работник, лагранжиан и λ = предельные издержки, теорема Эйлера, дифференциальные уравнения) → глава 5 ИИ (градиентный спуск и мини-игра «шарик в чашу», цепное правило и обратное распространение, конструирование признаков, регуляризация) → эпилог (время и издержки — в серии о производстве) | Достаточно ли добавить квадраты? → дрозофила выигрывает (F) |
| Часть 1 · Математика | `1_math_map.html` | ① Сечение и один шаг ② Градиент и нормаль (флагшток и тень) ③ Гессиан, собственные значения и предел шага ④ Седловая точка (чипсы) ⑤ Якобиан и обратное распространение ⑥ Идти вдоль ограды (множители Лагранжа, теневая цена) | Нулевой наклон — это дно? → дрозофила выигрывает (F) |
| Часть 2 · Лаборатория | `2_experiment_lab.html` | ① Размер батча (гонка трёх шариков) ② Предел скорости обучения ③ Срез нейросети с 4416 весами ④ Эпохи и переобучение | Маленький батч или полный? → условно (C) |
| Часть 3 · Поле стрелок (введение) | `3_arrow_field.html` | Настоящее пространство x, y, z: ① частная производная (термометр) ② градиент (компас, поверхности уровня) ③ дивергенция (коробка-сетка, краска) ④ ротор (флюгер) ⑤ лапласиан (шесть соседей) | Можно ли по виду понять, крутится ли флюгер? → дрозофила выигрывает (F) |

Все семь страниц — один HTML-файл на белом фоне (внешний запрос — только шрифт). 3D нарисован на Canvas 2D; можно тянуть мышью или крутить кнопками вида и стрелками. Внизу страницы — указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Язык

Эта серия доступна в оригинале на корейском и в шести иностранных версиях.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется его версия. Если вы зашли по адресу перевода, страница откроется как есть.
- Можно добавить `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права

- Четыре инфографики matharium (геометрия поверхности «чипсы», векторные операторы дифференцирования, оператор набла — основа части 3, градиент·якобиан·гессиан), видео matheorems (якобиан и нормаль графа поверхности), Machine Learning from Scratch эпизоды 39 и 43 (Facebook Reels) — материалы, предоставленные пользователем. Исходные рисунки, видео и код в репозиторий не включены; все 3D-карты и графики нарисованы заново.
- Цифры из описаний эпизодов 39 и 43 проверены запуском кода из видео (сверка в блоке проверки части 2). Эксперименты на странице — новый код с теми же идеями, поэтому цифры немного отличаются.
- Статьи: Dauphin и др. (2014), Li и др. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal и др. (2017), He и др. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Вводная серия: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894), HET website, материалы по истории анализа (Il Giardino di Archimede, Wikipedia).
- Адреса и даты исходных публикаций инфографик и видео, предоставленных пользователем, пока не получены, поэтому указано «не подтверждено».
- Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ahn Sangsun.

## Папка

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Пересборка: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Основные числа (пояснительная модель, фиксированное зерно)

| Эксперимент | Значение |
|---|---|
| Дно чаши одного нейрона (w, b), ошибка | (2.00, 1.01), 1.037 |
| Собственные значения гессиана · предел скорости обучения 2/λmax | 1.99 · 5.99 · 0.334 |
| Ошибка после просмотра 1000 карточек: полный батч / батч 10 | 8.020 / 1.068 |
| Ошибка после 100 шагов: полный батч / батч 100 / батч 10 | 1.037 / 1.039 / 1.068 |
| Ошибка в точке остановки у седла: дрозофила / АбаБот | 0.000 / 1.000 |
| Ошибка на валидации нейросети (4·64·64·1, 4416 весов) за 20 эпох: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Переобучение (40 примеров для обучения): эпоха минимума проверки · после 1 500 эпох обучение / проверка | 5 · 0.0002 / 0.243 |

## Обложки

У всех трёх страниц есть обложки (`img/`, WebP 1600·960). Исходные PNG лежат в `img/src/`, описание промптов — в `COVER_PROMPTS_optimization_3d_map.md`.

## Изменения

- v2.8 (2026-11-22): в главах 1–3 добавлен «Угол ИИ — можно ли верить этому ответу?» (после поединка, перед итогами; в оглавлении вверху — «ИИ-суждение»). Один ответ ИИ, оформленный для объяснения, содержит три ложных утверждения → сначала свой вывод → в раскрывающемся блоке вердикт Доктора и числа-обоснования. Глава 1: шаг 0.5 (предел 2 ÷ 5.99 ≈ 0.334, множитель около −2.0), нулевой наклон = дно?, отрицательные собственные значения. Глава 2: выбор последней модели только по ошибке на обучении (ранняя остановка), «большой батч всегда лучше?», «обычно 0.1». Глава 3: спираль (y, x, 0), расходимость Сэма 1? (на самом деле 3), наклон цилиндра по углу без изменений? (делится на расстояние).
- v2.7 (2026-11-22): вторая волна расширения в главах 1–3 — по замечанию «формул много» принцип «сначала словами, потом числом, формулы в раскрывающемся блоке». ① Формулы в главах 1 и 3 (①–⑥) переписаны словами, исходные формулы убраны в «Если нужны формулы (можно пропустить)» (глава 1 ②: касательная и внешнее произведение, ③: симметрия гессиана и Ньютон, ④: гиперболический параболоид, ⑤: якобиан, ⑥: условие Лагранжа и теневая цена, поединок рельефа / глава 3 ⑥: три системы координат для градиента и т.д.). ② 12 оранжевых блоков «Ассистент спросит за тех, кто не любит формулы» (глава 1 ①–⑥, глава 3 ①, ③, ④, ⑤, ⑥): вопрос ассистента → сначала словами → раздел школьной математики → «Попробуем на числах» (нумерованные шаги) → таблица частей формулы (раскрывается) → итог ассистента. Все числа пересчитаны: шаги 0.25, 0.75, 1.1 с множителями 0.5, −0.5, −1.2; x + y на окружности максимум 1.414, λ 0.707; коробка Сэма 0.024 ÷ 0.008 = 3. ③ Повторение за 30 секунд (наклон и частные производные в главе 1, ∇ и ∂ в главе 3), в трёх строках главы 2 добавлено «формулы знать не обязательно». ④ Названия экспериментальных меток переведены на понятный язык («∂f/∂u» → «наклон по u», «λ₁» → «кривизна 1 (λ₁)», «6 × (среднее − центр) ÷ h² ≈ ∇²f» → «значение по среднему соседей»), в таблице ∇ и тегах главы 3 название идёт первым. ⑤ Межстрочный интервал 1.8. Число вопросов в викторине и узлов индекса знаний не изменилось.
- v2.6 (2026-11-22): учтены замечания персоны по 1–5 — ② в таблице итогов сначала «словами», формулы после; перед мини-игрой, Σ в эпилоге и уравнением Эйлера–Лагранжа добавлена фраза простыми словами; в 5.4 пояснение выпуклости, в 4.2 разбор линий равного объёма и равных издержек; блок «Почему выбираем этот метод» на телефоне (до 760px) свёрнут по умолчанию; два рабочих блока (① 3.3 работа в межсезонье, ② 4.2 смета с заданным объёмом поставки). ⓪ Добавлена обложка в стиле пиксель-арт fs_cover_00 (подпись в облачке «каждый раз в какую сторону поворачиваем?» — текст в HTML).
- v2.5 (2026-11-22): Первые шаги ⓪ (v1.2) · ① (v1.6) · ② (v1.4) получили расширение «Лаборатория» (ai-lab-extend): после заголовка добавлен блок «Для тех, кто здесь впервые — три строки об этой странице» (что это, зачем и для какой работы, плюс расшифровка сокращений и знаков), в 20 шагах с формулами добавлены «Зачем нужен этот метод» и «Ассистент, которому трудно даются формулы, спрашивает сам» (школьный раздел математики, таблица частей формулы, проверенные численные примеры), а также 20 диалогов по шагам (включая уточняющий вопрос Доктора, проверяющий поспешный вывод АбаБота). Тексты собраны в `build/extend_data.py` → `build/extend.json` и вставляются `build.js`. По всей серии слова для разделов заменены на «шаг», «место», «пункт» (включая текст модуля указателя знаний kgx.js), «пробиваясь снизу вверх» → «поднимаясь снизу и переваливая наверх». В ссылке внизу ② название изменено на «А вы любите производные?».
- v2.4 (2026-11-19): Первые шаги ⓪ (v1.1) и ① — учтены замечания персоны-оценщика: в ⓪ величина числа параметров исправлена на «сотни миллиардов и более», строка вычисления 0.2 переписана словами («увеличиваем w / уменьшаем w»), формула ∂ свёрнута в «Посмотреть формулу»; добавлены пояснения о скорости обучения, кросс-энтропии, сдвиге распределения и ложной тревоге; в табеле 0.3 — строка ложной тревоги и фраза «точность, выбранная по валидации, оптимистична»; добавлена полоска с персонажами; подпись к рисунку больше не зависит от раскладки. ① (v1.5) — в начале краткое резюме ⓪. LECTURE_GUIDE переписан как 3 занятия по вводному курсу (план занятий ⓪ и таблица ответов на викторину), добавлена инструкция к обложке fs_cover_00.
- v2.3 (2026-11-18): Вводную часть 0 (0.1–0.4) первого шага ① вынесли в новую вступительную часть **⓪ Оптимизация в моделях искусственного интеллекта** (`first_step_0.html`, `build/p6.src.html`, указатель знаний kg_6, refs_6, meta_6). ① (v1.4) переименован в «А вы любите производные?» и начинается с пролога; ② переименован в «От завода до искусственного интеллекта». Название серии: «Первые шаги оптимизации». В оглавление добавлена карточка ⓪ (предпросмотр карты ошибок обучения и траектории, прогулка).
- v2.1 (2026-11-18): В пункт 5.1 первого шага ② добавлена мини-игра «Одним шагом заведи мяч на дно чаши»: θ ← θ − η∇L в четырёх вариантах. 1 Круглая чаша (L = w₁² + w₂², 10 шагов, расстояние (1 − 2η) раз — при η = 0.5 сразу, при η > 1 выпрыгивает). 2 Вытянутая чаша (0.5w₁² + 4w₂², 25 шагов: крутая ось задаёт η < 0.25, пологая определяет число шагов, рекорд 14). 3 Туман (та же чаша, но скрыты контуры и дно, видны только стрелка −∇L под ногами и потеря, η можно менять на ходу). 4 Шар с инерцией (0.5w₁² + 12.5w₂², 20 шагов; при β = 0 невозможно, при η = 0.06, β = 0.7 — 11 шагов). Три звезды на уровень (до 12, сохраняются в браузере), после каждого результата — пояснения Рауля, Моа и Доктора, каждый шаг записывается формулой. Вопрос викторины (крутая ось задаёт предел шага), проверка code/check_game51.js, в LECTURE_GUIDE обновлена таблица ответов.
- v2.0 (2026-11-18): В части 3 (v1.2) добавлен пункт ⑥ «Криволинейные координаты сами меняются — ∇ на цилиндре и сфере». Это самый сложный уровень серии, «адский», Рауль на рисунке E21 с водопадом слёз (img/diff_haru_5.webp). 3D-эксперимент: при переключении декартовых, цилиндрических и сферических координат стрелка ∇V остаётся на месте (отклонение 0°), меняются только базисные векторы и компоненты; стрелка, в которой забыли масштабный множитель (оранжевый пунктир), отклоняется на угол. Эксперимент с длиной дуги r·Δθ, множители (1, r, 1) и (1, r, r sin θ), предупреждение о нотации (θ — азимут у цилиндра, полярный угол у сферы, в разных книгах θ и φ меняются местами), допущение r = 0, sin θ = 0, связь с масштабированием признаков и естественным градиентом, два вопроса викторины, источник [6] @matheorems (только композиция, рисунки новые). В оглавлении на карточке части 3 добавлен значок «адский», в описании сложности — строка про адский уровень. В code/check_numbers3.js добавлена проверка ⑥.
- v1.9 (2026-11-16): В части 1 (v1.5) добавлен пункт ⑥ «Идти вдоль ограды — множители Лагранжа». На 3D-поверхности показана кривая ограничения в форме окружности (красным) и оптимальная точка, на контурной карте сверху — эксперимент с углом между ∇f и ∇g (неровный участок / пример f = x + y), два кандидата (максимум и минимум) и допущение ∇g ≠ 0, система из n + 1 уравнения, λ = теневая цена (при расширении ограды df*/dc = λ), предупреждение о нотации (отличать от собственного значения λ в ③), два вопроса викторины, источник [19] matharium «Lagrange Multipliers» (только композиция, рисунки новые). В первых шагах ② в пп. 4.2 и 5.4 добавлен мост к ⑥ части 1. В code/check_numbers.js добавлена проверка ⑥.
- v1.8.2 (2026-11-16): Превью карточек ① и ② в первых шагах заменены на такие же 3D-карты, как в частях 1–3: ① — касательная к холму и вершина с нулевым наклоном; ② — сечения четырёх станков на поверхности выпуска Q = 2√(LK), при L = 16 рабочих.
- v1.8.1 (2026-11-16): Переназначены значки сложности — часть 1 «Спуск» (чаша), часть 2 «Восхождение», часть 3 «Скалолазание» (чем больше номер части, тем сложнее). Надпись «Вводный» на карточке части 3 удалена.
- v1.8 (2026-11-16): Название первых шагов изменено на «Первые шаги оптимизации — начиная с производных». Первые шаги ① v1.3 — добавлена вводная часть 0: 0.1 Общая картина нейросети и один нейрон (0.2 · 0.5 · 0.43 → 0.608; инфографика взята только как образец порядка, рисунок новый), 0.2 Динамическая панель обучения нейрона, отвечающего за бракованную ячейку батареи (траектория на 3D-карте ошибки, ошибка обучения и валидации, на каждом шаге — градиент и поправка), 0.3 Табель по нескольким показателям (минимум на валидации на 16-м шаге против 300-го — ошибка обучения низкая, но один брак пропущен), 0.4 «Пивотинг» = вернуться и перенастроиться заново (завод B: как есть, с нуля, продолжить с исправлением), три вопроса викторины, источники [10] и [11]. Повторение градиента переименовано в «разминку». В оглавлении на двух карточках первых шагов — превью-рисунки, на всех пяти карточках — значок сложности с мимикой Рауля (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Добавлены градиент, якобиан и гессиан — в части 1 (v1.4) в резюме добавлена таблица сравнения трёх объектов и «нить, связывающая их» (транспонирование и гессиан = якобиан градиента, определённость, обозначения), в ③ — симметрия гессиана (теоремы Клеро и Шварца), гессиан и метод Ньютона с кнопкой «шаг Ньютона» (останавливается и в седловой точке), один вопрос викторины; в ⑤ — JVP и VJP; в блоке ② — предупреждение о нотации ∇² для ∇, источники [14]–[18]. В части 3 (v1.1) — предупреждение о обозначении лапласиана, в первых шагах ② (v1.2) — мост от 5.3 к гессиану. В указатель знаний добавлено 6 утверждений, исправлено неверное имя автора в источнике (Wikipedia).
- v1.6.3 (2026-11-16): Карточка ahnboat.xyz теперь открывает оглавление (index.html). Первые шаги ① v1.2 — после пункта 3.1 добавлена сцена «Продали много, почему прибыль упала?» (Сия, Моа, Рауль → АбаБот: «Надо выбрать, какой выпуск даёт самую большую прибыль!»), в 3.1 добавлено объяснение «если затраты растут быстрее выручки, прибыль падает», а сражение переформулировано как «откроем ли завод в день, когда он работает в убыток?» (точка остановки производства), чтобы оно связывалось с открытием АбаБота.
- v1.6.2 (2026-11-16): Учтены замечания персоны-оценщика для первых шагов ① и ② (обе страницы v1.1): в эпилоге «уравнение Эйлера» исправлено на уравнение Эйлера–Лагранжа вариационного исчисления и принцип максимума для оптимального управления, добавлено пояснение о трёх разных «Эйлерах»; в 5.1 исправлены формулировки для скорости обучения 0.95 и 0.5; в 5.4 явно указана пара λ и радиус ограды c; в 4.4 градиентный спуск = скольжение без инерции; в 5.1 причина изменена на «нет формулы, которая сразу даёт решение для нулевого градиента»; в 5.3 доработано предложение о нелинейности; в ① 1684 год везде заменён на «первое издание»; в 1.2 явно указано h = 1 для секущей; в ползунках и таблицах сражений добавлены единицы (тыс. won, млн won, won); в сражении хлебного завода добавлено объяснение вердикта «оба в убытке».
- v1.3 (2026-11-14): Учтены три обложки (оглавление, часть 1 и часть 2).
- v1.2 (2026-11-14): Применён навык лаборатории v1.14 — цветовые токены раздела 8-2 (белый фон, заливка -soft, цвета персонажей), правила кнопок, сетка канваса и цвета отметок, модуль указателя знаний v1.14, инструкция к обложке в сезонной формулировке v1.14.
- v1.1 (2026-11-14): Учтены замечания персоны-оценщика — белый фон, распределение правильных ответов викторины по позициям, кнопки ракурса 3D и управление стрелками, ползунок точки для якобиана, обобщение «отхода» в седловом сражении на направление собственного вектора с отрицательным собственным значением, усиление источников в блоке генеративного ИИ, пояснение о количестве шагов в числовом резюме части 2, рекомендация порядка чтения для новичков и однострочная интуиция, комментарий о способе подгонки масштаба сечения, сетка карточек на мобильных, блоки практики (момент, Adam, расписания скорости обучения), методичка для преподавателя, скрытие значка на запасной обложке.

## Основные числа части 3 (поясняющая модель)

| Эксперимент | Значение |
|---|---|
| Источник (x, y, z): (вытекает − втекает) ÷ объём в ячейке · формула ∇·F | 3.00 · 3 |
| Ускоряющийся поток (x, 0, 0): стрелки параллельны, но дивергенция ненулевая | 1.00 |
| Вихрь (−y, x, 0): скорость вращения вокруг оси z · ротор | 1.00 · (0, 0, 2) |
| Объём капли краски, через 0.5 с от источника | в 4.48 раза = e^(3 × 0.5) |
| Лапласиан: чаша · купол · седло x² + y² − 2z² | 6 · −6 · 0 |
| Угаданных сражений: Моа (вычисление ротора) · АбаБот (по внешнему виду) | 4/4 · 2/4 |

## Основные числа первых шагов оптимизации (поясняющие примерные значения)

| Эксперимент | Значение |
|---|---|
| ① Хлебный завод (цена 20 тыс. won): оптимальный выпуск · прибыль | 10 штук · 40 тыс. won (при 15 штуках −60 тыс. won) |
| ① Точка остановки производства (минимум AVC) · точка безубыточности (минимум ATC) | 8.75 · 15.85 (тыс. won) |
| ① Сумма прибыли за три дня сражения: Моа (MR = MC + остановка) · АбаБот (MR = MC, всегда открыт) | −36.8 · −49.3 (на 3-й день −60.0 против −72.6) |
| ② Завод (4 станка): число рабочих · выпуск · прибыль | 16 рабочих · 16 т · 400 тыс. won |
| ② Минимальные издержки при 16 т · λ = предельные издержки | 113.14 · 7.07 (совпадает с добавочными издержками на 1 т) |
| ② Ошибка валидации в сражении: линейный член · АбаБот (x₂²) · Моа (x₁·x₂) | 2.228 · 1.209 · 0.094 |

企画文書: `plan/最適化第一歩_構成案_v3.md`、表紙の指示文: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="vi"></a>

# Cái bát trên hệ trục — tối ưu mô hình qua bản đồ 3D

Đây là bài giải thích của phòng thí nghiệm nhìn tối ưu mô hình trên bản đồ 3D với trọng số là trục tọa độ và sai số là độ cao. Cũng có **“Bước đầu tối ưu”** — ba phần nhập môn cho người mới về đạo hàm (⓪ Tối ưu trong mô hình AI → ① Bạn có thích đạo hàm không? → ② Từ xưởng đến AI). Theo kỹ năng ai-lab-explainer v1.14 (“Phòng thí nghiệm ban ngày”, nền trắng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot cùng thực tập sinh Sia và Moa dẫn dắt.

- Trang: https://adminmrobo.github.io/optimization_3d_map/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Băng “Nếu đạo hàm còn mới với bạn → Bước đầu tối ưu” ở đầu trang và bảng khuôn mặt độ khó (bốn cấp biểu cảm của Haru: đi dạo, dốc lên, leo núi, vách đá), bên dưới là phần 1–3 bát. Sáu thẻ đều có ảnh xem trước và huy hiệu độ khó | — |
| Bước đầu tối ưu ⓪ (mở đầu) | `first_step_0.html` | Tối ưu trong mô hình AI — 0.1 tính một nơ-ron, 0.2 bảng điều khiển học lặp, 0.3 bảng điểm huấn luyện/kiểm định, 0.4 chỉnh lại hướng ở xưởng B (pivot) → nối sang ① bằng “Sửa theo hướng nào thì ai chỉ?” | — |
| Bước đầu tối ưu ① (nhập môn) | `first_step_1.html` | Bạn có thích đạo hàm không? — Lời mở đầu → khởi động (ôn độ dốc) → chương 1 vì sao dùng (biến thiên tức thời, cận biên, độ dốc 0, đạo hàm riêng/toàn phần) → chương 2 lịch sử (dòng thời gian, giới hạn, cách mạng cận biên) → chương 3 xưởng bánh (doanh thu, chi phí, lợi nhuận, MR = MC, điểm ngừng sản xuất) | Nướng càng nhiều thì lãi càng cao? → Ruồi giấm thắng (F) |
| Bước đầu tối ưu ② (nhập môn) | `first_step_2.html` | Chương 4 xưởng (thêm một người, Lagrangian và λ = chi phí cận biên, định lý Euler, phương trình vi phân) → chương 5 AI (hạ gradient và trò chơi nhỏ “thả bóng vào bát”, quy tắc dây chuyền và lan truyền ngược, kỹ thuật đặc trưng phi tuyến vs tương tác, số hạng điều chuẩn) → hậu ký (thời gian và chi phí thuộc phần sản xuất) | Chỉ thêm số hạng bình phương là đủ? → Ruồi giấm thắng (F) |
| Phần 1 Toán | `1_math_map.html` | ① Mặt cắt và một bước ② Gradient và pháp tuyến (cờ và bóng) ③ Hessian, trị riêng và giới hạn bước ④ Điểm yên ngựa (khoai tây chiên) ⑤ Jacobian và lan truyền ngược ⑥ Đi dọc hàng rào (nhân tử Lagrange, giá bóng) | Độ dốc 0 có phải đáy không? → Ruồi giấm thắng (F) |
| Phần 2 Phòng thí nghiệm | `2_experiment_lab.html` | ① Kích thước batch (đua ba quả bóng) ② Giới hạn tốc độ học ③ Mặt cắt mạng nơ-ron 4.416 trọng số ④ Epoch và quá khớp | Batch nhỏ hay batch đầy? → Có điều kiện (C) |
| Phần 3 Cánh đồng mũi tên (nhập môn) | `3_arrow_field.html` | Trong không gian ba trục x·y·z thật: ① đạo hàm riêng (nhiệt kế) ② gradient (la bàn và mặt đẳng trị) ③ phân kỳ (hộp lưới và mực) ④ xoáy (chong chóng) ⑤ Laplacian (sáu nhà hàng xóm) | Nhìn hình dạng có biết chong chóng có quay không? → Ruồi giấm thắng (F) |

Cả bảy trang đều là một file HTML nền trắng (ngoài một phông chữ). 3D vẽ trực tiếp bằng Canvas 2D; kéo hoặc dùng nút góc nhìn và phím mũi tên để xoay. Cuối trang có chỉ mục tri thức (`#kg`) và gói xuất ontology/thư mục (`#export`).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền

- Bốn infographic matharium (hình học yên khoai tây chiên bề mặt cong, toán tử đạo hàm vector, toán tử nabla (Del) — nền của phần 3, gradient–Jacobian–Hessian), video matheorems (Jacobian và pháp tuyến của mặt đồ thị), Machine Learning from Scratch tập 39 và 43 (Facebook Reels) — là tài liệu do người dùng cung cấp. Không đưa hình, video hay mã gốc vào kho này; 3D và đồ thị đều vẽ lại mới.
- Các con số trong phần mô tả tập 39 và 43 được xác nhận bằng cách chạy lại đúng mã trong video (hộp kiểm chứng phần 2). Thí nghiệm trên trang là mã viết lại theo cùng ý tưởng nên số hơi khác.
- Bài báo: Dauphin và cộng sự (2014), Li và cộng sự (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal và cộng sự (2017), He và cộng sự (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Bước đầu: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) và trang HET, tài liệu lịch sử giải tích (Il Giardino di Archimede, Wikipedia).
- Địa chỉ và ngày đăng gốc của các tài liệu do người dùng cung cấp (infographic, video) chưa nhận được nên ghi là “chưa xác minh”.
- Tên nhân vật, thiết lập và hình ảnh thuộc về tác giả Ahn Sangsun, không được dùng nếu không có sự cho phép.

## Thư mục

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Tạo lại: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Các số liệu chính (mô hình minh họa, hạt giống cố định)

| Thí nghiệm | Giá trị |
|---|---|
| Đáy bát của một nơ-ron (w, b), sai số | (2.00, 1.01), 1.037 |
| Trị riêng Hessian · giới hạn tốc độ học 2/λmax | 1.99 · 5.99 · 0.334 |
| Sai số sau 1.000 thẻ: batch đầy / batch 10 | 8.020 / 1.068 |
| Sai số sau 100 bước: batch đầy / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Sai số nơi dừng ở điểm yên ngựa: Ruồi giấm / AbaBot | 0.000 / 1.000 |
| Sai số kiểm định mạng nơ-ron (4·64·64·1, 4.416 trọng số) sau 20 epoch: η 0,00001 / 0,1 / 10 | 0.261 / 0.0083 / 0.393 |
| Quá khớp (40 dữ liệu huấn luyện): epoch có sai số kiểm định thấp nhất · huấn luyện / kiểm định sau 1,500 epoch | 5 · 0.0002 / 0.243 |

## Ảnh bìa

Cả ba trang đều có ảnh bìa (`img/`, WebP 1600·960). Ảnh PNG gốc nằm trong `img/src/`, và chỉ dẫn là `COVER_PROMPTS_optimization_3d_map.md`.

## Nội dung đã sửa

- v2.8 (2026-11-22): Thêm "Góc phán đoán AI — có thể tin nguyên câu trả lời này không?" vào bát 1~3 (sau phần đối đầu, trước phần tóm tắt, mục "Phán đoán AI" trong mục lục đầu trang). Một câu trả lời AI mô phỏng chứa ba khẳng định sai → tự phán đoán trước → phán quyết của tiến sĩ và số liệu trong hộp gập. Phần 1: tốc độ học 0.5 (giới hạn 2 ÷ 5.99 ≈ 0.334, hệ số khoảng −2.0)·gradient 0 = đáy?·trị riêng âm. Phần 2: chọn mô hình chỉ bằng sai số huấn luyện (dừng sớm)·batch lớn luôn tốt?·"thường là 0.1". Phần 3: trường (y, x, 0) hình chong chóng·phân kỳ của nguồn là 1? (thực tế 3)·độ dốc theo góc trụ giữ nguyên? (chia cho quãng đường).
- v2.7 (2026-11-22): Áp dụng đợt mở rộng lab thứ 2 cho Bát 1~3 — theo ý kiến rằng có quá nhiều công thức, nên làm theo nguyên tắc "nói bằng lời trước, cho một lần bằng số, phần công thức thì gấp lại". ① Đã viết lại câu chứa công thức trong Bát 1 ②~⑥ và Bát 3 ①~⑥ thành lời; công thức gốc đưa vào hộp gấp có nhãn 「Nếu xem bằng công thức (không biết cũng được)」 (Bát 1 ②: giải thích tiếp tuyến và tích ngoài; ③: đối xứng Hessian và Newton; ④: mặt parabol hypebol; ⑤: Jacobian; ⑥: điều kiện Lagrange và giá bóng; Địa hình đối đầu / Bát 3 ⑥: gradient trong ba hệ tọa độ, v.v.). ② Đã thêm 12 hộp màu cam 「Trợ lý không giỏi toán công thức sẽ hỏi thay bạn」 (Bát 1 ①~⑥, Bát 3 ①·③·④·⑤·⑥) — câu hỏi của trợ lý → nói bằng lời trước → đơn vị toán ở trường → thử làm một lần bằng số (các bước đánh số) → bảng mảnh công thức (gấp) → trợ lý tóm tắt. Mọi con số đã được tính lại để kiểm tra (ví dụ: bước 0.25·0.75·1.1 có hệ số 0.5·−0.5·−1.2; giá trị x + y lớn nhất trên đường tròn 1.414, λ 0.707; hộp mẫu 0.024 ÷ 0.008 = 3). ③ Thêm 「Ôn tập 30 giây」 (Bát 1 về độ dốc và đạo hàm riêng, Bát 3 về ∇ và ∂); hộp 3 dòng của Bát 2 ghi thêm 「không cần biết công thức cũng được」. ④ Đổi tên ký hiệu thí nghiệm sang tiếng Việt: "∂f/∂u" → "độ dốc theo u", "λ₁" → "độ cong 1 (λ₁)", "6 × (trung bình − giữa) ÷ h² ≈ ∇²f" → "giá trị tính từ trung bình các điểm lân cận"; bảng ∇ và nhãn Bát 3 đưa tên lên trước. ⑤ Giãn dòng 1.8. Số câu đố và số nút trong chỉ mục tri thức giữ nguyên.
- v2.6 (2026-11-22): Phản hồi kiểm tra persona bổ sung nhiệm vụ 1–5 — ② đưa bảng tóm tắt “nói bằng lời” lên trước, công thức xuống sau; thêm một dòng lời trước luật trò chơi nhỏ, Σ hậu ký và Euler–Lagrange; giải thích 5.4 lồi, 4.2 đường đẳng lượng/đẳng phí; hộp “Vì sao dùng phương pháp này” mở ở trạng thái thu gọn trên điện thoại (≤760px); 2 hộp nghiệp vụ (① 3.3 vận hành dây chuyền mùa thấp điểm, ② 4.2 báo giá có sản lượng giao cố định). ⓪ Áp dụng bìa pixel fs_cover_00 (bong bóng “Mỗi lần sửa theo hướng nào?” là chữ HTML).
- v2.5 (2026-11-22): Mở rộng Bước đầu tiên ⓪(v1.2)·①(v1.6)·②(v1.4) bằng phần mở rộng phòng thí nghiệm (ai-lab-extend) — sau phần đầu có "Dành cho người mới — 3 dòng cho trang này" (nội dung·lý do·ứng dụng + giải thích viết tắt và ký hiệu), 20 bước có công thức có "Vì sao dùng phương pháp này" và "Trợ lý ngại toán sẽ hỏi thay bạn" (đơn vị toán phổ thông, bảng mảnh công thức, ví dụ số đã kiểm tra lại), và 20 đoạn hội thoại theo bước (có câu hỏi của Tiến sĩ kiểm tra kết luận vội vàng của AbaBot). Đưa lời thoại vào `build/extend_data.py` → `build/extend.json` và `build.js` chèn vào. Trong toàn bộ loạt, thay từ chỉ đơn vị phân mục và cách nói thang bậc bằng bước·vị trí·mục (kể cả văn bản mô-đun chỉ mục tri thức kgx.js), "đâm xuyên từ dưới lên" → "đi lên từ dưới và vượt qua". Đổi tên liên kết dưới ② thành "Hả… bạn có thích đạo hàm không?".
- v2.4 (2026-11-19): Bước đầu tiên ⓪(v1.1)·①(v1.5) phản ánh đánh giá persona — ⓪ sửa quy mô tham số thành "hàng trăm tỷ trở lên", đổi dòng tính 0.2 thành lời ("tăng/giảm w") và gập công thức ∂ vào "xem công thức", giải thích tốc độ học, cross-entropy, dịch chuyển phân phối và báo động giả, thêm dòng báo động giả vào bảng điểm 0.3 cùng một dòng "điểm chọn theo xác thực thường lạc quan", dải nhân vật, tiêu đề hình không phụ thuộc bố cục. ①(v1.5) thêm một dòng tóm tắt ⓪ ở đầu. Đưa LECTURE_GUIDE thành 3 tiết nhập môn (bảng tiết ⓪·bảng đáp án quiz), thêm chỉ dẫn bìa fs_cover_00 cho ⓪.
- v2.3 (2026-11-18): Tách 0 chương mở đầu (0.1~0.4) của ① Bước đầu tiên khỏi bài và lập **⓪ Tối ưu hóa trong mô hình trí tuệ nhân tạo** (`first_step_0.html`, `build/p6.src.html`, chỉ mục tri thức kg_6·refs_6·meta_6). ①(v1.4) đổi tiêu đề thành "Hả… bạn có thích đạo hàm không?" và bắt đầu từ phần mở đầu, ② đổi tiêu đề thành "Từ nhà máy đến trí tuệ nhân tạo". Tên loạt là "Bước đầu tiên tối ưu hóa". Thêm thẻ ⓪ vào mục lục (xem trước bản đồ sai số huấn luyện và đường học, dạo chơi).
- v2.1 (2026-11-18): Thêm trò chơi nhỏ "Đưa quả bóng vào đáy bát bằng một bước" vào mục 5.1 của ② — cấu trúc 4 phần với θ ← θ − η∇L: 1 Bát tròn (L = w₁² + w₂², 10 bước, khoảng cách (1 − 2η) lần — η = 0.5 thì một bước, η > 1 thì bật ra ngoài), 2 Bát dài (0.5w₁² + 4w₂², 25 bước, trục dốc quyết định η < 0.25 và trục thoải quyết định số bước, tối đa 14 bước), 3 Sương mù (cùng bát nhưng ẩn bát và lỗ, chỉ hiện mũi tên −∇L dưới chân và mất mát, có thể đổi η giữa chừng), 4 Quả bóng có đà (0.5w₁² + 12.5w₂², 20 bước, β = 0 thì không thể, η = 0.06·β = 0.7 thì 11 bước). Ba cấp sao (tối đa 12 sao, lưu trong trình duyệt), mỗi lần phán đoán có giải thích của Haru·Moa·Tiến sĩ, mỗi bước ghi lại công thức. Thêm 1 câu quiz (trục dốc quyết định giới hạn bước), kiểm tra bằng code/check_game51.js, cập nhật bảng đáp án LECTURE_GUIDE.
- v2.0 (2026-11-18): Thêm ⑥ "Tọa độ tự uốn — ∇ trên hình trụ·mặt cầu" vào Tập 3(v1.2), bài khó nhất loạt "Hell Gate" với E21 Haru thác nước đẫm nước mắt (img/diff_haru_5.webp). Thí nghiệm 3D — đổi giữa Descartes·trụ·cầu mà mũi tên ∇V vẫn y nguyên (chênh 0°), chỉ có vectơ đơn vị và thành phần thay đổi, mũi tên bỏ quên hệ số (nét đứt cam) lệch góc. Thí nghiệm độ dài cung r·Δθ, hệ số (1, r, 1)·(1, r, r sin θ), lưu ý ký hiệu (θ: hình trụ là góc phương vị, hình cầu là góc cực, mỗi sách đổi θ·φ), giả định r = 0·sin θ = 0, liên hệ với chuẩn hóa đặc trưng·gradient tự nhiên, 2 câu quiz, nguồn [6] @matheorems (chỉ tham khảo cấu trúc, vẽ mới). Mục lục: thẻ Tập 3 có huy hiệu Hell Gate, mô tả độ khó có một dòng Hell Gate. Thêm kiểm tra ⑥ vào code/check_numbers3.js.
- v1.9 (2026-11-16): Thêm ⑥ "Đi dọc hàng rào — nhân tử Lagrange" vào Tập 1(v1.5) — đường cong ràng buộc hình tròn (đỏ) và điểm tối ưu trên mặt cong 3D, thí nghiệm góc giữa ∇f·∇g trên đường đồng mức nhìn từ trên (đất cong / ví dụ f = x + y), hai ứng viên (cực đại·cực tiểu) và giả định ∇g ≠ 0, hệ n + 1 phương trình, thí nghiệm λ = giá bóng (nới hàng rào thì df*/dc = λ), lưu ý ký hiệu (phân biệt với trị riêng λ ở ③), 2 câu quiz, nguồn [19] matharium "Lagrange Multipliers" (chỉ tham khảo cấu trúc, vẽ mới). Bắc cầu từ ② 4.2·5.4 đến ⑥ Tập 1. Thêm kiểm tra ⑥ vào code/check_numbers.js.
- v1.8.2 (2026-11-16): Thay ảnh xem trước thẻ ①·② Bước đầu tiên bằng bản đồ 3D giống Tập 1~3 — ① tiếp tuyến trên mặt đồi và đỉnh có độ dốc 0, ② bốn máy cắt ngang mặt sản lượng Q = 2√(LK) với L = 16 người.
- v1.8.1 (2026-11-16): Gán lại huy hiệu độ khó — Tập 1 bát là Dốc xuống, Tập 2 là Leo núi, Tập 3 là Vách đá (số tập càng lớn càng khó). Xóa chữ "Nhập môn" trên thẻ Tập 3.
- v1.8 (2026-11-16): Đổi tên Bước đầu tiên thành "Tối ưu hóa — Bắt đầu từ đạo hàm". Bước đầu tiên ① v1.3 — thêm chương mở đầu 0: 0.1 bức tranh lớn về mạng nơ-ron và một nơ-ron (0.2·0.5·0.43 → 0.608, lấy thứ tự từ infographic nhưng vẽ mới), 0.2 bảng điều khiển học lặp của nơ-ron pin lỗi (đường đi trên bản đồ sai số 3D, sai số huấn luyện·xác thực, độ dốc và lượng sửa mỗi bước), 0.3 bảng điểm nhiều mặt (điểm xác thực thấp nhất ở 16 bước vs 300 bước — sai số huấn luyện thấp nhưng bỏ sót 1 pin lỗi), 0.4 Pivoting = quay lại chỉnh đốn (nhà máy B: giữ nguyên·làm lại từ đầu·sửa tiếp), 3 câu quiz, nguồn [10]·[11]. Ôn tập độ dốc thành "khởi động". Mục lục: hai thẻ Bước đầu tiên có ảnh xem trước, cả năm thẻ có huy hiệu độ khó với biểu cảm Haru (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Phản ánh gradient·Jacobian·Hessian — tổng kết Tập 1(v1.4) có bảng so sánh ba khái niệm và "dòng nối ba khái niệm" (chuyển vị·Hessian = Jacobian của gradient·phân loại xác định dấu·ký hiệu), ③ đối xứng Hessian (Clairaut·Schwarz) và Hesse với tiêu chuẩn Sylvester·phương pháp Newton và nút "Một bước Newton" (dừng cả trên yên ngựa)·1 câu quiz, ⑤ JVP·VJP, lưu ý ký hiệu ∇² trong hộp ∇ ở ②, nguồn [14]~[18]. Lưu ý ký hiệu cho chỗ Laplacian ở Tập 3(v1.1), Bước đầu tiên ②(v1.2) 5.3 làm cầu nối đến Hessian. Thêm 6 chủ đề vào chỉ mục tri thức, sửa tên tác giả nguồn bị lỗi (Wikipedia).
- v1.6.3 (2026-11-16): Thẻ ahnboat.xyz mở ra mục lục (index.html). Bước đầu tiên ① v1.2 — sau 3.1 thêm cảnh "Bán nhiều mà sao tiền lãi lại giảm?" (Sia·Moa·Haru → AbaBot "Phải chọn số lượng nào lãi nhiều nhất đây!"), 3.1 thêm giải thích "nếu chi phí tăng nhanh hơn doanh thu thì lợi nhuận giảm", đổi phần đối đầu thành "Ngày lỗ có nên vẫn mở cửa không?" (điểm ngừng sản xuất) để nối với nhận thức của AbaBot.
- v1.6.2 (2026-11-16): Phản ánh đánh giá persona cho Bước đầu tiên ①·② (v1.1 mỗi trang) — sửa "phương trình Euler" trong phần kết thành phương trình Euler–Lagrange của phép biến phân·nguyên lý cực đại của điều khiển tối ưu, thêm chú thích phân biệt "ba lần Euler", sửa lời phán đoán tốc độ học 0.95·0.5 ở 5.1, ghi rõ cặp λ và bán kính hàng rào c ở 5.4, 4.4 làm rõ gradient descent = trượt không quán tính, 5.1 sửa lý do thành "không có công thức giải đạo hàm bằng 0 một lần", làm rõ câu phi tuyến ở 5.3, ① thống nhất 1684 là "lần xuất bản đầu", ghi h = 1 cho cát tuyến ở 1.2, ghi đơn vị cho thanh trượt và bảng đối đầu (nghìn won·vạn won·won), giải thích phán đoán "cả hai đều lỗ" của đối đầu nhà máy bánh.
- v1.3 (2026-11-14): Phản ánh ba hình bìa (mục lục·Tập 1·Tập 2).
- v1.2 (2026-11-14): Áp dụng kỹ năng phòng thí nghiệm v1.14 — mã màu 8-2 (nền trắng·nền -soft·màu nhân vật), quy tắc nút, lưới canvas và màu con dấu, bản mô-đun chỉ mục tri thức v1.14, chỉ dẫn bìa đổi thành câu mùa v1.14.
- v1.1 (2026-11-14): Phản ánh đánh giá persona — nền trắng, phân tán vị trí đáp án quiz, nút góc nhìn 3D và phím mũi tên, thanh trượt điểm Jacobian, khái quát hóa việc né theo hướng vectơ riêng âm cho đối đầu yên ngựa, bổ sung nguồn cho hộp AI tạo sinh, ghi số bước trong tóm tắt số của Tập 2, hướng dẫn thứ tự cho người mới·trực giác một dòng, chú thích cách khớp kích thước tiết diện, lưới thẻ di động, hộp thực hành (momentum·Adam·lịch tốc độ học), hướng dẫn giảng viên, ẩn huy hiệu bìa thay thế.

## Số liệu chính Tập 3 (mô hình minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| Mẫu (x, y, z): tính hộp (ra − vào) ÷ thể tích · công thức ∇·F | 3.00 · 3 |
| Dòng nhanh dần (x, 0, 0): mũi tên song song nhưng vẫn phân kỳ | 1.00 |
| Xoáy (−y, x, 0): tốc độ cánh quạt trục z · độ xoáy | 1.00 · (0, 0, 2) |
| Thể tích hộp mực, 0.5 giây sau nguồn | 4.48 lần = e^(3 × 0.5) |
| Laplacian: bát · vòm · yên ngựa x² + y² − 2z² | 6 · −6 · 0 |
| Số đáp án đúng đối đầu: ruồi giấm (tính độ xoáy) · AbaBot (nhìn hình dạng) | 4/4 · 2/4 |

## Số liệu chính Bước đầu tiên tối ưu hóa (ví dụ minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| ① Nhà máy bánh (giá 20 nghìn won): sản lượng tối ưu · lợi nhuận | 10 mẻ · 40,000 won (15 mẻ thì −60,000 won) |
| ① Điểm ngừng sản xuất (AVC thấp nhất) · điểm hòa vốn (ATC thấp nhất) | 8.75 · 15.85 (nghìn won) |
| ① Tổng lợi nhuận ba ngày đối đầu: ruồi giấm (MR = MC + ngừng) · AbaBot (MR = MC, luôn mở) | −36.8 · −49.3 (ngày 3: −60.0 vs −72.6) |
| ② Nhà máy (4 máy): số người · sản lượng · lợi nhuận | 16 người · 16 tấn · 400,000 won |
| ② Chi phí tối thiểu cho 16 tấn · λ = chi phí biên | 113.14 · 7.07 (khớp với chi phí thêm 1 tấn) |
| ② Sai số xác thực đối đầu: số hạng bậc nhất · AbaBot (x₂²) · ruồi giấm (x₁·x₂) | 2.228 · 1.209 · 0.094 |

企画文書: `plan/最適化第一歩_構成案_v3.md`、表紙の指示文: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Koordinata oʻqlaridagi idish — 3D xarita orqali model optimallashtirish

Og‘irliklarni koordinata o‘qlari, xatoni balandlik qilib olingan 3D xarita ustida model optimallashtirishni ko‘rsatadigan laboratoriya sharhi. Hosilani endi boshlaganlar uchun mo‘ljallangan uch qismli **«Optimallashtirish birinchi qadam»** (⓪ Sun’iy intellekt modelida optimallashtirish → ① Hosila yoqadimi? → ② Fabrikadan sun’iy intellektgacha) ham bor. Laboratoriya ko‘nikmasi ai-lab-explainer v1.14 («Kunduzgi laboratoriya», oq fon)ga amal qiladi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot, shuningdek stajyorlar Sia va Moa olib boradi.

- Sayt: https://adminmrobo.github.io/optimization_3d_map/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Tepadagi "Hosila birinchi marta bo‘lsa → Optimallashtirish birinchi qadam" tasmasi va Haruning yuz ifodasi bilan qiyinlik jadvali (sayr, ko‘tarilish, tog‘ tirmashish, qoya), undan keyin idish 1–3 qismlari. Oltita kartaning hammasida oldindan ko‘rish rasmi va qiyinlik belgisi bor | — |
| Optimallashtirish birinchi qadam ⓪ (kirish) | `first_step_0.html` | Sun’iy intellekt modelida optimallashtirish — 0.1 bitta neyronni hisoblash, 0.2 takroriy o‘rganish boshqaruv paneli, 0.3 mashq/tekshiruv baho varaqasi, 0.4 fabrika B da qayta yo‘nalish (pivot) → «Qaysi tomonga tuzatishni kim aytadi?» savoli bilan ① qismga bog‘lanadi | — |
| Optimallashtirish birinchi qadam ① (kirish) | `first_step_1.html` | Hosila yoqadimi? — prolog → isitish mashqi (qiyalikni takrorlash) → 1-bob nega kerak (lahzali o‘zgarish, chegara, qiyalik 0, xususiy/to‘liq hosila) → 2-bob tarix (xronologiya, limit, chegaraviy inqilob) → 3-bob non fabrikasi (daromad, xarajat, foyda, MR = MC, ishlab chiqarishni to‘xtatish nuqtasi) | Ko‘proq pishirsak foyda ko‘payadimi? → Pashsha g‘olib (F) |
| Optimallashtirish birinchi qadam ② (kirish) | `first_step_2.html` | 4-bob fabrika (yana bir odam, Lagranjian va λ = chegaraviy xarajat, Eyler teoremasi, differensial tenglamalar) → 5-bob sun’iy intellekt (pastga tushish va «idishga to‘p solish» mini o‘yini, zanjir qoidasi va teskari tarqalish, xususiyat muhandisligi: nochiziqlilik va o‘zaro ta’sir, muntazamlashtirish) → epilog (vaqt va xarajat — ishlab chiqarish qismida) | Faqat kvadrat had qo‘shsak hammasi hal bo‘ladimi? → Pashsha g‘olib (F) |
| 1-qism matematika | `1_math_map.html` | ① Kesim va bir qadam ② Gradiyent va normal (bayroq va soya) ③ Gessian, xos qiymatlar va qadam chegarasi ④ Egar nuqtasi (kartoshka chipsi) ⑤ Yakobian va teskari tarqalish ⑥ To‘siq bo‘ylab yurish (Lagranj ko‘paytuvchisi, soya narxi) | Gradiyent 0 bo‘lsa tubmi? → Pashsha g‘olib (F) |
| 2-qism tajriba laboratoriyasi | `2_experiment_lab.html` | ① Paket oʻlchami (uchta toʻp poygasi) ② Oʻrganish tezligi chegarasi ③ 4416 vaznli neyron tarmoq kesimi ④ Davr va haddan tashqari moslashish | Kichik paketmi, to‘liq paketmi → shartli (C) |
| 3-qism o‘q maydoni (kirish) | `3_arrow_field.html` | Haqiqiy x·y·z uch o‘qli fazoda ① xususiy hosila (termometr) ② gradiyent (kompas, sath yuzasi) ③ divergensiya (to‘r qutisi, bo‘yoq) ④ rotor (parrak) ⑤ Laplasian (oltita qo‘shni uy) | Tashqi ko‘rinishdan parrak aylanayotganini bilsa bo‘ladimi? → Pashsha g‘olib (F) |

Yetti sahifaning hammasi oq fonli yagona HTML fayl (tashqi so‘rov — bitta shrift). 3D Canvas 2D bilan chizilgan, sudrab yoki ko‘rinish tugmalari va o‘q tugmalari bilan aylantiriladi. Sahifa oxirida bilim indeksi (`#kg`) va ontologiya-bibliografiya to‘plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili bilan kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tarjima fayli `nom.til_kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Asos materiallar va mualliflik huquqi

- matharium infografika 4 varaq (egri chipsning geometriyasi, vektor differensial operatorlari, nabla (Del) operatori — 3-qismning asosi, gradiyent·Yakobian·Gessian), matheorems video (grafik sirtining Yakobiani va normali), Machine Learning from Scratch 39 va 43-qismlar (Facebook rilslari) — foydalanuvchi taqdim etgan materiallar. Asl rasm, video va kod bu omborga joylanmagan, 3D va grafiklarning hammasi qayta chizilgan.
- 39 va 43-qism tavsifidagi sonlar videodagi kod ko‘chirilib ishga tushirilganda aynan takrorlangani tekshirilgan (2-qism xulosasidagi tekshiruv qutisi). Sahifadagi tajribalar xuddi shu g‘oya bo‘yicha qayta yozilgan kod bilan, shuning uchun sonlar biroz farq qiladi.
- Maqolalar: Dauphin va boshq. (2014), Li va boshq. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal va boshq. (2017), He va boshq. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Birinchi qadam qismi: Leybnits (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) va HET veb-sayti, hisob tarixi manbalari (Il Giardino di Archimede, Wikipedia).
- Foydalanuvchi taqdim etgan materiallarning (infografika va video) asl post manzili va sanasi hali olinmagan, shuning uchun "aniqlanmagan" deb yozilgan.
- Qahramon nomlari, sozlamalari va rasmlardan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

## Papka

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Qayta yaratish: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Asosiy sonlar (tushuntirish modeli, tasodif qiymati belgilangan)

| Tajriba | Qiymat |
|---|---|
| Bitta neyron idishi tubi (w, b), xato | (2.00, 1.01), 1.037 |
| Gessian xos qiymatlari · o‘rganish tezligi chegarasi 2/λmax | 1.99 · 5.99 · 0.334 |
| 1000 karta koʻrilgandan keyingi xato: toʻliq paket / paket 10 | 8.020 / 1.068 |
| 100 qadamdan keyin xato: to‘liq paket / paket 100 / paket 10 | 1.037 / 1.039 / 1.068 |
| Egar bellashuvida to‘xtagan joy xatosi: pashsha / AbaBot | 0.000 / 1.000 |
| Neyron tarmoq (4·64·64·1, 4416 ta vazn) 20 davrdan keyin tekshiruv xatosi: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Ortiqcha moslashish (mashq 40 ta): tekshiruv eng past davr · 1 500 davrdan keyin mashq / tekshiruv | 5 · 0.0002 / 0.243 |

## Muqova

Uchala sahifada ham muqova rasmi bor (`img/`, WebP 1600·960). Asl PNG fayllar `img/src/` da, ko‘rsatma `COVER_PROMPTS_optimization_3d_map.md` da.

## Tuzatishlar tarixi

- v2.8 (2026-11-22): 1–3 qismlarga "AI hukmi — bu javobga shunchaki ishonsa bo‘ladimi?" bo‘limi qo‘shildi (bellashuvdan keyin, xulosadan oldin, yuqori mundarijada "AI hukmi"). Tuzilgan AI javobida uchta noto‘g‘ri da’vo → avval o‘zingiz hukm qiling → yig‘iladigan qutida doktor hukmi va raqamli asos. 1-qism: o‘rganish tezligi 0.5 (chegara 2 ÷ 5.99 ≈ 0.334, koeffitsient taxminan −2.0), gradiyent 0 = tub?, manfiy xos qiymat. 2-qism: faqat mashq xatosiga qarab oxirgi modelni tanlash (erta to‘xtash), katta paket har doim yaxshimi?, "odatda 0.1". 3-qism: (y, x, 0) parrak, manba divergensiyasi 1? (aslida 3), silindrik burchak gradiyentni o‘zgartiradimi? (masofaga bo‘linadi).
- v2.7 (2026-11-22): 1–3 qismlarga laboratoriyaning ikkinchi kengaytirilishi qo‘llandi — formulalar ko‘p degan fikrga ko‘ra "avval so‘z, keyin bir marta raqam, formula yig‘iladigan bo‘limda". ① 1-qism ②–⑥ va 3-qism ①–⑥ dagi formula gaplari so‘z bilan qayta yozildi, asl formulalar «Formula bilan (bilmasangiz ham bo‘ladi)» yig‘iladigan qutida (1-qism ② urinma va tashqi ko‘paytma, ③ Gessian simmetriyasi va Nyuton, ④ giperbolik paraboloid, ⑤ Yakobian, ⑥ Lagranj sharti va soya narxi, bellashuv xaritasi; 3-qism ⑥ uch koordinata tizimidagi gradiyent va b.). ② Sariq "yordamchi formula so‘rasa, doktor javob beradi" qutilari 12 ta (1-qism ①–⑥, 3-qism ①, ③, ④, ⑤, ⑥) — yordamchi savoli → avval so‘z bilan → maktab matematikasi mavzusi → raqam bilan bir marta sinab ko‘rish (raqamlangan bosqichlar) → formula bo‘laklari jadvali (yig‘iladigan) → yordamchining xulosasi. Barcha raqamlar qayta hisoblab tekshirildi (masalan, qadam 0.25·0.75·1.1 koeffitsientlari 0.5·−0.5·−1.2, aylanadagi x + y maksimumi 1.414·λ 0.707, manba qutisi 0.024 ÷ 0.008 = 3). ③ 30 soniyalik takrorlash (1-qism gradiyent va qisman hosila, 3-qism ∇ va ∂), 2-qismning 3 qatorli qutisiga "formulani bilmasangiz ham bo‘ladi" qo‘shildi. ④ Tajriba belgilari o‘zbekchada ("∂f/∂u" → "u yo‘nalishidagi qiyalik", "λ₁" → "egrilik 1 (λ₁)", "6 × (o‘rta − markaz) ÷ h² ≈ ∇²f" → "qo‘shnilar o‘rtachasi bilan o‘lchangan qiymat"), ∇ jadvali va 3-qism teglari avval nom bilan. ⑤ Qator oralig‘i 1.8. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v2.6 (2026-11-22): shaxs tekshiruvi bo‘yicha 1–5 vazifalar kiritildi — ② jadvallar avval "so‘z bilan", formulalar keyin; mini o‘yin qoidasi, epilog Σ va Eyler–Lagranj oldiga bir qator so‘z; 5.4 qavariqlik; 4.2 tekislik/xarajat chizig‘i izohi; "Nega bu usul" qutisi telefonda (760px dan kichik) yig‘ilgan holda ochiladi; ikkita ish qutisi (① 3.3 past mavsumda liniyani ishga tushirish, ② 4.2 yetkazib berish hajmi belgilangan taklif). ⓪ piksel uslubidagi muqova fs_cover_00 qo‘llandi (nutq pufagi "har safar qaysi tomonga tuzatasiz?" HTML matni).
- v2.5 (2026-11-22): birinchi qadamlar ⓪(v1.2)·①(v1.6)·②(v1.4) ga laboratoriya kengaytmasi (ai-lab-extend) qoʻllandi — sarlavha ostidagi «Birinchi marta kelganlar uchun — bu sahifa 3 qatorda» (nima·nega·ish, qisqartma va belgilar izohi), formula bor 20 bosqichning har birida «Nega bu usul?» va «Matematikadan qiynalayotgan yordamchi oʻrniga soʻraydi» (maktab matematikasi boʻlimi, formula boʻlaklari jadvali, tekshirilgan raqamli misol), 20 ta bosqich muloqoti (AbaBot shoshqaloq xulosasini tekshiruvchi doktor savoli bilan). Matnlar `build/extend_data.py` → `build/extend.json` ga yigʻilib `build.js` tomonidan qoʻyiladi. Butun seriyada boʻlim birliklari va pogʻona iboralari bosqich, oʻrin, band bilan almashtirildi (bilimlar indeksi moduli kgx.js matnlari ham), "pastdan teshib chiqib" → "pastdan chiqib yuqoriga oʻtib". ② Quyidagi havola nomi «Balki… hosila yoqadimi?» deb oʻzgartirildi.
- v2.4 (2026-11-19): Birinchi qadam ⓪ (v1.1) · ① persona bahosi aks ettirildi — ⓪ parametrlar miqyosi «yuz milliardlab» deb toʻgʻrilandi, 0.2 hisob qatori soʻzga aylantirildi («w ni koʻtaramiz/tushiramiz»), ∂ formulasi «formula sifatida koʻrish» ga yigʻildi, oʻrganish tezligi, kross-entropiya, taqsimot siljishi va yolgʻon signal izohlari, 0.3 natijalar jadvaliga yolgʻon signal qatori va «tekshiruv bilan tanlangan ball optimistik» degan bir qator, qahramonlar belgisi, joylashuvga bogʻliq boʻlmagan rasm sarlavhasi. ① (v1.5) boshiga ⓪ ning bir qatorli xulosasi. LECTURE_GUIDE kirish 3 darsga (⓪ dars jadvali, test javoblari jadvali) aylantirildi, ⓪ muqova koʻrsatmasi fs_cover_00 qoʻshildi.
- v2.3 (2026-11-18): Birinchi qadam ① ning 0-bob kirishi (0.1–0.4) ajratilib, kirish qismi **⓪ Sun'iy intellekt modellarida optimallashtirish** (`first_step_0.html`, `build/p6.src.html`, bilimlar indeksi kg_6 · refs_6 · meta_6) sifatida yaratildi. ① (v1.4) sarlavhasi «Balki… hosilani yoqtirasizmi?» ga oʻzgartirildi va prologdan boshlanadi, ② sarlavhasi «Fabrikadan sun'iy intellektgacha» qilib tartiblandi. Seriya nomi «Optimallashtirish birinchi qadam». Mundarijaga ⓪ kartasi qoʻshildi (oʻquv xato xaritasi va oʻrganish yoʻlini oldindan koʻrish, sayohat).
- v2.1 (2026-11-18): Birinchi qadam ② 5.1 ga mini o'yin «Bitta qadam bilan to'pni idish tubiga tushiring» qo'shildi — θ ← θ − η∇L bir qatorda 4 bosqichli tuzilma: 1 Dumaloq idish (L = w₁² + w₂², 10 qadam, masofa (1 − 2η) marta — η = 0.5 bo'lsa bir zumda, η > 1 bo'lsa sakrab chiqadi), 2 Cho'zinchoq idish (0.5w₁² + 4w₂², 25 qadam, tik o'q η < 0.25 ni belgilaydi, yassi o'q qadam sonini belgilaydi, eng yaxshi 14 qadam), 3 Tuman (xuddi shu idish, idish va teshik yashirin, oyoq ostida −∇L o'qi va faqat yo'qotish, qadam davomida η ni o'zgartirish mumkin), 4 Momentum to'p (0.5w₁² + 12.5w₂², 20 qadam, β = 0 bo'lsa imkonsiz, η = 0.06·β = 0.7 bo'lsa 11 qadam). 3 bosqichli yulduz (12 tagacha, brauzerda saqlanadi), har bir hukmda Haru, Moa va doktor sharhi, har qadamda formula yozuvi. Test 1 savol (tik o'q qadam chegarasini belgilaydi), code/check_game51.js tekshiruvi, LECTURE_GUIDE javoblar jadvali yangilandi.
- v2.0 (2026-11-18): 3-qism (v1.2) ⑥ «O'z-o'zidan egiluvchi koordinatalar — silindr va sferada ∇» qo'shildi, seriyaning eng qiyin «Jahannam darvozasi» darajasi (Haru E21 sharshara ko'z yoshlari, img/diff_haru_5.webp). 3D tajriba — dekart, silindrik va sferik almashtirilganda ham ∇V o'qi o'zgarmaydi (farq 0°), faqat birlik vektorlar va komponentlar o'zgaradi, miqyosni unutgan o'q (sariq nuqtali chiziq) burchagi buziladi. Yoy uzunligi r·Δθ tajribasi, miqyos (1, r, 1)·(1, r, r sin θ), belgilar haqida ogohlantirish (θ: silindrda azimut, sferada qutb burchagi, kitoblarda θ·φ almashinadi), r = 0 · sin θ = 0 taxmini, xususiyat masshtablash va tabiiy gradiyent bilan bog'lanish, 2 savol test, manba [6] @matheorems (faqat tuzilishi, yangidan chizilgan). Mundarija: 3-qism kartasida «Jahannam darvozasi» nishoni, qiyinlik tavsifida bir qator. code/check_numbers3.js ga ⑥ tekshiruvi qo'shildi.
- v1.9 (2026-11-16): 1-qism (v1.5) ⑥ «Devor bo'ylab yurish — Lagranj ko'paytuvchisi» qo'shildi — 3D sirt ustida aylana shakldagi cheklov egri chizig'i (qizil) va optimal nuqta, tepadan ko'ringan sath chiziqlarida ∇f va ∇g orasidagi burchak tajribasi (egri yer / misol f = x + y), ikki nomzod (maksimum va minimum) va ∇g ≠ 0 taxmini, n + 1 tenglama, λ = soya narxi (devorni kengaytirsangiz df*/dc = λ) tajribasi, belgilar haqida ogohlantirish (③ dagi xos qiymat λ dan farqi), 2 savol test, manba [19] matharium «Lagrange Multipliers» (faqat tuzilishi, yangidan chizilgan). Birinchi qadam ② 4.2 va 5.4 dan 1-qism ⑥ ga ko'prik. code/check_numbers.js ga ⑥ tekshiruvi qo'shildi.
- v1.8.2 (2026-11-16): Birinchi qadam ①·② kartalaridagi oldindan ko'rish 1–3 qismlar bilan bir xil 3D xaritaga almashtirildi — ① tepalik sirtining urinmasi va nol qiyalikli cho'qqi, ② Q = 2√(LK) ishlab chiqarish sirti ustida 4 mashina kesimi va L = 16 kishi.
- v1.8.1 (2026-11-16): Qiyinlik nishonlari qayta taqsimlandi — idish 1-qism ko'tarilish, 2-qism tog' ko'tarilishi, 3-qism qoyaga chiqish (qism raqami katta bo'lsa qiyinroq). 3-qism kartasidagi «boshlang'ich» yozuvi olib tashlandi.
- v1.8 (2026-11-16): Birinchi qadam nomi «Optimallashtirish birinchi qadam — hosiladan boshlash» deb o'zgartirildi. Birinchi qadam ① v1.3 — 0-bob kirish qo'shildi: 0.1 neyron tarmoqning katta manzarasi va bitta neyron (0.2·0.5·0.43 → 0.608, infografikadan faqat ketma-ketlik olindi, yangidan chizilgan), 0.2 batareya xujayrasidagi nosoz neyronning takroriy o'rganish boshqaruv paneli (3D xato xaritasi ustidagi yo'l, o'quv va tekshiruv xatosi, har qadamda gradiyent va tuzatilgan miqdor), 0.3 ko'p tomonli natijalar jadvali (tekshiruv minimumi 16 qadam va 300 qadam — o'quv xatosi past, lekin 1 ta nosozni o'tkazib yuborgan), 0.4 Pivoting = orqaga qaytib qayta sozlash (3-fabrika: o'sha holda, boshidan, davom ettirib tuzatish), test 3 savol, manba [10]·[11]. Gradiyent takrori «isitish mashqi» deb nomlandi. Mundarija: birinchi qadam ikki kartasida oldindan ko'rish rasmi, besh kartaning hammasida Haru yuz ifodasi qiyinlik nishoni (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Gradiyent, Yakobian va Gessian aks ettirildi — 1-qism (v1.4) xulosasiga uchta taqqoslash jadvali va «uchalasini bog'lovchi chiziq» (transpozitsiya · Gessian = gradiyentning Yakobiani · musbat aniqlik aniqlash · belgilar), ③ Gessian simmetriyasi (Klero · Shvarts) · Gessian va Sylvester · Nyuton usuli «Nyuton qadami» tugmasi (egarda ham to'xtaydi) · 1 savol test, ⑤ JVP·VJP, ② ∇ qutisiga ∇² belgisi haqida ogohlantirish, manbalar [14]~[18]. 3-qism (v1.1) Laplasian joyi belgisi haqida ogohlantirish, birinchi qadam ② (v1.2) 5.3 → Gessian ko'prigi. Bilimlar indeksiga 6 ta da'vo qo'shildi, buzilgan manba muallifi (Wikipedia) tuzatildi.
- v1.6.3 (2026-11-16): ahnboat.xyz kartasi mundarija (index.html) sifatida ochiladigan qilindi. Birinchi qadam ① v1.2 — 3.1 dan keyin «Ko'p sotdik, lekin qo'lga tushgan pul nega kamaydi?» sahnasi (Siya · Moa · Haru → AbaBot «Eng ko'p foyda beradigan sonni tanlaymiz!»), 3.1 ga «Daromad xarajatdan tezroq o'ssa foyda kamayadi» tushuntirishi, bellashuv «Zarar ko'rgan kunlarda ham eshikni ochamizmi?» (ishlab chiqarishni to'xtatish nuqtasi) qilib o'zgartirildi, AbaBot ning anglashi bilan bog'landi.
- v1.6.2 (2026-11-16): Optimallashtirish birinchi qadam ①·② persona auditi aks ettirildi (ikki sahifa v1.1) — epilogdagi «Eyler tenglamasi» variatsion hisobning Eyler–Lagranj tenglamasi va optimal boshqaruvning maksimal printsipi deb tuzatildi, «Eyler uch marta» farqi izohlandi, 5.1 o'rganish tezligi 0.95 va 0.5 hukm matni tuzatildi, 5.4 λ va devor radiusi c juftligi aniq qilindi, 4.4 gradiyent tushishi = inertsiyasiz sirpanish, 5.1 «gradiyent nolini bir zumda topadigan formula yo'q» deb sabab tuzatildi, 5.3 chiziqsizlik jumlasi silliqlandi, ① 1684 «birinchi nashr» deb birxillashtirildi, 1.2 vatar oralig'i h = 1 aniqlandi, sürgichlar va bellashuv jadvali birliklari belgilandi (ming von · o'n ming von · von), non fabrikasi bellashuvidagi «ikkalasi ham zarar» hukmi sharhlandi.
- v1.3 (2026-11-14): Muqova uchta rasm aks ettirildi (mundarija, 1-qism va 2-qism).
- v1.2 (2026-11-14): Laboratoriya ko'nikmasi v1.14 qo'llandi — 8-2 rang tokenlari (oq fon · -soft to'ldirish · qahramon ranglari), tugma qoidalari, kanvas to'ri va muhr ranglari, bilimlar indeksi moduli v1.14 varianti, muqova ko'rsatmasi v1.14 mavsum iborasiga.
- v1.1 (2026-11-14): persona auditi aks ettirildi — oq fon, test javoblarini tarqatish, 3D ko'rinish tugmalari va o'q tugmalari, nuqta sürgichi yakobian, egar bellashuvining chetga chiqishi manfiy xos vektor yo'nalishiga umumlashtirildi, generativ AI qutisi manbalari kuchaytirildi, 2-qism raqamli xulosasiga qadamlar soni yozuvi, yangi boshlovchilar tartibi va bir qatorli intuitsiya, kesim o'lchami moslash usuli izohi, mobil karta to'ri, amaliy qutilar (momentum · Adam · o'rganish tezligi jadvali), o'qituvchi uchun qo'llanma, zaxira muqova nishoni yashirildi.

## 3-qism asosiy raqamlari (tushuntirish modeli)

| Tajriba | Qiymat |
|---|---|
| Manba (x, y, z): quti hisobi (chiqqan − kirgan) ÷ hajm · formula ∇·F | 3.00 · 3 |
| Tezlashuvchi oqim (x, 0, 0): o'qlar parallel bo'lsa ham tarqalish | 1.00 |
| Girdob (−y, x, 0): z o'qi shamol g'ildiragi tezligi · aylanish | 1.00 · (0, 0, 2) |
| Bo'yoq qutisi hajmi, manbadan 0.5 soniya keyin | 4.48 marta = e^(3 × 0.5) |
| Laplasian: idish · gumbaz · egar x² + y² − 2z² | 6 · −6 · 0 |
| Bellashuvda to'g'ri topilgan: drozofila (aylanish hisobi) · AbaBot (tashqi ko'rinish) | 4/4 · 2/4 |

## Birinchi qadam asosiy raqamlari (tushuntirish uchun misol qiymatlar)

| Tajriba | Qiymat |
|---|---|
| ① Non fabrikasi (narx 20 ming von): eng yaxshi ishlab chiqarish · foyda | 10 partiya · 40 ming von (15 partiya bo'lsa −60 ming von) |
| ① Ishlab chiqarishni to'xtatish nuqtasi (AVC minimum) · Zarar-foyda tenglik nuqtasi (ATC minimum) | 8.75 · 15.85 (ming von) |
| ① Uch kunlik bellashuv foydasi yig'indisi: drozofila (MR = MC + to'xtatish) · AbaBot (MR = MC, doim ochiq) | −36.8 · −49.3 (3-kuni −60.0 va −72.6) |
| ② Fabrika (4 mashina): odamlar soni · ishlab chiqarish · foyda | 16 kishi · 16 tonna · 400 ming von |
| ② 16 tonnaning eng kam xarajati · λ = chegaraviy xarajat | 113.14 · 7.07 (qo'shimcha 1 tonna xarajatiga mos) |
| ② Bellashuvda tekshiruv xatosi: birinchi tartib hadi · AbaBot (x₂²) · drozofila (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Reja hujjati: `plan/最適化の第一歩_構成案_v3.md`, muqova ko‘rsatmasi: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="en"></a>

# Bowls on Coordinate Axes — Model Optimization on a 3D Map

A lab commentary on model optimization on a 3D map with weights on the coordinate axes and error as height. It also includes the introductory three-part series **"First steps in optimization"** (⓪ Optimization in AI models → ① Do you like derivatives? → ② From the factory to AI) for people new to derivatives. It follows the ai-lab-explainer skill v1.14 ("Daytime lab", white background). The Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot, with interns Sia and Moa, guide the way.

- Site: https://adminmrobo.github.io/optimization_3d_map/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | At the top, the band "New to derivatives? → First steps in optimization" and the difficulty faces (Haru's expressions in four levels: stroll, uphill, mountain climb, rock climb), then Parts 1–3 of the bowl. All six cards have preview pictures and difficulty badges. | — |
| First steps ⓪ (intro) | `first_step_0.html` | Optimization in AI models — 0.1 computing one neuron, 0.2 the repeat-learning dashboard, 0.3 the training/validation report card, 0.4 re-planning (pivoting) at Factory B → connects to ① with "Who tells us which way to fix it?" | — |
| First steps ① (intro) | `first_step_1.html` | Do you like derivatives? — prologue → warm-up (slope review) → Chapter 1 why use them (instantaneous change, marginal, zero slope, partial/total derivatives) → Chapter 2 history (timeline, limits, the marginal revolution) → Chapter 3 bakery (revenue, cost, profit, MR = MC, shutdown point) | Is baking more always more profit? → Fruit Fly wins (F) |
| First steps ② (intro) | `first_step_2.html` | Chapter 4 factory (one more worker, Lagrangians and λ = marginal cost, Euler's theorem, differential equations) → Chapter 5 AI (gradient descent and the mini game "put the ball in the bowl", the chain rule and backpropagation, feature engineering nonlinearity vs interaction, regularization) → epilogue (time and cost are in the manufacturing part) | Will just adding squared terms do? → Fruit Fly wins (F) |
| Part 1 · Math | `1_math_map.html` | ① Cross-section and one step ② Gradient and normal (flagpole and shadow) ③ Hessian, eigenvalues and step-size limits ④ Saddle point (potato chip) ⑤ Jacobian and backpropagation ⑥ Walking along a fence (Lagrange multipliers, shadow prices) | Is zero slope always the bottom? → Fruit Fly wins (F) |
| Part 2 · Lab | `2_experiment_lab.html` | ① Batch size (the three-ball race) ② Limits of the learning rate ③ Cross-section of a neural network with 4,416 weights ④ Epochs and overfitting | Small batches or full batch? → Conditional (C) |
| Part 3 · Arrow field (intro) | `3_arrow_field.html` | In a real x·y·z three-axis space: ① partial derivatives (thermometer) ② gradient (compass and level surfaces) ③ divergence (net box, ink) ④ curl (pinwheel) ⑤ Laplacian (six neighbours) | Can you tell from appearance whether the pinwheel spins? → Fruit Fly wins (F) |

All seven pages are single HTML files on a white background (one external request for the font). The 3D is drawn directly with Canvas 2D; drag it or use the view buttons and arrow keys to rotate. At the end of the page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it moves you to that language version. Opening a translated address just opens it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and copyright

- Four matharium infographics (geometry of a curved potato chip, vector calculus operators, the nabla (Del) operator — the basis for Part 3; gradient, Jacobian, Hessian), a matheorems video (Jacobian and normal of a graph surface), and Machine Learning from Scratch episodes 39 and 43 (Facebook Reels) — these are materials provided by the user. The original drawings, videos and code are not included in this repository; the 3D and graphs were all newly drawn.
- The numbers in the descriptions of episodes 39 and 43 were checked by copying and running the code from the videos and confirming they reproduce exactly (the verification box in the Part 2 section). The experiments on the page are code newly written with the same ideas, so the numbers differ slightly.
- Papers: Dauphin et al. (2014), Li et al. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal et al. (2017), He et al. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). First-steps section: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894)·HET website, calculus history sources (Il Giardino di Archimede, Wikipedia).
- For the user-provided materials (infographics and videos), the original post URLs and dates have not yet been received, so they are recorded as "unconfirmed."
- Character names, settings and drawings may not be used without permission from the copyright holder, Ahn Sangsun.

## Folder

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

To rebuild: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Key figures (explanatory model, fixed seed)

| Experiment | Value |
|---|---|
| Bottom of a single-neuron bowl (w, b), error | (2.00, 1.01), 1.037 |
| Hessian eigenvalue · learning-rate limit 2/λmax | 1.99 · 5.99 · 0.334 |
| Error after seeing 1,000 cards: full batch / batch of 10 | 8.020 / 1.068 |
| Error after 100 steps: full batch / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Error where the saddle showdown stopped: Fruit Fly / AbaBot | 0.000 / 1.000 |
| Validation error after 20 epochs for the neural network (4·64·64·1, 4,416 weights): η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Overfitting (40 training samples): epoch of lowest validation · training / validation after 1,500 epochs | 5 · 0.0002 / 0.243 |

## Covers

All three pages have cover pictures (`img/`, WebP 1600·960). The original PNGs are in `img/src/`, and the prompts are in `COVER_PROMPTS_optimization_3d_map.md`.

## Changes

- v2.8 (2026-11-22): Added an "AI judgment corner — can you take this answer at face value?" to Parts 1–3 of the bowl (after the showdown, before the summary; "AI judgment" added to the top contents). One AI answer staged for explanation with three false claims → judge it yourself first → the Doctor's verdict and the numbers behind it in a collapsible box. Part 1: learning rate 0.5 (limit 2 ÷ 5.99 ≈ 0.334, factor about −2.0) · zero slope = bottom? · negative eigenvalue. Part 2: choosing the final model from training error alone (early stopping) · is a large batch always best? · "usually 0.1". Part 3: (y, x, 0) pinwheel · sphere divergence 1? (actually 3) · is the angle-only slope in cylindrical coordinates unchanged? (divide by distance).
- v2.7 (2026-11-22): Second round of lab expansion applied to bowl parts 1–3 — following feedback that there are too many formulas, "plain words first, numbers once, formulas collapsed." ① Rewrote the formula sentences in parts 1 ②–⑥ and 3 ①–⑥ in plain words, with the original formulas in a collapsible box "In formulas (you don't need to know this)" (Part 1 ②: tangent and cross product; ③: Hessian symmetry and Newton; ④: hyperbolic paraboloid; ⑤: Jacobian; ⑥: Lagrange conditions and shadow price; Showdown landscape / Part 3 ⑥: gradients in three coordinate systems, etc.). ② Added 12 orange "Ask the assistant, who struggles with math formulas" boxes (Part 1 ①–⑥, Part 3 ①·③·④·⑤·⑥): assistant's question → plain words first → school math unit → try it once with numbers (numbered steps) → table of formula pieces (collapsed) → assistant's summary. All numbers recalculated for verification (e.g., step size 0.25·0.75·1.1 multipliers 0.5·−0.5·−1.2, max of x + y on the circle 1.414, λ 0.707, sample box 0.024 ÷ 0.008 = 3). ③ 30-second review (Part 1 slope and partial derivatives, Part 3 ∇ and ∂), and added "you don't need to know formulas" to the Part 2 three-line box. ④ Translated experiment display names into plain words ("∂f/∂u" → "slope in the u direction", "λ₁" → "bend 1 (λ₁)", "6 × (average − center) ÷ h² ≈ ∇²f" → "value measured from neighbor averages"), with the ∇ table and Part 3 tags leading with names. ⑤ Line spacing 1.8. Number of quiz questions and knowledge-index nodes unchanged.
- v2.6 (2026-11-22): Reflected follow-up tasks 1–5 from the persona re-review — ② summary table now puts "in words" first and formulas after, a one-line plain explanation before the mini-game rules and the epilogue's Σ and Euler–Lagrange, a worked explanation of 5.4 convexity and 4.2 isoquant/isocost, the "why this method?" box starts collapsed on phones (760px and below), and two business boxes (① 3.3 running the line in the off-season, ② 4.2 a quote where the delivery quantity is fixed). ⓪ Pixel-style cover fs_cover_00 applied (the speech bubble "which way do you fix it each time?" is HTML text).
- v2.5 (2026-11-22): First Steps ⓪ (v1.2), ① (v1.6), and ② (v1.4) get the lab extension (ai-lab-extend). After the header, a "First time here? This page in 3 lines" block (what, why, use, plus abbreviation and symbol key). At 20 steps that involve formulas, a "Why this method?" block and a "Ask the assistant who struggles with math" block (school-math unit, formula-piece table, worked numbers checked). 20 step dialogues, including a Doctor question that checks AbaBot's hasty conclusion. Lab-extension copy is gathered in `build/extend_data.py` → `build/extend.json`, which `build.js` injects. Across the series, unit terms for sections are changed to stage, position, and item (including text in the knowledge-index module kgx.js), and "climbing up through the bottom" becomes "coming up from below and passing over the top." The ② bottom link is renamed to "Wait… do you like derivatives?"
- v2.4 (2026-11-19): First Steps ⓪ (v1.1) and ① get the persona review. ⓪: the parameter scale is corrected to "hundreds of billions or more"; the 0.2 calculation line is recast as words ("raise w / lower w") with the ∂ formula folded under "view the formula"; learning rate, cross-entropy, distribution shift, and false-alarm explanations added; the 0.3 scorecard gets a false-alarm row and a line saying a score chosen by validation is optimistic; a character band is added; and the figure caption no longer depends on layout. ①(v1.5): a one-line ⓪ summary at the top. LECTURE_GUIDE becomes the three-session intro guide (⓪ session table and quiz answer key), and the ⓪ cover-direction text fs_cover_00 is added.
- v2.3 (2026-11-18): The 0.1–0.4 introduction is split out of First Steps ① (the 0th chapter) into the new prelude **⓪ Optimization in AI Models** (`first_step_0.html`, `build/p6.src.html`, knowledge index kg_6, refs_6, meta_6). ① (v1.4) is retitled "Wait… do you like derivatives?" and starts at the prologue; ② is retitled "From the factory to AI." The series name becomes "First Steps in Optimization." The index gets a ⓪ card (training-error map and learning-path preview, a walk-through).
- v2.1 (2026-11-18): A mini game, "Get the ball to the bowl's bottom with one step size," is added to First Steps ② section 5.1, built on θ ← θ − η∇L in four panels: 1 round bowl (L = w₁² + w₂², 10 steps, distance shrinks by (1 − 2η) per step; η = 0.5 arrives in one, η > 1 bounces out); 2 elongated bowl (0.5w₁² + 4w₂², 25 steps, the steep axis sets η < 0.25 and the gentle axis sets the step count, best 14 steps); 3 fog (same bowl with the bowl and hole hidden, only a −∇L arrow at the feet and the loss, η can be changed mid-walk); 4 momentum ball (0.5w₁² + 12.5w₂², 20 steps, impossible with β = 0, 11 steps at η = 0.06 and β = 0.7). Three star levels (up to 12, saved in the browser), with a Haru, Moa, and Doctor commentary on each verdict and the formula logged at each step. Quiz of one question (the steep axis sets the step-size limit), verified by code/check_game51.js, and the LECTURE_GUIDE answer key is updated.
- v2.0 (2026-11-18): Volume 3 (v1.2) gets ⑥ "Self-bending coordinates — ∇ on cylinders and spheres," the series' hardest, "hell-gate" level, with Haru as E21 Waterfall Tears (img/diff_haru_5.webp). 3D experiment: switch between Cartesian, cylindrical, and spherical and the ∇V arrow stays the same (0° difference), only the unit vectors and components change; a dashed orange arrow that forgets the scale factor tilts at the wrong angle. Arc-length experiment r·Δθ, scale factors (1, r, 1) and (1, r, r sin θ), notation warning (θ is the azimuth on cylinders and the polar angle on spheres; books swap θ and φ), the r = 0 and sin θ = 0 assumptions, and links to feature scaling and natural gradient. Quiz of two questions, source [6] @matheorems (structure only, drawn new). Index: the Volume 3 card gets a hell-gate badge, and the difficulty text gets a hell-gate line. code/check_numbers3.js adds the ⑥ check.
- v1.9 (2026-11-16): Volume 1 (v1.5) gets ⑥ "Walking along the fence — Lagrange multipliers." On a 3D surface, a circular constraint curve (red) and the optimum; from a top-down contour map, a ∇f·∇g angle experiment (uneven ground / example f = x + y); two candidates (max and min) and the ∇g ≠ 0 assumption; the n + 1 equations; the experiment λ = shadow price (widening the fence gives df*/dc = λ); a notation warning (distinct from the eigenvalue λ in ③); quiz of two questions; source [19] matharium "Lagrange Multipliers" (structure only, drawn new). First Steps ② 4.2 and 5.4 link to Volume 1 ⑥. code/check_numbers.js adds the ⑥ check.
- v1.8.2 (2026-11-16): The First Steps ① and ② card previews are replaced with the same 3D maps as volumes 1–3. ①: the tangent on a hill surface and the top where the slope is 0. ②: the cross-section of four machines on the production surface Q = 2√(LK), with L = 16 people.
- v1.8.1 (2026-11-16): Difficulty badges are reassigned: bowl volume 1 uphill, volume 2 mountain climbing, volume 3 rock face (the higher the volume number, the harder). The "Intro" label on the volume 3 card is removed.
- v1.8 (2026-11-16): The First Steps title becomes "First Steps in Optimization — Starting from Derivatives." First Steps ① v1.3: a new 0th chapter. 0.1 the big picture of a neural network and a single neuron (0.2·0.5·0.43 → 0.608; the infographic gives only the order, redrawn new). 0.2 a repeated-learning dashboard for a faulty battery-cell neuron (path over a 3D error map, training and validation error, slope and correction per step). 0.3 multi-aspect scorecard (validation minimum at 16 steps vs 300 steps: training error is lower but one defect is missed). 0.4 pivoting = go back and re-plan (factory B: as-is, from scratch, or keep fixing). Three quiz questions, sources [10] and [11]. The gradient review is recast as "warm-up." Index: the two First Steps cards get preview pictures, and all five cards get Haru-expression difficulty badges (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01, E09, E20, E24).
- v1.7 (2026-11-16): Gradient, Jacobian, and Hessian are added. Volume 1 (v1.4) summary gets a comparison table of the three and a "line that ties them together" (transpose, the Hessian as the Jacobian of the gradient, definiteness tests, notation). ③ Hessian symmetry (Clairaut, Schwarz), Hesse and Sylvester, Newton's method with a "Newton step" button (it stops at saddles too), and one quiz question. ⑤ JVP and VJP. ② ∇ box gets a ∇² notation warning. Sources [14]–[18]. Volume 3 (v1.1): a Laplacian notation warning. First Steps ② (v1.2): section 5.3 links to the Hessian. The knowledge index adds six claims, and the broken source author name (Wikipedia) is fixed.
- v1.6.3 (2026-11-16): The ahnboat.xyz card opens the index (index.html). First Steps ① v1.2: after 3.1, a scene "Sales went up, so why is the profit shrinking?" (Sia, Moa, and Haru → AbaBot: "We just need to pick the number of batches with the most profit!"). Section 3.1 gets the line "If costs rise faster than revenue, profit falls." The showdown is changed to "Will we open even on a loss-making day?" (the shutdown point), tying it to AbaBot's realization.
- v1.6.2 (2026-11-16): First Steps ① and ② get the persona-audit fixes (both pages v1.1). The epilogue's "Euler equation" is corrected to the Euler–Lagrange equation of the calculus of variations and the maximum principle of optimal control, with a note on the three different "Eulers." 5.1 learning-rate 0.95 and 0.5 verdict wording is fixed; 5.4 makes the pairing of λ and fence radius c explicit; 4.4 gradient descent is explained as sliding without momentum; 5.1 the reason is fixed to "there is no formula that solves the zero-gradient condition in one step"; 5.3 nonlinearity sentence is tidied; ① unifies 1684 as "first published"; 1.2 states the secant interval h = 1; slider and showdown units are labeled (thousand won, ten thousand won, won); and the bread-factory showdown's "both lose money" verdict is explained.
- v1.3 (2026-11-14): Three cover pictures are applied (index, Volume 1, Volume 2).
- v1.2 (2026-11-14): Lab skill v1.14 applied. 8-2 color tokens (white background, -soft fills, character colors), button rules, canvas grid and stamp colors, the knowledge-index module at v1.14, and the cover directions rewritten with the v1.14 season phrase.
- v1.1 (2026-11-14): Persona audit applied. White background; quiz answer positions spread out; 3D viewpoint buttons and arrow keys; saddle-showdown sidestep generalized to the negative-eigenvector direction; Generative AI box sources strengthened; step count shown in the Volume 2 numeric summary; beginner order guide and one-line intuition; comment on the method for fitting cross-section size; mobile card grid; practical boxes (momentum, Adam, learning-rate schedules); instructor guide; cover badge hidden on the alternate cover.

## Volume 3 key figures (illustrative model)

| Experiment | Value |
|---|---|
| Source (x, y, z): box count (out − in) ÷ volume · formula ∇·F | 3.00 · 3 |
| Accelerating flow (x, 0, 0): divergence even though the arrows are parallel | 1.00 |
| Vortex (−y, x, 0): spin speed on the z-axis windmill · curl | 1.00 · (0, 0, 2) |
| Volume of a dye box, 0.5 s after the source | 4.48× = e^(3 × 0.5) |
| Laplacian: bowl · dome · saddle x² + y² − 2z² | 6 · −6 · 0 |
| Showdown correct: fruit fly (curl calculation) · AbaBot (surface appearance) | 4/4 · 2/4 |

## First Steps in Optimization key figures (illustrative example values)

| Experiment | Value |
|---|---|
| ① Bread factory (price 20,000 won): best output · profit | 10 batches · 40,000 won (at 15 batches, −60,000 won) |
| ① Shutdown point (AVC minimum) · break-even point (ATC minimum) | 8.75 · 15.85 (thousand won) |
| ① Showdown three-day profit total: fruit fly (MR = MC + shutdown) · AbaBot (MR = MC, always open) | −36.8 · −49.3 (day 3 −60.0 vs −72.6) |
| ② Factory (4 machines): number of people · output · profit | 16 people · 16 tons · 400,000 won |
| ② Minimum cost for 16 tons · λ = marginal cost | 113.14 · 7.07 (matches the extra cost of one more ton) |
| ② Showdown validation error: linear term · AbaBot (x₂²) · fruit fly (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Planning document: `plan/optimization_first_step_outline_v3.md`, cover prompts: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="zh"></a>

# 坐标轴上的碗——用 3D 地图看模型最优化

以坐标轴表示权重、以高度表示误差的 3D 地图，是观看模型优化的研究室解说。也包含为初学微分者准备的入门三篇**「优化入门」**（⓪ 人工智能模型中的优化 → ① 你喜欢微分吗？ → ② 从工厂到人工智能）。遵循研究室技能 ai-lab-explainer v1.14（"白天的研究室"，白色背景）。由博士、助手小哈鲁、果蝇研究员、算盘宝与实习生西娅、茉雅主持。

- 网站：https://adminmrobo.github.io/optimization_3d_map/index.zh.html
- 作者 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 顶部"微分刚入门？→ 优化入门"横幅与难度表情（小哈鲁表情四级：散步·上坡·登山·攀岩），其下是碗形第1–3篇。六张卡片均附预览图与难度徽章。 | — |
| 优化入门 ⓪（导入） | `first_step_0.html` | 人工智能模型中的优化 — 0.1 计算一个神经元，0.2 反复学习仪表盘，0.3 训练与验证成绩单，0.4 在工厂 B 重新调整（转向）→ 以"修正方向由谁告诉我们？"连接到 ① 篇 | — |
| 优化入门 ①（入门） | `first_step_1.html` | 你喜欢微分吗？ — 序幕 → 热身（斜率复习）→ 第1章 为什么用（瞬时变化、边际、斜率为 0、偏微分/全微分）→ 第2章 历史（年表、极限、边际革命）→ 第3章 面包工厂（收入、成本、利润，MR = MC，停业点） | 烤得越多利润越高吗？→ 果蝇胜 (F) |
| 优化入门 ②（入门） | `first_step_2.html` | 第4章 工厂（多雇一人，拉格朗日与 λ = 边际成本，欧拉定理，微分方程）→ 第5章 人工智能（梯度下降与小游戏"把球放进碗里"，链式法则与反向传播，特征工程的非线性 vs 交互，正则项）→ 尾声（时间与成本见制造业篇） | 只加平方项就够了吗？→ 果蝇胜 (F) |
| 第1篇 数学篇 | `1_math_map.html` | ① 切面与一步 ② 梯度与法线（旗杆与影子） ③ 海森矩阵、特征值与步长极限 ④ 鞍点（薯片） ⑤ 雅可比与反向传播 ⑥ 沿围栏行走（拉格朗日乘数，影子价格） | 梯度为 0 就是谷底吗？→ 果蝇胜 (F) |
| 第2篇 实验室篇 | `2_experiment_lab.html` | ① 批量大小（三球赛跑） ② 学习率的极限 ③ 有 4,416 个权重的神经网络剖面 ④ Epoch 与过拟合 | 小批量还是全批量？→ 有条件 (C) |
| 第3篇 箭头场篇（入门） | `3_arrow_field.html` | 在真正的 x·y·z 三维空间中：① 偏导数（温度计） ② 梯度（指南针·等值面） ③ 散度（网格盒·颜料） ④ 旋度（风车） ⑤ 拉普拉斯算子（六个邻居） | 只看外形能知道风车是否在转吗？→ 果蝇胜 (F) |

七个页面均为白底单一 HTML 文件（外部请求仅一个字体）。3D 用 Canvas 2D 直接绘制，可拖动或用视角按钮与方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献导出包（`#export`）。

## 语言

本系列提供韩语原文与六种外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权

- matharium 信息图四张（曲面薯片的几何、向量微分算子、纳布拉（Del）算子——第3篇的基础，梯度·雅可比·海森矩阵）、matheorems 视频（图形曲面的雅可比与法线）、Machine Learning from Scratch 第39集·第43集（Facebook 短视频）——均为用户提供的资料。原始图片、视频与代码未放入本仓库，3D 与图形均为新绘制。
- 第39集·第43集说明文字中的数字，经运行视频中的代码确认可复现（第2篇定理的验证框）。页面中的实验是用相同思路新写的代码，因此数字略有不同。
- 论文：Dauphin 等（2014）、Li 等（2018）、Rumelhart·Hinton·Williams（1986）、Goodfellow·Bengio·Courville（2016）、Goyal 等（2017）、He 等（2016）、Ioffe·Szegedy（2015）、Polyak（1964）、Kingma·Ba（2015）、Song·Ermon（2019）、Gonzalez·Woods（2018）、Knott（1911）。入门篇：Leibniz（1684）、Bussotti（2003）、Lemaréchal（2012）、Hoerl·Kennard（1970）、Flux（1894）·HET website、微积分历史资料（Il Giardino di Archimede、Wikipedia）。
- 用户提供资料（信息图·视频）的原帖地址与发布日期尚未收到，故标注为"未确认"。
- 角色名称、设定与插图未经版权持有人安尚善许可，不得使用。

## 文件夹

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

重新生成：`python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主要数值（说明用模型，固定随机种子）

| 实验 | 数值 |
|---|---|
| 一个神经元碗底 (w, b)、误差 | (2.00, 1.01), 1.037 |
| 海森矩阵特征值 · 学习率极限 2/λmax | 1.99 · 5.99 · 0.334 |
| 看完 1,000 张卡后的误差：全批量 / 批量 10 | 8.020 / 1.068 |
| 100 步后的误差：全批量 / 批量 100 / 批量 10 | 1.037 / 1.039 / 1.068 |
| 鞍点对决停下处的误差：果蝇 / 算盘宝 | 0.000 / 1.000 |
| 神经网络（4·64·64·1，4,416 个权重）20 epoch 验证误差：η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 过拟合（训练 40 个）：验证误差最低轮数 · 1,500 轮后的训练 / 验证 | 5 · 0.0002 / 0.243 |

## 封面

三个页面均附有封面图（`img/`，WebP 1600·960）。原始 PNG 位于 `img/src/`，提示词见 `COVER_PROMPTS_optimization_3d_map.md`。

## 修改记录

- v2.8 (2026-11-22)：在碗 1–3 篇中加入"AI 判断角落——能直接相信这个答案吗？"（对决后、总结前，顶部目录加入"AI 判断"）。一个为说明设计的 AI 回答含三处错误论断 → 先自行判断 → 折叠框中给出博士的判定与依据数字。第1篇：学习率 0.5（极限 2 ÷ 5.99 ≈ 0.334，倍率约 −2.0）·斜率 0 = 谷底？·负特征值。第2篇：只看训练误差选最终模型（早停）·大批量必定更好？·"通常是 0.1"。第3篇：(y, x, 0) 风车·沙盒散度 1？（实际为 3）·圆柱角度斜率不变？（需除以距离）。
- v2.7 (2026-11-22)：在碗 1–3 篇中应用研究室扩展第 2 次——因公式较多，采用"先用语言、再用数字一次、公式折叠"。① 第1篇 ②~⑥ 与第3篇 ①~⑥ 的公式句子改用语言重写，原公式放入「用公式看（不懂也没关系）」折叠框（第1篇②切线·外积、③海森矩阵对称·牛顿、④双曲抛物面、⑤雅可比、⑥拉格朗日条件·影子价格、对决地形；第3篇⑥三种坐标系梯度等）。② 12 个橙色「不擅长数学的助手替你提问」框（第1篇 ①~⑥、第3篇 ①·③·④·⑤·⑥）——助手提问 → 先用语言 → 学校数学单元 → 用数字试算一次（编号步骤）→ 公式碎片表（折叠）→ 助手总结。数字全部重新计算确认（如步长 0.25·0.75·1.1 的倍率 0.5·−0.5·−1.2，圆上 x + y 最大 1.414·λ 0.707，沙盒 0.024 ÷ 0.008 = 3）。③ 30 秒复习（第1篇斜率·偏导，第3篇 ∇·∂），第2篇 3 行框加上"不懂公式也没关系"。④ 实验标签改为韩文说明（"∂f/∂u" → "u 方向斜率"，"λ₁" → "弯曲 1 (λ₁)"，"6 × (平均 − 中心) ÷ h² ≈ ∇²f" → "邻居平均算出的值"），∇ 表与第3篇标签改为先写名称。⑤ 行距 1.8。测验题数与知识索引节点数不变。
- v2.6 (2026-11-22)：反映人物复核的补充任务 1–5——② 总结表改为"先用语言"、公式移到后面；小游戏规则、尾声 Σ、欧拉–拉格朗日前加一句语言说明；5.4 凸性·4.2 等量线/等成本线的解释；「为什么用这个方法」框在手机（760px 以下）上默认折叠；两处业务框（① 3.3 淡季开工线，② 4.2 产量已定的报价）。⓪ 像素风封面 fs_cover_00 已应用（对话气泡"每次往哪边修改？"为 HTML 文字）。
- v2.5 (2026-11-22)：第一步 ⓪(v1.2)·①(v1.6)·②(v1.4) 套用实验室扩展（ai-lab-extend）——标题后加「第一次来的朋友——用三行看这一页」（是什么·为什么·用在哪里 + 缩写与符号解释），含公式的 20 个步骤加「为什么用这种方法」和「替不擅长数学的助手问一问」（中学数学单元、式子分解表、验算过的数字示例），20 处步骤对话（包括博士追问算盘宝草率的结论）。文案汇集于 `build/extend_data.py` → `build/extend.json`，由 `build.js` 嵌入。全系列将区块单位词与阶梯表达改为阶段·位置·项目（包括知识索引模块 kgx.js 文案），「从下往上穿过」→「从下方爬升并越过」。② 底部链接名改为「或许……你喜欢微分吗？」。
- v2.4 (2026-11-19)：第一步 ⓪(v1.1)·① 吸收角色评审——⓪ 参数规模改为「数千亿个以上」，0.2 计算行改为口语（「把 w 调高/调低」），∂ 式折叠为「以公式查看」，学习率·交叉熵·分布偏移·误报的解释，0.3 成绩单加入误报行和「用验证挑出的分数是乐观的」一句，人物标签，与排版无关的图标题。①(v1.5) 开头加 ⓪ 一句话摘要。LECTURE_GUIDE 改为入门 3 课时（⓪ 课时表·测验答案表），新增 ⓪ 封面说明 fs_cover_00。
- v2.3 (2026-11-18)：第一步 ① 的 0 章导论（0.1~0.4）拆出，新增导论篇 **⓪ 人工智能模型中的优化**（`first_step_0.html`、`build/p6.src.html`、知识索引 kg_6·refs_6·meta_6）。①(v1.4) 标题改为「或许……你喜欢微分吗？」，从序言开始，②标题整理为「从工厂到人工智能」。系列名称为「优化第一步」。目录新增 ⓪ 卡片（训练误差地图与学习路径预览，散步）。
- v2.1 (2026-11-18)：第一步 ② 5.1 新增小游戏「用一个步长把球放进碗底」——θ ← θ − η∇L 一行公式的四个版本：1 圆碗（L = w₁² + w₂²，10 步，距离乘以 (1 − 2η)——η = 0.5 一步到位，η > 1 会弹出），2 扁碗（0.5w₁² + 4w₂²，25 步，陡峭方向决定 η < 0.25，平缓方向决定步数，最少 14 步），3 雾（同一碗，隐藏碗与洞，脚下显示 −∇L 箭头与损失，途中可改 η），4 动量球（0.5w₁² + 12.5w₂²，20 步，β = 0 不可行，η = 0.06·β = 0.7 时 11 步）。三星评级（最多 12 颗，保存在浏览器），每次判定都有夏天·莫雅·博士解说，每步记录算式。测验 1 题（陡峭方向决定步长上限），code/check_game51.js 验算，LECTURE_GUIDE 更新答案表。
- v2.0 (2026-11-18)：第 3 篇(v1.2) 新增 ⑥「自弯曲的坐标——柱坐标与球坐标中的 ∇」，系列最高难度「地狱关」，夏天 E21 瀑布泪（img/diff_haru_5.webp）。3D 实验——切换直角、柱、球坐标，∇V 箭头不变（夹角 0°），只有单位向量与分量改变，漏掉倍率的箭头（橙色虚线）会因角度偏离。弧长 r·Δθ 实验，倍率 (1, r, 1)·(1, r, r sin θ)，记号注意（θ：柱坐标为方位角，球坐标为极角，各书 θ·φ 不同），r = 0·sin θ = 0 假设，连接特征缩放·自然梯度，测验 2 题，来源 [6] @matheorems（仅参考结构，重新绘制）。目录：第 3 篇卡片加地狱徽章，难度说明加一句地狱。code/check_numbers3.js 新增 ⑥ 验算。
- v1.9 (2026-11-16)：第 1 篇(v1.5) 新增 ⑥「沿着围栏走——拉格朗日乘子」——3D 曲面上的圆形约束曲线（红色）与最优点，俯视等高线中 ∇f·∇g 夹角实验（弯曲的土地 / 示例 f = x + y），两个候选点（最大·最小）与 ∇g ≠ 0 假设，n + 1 个方程，λ = 影子价格（放宽围栏时 df*/dc = λ），记号注意（区别于 ③ 的特征值 λ），测验 2 题，来源 [19] matharium「Lagrange Multipliers」（仅参考结构，重新绘制）。第一步 ② 4.2·5.4 与第 1 篇 ⑥ 衔接。code/check_numbers.js 新增 ⑥ 验算。
- v1.8.2 (2026-11-16)：第一步 ①·② 卡片预览更换为与第 1~3 篇相同的 3D 地图——① 山丘曲面的切线与斜率为 0 的山顶，② 生产量曲面 Q = 2√(LK) 上 4 台机器的截面与 L = 16 人。
- v1.8.1 (2026-11-16)：难度徽章重新分配——碗第 1 篇上坡、第 2 篇登山、第 3 篇攀岩（篇号越大越难）。删除第 3 篇卡片上的「入门」标注。
- v1.8 (2026-11-16)：第一步名称改为「优化第一步——从微分开始」。第一步 ① v1.3——新增 0 章导论：0.1 神经网络大图与单个神经元（0.2·0.5·0.43 → 0.608，信息图仅参考顺序，重新绘制），0.2 电池电芯不良神经元的反复学习仪表盘（3D 误差地图上的路径，训练与验证误差，每步的梯度与修改量），0.3 多方面成绩单（验证最低 16 步 vs 300 步——训练误差低但漏掉 1 个不良品），0.4 枢轴 = 回头重新调整（工厂 B：照旧·从头·接着修改），测验 3 题，来源 [10]·[11]。梯度复习改为「热身运动」。目录：第一步两张卡片加预览图，五张卡片都加夏天表情难度徽章（img/diff_haru_1~4.webp，fruitfly-lab-expressions E01·E09·E20·E24）。
- v1.7 (2026-11-16)：反映梯度·雅可比·海森矩阵——第 1 篇(v1.4) 总结加入三者对比表与「连接三者的线」（转置·海森 = 梯度的雅可比，正定判定，记号），③ 海森矩阵对称（克莱罗·施瓦茨）、海森与西尔维斯特·牛顿法及「牛顿一步」按钮（鞍点也会停下）、测验 1 题，⑤ JVP·VJP，② ∇ 框加 ∇² 记号注意，来源 [14]~[18]。第 3 篇(v1.1) 拉普拉斯算子位置记号注意，第一步 ②(v1.2) 5.3 → 海森桥接。知识索引新增 6 条主张，修正损坏来源的作者名（Wikipedia）。
- v1.6.3 (2026-11-16)：ahnboat.xyz 卡片改为通过目录（index.html）打开。第一步 ① v1.2——3.1 之后加「卖得很多，为什么剩下的钱反而变少？」场景（夏天·莫雅·Haru → 算盘宝「要选出赚得最多的那几批！」），3.1 加「成本增长快于收入则利润减少」的说明，把对决改为「亏损的日子还开门吗？」（停业点），与算盘宝的领悟衔接。
- v1.6.2 (2026-11-16)：优化第一步 ①·② 角色评审修正（两页 v1.1）——尾声中的「欧拉方程」更正为变分法的欧拉–拉格朗日方程·最优控制的最大值原理，并加入「欧拉三次」区分说明，5.1 学习率 0.95·0.5 判定文字修正，5.4 明确 λ 与围栏半径 c 的对应，4.4 梯度下降 = 无惯性的滑动，5.1 修正原因为「没有一次求出梯度为 0 的公式」，5.3 非线性句子润色，① 统一 1684 年为「首次出版」，1.2 明确割线间距 h = 1，滑块与对决表的单位标注（千元·万元·元），面包工厂对决「双方亏损」判定的解说。
- v1.3 (2026-11-14)：反映封面三张图（目录·第 1 篇·第 2 篇）。
- v1.2 (2026-11-14)：实验室技能 v1.14 套用——8-2 颜色令牌（白底·-soft 填充·角色色），按钮规则，画布网格与印章颜色，知识索引模块 v1.14 版，封面说明改为 v1.14 季节语句。
- v1.1 (2026-11-14)：反映角色评审——白底，测验答案位置分散，3D 视角按钮与方向键，鞍点滑块，鞍点对决的侧身闪避推广为负特征向量方向，生成式 AI 框补充来源，第 2 篇数字摘要标注步数，初学者阅读顺序说明与一句话直觉，单元尺寸适配方式注释，移动端卡片网格，实务框（动量·Adam·学习率计划），讲师用指南，替代封面徽章隐藏。

## 第 3 篇主要数值（说明用模型）

| 实验 | 数值 |
|---|---|
| 源 (x, y, z)：盒子计数（流出 − 流入）÷ 体积 · 公式 ∇·F | 3.00 · 3 |
| 加速流 (x, 0, 0)：箭头平行也会发散 | 1.00 |
| 漩涡 (−y, x, 0)：z 轴风车速度 · 旋度 | 1.00 · (0, 0, 2) |
| 从源头 0.5 秒后的颜料盒体积 | 4.48 倍 = e^(3 × 0.5) |
| 拉普拉斯算子：碗 · 圆顶 · 鞍面 x² + y² − 2z² | 6 · −6 · 0 |
| 对决猜对次数：果蝇（计算旋度）· 算盘宝（看外形） | 4/4 · 2/4 |

## 优化第一步主要数值（说明用示例值）

| 实验 | 数值 |
|---|---|
| ① 面包工厂（价格 2 万元）：最优产量 · 利润 | 10 批 · 4 万元（15 批则 −6 万元） |
| ① 停业点（AVC 最低）· 盈亏平衡点（ATC 最低） | 8.75 · 15.85（千元） |
| ① 对决三天利润合计：果蝇（MR = MC + 停业）· 算盘宝（MR = MC，总是开门） | −36.8 · −49.3（第 3 天 −60.0 vs −72.6） |
| ② 工厂（4 台机器）：人数 · 产量 · 利润 | 16 人 · 16 吨 · 40 万元 |
| ② 16 吨的最小成本 · λ = 边际成本 | 113.14 · 7.07（与多 1 吨的成本一致） |
| ② 对决验证误差：一次项 · 算盘宝（x₂²）· 果蝇（x₁·x₂） | 2.228 · 1.209 · 0.094 |

计划文档：`plan/最优化第一步_构成方案_v3.md`，封面说明：`plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ja"></a>

# 座標軸の上の器 ― 3Dマップで見るモデルの最適化

重みを座標軸に、誤差を高さにした3D地図の上でモデル最適化を見る研究室の解説です。微分が初めての方のための入門3編「最適化はじめの一歩」(⓪ 人工知能モデルでの最適化 → ① もしかして…微分がお好きですか? → ② 工場から人工知能まで)もあります。研究室スキル ai-lab-explainer v1.14(「昼の研究室」、白background)に従います。博士・助手のハル、ショウジョウバエ研究員、アバボットと、インターンのシア・モアが進行します。

- サイト: https://adminmrobo.github.io/optimization_3d_map/index.ja.html
- 執筆 安相善((株)M-Robo 代表)・[著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 一番上の「微分が初めてなら → 最適化はじめの一歩」の帯と難易度の顔表(ハルの表情4段階: 散歩・坂道・登山・岩壁)、その下に器の1〜3編。カード6枚すべてに予告の絵と難易度バッジ | — |
| 最適化はじめの一歩 ⓪(導入) | `first_step_0.html` | 人工知能モデルでの最適化 — 0.1 ニューロン一つの計算、0.2 反復学習ダッシュボード、0.3 訓練・検証の成績表、0.4 工場Bで立て直し(ピボッティング) → 「どちらに直すかは誰が教えてくれる?」で①編へつながる | — |
| 最適化はじめの一歩 ①(入門) | `first_step_1.html` | もしかして…微分がお好きですか? — プロローグ → 準備運動(傾きの復習) → 1章 なぜ使うか(瞬間の変化・限界・傾き0・偏微分/全微分) → 2章 歴史(年表・極限・限界革命) → 3章 パン工場(収入・費用・利益、MR = MC、操業停止点) | たくさん焼くほど利益は増える? → ショウジョウバエ勝ち (F) |
| 最適化はじめの一歩 ②(入門) | `first_step_2.html` | 4章 工場(人を一人増やす、ラグランジアンとλ = 限界費用、オイラーの定理、微分方程式) → 5章 人工知能(勾配降下とミニゲーム「器にボールを入れる」、連鎖律・誤差逆伝播、特徴量設計の非線形性 vs 相互作用、正則化項) → エピローグ(時間・費用は製造業編) | 二乗項を入れれば全部うまくいく? → ショウジョウバエ勝ち (F) |
| 第1編 数学編 | `1_math_map.html` | ① 断面と一歩 ② 勾配と法線(旗竿と影) ③ ヘッセ行列・固有値・歩幅の限界 ④ 鞍点(ポテトチップス) ⑤ ヤコビアンと誤差逆伝播 ⑥ 囲いに沿って歩く(ラグランジュの未定乗数、影の価格) | 傾き0なら底? → ショウジョウバエ勝ち (F) |
| 第2編 実験室編 | `2_experiment_lab.html` | ① バッチサイズ(ボール三つの競走) ② 学習率の限界 ③ 重み4,416個のネットワークの断面 ④ エポックと過学習 | 小さいバッチか、全部のバッチか → 条件付き (C) |
| 第3編 矢印の畑編(入門) | `3_arrow_field.html` | 本物のx・y・z三軸空間で ① 偏微分(温度計) ② 勾配(羅針盤・等位面) ③ 発散(網の箱・インク) ④ 回転(風車) ⑤ ラプラシアン(隣の六軒) | 見た目で風車が回るか分かる? → ショウジョウバエ勝ち (F) |

七つのページはすべて白背景の単一HTMLファイルです(外部リクエストはフォント一つ)。3Dは Canvas 2D で直接描いており、ドラッグや視点ボタン・矢印キーで回せます。ページ末尾に知識索引(`#kg`)とオントロジー・書誌パッケージ(`#export`)があります。

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方: 画面上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 元になった資料と著作権

- matharium のインフォグラフィック4枚(曲面ポテトチップスの幾何、ベクトル微分演算子、ナブラ(Del)演算子 — 第3編の下地、勾配・ヤコビアン・ヘッセ行列)、matheorems の動画(グラフ曲面のヤコビアンと法線)、Machine Learning from Scratch 第39話・第43話(Facebookリール) — ユーザーが提供した資料です。原本の図・動画・コードはこのリポジトリに入れておらず、3Dとグラフはすべて新しく描きました。
- 第39話・第43話の説明文の数値は、動画内のコードを移して実行し、そのまま再現されることを確認しました(第2編の定理の検証ボックス)。ページの実験は同じ発想で新しく書いたコードなので、数値は少し違います。
- 論文: Dauphin ほか(2014)、Li ほか(2018)、Rumelhart・Hinton・Williams(1986)、Goodfellow・Bengio・Courville(2016)、Goyal ほか(2017)、He ほか(2016)、Ioffe・Szegedy(2015)、Polyak(1964)、Kingma・Ba(2015)、Song・Ermon(2019)、Gonzalez・Woods(2018)、Knott(1911)。はじめの一歩編: Leibniz(1684)、Bussotti(2003)、Lemaréchal(2012)、Hoerl・Kennard(1970)、Flux(1894)・HET website、微積分の歴史資料(Il Giardino di Archimede、Wikipedia)。
- ユーザー提供資料(インフォグラフィック・動画)の元の投稿アドレス・投稿日は、まだ受け取れていないため「未確認」と記しました。
- キャラクター名・設定・絵は著作権者の安相善の許可なく使用できません。

## フォルダ

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

作り直し: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主な数値 (説明用モデル、シード固定)

| 実験 | 値 |
|---|---|
| ニューロン一つの器の底 (w, b)、誤差 | (2.00, 1.01), 1.037 |
| ヘッセ行列の固有値 · 学習率の限界 2/λmax | 1.99 · 5.99 · 0.334 |
| カード1,000枚を見た後の誤差: 全バッチ / バッチ10 | 8.020 / 1.068 |
| 100歩後の誤差: 全バッチ / バッチ100 / バッチ10 | 1.037 / 1.039 / 1.068 |
| 鞍点対決で止まった場所の誤差: ショウジョウバエ / アバボット | 0.000 / 1.000 |
| ニューラルネット(4·64·64·1、重み4,416個)20エポック後の検証誤差: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 過学習（訓練40個）：検証の最低エポック · 1,500エポック後の訓練 / 検証 | 5 · 0.0002 / 0.243 |

## 表紙

三つのページすべてに表紙の絵が入っています(`img/`、WebP 1600·960)。原本PNGは `img/src/` にあり、指示文は `COVER_PROMPTS_optimization_3d_map.md` です。

## 修正の内訳

- v2.8 (2026-11-22): 器の1〜3編に「AI判断コーナー — この答えをそのまま信じてよい?」を追加(対決の後、整理の前、上の目次に「AI判断」)。説明用に作ったAIの回答一つに誤った主張が3つ → まず自分で判断 → 折りたたみボックスで博士の判定と根拠の数字。1編: 学習率0.5(限界2 ÷ 5.99 ≈ 0.334、倍率約−2.0)・傾き0 = 底?・負の固有値。2編: 訓練誤差だけで最後のモデルを選ぶ(早期終了)・大きいバッチは常に良い?・「普通は0.1」。3編: (y, x, 0) の風車・サンプルの発散1?(実際は3)・円筒の角度の傾きはそのまま?(距離で割る)。
- v2.7 (2026-11-22): 器の1〜3編に研究室の拡張2次適用 — 数式が多いという意見を受け「言葉でまず、数字で一度、式は折りたたみ」。① 1編 ②〜⑥・3編 ①〜⑥の数式文を言葉で書き直し、元の式は「式で見ると(分からなくても大丈夫です)」折りたたみボックスへ(1編 ② 接線・外積、③ ヘッセ行列の対称・ニュートン、④ 双曲放物面、⑤ ヤコビアン、⑥ ラグランジュ条件・影の価格、対決の地形 / 3編 ⑥ 三つの座標系の勾配 など)。② オレンジの「数学の式が苦手な助手が代わりに聞きます」ボックス12個(1編 ①〜⑥、3編 ①・③・④・⑤・⑥) — 助手の質問 → 言葉でまず → 学校の数学の単元 → 数字で一度やってみる(番号つきの段階) → 式の部品の表(折りたたみ) → 助手のまとめ。数字はすべて計算し直して確認(例: 歩幅0.25・0.75・1.1の倍率0.5・−0.5・−1.2、円の上の x + y の最大1.414・λ 0.707、サンプルのボックス 0.024 ÷ 0.008 = 3)。③ 30秒の復習(1編 傾き・偏微分、3編 ∇・∂)、2編の3行ボックスに「式が分からなくても大丈夫です」。④ 実験の表示名を日本語に(「∂f/∂u」→「u方向の傾き」、「λ₁」→「曲がり1 (λ₁)」、「6 × (平均 − 中心) ÷ h² ≈ ∇²f」→「隣の平均で測った値」)、∇の表と3編のタグを名前が先に。⑤ 行間1.8。クイズ数・知識索引のノード数はそのまま。
- v2.6 (2026-11-22): ペルソナ再検査の補完課題1〜5を反映 — ② 整理の表を「言葉で言うと」を先に・式は後ろへ、ミニゲームのルール・エピローグのΣ・オイラー–ラグランジュの前に一言、5.4 凸性・4.2 等量線/等費用線の解説、「なぜこの方法を使うか」ボックスは携帯(760px以下)では折りたたみで開始、業務ボックス2か所(① 3.3 閑散期のライン稼働、② 4.2 納品量が決まった見積もり)。⓪ ピクセル風の表紙 fs_cover_00 を反映(吹き出し「毎回どちらに直すの?」はHTMLの文字)。
- v2.5 (2026-11-22): 最初の一歩 ⓪(v1.2)・①(v1.6)・②(v1.4)に研究室拡張(ai-lab-extend)を適用 — 冒頭の「初めての方へ — このページを3行で」（何・なぜ・業務 + 略語・記号の解説）、数式のある段階20か所に「なぜこの方法を使うのか」と「数式が苦手な助手が代わりに聞きます」（学校数学の単元、式の部品表、検算した数字の例）、段階の対話20か所（アバボットの早まった結論を確かめる博士の質問を含む）。文言は `build/extend_data.py` → `build/extend.json` にまとめ、`build.js` が差し込みます。シリーズ全体で区画の単位語や梯子の表現を段階・位置・項目に変更（知識索引モジュール kgx.js の文言を含む）、「下から突き抜けて上る」→「下から上がって上へ越える」。② 下のリンク名を「もしかして… 微分好きですか？」に。
- v2.4 (2026-11-19): 第1歩 ⓪(v1.1)·①ペルソナ評価を反映 — ⓪ パラメータ規模を「数千億個以上」に修正、0.2の計算行を言葉（「wを上げる/下げる」）に変え、∂式は「数式で見る」で畳む、学習率・交差エントロピー・分布のずれ・誤報の解説、0.3の成績表に誤報の行と「検証で選んだ点数は楽観的」の一行、登場人物の帯、配置と無関係な図のタイトル。①(v1.5)の冒頭に ⓪ の一行要約。LECTURE_GUIDE を入門3時限（⓪ 時限表・クイズ正答表）に、⓪ 表紙の指示文 fs_cover_00 を追加。
- v2.3 (2026-11-18): 第1歩 ①の0章・序論（0.1〜0.4）を切り出し、導入編 **⓪ 人工知能モデルにおける最適化**（`first_step_0.html`、`build/p6.src.html`、知識索引 kg_6・refs_6・meta_6）を新設。①(v1.4)はタイトルを「もしかして… 微分はお好きですか？」に変え、プロローグから開始、②はタイトルを「工場から人工知能まで」に整理。シリーズ名は「最適化の第1歩」。目次に ⓪ カード（訓練誤差の地図と学習経路の予告、散歩）を追加。
- v2.1 (2026-11-18): 第1歩 ② 5.1にミニゲーム「歩幅ひとつでボールを器の底に入れろ」を新設 — θ ← θ − η∇L 一行で行う4判構成：1 丸い器（L = w₁² + w₂²、10歩、距離 (1 − 2η)倍 — η = 0.5 なら一度で、η > 1 なら跳ね出す）、2 細長い器（0.5w₁² + 4w₂²、25歩、急な軸が η < 0.25 を決め、緩やかな軸が歩数を決める、最高14歩）、3 霧（同じ器、器と穴を隠す、足元の −∇L 矢印と損失のみ、歩きの途中で η を変更可）、4 モメンタムのボール（0.5w₁² + 12.5w₂²、20歩、β = 0 では不可、η = 0.06・β = 0.7 で11歩）。星3段階（最大12個、ブラウザに保存）、判定ごとにハル・モア・博士の解説、歩ごとに式を記録。クイズ1問（急な軸が歩幅の限界を決める）、code/check_game51.js で検算、LECTURE_GUIDE の正答表を更新。
- v2.0 (2026-11-18): 3編(v1.2) ⑥「自ら曲がる座標 — 円柱・球面での ∇」を新設、シリーズ最高難度「ヘルゲート」（ハル E21 滝の涙、img/diff_haru_5.webp）。3Dの実験 — 直交・円柱・球面を切り替えても ∇V の矢印はそのまま（差 0°）、単位ベクトルと成分だけが変わり、倍率を忘れた矢印（橙の点線）が狂う角度。弧長 r·Δθ の実験、倍率 (1, r, 1)・(1, r, r sin θ)、表記の注意（θ：円柱は方位角、球面は極角、本ごとに θ・φ が変わる）、r = 0・sin θ = 0 の仮定、特性スケーリング・自然勾配への接続、クイズ2問、出典 [6] @matheorems（構成のみ参考、新たに描画）。目次：3編カードにヘルゲートのバッジ、難度説明にヘルゲートの一行。code/check_numbers3.js に ⑥ の検算を追加。
- v1.9 (2026-11-16): 1編(v1.5) ⑥「囲いに沿って歩く — ラグランジュの乗数」を新設 — 3Dの曲面上に円形の制約曲線（赤）と最適点、上から見た等高線での ∇f・∇g の角度実験（曲がった地面 / 例題 f = x + y）、候補2つ（最大・最小）と ∇g ≠ 0 の仮定、n + 1 個の式、λ = 影の価格（囲いを広げると df*/dc = λ）の実験、表記の注意（③の固有値 λ と区別）、クイズ2問、出典 [19] matharium「Lagrange Multipliers」（構成のみ参考、新たに描画）。第1歩 ② 4.2・5.4 から1編 ⑥ への橋渡し。code/check_numbers.js に ⑥ の検算を追加。
- v1.8.2 (2026-11-16): 第1歩 ①・② のカードのプレビューを1〜3編と同じ3Dの地図に差し替え — ① 丘の曲面の接線と傾きゼロの頂上、② 生産量の曲面 Q = 2√(LK) 上の機械4台の断面と L = 16人。
- v1.8.1 (2026-11-16): 難度バッジの再配分 — 器の1編は坂道、2編は登山、3編は岩壁（編の番号が大きいほど難しく）。3編カードの「入門」表記を削除。
- v1.8 (2026-11-16): 第1歩の名前を「最適化の第1歩 — 微分から始めよう」に変更。第1歩 ① v1.3 — 0章・序論を新設: 0.1 ニューラルネットワークの大きな絵と神経細胞1つ（0.2・0.5・0.43 → 0.608、インフォグラフィックは順序のみ参考にし新たに描画）、0.2 バッテリーセルの不良ニューロンの反復学習ダッシュボード（3D誤差地図上の経路、訓練・検証誤差、歩ごとの傾きと直した量）、0.3 複数の側面の成績表（検証の最低は16歩 vs 300歩 — 訓練誤差は低いが不良1個を見逃す）、0.4 ピボッティング = 戻って整え直す（工場B: そのまま・最初から・続きから直す）、クイズ3問、出典 [10]・[11]。勾配の復習は「準備運動」に。目次：第1歩カード2枚にプレビュー図、5枚すべてにハルの表情による難度バッジ（img/diff_haru_1〜4.webp、fruitfly-lab-expressions E01・E09・E20・E24）。
- v1.7 (2026-11-16): 勾配・ヤコビアン・ヘシアンを反映 — 1編(v1.4)のまとめに3つの比較表と「3つをつなぐ線」（転置・ヘシアン = 勾配のヤコビアン・定符号の判定・表記）、③ ヘシアンの対称性（クレロー・シュワルツ）・ヘッセと シルヴェスター・ニュートン法と「ニュートンの一歩」ボタン（鞍点でも止まる）・クイズ1問、⑤ JVP・VJP、② ∇ の箱に ∇² の表記の注意、出典 [14]〜[18]。3編(v1.1) のラプラシアンの位置の表記の注意、第1歩 ②(v1.2) 5.3 → ヘシアンへの橋渡し。知識索引に主張を6つ追加、壊れていた出典の著者名（Wikipedia）を修正。
- v1.6.3 (2026-11-16): ahnboat.xyz のカードが目次（index.html）で開くように変更。第1歩 ① v1.2 — 3.1 の後に「たくさん売ったのに、なぜ残るお金が減るの？」の場面（シア・モア・ハル → アバボット「何判が一番儲かるか選ぶんですよ！」）、3.1 に「収入より費用が速く増えると利益は減る」の説明、対決を「損の出る日にも店を開けるか？」（操業停止点）に変えて、アバボットの気づきとつながるように。
- v1.6.2 (2026-11-16): 最適化の第1歩 ①・② のペルソナ監査を反映（両ページ v1.1）— エピローグの「オイラー方程式」を変分法のオイラー–ラグランジュ方程式・最適制御の最大原理に修正し「オイラーが3回」の区別を案内、5.1 学習率 0.95・0.5 の判定文を修正、5.4 λ と囲いの半径 c の対応を明記、4.4 勾配降下 = 慣性のない滑り、5.1 「傾き0を一度に解く公式がない」に理由を修正、5.3 非線形性の文の推敲、① 1684年を「初めて出版」に統一、1.2 割線の間隔 h = 1 を明記、スライダーと対決表の単位表記（千円・万円・円）、パン工場対決の「両方損」の判定の解説。
- v1.3 (2026-11-14): 表紙の絵3枚を反映（目次・1編・2編）。
- v1.2 (2026-11-14): 研究室スキル v1.14 を適用 — 8-2 色トークン（白背景・-soft の塗り・キャラクターの色）、ボタン規則、キャンバスの格子・スタンプの色、知識索引モジュール v1.14 版、表紙の指示文を v1.14 シーズンの一節に。
- v1.1 (2026-11-14): ペルソナ監査を反映 — 白背景、クイズの正答位置の分散、3D視点ボタン・矢印キー、ヤコビアンの点スライダー、鞍点対決の身を引く動きを負の固有ベクトル方向へ一般化、生成AI箱の出典補強、2編の数値要約に歩数の表記、入門者の順序案内・一行の直観、断面の大きさ合わせ方式の注釈、モバイルのカード格子、実務箱（モメンタム・Adam・学習率スケジュール）、講師用ガイド、代替表紙のバッジ非表示。

## 3編 主要数値（説明用モデル）

| 実験 | 値 |
|---|---|
| 湧き出し (x, y, z): 箱の収支 (出る − 入る) ÷ 体積 · 式 ∇·F | 3.00 · 3 |
| 加速する流れ (x, 0, 0): 矢印が平行でも発散 | 1.00 |
| 渦 (−y, x, 0): z軸の風車の速さ · 回転 | 1.00 · (0, 0, 2) |
| インクの箱の体積、湧き出しから0.5秒後 | 4.48倍 = e^(3 × 0.5) |
| ラプラシアン: お椀 · ドーム · 鞍 x² + y² − 2z² | 6 · −6 · 0 |
| 対決の正解数: 初期ショウジョウバエ（回転を計算） · アバボット（見た目） | 4/4 · 2/4 |

## 最適化の第1歩 主要数値（説明用の例示値）

| 実験 | 値 |
|---|---|
| ① パン工場（価格2万円）: 最適生産量 · 利益 | 10判 · 4万円（15判なら −6万円） |
| ① 操業停止点（AVC最低） · 損益分岐点（ATC最低） | 8.75 · 15.85（千円） |
| ① 対決3日の利益合計: ショウジョウバエ（MR = MC + 停止） · アバボット（MR = MC、常に開店） | −36.8 · −49.3（3日目 −60.0 vs −72.6） |
| ② 工場（機械4台）: 人数 · 生産 · 利益 | 16人 · 16トン · 40万円 |
| ② 16トンの最小費用 · λ = 限界費用 | 113.14 · 7.07（1トン増の費用と一致） |
| ② 対決の検証誤差: 一次の項 · アバボット（x₂²） · ショウジョウバエ（x₁·x₂） | 2.228 · 1.209 · 0.094 |

企画文書: `plan/最適化第一歩_構成案_v3.md`、表紙の指示文: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="uz"></a>

# Koordinata oʻqlaridagi idish — 3D xarita orqali model optimallashtirish

Og‘irliklarni koordinata o‘qlari, xatoni balandlik qilib olingan 3D xarita ustida model optimallashtirishni ko‘rsatadigan laboratoriya sharhi. Hosilani endi boshlaganlar uchun mo‘ljallangan uch qismli **«Optimallashtirish birinchi qadam»** (⓪ Sun’iy intellekt modelida optimallashtirish → ① Hosila yoqadimi? → ② Fabrikadan sun’iy intellektgacha) ham bor. Laboratoriya ko‘nikmasi ai-lab-explainer v1.14 («Kunduzgi laboratoriya», oq fon)ga amal qiladi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot, shuningdek stajyorlar Sia va Moa olib boradi.

- Sayt: https://adminmrobo.github.io/optimization_3d_map/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Tepadagi "Hosila birinchi marta bo‘lsa → Optimallashtirish birinchi qadam" tasmasi va Haruning yuz ifodasi bilan qiyinlik jadvali (sayr, ko‘tarilish, tog‘ tirmashish, qoya), undan keyin idish 1–3 qismlari. Oltita kartaning hammasida oldindan ko‘rish rasmi va qiyinlik belgisi bor | — |
| Optimallashtirish birinchi qadam ⓪ (kirish) | `first_step_0.html` | Sun’iy intellekt modelida optimallashtirish — 0.1 bitta neyronni hisoblash, 0.2 takroriy o‘rganish boshqaruv paneli, 0.3 mashq/tekshiruv baho varaqasi, 0.4 fabrika B da qayta yo‘nalish (pivot) → «Qaysi tomonga tuzatishni kim aytadi?» savoli bilan ① qismga bog‘lanadi | — |
| Optimallashtirish birinchi qadam ① (kirish) | `first_step_1.html` | Hosila yoqadimi? — prolog → isitish mashqi (qiyalikni takrorlash) → 1-bob nega kerak (lahzali o‘zgarish, chegara, qiyalik 0, xususiy/to‘liq hosila) → 2-bob tarix (xronologiya, limit, chegaraviy inqilob) → 3-bob non fabrikasi (daromad, xarajat, foyda, MR = MC, ishlab chiqarishni to‘xtatish nuqtasi) | Ko‘proq pishirsak foyda ko‘payadimi? → Pashsha g‘olib (F) |
| Optimallashtirish birinchi qadam ② (kirish) | `first_step_2.html` | 4-bob fabrika (yana bir odam, Lagranjian va λ = chegaraviy xarajat, Eyler teoremasi, differensial tenglamalar) → 5-bob sun’iy intellekt (pastga tushish va «idishga to‘p solish» mini o‘yini, zanjir qoidasi va teskari tarqalish, xususiyat muhandisligi: nochiziqlilik va o‘zaro ta’sir, muntazamlashtirish) → epilog (vaqt va xarajat — ishlab chiqarish qismida) | Faqat kvadrat had qo‘shsak hammasi hal bo‘ladimi? → Pashsha g‘olib (F) |
| 1-qism matematika | `1_math_map.html` | ① Kesim va bir qadam ② Gradiyent va normal (bayroq va soya) ③ Gessian, xos qiymatlar va qadam chegarasi ④ Egar nuqtasi (kartoshka chipsi) ⑤ Yakobian va teskari tarqalish ⑥ To‘siq bo‘ylab yurish (Lagranj ko‘paytuvchisi, soya narxi) | Gradiyent 0 bo‘lsa tubmi? → Pashsha g‘olib (F) |
| 2-qism tajriba laboratoriyasi | `2_experiment_lab.html` | ① Paket oʻlchami (uchta toʻp poygasi) ② Oʻrganish tezligi chegarasi ③ 4416 vaznli neyron tarmoq kesimi ④ Davr va haddan tashqari moslashish | Kichik paketmi, to‘liq paketmi → shartli (C) |
| 3-qism o‘q maydoni (kirish) | `3_arrow_field.html` | Haqiqiy x·y·z uch o‘qli fazoda ① xususiy hosila (termometr) ② gradiyent (kompas, sath yuzasi) ③ divergensiya (to‘r qutisi, bo‘yoq) ④ rotor (parrak) ⑤ Laplasian (oltita qo‘shni uy) | Tashqi ko‘rinishdan parrak aylanayotganini bilsa bo‘ladimi? → Pashsha g‘olib (F) |

Yetti sahifaning hammasi oq fonli yagona HTML fayl (tashqi so‘rov — bitta shrift). 3D Canvas 2D bilan chizilgan, sudrab yoki ko‘rinish tugmalari va o‘q tugmalari bilan aylantiriladi. Sahifa oxirida bilim indeksi (`#kg`) va ontologiya-bibliografiya to‘plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili bilan kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tarjima fayli `nom.til_kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Asos materiallar va mualliflik huquqi

- matharium infografika 4 varaq (egri chipsning geometriyasi, vektor differensial operatorlari, nabla (Del) operatori — 3-qismning asosi, gradiyent·Yakobian·Gessian), matheorems video (grafik sirtining Yakobiani va normali), Machine Learning from Scratch 39 va 43-qismlar (Facebook rilslari) — foydalanuvchi taqdim etgan materiallar. Asl rasm, video va kod bu omborga joylanmagan, 3D va grafiklarning hammasi qayta chizilgan.
- 39 va 43-qism tavsifidagi sonlar videodagi kod ko‘chirilib ishga tushirilganda aynan takrorlangani tekshirilgan (2-qism xulosasidagi tekshiruv qutisi). Sahifadagi tajribalar xuddi shu g‘oya bo‘yicha qayta yozilgan kod bilan, shuning uchun sonlar biroz farq qiladi.
- Maqolalar: Dauphin va boshq. (2014), Li va boshq. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal va boshq. (2017), He va boshq. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Birinchi qadam qismi: Leybnits (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) va HET veb-sayti, hisob tarixi manbalari (Il Giardino di Archimede, Wikipedia).
- Foydalanuvchi taqdim etgan materiallarning (infografika va video) asl post manzili va sanasi hali olinmagan, shuning uchun "aniqlanmagan" deb yozilgan.
- Qahramon nomlari, sozlamalari va rasmlardan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

## Papka

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Qayta yaratish: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Asosiy sonlar (tushuntirish modeli, tasodif qiymati belgilangan)

| Tajriba | Qiymat |
|---|---|
| Bitta neyron idishi tubi (w, b), xato | (2.00, 1.01), 1.037 |
| Gessian xos qiymatlari · o‘rganish tezligi chegarasi 2/λmax | 1.99 · 5.99 · 0.334 |
| 1000 karta koʻrilgandan keyingi xato: toʻliq paket / paket 10 | 8.020 / 1.068 |
| 100 qadamdan keyin xato: to‘liq paket / paket 100 / paket 10 | 1.037 / 1.039 / 1.068 |
| Egar bellashuvida to‘xtagan joy xatosi: pashsha / AbaBot | 0.000 / 1.000 |
| Neyron tarmoq (4·64·64·1, 4416 ta vazn) 20 davrdan keyin tekshiruv xatosi: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Ortiqcha moslashish (mashq 40 ta): tekshiruv eng past davr · 1 500 davrdan keyin mashq / tekshiruv | 5 · 0.0002 / 0.243 |

## Muqova

Uchala sahifada ham muqova rasmi bor (`img/`, WebP 1600·960). Asl PNG fayllar `img/src/` da, ko‘rsatma `COVER_PROMPTS_optimization_3d_map.md` da.

## Tuzatishlar tarixi

- v2.8 (2026-11-22): 1–3 qismlarga "AI hukmi — bu javobga shunchaki ishonsa bo‘ladimi?" bo‘limi qo‘shildi (bellashuvdan keyin, xulosadan oldin, yuqori mundarijada "AI hukmi"). Tuzilgan AI javobida uchta noto‘g‘ri da’vo → avval o‘zingiz hukm qiling → yig‘iladigan qutida doktor hukmi va raqamli asos. 1-qism: o‘rganish tezligi 0.5 (chegara 2 ÷ 5.99 ≈ 0.334, koeffitsient taxminan −2.0), gradiyent 0 = tub?, manfiy xos qiymat. 2-qism: faqat mashq xatosiga qarab oxirgi modelni tanlash (erta to‘xtash), katta paket har doim yaxshimi?, "odatda 0.1". 3-qism: (y, x, 0) parrak, manba divergensiyasi 1? (aslida 3), silindrik burchak gradiyentni o‘zgartiradimi? (masofaga bo‘linadi).
- v2.7 (2026-11-22): 1–3 qismlarga laboratoriyaning ikkinchi kengaytirilishi qo‘llandi — formulalar ko‘p degan fikrga ko‘ra "avval so‘z, keyin bir marta raqam, formula yig‘iladigan bo‘limda". ① 1-qism ②–⑥ va 3-qism ①–⑥ dagi formula gaplari so‘z bilan qayta yozildi, asl formulalar «Formula bilan (bilmasangiz ham bo‘ladi)» yig‘iladigan qutida (1-qism ② urinma va tashqi ko‘paytma, ③ Gessian simmetriyasi va Nyuton, ④ giperbolik paraboloid, ⑤ Yakobian, ⑥ Lagranj sharti va soya narxi, bellashuv xaritasi; 3-qism ⑥ uch koordinata tizimidagi gradiyent va b.). ② Sariq "yordamchi formula so‘rasa, doktor javob beradi" qutilari 12 ta (1-qism ①–⑥, 3-qism ①, ③, ④, ⑤, ⑥) — yordamchi savoli → avval so‘z bilan → maktab matematikasi mavzusi → raqam bilan bir marta sinab ko‘rish (raqamlangan bosqichlar) → formula bo‘laklari jadvali (yig‘iladigan) → yordamchining xulosasi. Barcha raqamlar qayta hisoblab tekshirildi (masalan, qadam 0.25·0.75·1.1 koeffitsientlari 0.5·−0.5·−1.2, aylanadagi x + y maksimumi 1.414·λ 0.707, manba qutisi 0.024 ÷ 0.008 = 3). ③ 30 soniyalik takrorlash (1-qism gradiyent va qisman hosila, 3-qism ∇ va ∂), 2-qismning 3 qatorli qutisiga "formulani bilmasangiz ham bo‘ladi" qo‘shildi. ④ Tajriba belgilari o‘zbekchada ("∂f/∂u" → "u yo‘nalishidagi qiyalik", "λ₁" → "egrilik 1 (λ₁)", "6 × (o‘rta − markaz) ÷ h² ≈ ∇²f" → "qo‘shnilar o‘rtachasi bilan o‘lchangan qiymat"), ∇ jadvali va 3-qism teglari avval nom bilan. ⑤ Qator oralig‘i 1.8. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v2.6 (2026-11-22): shaxs tekshiruvi bo‘yicha 1–5 vazifalar kiritildi — ② jadvallar avval "so‘z bilan", formulalar keyin; mini o‘yin qoidasi, epilog Σ va Eyler–Lagranj oldiga bir qator so‘z; 5.4 qavariqlik; 4.2 tekislik/xarajat chizig‘i izohi; "Nega bu usul" qutisi telefonda (760px dan kichik) yig‘ilgan holda ochiladi; ikkita ish qutisi (① 3.3 past mavsumda liniyani ishga tushirish, ② 4.2 yetkazib berish hajmi belgilangan taklif). ⓪ piksel uslubidagi muqova fs_cover_00 qo‘llandi (nutq pufagi "har safar qaysi tomonga tuzatasiz?" HTML matni).
- v2.5 (2026-11-22): birinchi qadamlar ⓪(v1.2)·①(v1.6)·②(v1.4) ga laboratoriya kengaytmasi (ai-lab-extend) qoʻllandi — sarlavha ostidagi «Birinchi marta kelganlar uchun — bu sahifa 3 qatorda» (nima·nega·ish, qisqartma va belgilar izohi), formula bor 20 bosqichning har birida «Nega bu usul?» va «Matematikadan qiynalayotgan yordamchi oʻrniga soʻraydi» (maktab matematikasi boʻlimi, formula boʻlaklari jadvali, tekshirilgan raqamli misol), 20 ta bosqich muloqoti (AbaBot shoshqaloq xulosasini tekshiruvchi doktor savoli bilan). Matnlar `build/extend_data.py` → `build/extend.json` ga yigʻilib `build.js` tomonidan qoʻyiladi. Butun seriyada boʻlim birliklari va pogʻona iboralari bosqich, oʻrin, band bilan almashtirildi (bilimlar indeksi moduli kgx.js matnlari ham), "pastdan teshib chiqib" → "pastdan chiqib yuqoriga oʻtib". ② Quyidagi havola nomi «Balki… hosila yoqadimi?» deb oʻzgartirildi.
- v2.4 (2026-11-19): Birinchi qadam ⓪ (v1.1) · ① persona bahosi aks ettirildi — ⓪ parametrlar miqyosi «yuz milliardlab» deb toʻgʻrilandi, 0.2 hisob qatori soʻzga aylantirildi («w ni koʻtaramiz/tushiramiz»), ∂ formulasi «formula sifatida koʻrish» ga yigʻildi, oʻrganish tezligi, kross-entropiya, taqsimot siljishi va yolgʻon signal izohlari, 0.3 natijalar jadvaliga yolgʻon signal qatori va «tekshiruv bilan tanlangan ball optimistik» degan bir qator, qahramonlar belgisi, joylashuvga bogʻliq boʻlmagan rasm sarlavhasi. ① (v1.5) boshiga ⓪ ning bir qatorli xulosasi. LECTURE_GUIDE kirish 3 darsga (⓪ dars jadvali, test javoblari jadvali) aylantirildi, ⓪ muqova koʻrsatmasi fs_cover_00 qoʻshildi.
- v2.3 (2026-11-18): Birinchi qadam ① ning 0-bob kirishi (0.1–0.4) ajratilib, kirish qismi **⓪ Sun'iy intellekt modellarida optimallashtirish** (`first_step_0.html`, `build/p6.src.html`, bilimlar indeksi kg_6 · refs_6 · meta_6) sifatida yaratildi. ① (v1.4) sarlavhasi «Balki… hosilani yoqtirasizmi?» ga oʻzgartirildi va prologdan boshlanadi, ② sarlavhasi «Fabrikadan sun'iy intellektgacha» qilib tartiblandi. Seriya nomi «Optimallashtirish birinchi qadam». Mundarijaga ⓪ kartasi qoʻshildi (oʻquv xato xaritasi va oʻrganish yoʻlini oldindan koʻrish, sayohat).
- v2.1 (2026-11-18): Birinchi qadam ② 5.1 ga mini o'yin «Bitta qadam bilan to'pni idish tubiga tushiring» qo'shildi — θ ← θ − η∇L bir qatorda 4 bosqichli tuzilma: 1 Dumaloq idish (L = w₁² + w₂², 10 qadam, masofa (1 − 2η) marta — η = 0.5 bo'lsa bir zumda, η > 1 bo'lsa sakrab chiqadi), 2 Cho'zinchoq idish (0.5w₁² + 4w₂², 25 qadam, tik o'q η < 0.25 ni belgilaydi, yassi o'q qadam sonini belgilaydi, eng yaxshi 14 qadam), 3 Tuman (xuddi shu idish, idish va teshik yashirin, oyoq ostida −∇L o'qi va faqat yo'qotish, qadam davomida η ni o'zgartirish mumkin), 4 Momentum to'p (0.5w₁² + 12.5w₂², 20 qadam, β = 0 bo'lsa imkonsiz, η = 0.06·β = 0.7 bo'lsa 11 qadam). 3 bosqichli yulduz (12 tagacha, brauzerda saqlanadi), har bir hukmda Haru, Moa va doktor sharhi, har qadamda formula yozuvi. Test 1 savol (tik o'q qadam chegarasini belgilaydi), code/check_game51.js tekshiruvi, LECTURE_GUIDE javoblar jadvali yangilandi.
- v2.0 (2026-11-18): 3-qism (v1.2) ⑥ «O'z-o'zidan egiluvchi koordinatalar — silindr va sferada ∇» qo'shildi, seriyaning eng qiyin «Jahannam darvozasi» darajasi (Haru E21 sharshara ko'z yoshlari, img/diff_haru_5.webp). 3D tajriba — dekart, silindrik va sferik almashtirilganda ham ∇V o'qi o'zgarmaydi (farq 0°), faqat birlik vektorlar va komponentlar o'zgaradi, miqyosni unutgan o'q (sariq nuqtali chiziq) burchagi buziladi. Yoy uzunligi r·Δθ tajribasi, miqyos (1, r, 1)·(1, r, r sin θ), belgilar haqida ogohlantirish (θ: silindrda azimut, sferada qutb burchagi, kitoblarda θ·φ almashinadi), r = 0 · sin θ = 0 taxmini, xususiyat masshtablash va tabiiy gradiyent bilan bog'lanish, 2 savol test, manba [6] @matheorems (faqat tuzilishi, yangidan chizilgan). Mundarija: 3-qism kartasida «Jahannam darvozasi» nishoni, qiyinlik tavsifida bir qator. code/check_numbers3.js ga ⑥ tekshiruvi qo'shildi.
- v1.9 (2026-11-16): 1-qism (v1.5) ⑥ «Devor bo'ylab yurish — Lagranj ko'paytuvchisi» qo'shildi — 3D sirt ustida aylana shakldagi cheklov egri chizig'i (qizil) va optimal nuqta, tepadan ko'ringan sath chiziqlarida ∇f va ∇g orasidagi burchak tajribasi (egri yer / misol f = x + y), ikki nomzod (maksimum va minimum) va ∇g ≠ 0 taxmini, n + 1 tenglama, λ = soya narxi (devorni kengaytirsangiz df*/dc = λ) tajribasi, belgilar haqida ogohlantirish (③ dagi xos qiymat λ dan farqi), 2 savol test, manba [19] matharium «Lagrange Multipliers» (faqat tuzilishi, yangidan chizilgan). Birinchi qadam ② 4.2 va 5.4 dan 1-qism ⑥ ga ko'prik. code/check_numbers.js ga ⑥ tekshiruvi qo'shildi.
- v1.8.2 (2026-11-16): Birinchi qadam ①·② kartalaridagi oldindan ko'rish 1–3 qismlar bilan bir xil 3D xaritaga almashtirildi — ① tepalik sirtining urinmasi va nol qiyalikli cho'qqi, ② Q = 2√(LK) ishlab chiqarish sirti ustida 4 mashina kesimi va L = 16 kishi.
- v1.8.1 (2026-11-16): Qiyinlik nishonlari qayta taqsimlandi — idish 1-qism ko'tarilish, 2-qism tog' ko'tarilishi, 3-qism qoyaga chiqish (qism raqami katta bo'lsa qiyinroq). 3-qism kartasidagi «boshlang'ich» yozuvi olib tashlandi.
- v1.8 (2026-11-16): Birinchi qadam nomi «Optimallashtirish birinchi qadam — hosiladan boshlash» deb o'zgartirildi. Birinchi qadam ① v1.3 — 0-bob kirish qo'shildi: 0.1 neyron tarmoqning katta manzarasi va bitta neyron (0.2·0.5·0.43 → 0.608, infografikadan faqat ketma-ketlik olindi, yangidan chizilgan), 0.2 batareya xujayrasidagi nosoz neyronning takroriy o'rganish boshqaruv paneli (3D xato xaritasi ustidagi yo'l, o'quv va tekshiruv xatosi, har qadamda gradiyent va tuzatilgan miqdor), 0.3 ko'p tomonli natijalar jadvali (tekshiruv minimumi 16 qadam va 300 qadam — o'quv xatosi past, lekin 1 ta nosozni o'tkazib yuborgan), 0.4 Pivoting = orqaga qaytib qayta sozlash (3-fabrika: o'sha holda, boshidan, davom ettirib tuzatish), test 3 savol, manba [10]·[11]. Gradiyent takrori «isitish mashqi» deb nomlandi. Mundarija: birinchi qadam ikki kartasida oldindan ko'rish rasmi, besh kartaning hammasida Haru yuz ifodasi qiyinlik nishoni (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Gradiyent, Yakobian va Gessian aks ettirildi — 1-qism (v1.4) xulosasiga uchta taqqoslash jadvali va «uchalasini bog'lovchi chiziq» (transpozitsiya · Gessian = gradiyentning Yakobiani · musbat aniqlik aniqlash · belgilar), ③ Gessian simmetriyasi (Klero · Shvarts) · Gessian va Sylvester · Nyuton usuli «Nyuton qadami» tugmasi (egarda ham to'xtaydi) · 1 savol test, ⑤ JVP·VJP, ② ∇ qutisiga ∇² belgisi haqida ogohlantirish, manbalar [14]~[18]. 3-qism (v1.1) Laplasian joyi belgisi haqida ogohlantirish, birinchi qadam ② (v1.2) 5.3 → Gessian ko'prigi. Bilimlar indeksiga 6 ta da'vo qo'shildi, buzilgan manba muallifi (Wikipedia) tuzatildi.
- v1.6.3 (2026-11-16): ahnboat.xyz kartasi mundarija (index.html) sifatida ochiladigan qilindi. Birinchi qadam ① v1.2 — 3.1 dan keyin «Ko'p sotdik, lekin qo'lga tushgan pul nega kamaydi?» sahnasi (Siya · Moa · Haru → AbaBot «Eng ko'p foyda beradigan sonni tanlaymiz!»), 3.1 ga «Daromad xarajatdan tezroq o'ssa foyda kamayadi» tushuntirishi, bellashuv «Zarar ko'rgan kunlarda ham eshikni ochamizmi?» (ishlab chiqarishni to'xtatish nuqtasi) qilib o'zgartirildi, AbaBot ning anglashi bilan bog'landi.
- v1.6.2 (2026-11-16): Optimallashtirish birinchi qadam ①·② persona auditi aks ettirildi (ikki sahifa v1.1) — epilogdagi «Eyler tenglamasi» variatsion hisobning Eyler–Lagranj tenglamasi va optimal boshqaruvning maksimal printsipi deb tuzatildi, «Eyler uch marta» farqi izohlandi, 5.1 o'rganish tezligi 0.95 va 0.5 hukm matni tuzatildi, 5.4 λ va devor radiusi c juftligi aniq qilindi, 4.4 gradiyent tushishi = inertsiyasiz sirpanish, 5.1 «gradiyent nolini bir zumda topadigan formula yo'q» deb sabab tuzatildi, 5.3 chiziqsizlik jumlasi silliqlandi, ① 1684 «birinchi nashr» deb birxillashtirildi, 1.2 vatar oralig'i h = 1 aniqlandi, sürgichlar va bellashuv jadvali birliklari belgilandi (ming von · o'n ming von · von), non fabrikasi bellashuvidagi «ikkalasi ham zarar» hukmi sharhlandi.
- v1.3 (2026-11-14): Muqova uchta rasm aks ettirildi (mundarija, 1-qism va 2-qism).
- v1.2 (2026-11-14): Laboratoriya ko'nikmasi v1.14 qo'llandi — 8-2 rang tokenlari (oq fon · -soft to'ldirish · qahramon ranglari), tugma qoidalari, kanvas to'ri va muhr ranglari, bilimlar indeksi moduli v1.14 varianti, muqova ko'rsatmasi v1.14 mavsum iborasiga.
- v1.1 (2026-11-14): persona auditi aks ettirildi — oq fon, test javoblarini tarqatish, 3D ko'rinish tugmalari va o'q tugmalari, nuqta sürgichi yakobian, egar bellashuvining chetga chiqishi manfiy xos vektor yo'nalishiga umumlashtirildi, generativ AI qutisi manbalari kuchaytirildi, 2-qism raqamli xulosasiga qadamlar soni yozuvi, yangi boshlovchilar tartibi va bir qatorli intuitsiya, kesim o'lchami moslash usuli izohi, mobil karta to'ri, amaliy qutilar (momentum · Adam · o'rganish tezligi jadvali), o'qituvchi uchun qo'llanma, zaxira muqova nishoni yashirildi.

## 3-qism asosiy raqamlari (tushuntirish modeli)

| Tajriba | Qiymat |
|---|---|
| Manba (x, y, z): quti hisobi (chiqqan − kirgan) ÷ hajm · formula ∇·F | 3.00 · 3 |
| Tezlashuvchi oqim (x, 0, 0): o'qlar parallel bo'lsa ham tarqalish | 1.00 |
| Girdob (−y, x, 0): z o'qi shamol g'ildiragi tezligi · aylanish | 1.00 · (0, 0, 2) |
| Bo'yoq qutisi hajmi, manbadan 0.5 soniya keyin | 4.48 marta = e^(3 × 0.5) |
| Laplasian: idish · gumbaz · egar x² + y² − 2z² | 6 · −6 · 0 |
| Bellashuvda to'g'ri topilgan: drozofila (aylanish hisobi) · AbaBot (tashqi ko'rinish) | 4/4 · 2/4 |

## Birinchi qadam asosiy raqamlari (tushuntirish uchun misol qiymatlar)

| Tajriba | Qiymat |
|---|---|
| ① Non fabrikasi (narx 20 ming von): eng yaxshi ishlab chiqarish · foyda | 10 partiya · 40 ming von (15 partiya bo'lsa −60 ming von) |
| ① Ishlab chiqarishni to'xtatish nuqtasi (AVC minimum) · Zarar-foyda tenglik nuqtasi (ATC minimum) | 8.75 · 15.85 (ming von) |
| ① Uch kunlik bellashuv foydasi yig'indisi: drozofila (MR = MC + to'xtatish) · AbaBot (MR = MC, doim ochiq) | −36.8 · −49.3 (3-kuni −60.0 va −72.6) |
| ② Fabrika (4 mashina): odamlar soni · ishlab chiqarish · foyda | 16 kishi · 16 tonna · 400 ming von |
| ② 16 tonnaning eng kam xarajati · λ = chegaraviy xarajat | 113.14 · 7.07 (qo'shimcha 1 tonna xarajatiga mos) |
| ② Bellashuvda tekshiruv xatosi: birinchi tartib hadi · AbaBot (x₂²) · drozofila (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Reja hujjati: `plan/最適化の第一歩_構成案_v3.md`, muqova ko‘rsatmasi: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ru"></a>

# Чаша на осях координат — оптимизация модели на 3D-карте

Комментарии лаборатории: оптимизация модели на 3D-карте, где веса — оси, а ошибка — высота. Есть также вводная серия **«Первый шаг к оптимизации»** для тех, кто впервые видит производные: ⓪ Оптимизация в моделях ИИ → ① А вы любите производные? → ② От фабрики до ИИ. Следует стилю ai-lab-explainer v1.14 («дневная лаборатория», белый фон). Ведут доктор, помощник Хару, исследователь-дрозофила, АбаБот и стажёры Сия и Моа.

- Сайт: https://adminmrobo.github.io/optimization_3d_map/index.ru.html
- Автор: Ан Санъсун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Сверху полоса «Впервые с производными? → Первый шаг к оптимизации» и значки сложности (лица Хару в четырёх степенях: прогулка, подъём, восхождение, скалолазание), ниже части 1–3 с карточками. Все шесть карточек имеют превью и значок сложности. | — |
| Первый шаг ⓪ (введение) | `first_step_0.html` | Оптимизация в моделях ИИ — 0.1 расчёт одного нейрона, 0.2 панель повторного обучения, 0.3 табель обучения и проверки, 0.4 перенастройка на фабрике B → «Как понять, куда исправлять?» ведёт к ① | — |
| Первый шаг ① (введение) | `first_step_1.html` | А вы любите производные? — пролог → разминка (повторение наклона) → глава 1 зачем (мгновенное изменение, предел, нулевой наклон, частная/полная производная) → глава 2 история (хронология, предел, предельная революция) → глава 3 хлебная фабрика (выручка, издержки, прибыль, MR = MC, точка остановки) | Чем больше печь, тем выгоднее? → дрозофила выигрывает (F) |
| Первый шаг ② (введение) | `first_step_2.html` | Глава 4 фабрика (ещё один работник, лагранжиан и λ = предельные издержки, теорема Эйлера, дифференциальные уравнения) → глава 5 ИИ (градиентный спуск и мини-игра «шарик в чашу», цепное правило и обратное распространение, конструирование признаков, регуляризация) → эпилог (время и издержки — в серии о производстве) | Достаточно ли добавить квадраты? → дрозофила выигрывает (F) |
| Часть 1 · Математика | `1_math_map.html` | ① Сечение и один шаг ② Градиент и нормаль (флагшток и тень) ③ Гессиан, собственные значения и предел шага ④ Седловая точка (чипсы) ⑤ Якобиан и обратное распространение ⑥ Идти вдоль ограды (множители Лагранжа, теневая цена) | Нулевой наклон — это дно? → дрозофила выигрывает (F) |
| Часть 2 · Лаборатория | `2_experiment_lab.html` | ① Размер батча (гонка трёх шариков) ② Предел скорости обучения ③ Срез нейросети с 4416 весами ④ Эпохи и переобучение | Маленький батч или полный? → условно (C) |
| Часть 3 · Поле стрелок (введение) | `3_arrow_field.html` | Настоящее пространство x, y, z: ① частная производная (термометр) ② градиент (компас, поверхности уровня) ③ дивергенция (коробка-сетка, краска) ④ ротор (флюгер) ⑤ лапласиан (шесть соседей) | Можно ли по виду понять, крутится ли флюгер? → дрозофила выигрывает (F) |

Все семь страниц — один HTML-файл на белом фоне (внешний запрос — только шрифт). 3D нарисован на Canvas 2D; можно тянуть мышью или крутить кнопками вида и стрелками. Внизу страницы — указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Язык

Эта серия доступна в оригинале на корейском и в шести иностранных версиях.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется его версия. Если вы зашли по адресу перевода, страница откроется как есть.
- Можно добавить `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права

- Четыре инфографики matharium (геометрия поверхности «чипсы», векторные операторы дифференцирования, оператор набла — основа части 3, градиент·якобиан·гессиан), видео matheorems (якобиан и нормаль графа поверхности), Machine Learning from Scratch эпизоды 39 и 43 (Facebook Reels) — материалы, предоставленные пользователем. Исходные рисунки, видео и код в репозиторий не включены; все 3D-карты и графики нарисованы заново.
- Цифры из описаний эпизодов 39 и 43 проверены запуском кода из видео (сверка в блоке проверки части 2). Эксперименты на странице — новый код с теми же идеями, поэтому цифры немного отличаются.
- Статьи: Dauphin и др. (2014), Li и др. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal и др. (2017), He и др. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Вводная серия: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894), HET website, материалы по истории анализа (Il Giardino di Archimede, Wikipedia).
- Адреса и даты исходных публикаций инфографик и видео, предоставленных пользователем, пока не получены, поэтому указано «не подтверждено».
- Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ahn Sangsun.

## Папка

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Пересборка: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Основные числа (пояснительная модель, фиксированное зерно)

| Эксперимент | Значение |
|---|---|
| Дно чаши одного нейрона (w, b), ошибка | (2.00, 1.01), 1.037 |
| Собственные значения гессиана · предел скорости обучения 2/λmax | 1.99 · 5.99 · 0.334 |
| Ошибка после просмотра 1000 карточек: полный батч / батч 10 | 8.020 / 1.068 |
| Ошибка после 100 шагов: полный батч / батч 100 / батч 10 | 1.037 / 1.039 / 1.068 |
| Ошибка в точке остановки у седла: дрозофила / АбаБот | 0.000 / 1.000 |
| Ошибка на валидации нейросети (4·64·64·1, 4416 весов) за 20 эпох: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Переобучение (40 примеров для обучения): эпоха минимума проверки · после 1 500 эпох обучение / проверка | 5 · 0.0002 / 0.243 |

## Обложки

У всех трёх страниц есть обложки (`img/`, WebP 1600·960). Исходные PNG лежат в `img/src/`, описание промптов — в `COVER_PROMPTS_optimization_3d_map.md`.

## Изменения

- v2.8 (2026-11-22): в главах 1–3 добавлен «Угол ИИ — можно ли верить этому ответу?» (после поединка, перед итогами; в оглавлении вверху — «ИИ-суждение»). Один ответ ИИ, оформленный для объяснения, содержит три ложных утверждения → сначала свой вывод → в раскрывающемся блоке вердикт Доктора и числа-обоснования. Глава 1: шаг 0.5 (предел 2 ÷ 5.99 ≈ 0.334, множитель около −2.0), нулевой наклон = дно?, отрицательные собственные значения. Глава 2: выбор последней модели только по ошибке на обучении (ранняя остановка), «большой батч всегда лучше?», «обычно 0.1». Глава 3: спираль (y, x, 0), расходимость Сэма 1? (на самом деле 3), наклон цилиндра по углу без изменений? (делится на расстояние).
- v2.7 (2026-11-22): вторая волна расширения в главах 1–3 — по замечанию «формул много» принцип «сначала словами, потом числом, формулы в раскрывающемся блоке». ① Формулы в главах 1 и 3 (①–⑥) переписаны словами, исходные формулы убраны в «Если нужны формулы (можно пропустить)» (глава 1 ②: касательная и внешнее произведение, ③: симметрия гессиана и Ньютон, ④: гиперболический параболоид, ⑤: якобиан, ⑥: условие Лагранжа и теневая цена, поединок рельефа / глава 3 ⑥: три системы координат для градиента и т.д.). ② 12 оранжевых блоков «Ассистент спросит за тех, кто не любит формулы» (глава 1 ①–⑥, глава 3 ①, ③, ④, ⑤, ⑥): вопрос ассистента → сначала словами → раздел школьной математики → «Попробуем на числах» (нумерованные шаги) → таблица частей формулы (раскрывается) → итог ассистента. Все числа пересчитаны: шаги 0.25, 0.75, 1.1 с множителями 0.5, −0.5, −1.2; x + y на окружности максимум 1.414, λ 0.707; коробка Сэма 0.024 ÷ 0.008 = 3. ③ Повторение за 30 секунд (наклон и частные производные в главе 1, ∇ и ∂ в главе 3), в трёх строках главы 2 добавлено «формулы знать не обязательно». ④ Названия экспериментальных меток переведены на понятный язык («∂f/∂u» → «наклон по u», «λ₁» → «кривизна 1 (λ₁)», «6 × (среднее − центр) ÷ h² ≈ ∇²f» → «значение по среднему соседей»), в таблице ∇ и тегах главы 3 название идёт первым. ⑤ Межстрочный интервал 1.8. Число вопросов в викторине и узлов индекса знаний не изменилось.
- v2.6 (2026-11-22): учтены замечания персоны по 1–5 — ② в таблице итогов сначала «словами», формулы после; перед мини-игрой, Σ в эпилоге и уравнением Эйлера–Лагранжа добавлена фраза простыми словами; в 5.4 пояснение выпуклости, в 4.2 разбор линий равного объёма и равных издержек; блок «Почему выбираем этот метод» на телефоне (до 760px) свёрнут по умолчанию; два рабочих блока (① 3.3 работа в межсезонье, ② 4.2 смета с заданным объёмом поставки). ⓪ Добавлена обложка в стиле пиксель-арт fs_cover_00 (подпись в облачке «каждый раз в какую сторону поворачиваем?» — текст в HTML).
- v2.5 (2026-11-22): Первые шаги ⓪ (v1.2) · ① (v1.6) · ② (v1.4) получили расширение «Лаборатория» (ai-lab-extend): после заголовка добавлен блок «Для тех, кто здесь впервые — три строки об этой странице» (что это, зачем и для какой работы, плюс расшифровка сокращений и знаков), в 20 шагах с формулами добавлены «Зачем нужен этот метод» и «Ассистент, которому трудно даются формулы, спрашивает сам» (школьный раздел математики, таблица частей формулы, проверенные численные примеры), а также 20 диалогов по шагам (включая уточняющий вопрос Доктора, проверяющий поспешный вывод АбаБота). Тексты собраны в `build/extend_data.py` → `build/extend.json` и вставляются `build.js`. По всей серии слова для разделов заменены на «шаг», «место», «пункт» (включая текст модуля указателя знаний kgx.js), «пробиваясь снизу вверх» → «поднимаясь снизу и переваливая наверх». В ссылке внизу ② название изменено на «А вы любите производные?».
- v2.4 (2026-11-19): Первые шаги ⓪ (v1.1) и ① — учтены замечания персоны-оценщика: в ⓪ величина числа параметров исправлена на «сотни миллиардов и более», строка вычисления 0.2 переписана словами («увеличиваем w / уменьшаем w»), формула ∂ свёрнута в «Посмотреть формулу»; добавлены пояснения о скорости обучения, кросс-энтропии, сдвиге распределения и ложной тревоге; в табеле 0.3 — строка ложной тревоги и фраза «точность, выбранная по валидации, оптимистична»; добавлена полоска с персонажами; подпись к рисунку больше не зависит от раскладки. ① (v1.5) — в начале краткое резюме ⓪. LECTURE_GUIDE переписан как 3 занятия по вводному курсу (план занятий ⓪ и таблица ответов на викторину), добавлена инструкция к обложке fs_cover_00.
- v2.3 (2026-11-18): Вводную часть 0 (0.1–0.4) первого шага ① вынесли в новую вступительную часть **⓪ Оптимизация в моделях искусственного интеллекта** (`first_step_0.html`, `build/p6.src.html`, указатель знаний kg_6, refs_6, meta_6). ① (v1.4) переименован в «А вы любите производные?» и начинается с пролога; ② переименован в «От завода до искусственного интеллекта». Название серии: «Первые шаги оптимизации». В оглавление добавлена карточка ⓪ (предпросмотр карты ошибок обучения и траектории, прогулка).
- v2.1 (2026-11-18): В пункт 5.1 первого шага ② добавлена мини-игра «Одним шагом заведи мяч на дно чаши»: θ ← θ − η∇L в четырёх вариантах. 1 Круглая чаша (L = w₁² + w₂², 10 шагов, расстояние (1 − 2η) раз — при η = 0.5 сразу, при η > 1 выпрыгивает). 2 Вытянутая чаша (0.5w₁² + 4w₂², 25 шагов: крутая ось задаёт η < 0.25, пологая определяет число шагов, рекорд 14). 3 Туман (та же чаша, но скрыты контуры и дно, видны только стрелка −∇L под ногами и потеря, η можно менять на ходу). 4 Шар с инерцией (0.5w₁² + 12.5w₂², 20 шагов; при β = 0 невозможно, при η = 0.06, β = 0.7 — 11 шагов). Три звезды на уровень (до 12, сохраняются в браузере), после каждого результата — пояснения Рауля, Моа и Доктора, каждый шаг записывается формулой. Вопрос викторины (крутая ось задаёт предел шага), проверка code/check_game51.js, в LECTURE_GUIDE обновлена таблица ответов.
- v2.0 (2026-11-18): В части 3 (v1.2) добавлен пункт ⑥ «Криволинейные координаты сами меняются — ∇ на цилиндре и сфере». Это самый сложный уровень серии, «адский», Рауль на рисунке E21 с водопадом слёз (img/diff_haru_5.webp). 3D-эксперимент: при переключении декартовых, цилиндрических и сферических координат стрелка ∇V остаётся на месте (отклонение 0°), меняются только базисные векторы и компоненты; стрелка, в которой забыли масштабный множитель (оранжевый пунктир), отклоняется на угол. Эксперимент с длиной дуги r·Δθ, множители (1, r, 1) и (1, r, r sin θ), предупреждение о нотации (θ — азимут у цилиндра, полярный угол у сферы, в разных книгах θ и φ меняются местами), допущение r = 0, sin θ = 0, связь с масштабированием признаков и естественным градиентом, два вопроса викторины, источник [6] @matheorems (только композиция, рисунки новые). В оглавлении на карточке части 3 добавлен значок «адский», в описании сложности — строка про адский уровень. В code/check_numbers3.js добавлена проверка ⑥.
- v1.9 (2026-11-16): В части 1 (v1.5) добавлен пункт ⑥ «Идти вдоль ограды — множители Лагранжа». На 3D-поверхности показана кривая ограничения в форме окружности (красным) и оптимальная точка, на контурной карте сверху — эксперимент с углом между ∇f и ∇g (неровный участок / пример f = x + y), два кандидата (максимум и минимум) и допущение ∇g ≠ 0, система из n + 1 уравнения, λ = теневая цена (при расширении ограды df*/dc = λ), предупреждение о нотации (отличать от собственного значения λ в ③), два вопроса викторины, источник [19] matharium «Lagrange Multipliers» (только композиция, рисунки новые). В первых шагах ② в пп. 4.2 и 5.4 добавлен мост к ⑥ части 1. В code/check_numbers.js добавлена проверка ⑥.
- v1.8.2 (2026-11-16): Превью карточек ① и ② в первых шагах заменены на такие же 3D-карты, как в частях 1–3: ① — касательная к холму и вершина с нулевым наклоном; ② — сечения четырёх станков на поверхности выпуска Q = 2√(LK), при L = 16 рабочих.
- v1.8.1 (2026-11-16): Переназначены значки сложности — часть 1 «Спуск» (чаша), часть 2 «Восхождение», часть 3 «Скалолазание» (чем больше номер части, тем сложнее). Надпись «Вводный» на карточке части 3 удалена.
- v1.8 (2026-11-16): Название первых шагов изменено на «Первые шаги оптимизации — начиная с производных». Первые шаги ① v1.3 — добавлена вводная часть 0: 0.1 Общая картина нейросети и один нейрон (0.2 · 0.5 · 0.43 → 0.608; инфографика взята только как образец порядка, рисунок новый), 0.2 Динамическая панель обучения нейрона, отвечающего за бракованную ячейку батареи (траектория на 3D-карте ошибки, ошибка обучения и валидации, на каждом шаге — градиент и поправка), 0.3 Табель по нескольким показателям (минимум на валидации на 16-м шаге против 300-го — ошибка обучения низкая, но один брак пропущен), 0.4 «Пивотинг» = вернуться и перенастроиться заново (завод B: как есть, с нуля, продолжить с исправлением), три вопроса викторины, источники [10] и [11]. Повторение градиента переименовано в «разминку». В оглавлении на двух карточках первых шагов — превью-рисунки, на всех пяти карточках — значок сложности с мимикой Рауля (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Добавлены градиент, якобиан и гессиан — в части 1 (v1.4) в резюме добавлена таблица сравнения трёх объектов и «нить, связывающая их» (транспонирование и гессиан = якобиан градиента, определённость, обозначения), в ③ — симметрия гессиана (теоремы Клеро и Шварца), гессиан и метод Ньютона с кнопкой «шаг Ньютона» (останавливается и в седловой точке), один вопрос викторины; в ⑤ — JVP и VJP; в блоке ② — предупреждение о нотации ∇² для ∇, источники [14]–[18]. В части 3 (v1.1) — предупреждение о обозначении лапласиана, в первых шагах ② (v1.2) — мост от 5.3 к гессиану. В указатель знаний добавлено 6 утверждений, исправлено неверное имя автора в источнике (Wikipedia).
- v1.6.3 (2026-11-16): Карточка ahnboat.xyz теперь открывает оглавление (index.html). Первые шаги ① v1.2 — после пункта 3.1 добавлена сцена «Продали много, почему прибыль упала?» (Сия, Моа, Рауль → АбаБот: «Надо выбрать, какой выпуск даёт самую большую прибыль!»), в 3.1 добавлено объяснение «если затраты растут быстрее выручки, прибыль падает», а сражение переформулировано как «откроем ли завод в день, когда он работает в убыток?» (точка остановки производства), чтобы оно связывалось с открытием АбаБота.
- v1.6.2 (2026-11-16): Учтены замечания персоны-оценщика для первых шагов ① и ② (обе страницы v1.1): в эпилоге «уравнение Эйлера» исправлено на уравнение Эйлера–Лагранжа вариационного исчисления и принцип максимума для оптимального управления, добавлено пояснение о трёх разных «Эйлерах»; в 5.1 исправлены формулировки для скорости обучения 0.95 и 0.5; в 5.4 явно указана пара λ и радиус ограды c; в 4.4 градиентный спуск = скольжение без инерции; в 5.1 причина изменена на «нет формулы, которая сразу даёт решение для нулевого градиента»; в 5.3 доработано предложение о нелинейности; в ① 1684 год везде заменён на «первое издание»; в 1.2 явно указано h = 1 для секущей; в ползунках и таблицах сражений добавлены единицы (тыс. won, млн won, won); в сражении хлебного завода добавлено объяснение вердикта «оба в убытке».
- v1.3 (2026-11-14): Учтены три обложки (оглавление, часть 1 и часть 2).
- v1.2 (2026-11-14): Применён навык лаборатории v1.14 — цветовые токены раздела 8-2 (белый фон, заливка -soft, цвета персонажей), правила кнопок, сетка канваса и цвета отметок, модуль указателя знаний v1.14, инструкция к обложке в сезонной формулировке v1.14.
- v1.1 (2026-11-14): Учтены замечания персоны-оценщика — белый фон, распределение правильных ответов викторины по позициям, кнопки ракурса 3D и управление стрелками, ползунок точки для якобиана, обобщение «отхода» в седловом сражении на направление собственного вектора с отрицательным собственным значением, усиление источников в блоке генеративного ИИ, пояснение о количестве шагов в числовом резюме части 2, рекомендация порядка чтения для новичков и однострочная интуиция, комментарий о способе подгонки масштаба сечения, сетка карточек на мобильных, блоки практики (момент, Adam, расписания скорости обучения), методичка для преподавателя, скрытие значка на запасной обложке.

## Основные числа части 3 (поясняющая модель)

| Эксперимент | Значение |
|---|---|
| Источник (x, y, z): (вытекает − втекает) ÷ объём в ячейке · формула ∇·F | 3.00 · 3 |
| Ускоряющийся поток (x, 0, 0): стрелки параллельны, но дивергенция ненулевая | 1.00 |
| Вихрь (−y, x, 0): скорость вращения вокруг оси z · ротор | 1.00 · (0, 0, 2) |
| Объём капли краски, через 0.5 с от источника | в 4.48 раза = e^(3 × 0.5) |
| Лапласиан: чаша · купол · седло x² + y² − 2z² | 6 · −6 · 0 |
| Угаданных сражений: Моа (вычисление ротора) · АбаБот (по внешнему виду) | 4/4 · 2/4 |

## Основные числа первых шагов оптимизации (поясняющие примерные значения)

| Эксперимент | Значение |
|---|---|
| ① Хлебный завод (цена 20 тыс. won): оптимальный выпуск · прибыль | 10 штук · 40 тыс. won (при 15 штуках −60 тыс. won) |
| ① Точка остановки производства (минимум AVC) · точка безубыточности (минимум ATC) | 8.75 · 15.85 (тыс. won) |
| ① Сумма прибыли за три дня сражения: Моа (MR = MC + остановка) · АбаБот (MR = MC, всегда открыт) | −36.8 · −49.3 (на 3-й день −60.0 против −72.6) |
| ② Завод (4 станка): число рабочих · выпуск · прибыль | 16 рабочих · 16 т · 400 тыс. won |
| ② Минимальные издержки при 16 т · λ = предельные издержки | 113.14 · 7.07 (совпадает с добавочными издержками на 1 т) |
| ② Ошибка валидации в сражении: линейный член · АбаБот (x₂²) · Моа (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Reja hujjati: `plan/最適化の第一歩_構成案_v3.md`, muqova ko‘rsatmasi: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="vi"></a>

# Cái bát trên hệ trục — tối ưu mô hình qua bản đồ 3D

Đây là bài giải thích của phòng thí nghiệm nhìn tối ưu mô hình trên bản đồ 3D với trọng số là trục tọa độ và sai số là độ cao. Cũng có **“Bước đầu tối ưu”** — ba phần nhập môn cho người mới về đạo hàm (⓪ Tối ưu trong mô hình AI → ① Bạn có thích đạo hàm không? → ② Từ xưởng đến AI). Theo kỹ năng ai-lab-explainer v1.14 (“Phòng thí nghiệm ban ngày”, nền trắng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot cùng thực tập sinh Sia và Moa dẫn dắt.

- Trang: https://adminmrobo.github.io/optimization_3d_map/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Băng “Nếu đạo hàm còn mới với bạn → Bước đầu tối ưu” ở đầu trang và bảng khuôn mặt độ khó (bốn cấp biểu cảm của Haru: đi dạo, dốc lên, leo núi, vách đá), bên dưới là phần 1–3 bát. Sáu thẻ đều có ảnh xem trước và huy hiệu độ khó | — |
| Bước đầu tối ưu ⓪ (mở đầu) | `first_step_0.html` | Tối ưu trong mô hình AI — 0.1 tính một nơ-ron, 0.2 bảng điều khiển học lặp, 0.3 bảng điểm huấn luyện/kiểm định, 0.4 chỉnh lại hướng ở xưởng B (pivot) → nối sang ① bằng “Sửa theo hướng nào thì ai chỉ?” | — |
| Bước đầu tối ưu ① (nhập môn) | `first_step_1.html` | Bạn có thích đạo hàm không? — Lời mở đầu → khởi động (ôn độ dốc) → chương 1 vì sao dùng (biến thiên tức thời, cận biên, độ dốc 0, đạo hàm riêng/toàn phần) → chương 2 lịch sử (dòng thời gian, giới hạn, cách mạng cận biên) → chương 3 xưởng bánh (doanh thu, chi phí, lợi nhuận, MR = MC, điểm ngừng sản xuất) | Nướng càng nhiều thì lãi càng cao? → Ruồi giấm thắng (F) |
| Bước đầu tối ưu ② (nhập môn) | `first_step_2.html` | Chương 4 xưởng (thêm một người, Lagrangian và λ = chi phí cận biên, định lý Euler, phương trình vi phân) → chương 5 AI (hạ gradient và trò chơi nhỏ “thả bóng vào bát”, quy tắc dây chuyền và lan truyền ngược, kỹ thuật đặc trưng phi tuyến vs tương tác, số hạng điều chuẩn) → hậu ký (thời gian và chi phí thuộc phần sản xuất) | Chỉ thêm số hạng bình phương là đủ? → Ruồi giấm thắng (F) |
| Phần 1 Toán | `1_math_map.html` | ① Mặt cắt và một bước ② Gradient và pháp tuyến (cờ và bóng) ③ Hessian, trị riêng và giới hạn bước ④ Điểm yên ngựa (khoai tây chiên) ⑤ Jacobian và lan truyền ngược ⑥ Đi dọc hàng rào (nhân tử Lagrange, giá bóng) | Độ dốc 0 có phải đáy không? → Ruồi giấm thắng (F) |
| Phần 2 Phòng thí nghiệm | `2_experiment_lab.html` | ① Kích thước batch (đua ba quả bóng) ② Giới hạn tốc độ học ③ Mặt cắt mạng nơ-ron 4.416 trọng số ④ Epoch và quá khớp | Batch nhỏ hay batch đầy? → Có điều kiện (C) |
| Phần 3 Cánh đồng mũi tên (nhập môn) | `3_arrow_field.html` | Trong không gian ba trục x·y·z thật: ① đạo hàm riêng (nhiệt kế) ② gradient (la bàn và mặt đẳng trị) ③ phân kỳ (hộp lưới và mực) ④ xoáy (chong chóng) ⑤ Laplacian (sáu nhà hàng xóm) | Nhìn hình dạng có biết chong chóng có quay không? → Ruồi giấm thắng (F) |

Cả bảy trang đều là một file HTML nền trắng (ngoài một phông chữ). 3D vẽ trực tiếp bằng Canvas 2D; kéo hoặc dùng nút góc nhìn và phím mũi tên để xoay. Cuối trang có chỉ mục tri thức (`#kg`) và gói xuất ontology/thư mục (`#export`).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền

- Bốn infographic matharium (hình học yên khoai tây chiên bề mặt cong, toán tử đạo hàm vector, toán tử nabla (Del) — nền của phần 3, gradient–Jacobian–Hessian), video matheorems (Jacobian và pháp tuyến của mặt đồ thị), Machine Learning from Scratch tập 39 và 43 (Facebook Reels) — là tài liệu do người dùng cung cấp. Không đưa hình, video hay mã gốc vào kho này; 3D và đồ thị đều vẽ lại mới.
- Các con số trong phần mô tả tập 39 và 43 được xác nhận bằng cách chạy lại đúng mã trong video (hộp kiểm chứng phần 2). Thí nghiệm trên trang là mã viết lại theo cùng ý tưởng nên số hơi khác.
- Bài báo: Dauphin và cộng sự (2014), Li và cộng sự (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal và cộng sự (2017), He và cộng sự (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Bước đầu: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) và trang HET, tài liệu lịch sử giải tích (Il Giardino di Archimede, Wikipedia).
- Địa chỉ và ngày đăng gốc của các tài liệu do người dùng cung cấp (infographic, video) chưa nhận được nên ghi là “chưa xác minh”.
- Tên nhân vật, thiết lập và hình ảnh thuộc về tác giả Ahn Sangsun, không được dùng nếu không có sự cho phép.

## Thư mục

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Tạo lại: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Các số liệu chính (mô hình minh họa, hạt giống cố định)

| Thí nghiệm | Giá trị |
|---|---|
| Đáy bát của một nơ-ron (w, b), sai số | (2.00, 1.01), 1.037 |
| Trị riêng Hessian · giới hạn tốc độ học 2/λmax | 1.99 · 5.99 · 0.334 |
| Sai số sau 1.000 thẻ: batch đầy / batch 10 | 8.020 / 1.068 |
| Sai số sau 100 bước: batch đầy / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Sai số nơi dừng ở điểm yên ngựa: Ruồi giấm / AbaBot | 0.000 / 1.000 |
| Sai số kiểm định mạng nơ-ron (4·64·64·1, 4.416 trọng số) sau 20 epoch: η 0,00001 / 0,1 / 10 | 0.261 / 0.0083 / 0.393 |
| Quá khớp (40 dữ liệu huấn luyện): epoch có sai số kiểm định thấp nhất · huấn luyện / kiểm định sau 1,500 epoch | 5 · 0.0002 / 0.243 |

## Ảnh bìa

Cả ba trang đều có ảnh bìa (`img/`, WebP 1600·960). Ảnh PNG gốc nằm trong `img/src/`, và chỉ dẫn là `COVER_PROMPTS_optimization_3d_map.md`.

## Nội dung đã sửa

- v2.8 (2026-11-22): Thêm "Góc phán đoán AI — có thể tin nguyên câu trả lời này không?" vào bát 1~3 (sau phần đối đầu, trước phần tóm tắt, mục "Phán đoán AI" trong mục lục đầu trang). Một câu trả lời AI mô phỏng chứa ba khẳng định sai → tự phán đoán trước → phán quyết của tiến sĩ và số liệu trong hộp gập. Phần 1: tốc độ học 0.5 (giới hạn 2 ÷ 5.99 ≈ 0.334, hệ số khoảng −2.0)·gradient 0 = đáy?·trị riêng âm. Phần 2: chọn mô hình chỉ bằng sai số huấn luyện (dừng sớm)·batch lớn luôn tốt?·"thường là 0.1". Phần 3: trường (y, x, 0) hình chong chóng·phân kỳ của nguồn là 1? (thực tế 3)·độ dốc theo góc trụ giữ nguyên? (chia cho quãng đường).
- v2.7 (2026-11-22): Áp dụng đợt mở rộng lab thứ 2 cho Bát 1~3 — theo ý kiến rằng có quá nhiều công thức, nên làm theo nguyên tắc "nói bằng lời trước, cho một lần bằng số, phần công thức thì gấp lại". ① Đã viết lại câu chứa công thức trong Bát 1 ②~⑥ và Bát 3 ①~⑥ thành lời; công thức gốc đưa vào hộp gấp có nhãn 「Nếu xem bằng công thức (không biết cũng được)」 (Bát 1 ②: giải thích tiếp tuyến và tích ngoài; ③: đối xứng Hessian và Newton; ④: mặt parabol hypebol; ⑤: Jacobian; ⑥: điều kiện Lagrange và giá bóng; Địa hình đối đầu / Bát 3 ⑥: gradient trong ba hệ tọa độ, v.v.). ② Đã thêm 12 hộp màu cam 「Trợ lý không giỏi toán công thức sẽ hỏi thay bạn」 (Bát 1 ①~⑥, Bát 3 ①·③·④·⑤·⑥) — câu hỏi của trợ lý → nói bằng lời trước → đơn vị toán ở trường → thử làm một lần bằng số (các bước đánh số) → bảng mảnh công thức (gấp) → trợ lý tóm tắt. Mọi con số đã được tính lại để kiểm tra (ví dụ: bước 0.25·0.75·1.1 có hệ số 0.5·−0.5·−1.2; giá trị x + y lớn nhất trên đường tròn 1.414, λ 0.707; hộp mẫu 0.024 ÷ 0.008 = 3). ③ Thêm 「Ôn tập 30 giây」 (Bát 1 về độ dốc và đạo hàm riêng, Bát 3 về ∇ và ∂); hộp 3 dòng của Bát 2 ghi thêm 「không cần biết công thức cũng được」. ④ Đổi tên ký hiệu thí nghiệm sang tiếng Việt: "∂f/∂u" → "độ dốc theo u", "λ₁" → "độ cong 1 (λ₁)", "6 × (trung bình − giữa) ÷ h² ≈ ∇²f" → "giá trị tính từ trung bình các điểm lân cận"; bảng ∇ và nhãn Bát 3 đưa tên lên trước. ⑤ Giãn dòng 1.8. Số câu đố và số nút trong chỉ mục tri thức giữ nguyên.
- v2.6 (2026-11-22): Phản hồi kiểm tra persona bổ sung nhiệm vụ 1–5 — ② đưa bảng tóm tắt “nói bằng lời” lên trước, công thức xuống sau; thêm một dòng lời trước luật trò chơi nhỏ, Σ hậu ký và Euler–Lagrange; giải thích 5.4 lồi, 4.2 đường đẳng lượng/đẳng phí; hộp “Vì sao dùng phương pháp này” mở ở trạng thái thu gọn trên điện thoại (≤760px); 2 hộp nghiệp vụ (① 3.3 vận hành dây chuyền mùa thấp điểm, ② 4.2 báo giá có sản lượng giao cố định). ⓪ Áp dụng bìa pixel fs_cover_00 (bong bóng “Mỗi lần sửa theo hướng nào?” là chữ HTML).
- v2.5 (2026-11-22): Mở rộng Bước đầu tiên ⓪(v1.2)·①(v1.6)·②(v1.4) bằng phần mở rộng phòng thí nghiệm (ai-lab-extend) — sau phần đầu có "Dành cho người mới — 3 dòng cho trang này" (nội dung·lý do·ứng dụng + giải thích viết tắt và ký hiệu), 20 bước có công thức có "Vì sao dùng phương pháp này" và "Trợ lý ngại toán sẽ hỏi thay bạn" (đơn vị toán phổ thông, bảng mảnh công thức, ví dụ số đã kiểm tra lại), và 20 đoạn hội thoại theo bước (có câu hỏi của Tiến sĩ kiểm tra kết luận vội vàng của AbaBot). Đưa lời thoại vào `build/extend_data.py` → `build/extend.json` và `build.js` chèn vào. Trong toàn bộ loạt, thay từ chỉ đơn vị phân mục và cách nói thang bậc bằng bước·vị trí·mục (kể cả văn bản mô-đun chỉ mục tri thức kgx.js), "đâm xuyên từ dưới lên" → "đi lên từ dưới và vượt qua". Đổi tên liên kết dưới ② thành "Hả… bạn có thích đạo hàm không?".
- v2.4 (2026-11-19): Bước đầu tiên ⓪(v1.1)·①(v1.5) phản ánh đánh giá persona — ⓪ sửa quy mô tham số thành "hàng trăm tỷ trở lên", đổi dòng tính 0.2 thành lời ("tăng/giảm w") và gập công thức ∂ vào "xem công thức", giải thích tốc độ học, cross-entropy, dịch chuyển phân phối và báo động giả, thêm dòng báo động giả vào bảng điểm 0.3 cùng một dòng "điểm chọn theo xác thực thường lạc quan", dải nhân vật, tiêu đề hình không phụ thuộc bố cục. ①(v1.5) thêm một dòng tóm tắt ⓪ ở đầu. Đưa LECTURE_GUIDE thành 3 tiết nhập môn (bảng tiết ⓪·bảng đáp án quiz), thêm chỉ dẫn bìa fs_cover_00 cho ⓪.
- v2.3 (2026-11-18): Tách 0 chương mở đầu (0.1~0.4) của ① Bước đầu tiên khỏi bài và lập **⓪ Tối ưu hóa trong mô hình trí tuệ nhân tạo** (`first_step_0.html`, `build/p6.src.html`, chỉ mục tri thức kg_6·refs_6·meta_6). ①(v1.4) đổi tiêu đề thành "Hả… bạn có thích đạo hàm không?" và bắt đầu từ phần mở đầu, ② đổi tiêu đề thành "Từ nhà máy đến trí tuệ nhân tạo". Tên loạt là "Bước đầu tiên tối ưu hóa". Thêm thẻ ⓪ vào mục lục (xem trước bản đồ sai số huấn luyện và đường học, dạo chơi).
- v2.1 (2026-11-18): Thêm trò chơi nhỏ "Đưa quả bóng vào đáy bát bằng một bước" vào mục 5.1 của ② — cấu trúc 4 phần với θ ← θ − η∇L: 1 Bát tròn (L = w₁² + w₂², 10 bước, khoảng cách (1 − 2η) lần — η = 0.5 thì một bước, η > 1 thì bật ra ngoài), 2 Bát dài (0.5w₁² + 4w₂², 25 bước, trục dốc quyết định η < 0.25 và trục thoải quyết định số bước, tối đa 14 bước), 3 Sương mù (cùng bát nhưng ẩn bát và lỗ, chỉ hiện mũi tên −∇L dưới chân và mất mát, có thể đổi η giữa chừng), 4 Quả bóng có đà (0.5w₁² + 12.5w₂², 20 bước, β = 0 thì không thể, η = 0.06·β = 0.7 thì 11 bước). Ba cấp sao (tối đa 12 sao, lưu trong trình duyệt), mỗi lần phán đoán có giải thích của Haru·Moa·Tiến sĩ, mỗi bước ghi lại công thức. Thêm 1 câu quiz (trục dốc quyết định giới hạn bước), kiểm tra bằng code/check_game51.js, cập nhật bảng đáp án LECTURE_GUIDE.
- v2.0 (2026-11-18): Thêm ⑥ "Tọa độ tự uốn — ∇ trên hình trụ·mặt cầu" vào Tập 3(v1.2), bài khó nhất loạt "Hell Gate" với E21 Haru thác nước đẫm nước mắt (img/diff_haru_5.webp). Thí nghiệm 3D — đổi giữa Descartes·trụ·cầu mà mũi tên ∇V vẫn y nguyên (chênh 0°), chỉ có vectơ đơn vị và thành phần thay đổi, mũi tên bỏ quên hệ số (nét đứt cam) lệch góc. Thí nghiệm độ dài cung r·Δθ, hệ số (1, r, 1)·(1, r, r sin θ), lưu ý ký hiệu (θ: hình trụ là góc phương vị, hình cầu là góc cực, mỗi sách đổi θ·φ), giả định r = 0·sin θ = 0, liên hệ với chuẩn hóa đặc trưng·gradient tự nhiên, 2 câu quiz, nguồn [6] @matheorems (chỉ tham khảo cấu trúc, vẽ mới). Mục lục: thẻ Tập 3 có huy hiệu Hell Gate, mô tả độ khó có một dòng Hell Gate. Thêm kiểm tra ⑥ vào code/check_numbers3.js.
- v1.9 (2026-11-16): Thêm ⑥ "Đi dọc hàng rào — nhân tử Lagrange" vào Tập 1(v1.5) — đường cong ràng buộc hình tròn (đỏ) và điểm tối ưu trên mặt cong 3D, thí nghiệm góc giữa ∇f·∇g trên đường đồng mức nhìn từ trên (đất cong / ví dụ f = x + y), hai ứng viên (cực đại·cực tiểu) và giả định ∇g ≠ 0, hệ n + 1 phương trình, thí nghiệm λ = giá bóng (nới hàng rào thì df*/dc = λ), lưu ý ký hiệu (phân biệt với trị riêng λ ở ③), 2 câu quiz, nguồn [19] matharium "Lagrange Multipliers" (chỉ tham khảo cấu trúc, vẽ mới). Bắc cầu từ ② 4.2·5.4 đến ⑥ Tập 1. Thêm kiểm tra ⑥ vào code/check_numbers.js.
- v1.8.2 (2026-11-16): Thay ảnh xem trước thẻ ①·② Bước đầu tiên bằng bản đồ 3D giống Tập 1~3 — ① tiếp tuyến trên mặt đồi và đỉnh có độ dốc 0, ② bốn máy cắt ngang mặt sản lượng Q = 2√(LK) với L = 16 người.
- v1.8.1 (2026-11-16): Gán lại huy hiệu độ khó — Tập 1 bát là Dốc xuống, Tập 2 là Leo núi, Tập 3 là Vách đá (số tập càng lớn càng khó). Xóa chữ "Nhập môn" trên thẻ Tập 3.
- v1.8 (2026-11-16): Đổi tên Bước đầu tiên thành "Tối ưu hóa — Bắt đầu từ đạo hàm". Bước đầu tiên ① v1.3 — thêm chương mở đầu 0: 0.1 bức tranh lớn về mạng nơ-ron và một nơ-ron (0.2·0.5·0.43 → 0.608, lấy thứ tự từ infographic nhưng vẽ mới), 0.2 bảng điều khiển học lặp của nơ-ron pin lỗi (đường đi trên bản đồ sai số 3D, sai số huấn luyện·xác thực, độ dốc và lượng sửa mỗi bước), 0.3 bảng điểm nhiều mặt (điểm xác thực thấp nhất ở 16 bước vs 300 bước — sai số huấn luyện thấp nhưng bỏ sót 1 pin lỗi), 0.4 Pivoting = quay lại chỉnh đốn (nhà máy B: giữ nguyên·làm lại từ đầu·sửa tiếp), 3 câu quiz, nguồn [10]·[11]. Ôn tập độ dốc thành "khởi động". Mục lục: hai thẻ Bước đầu tiên có ảnh xem trước, cả năm thẻ có huy hiệu độ khó với biểu cảm Haru (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Phản ánh gradient·Jacobian·Hessian — tổng kết Tập 1(v1.4) có bảng so sánh ba khái niệm và "dòng nối ba khái niệm" (chuyển vị·Hessian = Jacobian của gradient·phân loại xác định dấu·ký hiệu), ③ đối xứng Hessian (Clairaut·Schwarz) và Hesse với tiêu chuẩn Sylvester·phương pháp Newton và nút "Một bước Newton" (dừng cả trên yên ngựa)·1 câu quiz, ⑤ JVP·VJP, lưu ý ký hiệu ∇² trong hộp ∇ ở ②, nguồn [14]~[18]. Lưu ý ký hiệu cho chỗ Laplacian ở Tập 3(v1.1), Bước đầu tiên ②(v1.2) 5.3 làm cầu nối đến Hessian. Thêm 6 chủ đề vào chỉ mục tri thức, sửa tên tác giả nguồn bị lỗi (Wikipedia).
- v1.6.3 (2026-11-16): Thẻ ahnboat.xyz mở ra mục lục (index.html). Bước đầu tiên ① v1.2 — sau 3.1 thêm cảnh "Bán nhiều mà sao tiền lãi lại giảm?" (Sia·Moa·Haru → AbaBot "Phải chọn số lượng nào lãi nhiều nhất đây!"), 3.1 thêm giải thích "nếu chi phí tăng nhanh hơn doanh thu thì lợi nhuận giảm", đổi phần đối đầu thành "Ngày lỗ có nên vẫn mở cửa không?" (điểm ngừng sản xuất) để nối với nhận thức của AbaBot.
- v1.6.2 (2026-11-16): Phản ánh đánh giá persona cho Bước đầu tiên ①·② (v1.1 mỗi trang) — sửa "phương trình Euler" trong phần kết thành phương trình Euler–Lagrange của phép biến phân·nguyên lý cực đại của điều khiển tối ưu, thêm chú thích phân biệt "ba lần Euler", sửa lời phán đoán tốc độ học 0.95·0.5 ở 5.1, ghi rõ cặp λ và bán kính hàng rào c ở 5.4, 4.4 làm rõ gradient descent = trượt không quán tính, 5.1 sửa lý do thành "không có công thức giải đạo hàm bằng 0 một lần", làm rõ câu phi tuyến ở 5.3, ① thống nhất 1684 là "lần xuất bản đầu", ghi h = 1 cho cát tuyến ở 1.2, ghi đơn vị cho thanh trượt và bảng đối đầu (nghìn won·vạn won·won), giải thích phán đoán "cả hai đều lỗ" của đối đầu nhà máy bánh.
- v1.3 (2026-11-14): Phản ánh ba hình bìa (mục lục·Tập 1·Tập 2).
- v1.2 (2026-11-14): Áp dụng kỹ năng phòng thí nghiệm v1.14 — mã màu 8-2 (nền trắng·nền -soft·màu nhân vật), quy tắc nút, lưới canvas và màu con dấu, bản mô-đun chỉ mục tri thức v1.14, chỉ dẫn bìa đổi thành câu mùa v1.14.
- v1.1 (2026-11-14): Phản ánh đánh giá persona — nền trắng, phân tán vị trí đáp án quiz, nút góc nhìn 3D và phím mũi tên, thanh trượt điểm Jacobian, khái quát hóa việc né theo hướng vectơ riêng âm cho đối đầu yên ngựa, bổ sung nguồn cho hộp AI tạo sinh, ghi số bước trong tóm tắt số của Tập 2, hướng dẫn thứ tự cho người mới·trực giác một dòng, chú thích cách khớp kích thước tiết diện, lưới thẻ di động, hộp thực hành (momentum·Adam·lịch tốc độ học), hướng dẫn giảng viên, ẩn huy hiệu bìa thay thế.

## Số liệu chính Tập 3 (mô hình minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| Mẫu (x, y, z): tính hộp (ra − vào) ÷ thể tích · công thức ∇·F | 3.00 · 3 |
| Dòng nhanh dần (x, 0, 0): mũi tên song song nhưng vẫn phân kỳ | 1.00 |
| Xoáy (−y, x, 0): tốc độ cánh quạt trục z · độ xoáy | 1.00 · (0, 0, 2) |
| Thể tích hộp mực, 0.5 giây sau nguồn | 4.48 lần = e^(3 × 0.5) |
| Laplacian: bát · vòm · yên ngựa x² + y² − 2z² | 6 · −6 · 0 |
| Số đáp án đúng đối đầu: ruồi giấm (tính độ xoáy) · AbaBot (nhìn hình dạng) | 4/4 · 2/4 |

## Số liệu chính Bước đầu tiên tối ưu hóa (ví dụ minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| ① Nhà máy bánh (giá 20 nghìn won): sản lượng tối ưu · lợi nhuận | 10 mẻ · 40,000 won (15 mẻ thì −60,000 won) |
| ① Điểm ngừng sản xuất (AVC thấp nhất) · điểm hòa vốn (ATC thấp nhất) | 8.75 · 15.85 (nghìn won) |
| ① Tổng lợi nhuận ba ngày đối đầu: ruồi giấm (MR = MC + ngừng) · AbaBot (MR = MC, luôn mở) | −36.8 · −49.3 (ngày 3: −60.0 vs −72.6) |
| ② Nhà máy (4 máy): số người · sản lượng · lợi nhuận | 16 người · 16 tấn · 400,000 won |
| ② Chi phí tối thiểu cho 16 tấn · λ = chi phí biên | 113.14 · 7.07 (khớp với chi phí thêm 1 tấn) |
| ② Sai số xác thực đối đầu: số hạng bậc nhất · AbaBot (x₂²) · ruồi giấm (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Reja hujjati: `plan/最適化の第一歩_構成案_v3.md`, muqova ko‘rsatmasi: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Чаша на осях координат — оптимизация модели на 3D-карте

Комментарии лаборатории: оптимизация модели на 3D-карте, где веса — оси, а ошибка — высота. Есть также вводная серия **«Первый шаг к оптимизации»** для тех, кто впервые видит производные: ⓪ Оптимизация в моделях ИИ → ① А вы любите производные? → ② От фабрики до ИИ. Следует стилю ai-lab-explainer v1.14 («дневная лаборатория», белый фон). Ведут доктор, помощник Хару, исследователь-дрозофила, АбаБот и стажёры Сия и Моа.

- Сайт: https://adminmrobo.github.io/optimization_3d_map/index.ru.html
- Автор: Ан Санъсун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Сверху полоса «Впервые с производными? → Первый шаг к оптимизации» и значки сложности (лица Хару в четырёх степенях: прогулка, подъём, восхождение, скалолазание), ниже части 1–3 с карточками. Все шесть карточек имеют превью и значок сложности. | — |
| Первый шаг ⓪ (введение) | `first_step_0.html` | Оптимизация в моделях ИИ — 0.1 расчёт одного нейрона, 0.2 панель повторного обучения, 0.3 табель обучения и проверки, 0.4 перенастройка на фабрике B → «Как понять, куда исправлять?» ведёт к ① | — |
| Первый шаг ① (введение) | `first_step_1.html` | А вы любите производные? — пролог → разминка (повторение наклона) → глава 1 зачем (мгновенное изменение, предел, нулевой наклон, частная/полная производная) → глава 2 история (хронология, предел, предельная революция) → глава 3 хлебная фабрика (выручка, издержки, прибыль, MR = MC, точка остановки) | Чем больше печь, тем выгоднее? → дрозофила выигрывает (F) |
| Первый шаг ② (введение) | `first_step_2.html` | Глава 4 фабрика (ещё один работник, лагранжиан и λ = предельные издержки, теорема Эйлера, дифференциальные уравнения) → глава 5 ИИ (градиентный спуск и мини-игра «шарик в чашу», цепное правило и обратное распространение, конструирование признаков, регуляризация) → эпилог (время и издержки — в серии о производстве) | Достаточно ли добавить квадраты? → дрозофила выигрывает (F) |
| Часть 1 · Математика | `1_math_map.html` | ① Сечение и один шаг ② Градиент и нормаль (флагшток и тень) ③ Гессиан, собственные значения и предел шага ④ Седловая точка (чипсы) ⑤ Якобиан и обратное распространение ⑥ Идти вдоль ограды (множители Лагранжа, теневая цена) | Нулевой наклон — это дно? → дрозофила выигрывает (F) |
| Часть 2 · Лаборатория | `2_experiment_lab.html` | ① Размер батча (гонка трёх шариков) ② Предел скорости обучения ③ Срез нейросети с 4416 весами ④ Эпохи и переобучение | Маленький батч или полный? → условно (C) |
| Часть 3 · Поле стрелок (введение) | `3_arrow_field.html` | Настоящее пространство x, y, z: ① частная производная (термометр) ② градиент (компас, поверхности уровня) ③ дивергенция (коробка-сетка, краска) ④ ротор (флюгер) ⑤ лапласиан (шесть соседей) | Можно ли по виду понять, крутится ли флюгер? → дрозофила выигрывает (F) |

Все семь страниц — один HTML-файл на белом фоне (внешний запрос — только шрифт). 3D нарисован на Canvas 2D; можно тянуть мышью или крутить кнопками вида и стрелками. Внизу страницы — указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Язык

Эта серия доступна в оригинале на корейском и в шести иностранных версиях.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется его версия. Если вы зашли по адресу перевода, страница откроется как есть.
- Можно добавить `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права

- Четыре инфографики matharium (геометрия поверхности «чипсы», векторные операторы дифференцирования, оператор набла — основа части 3, градиент·якобиан·гессиан), видео matheorems (якобиан и нормаль графа поверхности), Machine Learning from Scratch эпизоды 39 и 43 (Facebook Reels) — материалы, предоставленные пользователем. Исходные рисунки, видео и код в репозиторий не включены; все 3D-карты и графики нарисованы заново.
- Цифры из описаний эпизодов 39 и 43 проверены запуском кода из видео (сверка в блоке проверки части 2). Эксперименты на странице — новый код с теми же идеями, поэтому цифры немного отличаются.
- Статьи: Dauphin и др. (2014), Li и др. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal и др. (2017), He и др. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Вводная серия: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894), HET website, материалы по истории анализа (Il Giardino di Archimede, Wikipedia).
- Адреса и даты исходных публикаций инфографик и видео, предоставленных пользователем, пока не получены, поэтому указано «не подтверждено».
- Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ahn Sangsun.

## Папка

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Пересборка: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Основные числа (пояснительная модель, фиксированное зерно)

| Эксперимент | Значение |
|---|---|
| Дно чаши одного нейрона (w, b), ошибка | (2.00, 1.01), 1.037 |
| Собственные значения гессиана · предел скорости обучения 2/λmax | 1.99 · 5.99 · 0.334 |
| Ошибка после просмотра 1000 карточек: полный батч / батч 10 | 8.020 / 1.068 |
| Ошибка после 100 шагов: полный батч / батч 100 / батч 10 | 1.037 / 1.039 / 1.068 |
| Ошибка в точке остановки у седла: дрозофила / АбаБот | 0.000 / 1.000 |
| Ошибка на валидации нейросети (4·64·64·1, 4416 весов) за 20 эпох: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Переобучение (40 примеров для обучения): эпоха минимума проверки · после 1 500 эпох обучение / проверка | 5 · 0.0002 / 0.243 |

## Обложки

У всех трёх страниц есть обложки (`img/`, WebP 1600·960). Исходные PNG лежат в `img/src/`, описание промптов — в `COVER_PROMPTS_optimization_3d_map.md`.

## Изменения

- v2.8 (2026-11-22): в главах 1–3 добавлен «Угол ИИ — можно ли верить этому ответу?» (после поединка, перед итогами; в оглавлении вверху — «ИИ-суждение»). Один ответ ИИ, оформленный для объяснения, содержит три ложных утверждения → сначала свой вывод → в раскрывающемся блоке вердикт Доктора и числа-обоснования. Глава 1: шаг 0.5 (предел 2 ÷ 5.99 ≈ 0.334, множитель около −2.0), нулевой наклон = дно?, отрицательные собственные значения. Глава 2: выбор последней модели только по ошибке на обучении (ранняя остановка), «большой батч всегда лучше?», «обычно 0.1». Глава 3: спираль (y, x, 0), расходимость Сэма 1? (на самом деле 3), наклон цилиндра по углу без изменений? (делится на расстояние).
- v2.7 (2026-11-22): вторая волна расширения в главах 1–3 — по замечанию «формул много» принцип «сначала словами, потом числом, формулы в раскрывающемся блоке». ① Формулы в главах 1 и 3 (①–⑥) переписаны словами, исходные формулы убраны в «Если нужны формулы (можно пропустить)» (глава 1 ②: касательная и внешнее произведение, ③: симметрия гессиана и Ньютон, ④: гиперболический параболоид, ⑤: якобиан, ⑥: условие Лагранжа и теневая цена, поединок рельефа / глава 3 ⑥: три системы координат для градиента и т.д.). ② 12 оранжевых блоков «Ассистент спросит за тех, кто не любит формулы» (глава 1 ①–⑥, глава 3 ①, ③, ④, ⑤, ⑥): вопрос ассистента → сначала словами → раздел школьной математики → «Попробуем на числах» (нумерованные шаги) → таблица частей формулы (раскрывается) → итог ассистента. Все числа пересчитаны: шаги 0.25, 0.75, 1.1 с множителями 0.5, −0.5, −1.2; x + y на окружности максимум 1.414, λ 0.707; коробка Сэма 0.024 ÷ 0.008 = 3. ③ Повторение за 30 секунд (наклон и частные производные в главе 1, ∇ и ∂ в главе 3), в трёх строках главы 2 добавлено «формулы знать не обязательно». ④ Названия экспериментальных меток переведены на понятный язык («∂f/∂u» → «наклон по u», «λ₁» → «кривизна 1 (λ₁)», «6 × (среднее − центр) ÷ h² ≈ ∇²f» → «значение по среднему соседей»), в таблице ∇ и тегах главы 3 название идёт первым. ⑤ Межстрочный интервал 1.8. Число вопросов в викторине и узлов индекса знаний не изменилось.
- v2.6 (2026-11-22): учтены замечания персоны по 1–5 — ② в таблице итогов сначала «словами», формулы после; перед мини-игрой, Σ в эпилоге и уравнением Эйлера–Лагранжа добавлена фраза простыми словами; в 5.4 пояснение выпуклости, в 4.2 разбор линий равного объёма и равных издержек; блок «Почему выбираем этот метод» на телефоне (до 760px) свёрнут по умолчанию; два рабочих блока (① 3.3 работа в межсезонье, ② 4.2 смета с заданным объёмом поставки). ⓪ Добавлена обложка в стиле пиксель-арт fs_cover_00 (подпись в облачке «каждый раз в какую сторону поворачиваем?» — текст в HTML).
- v2.5 (2026-11-22): Первые шаги ⓪ (v1.2) · ① (v1.6) · ② (v1.4) получили расширение «Лаборатория» (ai-lab-extend): после заголовка добавлен блок «Для тех, кто здесь впервые — три строки об этой странице» (что это, зачем и для какой работы, плюс расшифровка сокращений и знаков), в 20 шагах с формулами добавлены «Зачем нужен этот метод» и «Ассистент, которому трудно даются формулы, спрашивает сам» (школьный раздел математики, таблица частей формулы, проверенные численные примеры), а также 20 диалогов по шагам (включая уточняющий вопрос Доктора, проверяющий поспешный вывод АбаБота). Тексты собраны в `build/extend_data.py` → `build/extend.json` и вставляются `build.js`. По всей серии слова для разделов заменены на «шаг», «место», «пункт» (включая текст модуля указателя знаний kgx.js), «пробиваясь снизу вверх» → «поднимаясь снизу и переваливая наверх». В ссылке внизу ② название изменено на «А вы любите производные?».
- v2.4 (2026-11-19): Первые шаги ⓪ (v1.1) и ① — учтены замечания персоны-оценщика: в ⓪ величина числа параметров исправлена на «сотни миллиардов и более», строка вычисления 0.2 переписана словами («увеличиваем w / уменьшаем w»), формула ∂ свёрнута в «Посмотреть формулу»; добавлены пояснения о скорости обучения, кросс-энтропии, сдвиге распределения и ложной тревоге; в табеле 0.3 — строка ложной тревоги и фраза «точность, выбранная по валидации, оптимистична»; добавлена полоска с персонажами; подпись к рисунку больше не зависит от раскладки. ① (v1.5) — в начале краткое резюме ⓪. LECTURE_GUIDE переписан как 3 занятия по вводному курсу (план занятий ⓪ и таблица ответов на викторину), добавлена инструкция к обложке fs_cover_00.
- v2.3 (2026-11-18): Вводную часть 0 (0.1–0.4) первого шага ① вынесли в новую вступительную часть **⓪ Оптимизация в моделях искусственного интеллекта** (`first_step_0.html`, `build/p6.src.html`, указатель знаний kg_6, refs_6, meta_6). ① (v1.4) переименован в «А вы любите производные?» и начинается с пролога; ② переименован в «От завода до искусственного интеллекта». Название серии: «Первые шаги оптимизации». В оглавление добавлена карточка ⓪ (предпросмотр карты ошибок обучения и траектории, прогулка).
- v2.1 (2026-11-18): В пункт 5.1 первого шага ② добавлена мини-игра «Одним шагом заведи мяч на дно чаши»: θ ← θ − η∇L в четырёх вариантах. 1 Круглая чаша (L = w₁² + w₂², 10 шагов, расстояние (1 − 2η) раз — при η = 0.5 сразу, при η > 1 выпрыгивает). 2 Вытянутая чаша (0.5w₁² + 4w₂², 25 шагов: крутая ось задаёт η < 0.25, пологая определяет число шагов, рекорд 14). 3 Туман (та же чаша, но скрыты контуры и дно, видны только стрелка −∇L под ногами и потеря, η можно менять на ходу). 4 Шар с инерцией (0.5w₁² + 12.5w₂², 20 шагов; при β = 0 невозможно, при η = 0.06, β = 0.7 — 11 шагов). Три звезды на уровень (до 12, сохраняются в браузере), после каждого результата — пояснения Рауля, Моа и Доктора, каждый шаг записывается формулой. Вопрос викторины (крутая ось задаёт предел шага), проверка code/check_game51.js, в LECTURE_GUIDE обновлена таблица ответов.
- v2.0 (2026-11-18): В части 3 (v1.2) добавлен пункт ⑥ «Криволинейные координаты сами меняются — ∇ на цилиндре и сфере». Это самый сложный уровень серии, «адский», Рауль на рисунке E21 с водопадом слёз (img/diff_haru_5.webp). 3D-эксперимент: при переключении декартовых, цилиндрических и сферических координат стрелка ∇V остаётся на месте (отклонение 0°), меняются только базисные векторы и компоненты; стрелка, в которой забыли масштабный множитель (оранжевый пунктир), отклоняется на угол. Эксперимент с длиной дуги r·Δθ, множители (1, r, 1) и (1, r, r sin θ), предупреждение о нотации (θ — азимут у цилиндра, полярный угол у сферы, в разных книгах θ и φ меняются местами), допущение r = 0, sin θ = 0, связь с масштабированием признаков и естественным градиентом, два вопроса викторины, источник [6] @matheorems (только композиция, рисунки новые). В оглавлении на карточке части 3 добавлен значок «адский», в описании сложности — строка про адский уровень. В code/check_numbers3.js добавлена проверка ⑥.
- v1.9 (2026-11-16): В части 1 (v1.5) добавлен пункт ⑥ «Идти вдоль ограды — множители Лагранжа». На 3D-поверхности показана кривая ограничения в форме окружности (красным) и оптимальная точка, на контурной карте сверху — эксперимент с углом между ∇f и ∇g (неровный участок / пример f = x + y), два кандидата (максимум и минимум) и допущение ∇g ≠ 0, система из n + 1 уравнения, λ = теневая цена (при расширении ограды df*/dc = λ), предупреждение о нотации (отличать от собственного значения λ в ③), два вопроса викторины, источник [19] matharium «Lagrange Multipliers» (только композиция, рисунки новые). В первых шагах ② в пп. 4.2 и 5.4 добавлен мост к ⑥ части 1. В code/check_numbers.js добавлена проверка ⑥.
- v1.8.2 (2026-11-16): Превью карточек ① и ② в первых шагах заменены на такие же 3D-карты, как в частях 1–3: ① — касательная к холму и вершина с нулевым наклоном; ② — сечения четырёх станков на поверхности выпуска Q = 2√(LK), при L = 16 рабочих.
- v1.8.1 (2026-11-16): Переназначены значки сложности — часть 1 «Спуск» (чаша), часть 2 «Восхождение», часть 3 «Скалолазание» (чем больше номер части, тем сложнее). Надпись «Вводный» на карточке части 3 удалена.
- v1.8 (2026-11-16): Название первых шагов изменено на «Первые шаги оптимизации — начиная с производных». Первые шаги ① v1.3 — добавлена вводная часть 0: 0.1 Общая картина нейросети и один нейрон (0.2 · 0.5 · 0.43 → 0.608; инфографика взята только как образец порядка, рисунок новый), 0.2 Динамическая панель обучения нейрона, отвечающего за бракованную ячейку батареи (траектория на 3D-карте ошибки, ошибка обучения и валидации, на каждом шаге — градиент и поправка), 0.3 Табель по нескольким показателям (минимум на валидации на 16-м шаге против 300-го — ошибка обучения низкая, но один брак пропущен), 0.4 «Пивотинг» = вернуться и перенастроиться заново (завод B: как есть, с нуля, продолжить с исправлением), три вопроса викторины, источники [10] и [11]. Повторение градиента переименовано в «разминку». В оглавлении на двух карточках первых шагов — превью-рисунки, на всех пяти карточках — значок сложности с мимикой Рауля (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Добавлены градиент, якобиан и гессиан — в части 1 (v1.4) в резюме добавлена таблица сравнения трёх объектов и «нить, связывающая их» (транспонирование и гессиан = якобиан градиента, определённость, обозначения), в ③ — симметрия гессиана (теоремы Клеро и Шварца), гессиан и метод Ньютона с кнопкой «шаг Ньютона» (останавливается и в седловой точке), один вопрос викторины; в ⑤ — JVP и VJP; в блоке ② — предупреждение о нотации ∇² для ∇, источники [14]–[18]. В части 3 (v1.1) — предупреждение о обозначении лапласиана, в первых шагах ② (v1.2) — мост от 5.3 к гессиану. В указатель знаний добавлено 6 утверждений, исправлено неверное имя автора в источнике (Wikipedia).
- v1.6.3 (2026-11-16): Карточка ahnboat.xyz теперь открывает оглавление (index.html). Первые шаги ① v1.2 — после пункта 3.1 добавлена сцена «Продали много, почему прибыль упала?» (Сия, Моа, Рауль → АбаБот: «Надо выбрать, какой выпуск даёт самую большую прибыль!»), в 3.1 добавлено объяснение «если затраты растут быстрее выручки, прибыль падает», а сражение переформулировано как «откроем ли завод в день, когда он работает в убыток?» (точка остановки производства), чтобы оно связывалось с открытием АбаБота.
- v1.6.2 (2026-11-16): Учтены замечания персоны-оценщика для первых шагов ① и ② (обе страницы v1.1): в эпилоге «уравнение Эйлера» исправлено на уравнение Эйлера–Лагранжа вариационного исчисления и принцип максимума для оптимального управления, добавлено пояснение о трёх разных «Эйлерах»; в 5.1 исправлены формулировки для скорости обучения 0.95 и 0.5; в 5.4 явно указана пара λ и радиус ограды c; в 4.4 градиентный спуск = скольжение без инерции; в 5.1 причина изменена на «нет формулы, которая сразу даёт решение для нулевого градиента»; в 5.3 доработано предложение о нелинейности; в ① 1684 год везде заменён на «первое издание»; в 1.2 явно указано h = 1 для секущей; в ползунках и таблицах сражений добавлены единицы (тыс. won, млн won, won); в сражении хлебного завода добавлено объяснение вердикта «оба в убытке».
- v1.3 (2026-11-14): Учтены три обложки (оглавление, часть 1 и часть 2).
- v1.2 (2026-11-14): Применён навык лаборатории v1.14 — цветовые токены раздела 8-2 (белый фон, заливка -soft, цвета персонажей), правила кнопок, сетка канваса и цвета отметок, модуль указателя знаний v1.14, инструкция к обложке в сезонной формулировке v1.14.
- v1.1 (2026-11-14): Учтены замечания персоны-оценщика — белый фон, распределение правильных ответов викторины по позициям, кнопки ракурса 3D и управление стрелками, ползунок точки для якобиана, обобщение «отхода» в седловом сражении на направление собственного вектора с отрицательным собственным значением, усиление источников в блоке генеративного ИИ, пояснение о количестве шагов в числовом резюме части 2, рекомендация порядка чтения для новичков и однострочная интуиция, комментарий о способе подгонки масштаба сечения, сетка карточек на мобильных, блоки практики (момент, Adam, расписания скорости обучения), методичка для преподавателя, скрытие значка на запасной обложке.

## Основные числа части 3 (поясняющая модель)

| Эксперимент | Значение |
|---|---|
| Источник (x, y, z): (вытекает − втекает) ÷ объём в ячейке · формула ∇·F | 3.00 · 3 |
| Ускоряющийся поток (x, 0, 0): стрелки параллельны, но дивергенция ненулевая | 1.00 |
| Вихрь (−y, x, 0): скорость вращения вокруг оси z · ротор | 1.00 · (0, 0, 2) |
| Объём капли краски, через 0.5 с от источника | в 4.48 раза = e^(3 × 0.5) |
| Лапласиан: чаша · купол · седло x² + y² − 2z² | 6 · −6 · 0 |
| Угаданных сражений: Моа (вычисление ротора) · АбаБот (по внешнему виду) | 4/4 · 2/4 |

## Основные числа первых шагов оптимизации (поясняющие примерные значения)

| Эксперимент | Значение |
|---|---|
| ① Хлебный завод (цена 20 тыс. won): оптимальный выпуск · прибыль | 10 штук · 40 тыс. won (при 15 штуках −60 тыс. won) |
| ① Точка остановки производства (минимум AVC) · точка безубыточности (минимум ATC) | 8.75 · 15.85 (тыс. won) |
| ① Сумма прибыли за три дня сражения: Моа (MR = MC + остановка) · АбаБот (MR = MC, всегда открыт) | −36.8 · −49.3 (на 3-й день −60.0 против −72.6) |
| ② Завод (4 станка): число рабочих · выпуск · прибыль | 16 рабочих · 16 т · 400 тыс. won |
| ② Минимальные издержки при 16 т · λ = предельные издержки | 113.14 · 7.07 (совпадает с добавочными издержками на 1 т) |
| ② Ошибка валидации в сражении: линейный член · АбаБот (x₂²) · Моа (x₁·x₂) | 2.228 · 1.209 · 0.094 |

계획 문서: `plan/최적화첫걸음_구성안_v3.md`, 표지 지시문: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="en"></a>

# Bowls on Coordinate Axes — Model Optimization on a 3D Map

A lab commentary on model optimization on a 3D map with weights on the coordinate axes and error as height. It also includes the introductory three-part series **"First steps in optimization"** (⓪ Optimization in AI models → ① Do you like derivatives? → ② From the factory to AI) for people new to derivatives. It follows the ai-lab-explainer skill v1.14 ("Daytime lab", white background). The Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot, with interns Sia and Moa, guide the way.

- Site: https://adminmrobo.github.io/optimization_3d_map/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | At the top, the band "New to derivatives? → First steps in optimization" and the difficulty faces (Haru's expressions in four levels: stroll, uphill, mountain climb, rock climb), then Parts 1–3 of the bowl. All six cards have preview pictures and difficulty badges. | — |
| First steps ⓪ (intro) | `first_step_0.html` | Optimization in AI models — 0.1 computing one neuron, 0.2 the repeat-learning dashboard, 0.3 the training/validation report card, 0.4 re-planning (pivoting) at Factory B → connects to ① with "Who tells us which way to fix it?" | — |
| First steps ① (intro) | `first_step_1.html` | Do you like derivatives? — prologue → warm-up (slope review) → Chapter 1 why use them (instantaneous change, marginal, zero slope, partial/total derivatives) → Chapter 2 history (timeline, limits, the marginal revolution) → Chapter 3 bakery (revenue, cost, profit, MR = MC, shutdown point) | Is baking more always more profit? → Fruit Fly wins (F) |
| First steps ② (intro) | `first_step_2.html` | Chapter 4 factory (one more worker, Lagrangians and λ = marginal cost, Euler's theorem, differential equations) → Chapter 5 AI (gradient descent and the mini game "put the ball in the bowl", the chain rule and backpropagation, feature engineering nonlinearity vs interaction, regularization) → epilogue (time and cost are in the manufacturing part) | Will just adding squared terms do? → Fruit Fly wins (F) |
| Part 1 · Math | `1_math_map.html` | ① Cross-section and one step ② Gradient and normal (flagpole and shadow) ③ Hessian, eigenvalues and step-size limits ④ Saddle point (potato chip) ⑤ Jacobian and backpropagation ⑥ Walking along a fence (Lagrange multipliers, shadow prices) | Is zero slope always the bottom? → Fruit Fly wins (F) |
| Part 2 · Lab | `2_experiment_lab.html` | ① Batch size (the three-ball race) ② Limits of the learning rate ③ Cross-section of a neural network with 4,416 weights ④ Epochs and overfitting | Small batches or full batch? → Conditional (C) |
| Part 3 · Arrow field (intro) | `3_arrow_field.html` | In a real x·y·z three-axis space: ① partial derivatives (thermometer) ② gradient (compass and level surfaces) ③ divergence (net box, ink) ④ curl (pinwheel) ⑤ Laplacian (six neighbours) | Can you tell from appearance whether the pinwheel spins? → Fruit Fly wins (F) |

All seven pages are single HTML files on a white background (one external request for the font). The 3D is drawn directly with Canvas 2D; drag it or use the view buttons and arrow keys to rotate. At the end of the page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it moves you to that language version. Opening a translated address just opens it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and copyright

- Four matharium infographics (geometry of a curved potato chip, vector calculus operators, the nabla (Del) operator — the basis for Part 3; gradient, Jacobian, Hessian), a matheorems video (Jacobian and normal of a graph surface), and Machine Learning from Scratch episodes 39 and 43 (Facebook Reels) — these are materials provided by the user. The original drawings, videos and code are not included in this repository; the 3D and graphs were all newly drawn.
- The numbers in the descriptions of episodes 39 and 43 were checked by copying and running the code from the videos and confirming they reproduce exactly (the verification box in the Part 2 section). The experiments on the page are code newly written with the same ideas, so the numbers differ slightly.
- Papers: Dauphin et al. (2014), Li et al. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal et al. (2017), He et al. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). First-steps section: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894)·HET website, calculus history sources (Il Giardino di Archimede, Wikipedia).
- For the user-provided materials (infographics and videos), the original post URLs and dates have not yet been received, so they are recorded as "unconfirmed."
- Character names, settings and drawings may not be used without permission from the copyright holder, Ahn Sangsun.

## Folder

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

To rebuild: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Key figures (explanatory model, fixed seed)

| Experiment | Value |
|---|---|
| Bottom of a single-neuron bowl (w, b), error | (2.00, 1.01), 1.037 |
| Hessian eigenvalue · learning-rate limit 2/λmax | 1.99 · 5.99 · 0.334 |
| Error after seeing 1,000 cards: full batch / batch of 10 | 8.020 / 1.068 |
| Error after 100 steps: full batch / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Error where the saddle showdown stopped: Fruit Fly / AbaBot | 0.000 / 1.000 |
| Validation error after 20 epochs for the neural network (4·64·64·1, 4,416 weights): η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Overfitting (40 training samples): epoch of lowest validation · training / validation after 1,500 epochs | 5 · 0.0002 / 0.243 |

## Covers

All three pages have cover pictures (`img/`, WebP 1600·960). The original PNGs are in `img/src/`, and the prompts are in `COVER_PROMPTS_optimization_3d_map.md`.

## Changes

- v2.8 (2026-11-22): Added an "AI judgment corner — can you take this answer at face value?" to Parts 1–3 of the bowl (after the showdown, before the summary; "AI judgment" added to the top contents). One AI answer staged for explanation with three false claims → judge it yourself first → the Doctor's verdict and the numbers behind it in a collapsible box. Part 1: learning rate 0.5 (limit 2 ÷ 5.99 ≈ 0.334, factor about −2.0) · zero slope = bottom? · negative eigenvalue. Part 2: choosing the final model from training error alone (early stopping) · is a large batch always best? · "usually 0.1". Part 3: (y, x, 0) pinwheel · sphere divergence 1? (actually 3) · is the angle-only slope in cylindrical coordinates unchanged? (divide by distance).
- v2.7 (2026-11-22): Second round of lab expansion applied to bowl parts 1–3 — following feedback that there are too many formulas, "plain words first, numbers once, formulas collapsed." ① Rewrote the formula sentences in parts 1 ②–⑥ and 3 ①–⑥ in plain words, with the original formulas in a collapsible box "In formulas (you don't need to know this)" (Part 1 ②: tangent and cross product; ③: Hessian symmetry and Newton; ④: hyperbolic paraboloid; ⑤: Jacobian; ⑥: Lagrange conditions and shadow price; Showdown landscape / Part 3 ⑥: gradients in three coordinate systems, etc.). ② Added 12 orange "Ask the assistant, who struggles with math formulas" boxes (Part 1 ①–⑥, Part 3 ①·③·④·⑤·⑥): assistant's question → plain words first → school math unit → try it once with numbers (numbered steps) → table of formula pieces (collapsed) → assistant's summary. All numbers recalculated for verification (e.g., step size 0.25·0.75·1.1 multipliers 0.5·−0.5·−1.2, max of x + y on the circle 1.414, λ 0.707, sample box 0.024 ÷ 0.008 = 3). ③ 30-second review (Part 1 slope and partial derivatives, Part 3 ∇ and ∂), and added "you don't need to know formulas" to the Part 2 three-line box. ④ Translated experiment display names into plain words ("∂f/∂u" → "slope in the u direction", "λ₁" → "bend 1 (λ₁)", "6 × (average − center) ÷ h² ≈ ∇²f" → "value measured from neighbor averages"), with the ∇ table and Part 3 tags leading with names. ⑤ Line spacing 1.8. Number of quiz questions and knowledge-index nodes unchanged.
- v2.6 (2026-11-22): Reflected follow-up tasks 1–5 from the persona re-review — ② summary table now puts "in words" first and formulas after, a one-line plain explanation before the mini-game rules and the epilogue's Σ and Euler–Lagrange, a worked explanation of 5.4 convexity and 4.2 isoquant/isocost, the "why this method?" box starts collapsed on phones (760px and below), and two business boxes (① 3.3 running the line in the off-season, ② 4.2 a quote where the delivery quantity is fixed). ⓪ Pixel-style cover fs_cover_00 applied (the speech bubble "which way do you fix it each time?" is HTML text).
- v2.5 (2026-11-22): First Steps ⓪ (v1.2), ① (v1.6), and ② (v1.4) get the lab extension (ai-lab-extend). After the header, a "First time here? This page in 3 lines" block (what, why, use, plus abbreviation and symbol key). At 20 steps that involve formulas, a "Why this method?" block and a "Ask the assistant who struggles with math" block (school-math unit, formula-piece table, worked numbers checked). 20 step dialogues, including a Doctor question that checks AbaBot's hasty conclusion. Lab-extension copy is gathered in `build/extend_data.py` → `build/extend.json`, which `build.js` injects. Across the series, unit terms for sections are changed to stage, position, and item (including text in the knowledge-index module kgx.js), and "climbing up through the bottom" becomes "coming up from below and passing over the top." The ② bottom link is renamed to "Wait… do you like derivatives?"
- v2.4 (2026-11-19): First Steps ⓪ (v1.1) and ① get the persona review. ⓪: the parameter scale is corrected to "hundreds of billions or more"; the 0.2 calculation line is recast as words ("raise w / lower w") with the ∂ formula folded under "view the formula"; learning rate, cross-entropy, distribution shift, and false-alarm explanations added; the 0.3 scorecard gets a false-alarm row and a line saying a score chosen by validation is optimistic; a character band is added; and the figure caption no longer depends on layout. ①(v1.5): a one-line ⓪ summary at the top. LECTURE_GUIDE becomes the three-session intro guide (⓪ session table and quiz answer key), and the ⓪ cover-direction text fs_cover_00 is added.
- v2.3 (2026-11-18): The 0.1–0.4 introduction is split out of First Steps ① (the 0th chapter) into the new prelude **⓪ Optimization in AI Models** (`first_step_0.html`, `build/p6.src.html`, knowledge index kg_6, refs_6, meta_6). ① (v1.4) is retitled "Wait… do you like derivatives?" and starts at the prologue; ② is retitled "From the factory to AI." The series name becomes "First Steps in Optimization." The index gets a ⓪ card (training-error map and learning-path preview, a walk-through).
- v2.1 (2026-11-18): A mini game, "Get the ball to the bowl's bottom with one step size," is added to First Steps ② section 5.1, built on θ ← θ − η∇L in four panels: 1 round bowl (L = w₁² + w₂², 10 steps, distance shrinks by (1 − 2η) per step; η = 0.5 arrives in one, η > 1 bounces out); 2 elongated bowl (0.5w₁² + 4w₂², 25 steps, the steep axis sets η < 0.25 and the gentle axis sets the step count, best 14 steps); 3 fog (same bowl with the bowl and hole hidden, only a −∇L arrow at the feet and the loss, η can be changed mid-walk); 4 momentum ball (0.5w₁² + 12.5w₂², 20 steps, impossible with β = 0, 11 steps at η = 0.06 and β = 0.7). Three star levels (up to 12, saved in the browser), with a Haru, Moa, and Doctor commentary on each verdict and the formula logged at each step. Quiz of one question (the steep axis sets the step-size limit), verified by code/check_game51.js, and the LECTURE_GUIDE answer key is updated.
- v2.0 (2026-11-18): Volume 3 (v1.2) gets ⑥ "Self-bending coordinates — ∇ on cylinders and spheres," the series' hardest, "hell-gate" level, with Haru as E21 Waterfall Tears (img/diff_haru_5.webp). 3D experiment: switch between Cartesian, cylindrical, and spherical and the ∇V arrow stays the same (0° difference), only the unit vectors and components change; a dashed orange arrow that forgets the scale factor tilts at the wrong angle. Arc-length experiment r·Δθ, scale factors (1, r, 1) and (1, r, r sin θ), notation warning (θ is the azimuth on cylinders and the polar angle on spheres; books swap θ and φ), the r = 0 and sin θ = 0 assumptions, and links to feature scaling and natural gradient. Quiz of two questions, source [6] @matheorems (structure only, drawn new). Index: the Volume 3 card gets a hell-gate badge, and the difficulty text gets a hell-gate line. code/check_numbers3.js adds the ⑥ check.
- v1.9 (2026-11-16): Volume 1 (v1.5) gets ⑥ "Walking along the fence — Lagrange multipliers." On a 3D surface, a circular constraint curve (red) and the optimum; from a top-down contour map, a ∇f·∇g angle experiment (uneven ground / example f = x + y); two candidates (max and min) and the ∇g ≠ 0 assumption; the n + 1 equations; the experiment λ = shadow price (widening the fence gives df*/dc = λ); a notation warning (distinct from the eigenvalue λ in ③); quiz of two questions; source [19] matharium "Lagrange Multipliers" (structure only, drawn new). First Steps ② 4.2 and 5.4 link to Volume 1 ⑥. code/check_numbers.js adds the ⑥ check.
- v1.8.2 (2026-11-16): The First Steps ① and ② card previews are replaced with the same 3D maps as volumes 1–3. ①: the tangent on a hill surface and the top where the slope is 0. ②: the cross-section of four machines on the production surface Q = 2√(LK), with L = 16 people.
- v1.8.1 (2026-11-16): Difficulty badges are reassigned: bowl volume 1 uphill, volume 2 mountain climbing, volume 3 rock face (the higher the volume number, the harder). The "Intro" label on the volume 3 card is removed.
- v1.8 (2026-11-16): The First Steps title becomes "First Steps in Optimization — Starting from Derivatives." First Steps ① v1.3: a new 0th chapter. 0.1 the big picture of a neural network and a single neuron (0.2·0.5·0.43 → 0.608; the infographic gives only the order, redrawn new). 0.2 a repeated-learning dashboard for a faulty battery-cell neuron (path over a 3D error map, training and validation error, slope and correction per step). 0.3 multi-aspect scorecard (validation minimum at 16 steps vs 300 steps: training error is lower but one defect is missed). 0.4 pivoting = go back and re-plan (factory B: as-is, from scratch, or keep fixing). Three quiz questions, sources [10] and [11]. The gradient review is recast as "warm-up." Index: the two First Steps cards get preview pictures, and all five cards get Haru-expression difficulty badges (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01, E09, E20, E24).
- v1.7 (2026-11-16): Gradient, Jacobian, and Hessian are added. Volume 1 (v1.4) summary gets a comparison table of the three and a "line that ties them together" (transpose, the Hessian as the Jacobian of the gradient, definiteness tests, notation). ③ Hessian symmetry (Clairaut, Schwarz), Hesse and Sylvester, Newton's method with a "Newton step" button (it stops at saddles too), and one quiz question. ⑤ JVP and VJP. ② ∇ box gets a ∇² notation warning. Sources [14]–[18]. Volume 3 (v1.1): a Laplacian notation warning. First Steps ② (v1.2): section 5.3 links to the Hessian. The knowledge index adds six claims, and the broken source author name (Wikipedia) is fixed.
- v1.6.3 (2026-11-16): The ahnboat.xyz card opens the index (index.html). First Steps ① v1.2: after 3.1, a scene "Sales went up, so why is the profit shrinking?" (Sia, Moa, and Haru → AbaBot: "We just need to pick the number of batches with the most profit!"). Section 3.1 gets the line "If costs rise faster than revenue, profit falls." The showdown is changed to "Will we open even on a loss-making day?" (the shutdown point), tying it to AbaBot's realization.
- v1.6.2 (2026-11-16): First Steps ① and ② get the persona-audit fixes (both pages v1.1). The epilogue's "Euler equation" is corrected to the Euler–Lagrange equation of the calculus of variations and the maximum principle of optimal control, with a note on the three different "Eulers." 5.1 learning-rate 0.95 and 0.5 verdict wording is fixed; 5.4 makes the pairing of λ and fence radius c explicit; 4.4 gradient descent is explained as sliding without momentum; 5.1 the reason is fixed to "there is no formula that solves the zero-gradient condition in one step"; 5.3 nonlinearity sentence is tidied; ① unifies 1684 as "first published"; 1.2 states the secant interval h = 1; slider and showdown units are labeled (thousand won, ten thousand won, won); and the bread-factory showdown's "both lose money" verdict is explained.
- v1.3 (2026-11-14): Three cover pictures are applied (index, Volume 1, Volume 2).
- v1.2 (2026-11-14): Lab skill v1.14 applied. 8-2 color tokens (white background, -soft fills, character colors), button rules, canvas grid and stamp colors, the knowledge-index module at v1.14, and the cover directions rewritten with the v1.14 season phrase.
- v1.1 (2026-11-14): Persona audit applied. White background; quiz answer positions spread out; 3D viewpoint buttons and arrow keys; saddle-showdown sidestep generalized to the negative-eigenvector direction; Generative AI box sources strengthened; step count shown in the Volume 2 numeric summary; beginner order guide and one-line intuition; comment on the method for fitting cross-section size; mobile card grid; practical boxes (momentum, Adam, learning-rate schedules); instructor guide; cover badge hidden on the alternate cover.

## Volume 3 key figures (illustrative model)

| Experiment | Value |
|---|---|
| Source (x, y, z): box count (out − in) ÷ volume · formula ∇·F | 3.00 · 3 |
| Accelerating flow (x, 0, 0): divergence even though the arrows are parallel | 1.00 |
| Vortex (−y, x, 0): spin speed on the z-axis windmill · curl | 1.00 · (0, 0, 2) |
| Volume of a dye box, 0.5 s after the source | 4.48× = e^(3 × 0.5) |
| Laplacian: bowl · dome · saddle x² + y² − 2z² | 6 · −6 · 0 |
| Showdown correct: fruit fly (curl calculation) · AbaBot (surface appearance) | 4/4 · 2/4 |

## First Steps in Optimization key figures (illustrative example values)

| Experiment | Value |
|---|---|
| ① Bread factory (price 20,000 won): best output · profit | 10 batches · 40,000 won (at 15 batches, −60,000 won) |
| ① Shutdown point (AVC minimum) · break-even point (ATC minimum) | 8.75 · 15.85 (thousand won) |
| ① Showdown three-day profit total: fruit fly (MR = MC + shutdown) · AbaBot (MR = MC, always open) | −36.8 · −49.3 (day 3 −60.0 vs −72.6) |
| ② Factory (4 machines): number of people · output · profit | 16 people · 16 tons · 400,000 won |
| ② Minimum cost for 16 tons · λ = marginal cost | 113.14 · 7.07 (matches the extra cost of one more ton) |
| ② Showdown validation error: linear term · AbaBot (x₂²) · fruit fly (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Planning document: `plan/optimization_first_step_outline_v3.md`, cover prompts: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="zh"></a>

# 坐标轴上的碗——用 3D 地图看模型最优化

以坐标轴表示权重、以高度表示误差的 3D 地图，是观看模型优化的研究室解说。也包含为初学微分者准备的入门三篇**「优化入门」**（⓪ 人工智能模型中的优化 → ① 你喜欢微分吗？ → ② 从工厂到人工智能）。遵循研究室技能 ai-lab-explainer v1.14（"白天的研究室"，白色背景）。由博士、助手小哈鲁、果蝇研究员、算盘宝与实习生西娅、茉雅主持。

- 网站：https://adminmrobo.github.io/optimization_3d_map/index.zh.html
- 作者 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 顶部"微分刚入门？→ 优化入门"横幅与难度表情（小哈鲁表情四级：散步·上坡·登山·攀岩），其下是碗形第1–3篇。六张卡片均附预览图与难度徽章。 | — |
| 优化入门 ⓪（导入） | `first_step_0.html` | 人工智能模型中的优化 — 0.1 计算一个神经元，0.2 反复学习仪表盘，0.3 训练与验证成绩单，0.4 在工厂 B 重新调整（转向）→ 以"修正方向由谁告诉我们？"连接到 ① 篇 | — |
| 优化入门 ①（入门） | `first_step_1.html` | 你喜欢微分吗？ — 序幕 → 热身（斜率复习）→ 第1章 为什么用（瞬时变化、边际、斜率为 0、偏微分/全微分）→ 第2章 历史（年表、极限、边际革命）→ 第3章 面包工厂（收入、成本、利润，MR = MC，停业点） | 烤得越多利润越高吗？→ 果蝇胜 (F) |
| 优化入门 ②（入门） | `first_step_2.html` | 第4章 工厂（多雇一人，拉格朗日与 λ = 边际成本，欧拉定理，微分方程）→ 第5章 人工智能（梯度下降与小游戏"把球放进碗里"，链式法则与反向传播，特征工程的非线性 vs 交互，正则项）→ 尾声（时间与成本见制造业篇） | 只加平方项就够了吗？→ 果蝇胜 (F) |
| 第1篇 数学篇 | `1_math_map.html` | ① 切面与一步 ② 梯度与法线（旗杆与影子） ③ 海森矩阵、特征值与步长极限 ④ 鞍点（薯片） ⑤ 雅可比与反向传播 ⑥ 沿围栏行走（拉格朗日乘数，影子价格） | 梯度为 0 就是谷底吗？→ 果蝇胜 (F) |
| 第2篇 实验室篇 | `2_experiment_lab.html` | ① 批量大小（三球赛跑） ② 学习率的极限 ③ 有 4,416 个权重的神经网络剖面 ④ Epoch 与过拟合 | 小批量还是全批量？→ 有条件 (C) |
| 第3篇 箭头场篇（入门） | `3_arrow_field.html` | 在真正的 x·y·z 三维空间中：① 偏导数（温度计） ② 梯度（指南针·等值面） ③ 散度（网格盒·颜料） ④ 旋度（风车） ⑤ 拉普拉斯算子（六个邻居） | 只看外形能知道风车是否在转吗？→ 果蝇胜 (F) |

七个页面均为白底单一 HTML 文件（外部请求仅一个字体）。3D 用 Canvas 2D 直接绘制，可拖动或用视角按钮与方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献导出包（`#export`）。

## 语言

本系列提供韩语原文与六种外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权

- matharium 信息图四张（曲面薯片的几何、向量微分算子、纳布拉（Del）算子——第3篇的基础，梯度·雅可比·海森矩阵）、matheorems 视频（图形曲面的雅可比与法线）、Machine Learning from Scratch 第39集·第43集（Facebook 短视频）——均为用户提供的资料。原始图片、视频与代码未放入本仓库，3D 与图形均为新绘制。
- 第39集·第43集说明文字中的数字，经运行视频中的代码确认可复现（第2篇定理的验证框）。页面中的实验是用相同思路新写的代码，因此数字略有不同。
- 论文：Dauphin 等（2014）、Li 等（2018）、Rumelhart·Hinton·Williams（1986）、Goodfellow·Bengio·Courville（2016）、Goyal 等（2017）、He 等（2016）、Ioffe·Szegedy（2015）、Polyak（1964）、Kingma·Ba（2015）、Song·Ermon（2019）、Gonzalez·Woods（2018）、Knott（1911）。入门篇：Leibniz（1684）、Bussotti（2003）、Lemaréchal（2012）、Hoerl·Kennard（1970）、Flux（1894）·HET website、微积分历史资料（Il Giardino di Archimede、Wikipedia）。
- 用户提供资料（信息图·视频）的原帖地址与发布日期尚未收到，故标注为"未确认"。
- 角色名称、设定与插图未经版权持有人安尚善许可，不得使用。

## 文件夹

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

重新生成：`python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主要数值（说明用模型，固定随机种子）

| 实验 | 数值 |
|---|---|
| 一个神经元碗底 (w, b)、误差 | (2.00, 1.01), 1.037 |
| 海森矩阵特征值 · 学习率极限 2/λmax | 1.99 · 5.99 · 0.334 |
| 看完 1,000 张卡后的误差：全批量 / 批量 10 | 8.020 / 1.068 |
| 100 步后的误差：全批量 / 批量 100 / 批量 10 | 1.037 / 1.039 / 1.068 |
| 鞍点对决停下处的误差：果蝇 / 算盘宝 | 0.000 / 1.000 |
| 神经网络（4·64·64·1，4,416 个权重）20 epoch 验证误差：η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 过拟合（训练 40 个）：验证误差最低轮数 · 1,500 轮后的训练 / 验证 | 5 · 0.0002 / 0.243 |

## 封面

三个页面均附有封面图（`img/`，WebP 1600·960）。原始 PNG 位于 `img/src/`，提示词见 `COVER_PROMPTS_optimization_3d_map.md`。

## 修改记录

- v2.8 (2026-11-22)：在碗 1–3 篇中加入"AI 判断角落——能直接相信这个答案吗？"（对决后、总结前，顶部目录加入"AI 判断"）。一个为说明设计的 AI 回答含三处错误论断 → 先自行判断 → 折叠框中给出博士的判定与依据数字。第1篇：学习率 0.5（极限 2 ÷ 5.99 ≈ 0.334，倍率约 −2.0）·斜率 0 = 谷底？·负特征值。第2篇：只看训练误差选最终模型（早停）·大批量必定更好？·"通常是 0.1"。第3篇：(y, x, 0) 风车·沙盒散度 1？（实际为 3）·圆柱角度斜率不变？（需除以距离）。
- v2.7 (2026-11-22)：在碗 1–3 篇中应用研究室扩展第 2 次——因公式较多，采用"先用语言、再用数字一次、公式折叠"。① 第1篇 ②~⑥ 与第3篇 ①~⑥ 的公式句子改用语言重写，原公式放入「用公式看（不懂也没关系）」折叠框（第1篇②切线·外积、③海森矩阵对称·牛顿、④双曲抛物面、⑤雅可比、⑥拉格朗日条件·影子价格、对决地形；第3篇⑥三种坐标系梯度等）。② 12 个橙色「不擅长数学的助手替你提问」框（第1篇 ①~⑥、第3篇 ①·③·④·⑤·⑥）——助手提问 → 先用语言 → 学校数学单元 → 用数字试算一次（编号步骤）→ 公式碎片表（折叠）→ 助手总结。数字全部重新计算确认（如步长 0.25·0.75·1.1 的倍率 0.5·−0.5·−1.2，圆上 x + y 最大 1.414·λ 0.707，沙盒 0.024 ÷ 0.008 = 3）。③ 30 秒复习（第1篇斜率·偏导，第3篇 ∇·∂），第2篇 3 行框加上"不懂公式也没关系"。④ 实验标签改为韩文说明（"∂f/∂u" → "u 方向斜率"，"λ₁" → "弯曲 1 (λ₁)"，"6 × (平均 − 中心) ÷ h² ≈ ∇²f" → "邻居平均算出的值"），∇ 表与第3篇标签改为先写名称。⑤ 行距 1.8。测验题数与知识索引节点数不变。
- v2.6 (2026-11-22)：反映人物复核的补充任务 1–5——② 总结表改为"先用语言"、公式移到后面；小游戏规则、尾声 Σ、欧拉–拉格朗日前加一句语言说明；5.4 凸性·4.2 等量线/等成本线的解释；「为什么用这个方法」框在手机（760px 以下）上默认折叠；两处业务框（① 3.3 淡季开工线，② 4.2 产量已定的报价）。⓪ 像素风封面 fs_cover_00 已应用（对话气泡"每次往哪边修改？"为 HTML 文字）。
- v2.5 (2026-11-22)：第一步 ⓪(v1.2)·①(v1.6)·②(v1.4) 套用实验室扩展（ai-lab-extend）——标题后加「第一次来的朋友——用三行看这一页」（是什么·为什么·用在哪里 + 缩写与符号解释），含公式的 20 个步骤加「为什么用这种方法」和「替不擅长数学的助手问一问」（中学数学单元、式子分解表、验算过的数字示例），20 处步骤对话（包括博士追问算盘宝草率的结论）。文案汇集于 `build/extend_data.py` → `build/extend.json`，由 `build.js` 嵌入。全系列将区块单位词与阶梯表达改为阶段·位置·项目（包括知识索引模块 kgx.js 文案），「从下往上穿过」→「从下方爬升并越过」。② 底部链接名改为「或许……你喜欢微分吗？」。
- v2.4 (2026-11-19)：第一步 ⓪(v1.1)·① 吸收角色评审——⓪ 参数规模改为「数千亿个以上」，0.2 计算行改为口语（「把 w 调高/调低」），∂ 式折叠为「以公式查看」，学习率·交叉熵·分布偏移·误报的解释，0.3 成绩单加入误报行和「用验证挑出的分数是乐观的」一句，人物标签，与排版无关的图标题。①(v1.5) 开头加 ⓪ 一句话摘要。LECTURE_GUIDE 改为入门 3 课时（⓪ 课时表·测验答案表），新增 ⓪ 封面说明 fs_cover_00。
- v2.3 (2026-11-18)：第一步 ① 的 0 章导论（0.1~0.4）拆出，新增导论篇 **⓪ 人工智能模型中的优化**（`first_step_0.html`、`build/p6.src.html`、知识索引 kg_6·refs_6·meta_6）。①(v1.4) 标题改为「或许……你喜欢微分吗？」，从序言开始，②标题整理为「从工厂到人工智能」。系列名称为「优化第一步」。目录新增 ⓪ 卡片（训练误差地图与学习路径预览，散步）。
- v2.1 (2026-11-18)：第一步 ② 5.1 新增小游戏「用一个步长把球放进碗底」——θ ← θ − η∇L 一行公式的四个版本：1 圆碗（L = w₁² + w₂²，10 步，距离乘以 (1 − 2η)——η = 0.5 一步到位，η > 1 会弹出），2 扁碗（0.5w₁² + 4w₂²，25 步，陡峭方向决定 η < 0.25，平缓方向决定步数，最少 14 步），3 雾（同一碗，隐藏碗与洞，脚下显示 −∇L 箭头与损失，途中可改 η），4 动量球（0.5w₁² + 12.5w₂²，20 步，β = 0 不可行，η = 0.06·β = 0.7 时 11 步）。三星评级（最多 12 颗，保存在浏览器），每次判定都有夏天·莫雅·博士解说，每步记录算式。测验 1 题（陡峭方向决定步长上限），code/check_game51.js 验算，LECTURE_GUIDE 更新答案表。
- v2.0 (2026-11-18)：第 3 篇(v1.2) 新增 ⑥「自弯曲的坐标——柱坐标与球坐标中的 ∇」，系列最高难度「地狱关」，夏天 E21 瀑布泪（img/diff_haru_5.webp）。3D 实验——切换直角、柱、球坐标，∇V 箭头不变（夹角 0°），只有单位向量与分量改变，漏掉倍率的箭头（橙色虚线）会因角度偏离。弧长 r·Δθ 实验，倍率 (1, r, 1)·(1, r, r sin θ)，记号注意（θ：柱坐标为方位角，球坐标为极角，各书 θ·φ 不同），r = 0·sin θ = 0 假设，连接特征缩放·自然梯度，测验 2 题，来源 [6] @matheorems（仅参考结构，重新绘制）。目录：第 3 篇卡片加地狱徽章，难度说明加一句地狱。code/check_numbers3.js 新增 ⑥ 验算。
- v1.9 (2026-11-16)：第 1 篇(v1.5) 新增 ⑥「沿着围栏走——拉格朗日乘子」——3D 曲面上的圆形约束曲线（红色）与最优点，俯视等高线中 ∇f·∇g 夹角实验（弯曲的土地 / 示例 f = x + y），两个候选点（最大·最小）与 ∇g ≠ 0 假设，n + 1 个方程，λ = 影子价格（放宽围栏时 df*/dc = λ），记号注意（区别于 ③ 的特征值 λ），测验 2 题，来源 [19] matharium「Lagrange Multipliers」（仅参考结构，重新绘制）。第一步 ② 4.2·5.4 与第 1 篇 ⑥ 衔接。code/check_numbers.js 新增 ⑥ 验算。
- v1.8.2 (2026-11-16)：第一步 ①·② 卡片预览更换为与第 1~3 篇相同的 3D 地图——① 山丘曲面的切线与斜率为 0 的山顶，② 生产量曲面 Q = 2√(LK) 上 4 台机器的截面与 L = 16 人。
- v1.8.1 (2026-11-16)：难度徽章重新分配——碗第 1 篇上坡、第 2 篇登山、第 3 篇攀岩（篇号越大越难）。删除第 3 篇卡片上的「入门」标注。
- v1.8 (2026-11-16)：第一步名称改为「优化第一步——从微分开始」。第一步 ① v1.3——新增 0 章导论：0.1 神经网络大图与单个神经元（0.2·0.5·0.43 → 0.608，信息图仅参考顺序，重新绘制），0.2 电池电芯不良神经元的反复学习仪表盘（3D 误差地图上的路径，训练与验证误差，每步的梯度与修改量），0.3 多方面成绩单（验证最低 16 步 vs 300 步——训练误差低但漏掉 1 个不良品），0.4 枢轴 = 回头重新调整（工厂 B：照旧·从头·接着修改），测验 3 题，来源 [10]·[11]。梯度复习改为「热身运动」。目录：第一步两张卡片加预览图，五张卡片都加夏天表情难度徽章（img/diff_haru_1~4.webp，fruitfly-lab-expressions E01·E09·E20·E24）。
- v1.7 (2026-11-16)：反映梯度·雅可比·海森矩阵——第 1 篇(v1.4) 总结加入三者对比表与「连接三者的线」（转置·海森 = 梯度的雅可比，正定判定，记号），③ 海森矩阵对称（克莱罗·施瓦茨）、海森与西尔维斯特·牛顿法及「牛顿一步」按钮（鞍点也会停下）、测验 1 题，⑤ JVP·VJP，② ∇ 框加 ∇² 记号注意，来源 [14]~[18]。第 3 篇(v1.1) 拉普拉斯算子位置记号注意，第一步 ②(v1.2) 5.3 → 海森桥接。知识索引新增 6 条主张，修正损坏来源的作者名（Wikipedia）。
- v1.6.3 (2026-11-16)：ahnboat.xyz 卡片改为通过目录（index.html）打开。第一步 ① v1.2——3.1 之后加「卖得很多，为什么剩下的钱反而变少？」场景（夏天·莫雅·Haru → 算盘宝「要选出赚得最多的那几批！」），3.1 加「成本增长快于收入则利润减少」的说明，把对决改为「亏损的日子还开门吗？」（停业点），与算盘宝的领悟衔接。
- v1.6.2 (2026-11-16)：优化第一步 ①·② 角色评审修正（两页 v1.1）——尾声中的「欧拉方程」更正为变分法的欧拉–拉格朗日方程·最优控制的最大值原理，并加入「欧拉三次」区分说明，5.1 学习率 0.95·0.5 判定文字修正，5.4 明确 λ 与围栏半径 c 的对应，4.4 梯度下降 = 无惯性的滑动，5.1 修正原因为「没有一次求出梯度为 0 的公式」，5.3 非线性句子润色，① 统一 1684 年为「首次出版」，1.2 明确割线间距 h = 1，滑块与对决表的单位标注（千元·万元·元），面包工厂对决「双方亏损」判定的解说。
- v1.3 (2026-11-14)：反映封面三张图（目录·第 1 篇·第 2 篇）。
- v1.2 (2026-11-14)：实验室技能 v1.14 套用——8-2 颜色令牌（白底·-soft 填充·角色色），按钮规则，画布网格与印章颜色，知识索引模块 v1.14 版，封面说明改为 v1.14 季节语句。
- v1.1 (2026-11-14)：反映角色评审——白底，测验答案位置分散，3D 视角按钮与方向键，鞍点滑块，鞍点对决的侧身闪避推广为负特征向量方向，生成式 AI 框补充来源，第 2 篇数字摘要标注步数，初学者阅读顺序说明与一句话直觉，单元尺寸适配方式注释，移动端卡片网格，实务框（动量·Adam·学习率计划），讲师用指南，替代封面徽章隐藏。

## 第 3 篇主要数值（说明用模型）

| 实验 | 数值 |
|---|---|
| 源 (x, y, z)：盒子计数（流出 − 流入）÷ 体积 · 公式 ∇·F | 3.00 · 3 |
| 加速流 (x, 0, 0)：箭头平行也会发散 | 1.00 |
| 漩涡 (−y, x, 0)：z 轴风车速度 · 旋度 | 1.00 · (0, 0, 2) |
| 从源头 0.5 秒后的颜料盒体积 | 4.48 倍 = e^(3 × 0.5) |
| 拉普拉斯算子：碗 · 圆顶 · 鞍面 x² + y² − 2z² | 6 · −6 · 0 |
| 对决猜对次数：果蝇（计算旋度）· 算盘宝（看外形） | 4/4 · 2/4 |

## 优化第一步主要数值（说明用示例值）

| 实验 | 数值 |
|---|---|
| ① 面包工厂（价格 2 万元）：最优产量 · 利润 | 10 批 · 4 万元（15 批则 −6 万元） |
| ① 停业点（AVC 最低）· 盈亏平衡点（ATC 最低） | 8.75 · 15.85（千元） |
| ① 对决三天利润合计：果蝇（MR = MC + 停业）· 算盘宝（MR = MC，总是开门） | −36.8 · −49.3（第 3 天 −60.0 vs −72.6） |
| ② 工厂（4 台机器）：人数 · 产量 · 利润 | 16 人 · 16 吨 · 40 万元 |
| ② 16 吨的最小成本 · λ = 边际成本 | 113.14 · 7.07（与多 1 吨的成本一致） |
| ② 对决验证误差：一次项 · 算盘宝（x₂²）· 果蝇（x₁·x₂） | 2.228 · 1.209 · 0.094 |

计划文档：`plan/最优化第一步_构成方案_v3.md`，封面说明：`plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ja"></a>

# 座標軸の上の器 ― 3Dマップで見るモデルの最適化

重みを座標軸に、誤差を高さにした3D地図の上でモデル最適化を見る研究室の解説です。微分が初めての方のための入門3編「最適化はじめの一歩」(⓪ 人工知能モデルでの最適化 → ① もしかして…微分がお好きですか? → ② 工場から人工知能まで)もあります。研究室スキル ai-lab-explainer v1.14(「昼の研究室」、白background)に従います。博士・助手のハル、ショウジョウバエ研究員、アバボットと、インターンのシア・モアが進行します。

- サイト: https://adminmrobo.github.io/optimization_3d_map/index.ja.html
- 執筆 安相善((株)M-Robo 代表)・[著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 一番上の「微分が初めてなら → 最適化はじめの一歩」の帯と難易度の顔表(ハルの表情4段階: 散歩・坂道・登山・岩壁)、その下に器の1〜3編。カード6枚すべてに予告の絵と難易度バッジ | — |
| 最適化はじめの一歩 ⓪(導入) | `first_step_0.html` | 人工知能モデルでの最適化 — 0.1 ニューロン一つの計算、0.2 反復学習ダッシュボード、0.3 訓練・検証の成績表、0.4 工場Bで立て直し(ピボッティング) → 「どちらに直すかは誰が教えてくれる?」で①編へつながる | — |
| 最適化はじめの一歩 ①(入門) | `first_step_1.html` | もしかして…微分がお好きですか? — プロローグ → 準備運動(傾きの復習) → 1章 なぜ使うか(瞬間の変化・限界・傾き0・偏微分/全微分) → 2章 歴史(年表・極限・限界革命) → 3章 パン工場(収入・費用・利益、MR = MC、操業停止点) | たくさん焼くほど利益は増える? → ショウジョウバエ勝ち (F) |
| 最適化はじめの一歩 ②(入門) | `first_step_2.html` | 4章 工場(人を一人増やす、ラグランジアンとλ = 限界費用、オイラーの定理、微分方程式) → 5章 人工知能(勾配降下とミニゲーム「器にボールを入れる」、連鎖律・誤差逆伝播、特徴量設計の非線形性 vs 相互作用、正則化項) → エピローグ(時間・費用は製造業編) | 二乗項を入れれば全部うまくいく? → ショウジョウバエ勝ち (F) |
| 第1編 数学編 | `1_math_map.html` | ① 断面と一歩 ② 勾配と法線(旗竿と影) ③ ヘッセ行列・固有値・歩幅の限界 ④ 鞍点(ポテトチップス) ⑤ ヤコビアンと誤差逆伝播 ⑥ 囲いに沿って歩く(ラグランジュの未定乗数、影の価格) | 傾き0なら底? → ショウジョウバエ勝ち (F) |
| 第2編 実験室編 | `2_experiment_lab.html` | ① バッチサイズ(ボール三つの競走) ② 学習率の限界 ③ 重み4,416個のネットワークの断面 ④ エポックと過学習 | 小さいバッチか、全部のバッチか → 条件付き (C) |
| 第3編 矢印の畑編(入門) | `3_arrow_field.html` | 本物のx・y・z三軸空間で ① 偏微分(温度計) ② 勾配(羅針盤・等位面) ③ 発散(網の箱・インク) ④ 回転(風車) ⑤ ラプラシアン(隣の六軒) | 見た目で風車が回るか分かる? → ショウジョウバエ勝ち (F) |

七つのページはすべて白背景の単一HTMLファイルです(外部リクエストはフォント一つ)。3Dは Canvas 2D で直接描いており、ドラッグや視点ボタン・矢印キーで回せます。ページ末尾に知識索引(`#kg`)とオントロジー・書誌パッケージ(`#export`)があります。

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方: 画面上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 元になった資料と著作権

- matharium のインフォグラフィック4枚(曲面ポテトチップスの幾何、ベクトル微分演算子、ナブラ(Del)演算子 — 第3編の下地、勾配・ヤコビアン・ヘッセ行列)、matheorems の動画(グラフ曲面のヤコビアンと法線)、Machine Learning from Scratch 第39話・第43話(Facebookリール) — ユーザーが提供した資料です。原本の図・動画・コードはこのリポジトリに入れておらず、3Dとグラフはすべて新しく描きました。
- 第39話・第43話の説明文の数値は、動画内のコードを移して実行し、そのまま再現されることを確認しました(第2編の定理の検証ボックス)。ページの実験は同じ発想で新しく書いたコードなので、数値は少し違います。
- 論文: Dauphin ほか(2014)、Li ほか(2018)、Rumelhart・Hinton・Williams(1986)、Goodfellow・Bengio・Courville(2016)、Goyal ほか(2017)、He ほか(2016)、Ioffe・Szegedy(2015)、Polyak(1964)、Kingma・Ba(2015)、Song・Ermon(2019)、Gonzalez・Woods(2018)、Knott(1911)。はじめの一歩編: Leibniz(1684)、Bussotti(2003)、Lemaréchal(2012)、Hoerl・Kennard(1970)、Flux(1894)・HET website、微積分の歴史資料(Il Giardino di Archimede、Wikipedia)。
- ユーザー提供資料(インフォグラフィック・動画)の元の投稿アドレス・投稿日は、まだ受け取れていないため「未確認」と記しました。
- キャラクター名・設定・絵は著作権者の安相善の許可なく使用できません。

## フォルダ

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

作り直し: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主な数値 (説明用モデル、シード固定)

| 実験 | 値 |
|---|---|
| ニューロン一つの器の底 (w, b)、誤差 | (2.00, 1.01), 1.037 |
| ヘッセ行列の固有値 · 学習率の限界 2/λmax | 1.99 · 5.99 · 0.334 |
| カード1,000枚を見た後の誤差: 全バッチ / バッチ10 | 8.020 / 1.068 |
| 100歩後の誤差: 全バッチ / バッチ100 / バッチ10 | 1.037 / 1.039 / 1.068 |
| 鞍点対決で止まった場所の誤差: ショウジョウバエ / アバボット | 0.000 / 1.000 |
| ニューラルネット(4·64·64·1、重み4,416個)20エポック後の検証誤差: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 過学習（訓練40個）：検証の最低エポック · 1,500エポック後の訓練 / 検証 | 5 · 0.0002 / 0.243 |

## 表紙

三つのページすべてに表紙の絵が入っています(`img/`、WebP 1600·960)。原本PNGは `img/src/` にあり、指示文は `COVER_PROMPTS_optimization_3d_map.md` です。

## 修正の内訳

- v2.8 (2026-11-22): 器の1〜3編に「AI判断コーナー — この答えをそのまま信じてよい?」を追加(対決の後、整理の前、上の目次に「AI判断」)。説明用に作ったAIの回答一つに誤った主張が3つ → まず自分で判断 → 折りたたみボックスで博士の判定と根拠の数字。1編: 学習率0.5(限界2 ÷ 5.99 ≈ 0.334、倍率約−2.0)・傾き0 = 底?・負の固有値。2編: 訓練誤差だけで最後のモデルを選ぶ(早期終了)・大きいバッチは常に良い?・「普通は0.1」。3編: (y, x, 0) の風車・サンプルの発散1?(実際は3)・円筒の角度の傾きはそのまま?(距離で割る)。
- v2.7 (2026-11-22): 器の1〜3編に研究室の拡張2次適用 — 数式が多いという意見を受け「言葉でまず、数字で一度、式は折りたたみ」。① 1編 ②〜⑥・3編 ①〜⑥の数式文を言葉で書き直し、元の式は「式で見ると(分からなくても大丈夫です)」折りたたみボックスへ(1編 ② 接線・外積、③ ヘッセ行列の対称・ニュートン、④ 双曲放物面、⑤ ヤコビアン、⑥ ラグランジュ条件・影の価格、対決の地形 / 3編 ⑥ 三つの座標系の勾配 など)。② オレンジの「数学の式が苦手な助手が代わりに聞きます」ボックス12個(1編 ①〜⑥、3編 ①・③・④・⑤・⑥) — 助手の質問 → 言葉でまず → 学校の数学の単元 → 数字で一度やってみる(番号つきの段階) → 式の部品の表(折りたたみ) → 助手のまとめ。数字はすべて計算し直して確認(例: 歩幅0.25・0.75・1.1の倍率0.5・−0.5・−1.2、円の上の x + y の最大1.414・λ 0.707、サンプルのボックス 0.024 ÷ 0.008 = 3)。③ 30秒の復習(1編 傾き・偏微分、3編 ∇・∂)、2編の3行ボックスに「式が分からなくても大丈夫です」。④ 実験の表示名を日本語に(「∂f/∂u」→「u方向の傾き」、「λ₁」→「曲がり1 (λ₁)」、「6 × (平均 − 中心) ÷ h² ≈ ∇²f」→「隣の平均で測った値」)、∇の表と3編のタグを名前が先に。⑤ 行間1.8。クイズ数・知識索引のノード数はそのまま。
- v2.6 (2026-11-22): ペルソナ再検査の補完課題1〜5を反映 — ② 整理の表を「言葉で言うと」を先に・式は後ろへ、ミニゲームのルール・エピローグのΣ・オイラー–ラグランジュの前に一言、5.4 凸性・4.2 等量線/等費用線の解説、「なぜこの方法を使うか」ボックスは携帯(760px以下)では折りたたみで開始、業務ボックス2か所(① 3.3 閑散期のライン稼働、② 4.2 納品量が決まった見積もり)。⓪ ピクセル風の表紙 fs_cover_00 を反映(吹き出し「毎回どちらに直すの?」はHTMLの文字)。
- v2.5 (2026-11-22): 最初の一歩 ⓪(v1.2)・①(v1.6)・②(v1.4)に研究室拡張(ai-lab-extend)を適用 — 冒頭の「初めての方へ — このページを3行で」（何・なぜ・業務 + 略語・記号の解説）、数式のある段階20か所に「なぜこの方法を使うのか」と「数式が苦手な助手が代わりに聞きます」（学校数学の単元、式の部品表、検算した数字の例）、段階の対話20か所（アバボットの早まった結論を確かめる博士の質問を含む）。文言は `build/extend_data.py` → `build/extend.json` にまとめ、`build.js` が差し込みます。シリーズ全体で区画の単位語や梯子の表現を段階・位置・項目に変更（知識索引モジュール kgx.js の文言を含む）、「下から突き抜けて上る」→「下から上がって上へ越える」。② 下のリンク名を「もしかして… 微分好きですか？」に。
- v2.4 (2026-11-19): 第1歩 ⓪(v1.1)·①ペルソナ評価を反映 — ⓪ パラメータ規模を「数千億個以上」に修正、0.2の計算行を言葉（「wを上げる/下げる」）に変え、∂式は「数式で見る」で畳む、学習率・交差エントロピー・分布のずれ・誤報の解説、0.3の成績表に誤報の行と「検証で選んだ点数は楽観的」の一行、登場人物の帯、配置と無関係な図のタイトル。①(v1.5)の冒頭に ⓪ の一行要約。LECTURE_GUIDE を入門3時限（⓪ 時限表・クイズ正答表）に、⓪ 表紙の指示文 fs_cover_00 を追加。
- v2.3 (2026-11-18): 第1歩 ①の0章・序論（0.1〜0.4）を切り出し、導入編 **⓪ 人工知能モデルにおける最適化**（`first_step_0.html`、`build/p6.src.html`、知識索引 kg_6・refs_6・meta_6）を新設。①(v1.4)はタイトルを「もしかして… 微分はお好きですか？」に変え、プロローグから開始、②はタイトルを「工場から人工知能まで」に整理。シリーズ名は「最適化の第1歩」。目次に ⓪ カード（訓練誤差の地図と学習経路の予告、散歩）を追加。
- v2.1 (2026-11-18): 第1歩 ② 5.1にミニゲーム「歩幅ひとつでボールを器の底に入れろ」を新設 — θ ← θ − η∇L 一行で行う4判構成：1 丸い器（L = w₁² + w₂²、10歩、距離 (1 − 2η)倍 — η = 0.5 なら一度で、η > 1 なら跳ね出す）、2 細長い器（0.5w₁² + 4w₂²、25歩、急な軸が η < 0.25 を決め、緩やかな軸が歩数を決める、最高14歩）、3 霧（同じ器、器と穴を隠す、足元の −∇L 矢印と損失のみ、歩きの途中で η を変更可）、4 モメンタムのボール（0.5w₁² + 12.5w₂²、20歩、β = 0 では不可、η = 0.06・β = 0.7 で11歩）。星3段階（最大12個、ブラウザに保存）、判定ごとにハル・モア・博士の解説、歩ごとに式を記録。クイズ1問（急な軸が歩幅の限界を決める）、code/check_game51.js で検算、LECTURE_GUIDE の正答表を更新。
- v2.0 (2026-11-18): 3編(v1.2) ⑥「自ら曲がる座標 — 円柱・球面での ∇」を新設、シリーズ最高難度「ヘルゲート」（ハル E21 滝の涙、img/diff_haru_5.webp）。3Dの実験 — 直交・円柱・球面を切り替えても ∇V の矢印はそのまま（差 0°）、単位ベクトルと成分だけが変わり、倍率を忘れた矢印（橙の点線）が狂う角度。弧長 r·Δθ の実験、倍率 (1, r, 1)・(1, r, r sin θ)、表記の注意（θ：円柱は方位角、球面は極角、本ごとに θ・φ が変わる）、r = 0・sin θ = 0 の仮定、特性スケーリング・自然勾配への接続、クイズ2問、出典 [6] @matheorems（構成のみ参考、新たに描画）。目次：3編カードにヘルゲートのバッジ、難度説明にヘルゲートの一行。code/check_numbers3.js に ⑥ の検算を追加。
- v1.9 (2026-11-16): 1編(v1.5) ⑥「囲いに沿って歩く — ラグランジュの乗数」を新設 — 3Dの曲面上に円形の制約曲線（赤）と最適点、上から見た等高線での ∇f・∇g の角度実験（曲がった地面 / 例題 f = x + y）、候補2つ（最大・最小）と ∇g ≠ 0 の仮定、n + 1 個の式、λ = 影の価格（囲いを広げると df*/dc = λ）の実験、表記の注意（③の固有値 λ と区別）、クイズ2問、出典 [19] matharium「Lagrange Multipliers」（構成のみ参考、新たに描画）。第1歩 ② 4.2・5.4 から1編 ⑥ への橋渡し。code/check_numbers.js に ⑥ の検算を追加。
- v1.8.2 (2026-11-16): 第1歩 ①・② のカードのプレビューを1〜3編と同じ3Dの地図に差し替え — ① 丘の曲面の接線と傾きゼロの頂上、② 生産量の曲面 Q = 2√(LK) 上の機械4台の断面と L = 16人。
- v1.8.1 (2026-11-16): 難度バッジの再配分 — 器の1編は坂道、2編は登山、3編は岩壁（編の番号が大きいほど難しく）。3編カードの「入門」表記を削除。
- v1.8 (2026-11-16): 第1歩の名前を「最適化の第1歩 — 微分から始めよう」に変更。第1歩 ① v1.3 — 0章・序論を新設: 0.1 ニューラルネットワークの大きな絵と神経細胞1つ（0.2・0.5・0.43 → 0.608、インフォグラフィックは順序のみ参考にし新たに描画）、0.2 バッテリーセルの不良ニューロンの反復学習ダッシュボード（3D誤差地図上の経路、訓練・検証誤差、歩ごとの傾きと直した量）、0.3 複数の側面の成績表（検証の最低は16歩 vs 300歩 — 訓練誤差は低いが不良1個を見逃す）、0.4 ピボッティング = 戻って整え直す（工場B: そのまま・最初から・続きから直す）、クイズ3問、出典 [10]・[11]。勾配の復習は「準備運動」に。目次：第1歩カード2枚にプレビュー図、5枚すべてにハルの表情による難度バッジ（img/diff_haru_1〜4.webp、fruitfly-lab-expressions E01・E09・E20・E24）。
- v1.7 (2026-11-16): 勾配・ヤコビアン・ヘシアンを反映 — 1編(v1.4)のまとめに3つの比較表と「3つをつなぐ線」（転置・ヘシアン = 勾配のヤコビアン・定符号の判定・表記）、③ ヘシアンの対称性（クレロー・シュワルツ）・ヘッセと シルヴェスター・ニュートン法と「ニュートンの一歩」ボタン（鞍点でも止まる）・クイズ1問、⑤ JVP・VJP、② ∇ の箱に ∇² の表記の注意、出典 [14]〜[18]。3編(v1.1) のラプラシアンの位置の表記の注意、第1歩 ②(v1.2) 5.3 → ヘシアンへの橋渡し。知識索引に主張を6つ追加、壊れていた出典の著者名（Wikipedia）を修正。
- v1.6.3 (2026-11-16): ahnboat.xyz のカードが目次（index.html）で開くように変更。第1歩 ① v1.2 — 3.1 の後に「たくさん売ったのに、なぜ残るお金が減るの？」の場面（シア・モア・ハル → アバボット「何判が一番儲かるか選ぶんですよ！」）、3.1 に「収入より費用が速く増えると利益は減る」の説明、対決を「損の出る日にも店を開けるか？」（操業停止点）に変えて、アバボットの気づきとつながるように。
- v1.6.2 (2026-11-16): 最適化の第1歩 ①・② のペルソナ監査を反映（両ページ v1.1）— エピローグの「オイラー方程式」を変分法のオイラー–ラグランジュ方程式・最適制御の最大原理に修正し「オイラーが3回」の区別を案内、5.1 学習率 0.95・0.5 の判定文を修正、5.4 λ と囲いの半径 c の対応を明記、4.4 勾配降下 = 慣性のない滑り、5.1 「傾き0を一度に解く公式がない」に理由を修正、5.3 非線形性の文の推敲、① 1684年を「初めて出版」に統一、1.2 割線の間隔 h = 1 を明記、スライダーと対決表の単位表記（千円・万円・円）、パン工場対決の「両方損」の判定の解説。
- v1.3 (2026-11-14): 表紙の絵3枚を反映（目次・1編・2編）。
- v1.2 (2026-11-14): 研究室スキル v1.14 を適用 — 8-2 色トークン（白背景・-soft の塗り・キャラクターの色）、ボタン規則、キャンバスの格子・スタンプの色、知識索引モジュール v1.14 版、表紙の指示文を v1.14 シーズンの一節に。
- v1.1 (2026-11-14): ペルソナ監査を反映 — 白背景、クイズの正答位置の分散、3D視点ボタン・矢印キー、ヤコビアンの点スライダー、鞍点対決の身を引く動きを負の固有ベクトル方向へ一般化、生成AI箱の出典補強、2編の数値要約に歩数の表記、入門者の順序案内・一行の直観、断面の大きさ合わせ方式の注釈、モバイルのカード格子、実務箱（モメンタム・Adam・学習率スケジュール）、講師用ガイド、代替表紙のバッジ非表示。

## 3編 主要数値（説明用モデル）

| 実験 | 値 |
|---|---|
| 湧き出し (x, y, z): 箱の収支 (出る − 入る) ÷ 体積 · 式 ∇·F | 3.00 · 3 |
| 加速する流れ (x, 0, 0): 矢印が平行でも発散 | 1.00 |
| 渦 (−y, x, 0): z軸の風車の速さ · 回転 | 1.00 · (0, 0, 2) |
| インクの箱の体積、湧き出しから0.5秒後 | 4.48倍 = e^(3 × 0.5) |
| ラプラシアン: お椀 · ドーム · 鞍 x² + y² − 2z² | 6 · −6 · 0 |
| 対決の正解数: 初期ショウジョウバエ（回転を計算） · アバボット（見た目） | 4/4 · 2/4 |

## 最適化の第1歩 主要数値（説明用の例示値）

| 実験 | 値 |
|---|---|
| ① パン工場（価格2万円）: 最適生産量 · 利益 | 10判 · 4万円（15判なら −6万円） |
| ① 操業停止点（AVC最低） · 損益分岐点（ATC最低） | 8.75 · 15.85（千円） |
| ① 対決3日の利益合計: ショウジョウバエ（MR = MC + 停止） · アバボット（MR = MC、常に開店） | −36.8 · −49.3（3日目 −60.0 vs −72.6） |
| ② 工場（機械4台）: 人数 · 生産 · 利益 | 16人 · 16トン · 40万円 |
| ② 16トンの最小費用 · λ = 限界費用 | 113.14 · 7.07（1トン増の費用と一致） |
| ② 対決の検証誤差: 一次の項 · アバボット（x₂²） · ショウジョウバエ（x₁·x₂） | 2.228 · 1.209 · 0.094 |

企画文書: `plan/最適化第一歩_構成案_v3.md`、表紙の指示文: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="uz"></a>

# Koordinata oʻqlaridagi idish — 3D xarita orqali model optimallashtirish

Og‘irliklarni koordinata o‘qlari, xatoni balandlik qilib olingan 3D xarita ustida model optimallashtirishni ko‘rsatadigan laboratoriya sharhi. Hosilani endi boshlaganlar uchun mo‘ljallangan uch qismli **«Optimallashtirish birinchi qadam»** (⓪ Sun’iy intellekt modelida optimallashtirish → ① Hosila yoqadimi? → ② Fabrikadan sun’iy intellektgacha) ham bor. Laboratoriya ko‘nikmasi ai-lab-explainer v1.14 («Kunduzgi laboratoriya», oq fon)ga amal qiladi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot, shuningdek stajyorlar Sia va Moa olib boradi.

- Sayt: https://adminmrobo.github.io/optimization_3d_map/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Tepadagi "Hosila birinchi marta bo‘lsa → Optimallashtirish birinchi qadam" tasmasi va Haruning yuz ifodasi bilan qiyinlik jadvali (sayr, ko‘tarilish, tog‘ tirmashish, qoya), undan keyin idish 1–3 qismlari. Oltita kartaning hammasida oldindan ko‘rish rasmi va qiyinlik belgisi bor | — |
| Optimallashtirish birinchi qadam ⓪ (kirish) | `first_step_0.html` | Sun’iy intellekt modelida optimallashtirish — 0.1 bitta neyronni hisoblash, 0.2 takroriy o‘rganish boshqaruv paneli, 0.3 mashq/tekshiruv baho varaqasi, 0.4 fabrika B da qayta yo‘nalish (pivot) → «Qaysi tomonga tuzatishni kim aytadi?» savoli bilan ① qismga bog‘lanadi | — |
| Optimallashtirish birinchi qadam ① (kirish) | `first_step_1.html` | Hosila yoqadimi? — prolog → isitish mashqi (qiyalikni takrorlash) → 1-bob nega kerak (lahzali o‘zgarish, chegara, qiyalik 0, xususiy/to‘liq hosila) → 2-bob tarix (xronologiya, limit, chegaraviy inqilob) → 3-bob non fabrikasi (daromad, xarajat, foyda, MR = MC, ishlab chiqarishni to‘xtatish nuqtasi) | Ko‘proq pishirsak foyda ko‘payadimi? → Pashsha g‘olib (F) |
| Optimallashtirish birinchi qadam ② (kirish) | `first_step_2.html` | 4-bob fabrika (yana bir odam, Lagranjian va λ = chegaraviy xarajat, Eyler teoremasi, differensial tenglamalar) → 5-bob sun’iy intellekt (pastga tushish va «idishga to‘p solish» mini o‘yini, zanjir qoidasi va teskari tarqalish, xususiyat muhandisligi: nochiziqlilik va o‘zaro ta’sir, muntazamlashtirish) → epilog (vaqt va xarajat — ishlab chiqarish qismida) | Faqat kvadrat had qo‘shsak hammasi hal bo‘ladimi? → Pashsha g‘olib (F) |
| 1-qism matematika | `1_math_map.html` | ① Kesim va bir qadam ② Gradiyent va normal (bayroq va soya) ③ Gessian, xos qiymatlar va qadam chegarasi ④ Egar nuqtasi (kartoshka chipsi) ⑤ Yakobian va teskari tarqalish ⑥ To‘siq bo‘ylab yurish (Lagranj ko‘paytuvchisi, soya narxi) | Gradiyent 0 bo‘lsa tubmi? → Pashsha g‘olib (F) |
| 2-qism tajriba laboratoriyasi | `2_experiment_lab.html` | ① Paket oʻlchami (uchta toʻp poygasi) ② Oʻrganish tezligi chegarasi ③ 4416 vaznli neyron tarmoq kesimi ④ Davr va haddan tashqari moslashish | Kichik paketmi, to‘liq paketmi → shartli (C) |
| 3-qism o‘q maydoni (kirish) | `3_arrow_field.html` | Haqiqiy x·y·z uch o‘qli fazoda ① xususiy hosila (termometr) ② gradiyent (kompas, sath yuzasi) ③ divergensiya (to‘r qutisi, bo‘yoq) ④ rotor (parrak) ⑤ Laplasian (oltita qo‘shni uy) | Tashqi ko‘rinishdan parrak aylanayotganini bilsa bo‘ladimi? → Pashsha g‘olib (F) |

Yetti sahifaning hammasi oq fonli yagona HTML fayl (tashqi so‘rov — bitta shrift). 3D Canvas 2D bilan chizilgan, sudrab yoki ko‘rinish tugmalari va o‘q tugmalari bilan aylantiriladi. Sahifa oxirida bilim indeksi (`#kg`) va ontologiya-bibliografiya to‘plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili bilan kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tarjima fayli `nom.til_kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Asos materiallar va mualliflik huquqi

- matharium infografika 4 varaq (egri chipsning geometriyasi, vektor differensial operatorlari, nabla (Del) operatori — 3-qismning asosi, gradiyent·Yakobian·Gessian), matheorems video (grafik sirtining Yakobiani va normali), Machine Learning from Scratch 39 va 43-qismlar (Facebook rilslari) — foydalanuvchi taqdim etgan materiallar. Asl rasm, video va kod bu omborga joylanmagan, 3D va grafiklarning hammasi qayta chizilgan.
- 39 va 43-qism tavsifidagi sonlar videodagi kod ko‘chirilib ishga tushirilganda aynan takrorlangani tekshirilgan (2-qism xulosasidagi tekshiruv qutisi). Sahifadagi tajribalar xuddi shu g‘oya bo‘yicha qayta yozilgan kod bilan, shuning uchun sonlar biroz farq qiladi.
- Maqolalar: Dauphin va boshq. (2014), Li va boshq. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal va boshq. (2017), He va boshq. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Birinchi qadam qismi: Leybnits (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) va HET veb-sayti, hisob tarixi manbalari (Il Giardino di Archimede, Wikipedia).
- Foydalanuvchi taqdim etgan materiallarning (infografika va video) asl post manzili va sanasi hali olinmagan, shuning uchun "aniqlanmagan" deb yozilgan.
- Qahramon nomlari, sozlamalari va rasmlardan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

## Papka

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Qayta yaratish: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Asosiy sonlar (tushuntirish modeli, tasodif qiymati belgilangan)

| Tajriba | Qiymat |
|---|---|
| Bitta neyron idishi tubi (w, b), xato | (2.00, 1.01), 1.037 |
| Gessian xos qiymatlari · o‘rganish tezligi chegarasi 2/λmax | 1.99 · 5.99 · 0.334 |
| 1000 karta koʻrilgandan keyingi xato: toʻliq paket / paket 10 | 8.020 / 1.068 |
| 100 qadamdan keyin xato: to‘liq paket / paket 100 / paket 10 | 1.037 / 1.039 / 1.068 |
| Egar bellashuvida to‘xtagan joy xatosi: pashsha / AbaBot | 0.000 / 1.000 |
| Neyron tarmoq (4·64·64·1, 4416 ta vazn) 20 davrdan keyin tekshiruv xatosi: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Ortiqcha moslashish (mashq 40 ta): tekshiruv eng past davr · 1 500 davrdan keyin mashq / tekshiruv | 5 · 0.0002 / 0.243 |

## Muqova

Uchala sahifada ham muqova rasmi bor (`img/`, WebP 1600·960). Asl PNG fayllar `img/src/` da, ko‘rsatma `COVER_PROMPTS_optimization_3d_map.md` da.

## Tuzatishlar tarixi

- v2.8 (2026-11-22): 1–3 qismlarga "AI hukmi — bu javobga shunchaki ishonsa bo‘ladimi?" bo‘limi qo‘shildi (bellashuvdan keyin, xulosadan oldin, yuqori mundarijada "AI hukmi"). Tuzilgan AI javobida uchta noto‘g‘ri da’vo → avval o‘zingiz hukm qiling → yig‘iladigan qutida doktor hukmi va raqamli asos. 1-qism: o‘rganish tezligi 0.5 (chegara 2 ÷ 5.99 ≈ 0.334, koeffitsient taxminan −2.0), gradiyent 0 = tub?, manfiy xos qiymat. 2-qism: faqat mashq xatosiga qarab oxirgi modelni tanlash (erta to‘xtash), katta paket har doim yaxshimi?, "odatda 0.1". 3-qism: (y, x, 0) parrak, manba divergensiyasi 1? (aslida 3), silindrik burchak gradiyentni o‘zgartiradimi? (masofaga bo‘linadi).
- v2.7 (2026-11-22): 1–3 qismlarga laboratoriyaning ikkinchi kengaytirilishi qo‘llandi — formulalar ko‘p degan fikrga ko‘ra "avval so‘z, keyin bir marta raqam, formula yig‘iladigan bo‘limda". ① 1-qism ②–⑥ va 3-qism ①–⑥ dagi formula gaplari so‘z bilan qayta yozildi, asl formulalar «Formula bilan (bilmasangiz ham bo‘ladi)» yig‘iladigan qutida (1-qism ② urinma va tashqi ko‘paytma, ③ Gessian simmetriyasi va Nyuton, ④ giperbolik paraboloid, ⑤ Yakobian, ⑥ Lagranj sharti va soya narxi, bellashuv xaritasi; 3-qism ⑥ uch koordinata tizimidagi gradiyent va b.). ② Sariq "yordamchi formula so‘rasa, doktor javob beradi" qutilari 12 ta (1-qism ①–⑥, 3-qism ①, ③, ④, ⑤, ⑥) — yordamchi savoli → avval so‘z bilan → maktab matematikasi mavzusi → raqam bilan bir marta sinab ko‘rish (raqamlangan bosqichlar) → formula bo‘laklari jadvali (yig‘iladigan) → yordamchining xulosasi. Barcha raqamlar qayta hisoblab tekshirildi (masalan, qadam 0.25·0.75·1.1 koeffitsientlari 0.5·−0.5·−1.2, aylanadagi x + y maksimumi 1.414·λ 0.707, manba qutisi 0.024 ÷ 0.008 = 3). ③ 30 soniyalik takrorlash (1-qism gradiyent va qisman hosila, 3-qism ∇ va ∂), 2-qismning 3 qatorli qutisiga "formulani bilmasangiz ham bo‘ladi" qo‘shildi. ④ Tajriba belgilari o‘zbekchada ("∂f/∂u" → "u yo‘nalishidagi qiyalik", "λ₁" → "egrilik 1 (λ₁)", "6 × (o‘rta − markaz) ÷ h² ≈ ∇²f" → "qo‘shnilar o‘rtachasi bilan o‘lchangan qiymat"), ∇ jadvali va 3-qism teglari avval nom bilan. ⑤ Qator oralig‘i 1.8. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v2.6 (2026-11-22): shaxs tekshiruvi bo‘yicha 1–5 vazifalar kiritildi — ② jadvallar avval "so‘z bilan", formulalar keyin; mini o‘yin qoidasi, epilog Σ va Eyler–Lagranj oldiga bir qator so‘z; 5.4 qavariqlik; 4.2 tekislik/xarajat chizig‘i izohi; "Nega bu usul" qutisi telefonda (760px dan kichik) yig‘ilgan holda ochiladi; ikkita ish qutisi (① 3.3 past mavsumda liniyani ishga tushirish, ② 4.2 yetkazib berish hajmi belgilangan taklif). ⓪ piksel uslubidagi muqova fs_cover_00 qo‘llandi (nutq pufagi "har safar qaysi tomonga tuzatasiz?" HTML matni).
- v2.5 (2026-11-22): birinchi qadamlar ⓪(v1.2)·①(v1.6)·②(v1.4) ga laboratoriya kengaytmasi (ai-lab-extend) qoʻllandi — sarlavha ostidagi «Birinchi marta kelganlar uchun — bu sahifa 3 qatorda» (nima·nega·ish, qisqartma va belgilar izohi), formula bor 20 bosqichning har birida «Nega bu usul?» va «Matematikadan qiynalayotgan yordamchi oʻrniga soʻraydi» (maktab matematikasi boʻlimi, formula boʻlaklari jadvali, tekshirilgan raqamli misol), 20 ta bosqich muloqoti (AbaBot shoshqaloq xulosasini tekshiruvchi doktor savoli bilan). Matnlar `build/extend_data.py` → `build/extend.json` ga yigʻilib `build.js` tomonidan qoʻyiladi. Butun seriyada boʻlim birliklari va pogʻona iboralari bosqich, oʻrin, band bilan almashtirildi (bilimlar indeksi moduli kgx.js matnlari ham), "pastdan teshib chiqib" → "pastdan chiqib yuqoriga oʻtib". ② Quyidagi havola nomi «Balki… hosila yoqadimi?» deb oʻzgartirildi.
- v2.4 (2026-11-19): Birinchi qadam ⓪ (v1.1) · ① persona bahosi aks ettirildi — ⓪ parametrlar miqyosi «yuz milliardlab» deb toʻgʻrilandi, 0.2 hisob qatori soʻzga aylantirildi («w ni koʻtaramiz/tushiramiz»), ∂ formulasi «formula sifatida koʻrish» ga yigʻildi, oʻrganish tezligi, kross-entropiya, taqsimot siljishi va yolgʻon signal izohlari, 0.3 natijalar jadvaliga yolgʻon signal qatori va «tekshiruv bilan tanlangan ball optimistik» degan bir qator, qahramonlar belgisi, joylashuvga bogʻliq boʻlmagan rasm sarlavhasi. ① (v1.5) boshiga ⓪ ning bir qatorli xulosasi. LECTURE_GUIDE kirish 3 darsga (⓪ dars jadvali, test javoblari jadvali) aylantirildi, ⓪ muqova koʻrsatmasi fs_cover_00 qoʻshildi.
- v2.3 (2026-11-18): Birinchi qadam ① ning 0-bob kirishi (0.1–0.4) ajratilib, kirish qismi **⓪ Sun'iy intellekt modellarida optimallashtirish** (`first_step_0.html`, `build/p6.src.html`, bilimlar indeksi kg_6 · refs_6 · meta_6) sifatida yaratildi. ① (v1.4) sarlavhasi «Balki… hosilani yoqtirasizmi?» ga oʻzgartirildi va prologdan boshlanadi, ② sarlavhasi «Fabrikadan sun'iy intellektgacha» qilib tartiblandi. Seriya nomi «Optimallashtirish birinchi qadam». Mundarijaga ⓪ kartasi qoʻshildi (oʻquv xato xaritasi va oʻrganish yoʻlini oldindan koʻrish, sayohat).
- v2.1 (2026-11-18): Birinchi qadam ② 5.1 ga mini o'yin «Bitta qadam bilan to'pni idish tubiga tushiring» qo'shildi — θ ← θ − η∇L bir qatorda 4 bosqichli tuzilma: 1 Dumaloq idish (L = w₁² + w₂², 10 qadam, masofa (1 − 2η) marta — η = 0.5 bo'lsa bir zumda, η > 1 bo'lsa sakrab chiqadi), 2 Cho'zinchoq idish (0.5w₁² + 4w₂², 25 qadam, tik o'q η < 0.25 ni belgilaydi, yassi o'q qadam sonini belgilaydi, eng yaxshi 14 qadam), 3 Tuman (xuddi shu idish, idish va teshik yashirin, oyoq ostida −∇L o'qi va faqat yo'qotish, qadam davomida η ni o'zgartirish mumkin), 4 Momentum to'p (0.5w₁² + 12.5w₂², 20 qadam, β = 0 bo'lsa imkonsiz, η = 0.06·β = 0.7 bo'lsa 11 qadam). 3 bosqichli yulduz (12 tagacha, brauzerda saqlanadi), har bir hukmda Haru, Moa va doktor sharhi, har qadamda formula yozuvi. Test 1 savol (tik o'q qadam chegarasini belgilaydi), code/check_game51.js tekshiruvi, LECTURE_GUIDE javoblar jadvali yangilandi.
- v2.0 (2026-11-18): 3-qism (v1.2) ⑥ «O'z-o'zidan egiluvchi koordinatalar — silindr va sferada ∇» qo'shildi, seriyaning eng qiyin «Jahannam darvozasi» darajasi (Haru E21 sharshara ko'z yoshlari, img/diff_haru_5.webp). 3D tajriba — dekart, silindrik va sferik almashtirilganda ham ∇V o'qi o'zgarmaydi (farq 0°), faqat birlik vektorlar va komponentlar o'zgaradi, miqyosni unutgan o'q (sariq nuqtali chiziq) burchagi buziladi. Yoy uzunligi r·Δθ tajribasi, miqyos (1, r, 1)·(1, r, r sin θ), belgilar haqida ogohlantirish (θ: silindrda azimut, sferada qutb burchagi, kitoblarda θ·φ almashinadi), r = 0 · sin θ = 0 taxmini, xususiyat masshtablash va tabiiy gradiyent bilan bog'lanish, 2 savol test, manba [6] @matheorems (faqat tuzilishi, yangidan chizilgan). Mundarija: 3-qism kartasida «Jahannam darvozasi» nishoni, qiyinlik tavsifida bir qator. code/check_numbers3.js ga ⑥ tekshiruvi qo'shildi.
- v1.9 (2026-11-16): 1-qism (v1.5) ⑥ «Devor bo'ylab yurish — Lagranj ko'paytuvchisi» qo'shildi — 3D sirt ustida aylana shakldagi cheklov egri chizig'i (qizil) va optimal nuqta, tepadan ko'ringan sath chiziqlarida ∇f va ∇g orasidagi burchak tajribasi (egri yer / misol f = x + y), ikki nomzod (maksimum va minimum) va ∇g ≠ 0 taxmini, n + 1 tenglama, λ = soya narxi (devorni kengaytirsangiz df*/dc = λ) tajribasi, belgilar haqida ogohlantirish (③ dagi xos qiymat λ dan farqi), 2 savol test, manba [19] matharium «Lagrange Multipliers» (faqat tuzilishi, yangidan chizilgan). Birinchi qadam ② 4.2 va 5.4 dan 1-qism ⑥ ga ko'prik. code/check_numbers.js ga ⑥ tekshiruvi qo'shildi.
- v1.8.2 (2026-11-16): Birinchi qadam ①·② kartalaridagi oldindan ko'rish 1–3 qismlar bilan bir xil 3D xaritaga almashtirildi — ① tepalik sirtining urinmasi va nol qiyalikli cho'qqi, ② Q = 2√(LK) ishlab chiqarish sirti ustida 4 mashina kesimi va L = 16 kishi.
- v1.8.1 (2026-11-16): Qiyinlik nishonlari qayta taqsimlandi — idish 1-qism ko'tarilish, 2-qism tog' ko'tarilishi, 3-qism qoyaga chiqish (qism raqami katta bo'lsa qiyinroq). 3-qism kartasidagi «boshlang'ich» yozuvi olib tashlandi.
- v1.8 (2026-11-16): Birinchi qadam nomi «Optimallashtirish birinchi qadam — hosiladan boshlash» deb o'zgartirildi. Birinchi qadam ① v1.3 — 0-bob kirish qo'shildi: 0.1 neyron tarmoqning katta manzarasi va bitta neyron (0.2·0.5·0.43 → 0.608, infografikadan faqat ketma-ketlik olindi, yangidan chizilgan), 0.2 batareya xujayrasidagi nosoz neyronning takroriy o'rganish boshqaruv paneli (3D xato xaritasi ustidagi yo'l, o'quv va tekshiruv xatosi, har qadamda gradiyent va tuzatilgan miqdor), 0.3 ko'p tomonli natijalar jadvali (tekshiruv minimumi 16 qadam va 300 qadam — o'quv xatosi past, lekin 1 ta nosozni o'tkazib yuborgan), 0.4 Pivoting = orqaga qaytib qayta sozlash (3-fabrika: o'sha holda, boshidan, davom ettirib tuzatish), test 3 savol, manba [10]·[11]. Gradiyent takrori «isitish mashqi» deb nomlandi. Mundarija: birinchi qadam ikki kartasida oldindan ko'rish rasmi, besh kartaning hammasida Haru yuz ifodasi qiyinlik nishoni (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Gradiyent, Yakobian va Gessian aks ettirildi — 1-qism (v1.4) xulosasiga uchta taqqoslash jadvali va «uchalasini bog'lovchi chiziq» (transpozitsiya · Gessian = gradiyentning Yakobiani · musbat aniqlik aniqlash · belgilar), ③ Gessian simmetriyasi (Klero · Shvarts) · Gessian va Sylvester · Nyuton usuli «Nyuton qadami» tugmasi (egarda ham to'xtaydi) · 1 savol test, ⑤ JVP·VJP, ② ∇ qutisiga ∇² belgisi haqida ogohlantirish, manbalar [14]~[18]. 3-qism (v1.1) Laplasian joyi belgisi haqida ogohlantirish, birinchi qadam ② (v1.2) 5.3 → Gessian ko'prigi. Bilimlar indeksiga 6 ta da'vo qo'shildi, buzilgan manba muallifi (Wikipedia) tuzatildi.
- v1.6.3 (2026-11-16): ahnboat.xyz kartasi mundarija (index.html) sifatida ochiladigan qilindi. Birinchi qadam ① v1.2 — 3.1 dan keyin «Ko'p sotdik, lekin qo'lga tushgan pul nega kamaydi?» sahnasi (Siya · Moa · Haru → AbaBot «Eng ko'p foyda beradigan sonni tanlaymiz!»), 3.1 ga «Daromad xarajatdan tezroq o'ssa foyda kamayadi» tushuntirishi, bellashuv «Zarar ko'rgan kunlarda ham eshikni ochamizmi?» (ishlab chiqarishni to'xtatish nuqtasi) qilib o'zgartirildi, AbaBot ning anglashi bilan bog'landi.
- v1.6.2 (2026-11-16): Optimallashtirish birinchi qadam ①·② persona auditi aks ettirildi (ikki sahifa v1.1) — epilogdagi «Eyler tenglamasi» variatsion hisobning Eyler–Lagranj tenglamasi va optimal boshqaruvning maksimal printsipi deb tuzatildi, «Eyler uch marta» farqi izohlandi, 5.1 o'rganish tezligi 0.95 va 0.5 hukm matni tuzatildi, 5.4 λ va devor radiusi c juftligi aniq qilindi, 4.4 gradiyent tushishi = inertsiyasiz sirpanish, 5.1 «gradiyent nolini bir zumda topadigan formula yo'q» deb sabab tuzatildi, 5.3 chiziqsizlik jumlasi silliqlandi, ① 1684 «birinchi nashr» deb birxillashtirildi, 1.2 vatar oralig'i h = 1 aniqlandi, sürgichlar va bellashuv jadvali birliklari belgilandi (ming von · o'n ming von · von), non fabrikasi bellashuvidagi «ikkalasi ham zarar» hukmi sharhlandi.
- v1.3 (2026-11-14): Muqova uchta rasm aks ettirildi (mundarija, 1-qism va 2-qism).
- v1.2 (2026-11-14): Laboratoriya ko'nikmasi v1.14 qo'llandi — 8-2 rang tokenlari (oq fon · -soft to'ldirish · qahramon ranglari), tugma qoidalari, kanvas to'ri va muhr ranglari, bilimlar indeksi moduli v1.14 varianti, muqova ko'rsatmasi v1.14 mavsum iborasiga.
- v1.1 (2026-11-14): persona auditi aks ettirildi — oq fon, test javoblarini tarqatish, 3D ko'rinish tugmalari va o'q tugmalari, nuqta sürgichi yakobian, egar bellashuvining chetga chiqishi manfiy xos vektor yo'nalishiga umumlashtirildi, generativ AI qutisi manbalari kuchaytirildi, 2-qism raqamli xulosasiga qadamlar soni yozuvi, yangi boshlovchilar tartibi va bir qatorli intuitsiya, kesim o'lchami moslash usuli izohi, mobil karta to'ri, amaliy qutilar (momentum · Adam · o'rganish tezligi jadvali), o'qituvchi uchun qo'llanma, zaxira muqova nishoni yashirildi.

## 3-qism asosiy raqamlari (tushuntirish modeli)

| Tajriba | Qiymat |
|---|---|
| Manba (x, y, z): quti hisobi (chiqqan − kirgan) ÷ hajm · formula ∇·F | 3.00 · 3 |
| Tezlashuvchi oqim (x, 0, 0): o'qlar parallel bo'lsa ham tarqalish | 1.00 |
| Girdob (−y, x, 0): z o'qi shamol g'ildiragi tezligi · aylanish | 1.00 · (0, 0, 2) |
| Bo'yoq qutisi hajmi, manbadan 0.5 soniya keyin | 4.48 marta = e^(3 × 0.5) |
| Laplasian: idish · gumbaz · egar x² + y² − 2z² | 6 · −6 · 0 |
| Bellashuvda to'g'ri topilgan: drozofila (aylanish hisobi) · AbaBot (tashqi ko'rinish) | 4/4 · 2/4 |

## Birinchi qadam asosiy raqamlari (tushuntirish uchun misol qiymatlar)

| Tajriba | Qiymat |
|---|---|
| ① Non fabrikasi (narx 20 ming von): eng yaxshi ishlab chiqarish · foyda | 10 partiya · 40 ming von (15 partiya bo'lsa −60 ming von) |
| ① Ishlab chiqarishni to'xtatish nuqtasi (AVC minimum) · Zarar-foyda tenglik nuqtasi (ATC minimum) | 8.75 · 15.85 (ming von) |
| ① Uch kunlik bellashuv foydasi yig'indisi: drozofila (MR = MC + to'xtatish) · AbaBot (MR = MC, doim ochiq) | −36.8 · −49.3 (3-kuni −60.0 va −72.6) |
| ② Fabrika (4 mashina): odamlar soni · ishlab chiqarish · foyda | 16 kishi · 16 tonna · 400 ming von |
| ② 16 tonnaning eng kam xarajati · λ = chegaraviy xarajat | 113.14 · 7.07 (qo'shimcha 1 tonna xarajatiga mos) |
| ② Bellashuvda tekshiruv xatosi: birinchi tartib hadi · AbaBot (x₂²) · drozofila (x₁·x₂) | 2.228 · 1.209 · 0.094 |

계획 문서: `plan/최적화첫걸음_구성안_v3.md`, 표지 지시문: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ru"></a>

# Чаша на осях координат — оптимизация модели на 3D-карте

Комментарии лаборатории: оптимизация модели на 3D-карте, где веса — оси, а ошибка — высота. Есть также вводная серия **«Первый шаг к оптимизации»** для тех, кто впервые видит производные: ⓪ Оптимизация в моделях ИИ → ① А вы любите производные? → ② От фабрики до ИИ. Следует стилю ai-lab-explainer v1.14 («дневная лаборатория», белый фон). Ведут доктор, помощник Хару, исследователь-дрозофила, АбаБот и стажёры Сия и Моа.

- Сайт: https://adminmrobo.github.io/optimization_3d_map/index.ru.html
- Автор: Ан Санъсун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Сверху полоса «Впервые с производными? → Первый шаг к оптимизации» и значки сложности (лица Хару в четырёх степенях: прогулка, подъём, восхождение, скалолазание), ниже части 1–3 с карточками. Все шесть карточек имеют превью и значок сложности. | — |
| Первый шаг ⓪ (введение) | `first_step_0.html` | Оптимизация в моделях ИИ — 0.1 расчёт одного нейрона, 0.2 панель повторного обучения, 0.3 табель обучения и проверки, 0.4 перенастройка на фабрике B → «Как понять, куда исправлять?» ведёт к ① | — |
| Первый шаг ① (введение) | `first_step_1.html` | А вы любите производные? — пролог → разминка (повторение наклона) → глава 1 зачем (мгновенное изменение, предел, нулевой наклон, частная/полная производная) → глава 2 история (хронология, предел, предельная революция) → глава 3 хлебная фабрика (выручка, издержки, прибыль, MR = MC, точка остановки) | Чем больше печь, тем выгоднее? → дрозофила выигрывает (F) |
| Первый шаг ② (введение) | `first_step_2.html` | Глава 4 фабрика (ещё один работник, лагранжиан и λ = предельные издержки, теорема Эйлера, дифференциальные уравнения) → глава 5 ИИ (градиентный спуск и мини-игра «шарик в чашу», цепное правило и обратное распространение, конструирование признаков, регуляризация) → эпилог (время и издержки — в серии о производстве) | Достаточно ли добавить квадраты? → дрозофила выигрывает (F) |
| Часть 1 · Математика | `1_math_map.html` | ① Сечение и один шаг ② Градиент и нормаль (флагшток и тень) ③ Гессиан, собственные значения и предел шага ④ Седловая точка (чипсы) ⑤ Якобиан и обратное распространение ⑥ Идти вдоль ограды (множители Лагранжа, теневая цена) | Нулевой наклон — это дно? → дрозофила выигрывает (F) |
| Часть 2 · Лаборатория | `2_experiment_lab.html` | ① Размер батча (гонка трёх шариков) ② Предел скорости обучения ③ Срез нейросети с 4416 весами ④ Эпохи и переобучение | Маленький батч или полный? → условно (C) |
| Часть 3 · Поле стрелок (введение) | `3_arrow_field.html` | Настоящее пространство x, y, z: ① частная производная (термометр) ② градиент (компас, поверхности уровня) ③ дивергенция (коробка-сетка, краска) ④ ротор (флюгер) ⑤ лапласиан (шесть соседей) | Можно ли по виду понять, крутится ли флюгер? → дрозофила выигрывает (F) |

Все семь страниц — один HTML-файл на белом фоне (внешний запрос — только шрифт). 3D нарисован на Canvas 2D; можно тянуть мышью или крутить кнопками вида и стрелками. Внизу страницы — указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Язык

Эта серия доступна в оригинале на корейском и в шести иностранных версиях.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется его версия. Если вы зашли по адресу перевода, страница откроется как есть.
- Можно добавить `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права

- Четыре инфографики matharium (геометрия поверхности «чипсы», векторные операторы дифференцирования, оператор набла — основа части 3, градиент·якобиан·гессиан), видео matheorems (якобиан и нормаль графа поверхности), Machine Learning from Scratch эпизоды 39 и 43 (Facebook Reels) — материалы, предоставленные пользователем. Исходные рисунки, видео и код в репозиторий не включены; все 3D-карты и графики нарисованы заново.
- Цифры из описаний эпизодов 39 и 43 проверены запуском кода из видео (сверка в блоке проверки части 2). Эксперименты на странице — новый код с теми же идеями, поэтому цифры немного отличаются.
- Статьи: Dauphin и др. (2014), Li и др. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal и др. (2017), He и др. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Вводная серия: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894), HET website, материалы по истории анализа (Il Giardino di Archimede, Wikipedia).
- Адреса и даты исходных публикаций инфографик и видео, предоставленных пользователем, пока не получены, поэтому указано «не подтверждено».
- Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ahn Sangsun.

## Папка

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Пересборка: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Основные числа (пояснительная модель, фиксированное зерно)

| Эксперимент | Значение |
|---|---|
| Дно чаши одного нейрона (w, b), ошибка | (2.00, 1.01), 1.037 |
| Собственные значения гессиана · предел скорости обучения 2/λmax | 1.99 · 5.99 · 0.334 |
| Ошибка после просмотра 1000 карточек: полный батч / батч 10 | 8.020 / 1.068 |
| Ошибка после 100 шагов: полный батч / батч 100 / батч 10 | 1.037 / 1.039 / 1.068 |
| Ошибка в точке остановки у седла: дрозофила / АбаБот | 0.000 / 1.000 |
| Ошибка на валидации нейросети (4·64·64·1, 4416 весов) за 20 эпох: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Переобучение (40 примеров для обучения): эпоха минимума проверки · после 1 500 эпох обучение / проверка | 5 · 0.0002 / 0.243 |

## Обложки

У всех трёх страниц есть обложки (`img/`, WebP 1600·960). Исходные PNG лежат в `img/src/`, описание промптов — в `COVER_PROMPTS_optimization_3d_map.md`.

## Изменения

- v2.8 (2026-11-22): в главах 1–3 добавлен «Угол ИИ — можно ли верить этому ответу?» (после поединка, перед итогами; в оглавлении вверху — «ИИ-суждение»). Один ответ ИИ, оформленный для объяснения, содержит три ложных утверждения → сначала свой вывод → в раскрывающемся блоке вердикт Доктора и числа-обоснования. Глава 1: шаг 0.5 (предел 2 ÷ 5.99 ≈ 0.334, множитель около −2.0), нулевой наклон = дно?, отрицательные собственные значения. Глава 2: выбор последней модели только по ошибке на обучении (ранняя остановка), «большой батч всегда лучше?», «обычно 0.1». Глава 3: спираль (y, x, 0), расходимость Сэма 1? (на самом деле 3), наклон цилиндра по углу без изменений? (делится на расстояние).
- v2.7 (2026-11-22): вторая волна расширения в главах 1–3 — по замечанию «формул много» принцип «сначала словами, потом числом, формулы в раскрывающемся блоке». ① Формулы в главах 1 и 3 (①–⑥) переписаны словами, исходные формулы убраны в «Если нужны формулы (можно пропустить)» (глава 1 ②: касательная и внешнее произведение, ③: симметрия гессиана и Ньютон, ④: гиперболический параболоид, ⑤: якобиан, ⑥: условие Лагранжа и теневая цена, поединок рельефа / глава 3 ⑥: три системы координат для градиента и т.д.). ② 12 оранжевых блоков «Ассистент спросит за тех, кто не любит формулы» (глава 1 ①–⑥, глава 3 ①, ③, ④, ⑤, ⑥): вопрос ассистента → сначала словами → раздел школьной математики → «Попробуем на числах» (нумерованные шаги) → таблица частей формулы (раскрывается) → итог ассистента. Все числа пересчитаны: шаги 0.25, 0.75, 1.1 с множителями 0.5, −0.5, −1.2; x + y на окружности максимум 1.414, λ 0.707; коробка Сэма 0.024 ÷ 0.008 = 3. ③ Повторение за 30 секунд (наклон и частные производные в главе 1, ∇ и ∂ в главе 3), в трёх строках главы 2 добавлено «формулы знать не обязательно». ④ Названия экспериментальных меток переведены на понятный язык («∂f/∂u» → «наклон по u», «λ₁» → «кривизна 1 (λ₁)», «6 × (среднее − центр) ÷ h² ≈ ∇²f» → «значение по среднему соседей»), в таблице ∇ и тегах главы 3 название идёт первым. ⑤ Межстрочный интервал 1.8. Число вопросов в викторине и узлов индекса знаний не изменилось.
- v2.6 (2026-11-22): учтены замечания персоны по 1–5 — ② в таблице итогов сначала «словами», формулы после; перед мини-игрой, Σ в эпилоге и уравнением Эйлера–Лагранжа добавлена фраза простыми словами; в 5.4 пояснение выпуклости, в 4.2 разбор линий равного объёма и равных издержек; блок «Почему выбираем этот метод» на телефоне (до 760px) свёрнут по умолчанию; два рабочих блока (① 3.3 работа в межсезонье, ② 4.2 смета с заданным объёмом поставки). ⓪ Добавлена обложка в стиле пиксель-арт fs_cover_00 (подпись в облачке «каждый раз в какую сторону поворачиваем?» — текст в HTML).
- v2.5 (2026-11-22): Первые шаги ⓪ (v1.2) · ① (v1.6) · ② (v1.4) получили расширение «Лаборатория» (ai-lab-extend): после заголовка добавлен блок «Для тех, кто здесь впервые — три строки об этой странице» (что это, зачем и для какой работы, плюс расшифровка сокращений и знаков), в 20 шагах с формулами добавлены «Зачем нужен этот метод» и «Ассистент, которому трудно даются формулы, спрашивает сам» (школьный раздел математики, таблица частей формулы, проверенные численные примеры), а также 20 диалогов по шагам (включая уточняющий вопрос Доктора, проверяющий поспешный вывод АбаБота). Тексты собраны в `build/extend_data.py` → `build/extend.json` и вставляются `build.js`. По всей серии слова для разделов заменены на «шаг», «место», «пункт» (включая текст модуля указателя знаний kgx.js), «пробиваясь снизу вверх» → «поднимаясь снизу и переваливая наверх». В ссылке внизу ② название изменено на «А вы любите производные?».
- v2.4 (2026-11-19): Первые шаги ⓪ (v1.1) и ① — учтены замечания персоны-оценщика: в ⓪ величина числа параметров исправлена на «сотни миллиардов и более», строка вычисления 0.2 переписана словами («увеличиваем w / уменьшаем w»), формула ∂ свёрнута в «Посмотреть формулу»; добавлены пояснения о скорости обучения, кросс-энтропии, сдвиге распределения и ложной тревоге; в табеле 0.3 — строка ложной тревоги и фраза «точность, выбранная по валидации, оптимистична»; добавлена полоска с персонажами; подпись к рисунку больше не зависит от раскладки. ① (v1.5) — в начале краткое резюме ⓪. LECTURE_GUIDE переписан как 3 занятия по вводному курсу (план занятий ⓪ и таблица ответов на викторину), добавлена инструкция к обложке fs_cover_00.
- v2.3 (2026-11-18): Вводную часть 0 (0.1–0.4) первого шага ① вынесли в новую вступительную часть **⓪ Оптимизация в моделях искусственного интеллекта** (`first_step_0.html`, `build/p6.src.html`, указатель знаний kg_6, refs_6, meta_6). ① (v1.4) переименован в «А вы любите производные?» и начинается с пролога; ② переименован в «От завода до искусственного интеллекта». Название серии: «Первые шаги оптимизации». В оглавление добавлена карточка ⓪ (предпросмотр карты ошибок обучения и траектории, прогулка).
- v2.1 (2026-11-18): В пункт 5.1 первого шага ② добавлена мини-игра «Одним шагом заведи мяч на дно чаши»: θ ← θ − η∇L в четырёх вариантах. 1 Круглая чаша (L = w₁² + w₂², 10 шагов, расстояние (1 − 2η) раз — при η = 0.5 сразу, при η > 1 выпрыгивает). 2 Вытянутая чаша (0.5w₁² + 4w₂², 25 шагов: крутая ось задаёт η < 0.25, пологая определяет число шагов, рекорд 14). 3 Туман (та же чаша, но скрыты контуры и дно, видны только стрелка −∇L под ногами и потеря, η можно менять на ходу). 4 Шар с инерцией (0.5w₁² + 12.5w₂², 20 шагов; при β = 0 невозможно, при η = 0.06, β = 0.7 — 11 шагов). Три звезды на уровень (до 12, сохраняются в браузере), после каждого результата — пояснения Рауля, Моа и Доктора, каждый шаг записывается формулой. Вопрос викторины (крутая ось задаёт предел шага), проверка code/check_game51.js, в LECTURE_GUIDE обновлена таблица ответов.
- v2.0 (2026-11-18): В части 3 (v1.2) добавлен пункт ⑥ «Криволинейные координаты сами меняются — ∇ на цилиндре и сфере». Это самый сложный уровень серии, «адский», Рауль на рисунке E21 с водопадом слёз (img/diff_haru_5.webp). 3D-эксперимент: при переключении декартовых, цилиндрических и сферических координат стрелка ∇V остаётся на месте (отклонение 0°), меняются только базисные векторы и компоненты; стрелка, в которой забыли масштабный множитель (оранжевый пунктир), отклоняется на угол. Эксперимент с длиной дуги r·Δθ, множители (1, r, 1) и (1, r, r sin θ), предупреждение о нотации (θ — азимут у цилиндра, полярный угол у сферы, в разных книгах θ и φ меняются местами), допущение r = 0, sin θ = 0, связь с масштабированием признаков и естественным градиентом, два вопроса викторины, источник [6] @matheorems (только композиция, рисунки новые). В оглавлении на карточке части 3 добавлен значок «адский», в описании сложности — строка про адский уровень. В code/check_numbers3.js добавлена проверка ⑥.
- v1.9 (2026-11-16): В части 1 (v1.5) добавлен пункт ⑥ «Идти вдоль ограды — множители Лагранжа». На 3D-поверхности показана кривая ограничения в форме окружности (красным) и оптимальная точка, на контурной карте сверху — эксперимент с углом между ∇f и ∇g (неровный участок / пример f = x + y), два кандидата (максимум и минимум) и допущение ∇g ≠ 0, система из n + 1 уравнения, λ = теневая цена (при расширении ограды df*/dc = λ), предупреждение о нотации (отличать от собственного значения λ в ③), два вопроса викторины, источник [19] matharium «Lagrange Multipliers» (только композиция, рисунки новые). В первых шагах ② в пп. 4.2 и 5.4 добавлен мост к ⑥ части 1. В code/check_numbers.js добавлена проверка ⑥.
- v1.8.2 (2026-11-16): Превью карточек ① и ② в первых шагах заменены на такие же 3D-карты, как в частях 1–3: ① — касательная к холму и вершина с нулевым наклоном; ② — сечения четырёх станков на поверхности выпуска Q = 2√(LK), при L = 16 рабочих.
- v1.8.1 (2026-11-16): Переназначены значки сложности — часть 1 «Спуск» (чаша), часть 2 «Восхождение», часть 3 «Скалолазание» (чем больше номер части, тем сложнее). Надпись «Вводный» на карточке части 3 удалена.
- v1.8 (2026-11-16): Название первых шагов изменено на «Первые шаги оптимизации — начиная с производных». Первые шаги ① v1.3 — добавлена вводная часть 0: 0.1 Общая картина нейросети и один нейрон (0.2 · 0.5 · 0.43 → 0.608; инфографика взята только как образец порядка, рисунок новый), 0.2 Динамическая панель обучения нейрона, отвечающего за бракованную ячейку батареи (траектория на 3D-карте ошибки, ошибка обучения и валидации, на каждом шаге — градиент и поправка), 0.3 Табель по нескольким показателям (минимум на валидации на 16-м шаге против 300-го — ошибка обучения низкая, но один брак пропущен), 0.4 «Пивотинг» = вернуться и перенастроиться заново (завод B: как есть, с нуля, продолжить с исправлением), три вопроса викторины, источники [10] и [11]. Повторение градиента переименовано в «разминку». В оглавлении на двух карточках первых шагов — превью-рисунки, на всех пяти карточках — значок сложности с мимикой Рауля (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Добавлены градиент, якобиан и гессиан — в части 1 (v1.4) в резюме добавлена таблица сравнения трёх объектов и «нить, связывающая их» (транспонирование и гессиан = якобиан градиента, определённость, обозначения), в ③ — симметрия гессиана (теоремы Клеро и Шварца), гессиан и метод Ньютона с кнопкой «шаг Ньютона» (останавливается и в седловой точке), один вопрос викторины; в ⑤ — JVP и VJP; в блоке ② — предупреждение о нотации ∇² для ∇, источники [14]–[18]. В части 3 (v1.1) — предупреждение о обозначении лапласиана, в первых шагах ② (v1.2) — мост от 5.3 к гессиану. В указатель знаний добавлено 6 утверждений, исправлено неверное имя автора в источнике (Wikipedia).
- v1.6.3 (2026-11-16): Карточка ahnboat.xyz теперь открывает оглавление (index.html). Первые шаги ① v1.2 — после пункта 3.1 добавлена сцена «Продали много, почему прибыль упала?» (Сия, Моа, Рауль → АбаБот: «Надо выбрать, какой выпуск даёт самую большую прибыль!»), в 3.1 добавлено объяснение «если затраты растут быстрее выручки, прибыль падает», а сражение переформулировано как «откроем ли завод в день, когда он работает в убыток?» (точка остановки производства), чтобы оно связывалось с открытием АбаБота.
- v1.6.2 (2026-11-16): Учтены замечания персоны-оценщика для первых шагов ① и ② (обе страницы v1.1): в эпилоге «уравнение Эйлера» исправлено на уравнение Эйлера–Лагранжа вариационного исчисления и принцип максимума для оптимального управления, добавлено пояснение о трёх разных «Эйлерах»; в 5.1 исправлены формулировки для скорости обучения 0.95 и 0.5; в 5.4 явно указана пара λ и радиус ограды c; в 4.4 градиентный спуск = скольжение без инерции; в 5.1 причина изменена на «нет формулы, которая сразу даёт решение для нулевого градиента»; в 5.3 доработано предложение о нелинейности; в ① 1684 год везде заменён на «первое издание»; в 1.2 явно указано h = 1 для секущей; в ползунках и таблицах сражений добавлены единицы (тыс. won, млн won, won); в сражении хлебного завода добавлено объяснение вердикта «оба в убытке».
- v1.3 (2026-11-14): Учтены три обложки (оглавление, часть 1 и часть 2).
- v1.2 (2026-11-14): Применён навык лаборатории v1.14 — цветовые токены раздела 8-2 (белый фон, заливка -soft, цвета персонажей), правила кнопок, сетка канваса и цвета отметок, модуль указателя знаний v1.14, инструкция к обложке в сезонной формулировке v1.14.
- v1.1 (2026-11-14): Учтены замечания персоны-оценщика — белый фон, распределение правильных ответов викторины по позициям, кнопки ракурса 3D и управление стрелками, ползунок точки для якобиана, обобщение «отхода» в седловом сражении на направление собственного вектора с отрицательным собственным значением, усиление источников в блоке генеративного ИИ, пояснение о количестве шагов в числовом резюме части 2, рекомендация порядка чтения для новичков и однострочная интуиция, комментарий о способе подгонки масштаба сечения, сетка карточек на мобильных, блоки практики (момент, Adam, расписания скорости обучения), методичка для преподавателя, скрытие значка на запасной обложке.

## Основные числа части 3 (поясняющая модель)

| Эксперимент | Значение |
|---|---|
| Источник (x, y, z): (вытекает − втекает) ÷ объём в ячейке · формула ∇·F | 3.00 · 3 |
| Ускоряющийся поток (x, 0, 0): стрелки параллельны, но дивергенция ненулевая | 1.00 |
| Вихрь (−y, x, 0): скорость вращения вокруг оси z · ротор | 1.00 · (0, 0, 2) |
| Объём капли краски, через 0.5 с от источника | в 4.48 раза = e^(3 × 0.5) |
| Лапласиан: чаша · купол · седло x² + y² − 2z² | 6 · −6 · 0 |
| Угаданных сражений: Моа (вычисление ротора) · АбаБот (по внешнему виду) | 4/4 · 2/4 |

## Основные числа первых шагов оптимизации (поясняющие примерные значения)

| Эксперимент | Значение |
|---|---|
| ① Хлебный завод (цена 20 тыс. won): оптимальный выпуск · прибыль | 10 штук · 40 тыс. won (при 15 штуках −60 тыс. won) |
| ① Точка остановки производства (минимум AVC) · точка безубыточности (минимум ATC) | 8.75 · 15.85 (тыс. won) |
| ① Сумма прибыли за три дня сражения: Моа (MR = MC + остановка) · АбаБот (MR = MC, всегда открыт) | −36.8 · −49.3 (на 3-й день −60.0 против −72.6) |
| ② Завод (4 станка): число рабочих · выпуск · прибыль | 16 рабочих · 16 т · 400 тыс. won |
| ② Минимальные издержки при 16 т · λ = предельные издержки | 113.14 · 7.07 (совпадает с добавочными издержками на 1 т) |
| ② Ошибка валидации в сражении: линейный член · АбаБот (x₂²) · Моа (x₁·x₂) | 2.228 · 1.209 · 0.094 |

계획 문서: `plan/최적화첫걸음_구성안_v3.md`, 표지 지시문: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="vi"></a>

# Cái bát trên hệ trục — tối ưu mô hình qua bản đồ 3D

Đây là bài giải thích của phòng thí nghiệm nhìn tối ưu mô hình trên bản đồ 3D với trọng số là trục tọa độ và sai số là độ cao. Cũng có **“Bước đầu tối ưu”** — ba phần nhập môn cho người mới về đạo hàm (⓪ Tối ưu trong mô hình AI → ① Bạn có thích đạo hàm không? → ② Từ xưởng đến AI). Theo kỹ năng ai-lab-explainer v1.14 (“Phòng thí nghiệm ban ngày”, nền trắng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot cùng thực tập sinh Sia và Moa dẫn dắt.

- Trang: https://adminmrobo.github.io/optimization_3d_map/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Băng “Nếu đạo hàm còn mới với bạn → Bước đầu tối ưu” ở đầu trang và bảng khuôn mặt độ khó (bốn cấp biểu cảm của Haru: đi dạo, dốc lên, leo núi, vách đá), bên dưới là phần 1–3 bát. Sáu thẻ đều có ảnh xem trước và huy hiệu độ khó | — |
| Bước đầu tối ưu ⓪ (mở đầu) | `first_step_0.html` | Tối ưu trong mô hình AI — 0.1 tính một nơ-ron, 0.2 bảng điều khiển học lặp, 0.3 bảng điểm huấn luyện/kiểm định, 0.4 chỉnh lại hướng ở xưởng B (pivot) → nối sang ① bằng “Sửa theo hướng nào thì ai chỉ?” | — |
| Bước đầu tối ưu ① (nhập môn) | `first_step_1.html` | Bạn có thích đạo hàm không? — Lời mở đầu → khởi động (ôn độ dốc) → chương 1 vì sao dùng (biến thiên tức thời, cận biên, độ dốc 0, đạo hàm riêng/toàn phần) → chương 2 lịch sử (dòng thời gian, giới hạn, cách mạng cận biên) → chương 3 xưởng bánh (doanh thu, chi phí, lợi nhuận, MR = MC, điểm ngừng sản xuất) | Nướng càng nhiều thì lãi càng cao? → Ruồi giấm thắng (F) |
| Bước đầu tối ưu ② (nhập môn) | `first_step_2.html` | Chương 4 xưởng (thêm một người, Lagrangian và λ = chi phí cận biên, định lý Euler, phương trình vi phân) → chương 5 AI (hạ gradient và trò chơi nhỏ “thả bóng vào bát”, quy tắc dây chuyền và lan truyền ngược, kỹ thuật đặc trưng phi tuyến vs tương tác, số hạng điều chuẩn) → hậu ký (thời gian và chi phí thuộc phần sản xuất) | Chỉ thêm số hạng bình phương là đủ? → Ruồi giấm thắng (F) |
| Phần 1 Toán | `1_math_map.html` | ① Mặt cắt và một bước ② Gradient và pháp tuyến (cờ và bóng) ③ Hessian, trị riêng và giới hạn bước ④ Điểm yên ngựa (khoai tây chiên) ⑤ Jacobian và lan truyền ngược ⑥ Đi dọc hàng rào (nhân tử Lagrange, giá bóng) | Độ dốc 0 có phải đáy không? → Ruồi giấm thắng (F) |
| Phần 2 Phòng thí nghiệm | `2_experiment_lab.html` | ① Kích thước batch (đua ba quả bóng) ② Giới hạn tốc độ học ③ Mặt cắt mạng nơ-ron 4.416 trọng số ④ Epoch và quá khớp | Batch nhỏ hay batch đầy? → Có điều kiện (C) |
| Phần 3 Cánh đồng mũi tên (nhập môn) | `3_arrow_field.html` | Trong không gian ba trục x·y·z thật: ① đạo hàm riêng (nhiệt kế) ② gradient (la bàn và mặt đẳng trị) ③ phân kỳ (hộp lưới và mực) ④ xoáy (chong chóng) ⑤ Laplacian (sáu nhà hàng xóm) | Nhìn hình dạng có biết chong chóng có quay không? → Ruồi giấm thắng (F) |

Cả bảy trang đều là một file HTML nền trắng (ngoài một phông chữ). 3D vẽ trực tiếp bằng Canvas 2D; kéo hoặc dùng nút góc nhìn và phím mũi tên để xoay. Cuối trang có chỉ mục tri thức (`#kg`) và gói xuất ontology/thư mục (`#export`).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền

- Bốn infographic matharium (hình học yên khoai tây chiên bề mặt cong, toán tử đạo hàm vector, toán tử nabla (Del) — nền của phần 3, gradient–Jacobian–Hessian), video matheorems (Jacobian và pháp tuyến của mặt đồ thị), Machine Learning from Scratch tập 39 và 43 (Facebook Reels) — là tài liệu do người dùng cung cấp. Không đưa hình, video hay mã gốc vào kho này; 3D và đồ thị đều vẽ lại mới.
- Các con số trong phần mô tả tập 39 và 43 được xác nhận bằng cách chạy lại đúng mã trong video (hộp kiểm chứng phần 2). Thí nghiệm trên trang là mã viết lại theo cùng ý tưởng nên số hơi khác.
- Bài báo: Dauphin và cộng sự (2014), Li và cộng sự (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal và cộng sự (2017), He và cộng sự (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Bước đầu: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) và trang HET, tài liệu lịch sử giải tích (Il Giardino di Archimede, Wikipedia).
- Địa chỉ và ngày đăng gốc của các tài liệu do người dùng cung cấp (infographic, video) chưa nhận được nên ghi là “chưa xác minh”.
- Tên nhân vật, thiết lập và hình ảnh thuộc về tác giả Ahn Sangsun, không được dùng nếu không có sự cho phép.

## Thư mục

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Tạo lại: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Các số liệu chính (mô hình minh họa, hạt giống cố định)

| Thí nghiệm | Giá trị |
|---|---|
| Đáy bát của một nơ-ron (w, b), sai số | (2.00, 1.01), 1.037 |
| Trị riêng Hessian · giới hạn tốc độ học 2/λmax | 1.99 · 5.99 · 0.334 |
| Sai số sau 1.000 thẻ: batch đầy / batch 10 | 8.020 / 1.068 |
| Sai số sau 100 bước: batch đầy / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Sai số nơi dừng ở điểm yên ngựa: Ruồi giấm / AbaBot | 0.000 / 1.000 |
| Sai số kiểm định mạng nơ-ron (4·64·64·1, 4.416 trọng số) sau 20 epoch: η 0,00001 / 0,1 / 10 | 0.261 / 0.0083 / 0.393 |
| Quá khớp (40 dữ liệu huấn luyện): epoch có sai số kiểm định thấp nhất · huấn luyện / kiểm định sau 1,500 epoch | 5 · 0.0002 / 0.243 |

## Ảnh bìa

Cả ba trang đều có ảnh bìa (`img/`, WebP 1600·960). Ảnh PNG gốc nằm trong `img/src/`, và chỉ dẫn là `COVER_PROMPTS_optimization_3d_map.md`.

## Nội dung đã sửa

- v2.8 (2026-11-22): Thêm "Góc phán đoán AI — có thể tin nguyên câu trả lời này không?" vào bát 1~3 (sau phần đối đầu, trước phần tóm tắt, mục "Phán đoán AI" trong mục lục đầu trang). Một câu trả lời AI mô phỏng chứa ba khẳng định sai → tự phán đoán trước → phán quyết của tiến sĩ và số liệu trong hộp gập. Phần 1: tốc độ học 0.5 (giới hạn 2 ÷ 5.99 ≈ 0.334, hệ số khoảng −2.0)·gradient 0 = đáy?·trị riêng âm. Phần 2: chọn mô hình chỉ bằng sai số huấn luyện (dừng sớm)·batch lớn luôn tốt?·"thường là 0.1". Phần 3: trường (y, x, 0) hình chong chóng·phân kỳ của nguồn là 1? (thực tế 3)·độ dốc theo góc trụ giữ nguyên? (chia cho quãng đường).
- v2.7 (2026-11-22): Áp dụng đợt mở rộng lab thứ 2 cho Bát 1~3 — theo ý kiến rằng có quá nhiều công thức, nên làm theo nguyên tắc "nói bằng lời trước, cho một lần bằng số, phần công thức thì gấp lại". ① Đã viết lại câu chứa công thức trong Bát 1 ②~⑥ và Bát 3 ①~⑥ thành lời; công thức gốc đưa vào hộp gấp có nhãn 「Nếu xem bằng công thức (không biết cũng được)」 (Bát 1 ②: giải thích tiếp tuyến và tích ngoài; ③: đối xứng Hessian và Newton; ④: mặt parabol hypebol; ⑤: Jacobian; ⑥: điều kiện Lagrange và giá bóng; Địa hình đối đầu / Bát 3 ⑥: gradient trong ba hệ tọa độ, v.v.). ② Đã thêm 12 hộp màu cam 「Trợ lý không giỏi toán công thức sẽ hỏi thay bạn」 (Bát 1 ①~⑥, Bát 3 ①·③·④·⑤·⑥) — câu hỏi của trợ lý → nói bằng lời trước → đơn vị toán ở trường → thử làm một lần bằng số (các bước đánh số) → bảng mảnh công thức (gấp) → trợ lý tóm tắt. Mọi con số đã được tính lại để kiểm tra (ví dụ: bước 0.25·0.75·1.1 có hệ số 0.5·−0.5·−1.2; giá trị x + y lớn nhất trên đường tròn 1.414, λ 0.707; hộp mẫu 0.024 ÷ 0.008 = 3). ③ Thêm 「Ôn tập 30 giây」 (Bát 1 về độ dốc và đạo hàm riêng, Bát 3 về ∇ và ∂); hộp 3 dòng của Bát 2 ghi thêm 「không cần biết công thức cũng được」. ④ Đổi tên ký hiệu thí nghiệm sang tiếng Việt: "∂f/∂u" → "độ dốc theo u", "λ₁" → "độ cong 1 (λ₁)", "6 × (trung bình − giữa) ÷ h² ≈ ∇²f" → "giá trị tính từ trung bình các điểm lân cận"; bảng ∇ và nhãn Bát 3 đưa tên lên trước. ⑤ Giãn dòng 1.8. Số câu đố và số nút trong chỉ mục tri thức giữ nguyên.
- v2.6 (2026-11-22): Phản hồi kiểm tra persona bổ sung nhiệm vụ 1–5 — ② đưa bảng tóm tắt “nói bằng lời” lên trước, công thức xuống sau; thêm một dòng lời trước luật trò chơi nhỏ, Σ hậu ký và Euler–Lagrange; giải thích 5.4 lồi, 4.2 đường đẳng lượng/đẳng phí; hộp “Vì sao dùng phương pháp này” mở ở trạng thái thu gọn trên điện thoại (≤760px); 2 hộp nghiệp vụ (① 3.3 vận hành dây chuyền mùa thấp điểm, ② 4.2 báo giá có sản lượng giao cố định). ⓪ Áp dụng bìa pixel fs_cover_00 (bong bóng “Mỗi lần sửa theo hướng nào?” là chữ HTML).
- v2.5 (2026-11-22): Mở rộng Bước đầu tiên ⓪(v1.2)·①(v1.6)·②(v1.4) bằng phần mở rộng phòng thí nghiệm (ai-lab-extend) — sau phần đầu có "Dành cho người mới — 3 dòng cho trang này" (nội dung·lý do·ứng dụng + giải thích viết tắt và ký hiệu), 20 bước có công thức có "Vì sao dùng phương pháp này" và "Trợ lý ngại toán sẽ hỏi thay bạn" (đơn vị toán phổ thông, bảng mảnh công thức, ví dụ số đã kiểm tra lại), và 20 đoạn hội thoại theo bước (có câu hỏi của Tiến sĩ kiểm tra kết luận vội vàng của AbaBot). Đưa lời thoại vào `build/extend_data.py` → `build/extend.json` và `build.js` chèn vào. Trong toàn bộ loạt, thay từ chỉ đơn vị phân mục và cách nói thang bậc bằng bước·vị trí·mục (kể cả văn bản mô-đun chỉ mục tri thức kgx.js), "đâm xuyên từ dưới lên" → "đi lên từ dưới và vượt qua". Đổi tên liên kết dưới ② thành "Hả… bạn có thích đạo hàm không?".
- v2.4 (2026-11-19): Bước đầu tiên ⓪(v1.1)·①(v1.5) phản ánh đánh giá persona — ⓪ sửa quy mô tham số thành "hàng trăm tỷ trở lên", đổi dòng tính 0.2 thành lời ("tăng/giảm w") và gập công thức ∂ vào "xem công thức", giải thích tốc độ học, cross-entropy, dịch chuyển phân phối và báo động giả, thêm dòng báo động giả vào bảng điểm 0.3 cùng một dòng "điểm chọn theo xác thực thường lạc quan", dải nhân vật, tiêu đề hình không phụ thuộc bố cục. ①(v1.5) thêm một dòng tóm tắt ⓪ ở đầu. Đưa LECTURE_GUIDE thành 3 tiết nhập môn (bảng tiết ⓪·bảng đáp án quiz), thêm chỉ dẫn bìa fs_cover_00 cho ⓪.
- v2.3 (2026-11-18): Tách 0 chương mở đầu (0.1~0.4) của ① Bước đầu tiên khỏi bài và lập **⓪ Tối ưu hóa trong mô hình trí tuệ nhân tạo** (`first_step_0.html`, `build/p6.src.html`, chỉ mục tri thức kg_6·refs_6·meta_6). ①(v1.4) đổi tiêu đề thành "Hả… bạn có thích đạo hàm không?" và bắt đầu từ phần mở đầu, ② đổi tiêu đề thành "Từ nhà máy đến trí tuệ nhân tạo". Tên loạt là "Bước đầu tiên tối ưu hóa". Thêm thẻ ⓪ vào mục lục (xem trước bản đồ sai số huấn luyện và đường học, dạo chơi).
- v2.1 (2026-11-18): Thêm trò chơi nhỏ "Đưa quả bóng vào đáy bát bằng một bước" vào mục 5.1 của ② — cấu trúc 4 phần với θ ← θ − η∇L: 1 Bát tròn (L = w₁² + w₂², 10 bước, khoảng cách (1 − 2η) lần — η = 0.5 thì một bước, η > 1 thì bật ra ngoài), 2 Bát dài (0.5w₁² + 4w₂², 25 bước, trục dốc quyết định η < 0.25 và trục thoải quyết định số bước, tối đa 14 bước), 3 Sương mù (cùng bát nhưng ẩn bát và lỗ, chỉ hiện mũi tên −∇L dưới chân và mất mát, có thể đổi η giữa chừng), 4 Quả bóng có đà (0.5w₁² + 12.5w₂², 20 bước, β = 0 thì không thể, η = 0.06·β = 0.7 thì 11 bước). Ba cấp sao (tối đa 12 sao, lưu trong trình duyệt), mỗi lần phán đoán có giải thích của Haru·Moa·Tiến sĩ, mỗi bước ghi lại công thức. Thêm 1 câu quiz (trục dốc quyết định giới hạn bước), kiểm tra bằng code/check_game51.js, cập nhật bảng đáp án LECTURE_GUIDE.
- v2.0 (2026-11-18): Thêm ⑥ "Tọa độ tự uốn — ∇ trên hình trụ·mặt cầu" vào Tập 3(v1.2), bài khó nhất loạt "Hell Gate" với E21 Haru thác nước đẫm nước mắt (img/diff_haru_5.webp). Thí nghiệm 3D — đổi giữa Descartes·trụ·cầu mà mũi tên ∇V vẫn y nguyên (chênh 0°), chỉ có vectơ đơn vị và thành phần thay đổi, mũi tên bỏ quên hệ số (nét đứt cam) lệch góc. Thí nghiệm độ dài cung r·Δθ, hệ số (1, r, 1)·(1, r, r sin θ), lưu ý ký hiệu (θ: hình trụ là góc phương vị, hình cầu là góc cực, mỗi sách đổi θ·φ), giả định r = 0·sin θ = 0, liên hệ với chuẩn hóa đặc trưng·gradient tự nhiên, 2 câu quiz, nguồn [6] @matheorems (chỉ tham khảo cấu trúc, vẽ mới). Mục lục: thẻ Tập 3 có huy hiệu Hell Gate, mô tả độ khó có một dòng Hell Gate. Thêm kiểm tra ⑥ vào code/check_numbers3.js.
- v1.9 (2026-11-16): Thêm ⑥ "Đi dọc hàng rào — nhân tử Lagrange" vào Tập 1(v1.5) — đường cong ràng buộc hình tròn (đỏ) và điểm tối ưu trên mặt cong 3D, thí nghiệm góc giữa ∇f·∇g trên đường đồng mức nhìn từ trên (đất cong / ví dụ f = x + y), hai ứng viên (cực đại·cực tiểu) và giả định ∇g ≠ 0, hệ n + 1 phương trình, thí nghiệm λ = giá bóng (nới hàng rào thì df*/dc = λ), lưu ý ký hiệu (phân biệt với trị riêng λ ở ③), 2 câu quiz, nguồn [19] matharium "Lagrange Multipliers" (chỉ tham khảo cấu trúc, vẽ mới). Bắc cầu từ ② 4.2·5.4 đến ⑥ Tập 1. Thêm kiểm tra ⑥ vào code/check_numbers.js.
- v1.8.2 (2026-11-16): Thay ảnh xem trước thẻ ①·② Bước đầu tiên bằng bản đồ 3D giống Tập 1~3 — ① tiếp tuyến trên mặt đồi và đỉnh có độ dốc 0, ② bốn máy cắt ngang mặt sản lượng Q = 2√(LK) với L = 16 người.
- v1.8.1 (2026-11-16): Gán lại huy hiệu độ khó — Tập 1 bát là Dốc xuống, Tập 2 là Leo núi, Tập 3 là Vách đá (số tập càng lớn càng khó). Xóa chữ "Nhập môn" trên thẻ Tập 3.
- v1.8 (2026-11-16): Đổi tên Bước đầu tiên thành "Tối ưu hóa — Bắt đầu từ đạo hàm". Bước đầu tiên ① v1.3 — thêm chương mở đầu 0: 0.1 bức tranh lớn về mạng nơ-ron và một nơ-ron (0.2·0.5·0.43 → 0.608, lấy thứ tự từ infographic nhưng vẽ mới), 0.2 bảng điều khiển học lặp của nơ-ron pin lỗi (đường đi trên bản đồ sai số 3D, sai số huấn luyện·xác thực, độ dốc và lượng sửa mỗi bước), 0.3 bảng điểm nhiều mặt (điểm xác thực thấp nhất ở 16 bước vs 300 bước — sai số huấn luyện thấp nhưng bỏ sót 1 pin lỗi), 0.4 Pivoting = quay lại chỉnh đốn (nhà máy B: giữ nguyên·làm lại từ đầu·sửa tiếp), 3 câu quiz, nguồn [10]·[11]. Ôn tập độ dốc thành "khởi động". Mục lục: hai thẻ Bước đầu tiên có ảnh xem trước, cả năm thẻ có huy hiệu độ khó với biểu cảm Haru (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Phản ánh gradient·Jacobian·Hessian — tổng kết Tập 1(v1.4) có bảng so sánh ba khái niệm và "dòng nối ba khái niệm" (chuyển vị·Hessian = Jacobian của gradient·phân loại xác định dấu·ký hiệu), ③ đối xứng Hessian (Clairaut·Schwarz) và Hesse với tiêu chuẩn Sylvester·phương pháp Newton và nút "Một bước Newton" (dừng cả trên yên ngựa)·1 câu quiz, ⑤ JVP·VJP, lưu ý ký hiệu ∇² trong hộp ∇ ở ②, nguồn [14]~[18]. Lưu ý ký hiệu cho chỗ Laplacian ở Tập 3(v1.1), Bước đầu tiên ②(v1.2) 5.3 làm cầu nối đến Hessian. Thêm 6 chủ đề vào chỉ mục tri thức, sửa tên tác giả nguồn bị lỗi (Wikipedia).
- v1.6.3 (2026-11-16): Thẻ ahnboat.xyz mở ra mục lục (index.html). Bước đầu tiên ① v1.2 — sau 3.1 thêm cảnh "Bán nhiều mà sao tiền lãi lại giảm?" (Sia·Moa·Haru → AbaBot "Phải chọn số lượng nào lãi nhiều nhất đây!"), 3.1 thêm giải thích "nếu chi phí tăng nhanh hơn doanh thu thì lợi nhuận giảm", đổi phần đối đầu thành "Ngày lỗ có nên vẫn mở cửa không?" (điểm ngừng sản xuất) để nối với nhận thức của AbaBot.
- v1.6.2 (2026-11-16): Phản ánh đánh giá persona cho Bước đầu tiên ①·② (v1.1 mỗi trang) — sửa "phương trình Euler" trong phần kết thành phương trình Euler–Lagrange của phép biến phân·nguyên lý cực đại của điều khiển tối ưu, thêm chú thích phân biệt "ba lần Euler", sửa lời phán đoán tốc độ học 0.95·0.5 ở 5.1, ghi rõ cặp λ và bán kính hàng rào c ở 5.4, 4.4 làm rõ gradient descent = trượt không quán tính, 5.1 sửa lý do thành "không có công thức giải đạo hàm bằng 0 một lần", làm rõ câu phi tuyến ở 5.3, ① thống nhất 1684 là "lần xuất bản đầu", ghi h = 1 cho cát tuyến ở 1.2, ghi đơn vị cho thanh trượt và bảng đối đầu (nghìn won·vạn won·won), giải thích phán đoán "cả hai đều lỗ" của đối đầu nhà máy bánh.
- v1.3 (2026-11-14): Phản ánh ba hình bìa (mục lục·Tập 1·Tập 2).
- v1.2 (2026-11-14): Áp dụng kỹ năng phòng thí nghiệm v1.14 — mã màu 8-2 (nền trắng·nền -soft·màu nhân vật), quy tắc nút, lưới canvas và màu con dấu, bản mô-đun chỉ mục tri thức v1.14, chỉ dẫn bìa đổi thành câu mùa v1.14.
- v1.1 (2026-11-14): Phản ánh đánh giá persona — nền trắng, phân tán vị trí đáp án quiz, nút góc nhìn 3D và phím mũi tên, thanh trượt điểm Jacobian, khái quát hóa việc né theo hướng vectơ riêng âm cho đối đầu yên ngựa, bổ sung nguồn cho hộp AI tạo sinh, ghi số bước trong tóm tắt số của Tập 2, hướng dẫn thứ tự cho người mới·trực giác một dòng, chú thích cách khớp kích thước tiết diện, lưới thẻ di động, hộp thực hành (momentum·Adam·lịch tốc độ học), hướng dẫn giảng viên, ẩn huy hiệu bìa thay thế.

## Số liệu chính Tập 3 (mô hình minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| Mẫu (x, y, z): tính hộp (ra − vào) ÷ thể tích · công thức ∇·F | 3.00 · 3 |
| Dòng nhanh dần (x, 0, 0): mũi tên song song nhưng vẫn phân kỳ | 1.00 |
| Xoáy (−y, x, 0): tốc độ cánh quạt trục z · độ xoáy | 1.00 · (0, 0, 2) |
| Thể tích hộp mực, 0.5 giây sau nguồn | 4.48 lần = e^(3 × 0.5) |
| Laplacian: bát · vòm · yên ngựa x² + y² − 2z² | 6 · −6 · 0 |
| Số đáp án đúng đối đầu: ruồi giấm (tính độ xoáy) · AbaBot (nhìn hình dạng) | 4/4 · 2/4 |

## Số liệu chính Bước đầu tiên tối ưu hóa (ví dụ minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| ① Nhà máy bánh (giá 20 nghìn won): sản lượng tối ưu · lợi nhuận | 10 mẻ · 40,000 won (15 mẻ thì −60,000 won) |
| ① Điểm ngừng sản xuất (AVC thấp nhất) · điểm hòa vốn (ATC thấp nhất) | 8.75 · 15.85 (nghìn won) |
| ① Tổng lợi nhuận ba ngày đối đầu: ruồi giấm (MR = MC + ngừng) · AbaBot (MR = MC, luôn mở) | −36.8 · −49.3 (ngày 3: −60.0 vs −72.6) |
| ② Nhà máy (4 máy): số người · sản lượng · lợi nhuận | 16 người · 16 tấn · 400,000 won |
| ② Chi phí tối thiểu cho 16 tấn · λ = chi phí biên | 113.14 · 7.07 (khớp với chi phí thêm 1 tấn) |
| ② Sai số xác thực đối đầu: số hạng bậc nhất · AbaBot (x₂²) · ruồi giấm (x₁·x₂) | 2.228 · 1.209 · 0.094 |

계획 문서: `plan/최적화첫걸음_구성안_v3.md`, 표지 지시문: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Cái bát trên hệ trục — tối ưu mô hình qua bản đồ 3D

Đây là bài giải thích của phòng thí nghiệm nhìn tối ưu mô hình trên bản đồ 3D với trọng số là trục tọa độ và sai số là độ cao. Cũng có **“Bước đầu tối ưu”** — ba phần nhập môn cho người mới về đạo hàm (⓪ Tối ưu trong mô hình AI → ① Bạn có thích đạo hàm không? → ② Từ xưởng đến AI). Theo kỹ năng ai-lab-explainer v1.14 (“Phòng thí nghiệm ban ngày”, nền trắng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot cùng thực tập sinh Sia và Moa dẫn dắt.

- Trang: https://adminmrobo.github.io/optimization_3d_map/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Băng “Nếu đạo hàm còn mới với bạn → Bước đầu tối ưu” ở đầu trang và bảng khuôn mặt độ khó (bốn cấp biểu cảm của Haru: đi dạo, dốc lên, leo núi, vách đá), bên dưới là phần 1–3 bát. Sáu thẻ đều có ảnh xem trước và huy hiệu độ khó | — |
| Bước đầu tối ưu ⓪ (mở đầu) | `first_step_0.html` | Tối ưu trong mô hình AI — 0.1 tính một nơ-ron, 0.2 bảng điều khiển học lặp, 0.3 bảng điểm huấn luyện/kiểm định, 0.4 chỉnh lại hướng ở xưởng B (pivot) → nối sang ① bằng “Sửa theo hướng nào thì ai chỉ?” | — |
| Bước đầu tối ưu ① (nhập môn) | `first_step_1.html` | Bạn có thích đạo hàm không? — Lời mở đầu → khởi động (ôn độ dốc) → chương 1 vì sao dùng (biến thiên tức thời, cận biên, độ dốc 0, đạo hàm riêng/toàn phần) → chương 2 lịch sử (dòng thời gian, giới hạn, cách mạng cận biên) → chương 3 xưởng bánh (doanh thu, chi phí, lợi nhuận, MR = MC, điểm ngừng sản xuất) | Nướng càng nhiều thì lãi càng cao? → Ruồi giấm thắng (F) |
| Bước đầu tối ưu ② (nhập môn) | `first_step_2.html` | Chương 4 xưởng (thêm một người, Lagrangian và λ = chi phí cận biên, định lý Euler, phương trình vi phân) → chương 5 AI (hạ gradient và trò chơi nhỏ “thả bóng vào bát”, quy tắc dây chuyền và lan truyền ngược, kỹ thuật đặc trưng phi tuyến vs tương tác, số hạng điều chuẩn) → hậu ký (thời gian và chi phí thuộc phần sản xuất) | Chỉ thêm số hạng bình phương là đủ? → Ruồi giấm thắng (F) |
| Phần 1 Toán | `1_math_map.html` | ① Mặt cắt và một bước ② Gradient và pháp tuyến (cờ và bóng) ③ Hessian, trị riêng và giới hạn bước ④ Điểm yên ngựa (khoai tây chiên) ⑤ Jacobian và lan truyền ngược ⑥ Đi dọc hàng rào (nhân tử Lagrange, giá bóng) | Độ dốc 0 có phải đáy không? → Ruồi giấm thắng (F) |
| Phần 2 Phòng thí nghiệm | `2_experiment_lab.html` | ① Kích thước batch (đua ba quả bóng) ② Giới hạn tốc độ học ③ Mặt cắt mạng nơ-ron 4.416 trọng số ④ Epoch và quá khớp | Batch nhỏ hay batch đầy? → Có điều kiện (C) |
| Phần 3 Cánh đồng mũi tên (nhập môn) | `3_arrow_field.html` | Trong không gian ba trục x·y·z thật: ① đạo hàm riêng (nhiệt kế) ② gradient (la bàn và mặt đẳng trị) ③ phân kỳ (hộp lưới và mực) ④ xoáy (chong chóng) ⑤ Laplacian (sáu nhà hàng xóm) | Nhìn hình dạng có biết chong chóng có quay không? → Ruồi giấm thắng (F) |

Cả bảy trang đều là một file HTML nền trắng (ngoài một phông chữ). 3D vẽ trực tiếp bằng Canvas 2D; kéo hoặc dùng nút góc nhìn và phím mũi tên để xoay. Cuối trang có chỉ mục tri thức (`#kg`) và gói xuất ontology/thư mục (`#export`).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền

- Bốn infographic matharium (hình học yên khoai tây chiên bề mặt cong, toán tử đạo hàm vector, toán tử nabla (Del) — nền của phần 3, gradient–Jacobian–Hessian), video matheorems (Jacobian và pháp tuyến của mặt đồ thị), Machine Learning from Scratch tập 39 và 43 (Facebook Reels) — là tài liệu do người dùng cung cấp. Không đưa hình, video hay mã gốc vào kho này; 3D và đồ thị đều vẽ lại mới.
- Các con số trong phần mô tả tập 39 và 43 được xác nhận bằng cách chạy lại đúng mã trong video (hộp kiểm chứng phần 2). Thí nghiệm trên trang là mã viết lại theo cùng ý tưởng nên số hơi khác.
- Bài báo: Dauphin và cộng sự (2014), Li và cộng sự (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal và cộng sự (2017), He và cộng sự (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Bước đầu: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) và trang HET, tài liệu lịch sử giải tích (Il Giardino di Archimede, Wikipedia).
- Địa chỉ và ngày đăng gốc của các tài liệu do người dùng cung cấp (infographic, video) chưa nhận được nên ghi là “chưa xác minh”.
- Tên nhân vật, thiết lập và hình ảnh thuộc về tác giả Ahn Sangsun, không được dùng nếu không có sự cho phép.

## Thư mục

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Tạo lại: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Các số liệu chính (mô hình minh họa, hạt giống cố định)

| Thí nghiệm | Giá trị |
|---|---|
| Đáy bát của một nơ-ron (w, b), sai số | (2.00, 1.01), 1.037 |
| Trị riêng Hessian · giới hạn tốc độ học 2/λmax | 1.99 · 5.99 · 0.334 |
| Sai số sau 1.000 thẻ: batch đầy / batch 10 | 8.020 / 1.068 |
| Sai số sau 100 bước: batch đầy / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Sai số nơi dừng ở điểm yên ngựa: Ruồi giấm / AbaBot | 0.000 / 1.000 |
| Sai số kiểm định mạng nơ-ron (4·64·64·1, 4.416 trọng số) sau 20 epoch: η 0,00001 / 0,1 / 10 | 0.261 / 0.0083 / 0.393 |
| Quá khớp (40 dữ liệu huấn luyện): epoch có sai số kiểm định thấp nhất · huấn luyện / kiểm định sau 1,500 epoch | 5 · 0.0002 / 0.243 |

## Ảnh bìa

Cả ba trang đều có ảnh bìa (`img/`, WebP 1600·960). Ảnh PNG gốc nằm trong `img/src/`, và chỉ dẫn là `COVER_PROMPTS_optimization_3d_map.md`.

## Nội dung đã sửa

- v2.8 (2026-11-22): Thêm "Góc phán đoán AI — có thể tin nguyên câu trả lời này không?" vào bát 1~3 (sau phần đối đầu, trước phần tóm tắt, mục "Phán đoán AI" trong mục lục đầu trang). Một câu trả lời AI mô phỏng chứa ba khẳng định sai → tự phán đoán trước → phán quyết của tiến sĩ và số liệu trong hộp gập. Phần 1: tốc độ học 0.5 (giới hạn 2 ÷ 5.99 ≈ 0.334, hệ số khoảng −2.0)·gradient 0 = đáy?·trị riêng âm. Phần 2: chọn mô hình chỉ bằng sai số huấn luyện (dừng sớm)·batch lớn luôn tốt?·"thường là 0.1". Phần 3: trường (y, x, 0) hình chong chóng·phân kỳ của nguồn là 1? (thực tế 3)·độ dốc theo góc trụ giữ nguyên? (chia cho quãng đường).
- v2.7 (2026-11-22): Áp dụng đợt mở rộng lab thứ 2 cho Bát 1~3 — theo ý kiến rằng có quá nhiều công thức, nên làm theo nguyên tắc "nói bằng lời trước, cho một lần bằng số, phần công thức thì gấp lại". ① Đã viết lại câu chứa công thức trong Bát 1 ②~⑥ và Bát 3 ①~⑥ thành lời; công thức gốc đưa vào hộp gấp có nhãn 「Nếu xem bằng công thức (không biết cũng được)」 (Bát 1 ②: giải thích tiếp tuyến và tích ngoài; ③: đối xứng Hessian và Newton; ④: mặt parabol hypebol; ⑤: Jacobian; ⑥: điều kiện Lagrange và giá bóng; Địa hình đối đầu / Bát 3 ⑥: gradient trong ba hệ tọa độ, v.v.). ② Đã thêm 12 hộp màu cam 「Trợ lý không giỏi toán công thức sẽ hỏi thay bạn」 (Bát 1 ①~⑥, Bát 3 ①·③·④·⑤·⑥) — câu hỏi của trợ lý → nói bằng lời trước → đơn vị toán ở trường → thử làm một lần bằng số (các bước đánh số) → bảng mảnh công thức (gấp) → trợ lý tóm tắt. Mọi con số đã được tính lại để kiểm tra (ví dụ: bước 0.25·0.75·1.1 có hệ số 0.5·−0.5·−1.2; giá trị x + y lớn nhất trên đường tròn 1.414, λ 0.707; hộp mẫu 0.024 ÷ 0.008 = 3). ③ Thêm 「Ôn tập 30 giây」 (Bát 1 về độ dốc và đạo hàm riêng, Bát 3 về ∇ và ∂); hộp 3 dòng của Bát 2 ghi thêm 「không cần biết công thức cũng được」. ④ Đổi tên ký hiệu thí nghiệm sang tiếng Việt: "∂f/∂u" → "độ dốc theo u", "λ₁" → "độ cong 1 (λ₁)", "6 × (trung bình − giữa) ÷ h² ≈ ∇²f" → "giá trị tính từ trung bình các điểm lân cận"; bảng ∇ và nhãn Bát 3 đưa tên lên trước. ⑤ Giãn dòng 1.8. Số câu đố và số nút trong chỉ mục tri thức giữ nguyên.
- v2.6 (2026-11-22): Phản hồi kiểm tra persona bổ sung nhiệm vụ 1–5 — ② đưa bảng tóm tắt “nói bằng lời” lên trước, công thức xuống sau; thêm một dòng lời trước luật trò chơi nhỏ, Σ hậu ký và Euler–Lagrange; giải thích 5.4 lồi, 4.2 đường đẳng lượng/đẳng phí; hộp “Vì sao dùng phương pháp này” mở ở trạng thái thu gọn trên điện thoại (≤760px); 2 hộp nghiệp vụ (① 3.3 vận hành dây chuyền mùa thấp điểm, ② 4.2 báo giá có sản lượng giao cố định). ⓪ Áp dụng bìa pixel fs_cover_00 (bong bóng “Mỗi lần sửa theo hướng nào?” là chữ HTML).
- v2.5 (2026-11-22): Mở rộng Bước đầu tiên ⓪(v1.2)·①(v1.6)·②(v1.4) bằng phần mở rộng phòng thí nghiệm (ai-lab-extend) — sau phần đầu có "Dành cho người mới — 3 dòng cho trang này" (nội dung·lý do·ứng dụng + giải thích viết tắt và ký hiệu), 20 bước có công thức có "Vì sao dùng phương pháp này" và "Trợ lý ngại toán sẽ hỏi thay bạn" (đơn vị toán phổ thông, bảng mảnh công thức, ví dụ số đã kiểm tra lại), và 20 đoạn hội thoại theo bước (có câu hỏi của Tiến sĩ kiểm tra kết luận vội vàng của AbaBot). Đưa lời thoại vào `build/extend_data.py` → `build/extend.json` và `build.js` chèn vào. Trong toàn bộ loạt, thay từ chỉ đơn vị phân mục và cách nói thang bậc bằng bước·vị trí·mục (kể cả văn bản mô-đun chỉ mục tri thức kgx.js), "đâm xuyên từ dưới lên" → "đi lên từ dưới và vượt qua". Đổi tên liên kết dưới ② thành "Hả… bạn có thích đạo hàm không?".
- v2.4 (2026-11-19): Bước đầu tiên ⓪(v1.1)·①(v1.5) phản ánh đánh giá persona — ⓪ sửa quy mô tham số thành "hàng trăm tỷ trở lên", đổi dòng tính 0.2 thành lời ("tăng/giảm w") và gập công thức ∂ vào "xem công thức", giải thích tốc độ học, cross-entropy, dịch chuyển phân phối và báo động giả, thêm dòng báo động giả vào bảng điểm 0.3 cùng một dòng "điểm chọn theo xác thực thường lạc quan", dải nhân vật, tiêu đề hình không phụ thuộc bố cục. ①(v1.5) thêm một dòng tóm tắt ⓪ ở đầu. Đưa LECTURE_GUIDE thành 3 tiết nhập môn (bảng tiết ⓪·bảng đáp án quiz), thêm chỉ dẫn bìa fs_cover_00 cho ⓪.
- v2.3 (2026-11-18): Tách 0 chương mở đầu (0.1~0.4) của ① Bước đầu tiên khỏi bài và lập **⓪ Tối ưu hóa trong mô hình trí tuệ nhân tạo** (`first_step_0.html`, `build/p6.src.html`, chỉ mục tri thức kg_6·refs_6·meta_6). ①(v1.4) đổi tiêu đề thành "Hả… bạn có thích đạo hàm không?" và bắt đầu từ phần mở đầu, ② đổi tiêu đề thành "Từ nhà máy đến trí tuệ nhân tạo". Tên loạt là "Bước đầu tiên tối ưu hóa". Thêm thẻ ⓪ vào mục lục (xem trước bản đồ sai số huấn luyện và đường học, dạo chơi).
- v2.1 (2026-11-18): Thêm trò chơi nhỏ "Đưa quả bóng vào đáy bát bằng một bước" vào mục 5.1 của ② — cấu trúc 4 phần với θ ← θ − η∇L: 1 Bát tròn (L = w₁² + w₂², 10 bước, khoảng cách (1 − 2η) lần — η = 0.5 thì một bước, η > 1 thì bật ra ngoài), 2 Bát dài (0.5w₁² + 4w₂², 25 bước, trục dốc quyết định η < 0.25 và trục thoải quyết định số bước, tối đa 14 bước), 3 Sương mù (cùng bát nhưng ẩn bát và lỗ, chỉ hiện mũi tên −∇L dưới chân và mất mát, có thể đổi η giữa chừng), 4 Quả bóng có đà (0.5w₁² + 12.5w₂², 20 bước, β = 0 thì không thể, η = 0.06·β = 0.7 thì 11 bước). Ba cấp sao (tối đa 12 sao, lưu trong trình duyệt), mỗi lần phán đoán có giải thích của Haru·Moa·Tiến sĩ, mỗi bước ghi lại công thức. Thêm 1 câu quiz (trục dốc quyết định giới hạn bước), kiểm tra bằng code/check_game51.js, cập nhật bảng đáp án LECTURE_GUIDE.
- v2.0 (2026-11-18): Thêm ⑥ "Tọa độ tự uốn — ∇ trên hình trụ·mặt cầu" vào Tập 3(v1.2), bài khó nhất loạt "Hell Gate" với E21 Haru thác nước đẫm nước mắt (img/diff_haru_5.webp). Thí nghiệm 3D — đổi giữa Descartes·trụ·cầu mà mũi tên ∇V vẫn y nguyên (chênh 0°), chỉ có vectơ đơn vị và thành phần thay đổi, mũi tên bỏ quên hệ số (nét đứt cam) lệch góc. Thí nghiệm độ dài cung r·Δθ, hệ số (1, r, 1)·(1, r, r sin θ), lưu ý ký hiệu (θ: hình trụ là góc phương vị, hình cầu là góc cực, mỗi sách đổi θ·φ), giả định r = 0·sin θ = 0, liên hệ với chuẩn hóa đặc trưng·gradient tự nhiên, 2 câu quiz, nguồn [6] @matheorems (chỉ tham khảo cấu trúc, vẽ mới). Mục lục: thẻ Tập 3 có huy hiệu Hell Gate, mô tả độ khó có một dòng Hell Gate. Thêm kiểm tra ⑥ vào code/check_numbers3.js.
- v1.9 (2026-11-16): Thêm ⑥ "Đi dọc hàng rào — nhân tử Lagrange" vào Tập 1(v1.5) — đường cong ràng buộc hình tròn (đỏ) và điểm tối ưu trên mặt cong 3D, thí nghiệm góc giữa ∇f·∇g trên đường đồng mức nhìn từ trên (đất cong / ví dụ f = x + y), hai ứng viên (cực đại·cực tiểu) và giả định ∇g ≠ 0, hệ n + 1 phương trình, thí nghiệm λ = giá bóng (nới hàng rào thì df*/dc = λ), lưu ý ký hiệu (phân biệt với trị riêng λ ở ③), 2 câu quiz, nguồn [19] matharium "Lagrange Multipliers" (chỉ tham khảo cấu trúc, vẽ mới). Bắc cầu từ ② 4.2·5.4 đến ⑥ Tập 1. Thêm kiểm tra ⑥ vào code/check_numbers.js.
- v1.8.2 (2026-11-16): Thay ảnh xem trước thẻ ①·② Bước đầu tiên bằng bản đồ 3D giống Tập 1~3 — ① tiếp tuyến trên mặt đồi và đỉnh có độ dốc 0, ② bốn máy cắt ngang mặt sản lượng Q = 2√(LK) với L = 16 người.
- v1.8.1 (2026-11-16): Gán lại huy hiệu độ khó — Tập 1 bát là Dốc xuống, Tập 2 là Leo núi, Tập 3 là Vách đá (số tập càng lớn càng khó). Xóa chữ "Nhập môn" trên thẻ Tập 3.
- v1.8 (2026-11-16): Đổi tên Bước đầu tiên thành "Tối ưu hóa — Bắt đầu từ đạo hàm". Bước đầu tiên ① v1.3 — thêm chương mở đầu 0: 0.1 bức tranh lớn về mạng nơ-ron và một nơ-ron (0.2·0.5·0.43 → 0.608, lấy thứ tự từ infographic nhưng vẽ mới), 0.2 bảng điều khiển học lặp của nơ-ron pin lỗi (đường đi trên bản đồ sai số 3D, sai số huấn luyện·xác thực, độ dốc và lượng sửa mỗi bước), 0.3 bảng điểm nhiều mặt (điểm xác thực thấp nhất ở 16 bước vs 300 bước — sai số huấn luyện thấp nhưng bỏ sót 1 pin lỗi), 0.4 Pivoting = quay lại chỉnh đốn (nhà máy B: giữ nguyên·làm lại từ đầu·sửa tiếp), 3 câu quiz, nguồn [10]·[11]. Ôn tập độ dốc thành "khởi động". Mục lục: hai thẻ Bước đầu tiên có ảnh xem trước, cả năm thẻ có huy hiệu độ khó với biểu cảm Haru (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Phản ánh gradient·Jacobian·Hessian — tổng kết Tập 1(v1.4) có bảng so sánh ba khái niệm và "dòng nối ba khái niệm" (chuyển vị·Hessian = Jacobian của gradient·phân loại xác định dấu·ký hiệu), ③ đối xứng Hessian (Clairaut·Schwarz) và Hesse với tiêu chuẩn Sylvester·phương pháp Newton và nút "Một bước Newton" (dừng cả trên yên ngựa)·1 câu quiz, ⑤ JVP·VJP, lưu ý ký hiệu ∇² trong hộp ∇ ở ②, nguồn [14]~[18]. Lưu ý ký hiệu cho chỗ Laplacian ở Tập 3(v1.1), Bước đầu tiên ②(v1.2) 5.3 làm cầu nối đến Hessian. Thêm 6 chủ đề vào chỉ mục tri thức, sửa tên tác giả nguồn bị lỗi (Wikipedia).
- v1.6.3 (2026-11-16): Thẻ ahnboat.xyz mở ra mục lục (index.html). Bước đầu tiên ① v1.2 — sau 3.1 thêm cảnh "Bán nhiều mà sao tiền lãi lại giảm?" (Sia·Moa·Haru → AbaBot "Phải chọn số lượng nào lãi nhiều nhất đây!"), 3.1 thêm giải thích "nếu chi phí tăng nhanh hơn doanh thu thì lợi nhuận giảm", đổi phần đối đầu thành "Ngày lỗ có nên vẫn mở cửa không?" (điểm ngừng sản xuất) để nối với nhận thức của AbaBot.
- v1.6.2 (2026-11-16): Phản ánh đánh giá persona cho Bước đầu tiên ①·② (v1.1 mỗi trang) — sửa "phương trình Euler" trong phần kết thành phương trình Euler–Lagrange của phép biến phân·nguyên lý cực đại của điều khiển tối ưu, thêm chú thích phân biệt "ba lần Euler", sửa lời phán đoán tốc độ học 0.95·0.5 ở 5.1, ghi rõ cặp λ và bán kính hàng rào c ở 5.4, 4.4 làm rõ gradient descent = trượt không quán tính, 5.1 sửa lý do thành "không có công thức giải đạo hàm bằng 0 một lần", làm rõ câu phi tuyến ở 5.3, ① thống nhất 1684 là "lần xuất bản đầu", ghi h = 1 cho cát tuyến ở 1.2, ghi đơn vị cho thanh trượt và bảng đối đầu (nghìn won·vạn won·won), giải thích phán đoán "cả hai đều lỗ" của đối đầu nhà máy bánh.
- v1.3 (2026-11-14): Phản ánh ba hình bìa (mục lục·Tập 1·Tập 2).
- v1.2 (2026-11-14): Áp dụng kỹ năng phòng thí nghiệm v1.14 — mã màu 8-2 (nền trắng·nền -soft·màu nhân vật), quy tắc nút, lưới canvas và màu con dấu, bản mô-đun chỉ mục tri thức v1.14, chỉ dẫn bìa đổi thành câu mùa v1.14.
- v1.1 (2026-11-14): Phản ánh đánh giá persona — nền trắng, phân tán vị trí đáp án quiz, nút góc nhìn 3D và phím mũi tên, thanh trượt điểm Jacobian, khái quát hóa việc né theo hướng vectơ riêng âm cho đối đầu yên ngựa, bổ sung nguồn cho hộp AI tạo sinh, ghi số bước trong tóm tắt số của Tập 2, hướng dẫn thứ tự cho người mới·trực giác một dòng, chú thích cách khớp kích thước tiết diện, lưới thẻ di động, hộp thực hành (momentum·Adam·lịch tốc độ học), hướng dẫn giảng viên, ẩn huy hiệu bìa thay thế.

## Số liệu chính Tập 3 (mô hình minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| Mẫu (x, y, z): tính hộp (ra − vào) ÷ thể tích · công thức ∇·F | 3.00 · 3 |
| Dòng nhanh dần (x, 0, 0): mũi tên song song nhưng vẫn phân kỳ | 1.00 |
| Xoáy (−y, x, 0): tốc độ cánh quạt trục z · độ xoáy | 1.00 · (0, 0, 2) |
| Thể tích hộp mực, 0.5 giây sau nguồn | 4.48 lần = e^(3 × 0.5) |
| Laplacian: bát · vòm · yên ngựa x² + y² − 2z² | 6 · −6 · 0 |
| Số đáp án đúng đối đầu: ruồi giấm (tính độ xoáy) · AbaBot (nhìn hình dạng) | 4/4 · 2/4 |

## Số liệu chính Bước đầu tiên tối ưu hóa (ví dụ minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| ① Nhà máy bánh (giá 20 nghìn won): sản lượng tối ưu · lợi nhuận | 10 mẻ · 40,000 won (15 mẻ thì −60,000 won) |
| ① Điểm ngừng sản xuất (AVC thấp nhất) · điểm hòa vốn (ATC thấp nhất) | 8.75 · 15.85 (nghìn won) |
| ① Tổng lợi nhuận ba ngày đối đầu: ruồi giấm (MR = MC + ngừng) · AbaBot (MR = MC, luôn mở) | −36.8 · −49.3 (ngày 3: −60.0 vs −72.6) |
| ② Nhà máy (4 máy): số người · sản lượng · lợi nhuận | 16 người · 16 tấn · 400,000 won |
| ② Chi phí tối thiểu cho 16 tấn · λ = chi phí biên | 113.14 · 7.07 (khớp với chi phí thêm 1 tấn) |
| ② Sai số xác thực đối đầu: số hạng bậc nhất · AbaBot (x₂²) · ruồi giấm (x₁·x₂) | 2.228 · 1.209 · 0.094 |

계획 문서: `plan/최적화첫걸음_구성안_v3.md`, 표지 지시문: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="en"></a>

# Bowls on Coordinate Axes — Model Optimization on a 3D Map

A lab commentary on model optimization on a 3D map with weights on the coordinate axes and error as height. It also includes the introductory three-part series **"First steps in optimization"** (⓪ Optimization in AI models → ① Do you like derivatives? → ② From the factory to AI) for people new to derivatives. It follows the ai-lab-explainer skill v1.14 ("Daytime lab", white background). The Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot, with interns Sia and Moa, guide the way.

- Site: https://adminmrobo.github.io/optimization_3d_map/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Part | Files | Content | Showdown |
|---|---|---|---|
| Contents | `index.html` | At the top, the band "New to derivatives? → First steps in optimization" and the difficulty faces (Haru's expressions in four levels: stroll, uphill, mountain climb, rock climb), then Parts 1–3 of the bowl. All six cards have preview pictures and difficulty badges. | — |
| First steps ⓪ (intro) | `first_step_0.html` | Optimization in AI models — 0.1 computing one neuron, 0.2 the repeat-learning dashboard, 0.3 the training/validation report card, 0.4 re-planning (pivoting) at Factory B → connects to ① with "Who tells us which way to fix it?" | — |
| First steps ① (intro) | `first_step_1.html` | Do you like derivatives? — prologue → warm-up (slope review) → Chapter 1 why use them (instantaneous change, marginal, zero slope, partial/total derivatives) → Chapter 2 history (timeline, limits, the marginal revolution) → Chapter 3 bakery (revenue, cost, profit, MR = MC, shutdown point) | Is baking more always more profit? → Fruit Fly wins (F) |
| First steps ② (intro) | `first_step_2.html` | Chapter 4 factory (one more worker, Lagrangians and λ = marginal cost, Euler's theorem, differential equations) → Chapter 5 AI (gradient descent and the mini game "put the ball in the bowl", the chain rule and backpropagation, feature engineering nonlinearity vs interaction, regularization) → epilogue (time and cost are in the manufacturing part) | Will just adding squared terms do? → Fruit Fly wins (F) |
| Part 1 · Math | `1_math_map.html` | ① Cross-section and one step ② Gradient and normal (flagpole and shadow) ③ Hessian, eigenvalues and step-size limits ④ Saddle point (potato chip) ⑤ Jacobian and backpropagation ⑥ Walking along a fence (Lagrange multipliers, shadow prices) | Is zero slope always the bottom? → Fruit Fly wins (F) |
| Part 2 · Lab | `2_experiment_lab.html` | ① Batch size (the three-ball race) ② Limits of the learning rate ③ Cross-section of a neural network with 4,416 weights ④ Epochs and overfitting | Small batches or full batch? → Conditional (C) |
| Part 3 · Arrow field (intro) | `3_arrow_field.html` | In a real x·y·z three-axis space: ① partial derivatives (thermometer) ② gradient (compass and level surfaces) ③ divergence (net box, ink) ④ curl (pinwheel) ⑤ Laplacian (six neighbours) | Can you tell from appearance whether the pinwheel spins? → Fruit Fly wins (F) |

All seven pages are single HTML files on a white background (one external request for the font). The 3D is drawn directly with Canvas 2D; drag it or use the view buttons and arrow keys to rotate. At the end of the page are the knowledge index (`#kg`) and the ontology and bibliography package (`#export`).

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, it moves you to that language version. Opening a translated address just opens it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and copyright

- Four matharium infographics (geometry of a curved potato chip, vector calculus operators, the nabla (Del) operator — the basis for Part 3; gradient, Jacobian, Hessian), a matheorems video (Jacobian and normal of a graph surface), and Machine Learning from Scratch episodes 39 and 43 (Facebook Reels) — these are materials provided by the user. The original drawings, videos and code are not included in this repository; the 3D and graphs were all newly drawn.
- The numbers in the descriptions of episodes 39 and 43 were checked by copying and running the code from the videos and confirming they reproduce exactly (the verification box in the Part 2 section). The experiments on the page are code newly written with the same ideas, so the numbers differ slightly.
- Papers: Dauphin et al. (2014), Li et al. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal et al. (2017), He et al. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). First-steps section: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894)·HET website, calculus history sources (Il Giardino di Archimede, Wikipedia).
- For the user-provided materials (infographics and videos), the original post URLs and dates have not yet been received, so they are recorded as "unconfirmed."
- Character names, settings and drawings may not be used without permission from the copyright holder, Ahn Sangsun.

## Folder

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

To rebuild: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Key figures (explanatory model, fixed seed)

| Experiment | Value |
|---|---|
| Bottom of a single-neuron bowl (w, b), error | (2.00, 1.01), 1.037 |
| Hessian eigenvalue · learning-rate limit 2/λmax | 1.99 · 5.99 · 0.334 |
| Error after seeing 1,000 cards: full batch / batch of 10 | 8.020 / 1.068 |
| Error after 100 steps: full batch / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Error where the saddle showdown stopped: Fruit Fly / AbaBot | 0.000 / 1.000 |
| Validation error after 20 epochs for the neural network (4·64·64·1, 4,416 weights): η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Overfitting (40 training samples): epoch of lowest validation · training / validation after 1,500 epochs | 5 · 0.0002 / 0.243 |

## Covers

All three pages have cover pictures (`img/`, WebP 1600·960). The original PNGs are in `img/src/`, and the prompts are in `COVER_PROMPTS_optimization_3d_map.md`.

## Changes

- v2.8 (2026-11-22): Added an "AI judgment corner — can you take this answer at face value?" to Parts 1–3 of the bowl (after the showdown, before the summary; "AI judgment" added to the top contents). One AI answer staged for explanation with three false claims → judge it yourself first → the Doctor's verdict and the numbers behind it in a collapsible box. Part 1: learning rate 0.5 (limit 2 ÷ 5.99 ≈ 0.334, factor about −2.0) · zero slope = bottom? · negative eigenvalue. Part 2: choosing the final model from training error alone (early stopping) · is a large batch always best? · "usually 0.1". Part 3: (y, x, 0) pinwheel · sphere divergence 1? (actually 3) · is the angle-only slope in cylindrical coordinates unchanged? (divide by distance).
- v2.7 (2026-11-22): Second round of lab expansion applied to bowl parts 1–3 — following feedback that there are too many formulas, "plain words first, numbers once, formulas collapsed." ① Rewrote the formula sentences in parts 1 ②–⑥ and 3 ①–⑥ in plain words, with the original formulas in a collapsible box "In formulas (you don't need to know this)" (Part 1 ②: tangent and cross product; ③: Hessian symmetry and Newton; ④: hyperbolic paraboloid; ⑤: Jacobian; ⑥: Lagrange conditions and shadow price; Showdown landscape / Part 3 ⑥: gradients in three coordinate systems, etc.). ② Added 12 orange "Ask the assistant, who struggles with math formulas" boxes (Part 1 ①–⑥, Part 3 ①·③·④·⑤·⑥): assistant's question → plain words first → school math unit → try it once with numbers (numbered steps) → table of formula pieces (collapsed) → assistant's summary. All numbers recalculated for verification (e.g., step size 0.25·0.75·1.1 multipliers 0.5·−0.5·−1.2, max of x + y on the circle 1.414, λ 0.707, sample box 0.024 ÷ 0.008 = 3). ③ 30-second review (Part 1 slope and partial derivatives, Part 3 ∇ and ∂), and added "you don't need to know formulas" to the Part 2 three-line box. ④ Translated experiment display names into plain words ("∂f/∂u" → "slope in the u direction", "λ₁" → "bend 1 (λ₁)", "6 × (average − center) ÷ h² ≈ ∇²f" → "value measured from neighbor averages"), with the ∇ table and Part 3 tags leading with names. ⑤ Line spacing 1.8. Number of quiz questions and knowledge-index nodes unchanged.
- v2.6 (2026-11-22): Reflected follow-up tasks 1–5 from the persona re-review — ② summary table now puts "in words" first and formulas after, a one-line plain explanation before the mini-game rules and the epilogue's Σ and Euler–Lagrange, a worked explanation of 5.4 convexity and 4.2 isoquant/isocost, the "why this method?" box starts collapsed on phones (760px and below), and two business boxes (① 3.3 running the line in the off-season, ② 4.2 a quote where the delivery quantity is fixed). ⓪ Pixel-style cover fs_cover_00 applied (the speech bubble "which way do you fix it each time?" is HTML text).
- v2.5 (2026-11-22): First Steps ⓪ (v1.2), ① (v1.6), and ② (v1.4) get the lab extension (ai-lab-extend). After the header, a "First time here? This page in 3 lines" block (what, why, use, plus abbreviation and symbol key). At 20 steps that involve formulas, a "Why this method?" block and a "Ask the assistant who struggles with math" block (school-math unit, formula-piece table, worked numbers checked). 20 step dialogues, including a Doctor question that checks AbaBot's hasty conclusion. Lab-extension copy is gathered in `build/extend_data.py` → `build/extend.json`, which `build.js` injects. Across the series, unit terms for sections are changed to stage, position, and item (including text in the knowledge-index module kgx.js), and "climbing up through the bottom" becomes "coming up from below and passing over the top." The ② bottom link is renamed to "Wait… do you like derivatives?"
- v2.4 (2026-11-19): First Steps ⓪ (v1.1) and ① get the persona review. ⓪: the parameter scale is corrected to "hundreds of billions or more"; the 0.2 calculation line is recast as words ("raise w / lower w") with the ∂ formula folded under "view the formula"; learning rate, cross-entropy, distribution shift, and false-alarm explanations added; the 0.3 scorecard gets a false-alarm row and a line saying a score chosen by validation is optimistic; a character band is added; and the figure caption no longer depends on layout. ①(v1.5): a one-line ⓪ summary at the top. LECTURE_GUIDE becomes the three-session intro guide (⓪ session table and quiz answer key), and the ⓪ cover-direction text fs_cover_00 is added.
- v2.3 (2026-11-18): The 0.1–0.4 introduction is split out of First Steps ① (the 0th chapter) into the new prelude **⓪ Optimization in AI Models** (`first_step_0.html`, `build/p6.src.html`, knowledge index kg_6, refs_6, meta_6). ① (v1.4) is retitled "Wait… do you like derivatives?" and starts at the prologue; ② is retitled "From the factory to AI." The series name becomes "First Steps in Optimization." The index gets a ⓪ card (training-error map and learning-path preview, a walk-through).
- v2.1 (2026-11-18): A mini game, "Get the ball to the bowl's bottom with one step size," is added to First Steps ② section 5.1, built on θ ← θ − η∇L in four panels: 1 round bowl (L = w₁² + w₂², 10 steps, distance shrinks by (1 − 2η) per step; η = 0.5 arrives in one, η > 1 bounces out); 2 elongated bowl (0.5w₁² + 4w₂², 25 steps, the steep axis sets η < 0.25 and the gentle axis sets the step count, best 14 steps); 3 fog (same bowl with the bowl and hole hidden, only a −∇L arrow at the feet and the loss, η can be changed mid-walk); 4 momentum ball (0.5w₁² + 12.5w₂², 20 steps, impossible with β = 0, 11 steps at η = 0.06 and β = 0.7). Three star levels (up to 12, saved in the browser), with a Haru, Moa, and Doctor commentary on each verdict and the formula logged at each step. Quiz of one question (the steep axis sets the step-size limit), verified by code/check_game51.js, and the LECTURE_GUIDE answer key is updated.
- v2.0 (2026-11-18): Volume 3 (v1.2) gets ⑥ "Self-bending coordinates — ∇ on cylinders and spheres," the series' hardest, "hell-gate" level, with Haru as E21 Waterfall Tears (img/diff_haru_5.webp). 3D experiment: switch between Cartesian, cylindrical, and spherical and the ∇V arrow stays the same (0° difference), only the unit vectors and components change; a dashed orange arrow that forgets the scale factor tilts at the wrong angle. Arc-length experiment r·Δθ, scale factors (1, r, 1) and (1, r, r sin θ), notation warning (θ is the azimuth on cylinders and the polar angle on spheres; books swap θ and φ), the r = 0 and sin θ = 0 assumptions, and links to feature scaling and natural gradient. Quiz of two questions, source [6] @matheorems (structure only, drawn new). Index: the Volume 3 card gets a hell-gate badge, and the difficulty text gets a hell-gate line. code/check_numbers3.js adds the ⑥ check.
- v1.9 (2026-11-16): Volume 1 (v1.5) gets ⑥ "Walking along the fence — Lagrange multipliers." On a 3D surface, a circular constraint curve (red) and the optimum; from a top-down contour map, a ∇f·∇g angle experiment (uneven ground / example f = x + y); two candidates (max and min) and the ∇g ≠ 0 assumption; the n + 1 equations; the experiment λ = shadow price (widening the fence gives df*/dc = λ); a notation warning (distinct from the eigenvalue λ in ③); quiz of two questions; source [19] matharium "Lagrange Multipliers" (structure only, drawn new). First Steps ② 4.2 and 5.4 link to Volume 1 ⑥. code/check_numbers.js adds the ⑥ check.
- v1.8.2 (2026-11-16): The First Steps ① and ② card previews are replaced with the same 3D maps as volumes 1–3. ①: the tangent on a hill surface and the top where the slope is 0. ②: the cross-section of four machines on the production surface Q = 2√(LK), with L = 16 people.
- v1.8.1 (2026-11-16): Difficulty badges are reassigned: bowl volume 1 uphill, volume 2 mountain climbing, volume 3 rock face (the higher the volume number, the harder). The "Intro" label on the volume 3 card is removed.
- v1.8 (2026-11-16): The First Steps title becomes "First Steps in Optimization — Starting from Derivatives." First Steps ① v1.3: a new 0th chapter. 0.1 the big picture of a neural network and a single neuron (0.2·0.5·0.43 → 0.608; the infographic gives only the order, redrawn new). 0.2 a repeated-learning dashboard for a faulty battery-cell neuron (path over a 3D error map, training and validation error, slope and correction per step). 0.3 multi-aspect scorecard (validation minimum at 16 steps vs 300 steps: training error is lower but one defect is missed). 0.4 pivoting = go back and re-plan (factory B: as-is, from scratch, or keep fixing). Three quiz questions, sources [10] and [11]. The gradient review is recast as "warm-up." Index: the two First Steps cards get preview pictures, and all five cards get Haru-expression difficulty badges (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01, E09, E20, E24).
- v1.7 (2026-11-16): Gradient, Jacobian, and Hessian are added. Volume 1 (v1.4) summary gets a comparison table of the three and a "line that ties them together" (transpose, the Hessian as the Jacobian of the gradient, definiteness tests, notation). ③ Hessian symmetry (Clairaut, Schwarz), Hesse and Sylvester, Newton's method with a "Newton step" button (it stops at saddles too), and one quiz question. ⑤ JVP and VJP. ② ∇ box gets a ∇² notation warning. Sources [14]–[18]. Volume 3 (v1.1): a Laplacian notation warning. First Steps ② (v1.2): section 5.3 links to the Hessian. The knowledge index adds six claims, and the broken source author name (Wikipedia) is fixed.
- v1.6.3 (2026-11-16): The ahnboat.xyz card opens the index (index.html). First Steps ① v1.2: after 3.1, a scene "Sales went up, so why is the profit shrinking?" (Sia, Moa, and Haru → AbaBot: "We just need to pick the number of batches with the most profit!"). Section 3.1 gets the line "If costs rise faster than revenue, profit falls." The showdown is changed to "Will we open even on a loss-making day?" (the shutdown point), tying it to AbaBot's realization.
- v1.6.2 (2026-11-16): First Steps ① and ② get the persona-audit fixes (both pages v1.1). The epilogue's "Euler equation" is corrected to the Euler–Lagrange equation of the calculus of variations and the maximum principle of optimal control, with a note on the three different "Eulers." 5.1 learning-rate 0.95 and 0.5 verdict wording is fixed; 5.4 makes the pairing of λ and fence radius c explicit; 4.4 gradient descent is explained as sliding without momentum; 5.1 the reason is fixed to "there is no formula that solves the zero-gradient condition in one step"; 5.3 nonlinearity sentence is tidied; ① unifies 1684 as "first published"; 1.2 states the secant interval h = 1; slider and showdown units are labeled (thousand won, ten thousand won, won); and the bread-factory showdown's "both lose money" verdict is explained.
- v1.3 (2026-11-14): Three cover pictures are applied (index, Volume 1, Volume 2).
- v1.2 (2026-11-14): Lab skill v1.14 applied. 8-2 color tokens (white background, -soft fills, character colors), button rules, canvas grid and stamp colors, the knowledge-index module at v1.14, and the cover directions rewritten with the v1.14 season phrase.
- v1.1 (2026-11-14): Persona audit applied. White background; quiz answer positions spread out; 3D viewpoint buttons and arrow keys; saddle-showdown sidestep generalized to the negative-eigenvector direction; Generative AI box sources strengthened; step count shown in the Volume 2 numeric summary; beginner order guide and one-line intuition; comment on the method for fitting cross-section size; mobile card grid; practical boxes (momentum, Adam, learning-rate schedules); instructor guide; cover badge hidden on the alternate cover.

## Volume 3 key figures (illustrative model)

| Experiment | Value |
|---|---|
| Source (x, y, z): box count (out − in) ÷ volume · formula ∇·F | 3.00 · 3 |
| Accelerating flow (x, 0, 0): divergence even though the arrows are parallel | 1.00 |
| Vortex (−y, x, 0): spin speed on the z-axis windmill · curl | 1.00 · (0, 0, 2) |
| Volume of a dye box, 0.5 s after the source | 4.48× = e^(3 × 0.5) |
| Laplacian: bowl · dome · saddle x² + y² − 2z² | 6 · −6 · 0 |
| Showdown correct: fruit fly (curl calculation) · AbaBot (surface appearance) | 4/4 · 2/4 |

## First Steps in Optimization key figures (illustrative example values)

| Experiment | Value |
|---|---|
| ① Bread factory (price 20,000 won): best output · profit | 10 batches · 40,000 won (at 15 batches, −60,000 won) |
| ① Shutdown point (AVC minimum) · break-even point (ATC minimum) | 8.75 · 15.85 (thousand won) |
| ① Showdown three-day profit total: fruit fly (MR = MC + shutdown) · AbaBot (MR = MC, always open) | −36.8 · −49.3 (day 3 −60.0 vs −72.6) |
| ② Factory (4 machines): number of people · output · profit | 16 people · 16 tons · 400,000 won |
| ② Minimum cost for 16 tons · λ = marginal cost | 113.14 · 7.07 (matches the extra cost of one more ton) |
| ② Showdown validation error: linear term · AbaBot (x₂²) · fruit fly (x₁·x₂) | 2.228 · 1.209 · 0.094 |

Planning document: `plan/optimization_first_step_outline_v3.md`, cover prompts: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="zh"></a>

# 坐标轴上的碗——用 3D 地图看模型最优化

以坐标轴表示权重、以高度表示误差的 3D 地图，是观看模型优化的研究室解说。也包含为初学微分者准备的入门三篇**「优化入门」**（⓪ 人工智能模型中的优化 → ① 你喜欢微分吗？ → ② 从工厂到人工智能）。遵循研究室技能 ai-lab-explainer v1.14（"白天的研究室"，白色背景）。由博士、助手小哈鲁、果蝇研究员、算盘宝与实习生西娅、茉雅主持。

- 网站：https://adminmrobo.github.io/optimization_3d_map/index.zh.html
- 作者 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 文件 | 内容 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 顶部"微分刚入门？→ 优化入门"横幅与难度表情（小哈鲁表情四级：散步·上坡·登山·攀岩），其下是碗形第1–3篇。六张卡片均附预览图与难度徽章。 | — |
| 优化入门 ⓪（导入） | `first_step_0.html` | 人工智能模型中的优化 — 0.1 计算一个神经元，0.2 反复学习仪表盘，0.3 训练与验证成绩单，0.4 在工厂 B 重新调整（转向）→ 以"修正方向由谁告诉我们？"连接到 ① 篇 | — |
| 优化入门 ①（入门） | `first_step_1.html` | 你喜欢微分吗？ — 序幕 → 热身（斜率复习）→ 第1章 为什么用（瞬时变化、边际、斜率为 0、偏微分/全微分）→ 第2章 历史（年表、极限、边际革命）→ 第3章 面包工厂（收入、成本、利润，MR = MC，停业点） | 烤得越多利润越高吗？→ 果蝇胜 (F) |
| 优化入门 ②（入门） | `first_step_2.html` | 第4章 工厂（多雇一人，拉格朗日与 λ = 边际成本，欧拉定理，微分方程）→ 第5章 人工智能（梯度下降与小游戏"把球放进碗里"，链式法则与反向传播，特征工程的非线性 vs 交互，正则项）→ 尾声（时间与成本见制造业篇） | 只加平方项就够了吗？→ 果蝇胜 (F) |
| 第1篇 数学篇 | `1_math_map.html` | ① 切面与一步 ② 梯度与法线（旗杆与影子） ③ 海森矩阵、特征值与步长极限 ④ 鞍点（薯片） ⑤ 雅可比与反向传播 ⑥ 沿围栏行走（拉格朗日乘数，影子价格） | 梯度为 0 就是谷底吗？→ 果蝇胜 (F) |
| 第2篇 实验室篇 | `2_experiment_lab.html` | ① 批量大小（三球赛跑） ② 学习率的极限 ③ 有 4,416 个权重的神经网络剖面 ④ Epoch 与过拟合 | 小批量还是全批量？→ 有条件 (C) |
| 第3篇 箭头场篇（入门） | `3_arrow_field.html` | 在真正的 x·y·z 三维空间中：① 偏导数（温度计） ② 梯度（指南针·等值面） ③ 散度（网格盒·颜料） ④ 旋度（风车） ⑤ 拉普拉斯算子（六个邻居） | 只看外形能知道风车是否在转吗？→ 果蝇胜 (F) |

七个页面均为白底单一 HTML 文件（外部请求仅一个字体）。3D 用 Canvas 2D 直接绘制，可拖动或用视角按钮与方向键旋转。页面末尾有知识索引（`#kg`）与本体·文献导出包（`#export`）。

## 语言

本系列提供韩语原文与六种外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 参考资料与版权

- matharium 信息图四张（曲面薯片的几何、向量微分算子、纳布拉（Del）算子——第3篇的基础，梯度·雅可比·海森矩阵）、matheorems 视频（图形曲面的雅可比与法线）、Machine Learning from Scratch 第39集·第43集（Facebook 短视频）——均为用户提供的资料。原始图片、视频与代码未放入本仓库，3D 与图形均为新绘制。
- 第39集·第43集说明文字中的数字，经运行视频中的代码确认可复现（第2篇定理的验证框）。页面中的实验是用相同思路新写的代码，因此数字略有不同。
- 论文：Dauphin 等（2014）、Li 等（2018）、Rumelhart·Hinton·Williams（1986）、Goodfellow·Bengio·Courville（2016）、Goyal 等（2017）、He 等（2016）、Ioffe·Szegedy（2015）、Polyak（1964）、Kingma·Ba（2015）、Song·Ermon（2019）、Gonzalez·Woods（2018）、Knott（1911）。入门篇：Leibniz（1684）、Bussotti（2003）、Lemaréchal（2012）、Hoerl·Kennard（1970）、Flux（1894）·HET website、微积分历史资料（Il Giardino di Archimede、Wikipedia）。
- 用户提供资料（信息图·视频）的原帖地址与发布日期尚未收到，故标注为"未确认"。
- 角色名称、设定与插图未经版权持有人安尚善许可，不得使用。

## 文件夹

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

重新生成：`python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主要数值（说明用模型，固定随机种子）

| 实验 | 数值 |
|---|---|
| 一个神经元碗底 (w, b)、误差 | (2.00, 1.01), 1.037 |
| 海森矩阵特征值 · 学习率极限 2/λmax | 1.99 · 5.99 · 0.334 |
| 看完 1,000 张卡后的误差：全批量 / 批量 10 | 8.020 / 1.068 |
| 100 步后的误差：全批量 / 批量 100 / 批量 10 | 1.037 / 1.039 / 1.068 |
| 鞍点对决停下处的误差：果蝇 / 算盘宝 | 0.000 / 1.000 |
| 神经网络（4·64·64·1，4,416 个权重）20 epoch 验证误差：η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 过拟合（训练 40 个）：验证误差最低轮数 · 1,500 轮后的训练 / 验证 | 5 · 0.0002 / 0.243 |

## 封面

三个页面均附有封面图（`img/`，WebP 1600·960）。原始 PNG 位于 `img/src/`，提示词见 `COVER_PROMPTS_optimization_3d_map.md`。

## 修改记录

- v2.8 (2026-11-22)：在碗 1–3 篇中加入"AI 判断角落——能直接相信这个答案吗？"（对决后、总结前，顶部目录加入"AI 判断"）。一个为说明设计的 AI 回答含三处错误论断 → 先自行判断 → 折叠框中给出博士的判定与依据数字。第1篇：学习率 0.5（极限 2 ÷ 5.99 ≈ 0.334，倍率约 −2.0）·斜率 0 = 谷底？·负特征值。第2篇：只看训练误差选最终模型（早停）·大批量必定更好？·"通常是 0.1"。第3篇：(y, x, 0) 风车·沙盒散度 1？（实际为 3）·圆柱角度斜率不变？（需除以距离）。
- v2.7 (2026-11-22)：在碗 1–3 篇中应用研究室扩展第 2 次——因公式较多，采用"先用语言、再用数字一次、公式折叠"。① 第1篇 ②~⑥ 与第3篇 ①~⑥ 的公式句子改用语言重写，原公式放入「用公式看（不懂也没关系）」折叠框（第1篇②切线·外积、③海森矩阵对称·牛顿、④双曲抛物面、⑤雅可比、⑥拉格朗日条件·影子价格、对决地形；第3篇⑥三种坐标系梯度等）。② 12 个橙色「不擅长数学的助手替你提问」框（第1篇 ①~⑥、第3篇 ①·③·④·⑤·⑥）——助手提问 → 先用语言 → 学校数学单元 → 用数字试算一次（编号步骤）→ 公式碎片表（折叠）→ 助手总结。数字全部重新计算确认（如步长 0.25·0.75·1.1 的倍率 0.5·−0.5·−1.2，圆上 x + y 最大 1.414·λ 0.707，沙盒 0.024 ÷ 0.008 = 3）。③ 30 秒复习（第1篇斜率·偏导，第3篇 ∇·∂），第2篇 3 行框加上"不懂公式也没关系"。④ 实验标签改为韩文说明（"∂f/∂u" → "u 方向斜率"，"λ₁" → "弯曲 1 (λ₁)"，"6 × (平均 − 中心) ÷ h² ≈ ∇²f" → "邻居平均算出的值"），∇ 表与第3篇标签改为先写名称。⑤ 行距 1.8。测验题数与知识索引节点数不变。
- v2.6 (2026-11-22)：反映人物复核的补充任务 1–5——② 总结表改为"先用语言"、公式移到后面；小游戏规则、尾声 Σ、欧拉–拉格朗日前加一句语言说明；5.4 凸性·4.2 等量线/等成本线的解释；「为什么用这个方法」框在手机（760px 以下）上默认折叠；两处业务框（① 3.3 淡季开工线，② 4.2 产量已定的报价）。⓪ 像素风封面 fs_cover_00 已应用（对话气泡"每次往哪边修改？"为 HTML 文字）。
- v2.5 (2026-11-22)：第一步 ⓪(v1.2)·①(v1.6)·②(v1.4) 套用实验室扩展（ai-lab-extend）——标题后加「第一次来的朋友——用三行看这一页」（是什么·为什么·用在哪里 + 缩写与符号解释），含公式的 20 个步骤加「为什么用这种方法」和「替不擅长数学的助手问一问」（中学数学单元、式子分解表、验算过的数字示例），20 处步骤对话（包括博士追问算盘宝草率的结论）。文案汇集于 `build/extend_data.py` → `build/extend.json`，由 `build.js` 嵌入。全系列将区块单位词与阶梯表达改为阶段·位置·项目（包括知识索引模块 kgx.js 文案），「从下往上穿过」→「从下方爬升并越过」。② 底部链接名改为「或许……你喜欢微分吗？」。
- v2.4 (2026-11-19)：第一步 ⓪(v1.1)·① 吸收角色评审——⓪ 参数规模改为「数千亿个以上」，0.2 计算行改为口语（「把 w 调高/调低」），∂ 式折叠为「以公式查看」，学习率·交叉熵·分布偏移·误报的解释，0.3 成绩单加入误报行和「用验证挑出的分数是乐观的」一句，人物标签，与排版无关的图标题。①(v1.5) 开头加 ⓪ 一句话摘要。LECTURE_GUIDE 改为入门 3 课时（⓪ 课时表·测验答案表），新增 ⓪ 封面说明 fs_cover_00。
- v2.3 (2026-11-18)：第一步 ① 的 0 章导论（0.1~0.4）拆出，新增导论篇 **⓪ 人工智能模型中的优化**（`first_step_0.html`、`build/p6.src.html`、知识索引 kg_6·refs_6·meta_6）。①(v1.4) 标题改为「或许……你喜欢微分吗？」，从序言开始，②标题整理为「从工厂到人工智能」。系列名称为「优化第一步」。目录新增 ⓪ 卡片（训练误差地图与学习路径预览，散步）。
- v2.1 (2026-11-18)：第一步 ② 5.1 新增小游戏「用一个步长把球放进碗底」——θ ← θ − η∇L 一行公式的四个版本：1 圆碗（L = w₁² + w₂²，10 步，距离乘以 (1 − 2η)——η = 0.5 一步到位，η > 1 会弹出），2 扁碗（0.5w₁² + 4w₂²，25 步，陡峭方向决定 η < 0.25，平缓方向决定步数，最少 14 步），3 雾（同一碗，隐藏碗与洞，脚下显示 −∇L 箭头与损失，途中可改 η），4 动量球（0.5w₁² + 12.5w₂²，20 步，β = 0 不可行，η = 0.06·β = 0.7 时 11 步）。三星评级（最多 12 颗，保存在浏览器），每次判定都有夏天·莫雅·博士解说，每步记录算式。测验 1 题（陡峭方向决定步长上限），code/check_game51.js 验算，LECTURE_GUIDE 更新答案表。
- v2.0 (2026-11-18)：第 3 篇(v1.2) 新增 ⑥「自弯曲的坐标——柱坐标与球坐标中的 ∇」，系列最高难度「地狱关」，夏天 E21 瀑布泪（img/diff_haru_5.webp）。3D 实验——切换直角、柱、球坐标，∇V 箭头不变（夹角 0°），只有单位向量与分量改变，漏掉倍率的箭头（橙色虚线）会因角度偏离。弧长 r·Δθ 实验，倍率 (1, r, 1)·(1, r, r sin θ)，记号注意（θ：柱坐标为方位角，球坐标为极角，各书 θ·φ 不同），r = 0·sin θ = 0 假设，连接特征缩放·自然梯度，测验 2 题，来源 [6] @matheorems（仅参考结构，重新绘制）。目录：第 3 篇卡片加地狱徽章，难度说明加一句地狱。code/check_numbers3.js 新增 ⑥ 验算。
- v1.9 (2026-11-16)：第 1 篇(v1.5) 新增 ⑥「沿着围栏走——拉格朗日乘子」——3D 曲面上的圆形约束曲线（红色）与最优点，俯视等高线中 ∇f·∇g 夹角实验（弯曲的土地 / 示例 f = x + y），两个候选点（最大·最小）与 ∇g ≠ 0 假设，n + 1 个方程，λ = 影子价格（放宽围栏时 df*/dc = λ），记号注意（区别于 ③ 的特征值 λ），测验 2 题，来源 [19] matharium「Lagrange Multipliers」（仅参考结构，重新绘制）。第一步 ② 4.2·5.4 与第 1 篇 ⑥ 衔接。code/check_numbers.js 新增 ⑥ 验算。
- v1.8.2 (2026-11-16)：第一步 ①·② 卡片预览更换为与第 1~3 篇相同的 3D 地图——① 山丘曲面的切线与斜率为 0 的山顶，② 生产量曲面 Q = 2√(LK) 上 4 台机器的截面与 L = 16 人。
- v1.8.1 (2026-11-16)：难度徽章重新分配——碗第 1 篇上坡、第 2 篇登山、第 3 篇攀岩（篇号越大越难）。删除第 3 篇卡片上的「入门」标注。
- v1.8 (2026-11-16)：第一步名称改为「优化第一步——从微分开始」。第一步 ① v1.3——新增 0 章导论：0.1 神经网络大图与单个神经元（0.2·0.5·0.43 → 0.608，信息图仅参考顺序，重新绘制），0.2 电池电芯不良神经元的反复学习仪表盘（3D 误差地图上的路径，训练与验证误差，每步的梯度与修改量），0.3 多方面成绩单（验证最低 16 步 vs 300 步——训练误差低但漏掉 1 个不良品），0.4 枢轴 = 回头重新调整（工厂 B：照旧·从头·接着修改），测验 3 题，来源 [10]·[11]。梯度复习改为「热身运动」。目录：第一步两张卡片加预览图，五张卡片都加夏天表情难度徽章（img/diff_haru_1~4.webp，fruitfly-lab-expressions E01·E09·E20·E24）。
- v1.7 (2026-11-16)：反映梯度·雅可比·海森矩阵——第 1 篇(v1.4) 总结加入三者对比表与「连接三者的线」（转置·海森 = 梯度的雅可比，正定判定，记号），③ 海森矩阵对称（克莱罗·施瓦茨）、海森与西尔维斯特·牛顿法及「牛顿一步」按钮（鞍点也会停下）、测验 1 题，⑤ JVP·VJP，② ∇ 框加 ∇² 记号注意，来源 [14]~[18]。第 3 篇(v1.1) 拉普拉斯算子位置记号注意，第一步 ②(v1.2) 5.3 → 海森桥接。知识索引新增 6 条主张，修正损坏来源的作者名（Wikipedia）。
- v1.6.3 (2026-11-16)：ahnboat.xyz 卡片改为通过目录（index.html）打开。第一步 ① v1.2——3.1 之后加「卖得很多，为什么剩下的钱反而变少？」场景（夏天·莫雅·Haru → 算盘宝「要选出赚得最多的那几批！」），3.1 加「成本增长快于收入则利润减少」的说明，把对决改为「亏损的日子还开门吗？」（停业点），与算盘宝的领悟衔接。
- v1.6.2 (2026-11-16)：优化第一步 ①·② 角色评审修正（两页 v1.1）——尾声中的「欧拉方程」更正为变分法的欧拉–拉格朗日方程·最优控制的最大值原理，并加入「欧拉三次」区分说明，5.1 学习率 0.95·0.5 判定文字修正，5.4 明确 λ 与围栏半径 c 的对应，4.4 梯度下降 = 无惯性的滑动，5.1 修正原因为「没有一次求出梯度为 0 的公式」，5.3 非线性句子润色，① 统一 1684 年为「首次出版」，1.2 明确割线间距 h = 1，滑块与对决表的单位标注（千元·万元·元），面包工厂对决「双方亏损」判定的解说。
- v1.3 (2026-11-14)：反映封面三张图（目录·第 1 篇·第 2 篇）。
- v1.2 (2026-11-14)：实验室技能 v1.14 套用——8-2 颜色令牌（白底·-soft 填充·角色色），按钮规则，画布网格与印章颜色，知识索引模块 v1.14 版，封面说明改为 v1.14 季节语句。
- v1.1 (2026-11-14)：反映角色评审——白底，测验答案位置分散，3D 视角按钮与方向键，鞍点滑块，鞍点对决的侧身闪避推广为负特征向量方向，生成式 AI 框补充来源，第 2 篇数字摘要标注步数，初学者阅读顺序说明与一句话直觉，单元尺寸适配方式注释，移动端卡片网格，实务框（动量·Adam·学习率计划），讲师用指南，替代封面徽章隐藏。

## 第 3 篇主要数值（说明用模型）

| 实验 | 数值 |
|---|---|
| 源 (x, y, z)：盒子计数（流出 − 流入）÷ 体积 · 公式 ∇·F | 3.00 · 3 |
| 加速流 (x, 0, 0)：箭头平行也会发散 | 1.00 |
| 漩涡 (−y, x, 0)：z 轴风车速度 · 旋度 | 1.00 · (0, 0, 2) |
| 从源头 0.5 秒后的颜料盒体积 | 4.48 倍 = e^(3 × 0.5) |
| 拉普拉斯算子：碗 · 圆顶 · 鞍面 x² + y² − 2z² | 6 · −6 · 0 |
| 对决猜对次数：果蝇（计算旋度）· 算盘宝（看外形） | 4/4 · 2/4 |

## 优化第一步主要数值（说明用示例值）

| 实验 | 数值 |
|---|---|
| ① 面包工厂（价格 2 万元）：最优产量 · 利润 | 10 批 · 4 万元（15 批则 −6 万元） |
| ① 停业点（AVC 最低）· 盈亏平衡点（ATC 最低） | 8.75 · 15.85（千元） |
| ① 对决三天利润合计：果蝇（MR = MC + 停业）· 算盘宝（MR = MC，总是开门） | −36.8 · −49.3（第 3 天 −60.0 vs −72.6） |
| ② 工厂（4 台机器）：人数 · 产量 · 利润 | 16 人 · 16 吨 · 40 万元 |
| ② 16 吨的最小成本 · λ = 边际成本 | 113.14 · 7.07（与多 1 吨的成本一致） |
| ② 对决验证误差：一次项 · 算盘宝（x₂²）· 果蝇（x₁·x₂） | 2.228 · 1.209 · 0.094 |

计划文档：`plan/最优化第一步_构成方案_v3.md`，封面说明：`plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ja"></a>

# 座標軸の上の器 ― 3Dマップで見るモデルの最適化

重みを座標軸に、誤差を高さにした3D地図の上でモデル最適化を見る研究室の解説です。微分が初めての方のための入門3編「最適化はじめの一歩」(⓪ 人工知能モデルでの最適化 → ① もしかして…微分がお好きですか? → ② 工場から人工知能まで)もあります。研究室スキル ai-lab-explainer v1.14(「昼の研究室」、白background)に従います。博士・助手のハル、ショウジョウバエ研究員、アバボットと、インターンのシア・モアが進行します。

- サイト: https://adminmrobo.github.io/optimization_3d_map/index.ja.html
- 執筆 安相善((株)M-Robo 代表)・[著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ファイル | 内容 | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 一番上の「微分が初めてなら → 最適化はじめの一歩」の帯と難易度の顔表(ハルの表情4段階: 散歩・坂道・登山・岩壁)、その下に器の1〜3編。カード6枚すべてに予告の絵と難易度バッジ | — |
| 最適化はじめの一歩 ⓪(導入) | `first_step_0.html` | 人工知能モデルでの最適化 — 0.1 ニューロン一つの計算、0.2 反復学習ダッシュボード、0.3 訓練・検証の成績表、0.4 工場Bで立て直し(ピボッティング) → 「どちらに直すかは誰が教えてくれる?」で①編へつながる | — |
| 最適化はじめの一歩 ①(入門) | `first_step_1.html` | もしかして…微分がお好きですか? — プロローグ → 準備運動(傾きの復習) → 1章 なぜ使うか(瞬間の変化・限界・傾き0・偏微分/全微分) → 2章 歴史(年表・極限・限界革命) → 3章 パン工場(収入・費用・利益、MR = MC、操業停止点) | たくさん焼くほど利益は増える? → ショウジョウバエ勝ち (F) |
| 最適化はじめの一歩 ②(入門) | `first_step_2.html` | 4章 工場(人を一人増やす、ラグランジアンとλ = 限界費用、オイラーの定理、微分方程式) → 5章 人工知能(勾配降下とミニゲーム「器にボールを入れる」、連鎖律・誤差逆伝播、特徴量設計の非線形性 vs 相互作用、正則化項) → エピローグ(時間・費用は製造業編) | 二乗項を入れれば全部うまくいく? → ショウジョウバエ勝ち (F) |
| 第1編 数学編 | `1_math_map.html` | ① 断面と一歩 ② 勾配と法線(旗竿と影) ③ ヘッセ行列・固有値・歩幅の限界 ④ 鞍点(ポテトチップス) ⑤ ヤコビアンと誤差逆伝播 ⑥ 囲いに沿って歩く(ラグランジュの未定乗数、影の価格) | 傾き0なら底? → ショウジョウバエ勝ち (F) |
| 第2編 実験室編 | `2_experiment_lab.html` | ① バッチサイズ(ボール三つの競走) ② 学習率の限界 ③ 重み4,416個のネットワークの断面 ④ エポックと過学習 | 小さいバッチか、全部のバッチか → 条件付き (C) |
| 第3編 矢印の畑編(入門) | `3_arrow_field.html` | 本物のx・y・z三軸空間で ① 偏微分(温度計) ② 勾配(羅針盤・等位面) ③ 発散(網の箱・インク) ④ 回転(風車) ⑤ ラプラシアン(隣の六軒) | 見た目で風車が回るか分かる? → ショウジョウバエ勝ち (F) |

七つのページはすべて白背景の単一HTMLファイルです(外部リクエストはフォント一つ)。3Dは Canvas 2D で直接描いており、ドラッグや視点ボタン・矢印キーで回せます。ページ末尾に知識索引(`#kg`)とオントロジー・書誌パッケージ(`#export`)があります。

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方: 画面上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## 元になった資料と著作権

- matharium のインフォグラフィック4枚(曲面ポテトチップスの幾何、ベクトル微分演算子、ナブラ(Del)演算子 — 第3編の下地、勾配・ヤコビアン・ヘッセ行列)、matheorems の動画(グラフ曲面のヤコビアンと法線)、Machine Learning from Scratch 第39話・第43話(Facebookリール) — ユーザーが提供した資料です。原本の図・動画・コードはこのリポジトリに入れておらず、3Dとグラフはすべて新しく描きました。
- 第39話・第43話の説明文の数値は、動画内のコードを移して実行し、そのまま再現されることを確認しました(第2編の定理の検証ボックス)。ページの実験は同じ発想で新しく書いたコードなので、数値は少し違います。
- 論文: Dauphin ほか(2014)、Li ほか(2018)、Rumelhart・Hinton・Williams(1986)、Goodfellow・Bengio・Courville(2016)、Goyal ほか(2017)、He ほか(2016)、Ioffe・Szegedy(2015)、Polyak(1964)、Kingma・Ba(2015)、Song・Ermon(2019)、Gonzalez・Woods(2018)、Knott(1911)。はじめの一歩編: Leibniz(1684)、Bussotti(2003)、Lemaréchal(2012)、Hoerl・Kennard(1970)、Flux(1894)・HET website、微積分の歴史資料(Il Giardino di Archimede、Wikipedia)。
- ユーザー提供資料(インフォグラフィック・動画)の元の投稿アドレス・投稿日は、まだ受け取れていないため「未確認」と記しました。
- キャラクター名・設定・絵は著作権者の安相善の許可なく使用できません。

## フォルダ

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

作り直し: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## 主な数値 (説明用モデル、シード固定)

| 実験 | 値 |
|---|---|
| ニューロン一つの器の底 (w, b)、誤差 | (2.00, 1.01), 1.037 |
| ヘッセ行列の固有値 · 学習率の限界 2/λmax | 1.99 · 5.99 · 0.334 |
| カード1,000枚を見た後の誤差: 全バッチ / バッチ10 | 8.020 / 1.068 |
| 100歩後の誤差: 全バッチ / バッチ100 / バッチ10 | 1.037 / 1.039 / 1.068 |
| 鞍点対決で止まった場所の誤差: ショウジョウバエ / アバボット | 0.000 / 1.000 |
| ニューラルネット(4·64·64·1、重み4,416個)20エポック後の検証誤差: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| 過学習（訓練40個）：検証の最低エポック · 1,500エポック後の訓練 / 検証 | 5 · 0.0002 / 0.243 |

## 表紙

三つのページすべてに表紙の絵が入っています(`img/`、WebP 1600·960)。原本PNGは `img/src/` にあり、指示文は `COVER_PROMPTS_optimization_3d_map.md` です。

## 修正の内訳

- v2.8 (2026-11-22): 器の1〜3編に「AI判断コーナー — この答えをそのまま信じてよい?」を追加(対決の後、整理の前、上の目次に「AI判断」)。説明用に作ったAIの回答一つに誤った主張が3つ → まず自分で判断 → 折りたたみボックスで博士の判定と根拠の数字。1編: 学習率0.5(限界2 ÷ 5.99 ≈ 0.334、倍率約−2.0)・傾き0 = 底?・負の固有値。2編: 訓練誤差だけで最後のモデルを選ぶ(早期終了)・大きいバッチは常に良い?・「普通は0.1」。3編: (y, x, 0) の風車・サンプルの発散1?(実際は3)・円筒の角度の傾きはそのまま?(距離で割る)。
- v2.7 (2026-11-22): 器の1〜3編に研究室の拡張2次適用 — 数式が多いという意見を受け「言葉でまず、数字で一度、式は折りたたみ」。① 1編 ②〜⑥・3編 ①〜⑥の数式文を言葉で書き直し、元の式は「式で見ると(分からなくても大丈夫です)」折りたたみボックスへ(1編 ② 接線・外積、③ ヘッセ行列の対称・ニュートン、④ 双曲放物面、⑤ ヤコビアン、⑥ ラグランジュ条件・影の価格、対決の地形 / 3編 ⑥ 三つの座標系の勾配 など)。② オレンジの「数学の式が苦手な助手が代わりに聞きます」ボックス12個(1編 ①〜⑥、3編 ①・③・④・⑤・⑥) — 助手の質問 → 言葉でまず → 学校の数学の単元 → 数字で一度やってみる(番号つきの段階) → 式の部品の表(折りたたみ) → 助手のまとめ。数字はすべて計算し直して確認(例: 歩幅0.25・0.75・1.1の倍率0.5・−0.5・−1.2、円の上の x + y の最大1.414・λ 0.707、サンプルのボックス 0.024 ÷ 0.008 = 3)。③ 30秒の復習(1編 傾き・偏微分、3編 ∇・∂)、2編の3行ボックスに「式が分からなくても大丈夫です」。④ 実験の表示名を日本語に(「∂f/∂u」→「u方向の傾き」、「λ₁」→「曲がり1 (λ₁)」、「6 × (平均 − 中心) ÷ h² ≈ ∇²f」→「隣の平均で測った値」)、∇の表と3編のタグを名前が先に。⑤ 行間1.8。クイズ数・知識索引のノード数はそのまま。
- v2.6 (2026-11-22): ペルソナ再検査の補完課題1〜5を反映 — ② 整理の表を「言葉で言うと」を先に・式は後ろへ、ミニゲームのルール・エピローグのΣ・オイラー–ラグランジュの前に一言、5.4 凸性・4.2 等量線/等費用線の解説、「なぜこの方法を使うか」ボックスは携帯(760px以下)では折りたたみで開始、業務ボックス2か所(① 3.3 閑散期のライン稼働、② 4.2 納品量が決まった見積もり)。⓪ ピクセル風の表紙 fs_cover_00 を反映(吹き出し「毎回どちらに直すの?」はHTMLの文字)。
- v2.5 (2026-11-22): 最初の一歩 ⓪(v1.2)・①(v1.6)・②(v1.4)に研究室拡張(ai-lab-extend)を適用 — 冒頭の「初めての方へ — このページを3行で」（何・なぜ・業務 + 略語・記号の解説）、数式のある段階20か所に「なぜこの方法を使うのか」と「数式が苦手な助手が代わりに聞きます」（学校数学の単元、式の部品表、検算した数字の例）、段階の対話20か所（アバボットの早まった結論を確かめる博士の質問を含む）。文言は `build/extend_data.py` → `build/extend.json` にまとめ、`build.js` が差し込みます。シリーズ全体で区画の単位語や梯子の表現を段階・位置・項目に変更（知識索引モジュール kgx.js の文言を含む）、「下から突き抜けて上る」→「下から上がって上へ越える」。② 下のリンク名を「もしかして… 微分好きですか？」に。
- v2.4 (2026-11-19): 第1歩 ⓪(v1.1)·①ペルソナ評価を反映 — ⓪ パラメータ規模を「数千億個以上」に修正、0.2の計算行を言葉（「wを上げる/下げる」）に変え、∂式は「数式で見る」で畳む、学習率・交差エントロピー・分布のずれ・誤報の解説、0.3の成績表に誤報の行と「検証で選んだ点数は楽観的」の一行、登場人物の帯、配置と無関係な図のタイトル。①(v1.5)の冒頭に ⓪ の一行要約。LECTURE_GUIDE を入門3時限（⓪ 時限表・クイズ正答表）に、⓪ 表紙の指示文 fs_cover_00 を追加。
- v2.3 (2026-11-18): 第1歩 ①の0章・序論（0.1〜0.4）を切り出し、導入編 **⓪ 人工知能モデルにおける最適化**（`first_step_0.html`、`build/p6.src.html`、知識索引 kg_6・refs_6・meta_6）を新設。①(v1.4)はタイトルを「もしかして… 微分はお好きですか？」に変え、プロローグから開始、②はタイトルを「工場から人工知能まで」に整理。シリーズ名は「最適化の第1歩」。目次に ⓪ カード（訓練誤差の地図と学習経路の予告、散歩）を追加。
- v2.1 (2026-11-18): 第1歩 ② 5.1にミニゲーム「歩幅ひとつでボールを器の底に入れろ」を新設 — θ ← θ − η∇L 一行で行う4判構成：1 丸い器（L = w₁² + w₂²、10歩、距離 (1 − 2η)倍 — η = 0.5 なら一度で、η > 1 なら跳ね出す）、2 細長い器（0.5w₁² + 4w₂²、25歩、急な軸が η < 0.25 を決め、緩やかな軸が歩数を決める、最高14歩）、3 霧（同じ器、器と穴を隠す、足元の −∇L 矢印と損失のみ、歩きの途中で η を変更可）、4 モメンタムのボール（0.5w₁² + 12.5w₂²、20歩、β = 0 では不可、η = 0.06・β = 0.7 で11歩）。星3段階（最大12個、ブラウザに保存）、判定ごとにハル・モア・博士の解説、歩ごとに式を記録。クイズ1問（急な軸が歩幅の限界を決める）、code/check_game51.js で検算、LECTURE_GUIDE の正答表を更新。
- v2.0 (2026-11-18): 3編(v1.2) ⑥「自ら曲がる座標 — 円柱・球面での ∇」を新設、シリーズ最高難度「ヘルゲート」（ハル E21 滝の涙、img/diff_haru_5.webp）。3Dの実験 — 直交・円柱・球面を切り替えても ∇V の矢印はそのまま（差 0°）、単位ベクトルと成分だけが変わり、倍率を忘れた矢印（橙の点線）が狂う角度。弧長 r·Δθ の実験、倍率 (1, r, 1)・(1, r, r sin θ)、表記の注意（θ：円柱は方位角、球面は極角、本ごとに θ・φ が変わる）、r = 0・sin θ = 0 の仮定、特性スケーリング・自然勾配への接続、クイズ2問、出典 [6] @matheorems（構成のみ参考、新たに描画）。目次：3編カードにヘルゲートのバッジ、難度説明にヘルゲートの一行。code/check_numbers3.js に ⑥ の検算を追加。
- v1.9 (2026-11-16): 1編(v1.5) ⑥「囲いに沿って歩く — ラグランジュの乗数」を新設 — 3Dの曲面上に円形の制約曲線（赤）と最適点、上から見た等高線での ∇f・∇g の角度実験（曲がった地面 / 例題 f = x + y）、候補2つ（最大・最小）と ∇g ≠ 0 の仮定、n + 1 個の式、λ = 影の価格（囲いを広げると df*/dc = λ）の実験、表記の注意（③の固有値 λ と区別）、クイズ2問、出典 [19] matharium「Lagrange Multipliers」（構成のみ参考、新たに描画）。第1歩 ② 4.2・5.4 から1編 ⑥ への橋渡し。code/check_numbers.js に ⑥ の検算を追加。
- v1.8.2 (2026-11-16): 第1歩 ①・② のカードのプレビューを1〜3編と同じ3Dの地図に差し替え — ① 丘の曲面の接線と傾きゼロの頂上、② 生産量の曲面 Q = 2√(LK) 上の機械4台の断面と L = 16人。
- v1.8.1 (2026-11-16): 難度バッジの再配分 — 器の1編は坂道、2編は登山、3編は岩壁（編の番号が大きいほど難しく）。3編カードの「入門」表記を削除。
- v1.8 (2026-11-16): 第1歩の名前を「最適化の第1歩 — 微分から始めよう」に変更。第1歩 ① v1.3 — 0章・序論を新設: 0.1 ニューラルネットワークの大きな絵と神経細胞1つ（0.2・0.5・0.43 → 0.608、インフォグラフィックは順序のみ参考にし新たに描画）、0.2 バッテリーセルの不良ニューロンの反復学習ダッシュボード（3D誤差地図上の経路、訓練・検証誤差、歩ごとの傾きと直した量）、0.3 複数の側面の成績表（検証の最低は16歩 vs 300歩 — 訓練誤差は低いが不良1個を見逃す）、0.4 ピボッティング = 戻って整え直す（工場B: そのまま・最初から・続きから直す）、クイズ3問、出典 [10]・[11]。勾配の復習は「準備運動」に。目次：第1歩カード2枚にプレビュー図、5枚すべてにハルの表情による難度バッジ（img/diff_haru_1〜4.webp、fruitfly-lab-expressions E01・E09・E20・E24）。
- v1.7 (2026-11-16): 勾配・ヤコビアン・ヘシアンを反映 — 1編(v1.4)のまとめに3つの比較表と「3つをつなぐ線」（転置・ヘシアン = 勾配のヤコビアン・定符号の判定・表記）、③ ヘシアンの対称性（クレロー・シュワルツ）・ヘッセと シルヴェスター・ニュートン法と「ニュートンの一歩」ボタン（鞍点でも止まる）・クイズ1問、⑤ JVP・VJP、② ∇ の箱に ∇² の表記の注意、出典 [14]〜[18]。3編(v1.1) のラプラシアンの位置の表記の注意、第1歩 ②(v1.2) 5.3 → ヘシアンへの橋渡し。知識索引に主張を6つ追加、壊れていた出典の著者名（Wikipedia）を修正。
- v1.6.3 (2026-11-16): ahnboat.xyz のカードが目次（index.html）で開くように変更。第1歩 ① v1.2 — 3.1 の後に「たくさん売ったのに、なぜ残るお金が減るの？」の場面（シア・モア・ハル → アバボット「何判が一番儲かるか選ぶんですよ！」）、3.1 に「収入より費用が速く増えると利益は減る」の説明、対決を「損の出る日にも店を開けるか？」（操業停止点）に変えて、アバボットの気づきとつながるように。
- v1.6.2 (2026-11-16): 最適化の第1歩 ①・② のペルソナ監査を反映（両ページ v1.1）— エピローグの「オイラー方程式」を変分法のオイラー–ラグランジュ方程式・最適制御の最大原理に修正し「オイラーが3回」の区別を案内、5.1 学習率 0.95・0.5 の判定文を修正、5.4 λ と囲いの半径 c の対応を明記、4.4 勾配降下 = 慣性のない滑り、5.1 「傾き0を一度に解く公式がない」に理由を修正、5.3 非線形性の文の推敲、① 1684年を「初めて出版」に統一、1.2 割線の間隔 h = 1 を明記、スライダーと対決表の単位表記（千円・万円・円）、パン工場対決の「両方損」の判定の解説。
- v1.3 (2026-11-14): 表紙の絵3枚を反映（目次・1編・2編）。
- v1.2 (2026-11-14): 研究室スキル v1.14 を適用 — 8-2 色トークン（白背景・-soft の塗り・キャラクターの色）、ボタン規則、キャンバスの格子・スタンプの色、知識索引モジュール v1.14 版、表紙の指示文を v1.14 シーズンの一節に。
- v1.1 (2026-11-14): ペルソナ監査を反映 — 白背景、クイズの正答位置の分散、3D視点ボタン・矢印キー、ヤコビアンの点スライダー、鞍点対決の身を引く動きを負の固有ベクトル方向へ一般化、生成AI箱の出典補強、2編の数値要約に歩数の表記、入門者の順序案内・一行の直観、断面の大きさ合わせ方式の注釈、モバイルのカード格子、実務箱（モメンタム・Adam・学習率スケジュール）、講師用ガイド、代替表紙のバッジ非表示。

## 3編 主要数値（説明用モデル）

| 実験 | 値 |
|---|---|
| 湧き出し (x, y, z): 箱の収支 (出る − 入る) ÷ 体積 · 式 ∇·F | 3.00 · 3 |
| 加速する流れ (x, 0, 0): 矢印が平行でも発散 | 1.00 |
| 渦 (−y, x, 0): z軸の風車の速さ · 回転 | 1.00 · (0, 0, 2) |
| インクの箱の体積、湧き出しから0.5秒後 | 4.48倍 = e^(3 × 0.5) |
| ラプラシアン: お椀 · ドーム · 鞍 x² + y² − 2z² | 6 · −6 · 0 |
| 対決の正解数: 初期ショウジョウバエ（回転を計算） · アバボット（見た目） | 4/4 · 2/4 |

## 最適化の第1歩 主要数値（説明用の例示値）

| 実験 | 値 |
|---|---|
| ① パン工場（価格2万円）: 最適生産量 · 利益 | 10判 · 4万円（15判なら −6万円） |
| ① 操業停止点（AVC最低） · 損益分岐点（ATC最低） | 8.75 · 15.85（千円） |
| ① 対決3日の利益合計: ショウジョウバエ（MR = MC + 停止） · アバボット（MR = MC、常に開店） | −36.8 · −49.3（3日目 −60.0 vs −72.6） |
| ② 工場（機械4台）: 人数 · 生産 · 利益 | 16人 · 16トン · 40万円 |
| ② 16トンの最小費用 · λ = 限界費用 | 113.14 · 7.07（1トン増の費用と一致） |
| ② 対決の検証誤差: 一次の項 · アバボット（x₂²） · ショウジョウバエ（x₁·x₂） | 2.228 · 1.209 · 0.094 |

企画文書: `plan/最適化第一歩_構成案_v3.md`、表紙の指示文: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="uz"></a>

# Koordinata oʻqlaridagi idish — 3D xarita orqali model optimallashtirish

Og‘irliklarni koordinata o‘qlari, xatoni balandlik qilib olingan 3D xarita ustida model optimallashtirishni ko‘rsatadigan laboratoriya sharhi. Hosilani endi boshlaganlar uchun mo‘ljallangan uch qismli **«Optimallashtirish birinchi qadam»** (⓪ Sun’iy intellekt modelida optimallashtirish → ① Hosila yoqadimi? → ② Fabrikadan sun’iy intellektgacha) ham bor. Laboratoriya ko‘nikmasi ai-lab-explainer v1.14 («Kunduzgi laboratoriya», oq fon)ga amal qiladi. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot, shuningdek stajyorlar Sia va Moa olib boradi.

- Sayt: https://adminmrobo.github.io/optimization_3d_map/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| qism | Fayllar | Mazmun | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | Tepadagi "Hosila birinchi marta bo‘lsa → Optimallashtirish birinchi qadam" tasmasi va Haruning yuz ifodasi bilan qiyinlik jadvali (sayr, ko‘tarilish, tog‘ tirmashish, qoya), undan keyin idish 1–3 qismlari. Oltita kartaning hammasida oldindan ko‘rish rasmi va qiyinlik belgisi bor | — |
| Optimallashtirish birinchi qadam ⓪ (kirish) | `first_step_0.html` | Sun’iy intellekt modelida optimallashtirish — 0.1 bitta neyronni hisoblash, 0.2 takroriy o‘rganish boshqaruv paneli, 0.3 mashq/tekshiruv baho varaqasi, 0.4 fabrika B da qayta yo‘nalish (pivot) → «Qaysi tomonga tuzatishni kim aytadi?» savoli bilan ① qismga bog‘lanadi | — |
| Optimallashtirish birinchi qadam ① (kirish) | `first_step_1.html` | Hosila yoqadimi? — prolog → isitish mashqi (qiyalikni takrorlash) → 1-bob nega kerak (lahzali o‘zgarish, chegara, qiyalik 0, xususiy/to‘liq hosila) → 2-bob tarix (xronologiya, limit, chegaraviy inqilob) → 3-bob non fabrikasi (daromad, xarajat, foyda, MR = MC, ishlab chiqarishni to‘xtatish nuqtasi) | Ko‘proq pishirsak foyda ko‘payadimi? → Pashsha g‘olib (F) |
| Optimallashtirish birinchi qadam ② (kirish) | `first_step_2.html` | 4-bob fabrika (yana bir odam, Lagranjian va λ = chegaraviy xarajat, Eyler teoremasi, differensial tenglamalar) → 5-bob sun’iy intellekt (pastga tushish va «idishga to‘p solish» mini o‘yini, zanjir qoidasi va teskari tarqalish, xususiyat muhandisligi: nochiziqlilik va o‘zaro ta’sir, muntazamlashtirish) → epilog (vaqt va xarajat — ishlab chiqarish qismida) | Faqat kvadrat had qo‘shsak hammasi hal bo‘ladimi? → Pashsha g‘olib (F) |
| 1-qism matematika | `1_math_map.html` | ① Kesim va bir qadam ② Gradiyent va normal (bayroq va soya) ③ Gessian, xos qiymatlar va qadam chegarasi ④ Egar nuqtasi (kartoshka chipsi) ⑤ Yakobian va teskari tarqalish ⑥ To‘siq bo‘ylab yurish (Lagranj ko‘paytuvchisi, soya narxi) | Gradiyent 0 bo‘lsa tubmi? → Pashsha g‘olib (F) |
| 2-qism tajriba laboratoriyasi | `2_experiment_lab.html` | ① Paket oʻlchami (uchta toʻp poygasi) ② Oʻrganish tezligi chegarasi ③ 4416 vaznli neyron tarmoq kesimi ④ Davr va haddan tashqari moslashish | Kichik paketmi, to‘liq paketmi → shartli (C) |
| 3-qism o‘q maydoni (kirish) | `3_arrow_field.html` | Haqiqiy x·y·z uch o‘qli fazoda ① xususiy hosila (termometr) ② gradiyent (kompas, sath yuzasi) ③ divergensiya (to‘r qutisi, bo‘yoq) ④ rotor (parrak) ⑤ Laplasian (oltita qo‘shni uy) | Tashqi ko‘rinishdan parrak aylanayotganini bilsa bo‘ladimi? → Pashsha g‘olib (F) |

Yetti sahifaning hammasi oq fonli yagona HTML fayl (tashqi so‘rov — bitta shrift). 3D Canvas 2D bilan chizilgan, sudrab yoki ko‘rinish tugmalari va o‘q tugmalari bilan aylantiriladi. Sahifa oxirida bilim indeksi (`#kg`) va ontologiya-bibliografiya to‘plami (`#export`) bor.

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili bilan kirsangiz, o‘sha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tarjima fayli `nom.til_kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Asos materiallar va mualliflik huquqi

- matharium infografika 4 varaq (egri chipsning geometriyasi, vektor differensial operatorlari, nabla (Del) operatori — 3-qismning asosi, gradiyent·Yakobian·Gessian), matheorems video (grafik sirtining Yakobiani va normali), Machine Learning from Scratch 39 va 43-qismlar (Facebook rilslari) — foydalanuvchi taqdim etgan materiallar. Asl rasm, video va kod bu omborga joylanmagan, 3D va grafiklarning hammasi qayta chizilgan.
- 39 va 43-qism tavsifidagi sonlar videodagi kod ko‘chirilib ishga tushirilganda aynan takrorlangani tekshirilgan (2-qism xulosasidagi tekshiruv qutisi). Sahifadagi tajribalar xuddi shu g‘oya bo‘yicha qayta yozilgan kod bilan, shuning uchun sonlar biroz farq qiladi.
- Maqolalar: Dauphin va boshq. (2014), Li va boshq. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal va boshq. (2017), He va boshq. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Birinchi qadam qismi: Leybnits (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) va HET veb-sayti, hisob tarixi manbalari (Il Giardino di Archimede, Wikipedia).
- Foydalanuvchi taqdim etgan materiallarning (infografika va video) asl post manzili va sanasi hali olinmagan, shuning uchun "aniqlanmagan" deb yozilgan.
- Qahramon nomlari, sozlamalari va rasmlardan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanish mumkin emas.

## Papka

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Qayta yaratish: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Asosiy sonlar (tushuntirish modeli, tasodif qiymati belgilangan)

| Tajriba | Qiymat |
|---|---|
| Bitta neyron idishi tubi (w, b), xato | (2.00, 1.01), 1.037 |
| Gessian xos qiymatlari · o‘rganish tezligi chegarasi 2/λmax | 1.99 · 5.99 · 0.334 |
| 1000 karta koʻrilgandan keyingi xato: toʻliq paket / paket 10 | 8.020 / 1.068 |
| 100 qadamdan keyin xato: to‘liq paket / paket 100 / paket 10 | 1.037 / 1.039 / 1.068 |
| Egar bellashuvida to‘xtagan joy xatosi: pashsha / AbaBot | 0.000 / 1.000 |
| Neyron tarmoq (4·64·64·1, 4416 ta vazn) 20 davrdan keyin tekshiruv xatosi: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Ortiqcha moslashish (mashq 40 ta): tekshiruv eng past davr · 1 500 davrdan keyin mashq / tekshiruv | 5 · 0.0002 / 0.243 |

## Muqova

Uchala sahifada ham muqova rasmi bor (`img/`, WebP 1600·960). Asl PNG fayllar `img/src/` da, ko‘rsatma `COVER_PROMPTS_optimization_3d_map.md` da.

## Tuzatishlar tarixi

- v2.8 (2026-11-22): 1–3 qismlarga "AI hukmi — bu javobga shunchaki ishonsa bo‘ladimi?" bo‘limi qo‘shildi (bellashuvdan keyin, xulosadan oldin, yuqori mundarijada "AI hukmi"). Tuzilgan AI javobida uchta noto‘g‘ri da’vo → avval o‘zingiz hukm qiling → yig‘iladigan qutida doktor hukmi va raqamli asos. 1-qism: o‘rganish tezligi 0.5 (chegara 2 ÷ 5.99 ≈ 0.334, koeffitsient taxminan −2.0), gradiyent 0 = tub?, manfiy xos qiymat. 2-qism: faqat mashq xatosiga qarab oxirgi modelni tanlash (erta to‘xtash), katta paket har doim yaxshimi?, "odatda 0.1". 3-qism: (y, x, 0) parrak, manba divergensiyasi 1? (aslida 3), silindrik burchak gradiyentni o‘zgartiradimi? (masofaga bo‘linadi).
- v2.7 (2026-11-22): 1–3 qismlarga laboratoriyaning ikkinchi kengaytirilishi qo‘llandi — formulalar ko‘p degan fikrga ko‘ra "avval so‘z, keyin bir marta raqam, formula yig‘iladigan bo‘limda". ① 1-qism ②–⑥ va 3-qism ①–⑥ dagi formula gaplari so‘z bilan qayta yozildi, asl formulalar «Formula bilan (bilmasangiz ham bo‘ladi)» yig‘iladigan qutida (1-qism ② urinma va tashqi ko‘paytma, ③ Gessian simmetriyasi va Nyuton, ④ giperbolik paraboloid, ⑤ Yakobian, ⑥ Lagranj sharti va soya narxi, bellashuv xaritasi; 3-qism ⑥ uch koordinata tizimidagi gradiyent va b.). ② Sariq "yordamchi formula so‘rasa, doktor javob beradi" qutilari 12 ta (1-qism ①–⑥, 3-qism ①, ③, ④, ⑤, ⑥) — yordamchi savoli → avval so‘z bilan → maktab matematikasi mavzusi → raqam bilan bir marta sinab ko‘rish (raqamlangan bosqichlar) → formula bo‘laklari jadvali (yig‘iladigan) → yordamchining xulosasi. Barcha raqamlar qayta hisoblab tekshirildi (masalan, qadam 0.25·0.75·1.1 koeffitsientlari 0.5·−0.5·−1.2, aylanadagi x + y maksimumi 1.414·λ 0.707, manba qutisi 0.024 ÷ 0.008 = 3). ③ 30 soniyalik takrorlash (1-qism gradiyent va qisman hosila, 3-qism ∇ va ∂), 2-qismning 3 qatorli qutisiga "formulani bilmasangiz ham bo‘ladi" qo‘shildi. ④ Tajriba belgilari o‘zbekchada ("∂f/∂u" → "u yo‘nalishidagi qiyalik", "λ₁" → "egrilik 1 (λ₁)", "6 × (o‘rta − markaz) ÷ h² ≈ ∇²f" → "qo‘shnilar o‘rtachasi bilan o‘lchangan qiymat"), ∇ jadvali va 3-qism teglari avval nom bilan. ⑤ Qator oralig‘i 1.8. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v2.6 (2026-11-22): shaxs tekshiruvi bo‘yicha 1–5 vazifalar kiritildi — ② jadvallar avval "so‘z bilan", formulalar keyin; mini o‘yin qoidasi, epilog Σ va Eyler–Lagranj oldiga bir qator so‘z; 5.4 qavariqlik; 4.2 tekislik/xarajat chizig‘i izohi; "Nega bu usul" qutisi telefonda (760px dan kichik) yig‘ilgan holda ochiladi; ikkita ish qutisi (① 3.3 past mavsumda liniyani ishga tushirish, ② 4.2 yetkazib berish hajmi belgilangan taklif). ⓪ piksel uslubidagi muqova fs_cover_00 qo‘llandi (nutq pufagi "har safar qaysi tomonga tuzatasiz?" HTML matni).
- v2.5 (2026-11-22): birinchi qadamlar ⓪(v1.2)·①(v1.6)·②(v1.4) ga laboratoriya kengaytmasi (ai-lab-extend) qoʻllandi — sarlavha ostidagi «Birinchi marta kelganlar uchun — bu sahifa 3 qatorda» (nima·nega·ish, qisqartma va belgilar izohi), formula bor 20 bosqichning har birida «Nega bu usul?» va «Matematikadan qiynalayotgan yordamchi oʻrniga soʻraydi» (maktab matematikasi boʻlimi, formula boʻlaklari jadvali, tekshirilgan raqamli misol), 20 ta bosqich muloqoti (AbaBot shoshqaloq xulosasini tekshiruvchi doktor savoli bilan). Matnlar `build/extend_data.py` → `build/extend.json` ga yigʻilib `build.js` tomonidan qoʻyiladi. Butun seriyada boʻlim birliklari va pogʻona iboralari bosqich, oʻrin, band bilan almashtirildi (bilimlar indeksi moduli kgx.js matnlari ham), "pastdan teshib chiqib" → "pastdan chiqib yuqoriga oʻtib". ② Quyidagi havola nomi «Balki… hosila yoqadimi?» deb oʻzgartirildi.
- v2.4 (2026-11-19): Birinchi qadam ⓪ (v1.1) · ① persona bahosi aks ettirildi — ⓪ parametrlar miqyosi «yuz milliardlab» deb toʻgʻrilandi, 0.2 hisob qatori soʻzga aylantirildi («w ni koʻtaramiz/tushiramiz»), ∂ formulasi «formula sifatida koʻrish» ga yigʻildi, oʻrganish tezligi, kross-entropiya, taqsimot siljishi va yolgʻon signal izohlari, 0.3 natijalar jadvaliga yolgʻon signal qatori va «tekshiruv bilan tanlangan ball optimistik» degan bir qator, qahramonlar belgisi, joylashuvga bogʻliq boʻlmagan rasm sarlavhasi. ① (v1.5) boshiga ⓪ ning bir qatorli xulosasi. LECTURE_GUIDE kirish 3 darsga (⓪ dars jadvali, test javoblari jadvali) aylantirildi, ⓪ muqova koʻrsatmasi fs_cover_00 qoʻshildi.
- v2.3 (2026-11-18): Birinchi qadam ① ning 0-bob kirishi (0.1–0.4) ajratilib, kirish qismi **⓪ Sun'iy intellekt modellarida optimallashtirish** (`first_step_0.html`, `build/p6.src.html`, bilimlar indeksi kg_6 · refs_6 · meta_6) sifatida yaratildi. ① (v1.4) sarlavhasi «Balki… hosilani yoqtirasizmi?» ga oʻzgartirildi va prologdan boshlanadi, ② sarlavhasi «Fabrikadan sun'iy intellektgacha» qilib tartiblandi. Seriya nomi «Optimallashtirish birinchi qadam». Mundarijaga ⓪ kartasi qoʻshildi (oʻquv xato xaritasi va oʻrganish yoʻlini oldindan koʻrish, sayohat).
- v2.1 (2026-11-18): Birinchi qadam ② 5.1 ga mini o'yin «Bitta qadam bilan to'pni idish tubiga tushiring» qo'shildi — θ ← θ − η∇L bir qatorda 4 bosqichli tuzilma: 1 Dumaloq idish (L = w₁² + w₂², 10 qadam, masofa (1 − 2η) marta — η = 0.5 bo'lsa bir zumda, η > 1 bo'lsa sakrab chiqadi), 2 Cho'zinchoq idish (0.5w₁² + 4w₂², 25 qadam, tik o'q η < 0.25 ni belgilaydi, yassi o'q qadam sonini belgilaydi, eng yaxshi 14 qadam), 3 Tuman (xuddi shu idish, idish va teshik yashirin, oyoq ostida −∇L o'qi va faqat yo'qotish, qadam davomida η ni o'zgartirish mumkin), 4 Momentum to'p (0.5w₁² + 12.5w₂², 20 qadam, β = 0 bo'lsa imkonsiz, η = 0.06·β = 0.7 bo'lsa 11 qadam). 3 bosqichli yulduz (12 tagacha, brauzerda saqlanadi), har bir hukmda Haru, Moa va doktor sharhi, har qadamda formula yozuvi. Test 1 savol (tik o'q qadam chegarasini belgilaydi), code/check_game51.js tekshiruvi, LECTURE_GUIDE javoblar jadvali yangilandi.
- v2.0 (2026-11-18): 3-qism (v1.2) ⑥ «O'z-o'zidan egiluvchi koordinatalar — silindr va sferada ∇» qo'shildi, seriyaning eng qiyin «Jahannam darvozasi» darajasi (Haru E21 sharshara ko'z yoshlari, img/diff_haru_5.webp). 3D tajriba — dekart, silindrik va sferik almashtirilganda ham ∇V o'qi o'zgarmaydi (farq 0°), faqat birlik vektorlar va komponentlar o'zgaradi, miqyosni unutgan o'q (sariq nuqtali chiziq) burchagi buziladi. Yoy uzunligi r·Δθ tajribasi, miqyos (1, r, 1)·(1, r, r sin θ), belgilar haqida ogohlantirish (θ: silindrda azimut, sferada qutb burchagi, kitoblarda θ·φ almashinadi), r = 0 · sin θ = 0 taxmini, xususiyat masshtablash va tabiiy gradiyent bilan bog'lanish, 2 savol test, manba [6] @matheorems (faqat tuzilishi, yangidan chizilgan). Mundarija: 3-qism kartasida «Jahannam darvozasi» nishoni, qiyinlik tavsifida bir qator. code/check_numbers3.js ga ⑥ tekshiruvi qo'shildi.
- v1.9 (2026-11-16): 1-qism (v1.5) ⑥ «Devor bo'ylab yurish — Lagranj ko'paytuvchisi» qo'shildi — 3D sirt ustida aylana shakldagi cheklov egri chizig'i (qizil) va optimal nuqta, tepadan ko'ringan sath chiziqlarida ∇f va ∇g orasidagi burchak tajribasi (egri yer / misol f = x + y), ikki nomzod (maksimum va minimum) va ∇g ≠ 0 taxmini, n + 1 tenglama, λ = soya narxi (devorni kengaytirsangiz df*/dc = λ) tajribasi, belgilar haqida ogohlantirish (③ dagi xos qiymat λ dan farqi), 2 savol test, manba [19] matharium «Lagrange Multipliers» (faqat tuzilishi, yangidan chizilgan). Birinchi qadam ② 4.2 va 5.4 dan 1-qism ⑥ ga ko'prik. code/check_numbers.js ga ⑥ tekshiruvi qo'shildi.
- v1.8.2 (2026-11-16): Birinchi qadam ①·② kartalaridagi oldindan ko'rish 1–3 qismlar bilan bir xil 3D xaritaga almashtirildi — ① tepalik sirtining urinmasi va nol qiyalikli cho'qqi, ② Q = 2√(LK) ishlab chiqarish sirti ustida 4 mashina kesimi va L = 16 kishi.
- v1.8.1 (2026-11-16): Qiyinlik nishonlari qayta taqsimlandi — idish 1-qism ko'tarilish, 2-qism tog' ko'tarilishi, 3-qism qoyaga chiqish (qism raqami katta bo'lsa qiyinroq). 3-qism kartasidagi «boshlang'ich» yozuvi olib tashlandi.
- v1.8 (2026-11-16): Birinchi qadam nomi «Optimallashtirish birinchi qadam — hosiladan boshlash» deb o'zgartirildi. Birinchi qadam ① v1.3 — 0-bob kirish qo'shildi: 0.1 neyron tarmoqning katta manzarasi va bitta neyron (0.2·0.5·0.43 → 0.608, infografikadan faqat ketma-ketlik olindi, yangidan chizilgan), 0.2 batareya xujayrasidagi nosoz neyronning takroriy o'rganish boshqaruv paneli (3D xato xaritasi ustidagi yo'l, o'quv va tekshiruv xatosi, har qadamda gradiyent va tuzatilgan miqdor), 0.3 ko'p tomonli natijalar jadvali (tekshiruv minimumi 16 qadam va 300 qadam — o'quv xatosi past, lekin 1 ta nosozni o'tkazib yuborgan), 0.4 Pivoting = orqaga qaytib qayta sozlash (3-fabrika: o'sha holda, boshidan, davom ettirib tuzatish), test 3 savol, manba [10]·[11]. Gradiyent takrori «isitish mashqi» deb nomlandi. Mundarija: birinchi qadam ikki kartasida oldindan ko'rish rasmi, besh kartaning hammasida Haru yuz ifodasi qiyinlik nishoni (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Gradiyent, Yakobian va Gessian aks ettirildi — 1-qism (v1.4) xulosasiga uchta taqqoslash jadvali va «uchalasini bog'lovchi chiziq» (transpozitsiya · Gessian = gradiyentning Yakobiani · musbat aniqlik aniqlash · belgilar), ③ Gessian simmetriyasi (Klero · Shvarts) · Gessian va Sylvester · Nyuton usuli «Nyuton qadami» tugmasi (egarda ham to'xtaydi) · 1 savol test, ⑤ JVP·VJP, ② ∇ qutisiga ∇² belgisi haqida ogohlantirish, manbalar [14]~[18]. 3-qism (v1.1) Laplasian joyi belgisi haqida ogohlantirish, birinchi qadam ② (v1.2) 5.3 → Gessian ko'prigi. Bilimlar indeksiga 6 ta da'vo qo'shildi, buzilgan manba muallifi (Wikipedia) tuzatildi.
- v1.6.3 (2026-11-16): ahnboat.xyz kartasi mundarija (index.html) sifatida ochiladigan qilindi. Birinchi qadam ① v1.2 — 3.1 dan keyin «Ko'p sotdik, lekin qo'lga tushgan pul nega kamaydi?» sahnasi (Siya · Moa · Haru → AbaBot «Eng ko'p foyda beradigan sonni tanlaymiz!»), 3.1 ga «Daromad xarajatdan tezroq o'ssa foyda kamayadi» tushuntirishi, bellashuv «Zarar ko'rgan kunlarda ham eshikni ochamizmi?» (ishlab chiqarishni to'xtatish nuqtasi) qilib o'zgartirildi, AbaBot ning anglashi bilan bog'landi.
- v1.6.2 (2026-11-16): Optimallashtirish birinchi qadam ①·② persona auditi aks ettirildi (ikki sahifa v1.1) — epilogdagi «Eyler tenglamasi» variatsion hisobning Eyler–Lagranj tenglamasi va optimal boshqaruvning maksimal printsipi deb tuzatildi, «Eyler uch marta» farqi izohlandi, 5.1 o'rganish tezligi 0.95 va 0.5 hukm matni tuzatildi, 5.4 λ va devor radiusi c juftligi aniq qilindi, 4.4 gradiyent tushishi = inertsiyasiz sirpanish, 5.1 «gradiyent nolini bir zumda topadigan formula yo'q» deb sabab tuzatildi, 5.3 chiziqsizlik jumlasi silliqlandi, ① 1684 «birinchi nashr» deb birxillashtirildi, 1.2 vatar oralig'i h = 1 aniqlandi, sürgichlar va bellashuv jadvali birliklari belgilandi (ming von · o'n ming von · von), non fabrikasi bellashuvidagi «ikkalasi ham zarar» hukmi sharhlandi.
- v1.3 (2026-11-14): Muqova uchta rasm aks ettirildi (mundarija, 1-qism va 2-qism).
- v1.2 (2026-11-14): Laboratoriya ko'nikmasi v1.14 qo'llandi — 8-2 rang tokenlari (oq fon · -soft to'ldirish · qahramon ranglari), tugma qoidalari, kanvas to'ri va muhr ranglari, bilimlar indeksi moduli v1.14 varianti, muqova ko'rsatmasi v1.14 mavsum iborasiga.
- v1.1 (2026-11-14): persona auditi aks ettirildi — oq fon, test javoblarini tarqatish, 3D ko'rinish tugmalari va o'q tugmalari, nuqta sürgichi yakobian, egar bellashuvining chetga chiqishi manfiy xos vektor yo'nalishiga umumlashtirildi, generativ AI qutisi manbalari kuchaytirildi, 2-qism raqamli xulosasiga qadamlar soni yozuvi, yangi boshlovchilar tartibi va bir qatorli intuitsiya, kesim o'lchami moslash usuli izohi, mobil karta to'ri, amaliy qutilar (momentum · Adam · o'rganish tezligi jadvali), o'qituvchi uchun qo'llanma, zaxira muqova nishoni yashirildi.

## 3-qism asosiy raqamlari (tushuntirish modeli)

| Tajriba | Qiymat |
|---|---|
| Manba (x, y, z): quti hisobi (chiqqan − kirgan) ÷ hajm · formula ∇·F | 3.00 · 3 |
| Tezlashuvchi oqim (x, 0, 0): o'qlar parallel bo'lsa ham tarqalish | 1.00 |
| Girdob (−y, x, 0): z o'qi shamol g'ildiragi tezligi · aylanish | 1.00 · (0, 0, 2) |
| Bo'yoq qutisi hajmi, manbadan 0.5 soniya keyin | 4.48 marta = e^(3 × 0.5) |
| Laplasian: idish · gumbaz · egar x² + y² − 2z² | 6 · −6 · 0 |
| Bellashuvda to'g'ri topilgan: drozofila (aylanish hisobi) · AbaBot (tashqi ko'rinish) | 4/4 · 2/4 |

## Birinchi qadam asosiy raqamlari (tushuntirish uchun misol qiymatlar)

| Tajriba | Qiymat |
|---|---|
| ① Non fabrikasi (narx 20 ming von): eng yaxshi ishlab chiqarish · foyda | 10 partiya · 40 ming von (15 partiya bo'lsa −60 ming von) |
| ① Ishlab chiqarishni to'xtatish nuqtasi (AVC minimum) · Zarar-foyda tenglik nuqtasi (ATC minimum) | 8.75 · 15.85 (ming von) |
| ① Uch kunlik bellashuv foydasi yig'indisi: drozofila (MR = MC + to'xtatish) · AbaBot (MR = MC, doim ochiq) | −36.8 · −49.3 (3-kuni −60.0 va −72.6) |
| ② Fabrika (4 mashina): odamlar soni · ishlab chiqarish · foyda | 16 kishi · 16 tonna · 400 ming von |
| ② 16 tonnaning eng kam xarajati · λ = chegaraviy xarajat | 113.14 · 7.07 (qo'shimcha 1 tonna xarajatiga mos) |
| ② Bellashuvda tekshiruv xatosi: birinchi tartib hadi · AbaBot (x₂²) · drozofila (x₁·x₂) | 2.228 · 1.209 · 0.094 |

계획 문서: `plan/최적화첫걸음_구성안_v3.md`, 표지 지시문: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="ru"></a>

# Чаша на осях координат — оптимизация модели на 3D-карте

Комментарии лаборатории: оптимизация модели на 3D-карте, где веса — оси, а ошибка — высота. Есть также вводная серия **«Первый шаг к оптимизации»** для тех, кто впервые видит производные: ⓪ Оптимизация в моделях ИИ → ① А вы любите производные? → ② От фабрики до ИИ. Следует стилю ai-lab-explainer v1.14 («дневная лаборатория», белый фон). Ведут доктор, помощник Хару, исследователь-дрозофила, АбаБот и стажёры Сия и Моа.

- Сайт: https://adminmrobo.github.io/optimization_3d_map/index.ru.html
- Автор: Ан Санъсун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| часть | Файлы | Содержание | Поединок |
|---|---|---|---|
| Содержание | `index.html` | Сверху полоса «Впервые с производными? → Первый шаг к оптимизации» и значки сложности (лица Хару в четырёх степенях: прогулка, подъём, восхождение, скалолазание), ниже части 1–3 с карточками. Все шесть карточек имеют превью и значок сложности. | — |
| Первый шаг ⓪ (введение) | `first_step_0.html` | Оптимизация в моделях ИИ — 0.1 расчёт одного нейрона, 0.2 панель повторного обучения, 0.3 табель обучения и проверки, 0.4 перенастройка на фабрике B → «Как понять, куда исправлять?» ведёт к ① | — |
| Первый шаг ① (введение) | `first_step_1.html` | А вы любите производные? — пролог → разминка (повторение наклона) → глава 1 зачем (мгновенное изменение, предел, нулевой наклон, частная/полная производная) → глава 2 история (хронология, предел, предельная революция) → глава 3 хлебная фабрика (выручка, издержки, прибыль, MR = MC, точка остановки) | Чем больше печь, тем выгоднее? → дрозофила выигрывает (F) |
| Первый шаг ② (введение) | `first_step_2.html` | Глава 4 фабрика (ещё один работник, лагранжиан и λ = предельные издержки, теорема Эйлера, дифференциальные уравнения) → глава 5 ИИ (градиентный спуск и мини-игра «шарик в чашу», цепное правило и обратное распространение, конструирование признаков, регуляризация) → эпилог (время и издержки — в серии о производстве) | Достаточно ли добавить квадраты? → дрозофила выигрывает (F) |
| Часть 1 · Математика | `1_math_map.html` | ① Сечение и один шаг ② Градиент и нормаль (флагшток и тень) ③ Гессиан, собственные значения и предел шага ④ Седловая точка (чипсы) ⑤ Якобиан и обратное распространение ⑥ Идти вдоль ограды (множители Лагранжа, теневая цена) | Нулевой наклон — это дно? → дрозофила выигрывает (F) |
| Часть 2 · Лаборатория | `2_experiment_lab.html` | ① Размер батча (гонка трёх шариков) ② Предел скорости обучения ③ Срез нейросети с 4416 весами ④ Эпохи и переобучение | Маленький батч или полный? → условно (C) |
| Часть 3 · Поле стрелок (введение) | `3_arrow_field.html` | Настоящее пространство x, y, z: ① частная производная (термометр) ② градиент (компас, поверхности уровня) ③ дивергенция (коробка-сетка, краска) ④ ротор (флюгер) ⑤ лапласиан (шесть соседей) | Можно ли по виду понять, крутится ли флюгер? → дрозофила выигрывает (F) |

Все семь страниц — один HTML-файл на белом фоне (внешний запрос — только шрифт). 3D нарисован на Canvas 2D; можно тянуть мышью или крутить кнопками вида и стрелками. Внизу страницы — указатель знаний (`#kg`) и пакет онтологии и библиографии (`#export`).

## Язык

Эта серия доступна в оригинале на корейском и в шести иностранных версиях.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется его версия. Если вы зашли по адресу перевода, страница откроется как есть.
- Можно добавить `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные материалы и авторские права

- Четыре инфографики matharium (геометрия поверхности «чипсы», векторные операторы дифференцирования, оператор набла — основа части 3, градиент·якобиан·гессиан), видео matheorems (якобиан и нормаль графа поверхности), Machine Learning from Scratch эпизоды 39 и 43 (Facebook Reels) — материалы, предоставленные пользователем. Исходные рисунки, видео и код в репозиторий не включены; все 3D-карты и графики нарисованы заново.
- Цифры из описаний эпизодов 39 и 43 проверены запуском кода из видео (сверка в блоке проверки части 2). Эксперименты на странице — новый код с теми же идеями, поэтому цифры немного отличаются.
- Статьи: Dauphin и др. (2014), Li и др. (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal и др. (2017), He и др. (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Вводная серия: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894), HET website, материалы по истории анализа (Il Giardino di Archimede, Wikipedia).
- Адреса и даты исходных публикаций инфографик и видео, предоставленных пользователем, пока не получены, поэтому указано «не подтверждено».
- Имена, сеттинг и иллюстрации персонажей не могут использоваться без разрешения правообладателя Ahn Sangsun.

## Папка

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Пересборка: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Основные числа (пояснительная модель, фиксированное зерно)

| Эксперимент | Значение |
|---|---|
| Дно чаши одного нейрона (w, b), ошибка | (2.00, 1.01), 1.037 |
| Собственные значения гессиана · предел скорости обучения 2/λmax | 1.99 · 5.99 · 0.334 |
| Ошибка после просмотра 1000 карточек: полный батч / батч 10 | 8.020 / 1.068 |
| Ошибка после 100 шагов: полный батч / батч 100 / батч 10 | 1.037 / 1.039 / 1.068 |
| Ошибка в точке остановки у седла: дрозофила / АбаБот | 0.000 / 1.000 |
| Ошибка на валидации нейросети (4·64·64·1, 4416 весов) за 20 эпох: η 0.00001 / 0.1 / 10 | 0.261 / 0.0083 / 0.393 |
| Переобучение (40 примеров для обучения): эпоха минимума проверки · после 1 500 эпох обучение / проверка | 5 · 0.0002 / 0.243 |

## Обложки

У всех трёх страниц есть обложки (`img/`, WebP 1600·960). Исходные PNG лежат в `img/src/`, описание промптов — в `COVER_PROMPTS_optimization_3d_map.md`.

## Изменения

- v2.8 (2026-11-22): в главах 1–3 добавлен «Угол ИИ — можно ли верить этому ответу?» (после поединка, перед итогами; в оглавлении вверху — «ИИ-суждение»). Один ответ ИИ, оформленный для объяснения, содержит три ложных утверждения → сначала свой вывод → в раскрывающемся блоке вердикт Доктора и числа-обоснования. Глава 1: шаг 0.5 (предел 2 ÷ 5.99 ≈ 0.334, множитель около −2.0), нулевой наклон = дно?, отрицательные собственные значения. Глава 2: выбор последней модели только по ошибке на обучении (ранняя остановка), «большой батч всегда лучше?», «обычно 0.1». Глава 3: спираль (y, x, 0), расходимость Сэма 1? (на самом деле 3), наклон цилиндра по углу без изменений? (делится на расстояние).
- v2.7 (2026-11-22): вторая волна расширения в главах 1–3 — по замечанию «формул много» принцип «сначала словами, потом числом, формулы в раскрывающемся блоке». ① Формулы в главах 1 и 3 (①–⑥) переписаны словами, исходные формулы убраны в «Если нужны формулы (можно пропустить)» (глава 1 ②: касательная и внешнее произведение, ③: симметрия гессиана и Ньютон, ④: гиперболический параболоид, ⑤: якобиан, ⑥: условие Лагранжа и теневая цена, поединок рельефа / глава 3 ⑥: три системы координат для градиента и т.д.). ② 12 оранжевых блоков «Ассистент спросит за тех, кто не любит формулы» (глава 1 ①–⑥, глава 3 ①, ③, ④, ⑤, ⑥): вопрос ассистента → сначала словами → раздел школьной математики → «Попробуем на числах» (нумерованные шаги) → таблица частей формулы (раскрывается) → итог ассистента. Все числа пересчитаны: шаги 0.25, 0.75, 1.1 с множителями 0.5, −0.5, −1.2; x + y на окружности максимум 1.414, λ 0.707; коробка Сэма 0.024 ÷ 0.008 = 3. ③ Повторение за 30 секунд (наклон и частные производные в главе 1, ∇ и ∂ в главе 3), в трёх строках главы 2 добавлено «формулы знать не обязательно». ④ Названия экспериментальных меток переведены на понятный язык («∂f/∂u» → «наклон по u», «λ₁» → «кривизна 1 (λ₁)», «6 × (среднее − центр) ÷ h² ≈ ∇²f» → «значение по среднему соседей»), в таблице ∇ и тегах главы 3 название идёт первым. ⑤ Межстрочный интервал 1.8. Число вопросов в викторине и узлов индекса знаний не изменилось.
- v2.6 (2026-11-22): учтены замечания персоны по 1–5 — ② в таблице итогов сначала «словами», формулы после; перед мини-игрой, Σ в эпилоге и уравнением Эйлера–Лагранжа добавлена фраза простыми словами; в 5.4 пояснение выпуклости, в 4.2 разбор линий равного объёма и равных издержек; блок «Почему выбираем этот метод» на телефоне (до 760px) свёрнут по умолчанию; два рабочих блока (① 3.3 работа в межсезонье, ② 4.2 смета с заданным объёмом поставки). ⓪ Добавлена обложка в стиле пиксель-арт fs_cover_00 (подпись в облачке «каждый раз в какую сторону поворачиваем?» — текст в HTML).
- v2.5 (2026-11-22): Первые шаги ⓪ (v1.2) · ① (v1.6) · ② (v1.4) получили расширение «Лаборатория» (ai-lab-extend): после заголовка добавлен блок «Для тех, кто здесь впервые — три строки об этой странице» (что это, зачем и для какой работы, плюс расшифровка сокращений и знаков), в 20 шагах с формулами добавлены «Зачем нужен этот метод» и «Ассистент, которому трудно даются формулы, спрашивает сам» (школьный раздел математики, таблица частей формулы, проверенные численные примеры), а также 20 диалогов по шагам (включая уточняющий вопрос Доктора, проверяющий поспешный вывод АбаБота). Тексты собраны в `build/extend_data.py` → `build/extend.json` и вставляются `build.js`. По всей серии слова для разделов заменены на «шаг», «место», «пункт» (включая текст модуля указателя знаний kgx.js), «пробиваясь снизу вверх» → «поднимаясь снизу и переваливая наверх». В ссылке внизу ② название изменено на «А вы любите производные?».
- v2.4 (2026-11-19): Первые шаги ⓪ (v1.1) и ① — учтены замечания персоны-оценщика: в ⓪ величина числа параметров исправлена на «сотни миллиардов и более», строка вычисления 0.2 переписана словами («увеличиваем w / уменьшаем w»), формула ∂ свёрнута в «Посмотреть формулу»; добавлены пояснения о скорости обучения, кросс-энтропии, сдвиге распределения и ложной тревоге; в табеле 0.3 — строка ложной тревоги и фраза «точность, выбранная по валидации, оптимистична»; добавлена полоска с персонажами; подпись к рисунку больше не зависит от раскладки. ① (v1.5) — в начале краткое резюме ⓪. LECTURE_GUIDE переписан как 3 занятия по вводному курсу (план занятий ⓪ и таблица ответов на викторину), добавлена инструкция к обложке fs_cover_00.
- v2.3 (2026-11-18): Вводную часть 0 (0.1–0.4) первого шага ① вынесли в новую вступительную часть **⓪ Оптимизация в моделях искусственного интеллекта** (`first_step_0.html`, `build/p6.src.html`, указатель знаний kg_6, refs_6, meta_6). ① (v1.4) переименован в «А вы любите производные?» и начинается с пролога; ② переименован в «От завода до искусственного интеллекта». Название серии: «Первые шаги оптимизации». В оглавление добавлена карточка ⓪ (предпросмотр карты ошибок обучения и траектории, прогулка).
- v2.1 (2026-11-18): В пункт 5.1 первого шага ② добавлена мини-игра «Одним шагом заведи мяч на дно чаши»: θ ← θ − η∇L в четырёх вариантах. 1 Круглая чаша (L = w₁² + w₂², 10 шагов, расстояние (1 − 2η) раз — при η = 0.5 сразу, при η > 1 выпрыгивает). 2 Вытянутая чаша (0.5w₁² + 4w₂², 25 шагов: крутая ось задаёт η < 0.25, пологая определяет число шагов, рекорд 14). 3 Туман (та же чаша, но скрыты контуры и дно, видны только стрелка −∇L под ногами и потеря, η можно менять на ходу). 4 Шар с инерцией (0.5w₁² + 12.5w₂², 20 шагов; при β = 0 невозможно, при η = 0.06, β = 0.7 — 11 шагов). Три звезды на уровень (до 12, сохраняются в браузере), после каждого результата — пояснения Рауля, Моа и Доктора, каждый шаг записывается формулой. Вопрос викторины (крутая ось задаёт предел шага), проверка code/check_game51.js, в LECTURE_GUIDE обновлена таблица ответов.
- v2.0 (2026-11-18): В части 3 (v1.2) добавлен пункт ⑥ «Криволинейные координаты сами меняются — ∇ на цилиндре и сфере». Это самый сложный уровень серии, «адский», Рауль на рисунке E21 с водопадом слёз (img/diff_haru_5.webp). 3D-эксперимент: при переключении декартовых, цилиндрических и сферических координат стрелка ∇V остаётся на месте (отклонение 0°), меняются только базисные векторы и компоненты; стрелка, в которой забыли масштабный множитель (оранжевый пунктир), отклоняется на угол. Эксперимент с длиной дуги r·Δθ, множители (1, r, 1) и (1, r, r sin θ), предупреждение о нотации (θ — азимут у цилиндра, полярный угол у сферы, в разных книгах θ и φ меняются местами), допущение r = 0, sin θ = 0, связь с масштабированием признаков и естественным градиентом, два вопроса викторины, источник [6] @matheorems (только композиция, рисунки новые). В оглавлении на карточке части 3 добавлен значок «адский», в описании сложности — строка про адский уровень. В code/check_numbers3.js добавлена проверка ⑥.
- v1.9 (2026-11-16): В части 1 (v1.5) добавлен пункт ⑥ «Идти вдоль ограды — множители Лагранжа». На 3D-поверхности показана кривая ограничения в форме окружности (красным) и оптимальная точка, на контурной карте сверху — эксперимент с углом между ∇f и ∇g (неровный участок / пример f = x + y), два кандидата (максимум и минимум) и допущение ∇g ≠ 0, система из n + 1 уравнения, λ = теневая цена (при расширении ограды df*/dc = λ), предупреждение о нотации (отличать от собственного значения λ в ③), два вопроса викторины, источник [19] matharium «Lagrange Multipliers» (только композиция, рисунки новые). В первых шагах ② в пп. 4.2 и 5.4 добавлен мост к ⑥ части 1. В code/check_numbers.js добавлена проверка ⑥.
- v1.8.2 (2026-11-16): Превью карточек ① и ② в первых шагах заменены на такие же 3D-карты, как в частях 1–3: ① — касательная к холму и вершина с нулевым наклоном; ② — сечения четырёх станков на поверхности выпуска Q = 2√(LK), при L = 16 рабочих.
- v1.8.1 (2026-11-16): Переназначены значки сложности — часть 1 «Спуск» (чаша), часть 2 «Восхождение», часть 3 «Скалолазание» (чем больше номер части, тем сложнее). Надпись «Вводный» на карточке части 3 удалена.
- v1.8 (2026-11-16): Название первых шагов изменено на «Первые шаги оптимизации — начиная с производных». Первые шаги ① v1.3 — добавлена вводная часть 0: 0.1 Общая картина нейросети и один нейрон (0.2 · 0.5 · 0.43 → 0.608; инфографика взята только как образец порядка, рисунок новый), 0.2 Динамическая панель обучения нейрона, отвечающего за бракованную ячейку батареи (траектория на 3D-карте ошибки, ошибка обучения и валидации, на каждом шаге — градиент и поправка), 0.3 Табель по нескольким показателям (минимум на валидации на 16-м шаге против 300-го — ошибка обучения низкая, но один брак пропущен), 0.4 «Пивотинг» = вернуться и перенастроиться заново (завод B: как есть, с нуля, продолжить с исправлением), три вопроса викторины, источники [10] и [11]. Повторение градиента переименовано в «разминку». В оглавлении на двух карточках первых шагов — превью-рисунки, на всех пяти карточках — значок сложности с мимикой Рауля (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Добавлены градиент, якобиан и гессиан — в части 1 (v1.4) в резюме добавлена таблица сравнения трёх объектов и «нить, связывающая их» (транспонирование и гессиан = якобиан градиента, определённость, обозначения), в ③ — симметрия гессиана (теоремы Клеро и Шварца), гессиан и метод Ньютона с кнопкой «шаг Ньютона» (останавливается и в седловой точке), один вопрос викторины; в ⑤ — JVP и VJP; в блоке ② — предупреждение о нотации ∇² для ∇, источники [14]–[18]. В части 3 (v1.1) — предупреждение о обозначении лапласиана, в первых шагах ② (v1.2) — мост от 5.3 к гессиану. В указатель знаний добавлено 6 утверждений, исправлено неверное имя автора в источнике (Wikipedia).
- v1.6.3 (2026-11-16): Карточка ahnboat.xyz теперь открывает оглавление (index.html). Первые шаги ① v1.2 — после пункта 3.1 добавлена сцена «Продали много, почему прибыль упала?» (Сия, Моа, Рауль → АбаБот: «Надо выбрать, какой выпуск даёт самую большую прибыль!»), в 3.1 добавлено объяснение «если затраты растут быстрее выручки, прибыль падает», а сражение переформулировано как «откроем ли завод в день, когда он работает в убыток?» (точка остановки производства), чтобы оно связывалось с открытием АбаБота.
- v1.6.2 (2026-11-16): Учтены замечания персоны-оценщика для первых шагов ① и ② (обе страницы v1.1): в эпилоге «уравнение Эйлера» исправлено на уравнение Эйлера–Лагранжа вариационного исчисления и принцип максимума для оптимального управления, добавлено пояснение о трёх разных «Эйлерах»; в 5.1 исправлены формулировки для скорости обучения 0.95 и 0.5; в 5.4 явно указана пара λ и радиус ограды c; в 4.4 градиентный спуск = скольжение без инерции; в 5.1 причина изменена на «нет формулы, которая сразу даёт решение для нулевого градиента»; в 5.3 доработано предложение о нелинейности; в ① 1684 год везде заменён на «первое издание»; в 1.2 явно указано h = 1 для секущей; в ползунках и таблицах сражений добавлены единицы (тыс. won, млн won, won); в сражении хлебного завода добавлено объяснение вердикта «оба в убытке».
- v1.3 (2026-11-14): Учтены три обложки (оглавление, часть 1 и часть 2).
- v1.2 (2026-11-14): Применён навык лаборатории v1.14 — цветовые токены раздела 8-2 (белый фон, заливка -soft, цвета персонажей), правила кнопок, сетка канваса и цвета отметок, модуль указателя знаний v1.14, инструкция к обложке в сезонной формулировке v1.14.
- v1.1 (2026-11-14): Учтены замечания персоны-оценщика — белый фон, распределение правильных ответов викторины по позициям, кнопки ракурса 3D и управление стрелками, ползунок точки для якобиана, обобщение «отхода» в седловом сражении на направление собственного вектора с отрицательным собственным значением, усиление источников в блоке генеративного ИИ, пояснение о количестве шагов в числовом резюме части 2, рекомендация порядка чтения для новичков и однострочная интуиция, комментарий о способе подгонки масштаба сечения, сетка карточек на мобильных, блоки практики (момент, Adam, расписания скорости обучения), методичка для преподавателя, скрытие значка на запасной обложке.

## Основные числа части 3 (поясняющая модель)

| Эксперимент | Значение |
|---|---|
| Источник (x, y, z): (вытекает − втекает) ÷ объём в ячейке · формула ∇·F | 3.00 · 3 |
| Ускоряющийся поток (x, 0, 0): стрелки параллельны, но дивергенция ненулевая | 1.00 |
| Вихрь (−y, x, 0): скорость вращения вокруг оси z · ротор | 1.00 · (0, 0, 2) |
| Объём капли краски, через 0.5 с от источника | в 4.48 раза = e^(3 × 0.5) |
| Лапласиан: чаша · купол · седло x² + y² − 2z² | 6 · −6 · 0 |
| Угаданных сражений: Моа (вычисление ротора) · АбаБот (по внешнему виду) | 4/4 · 2/4 |

## Основные числа первых шагов оптимизации (поясняющие примерные значения)

| Эксперимент | Значение |
|---|---|
| ① Хлебный завод (цена 20 тыс. won): оптимальный выпуск · прибыль | 10 штук · 40 тыс. won (при 15 штуках −60 тыс. won) |
| ① Точка остановки производства (минимум AVC) · точка безубыточности (минимум ATC) | 8.75 · 15.85 (тыс. won) |
| ① Сумма прибыли за три дня сражения: Моа (MR = MC + остановка) · АбаБот (MR = MC, всегда открыт) | −36.8 · −49.3 (на 3-й день −60.0 против −72.6) |
| ② Завод (4 станка): число рабочих · выпуск · прибыль | 16 рабочих · 16 т · 400 тыс. won |
| ② Минимальные издержки при 16 т · λ = предельные издержки | 113.14 · 7.07 (совпадает с добавочными издержками на 1 т) |
| ② Ошибка валидации в сражении: линейный член · АбаБот (x₂²) · Моа (x₁·x₂) | 2.228 · 1.209 · 0.094 |

계획 문서: `plan/최적화첫걸음_구성안_v3.md`, 표지 지시문: `plan/COVER_PROMPTS_optimization_first_step.md`

---

<a id="vi"></a>

# Cái bát trên hệ trục — tối ưu mô hình qua bản đồ 3D

Đây là bài giải thích của phòng thí nghiệm nhìn tối ưu mô hình trên bản đồ 3D với trọng số là trục tọa độ và sai số là độ cao. Cũng có **“Bước đầu tối ưu”** — ba phần nhập môn cho người mới về đạo hàm (⓪ Tối ưu trong mô hình AI → ① Bạn có thích đạo hàm không? → ② Từ xưởng đến AI). Theo kỹ năng ai-lab-explainer v1.14 (“Phòng thí nghiệm ban ngày”, nền trắng). Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot cùng thực tập sinh Sia và Moa dẫn dắt.

- Trang: https://adminmrobo.github.io/optimization_3d_map/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| phần | Tệp | Nội dung | Đối đầu |
|---|---|---|---|
| Mục lục | `index.html` | Băng “Nếu đạo hàm còn mới với bạn → Bước đầu tối ưu” ở đầu trang và bảng khuôn mặt độ khó (bốn cấp biểu cảm của Haru: đi dạo, dốc lên, leo núi, vách đá), bên dưới là phần 1–3 bát. Sáu thẻ đều có ảnh xem trước và huy hiệu độ khó | — |
| Bước đầu tối ưu ⓪ (mở đầu) | `first_step_0.html` | Tối ưu trong mô hình AI — 0.1 tính một nơ-ron, 0.2 bảng điều khiển học lặp, 0.3 bảng điểm huấn luyện/kiểm định, 0.4 chỉnh lại hướng ở xưởng B (pivot) → nối sang ① bằng “Sửa theo hướng nào thì ai chỉ?” | — |
| Bước đầu tối ưu ① (nhập môn) | `first_step_1.html` | Bạn có thích đạo hàm không? — Lời mở đầu → khởi động (ôn độ dốc) → chương 1 vì sao dùng (biến thiên tức thời, cận biên, độ dốc 0, đạo hàm riêng/toàn phần) → chương 2 lịch sử (dòng thời gian, giới hạn, cách mạng cận biên) → chương 3 xưởng bánh (doanh thu, chi phí, lợi nhuận, MR = MC, điểm ngừng sản xuất) | Nướng càng nhiều thì lãi càng cao? → Ruồi giấm thắng (F) |
| Bước đầu tối ưu ② (nhập môn) | `first_step_2.html` | Chương 4 xưởng (thêm một người, Lagrangian và λ = chi phí cận biên, định lý Euler, phương trình vi phân) → chương 5 AI (hạ gradient và trò chơi nhỏ “thả bóng vào bát”, quy tắc dây chuyền và lan truyền ngược, kỹ thuật đặc trưng phi tuyến vs tương tác, số hạng điều chuẩn) → hậu ký (thời gian và chi phí thuộc phần sản xuất) | Chỉ thêm số hạng bình phương là đủ? → Ruồi giấm thắng (F) |
| Phần 1 Toán | `1_math_map.html` | ① Mặt cắt và một bước ② Gradient và pháp tuyến (cờ và bóng) ③ Hessian, trị riêng và giới hạn bước ④ Điểm yên ngựa (khoai tây chiên) ⑤ Jacobian và lan truyền ngược ⑥ Đi dọc hàng rào (nhân tử Lagrange, giá bóng) | Độ dốc 0 có phải đáy không? → Ruồi giấm thắng (F) |
| Phần 2 Phòng thí nghiệm | `2_experiment_lab.html` | ① Kích thước batch (đua ba quả bóng) ② Giới hạn tốc độ học ③ Mặt cắt mạng nơ-ron 4.416 trọng số ④ Epoch và quá khớp | Batch nhỏ hay batch đầy? → Có điều kiện (C) |
| Phần 3 Cánh đồng mũi tên (nhập môn) | `3_arrow_field.html` | Trong không gian ba trục x·y·z thật: ① đạo hàm riêng (nhiệt kế) ② gradient (la bàn và mặt đẳng trị) ③ phân kỳ (hộp lưới và mực) ④ xoáy (chong chóng) ⑤ Laplacian (sáu nhà hàng xóm) | Nhìn hình dạng có biết chong chóng có quay không? → Ruồi giấm thắng (F) |

Cả bảy trang đều là một file HTML nền trắng (ngoài một phông chữ). 3D vẽ trực tiếp bằng Canvas 2D; kéo hoặc dùng nút góc nhìn và phím mũi tên để xoay. Cuối trang có chỉ mục tri thức (`#kg`) và gói xuất ontology/thư mục (`#export`).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/optimization_3d_map/index.vi.html) |
<!-- /i18n:langtable -->

## Tài liệu nền và bản quyền

- Bốn infographic matharium (hình học yên khoai tây chiên bề mặt cong, toán tử đạo hàm vector, toán tử nabla (Del) — nền của phần 3, gradient–Jacobian–Hessian), video matheorems (Jacobian và pháp tuyến của mặt đồ thị), Machine Learning from Scratch tập 39 và 43 (Facebook Reels) — là tài liệu do người dùng cung cấp. Không đưa hình, video hay mã gốc vào kho này; 3D và đồ thị đều vẽ lại mới.
- Các con số trong phần mô tả tập 39 và 43 được xác nhận bằng cách chạy lại đúng mã trong video (hộp kiểm chứng phần 2). Thí nghiệm trên trang là mã viết lại theo cùng ý tưởng nên số hơi khác.
- Bài báo: Dauphin và cộng sự (2014), Li và cộng sự (2018), Rumelhart·Hinton·Williams (1986), Goodfellow·Bengio·Courville (2016), Goyal và cộng sự (2017), He và cộng sự (2016), Ioffe·Szegedy (2015), Polyak (1964), Kingma·Ba (2015), Song·Ermon (2019), Gonzalez·Woods (2018), Knott (1911). Bước đầu: Leibniz (1684), Bussotti (2003), Lemaréchal (2012), Hoerl·Kennard (1970), Flux (1894) và trang HET, tài liệu lịch sử giải tích (Il Giardino di Archimede, Wikipedia).
- Địa chỉ và ngày đăng gốc của các tài liệu do người dùng cung cấp (infographic, video) chưa nhận được nên ghi là “chưa xác minh”.
- Tên nhân vật, thiết lập và hình ảnh thuộc về tác giả Ahn Sangsun, không được dùng nếu không có sự cho phép.

## Thư mục

```
.
├─ index.html · 1_math_map.html · 2_experiment_lab.html · 3_arrow_field.html · first_step_0.html · first_step_1.html · first_step_2.html   완성 페이지 (build/에서 만듦)
├─ build/
│  ├─ p0~p6.src.html   페이지 원본 (p6·p4·p5 = 최적화 첫걸음 ⓪·①·②)
│  ├─ common.css · common.js   공용 디자인·모듈 (3D 지형 Surf3D, 3편의 x·y·z 공간 Space3D, 그래프, 용어 말풍선, 퀴즈, 대결)
│  ├─ labmath.js           계산 모듈 (시드 고정 데이터, 미니배치 경사하강, 헤시안, 안장 대결)
│  ├─ diffmath.js          첫걸음 계산 모듈 (빵 공장 비용, 공장 생산함수·라그랑지안, 커피 식기, 경사하강, 연쇄, 특성공학 데이터·적합, 규제항)
│  ├─ vecmath.js           3편 계산 모듈 (숫자 밭·화살표 밭, 편미분·그래디언트·발산·회전·라플라시안, 상자 출입·바람개비 고리 셈, 대결)
│  ├─ deep.json            2편 ③·④ 신경망 실험 결과 (code/deep_slices.py가 만듦)
│  ├─ kg_defs.py           지식 그래프·참고문헌·페이지 서지 정의 → kg_N / refs_N / meta_N.json
│  ├─ kgx.js · backbone.json   지식 색인·꾸러미 모듈과 AI 영역 뼈대 (ahnboat_lab_explainer onto-retrofit에서 가져옴)
│  ├─ sprites96.js · sprites_index.js   캐릭터 팩에서 고른 표정 그림
│  ├─ make_guide.js        퀴즈 정답표 다시 뽑기 (node build/make_guide.js)
│  └─ build.js             조립: node build/build.js
├─ code/
│  ├─ check_numbers.js     페이지 기대 수치 다시 계산 (node code/check_numbers.js)
│  ├─ check_first_step.js  첫걸음 수치 검증 (node code/check_first_step.js)
│  ├─ check_game51.js      첫걸음 ② 5.1 미니 게임 검산 (node code/check_game51.js)
│  ├─ check_numbers3.js    3편 수치 검증 — 상자·고리·이웃 셈이 식과 맞는지 (node code/check_numbers3.js)
│  └─ deep_slices.py       신경망 단면·학습률·과적합 실험 (python3 code/deep_slices.py, numpy)
├─ COVER_PROMPTS_optimization_3d_map.md   표지 네 장의 Genspark 지시문 (밝은 낮 연구실, 3편은 아직 그림판 표지)
├─ LECTURE_GUIDE.md                       강의자용 가이드 (3차시 흐름·발문·퀴즈 정답표)
├─ IMG_spec_optimization_3d_map.md        이미지 제작 명세서
├─ cover_manifest.json                    표지 현황판 연결
└─ KG_registry_additions.json             시리즈 등록부에 새로 더할 ID
```

Tạo lại: `python3 code/deep_slices.py && python3 build/kg_defs.py && node build/build.js`

## Các số liệu chính (mô hình minh họa, hạt giống cố định)

| Thí nghiệm | Giá trị |
|---|---|
| Đáy bát của một nơ-ron (w, b), sai số | (2.00, 1.01), 1.037 |
| Trị riêng Hessian · giới hạn tốc độ học 2/λmax | 1.99 · 5.99 · 0.334 |
| Sai số sau 1.000 thẻ: batch đầy / batch 10 | 8.020 / 1.068 |
| Sai số sau 100 bước: batch đầy / batch 100 / batch 10 | 1.037 / 1.039 / 1.068 |
| Sai số nơi dừng ở điểm yên ngựa: Ruồi giấm / AbaBot | 0.000 / 1.000 |
| Sai số kiểm định mạng nơ-ron (4·64·64·1, 4.416 trọng số) sau 20 epoch: η 0,00001 / 0,1 / 10 | 0.261 / 0.0083 / 0.393 |
| Quá khớp (40 dữ liệu huấn luyện): epoch có sai số kiểm định thấp nhất · huấn luyện / kiểm định sau 1,500 epoch | 5 · 0.0002 / 0.243 |

## Ảnh bìa

Cả ba trang đều có ảnh bìa (`img/`, WebP 1600·960). Ảnh PNG gốc nằm trong `img/src/`, và chỉ dẫn là `COVER_PROMPTS_optimization_3d_map.md`.

## Nội dung đã sửa

- v2.8 (2026-11-22): Thêm "Góc phán đoán AI — có thể tin nguyên câu trả lời này không?" vào bát 1~3 (sau phần đối đầu, trước phần tóm tắt, mục "Phán đoán AI" trong mục lục đầu trang). Một câu trả lời AI mô phỏng chứa ba khẳng định sai → tự phán đoán trước → phán quyết của tiến sĩ và số liệu trong hộp gập. Phần 1: tốc độ học 0.5 (giới hạn 2 ÷ 5.99 ≈ 0.334, hệ số khoảng −2.0)·gradient 0 = đáy?·trị riêng âm. Phần 2: chọn mô hình chỉ bằng sai số huấn luyện (dừng sớm)·batch lớn luôn tốt?·"thường là 0.1". Phần 3: trường (y, x, 0) hình chong chóng·phân kỳ của nguồn là 1? (thực tế 3)·độ dốc theo góc trụ giữ nguyên? (chia cho quãng đường).
- v2.7 (2026-11-22): Áp dụng đợt mở rộng lab thứ 2 cho Bát 1~3 — theo ý kiến rằng có quá nhiều công thức, nên làm theo nguyên tắc "nói bằng lời trước, cho một lần bằng số, phần công thức thì gấp lại". ① Đã viết lại câu chứa công thức trong Bát 1 ②~⑥ và Bát 3 ①~⑥ thành lời; công thức gốc đưa vào hộp gấp có nhãn 「Nếu xem bằng công thức (không biết cũng được)」 (Bát 1 ②: giải thích tiếp tuyến và tích ngoài; ③: đối xứng Hessian và Newton; ④: mặt parabol hypebol; ⑤: Jacobian; ⑥: điều kiện Lagrange và giá bóng; Địa hình đối đầu / Bát 3 ⑥: gradient trong ba hệ tọa độ, v.v.). ② Đã thêm 12 hộp màu cam 「Trợ lý không giỏi toán công thức sẽ hỏi thay bạn」 (Bát 1 ①~⑥, Bát 3 ①·③·④·⑤·⑥) — câu hỏi của trợ lý → nói bằng lời trước → đơn vị toán ở trường → thử làm một lần bằng số (các bước đánh số) → bảng mảnh công thức (gấp) → trợ lý tóm tắt. Mọi con số đã được tính lại để kiểm tra (ví dụ: bước 0.25·0.75·1.1 có hệ số 0.5·−0.5·−1.2; giá trị x + y lớn nhất trên đường tròn 1.414, λ 0.707; hộp mẫu 0.024 ÷ 0.008 = 3). ③ Thêm 「Ôn tập 30 giây」 (Bát 1 về độ dốc và đạo hàm riêng, Bát 3 về ∇ và ∂); hộp 3 dòng của Bát 2 ghi thêm 「không cần biết công thức cũng được」. ④ Đổi tên ký hiệu thí nghiệm sang tiếng Việt: "∂f/∂u" → "độ dốc theo u", "λ₁" → "độ cong 1 (λ₁)", "6 × (trung bình − giữa) ÷ h² ≈ ∇²f" → "giá trị tính từ trung bình các điểm lân cận"; bảng ∇ và nhãn Bát 3 đưa tên lên trước. ⑤ Giãn dòng 1.8. Số câu đố và số nút trong chỉ mục tri thức giữ nguyên.
- v2.6 (2026-11-22): Phản hồi kiểm tra persona bổ sung nhiệm vụ 1–5 — ② đưa bảng tóm tắt “nói bằng lời” lên trước, công thức xuống sau; thêm một dòng lời trước luật trò chơi nhỏ, Σ hậu ký và Euler–Lagrange; giải thích 5.4 lồi, 4.2 đường đẳng lượng/đẳng phí; hộp “Vì sao dùng phương pháp này” mở ở trạng thái thu gọn trên điện thoại (≤760px); 2 hộp nghiệp vụ (① 3.3 vận hành dây chuyền mùa thấp điểm, ② 4.2 báo giá có sản lượng giao cố định). ⓪ Áp dụng bìa pixel fs_cover_00 (bong bóng “Mỗi lần sửa theo hướng nào?” là chữ HTML).
- v2.5 (2026-11-22): Mở rộng Bước đầu tiên ⓪(v1.2)·①(v1.6)·②(v1.4) bằng phần mở rộng phòng thí nghiệm (ai-lab-extend) — sau phần đầu có "Dành cho người mới — 3 dòng cho trang này" (nội dung·lý do·ứng dụng + giải thích viết tắt và ký hiệu), 20 bước có công thức có "Vì sao dùng phương pháp này" và "Trợ lý ngại toán sẽ hỏi thay bạn" (đơn vị toán phổ thông, bảng mảnh công thức, ví dụ số đã kiểm tra lại), và 20 đoạn hội thoại theo bước (có câu hỏi của Tiến sĩ kiểm tra kết luận vội vàng của AbaBot). Đưa lời thoại vào `build/extend_data.py` → `build/extend.json` và `build.js` chèn vào. Trong toàn bộ loạt, thay từ chỉ đơn vị phân mục và cách nói thang bậc bằng bước·vị trí·mục (kể cả văn bản mô-đun chỉ mục tri thức kgx.js), "đâm xuyên từ dưới lên" → "đi lên từ dưới và vượt qua". Đổi tên liên kết dưới ② thành "Hả… bạn có thích đạo hàm không?".
- v2.4 (2026-11-19): Bước đầu tiên ⓪(v1.1)·①(v1.5) phản ánh đánh giá persona — ⓪ sửa quy mô tham số thành "hàng trăm tỷ trở lên", đổi dòng tính 0.2 thành lời ("tăng/giảm w") và gập công thức ∂ vào "xem công thức", giải thích tốc độ học, cross-entropy, dịch chuyển phân phối và báo động giả, thêm dòng báo động giả vào bảng điểm 0.3 cùng một dòng "điểm chọn theo xác thực thường lạc quan", dải nhân vật, tiêu đề hình không phụ thuộc bố cục. ①(v1.5) thêm một dòng tóm tắt ⓪ ở đầu. Đưa LECTURE_GUIDE thành 3 tiết nhập môn (bảng tiết ⓪·bảng đáp án quiz), thêm chỉ dẫn bìa fs_cover_00 cho ⓪.
- v2.3 (2026-11-18): Tách 0 chương mở đầu (0.1~0.4) của ① Bước đầu tiên khỏi bài và lập **⓪ Tối ưu hóa trong mô hình trí tuệ nhân tạo** (`first_step_0.html`, `build/p6.src.html`, chỉ mục tri thức kg_6·refs_6·meta_6). ①(v1.4) đổi tiêu đề thành "Hả… bạn có thích đạo hàm không?" và bắt đầu từ phần mở đầu, ② đổi tiêu đề thành "Từ nhà máy đến trí tuệ nhân tạo". Tên loạt là "Bước đầu tiên tối ưu hóa". Thêm thẻ ⓪ vào mục lục (xem trước bản đồ sai số huấn luyện và đường học, dạo chơi).
- v2.1 (2026-11-18): Thêm trò chơi nhỏ "Đưa quả bóng vào đáy bát bằng một bước" vào mục 5.1 của ② — cấu trúc 4 phần với θ ← θ − η∇L: 1 Bát tròn (L = w₁² + w₂², 10 bước, khoảng cách (1 − 2η) lần — η = 0.5 thì một bước, η > 1 thì bật ra ngoài), 2 Bát dài (0.5w₁² + 4w₂², 25 bước, trục dốc quyết định η < 0.25 và trục thoải quyết định số bước, tối đa 14 bước), 3 Sương mù (cùng bát nhưng ẩn bát và lỗ, chỉ hiện mũi tên −∇L dưới chân và mất mát, có thể đổi η giữa chừng), 4 Quả bóng có đà (0.5w₁² + 12.5w₂², 20 bước, β = 0 thì không thể, η = 0.06·β = 0.7 thì 11 bước). Ba cấp sao (tối đa 12 sao, lưu trong trình duyệt), mỗi lần phán đoán có giải thích của Haru·Moa·Tiến sĩ, mỗi bước ghi lại công thức. Thêm 1 câu quiz (trục dốc quyết định giới hạn bước), kiểm tra bằng code/check_game51.js, cập nhật bảng đáp án LECTURE_GUIDE.
- v2.0 (2026-11-18): Thêm ⑥ "Tọa độ tự uốn — ∇ trên hình trụ·mặt cầu" vào Tập 3(v1.2), bài khó nhất loạt "Hell Gate" với E21 Haru thác nước đẫm nước mắt (img/diff_haru_5.webp). Thí nghiệm 3D — đổi giữa Descartes·trụ·cầu mà mũi tên ∇V vẫn y nguyên (chênh 0°), chỉ có vectơ đơn vị và thành phần thay đổi, mũi tên bỏ quên hệ số (nét đứt cam) lệch góc. Thí nghiệm độ dài cung r·Δθ, hệ số (1, r, 1)·(1, r, r sin θ), lưu ý ký hiệu (θ: hình trụ là góc phương vị, hình cầu là góc cực, mỗi sách đổi θ·φ), giả định r = 0·sin θ = 0, liên hệ với chuẩn hóa đặc trưng·gradient tự nhiên, 2 câu quiz, nguồn [6] @matheorems (chỉ tham khảo cấu trúc, vẽ mới). Mục lục: thẻ Tập 3 có huy hiệu Hell Gate, mô tả độ khó có một dòng Hell Gate. Thêm kiểm tra ⑥ vào code/check_numbers3.js.
- v1.9 (2026-11-16): Thêm ⑥ "Đi dọc hàng rào — nhân tử Lagrange" vào Tập 1(v1.5) — đường cong ràng buộc hình tròn (đỏ) và điểm tối ưu trên mặt cong 3D, thí nghiệm góc giữa ∇f·∇g trên đường đồng mức nhìn từ trên (đất cong / ví dụ f = x + y), hai ứng viên (cực đại·cực tiểu) và giả định ∇g ≠ 0, hệ n + 1 phương trình, thí nghiệm λ = giá bóng (nới hàng rào thì df*/dc = λ), lưu ý ký hiệu (phân biệt với trị riêng λ ở ③), 2 câu quiz, nguồn [19] matharium "Lagrange Multipliers" (chỉ tham khảo cấu trúc, vẽ mới). Bắc cầu từ ② 4.2·5.4 đến ⑥ Tập 1. Thêm kiểm tra ⑥ vào code/check_numbers.js.
- v1.8.2 (2026-11-16): Thay ảnh xem trước thẻ ①·② Bước đầu tiên bằng bản đồ 3D giống Tập 1~3 — ① tiếp tuyến trên mặt đồi và đỉnh có độ dốc 0, ② bốn máy cắt ngang mặt sản lượng Q = 2√(LK) với L = 16 người.
- v1.8.1 (2026-11-16): Gán lại huy hiệu độ khó — Tập 1 bát là Dốc xuống, Tập 2 là Leo núi, Tập 3 là Vách đá (số tập càng lớn càng khó). Xóa chữ "Nhập môn" trên thẻ Tập 3.
- v1.8 (2026-11-16): Đổi tên Bước đầu tiên thành "Tối ưu hóa — Bắt đầu từ đạo hàm". Bước đầu tiên ① v1.3 — thêm chương mở đầu 0: 0.1 bức tranh lớn về mạng nơ-ron và một nơ-ron (0.2·0.5·0.43 → 0.608, lấy thứ tự từ infographic nhưng vẽ mới), 0.2 bảng điều khiển học lặp của nơ-ron pin lỗi (đường đi trên bản đồ sai số 3D, sai số huấn luyện·xác thực, độ dốc và lượng sửa mỗi bước), 0.3 bảng điểm nhiều mặt (điểm xác thực thấp nhất ở 16 bước vs 300 bước — sai số huấn luyện thấp nhưng bỏ sót 1 pin lỗi), 0.4 Pivoting = quay lại chỉnh đốn (nhà máy B: giữ nguyên·làm lại từ đầu·sửa tiếp), 3 câu quiz, nguồn [10]·[11]. Ôn tập độ dốc thành "khởi động". Mục lục: hai thẻ Bước đầu tiên có ảnh xem trước, cả năm thẻ có huy hiệu độ khó với biểu cảm Haru (img/diff_haru_1~4.webp, fruitfly-lab-expressions E01·E09·E20·E24).
- v1.7 (2026-11-16): Phản ánh gradient·Jacobian·Hessian — tổng kết Tập 1(v1.4) có bảng so sánh ba khái niệm và "dòng nối ba khái niệm" (chuyển vị·Hessian = Jacobian của gradient·phân loại xác định dấu·ký hiệu), ③ đối xứng Hessian (Clairaut·Schwarz) và Hesse với tiêu chuẩn Sylvester·phương pháp Newton và nút "Một bước Newton" (dừng cả trên yên ngựa)·1 câu quiz, ⑤ JVP·VJP, lưu ý ký hiệu ∇² trong hộp ∇ ở ②, nguồn [14]~[18]. Lưu ý ký hiệu cho chỗ Laplacian ở Tập 3(v1.1), Bước đầu tiên ②(v1.2) 5.3 làm cầu nối đến Hessian. Thêm 6 chủ đề vào chỉ mục tri thức, sửa tên tác giả nguồn bị lỗi (Wikipedia).
- v1.6.3 (2026-11-16): Thẻ ahnboat.xyz mở ra mục lục (index.html). Bước đầu tiên ① v1.2 — sau 3.1 thêm cảnh "Bán nhiều mà sao tiền lãi lại giảm?" (Sia·Moa·Haru → AbaBot "Phải chọn số lượng nào lãi nhiều nhất đây!"), 3.1 thêm giải thích "nếu chi phí tăng nhanh hơn doanh thu thì lợi nhuận giảm", đổi phần đối đầu thành "Ngày lỗ có nên vẫn mở cửa không?" (điểm ngừng sản xuất) để nối với nhận thức của AbaBot.
- v1.6.2 (2026-11-16): Phản ánh đánh giá persona cho Bước đầu tiên ①·② (v1.1 mỗi trang) — sửa "phương trình Euler" trong phần kết thành phương trình Euler–Lagrange của phép biến phân·nguyên lý cực đại của điều khiển tối ưu, thêm chú thích phân biệt "ba lần Euler", sửa lời phán đoán tốc độ học 0.95·0.5 ở 5.1, ghi rõ cặp λ và bán kính hàng rào c ở 5.4, 4.4 làm rõ gradient descent = trượt không quán tính, 5.1 sửa lý do thành "không có công thức giải đạo hàm bằng 0 một lần", làm rõ câu phi tuyến ở 5.3, ① thống nhất 1684 là "lần xuất bản đầu", ghi h = 1 cho cát tuyến ở 1.2, ghi đơn vị cho thanh trượt và bảng đối đầu (nghìn won·vạn won·won), giải thích phán đoán "cả hai đều lỗ" của đối đầu nhà máy bánh.
- v1.3 (2026-11-14): Phản ánh ba hình bìa (mục lục·Tập 1·Tập 2).
- v1.2 (2026-11-14): Áp dụng kỹ năng phòng thí nghiệm v1.14 — mã màu 8-2 (nền trắng·nền -soft·màu nhân vật), quy tắc nút, lưới canvas và màu con dấu, bản mô-đun chỉ mục tri thức v1.14, chỉ dẫn bìa đổi thành câu mùa v1.14.
- v1.1 (2026-11-14): Phản ánh đánh giá persona — nền trắng, phân tán vị trí đáp án quiz, nút góc nhìn 3D và phím mũi tên, thanh trượt điểm Jacobian, khái quát hóa việc né theo hướng vectơ riêng âm cho đối đầu yên ngựa, bổ sung nguồn cho hộp AI tạo sinh, ghi số bước trong tóm tắt số của Tập 2, hướng dẫn thứ tự cho người mới·trực giác một dòng, chú thích cách khớp kích thước tiết diện, lưới thẻ di động, hộp thực hành (momentum·Adam·lịch tốc độ học), hướng dẫn giảng viên, ẩn huy hiệu bìa thay thế.

## Số liệu chính Tập 3 (mô hình minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| Mẫu (x, y, z): tính hộp (ra − vào) ÷ thể tích · công thức ∇·F | 3.00 · 3 |
| Dòng nhanh dần (x, 0, 0): mũi tên song song nhưng vẫn phân kỳ | 1.00 |
| Xoáy (−y, x, 0): tốc độ cánh quạt trục z · độ xoáy | 1.00 · (0, 0, 2) |
| Thể tích hộp mực, 0.5 giây sau nguồn | 4.48 lần = e^(3 × 0.5) |
| Laplacian: bát · vòm · yên ngựa x² + y² − 2z² | 6 · −6 · 0 |
| Số đáp án đúng đối đầu: ruồi giấm (tính độ xoáy) · AbaBot (nhìn hình dạng) | 4/4 · 2/4 |

## Số liệu chính Bước đầu tiên tối ưu hóa (ví dụ minh họa)

| Thí nghiệm | Giá trị |
|---|---|
| ① Nhà máy bánh (giá 20 nghìn won): sản lượng tối ưu · lợi nhuận | 10 mẻ · 40,000 won (15 mẻ thì −60,000 won) |
| ① Điểm ngừng sản xuất (AVC thấp nhất) · điểm hòa vốn (ATC thấp nhất) | 8.75 · 15.85 (nghìn won) |
| ① Tổng lợi nhuận ba ngày đối đầu: ruồi giấm (MR = MC + ngừng) · AbaBot (MR = MC, luôn mở) | −36.8 · −49.3 (ngày 3: −60.0 vs −72.6) |
| ② Nhà máy (4 máy): số người · sản lượng · lợi nhuận | 16 người · 16 tấn · 400,000 won |
| ② Chi phí tối thiểu cho 16 tấn · λ = chi phí biên | 113.14 · 7.07 (khớp với chi phí thêm 1 tấn) |
| ② Sai số xác thực đối đầu: số hạng bậc nhất · AbaBot (x₂²) · ruồi giấm (x₁·x₂) | 2.228 · 1.209 · 0.094 |

계획 문서: `plan/최적화첫걸음_구성안_v3.md`, 표지 지시문: `plan/COVER_PROMPTS_optimization_first_step.md`
