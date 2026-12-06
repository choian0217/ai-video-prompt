# 실패 증상 → 원인 → 고칠 문장

생성 결과가 틀렸을 때 **다시 돌리기 전에** 이 표로 프롬프트를 고칩니다. 근거 표시는 [반복 N](영상 N개에서 확인) / [1개 영상] / [문서](크리에이터 공개 문서) / [I:MEAN 기록](우리 프로젝트에서 실제로 겪은 일).

## 목차
- 고치는 순서(먼저 읽기)
- A. 얼굴·정체성
- B. 헤어·의상·표식
- C. 소품
- D. 컷·시간·움직임
- E. 소리
- F. 글자·로고·워터마크
- G. 자리·인원·공간
- H. 손
- I. 화면 느낌(게임 같음, 포털, 표정)
- J. 생성 거부·기타

## 고치는 순서 (먼저 읽기)

1. **같은 증상이 드래프트 4개에 모두 나오면 멈춥니다.** 다시 돌리지 않고 프롬프트를 고칩니다. 4개가 서로 다른 실패면 운이므로 같은 프롬프트로 1배치까지만 더 돌립니다. 이 판정과 크레딧 관리는 `ai-video-qa-credits`가 합니다 [반복 10].
2. 사용자에게 **"무엇이 틀렸는지"를 평문으로** 받아(예: "2초쯤 돌아볼 때 다른 사람 얼굴이 됨") 원인 한 줄을 적습니다. 문장을 손으로 뒤적이지 않습니다 [1개 영상].
3. **한 번에 원인 하나**만 고칩니다. 금지 문장을 더할 때는 그 줄 안에 한 문장만.
4. 고친 줄은 프롬프트 파일의 "수정 기록"과 메모의 "이미 나온 실패"에 남깁니다. 같은 사람·같은 소품의 실패는 단어 고정표에도 알립니다(`idol-character-bible`).
5. 같은 원인으로 두 번 실패하면 다음 수단으로 넘어갑니다: 문장 → 참조 교체 → 컷 쪼개기(동작·표정 분리, 짧게) → 다른 모델 → 가리는 구도(뒷모습·원경) → 기존 클립 재사용.
6. 수정이 쌓여 프롬프트가 길어졌으면 생성 전에 압축합니다. 지시끼리 충돌합니다 [반복 2].

## A. 얼굴·정체성

| 증상 | 흔한 원인 | 고칠 문장·조치 | 근거 |
|---|---|---|---|
| 처음부터 다른 사람 얼굴 | 참조에 얼굴이 여러 개(폼보드·단체 사진·후보 얼굴·다른 인물), 거의 같은 얼굴 참조 여러 장(평균화), 글에 얼굴 형용사, 외모를 길게 써서 시트와 경쟁 | 얼굴이 든 참조를 **승인 시트·승인 크롭 한 장씩**으로 바꿈. 얼굴 형용사 삭제. CAST 끝을 `100% match to image N.`으로. 시트 줄: `take her face only from the close-up panel on the right` | 시트에 얼굴 하나 [반복 12], 외모 길게 → 새 얼굴 [1개 영상], 다른 멤버 참조로 생성된 사고 [I:MEAN 기록] |
| 돌아보는 순간·눈을 뜨는 순간 얼굴이 바뀜 | 시작 프레임에 얼굴이 없거나(뒷머리) 눈을 감고 있어 모델이 얼굴을 새로 그림 | 시작 프레임을 **이미 반쯤 돌아본 옆얼굴·반쯤 뜬 눈**으로 다시 뽑음. 승인 3/4 크롭을 참조에 더함: `image N = approved face, three-quarter — face only; not its jacket, necklace or background.` | 재사용 클립 검수(2.21초·0.75초에 다른 얼굴) [I:MEAN 기록], 시작 프레임에 얼굴 없으면 다른 얼굴 [1개 영상] |
| 닮은 두 사람이 섞임(머리·장신구가 옮겨 감) | 구분 표식이 약함, 같은 색 옷 | `TWO DISTINCT WOMEN — CRITICAL`(색·금속을 주인별로). 참조는 각자 한 장. 그래도 섞이면 두 사람을 다른 컷으로 | 인물 섞임 방지 블록 [문서: HOLD], [I:MEAN 기록] |
| 단체 와이드에서 작은 얼굴이 흔들림 | 얼굴 폭 80~110px — 모델도 사람도 구분이 어려움 | 얼굴 확인이 필요한 순간은 2~3인 미디엄을 따로 생성. 와이드는 표식(머리 실루엣·옷 색)으로 식별. 와이드 뒤에 클로즈업을 붙여 "누구였는지" 보여 줌 | 작은 얼굴 [1개 영상], 81px에서 점수 0.29 [I:MEAN 기록] |
| 16~30초 길게 생성하면 뒤로 갈수록 얼굴·옷이 흐려짐 | 긴 생성의 드리프트 | 드리프트 방지 4종: 기준 참조 하나를 모든 비트에서 같은 핸들로, 비트마다 렌즈 다시, 대형 바뀔 때마다 GEOMETRY 다시, POSITIVE LOCKS 전체 | [문서: Shotcaller] |
| 피부가 매끈한 플라스틱·뷰티 필터 | 피부 묘사 없음, 흰 배경 시트 | STYLE의 피부 문장 + 꼬리말 `Skin reads true and matte, with fine natural pore texture and peach fuzz — natural, never plastic.` 시트는 18% 회색 배경으로 | 회색 배경 [반복 10], [I:MEAN 기록] |
| 이미 만든 영상의 얼굴만 고치고 싶음 | — | 부분 수정으로는 얼굴 정체성이 거의 안 바뀜 → **재생성**(얼굴을 흐린 원본을 동작 참조로, 승인 크롭을 얼굴 참조로) | 부분 수정 뒤 유사도 그대로 [I:MEAN 기록] |

## B. 헤어·의상·표식

| 증상 | 흔한 원인 | 고칠 문장·조치 | 근거 |
|---|---|---|---|
| 없던 앞머리가 생김, 가르마가 바뀜 | 헤어 단어가 약하거나 문서마다 다름 | 정확한 긍정 단어 먼저: `clean centre part, bare forehead`. 그래도 나오면 그 사람 줄 끝에 `no fringe` 한 개만 | 단어가 그림을 이김 [반복 8], [I:MEAN 기록] |
| 옷 색·자수 금속이 바뀜(은→금, 흰→검) | 프롬프트 어딘가에 남은 다른 단어(gold, dark armor)가 시트를 이김 | 프롬프트 전체에서 그 단어를 찾아 지움. 옷마다 한 구절로 CAST에 전부 다시 씀. 이미 만든 컷은 색보정이나 부분 수정(T9) | 빨간 장갑, dark armor [반복 2], 자수 금빛 [I:MEAN 기록] |
| 머리색이 바뀜(갈색→보라·빨강) | 조명 색이 머리에 묻음, 색 단어가 두 멤버에 겹침 | 머리색 단어를 사람마다 다르게(한 사람 전용 단어). 그래도면 `never purple or lilac hair` 한 줄 | [I:MEAN 기록] |
| 잔무늬가 흘러감(별 무늬→페이즐리) | 작은 무늬는 참조가 있어도 유지가 어려움 | 표식은 단색 액세서리로. 무늬가 꼭 필요하면 굵고 큰 무늬로 바꿈 | [1개 영상] |
| 표식이 이유 없이 사라지거나 생김(반창고·이어폰·핀) | 프롬프트마다 소품 문구가 다름, 상태를 안 적음 | 모든 프롬프트에 **같은 단어**로. 상태는 `THIS SCENE:`에. LOCKS에 `[the flower clip] stays above her right temple in every frame.` | [반복 3] |
| 표식 좌우가 뒤집힘(핀·가르마·윙크 눈) | 화면 기준과 본인 기준이 섞임, 좌우 반전 그림을 참조로 씀 | `above HER right temple`, `her own RIGHT eye (the eye on the viewer's left)`처럼 본인 기준 + 화면 기준을 같이. 반대 방향 얼굴은 좌우 반전으로 만들지 않음 | [I:MEAN 기록] |

## C. 소품

| 증상 | 흔한 원인 | 고칠 문장·조치 | 근거 |
|---|---|---|---|
| 소품이 사라짐(헤드폰·가방) | 소품이 사라진 이전 테이크를 참조로 씀, THIS SCENE에 소품 없음 | 이전 테이크 참조는 **시트와 대조한 뒤에만**. `THIS SCENE: [the white headphones] on her ears.` + LOCKS `[the headphones] stay on her ears in every frame.` | [1개 영상] |
| 멀티샷 컷이 바뀔 때 소품 색이 바뀜 | 컷마다 모델이 소품을 다시 그림 | 소품 색·모양을 한 칸에 고정하고 LOCKS에 `Props keep the same colour and shape across every cut.` | [1개 영상] |
| 금지했는데 손에 엉뚱한 물건을 계속 쥠 | 부정문(no held objects)은 그 물건을 더 보이게 함 | 부정문을 지우고 **손이 다른 일을 하게**: `both hands rest open on the table, palms down`. 문제 부위가 화면에 보이게 동작을 바꿈 | [1개 영상] |
| 소품 크기가 이상함(칼이 팔보다 김, 크리스털이 거대함) | 크기를 형용사로 씀 | cm + 비교 대상: `a 20 cm knife, noticeably shorter than the forearm`, `a crystal about 8–10 cm across` | [문서], [1개 영상] |
| 휴대폰·특정 소품 생성이 차단됨 | 안전 필터 오탐 | 다른 말로: `a small black object in her right hand` | [I:MEAN 기록] |

## D. 컷·시간·움직임

| 증상 | 흔한 원인 | 고칠 문장·조치 | 근거 |
|---|---|---|---|
| 원테이크인데 중간에 컷이 생김 | ACTION에 초 구간(`0–2 s`)이나 순서 단어(then, next, after that, finally), 문단 여러 개 | ACTION을 **한 문단**으로, as / while / until로 이음. 머리말 `1 continuous shot … no cuts, no transitions`, LOCKS `one unbroken take from the first frame to the last`. 꼭 맞출 순간은 `at about 3.9 s` 하나만 | [1개 영상] + 원치 않은 컷 2건 [I:MEAN 기록] |
| 컷 위치가 지정 시점과 크게 어긋남 | 생성 길이와 시간표 길이가 다름(15초용 시간표를 30초에), 샷 합계가 틀림 | 실제 생성 길이 기준으로 시간표를 처음부터 다시 씀. 샷별 초 합계 = 총 길이. 남는 흔들림(±0.3~0.6초)은 편집에서 | [1개 영상] |
| 컷이 하나 생겼지만 앞부분은 좋음 | — | 다시 돌리기 전에 컷 앞부분만으로 편집에 쓸 수 있는지부터 봄 | [I:MEAN 기록] |
| 원치 않는 슬로모션·속도 변화 | 속도 정책을 안 씀, 극적인 단어 | 머리말에 `Real-time 24 fps throughout — no slow motion, no speed ramp.` 슬로모션이 필요하면 구간만 `brief slow motion on X only, a–b s` | [문서] |
| 첫 화면이 사진처럼 멈춰 있다가 움직임 | 장소 그림을 시작 프레임으로 넣음, 첫 프레임 지시 없음 | 장소는 `STYLE REFERENCE ONLY, not a fixed keyframe`. `FIRST FRAME: already in motion — [무엇이 이미 진행 중인지]` | [반복 2] |
| 확장(Extend) 영상이 처음부터 다시 시작하거나 멈춘 채 시작 | 이어짐 문단이 없거나 아래에 있음, 마지막 프레임을 지목하지 않음 | 머리말 바로 다음에 이어짐 문단(`prompt-standard.md` 17-B) + `within the first quarter second` 정지 깨기. FIRST FRAME 줄 삭제 | [문서] |
| 뚝뚝 끊김·정지 프레임·한 장이 두 번 | 생성 결과의 프레임 문제(프롬프트보다 후처리 영역), 비트마다 빛이 깜빡이는 지시 | 빛 깜빡임 지시를 약하게. 프레임 보정은 편집 단계(`ai-video-qa-credits` 검수 → 보간) | [문서], [I:MEAN 기록] |
| 카메라가 엉뚱하게 움직임(팬이 호를 그림, 두 움직임이 섞임) | 한 컷에 움직임 여러 개, 형용사만 | 움직임 하나 + 숫자(`about 15 degrees over 5 seconds`). 순수 팬은 모델마다 다름(`models.md`) | 움직임 하나 [반복 5], 팬 [1개 영상] |

## E. 소리

| 증상 | 흔한 원인 | 고칠 문장·조치 | 근거 |
|---|---|---|---|
| 배경음악이 섞임 | `NO BGM` 없음, 오디오 줄 없음, 음악 묘사·분위기 단어 | 머리말 맨 끝 `NO BGM`, 오디오 고정 줄(`AUDIO: Environmental SFX only. No music. No subtitles.`). 곡 제목·장르 묘사 삭제. 이미 섞였으면 분리 도구로 빼는 수밖에 없음 | [반복 13] |
| 대사를 지어내거나 바꿔 말함 | THE SCRIPT가 첫 블록이 아님, SCRIPT·ACTION·AUDIO의 대사가 글자까지 같지 않음, 말투 지시가 SCRIPT 안에 있음 | SCRIPT를 첫 CRITICAL로, 세 곳 글자 동일, 말투는 AUDIO로 옮김 | [문서: Shotcaller] |
| 엉뚱한 사람이 말함 / 듣는 사람이 입을 움직임 | 듣는 사람의 침묵을 안 씀 | `ONE MOUTH SPEAKS AT A TIME — CRITICAL` + ACTION에 `[handle] says nothing in this beat: [동작]` | [문서] |
| 대사가 빠르거나 잘림 | 단어 수가 길이를 넘음 | 15초에 25~30단어(영어 기준). 넘치면 프롬프트를 나누거나 사용자와 대사를 줄임 | [문서 2종] |
| 말투가 밋밋·로봇 같음 | AUDIO에 전달 방식이 없음 | 줄마다 크기·속도·높이·강조어·감정: `line 2 near 2.8–4.0 s, warm and teasing, stress on "긴장"` | [문서] |
| 사람이 없는데 말소리·내레이션이 생김(Kling) | 네이티브 소리가 켜짐 | 소리를 끄거나 `NO TALKING, NO LIPSYNC` | [1개 영상] |
| 립싱크 노래가 반복되거나 노래를 지어냄 | 보컬을 첨부하지 않고 시킴 | 보컬을 정수 초 **영상 파일**로 첨부 + `The vocal in video 1 runs the full [N] seconds and owns all timing.` | [반복 2] |
| 립싱크 입 닫힘(ㅂ·ㅁ·ㅍ)이 안 보임 | 손·머리카락이 입을 가림, 컷이 많음, 얼굴에 스트로브 | `THE MOUTH STAYS READABLE — CRITICAL`, 컷 줄이기, 얼굴 조명 깜빡임 약하게 | [문서] |

## F. 글자·로고·워터마크

| 증상 | 흔한 원인 | 고칠 문장·조치 | 근거 |
|---|---|---|---|
| 자막·가사가 화면에 박힘 | NO TEXT 문단이 낮은 자리에 있거나 예외가 붙음, 프롬프트에 가사를 씀 | `{{NO_TEXT}}` 고정본을 세 번째 자리로, 예외 문구 삭제. 가사·곡 제목 삭제 | [반복 22] |
| 간판·광고판·옷에 글자나 실존 상표 | 장소에 글자 있는 물건, 브랜드 이름을 씀 | 글자 있는 물건은 `soft, unreadable light shapes`, `labels too small and soft to read`. 브랜드 이름 대신 생김새(`tan work boots`). 남으면 편집에서 흐림 | 금지문에도 상표 글자 [1개 영상], 공식 MV의 상표 [1개 영상] |
| 한글이 틀리게 나옴 | 모델에게 한글을 쓰게 함 | 한글은 생성하지 않음. 편집에서 넣거나 실물 글자 이미지를 참조로 넣고 확대 확인 | [반복 2] |
| 워터마크·도구 표식 | 프롬프트로 막을 수 없음(도구·요금제 문제) | 워터마크 없는 요금제·도구인지 확인(`ai-video-qa-credits`) | [반복 2] |

## G. 자리·인원·공간

| 증상 | 흔한 원인 | 고칠 문장·조치 | 근거 |
|---|---|---|---|
| 좌우 순서가 바뀜 | 말로만 위치를 씀, 2.0 모델 | `THE STAGING — CRITICAL` + 화면 x% 좌표 + 사람마다 배경 랜드마크 + 첫 0.5~1.5초 와이드. 좌우가 중요한 컷은 Seedance 2.5 | 위치 고정 [반복 14], 2.0이 어김 [1개 영상] |
| 문·리프트 같은 고정물이 컷마다 순간이동 | 공간 기준이 없음 | 위치 지도(LOCATION SCHEME, `templates.md` T7-d)를 만들어 참조로: `image N = location scheme — place the [lift] at the same position and scale as in image N.` | [1개 영상] |
| 없던 사람(행인·스태프·반사 속 사람)이 생김 | 빈 공간을 모델이 채움, 반사면 | `NOBODY ELSE IS IN THE FRAME — CRITICAL`, 유리·물·바닥이 있으면 `THE GLASS SHOWS NO SECOND PERSON — CRITICAL` | [반복 3] |
| 인원 수가 바뀜(5명이 6명) | 정확한 수를 안 씀 | `exactly five people` + STAGING에 다섯 핸들을 모두 나열 + LOCKS `Exactly five people …` | [문서] |
| 블로킹 맵의 선·점·색이 영상에 찍힘 | 위치 그림의 역할 줄이 없음 | `never render its lines, dots, arrows, labels or colours` | [1개 영상] |
| 카메라를 소품 옆에 두라 했더니 소품이 움직임 | Seedance는 카메라 대신 소품을 옮김 | 복도·문틀 같은 큰 구조물을 기준으로 카메라 위치를 말함 | [1개 영상] |
| 끝 장면의 인물이 손톱만 해짐 | 시작·끝 프레임 사이 카메라 이동이 너무 큼 | 이동 거리를 줄이거나 끝 구도의 인물 크기를 지정(`she fills about 40 % of the frame height`), 어려우면 두 클립으로 | [1개 영상] |
| 반대 각도에서 배경이 틀림 | 그 각도에서 보일 것을 안 씀 | 전경·중경·원경을 하나씩 적고 나오면 안 되는 것을 이름으로(`never toward the window`) | [1개 영상] |

## H. 손

| 증상 | 흔한 원인 | 고칠 문장·조치 | 근거 |
|---|---|---|---|
| 손가락 수 이상, 손끼리 얽힘 | 빠르고 복잡한 손동작, 손 묘사 없음 | 손 동작을 **한 가지로 구체적으로**(`her right hand rests flat on the left side of her chest, fingers together`). LOCKS `Hands have five fingers and carry the choreography.` 시작 프레임의 손 자세가 틀렸으면 그림부터 바로잡음 | [I:MEAN 기록] |
| 빠른 손·팔 동작이 뭉개짐 | 빠른 동작 그대로 생성 | 슬로모션으로 생성한 뒤 편집에서 빠르게, 5초로 먼저 시험 | [1개 영상] |
| 손이 비정상적으로 큼 | 렌즈 가까이 손을 내미는 광각 구도 | 손을 렌즈 쪽으로 내미는 구도를 피하고 50mm 이상으로. 손 크기를 몸과 비교해 씀 [제안, 미검증] | [I:MEAN 기록] |

## I. 화면 느낌(게임 같음, 포털, 표정)

| 증상 | 흔한 원인 | 고칠 문장·조치 | 근거 |
|---|---|---|---|
| 게임 컷신·CG 같음 | 주인공 뒤를 떠다니는 연속 카메라, "not a game" 같은 개념어 반복, 빛 출처 없음 | 렌즈가 다른 여러 컷으로 나눔(50mm 오빗 / 24mm 로앵글 / 85mm 클로즈업 / 35mm 와이드). 개념어를 지우고, 그래도 CG면 STYLE 끝에 한 번만 `NOT a 3D render, NOT a game cutscene.` 빛마다 출처. 실제 사람이 찍은 핸드헬드 영상을 카메라 참조로 | [1개 영상] ×2 |
| 괴물·사물 피부가 너무 매끈(CG) | — | 질감을 구체적으로(땀·먼지·흠집). 힉스필드 팁 `no 3D, no cartoon, no VFX`는 실패가 나왔을 때 한 번만 | [문서: 힉스필드 공식] |
| 문·물이 포털처럼 빛남(소용돌이·빛 고리) | 효과를 부르는 **긍정 단어**(glow, soft sky-blue light, ripples spread across the whole surface) | 그 단어를 지우고 잔잔한 상태를 구체적으로(`calm and dark like a night pond … small, irregular, dark ripples that fade within a second`). 재발하면 `Never concentric rings.` 한 줄 | [I:MEAN 기록] |
| 안개·빛줄기가 장식처럼 깔림 | 원인 없는 기체 묘사 | 공기는 거리에 따른 밀도로만. 안개·김은 화면 속 원인이 있을 때만 | [문서] |
| 망원으로 썼는데 화면이 평범해짐 | 화각이 평균으로 끌려감 | `This is a LONG lens — strong compression, background pulled close and thrown soft. NOT wide-angle, no focal drift.` | [문서] |
| 다섯이 똑같이 움직여 어색함(군무 아닌 장면) | 단체 행동을 한 문장으로 씀 | `EVERYONE ON THEIR OWN CLOCK — CRITICAL` | [문서: HOLD] |
| 표정이 밋밋하거나 과장됨 | 감정 이름만 씀, 동작과 표정을 한 생성에 몰음 | 감정 단어 → 몸의 반응 + 이유(`prompt-standard.md` 11절). 큰 동작 컷과 표정 클로즈업을 나눔. 절제: `brows lift slightly, her eyes widen a little, her lips part` | [반복 8], [1개 영상] |
| 눈을 굴리거나 시선이 이상함 | 시선 대상이 없음 | `Eyes stay level and natural; she looks at [target], never into the lens unless stated.` | [I:MEAN 기록] |
| 아이처럼 보임 | 나이 단어, 체형 묘사 부족 | 나이 단어 삭제, `an adult woman`, 키(cm)와 의상·역할로 | [문서 2종] |

## J. 생성 거부·기타

| 증상 | 흔한 원인 | 고칠 문장·조치 | 근거 |
|---|---|---|---|
| 무해한 장면이 생성 차단됨 | 필터 단어(chest, unzipped coat 등), 나이 단어 | 단어 교체 후 재시도. 걸린 단어와 대체어를 프로젝트 "필터 단어 목록"에 쌓음 | [반복 3] |
| 화면비가 다르게 나옴 | 프롬프트에 비율을 씀 | 비율은 도구 설정에서만. 프롬프트에서 비율 삭제 | [1개 영상] |
| 수정을 거듭할수록 결과가 나빠짐 | 프롬프트가 불어나 지시끼리 충돌 | 고정 블록 + 이번에 고친 줄만 남기고 압축. "자르고, 다시 정리하고, 필요한 것만 더하라" | [반복 2] |
| 잘 나온 테이크인데 일부만 틀림 | — | 얼굴이 아니면 4~8초 부분 수정(`templates.md` T9). 실패작의 좋은 3초를 편집에 쓰는 것도 방법 | [반복 2] |
