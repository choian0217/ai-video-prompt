# 영상 프롬프트 표준 양식 — 블록별 작성법

- 바탕: I:MEAN 영상 프롬프트 표준양식 v11(2026-10-16 초안)을 어느 프로젝트에나 쓰도록 옮긴 것입니다. 대상 모델은 Seedance 2.5이고, 2.0·Kling·이미지 모델과 다른 점은 해당 절과 `models.md`에 적었습니다.
- 코드 블록 안은 영어로 씁니다(한국어 대사만 원문 그대로). 블록 위 메모는 한국어로 씁니다.
- `[ ]`는 채울 곳, `[handle]`은 인물을 부르는 시각 핸들(눈에 보이는 특징으로 지은 호칭)입니다.
- 근거 표시: [반복 N] = 서로 다른 영상 N개에서 확인, [1개 영상] = 한 영상에서만 확인(시험 전에는 원칙으로 삼지 않음).

## 목차
1. 전체 골격과 순서
2. 코드 블록 위 한국어 메모
3. HEADER — 컷 정책별 3가지
4. STYLE — 고정 문단
5. NO ON-SCREEN TEXT — 고정 문단
6. CRITICAL 문단 라이브러리
7. REFERENCES — 참조 역할 줄
8. CAST — HARD LOCK
9. GEOMETRY와 FIRST FRAME
10. CAMERA — 네 줄, 화각, 흔들림
11. ACTION — 몸·감정·소품
12. LIGHT & COLOUR
13. AUDIO — 고정 줄 3종
14. POSITIVE LOCKS
15. 시간 표기 규칙(컷을 원할 때 / 원하지 않을 때)
16. 멀티샷
17. 세계 전환 문법(매치컷·섬광 브리지·이어 붙이기)
18. 15~30초로 길게 쓸 때
19. 최소 금지 원칙과 고쳐 쓰기 예
20. 형용사 대신 숫자
21. 대사
22. 립싱크
23. 넘기기 전 점검표

---

## 1. 전체 골격과 순서

```
[HEADER — shots, total length, per-shot times, cut policy, speed policy, NO BGM]

STYLE: …(fixed paragraph, section 4)

NO ON-SCREEN TEXT — CRITICAL: …(fixed paragraph, section 5)

[UP TO THREE MORE — CRITICAL BLOCKS, section 6]

REFERENCES:
image 1 = … (what to take / what to ignore)

CAST — HARD LOCK:
[visual handle] (image N): HAIR … ; MARKERS … ; WARDROBE … ; height cm. 100% match to image N.
THIS SCENE: [state]

GEOMETRY: … (left-right order, x %, depth, landmarks)
FIRST FRAME: … (already in motion)

[CAMERA]
Movement: …
Speed: …
Framing: … (lens mm and degrees)
End: …

ACTION: … (time notation follows the cut policy, section 15)

LIGHT & COLOUR: … (world line, section 12)

AUDIO: … (one of three fixed lines, section 13)

POSITIVE LOCKS: … (ordered chain + skin tail, section 14)
```

- **순서의 이유**: 누가·어떤 모습인지와 컷 정책을 맨 위에 둡니다. 모델은 맨 위를 가장 잘 지킵니다 [반복 10]. 카메라 네 줄은 검증된 문법이라 가운데에 둡니다.
- **한 프롬프트 안에서는 한 사실을 한 칸에 한 번만** 씁니다(재킷을 세 군데서 묘사하면 모델이 평균을 내거나 지어냄). **프롬프트와 프롬프트 사이에서는 고정 문구를 매번 전부 다시** 씁니다. 모델은 생성 사이를 기억하지 않습니다(12장 판정 C8, `conflicts.md`).
- **화면비(16:9, 9:16)는 글에 쓰지 않고 도구 설정에서** 정합니다. 프롬프트에 21:9라고 써도 도구 설정대로 나왔습니다 [1개 영상 + 크리에이터 문서 원칙].
- 도구·플랫폼 이름(Seedance, Higgsfield), 인물 이름, 곡 제목, 다른 장면 언급("앞 컷처럼")은 본문에 쓰지 않습니다 [반복 5].

## 2. 코드 블록 위 한국어 메모

```
- 컷 ID / 편집 시각 / 생성 길이 / 편집에서 쓸 구간
- 참조 첨부 순서: image 1 = (인물 이름, 파일 경로 또는 job ID) / image 2 = … / audio 1 = …
- 생성 설정: [모델] · [모드] · 480p 드래프트 · [화면비] · 오디오 [켬/끔]
- 견적: ai-video-qa-credits 견적표 행 번호
- 연속성 표 행 번호(앞 컷에서 이어지는 상태)
- 이미 나온 실패(있으면): [증상] → 이번에 바꾼 줄
```
- 인물의 실제 이름은 **이 메모에만** 씁니다. 첨부 순서 = 번호 순서입니다.

## 3. HEADER — 컷 정책별 3가지

원테이크(컷 없음):
```
1 continuous shot. Total [6] seconds, no cuts, no transitions. Real-time 24 fps throughout — no slow motion, no speed ramp. The shot opens already in motion. NO BGM.
```

멀티샷(컷 있음):
```
[3] shots. Total [12.0] seconds — shot 1 runs 0.0–4.0 s, shot 2 runs 4.0–8.5 s, shot 3 runs 8.5–12.0 s. Hard cuts only, at exactly 4.0 s and 8.5 s; no dissolves, no fades. Real-time 24 fps throughout. NO BGM.
```

3명 이상(첫 와이드로 자리 고정):
```
2 shots. Total [6.0] seconds — shot 1 runs 0.0–1.5 s (wide establish that anchors positions), shot 2 runs 1.5–6.0 s. Exactly one HARD CUT, at 1.5 s. Real-time 24 fps throughout. NO BGM.
```

- 샷별 초를 더하면 총 길이와 같아야 합니다. 총 길이 = 실제 생성 길이입니다.
- 슬로모션은 구간을 지정할 때만: `brief slow motion on the impact only, 2.0–2.5 s; all other footage real-time.`
- 노래를 붙이는 컷은 `NO BGM` 대신 `Audio 1 is the only sound.`를, 립싱크 컷은 `The vocal in video 1 runs the full [4] seconds and owns all timing.`을 머리말 끝에 씁니다.
- `NO BGM`을 맨 위에 두는 이유: 생성 영상은 오디오 트랙이 하나라 섞여 들어온 배경음악을 나중에 걷어낼 수 없습니다 [반복 13].

## 4. STYLE — 고정 문단

**한 프로젝트에 하나의 STYLE 문단**을 정해 모든 프롬프트 앞에 글자 그대로 붙입니다 [반복 3]. 장소마다 다른 빛은 STYLE이 아니라 LIGHT & COLOUR 줄(12절)에 씁니다. 아래는 실사(사람이 찍은 영화 같은 화면) 기본값입니다.

```
STYLE: photoreal live action, photographed on a real set with a real cinema camera on 35 mm motion-picture film — fine organic grain, soft halation, natural lens depth of field. Real people: skin with visible pores and fine peach fuzz, natural asymmetry, matte finish, gentle idealization only. Practical light only — every light comes from a source inside the scene. Real-time 24 fps with natural motion blur.
```

- 시작 프레임 같은 **정지 이미지**에는 마지막 문장을 `A single still photograph.`로 바꿉니다.
- 결과가 CG·게임처럼 틀어졌을 때**만** 한 줄을 더합니다: `NOT a 3D render, NOT a game cutscene.` 처음부터 넣지 않는 이유는 19절(개념어를 반복하면 오히려 그 개념이 강해짐).
- 다른 화풍(3D 애니메이션, 1999년 방송 화질 등)이 프로젝트 기준이면 그 화풍으로 STYLE 문단을 새로 하나 정하고 똑같이 고정합니다. 카메라 브랜드·필름 코드·감독 이름 대신 **화면에 보이는 질감**(그레인, 할레이션, 피부 결)을 씁니다(판정 C14).
- 상투어는 쓰지 않습니다: stunning, breathtaking, seamlessly, cinematic masterpiece, epic, beautiful.

## 5. NO ON-SCREEN TEXT — 고정 문단

```
NO ON-SCREEN TEXT — CRITICAL: no on-screen text of any kind anywhere in frame at any point — no captions, no subtitles, no burned-in dialogue or lyrics, no titles, no credits, no logos, no watermark, no timecode, no UI or social-media overlays, no Korean or Chinese characters. The frame stays clean of overlay graphics from the first frame to the last.
```

- 이 문단만은 길게, 세 번째 자리에, 예외 없이 둡니다. 대사·노래가 있으면 자막이 따라 생기기 쉽습니다 [화면 글자 문제 반복 22].
- 화면 속 실제 물건의 글자(간판·라벨)는 이 문단에 예외로 넣지 않고 장소 묘사에서 `soft, unreadable light shapes`처럼 씁니다. 로고·제목·한글은 편집에서 합성합니다.
- 글자가 꼭 필요한 소품은 `templates.md` T7 참고(따옴표로 철자를 주고 글자 수를 못 박음, 결과는 반드시 확대 확인).

## 6. CRITICAL 문단 라이브러리

**규칙**: 글자 금지 문단을 포함해 **최대 4개**, 중요한 순서로 씁니다. **원하는 모습을 먼저** 쓰고, 부정은 이미 나온 실패에 대해서만 마지막에 한 문장. 여기서 다룬 내용은 다른 줄에서 되풀이하지 않습니다 [반복 6].

| 블록 | 쓰는 때 |
|---|---|
| THE SCRIPT | 생성 대사가 있을 때(가장 먼저) |
| ONE MOUTH SPEAKS AT A TIME | 2명 이상 + 대사 |
| THE LANGUAGE | 영어가 아닌 대사(한국어 등) |
| NO SPEAKING | 아무도 말·노래하지 않을 때(군무 포함) |
| ONE MOUTH SINGS / THE MOUTH STAYS READABLE | 립싱크 컷(22절) |
| THE STAGING | 3명 이상, 좌우 순서가 중요할 때 |
| [N] DISTINCT PEOPLE | 닮은 두 사람 이상이 한 화면 |
| NOBODY ELSE IS IN THE FRAME | 엑스트라·행인이 끼어들기 쉬운 장소 |
| EVERYONE ON THEIR OWN CLOCK | 군무가 아닌 단체 장면(다 같이 움직이면 AI 티) |
| THE GLASS SHOWS NO SECOND PERSON | 유리·물·광택 바닥이 화면에 있을 때 |
| THE MIRROR | 반사를 일부러 보여 줄 때(Seedance 2.5만, 세계 규칙 확인) |
| SAME PERSON, ANOTHER LIFE | 다른 삶의 같은 인물이 화면·수면·문 너머에 보일 때 |
| THE [DOOR] IS AN ORDINARY [DOOR] | 세계 전환에 문·창 같은 사물이 나올 때 |
| THE MATCH CUT | 한 생성 안의 매치컷으로 세계를 바꿀 때 |

```
THE SCRIPT — CRITICAL: these are the only words spoken in this take, exactly as written, in this order, each by its assigned speaker. Nothing added, paraphrased, reordered or skipped.
1. [handle]: "[line]"
2. [handle]: "[line]"
```
```
ONE MOUTH SPEAKS AT A TIME — CRITICAL: each numbered line belongs to one person, and only that person's mouth forms those words. Every listener keeps the lips closed or gently parted for breathing; small reactions are fine, mouthing along is not.
```
```
THE LANGUAGE — CRITICAL: every spoken word is Korean, with natural native pronunciation, rhythm and intonation.
```
```
NO SPEAKING — CRITICAL: nobody speaks or sings in this take. Mouths stay closed or naturally parted for breathing; expressions, smiles and focused looks are welcome.
```
```
THE STAGING — CRITICAL: exactly [five] people. Left to right as seen by the camera: [handle 1], [handle 2], [handle 3], [handle 4], [handle 5]. This order holds in every shot; left and right always refer to the opening wide.
```
```
TWO DISTINCT WOMEN — CRITICAL: [handle A] wears [colour and metal A]; [handle B] wears [colour and metal B]. They stay two different people in every frame; their hair, earrings, colours and metals stay with their own owner.
```
```
NOBODY ELSE IS IN THE FRAME — CRITICAL: only the [two] people described here appear; no passers-by, no crew, no faces in the background, no reflections of anyone else.
```
```
EVERYONE ON THEIR OWN CLOCK — CRITICAL: this is not choreography. Each person moves at their own moment and pace; reactions ripple from one person to the next, never in unison.
```
```
THE GLASS SHOWS NO SECOND PERSON — CRITICAL: [the window / the water / the glossy floor] reflects only light and the room; it never shows her or anyone else.
```
```
THE MIRROR — CRITICAL: the mirror is a true optical mirror — the reflection is reversed exactly as a real reflection is and moves in perfect sync with her; it never shows anything that is not really there.
```
```
SAME PERSON, ANOTHER LIFE — CRITICAL: the person seen [in the water / on the screen / beyond the door] is the same person as image [N] — the same face — living a different life: [her look in that life]. Calm and still, never speaks. One person, two lives.
```
```
THE DOOR IS AN ORDINARY DOOR — CRITICAL: the door is a plain, real door — painted surface, worn metal handle, real hinges. Only the light and the room behind it differ; the door itself stays an ordinary door with no light of its own.
```
```
THE MATCH CUT — CRITICAL: at [t] s the frame cuts from [world A] to [world B]. Her hand, her pose, her position in frame, the camera position and the lens stay identical across the cut; only the place, the light and her clothes change. Same person, same moment, another life.
```

- 출처: 블록 이름 `THE SCRIPT`·`ONE MOUTH SPEAKS AT A TIME`·`THE LANGUAGE`는 조이의 Shotcaller, `NOBODY ELSE IS IN THE FRAME`·`THE MIRROR`·`EVERYONE ON THEIR OWN CLOCK`(원래 이름 NOBODY MOVES IN SYNC)는 힉스필드 공개 프로젝트(HOLD MV 등)에서 왔습니다. 문장은 I:MEAN 표준양식 v11의 우리 문장이거나 한두 줄로 줄인 인용입니다.
- `THE MIRROR`, `SAME PERSON, ANOTHER LIFE`는 세계 규칙이 '같은 사람 한 화면 한 명', '반사 금지'라면 쓰지 않습니다(`idol-world-builder`의 규칙 충돌 표 확인).
- 반사 샷은 Seedance 2.0에서 공간이 깨지기 쉬웠고 2.5에서는 유지됐습니다 [반복 2, `models.md`].

## 7. REFERENCES — 참조 역할 줄

참조마다 한 줄로 **무엇을 가져오고 무엇을 무시할지** 씁니다 [반복 9].

| 참조 종류 | 고정 문장 |
|---|---|
| 캐릭터 시트(3칸) | `image N = approved character sheet of [handle] — take her face only from the close-up panel on the right; take her outfit, hair fall and body proportions from the headless front and back panels; never reproduce a cropped or cut-off head; ignore the grey studio background. 100% match.` |
| 승인 얼굴 크롭 | `image N = approved face, [front / three-quarter] — face only; not its jacket, necklace or background.` |
| 시작 프레임 | `image N = start frame — open on this composition exactly, already in motion.` |
| 장소 | `image N = [place] — STYLE REFERENCE ONLY, not a fixed keyframe: it controls geography, materials and light direction only; the people and the camera move freely through this world; do not reproduce the frame 1:1.` |
| 9칸 스토리보드 | `image N = storyboard — composition, framing and cut order only; faces and clothes come from the character sheets, never from the storyboard.` |
| 블로킹 맵(위에서 본 자리 그림) | `image N = overhead blocking guide — positions, spacing and facing only; never render its lines, dots, arrows, labels or colours.` |
| 위치 지도 | `image N = location scheme — place the [lift / door] at the same position and scale as in image N.` |
| 동작 영상 | `video 1 = MOTION REFERENCE ONLY — copy the body movement, timing and camera path; not its faces, hair, clothes, place or light.` |
| 블렌더 대역(색 인형 프리비즈) | `video 1 = blocking previz — coloured stand-ins mark each person's path and the camera move; the colours are labels only and are never rendered; the real people, wardrobe, set and light come from the other references.` |
| 레이아웃 렌더 | `image N = layout render — camera position, height, lens and where she stands only; never copy its grey untextured look or its mannequin.` |
| 노래 | `audio 1 = the song — the sole and complete soundtrack.` |
| 립싱크 보컬 | `video 1 = the vocal — timing and lip shapes only; its picture is never reproduced.` |
| 시간 구간별 시트 | `image 1 applies only to shot 1 (0.0–4.0 s); image 2 applies only to shot 2 (4.0–8.0 s).` |

- **한 장에 얼굴 하나.** 얼굴이 여러 개인 그림(폼보드·단체 사진), 승인 전 후보 얼굴, 다른 인물 얼굴이 섞인 그림은 넣지 않습니다. 거의 같은 얼굴 참조를 여러 장 넣으면 모델이 얼굴을 평균 냅니다 [반복 12].
- 참조는 필요한 만큼만. 대사·클로즈업이 아닌 컷은 시트 1장으로 충분합니다. 참조마다 다른 일을 맡깁니다.
- 장소 그림을 시작 프레임으로 넣으면 첫 화면이 사진처럼 박혀 움직이지 않기 쉽습니다. 첫 프레임 고정이 꼭 필요한 컷(얼굴·자리·소품 위치가 핵심)만 '시작 프레임' 줄을 씁니다(판정 C12).
- 손그림 동선 선이 영상에 그대로 찍혀 나온 사례가 있습니다. 위치 그림에는 "선을 그리지 말 것"을 반드시 씁니다 [1개 영상].
- 이전 테이크 화면을 참조로 쓰기 전에 승인 시트와 대조합니다(헤드폰이 사라진 테이크를 참조로 넣어 사고 [1개 영상]).
- 태그 표기(`image 1` / `@image1` / 요소 이름 `<<<id>>>`)는 쓰는 도구가 첨부물을 잇는 방식을 따릅니다.

## 8. CAST — HARD LOCK

```
CAST — HARD LOCK:
[visual handle] (image N): [hair — fixed words]; [markers — fixed words]; [wardrobe — fixed words, one clause per garment]; [height] cm. 100% match to image N.
THIS SCENE: [state — e.g. hood up and wet, one in-ear monitor, hair dry]
Voice — [handle] (speaking people only): [range], [texture], [pace habit], [language/accent] — [what they never do].
```

- 헤어·표식·의상·소품 문구는 **단어 고정표에서 글자 그대로 복사**합니다. 동의어로 바꾸지 않습니다. 프롬프트의 단어 하나가 참조 그림을 이깁니다(시트의 검은 장갑이 글에 남은 "빨간 장갑" 때문에 빨갛게 나옴) [반복 8].
- **얼굴 생김새 단어는 쓰지 않습니다**(eyes, cat-like, jaw, beautiful, freckles …). 얼굴은 `100% match to image N`으로만 묶습니다. 승인 얼굴이 있는데 외모를 길게 쓰면 시트를 무시하고 새 얼굴이 나온 사례가 있습니다 [1개 영상, 판정 C2]. 승인 얼굴이 아직 없는 '얼굴을 처음 만드는 단계'만 예외입니다(`idol-character-bible`).
- 아직 결정되지 않은 항목은 결정 전까지 `as in image N`으로만 씁니다(예: `earrings as in image 3`).
- 틀어진 기록이 있는 항목은 먼저 **정확한 긍정 단어**로 막습니다(`clean centre part, bare forehead`). 그래도 실패하면 그 사람 줄 끝에 **부정 1개**만 더합니다(`no fringe`).
- 상태(젖음, 후드, 인이어)는 고정 단어 뒤 `THIS SCENE:`으로 따로 붙입니다.
- 나이를 나타내는 단어(girl, young, teen, little)는 쓰지 않고 `an adult woman`, 역할·의상·행동으로 씁니다 [크리에이터 문서 2종 + 1개 영상].
- 목소리 줄은 같은 문장을 매번 그대로 붙입니다. 생성 목소리는 임시이고, 최종 말 목소리는 편집 단계에서 정합니다(판정 C13).

## 9. GEOMETRY와 FIRST FRAME

```
GEOMETRY: [place]. [handle A] at about x [ ] %, [handle B] at about x [ ] %, feet near y [ ] %, [depth: who is nearer]. One landmark stays behind each person: [ … ]. Left and right never swap.
FIRST FRAME: already in motion — [what is happening at frame one].
```

- 2명이면 좌표 + 좌우 잠금, 3명 이상이면 첫 와이드(HEADER 3번째)까지 씁니다 [위치 고정 반복 14].
- 방향은 화면 기준과 본인 기준을 구분합니다: `frame-left` ≠ `her own right`.
- 첫 프레임이 멈춰 있으면 생성 초가 낭비됩니다. `already in motion`으로 시작합니다 [반복 4].
- 인물을 한 줄로 세우지 말고 깊이를 다르게 흩습니다(대형이 목적인 군무 와이드는 예외).
- **무대 좌표(m) → 화면 x%** (카메라가 정면 가운데·수평일 때 근사): 화면 x% = 50 + (무대 x[m] ÷ 화면 가로 폭[m]) × 100, 화면 가로 폭 = 2 × 거리 × tan(가로 화각 ÷ 2). 예: 35mm·7m면 화면 가로 폭 약 7.2m → 0.8m 간격 5명이 x 28 / 39 / 50 / 61 / 72%.
- 카메라를 작은 소품 옆에 두라고 하면 Seedance는 카메라 대신 소품을 옮깁니다. 복도·문틀 같은 큰 구조물을 기준으로 말합니다 [1개 영상].

## 10. CAMERA — 네 줄, 화각, 흔들림

```
[CAMERA]
Movement: [one movement only]
Speed: [numbers: seconds, percent, metres]
Framing: [shot size], [lens] mm ([degrees]°), [height]
End: [where the move ends]; hold.
```

- **한 컷에 카메라 움직임 하나** [반복 5]. 복합 움직임이 꼭 필요하면 화살표 한 문장: `high aerial → descending arc → partial orbit → low push-in`.
- 형용사 대신 숫자: `about 10 percent closer over the full 8 seconds`.
- 카메라를 행동의 결과로 쓸 수 있습니다: `the camera jolts as the door slams`.
- 화각은 mm와 함께 각도(°)로 적으면 더 잘 따릅니다 [크리에이터 문서 원칙].

| 화각 | 렌즈 | 쓰는 곳 |
|---|---|---|
| 84° | 20~24mm | 전신 동선, 군무 전신 |
| 63° | 28~35mm | 함께 걷기, 관찰, 단체 와이드 |
| 47° | 40~50mm | 미디엄, 투샷, 허리 위 대사 |
| 34° | 60~70mm | 압축된 그룹 |
| 29° | 75~85mm | 상반신 단독, 손 |
| 18° | 100~135mm | 감정 클로즈업 |
| 12° | 180~200mm | 인서트, 사물, 질감 |

- 표의 각도는 풀프레임 기준 **대각** 화각입니다. 9절의 화면 x% 계산에는 **가로** 화각을 씁니다(예: 35mm ≈ 가로 54°, 50mm ≈ 가로 40°).

- 망원인데 화면이 평범해지면 방어 문장을 붙입니다: `This is a LONG lens — strong compression, background pulled close and thrown soft. NOT wide-angle, no focal drift.`
- **흔들림 등급**: 고정(0°) / 부드러운 핸드헬드(3~10°) / 거친 핸드헬드(12~25°) / 격렬(25~45°). **중요한 대사는 고정이나 부드러운 핸드헬드**로 둡니다(움직이는 카메라가 입과 경쟁).
- **'게임 카메라' 피하기**: 주인공 뒤에 붙어 떠다니는 연속 카메라는 3인칭 게임처럼 보입니다. 렌즈가 다른 여러 컷으로 나눕니다(50mm 오빗 / 24mm 로앵글 / 85mm 클로즈업 / 35mm 와이드) [1개 영상]. 컷마다 **샷 크기와 카메라 방식(핸드헬드·고정·트래킹·크레인·드론)을 둘 다** 바꿉니다(힉스필드 공식 스킬의 '이중 대비' 규칙).
- **180° 축**: 대화·대치 장면은 `the camera never crosses the axis between [A] (left) and [B] (right)`.
- 전신·단체 컷은 허리~엉덩이 높이 카메라 + 약한 로우앵글, 35~50mm. 하이앵글 + 광각 전신은 비율이 무너집니다.
- 시작·끝 프레임 사이 카메라 이동이 크면 끝의 인물이 손톱만 해집니다. 이동 거리를 줄이거나 두 클립으로 나눕니다 [1개 영상].

## 11. ACTION — 몸·감정·소품

- **보이는 사람은 모든 구간에 할 일이 있어야 합니다.** 말하지 않는 사람은 `says nothing in this beat:` + 동작. 침묵을 말하지 않으면 듣는 사람에게도 대사를 지어냅니다(크리에이터 문서 원칙).
- **감정은 이름 대신 몸으로**, 그리고 이유(why)를 한 줄 [반복 8].

| 감정 단어 | 대신 쓸 몸의 반응 |
|---|---|
| stressed | shoulders lift, jaw locks, exhales through the nose, eyes fix on the door |
| sad | lower lip trembles once, a swallow, eyes drop, a slow breath out; the camera pulls back and leaves her alone |
| surprised(절제) | brows lift slightly, eyes widen a little, lips part |
| angry | nostrils flare, jaw clenches, fingers tighten on the strap |
| recognising | eyes narrow for a beat, head tilts, a breath held, then a faint smile at one corner of the mouth |

- 출처: stressed = Shotcaller 원문 예, sad = 영상 사례(-scKERL7PK0), surprised = I:MEAN 지시서, angry = 힉스필드 공식 스킬의 '미세표정은 물리로' 예, recognising = 우리 견본(미시험).

- 걸음 속도처럼 '동작의 질'은 감정 은유가 통했습니다: `slower than tired … more like being dragged forward by grief` [1개 영상, 판정 C19].
- **동작과 표정은 다른 프롬프트로** 나눕니다. 한 프롬프트에 몰면 동작은 무르고 얼굴은 밋밋해집니다 [1개 영상].
- 소품은 크기와 쥐는 손까지: `a small black object in her right hand`, `a 20 cm knife, noticeably shorter than the forearm`.
- 동작은 관절 각도가 아니라 **동작 이름 + 의도**로(`spinning back kick connects`), 파괴는 순서 대신 **힘과 방향**으로.
- 안무는 "dance" 한 단어 대신 동작 이름을 순서대로: `two head nods, a shoulder roll, a dipping step, a knee lift, a finger snap`.
- 프레임 밖으로 나간 사람은 그 샷에서 끝입니다. 같은 샷 안에서 나갔다 다시 들어오게 하지 않습니다.
- 컷을 넘어 추적하는 인물은 **3명 이하**가 기본입니다. 4명 이상은 이미지 키프레임으로 먼저 완성하고 움직입니다.
- 인서트(0.3~0.5초 디테일 컷)는 원인이 있고 **누구의** 손인지 적습니다: `his hand gripping the hood`.

## 12. LIGHT & COLOUR

```
LIGHT & COLOUR ([world name]): [key light: direction, quality, temperature, from which source in frame]; [secondary light and its source]; about 60% [dominant tone], 30% [wardrobe colour], 10% [accent colour from its source].
```

- **색마다 화면 안의 출처**를 붙입니다(`warm tungsten from the café pendant lamps`) [반복 2 + 크리에이터 문서 2종]. 조명 장비 이름은 쓰지 않습니다.
- 세계(장소 계열)마다 LIGHT 줄을 하나씩 정해 고정합니다(`idol-world-builder`의 색 규칙).
- 공기: 멀수록 흐려지는 공기층은 넣되, 안개 덩어리·빛줄기(god ray)·떠다니는 입자는 **화면 안에 원인**(무대 포그, 입김, 김)이 있을 때만 씁니다(판정 C18).
- '소용돌이', '빛 고리', 'ripples spread across the whole surface', 'glow' 같은 효과를 부르는 긍정 단어는 포털 효과를 만듭니다(19절 예).
- 정지 이미지에 빗줄기를 넣으면 영상에서 빗줄기가 멈춘 채 남습니다. 땅 위 비 질감·물방울만 씁니다 [1개 영상].

## 13. AUDIO — 고정 줄 3종

| 경우 | 고정 줄 |
|---|---|
| 대사 없음 | `AUDIO: Environmental SFX only. No music. No subtitles.` |
| 생성 대사 있음 | `AUDIO: environmental SFX and the scripted lines only. No music. No subtitles.` |
| 노래를 붙일 때 | `AUDIO: audio 1 is the sole and complete audio source — use it exactly as provided: no remix, no pitch or tempo change, no added music, effects or voices. No subtitles.` |
| 립싱크 보컬 | `AUDIO: the vocal in video 1 is the sole and complete audio source — use it exactly as provided: no remix, no pitch or tempo change, no added music, effects or voices. No subtitles.` |

- 효과음은 화면에 나오는 순서대로, 화면 속 표면에 묶어 씁니다: `SFX in order: rain on stone, footsteps in shallow water, …`.
- **곡 제목·가수 이름·가사·음악 묘사는 쓰지 않습니다.** 음악은 첨부 파일로만 줍니다.
- Seedance는 시키지 않은 배경음악을 넣기도 하고 [1개 영상], Kling은 시키지 않은 말소리를 넣기도 합니다 [1개 영상]. 그래서 대사 없는 컷에도 오디오 줄을 꼭 둡니다.
- 편집에서 생성 소리를 버릴 컷(MV처럼 원곡을 깔 때)도 오디오 줄은 둡니다. 음악이 섞이면 화면에도 엉뚱한 리듬·잔상이 생깁니다(크리에이터 문서).

## 14. POSITIVE LOCKS

순서: ① 동작 순서 사슬 ② 사람마다 자기 시트와 같음·섞이지 않음 ③ 표식 ④ 좌우·대형 ⑤ 의상·상태 ⑥ 빛·색 ⑦ 컷 정책 ⑧ 피부 꼬리말

```
POSITIVE LOCKS: [the action runs in this order: A → B → C]. [Each person stays identical to their own sheet, never merging.] [Markers that must be present.] [Left-right order holds.] [Wardrobe and state as in THIS SCENE.] [Same light direction and temperature throughout.] [Exactly N hard cuts at … / one unbroken take from the first frame to the last.] Skin reads true and matte, with fine natural pore texture and peach fuzz — natural, never plastic.
```

- "무엇이 나오면 안 되는가" 대신 **"무엇이 유지되어야 하는가"**를 씁니다 [반복 2 + 공식 예시].
- 마지막 피부 문장은 고정입니다(뷰티 필터 같은 매끈함 방지).
- 인물이 떠 보이면 `Contact shadows on the floor read clearly.`를 더합니다.

## 15. 시간 표기 규칙

| 원하는 것 | 머리말 | ACTION 쓰는 법 | 잠금 |
|---|---|---|---|
| **컷 없음(원테이크)** | `1 continuous shot … no cuts` | **한 문단.** `0–2 s` 같은 초 구간과 순서 단어(then, next, after that, finally)를 쓰지 않고 as / while / until로 잇습니다. 꼭 맞춰야 하는 순간 **1개만** `at about 3.9 s` | `one unbroken take from the first frame to the last` |
| **컷 있음(멀티샷)** | 샷 수 + 샷별 구간 + `hard cuts at exactly …` | 구간마다 `0.0–2.0 s (SHOT 1, …):`, 컷 자리에 `2.0 s HARD CUT` | `exactly N hard cuts at …` |
| 대사가 있는 멀티샷 | `cuts fall between lines and never inside a word` | 대사 시각은 AUDIO에 대략 | |
| 슬로모션 | 해당 구간만 | `brief slow motion on X only, a–b s; all other footage real-time` | |

- 근거: 원테이크 프롬프트에 초 구간을 쓰자 4개 모두 중간에 컷이 생겼고, 문단 4개로 나눠도 컷, 한 문단으로 쓰자 해결 [1개 영상 + 프로젝트 기록의 원치 않은 컷 2건]. 반대로 "단일 샷 안에서도 초를 적어라"라는 말도 있어 **컷 정책으로 나눕니다**(판정 C4).
- 원테이크에서 동기 시점 1개는 써도 됩니다(윙크를 3.9초로 지정해 박자에 맞은 기록).
- 결과에 컷이 하나 생겼다면 다시 돌리기 전에 컷 앞부분만으로 편집에 쓸 수 있는지부터 봅니다.
- **샷 길이 기준**: 빠른 장면 1.5~2.5초 / 이야기·대사 2.5~4초 / 한 줄을 붙잡는 샷 4~7초 / 원테이크 8~15초.

## 16. 멀티샷

| 형식 | 예 | 쓰는 때 |
|---|---|---|
| 초 구간 + HARD CUT(표준) | 15절 | 컷 위치가 박자·편집에 중요할 때 |
| 자동 편집에 맡기기 | 한 흐름으로 쓰고 `cuts to`, `pushes into`, `whip pans to` 전환어 + 도구의 auto-edit 켬 | 위치보다 리듬이 중요한 몽타주 [크리에이터 문서, 4월 방식] |
| Shot 1~6 + Total | 스타일 머리줄 → 장면 단락 → `Shot 1: …`~`Shot 6: …` → `Total: 15s / 6 shots` | 짧은 바이럴형 [힉스필드 공식 예시] |
| 1명 = 1생성 | 한 인물의 소개를 한 생성 안 2~3컷으로, 편집에서 필요한 컷만 | 멤버 소개 [1개 영상] |

- **함정**: 샷이 바뀔 때 소품 색이 바뀌고, 시작 프레임에 없던 사람이 생겼습니다 [1개 영상] → 검수 항목.
- 같은 동작을 두 카메라 위치에서 보는 것은 **두 프롬프트**로 나눕니다.
- Cinema Studio류 수동 멀티샷은 장면당 인물·소품 요소 3개까지라는 제한이 있었습니다 [1개 영상, 2026-03 기준].

## 17. 세계 전환 문법

**우선순위**
1. **매치컷**(문·손·자세): 한 생성 안에서 처리 — A
2. **빛만 바뀜**: 같은 구도에서 빛의 색·방향만 바뀜
3. **소리 먼저**: 다음 세계 환경음을 화면보다 0.5~1초 먼저, 바뀌는 순간 앞 세계 소리를 완전히 끊음
4. **섬광 브리지**: 두 생성 사이 — C
5. **전경 와이프**: 사람의 등·머리카락이 렌즈를 덮는 순간 교체

- **디졸브 금지**: 인물이 겹쳐 '유령 두 명'이 보입니다(프로젝트 기록). **포털 효과(소용돌이·빛 고리) 금지**: 가장 AI 같은 구간이 됩니다 [매치컷 반복 12, 판정 C15].

**A. 한 생성 안의 매치컷**
```
[4.0] s HARD CUT — a match cut that changes only the world: same framing, same hand, same motion, same pose. The final pose of shot 1 is exactly the opening pose of shot 2.
```
- 의상이 바뀌면 시트를 시간 구간별로 씁니다(`image 1 applies only to shot 1 …`).

**B. 두 생성을 잇는 매치컷**
1. 앞 영상의 마지막 프레임(또는 잘 나온 각도의 캡처)을 다음 생성의 시작 프레임으로 씁니다 [반복 2].
2. 확장(Extend: 앞 영상에 이어서 생성하는 기능)이면 머리말 바로 다음에 이어짐 문단:
```
This continues directly from the end of the attached video. [One sentence naming the final frame — who is where, doing what.] Motion picks up unbroken from that final frame — same people, same wardrobe, same location, same light, same camera operator. [How the held moment breaks] within the first quarter second.
```
- 확장에서는 FIRST FRAME 줄을 지우고, 빛이 이어진다는 문장을 LIGHT에 씁니다.

**C. 섬광 브리지**
- 앞 생성의 끝: `… she pulls the door open and bright light floods the lens. The final 6 frames are a pure white frame.`
- 다음 생성의 시작: `Extend video 1. Continue exactly from the white flash of the last frame. The white fades within the first 0.3 s, revealing [the next world], [the same direction of motion continuing].`
- 흰 화면은 8프레임(0.33초) 이하로, 섬광 소리는 편집에서 낮게. 막마다 같은 장치를 반복하면 형식이 됩니다.
- 화풍·장소가 크게 바뀌면 앞 영상을 확장하지 말고 **새 키프레임 + 캐릭터 시트**로 시작합니다. 앞 영상의 화풍이 글 지시를 이깁니다 [1개 영상].
- 두 번째 생성도 STYLE·CAST·POSITIVE LOCKS를 처음부터 다시 씁니다.

**D. 컷 길이로 세계 나누기**: 세계마다 평균 컷 길이를 다르게 하면 색 없이도 세계가 읽힙니다(꿈 3.1초 / 현실 7.6초 / 반전 12.5초 [1개 영상]). 생성 길이를 고를 때 참고합니다.

## 18. 15~30초로 길게 쓸 때

1. **생성 길이 = 타임라인 길이.** 30초를 생성하면 30초 기준 타임코드로 처음부터 씁니다. 15초용 프롬프트를 30초로 돌리자 컷 시점이 제멋대로였고, 30초 기준으로 쓴 프롬프트는 지정 시점의 ±0.3~0.6초 안에서 잘렸습니다 [1개 영상].
2. **편집 여유**: 생성 컷이 ±0.6초 흔들리므로 편집에서 쓸 구간은 컷 안쪽으로 0.5초씩 여유를 둡니다.
3. **드리프트 방지 4종**(크리에이터 문서): ① 기준 참조 하나를 모든 비트에서 같은 핸들로 부름 ② 비트가 시작될 때마다 렌즈를 다시 적음 ③ 대형이 바뀔 때마다 GEOMETRY를 다시 적음 ④ POSITIVE LOCKS 전체.
4. **언제 길게**: 끊기면 안 되는 시퀀스(후렴 안무, 세계 전환 몽타주, 멤버 소개). 감정 연기·대사는 10~15초 이하, 얼굴 교체·한 컷 수정은 4~6초(판정 C3).
5. Seedance 2.0은 15초까지라 넘으면 두 프롬프트로 나누고, 조각마다 0초 기준으로 다시 씁니다. 5인 좌우 잠금은 2.5만 지켰습니다 [1개 영상].

## 19. 최소 금지 원칙과 고쳐 쓰기 예

1. 금지는 **이미 나온 실패에만** 씁니다. 미리 걱정되는 것을 목록으로 늘어놓지 않습니다.
2. **원치 않는 개념어를 되풀이하지 않습니다.** 모델은 not보다 단어를 봅니다. "not a game, no CGI"를 여러 번 쓰자 오히려 게임처럼 나왔습니다 [1개 영상]. 금지문이 실패를 막지 못한 사례는 여럿입니다(칼 쥔 손, 실존 상표 글자, 화면에 들어온 드론) [반복 3].
3. **원하는 모습을 구체적으로** 먼저 씁니다. 예: "줄 없는 운동화" 대신 `plain all-white leather low-tops with smooth white side panels and a white sole`.
4. 모델이 참조나 동작에서 '보는' 것은 부정문으로 못 막습니다. 그 부분이 보이게 행동을 바꾸거나(팔을 들게 하자 칼 쥔 손 문제 해결) 참조를 바꿉니다.
5. 남기는 부정은 **그 줄 안에 짧게 하나**. 따로 모은 Negative 목록은 두지 않습니다("No negative prompt block, ever." — Shotcaller 원문).
6. 예외: `NO ON-SCREEN TEXT` 문단은 길게 유지합니다. 실패가 재발하면 그 실패만 콕 집은 한 문장을 더합니다(빨간 장갑이 나온 뒤 "absolutely not red gloves" 한 줄 추가 [1개 영상]).

**고쳐 쓰기 예 — 문이 포털처럼 빛난 실패**

원인은 금지가 빠져서라기보다 **긍정 단어**(`soft sky-blue light`, `ripples spread across the whole surface`)가 효과를 불렀기 때문이었습니다(I:MEAN 기록). 그래서 효과 이름을 나열하기보다 잔잔한 상태를 구체적으로 씁니다.

효과 개념어를 나열한 초안(피할 형태):
```
THE DOOR IS PRACTICAL LIQUID — CRITICAL: … NO swirling vortex. NO concentric glowing rings. NO halo or ring of light around the arm. NO light pouring from inside the door. NO energy beams, NO particles. …
```
고친 형태:
```
THE DOOR IS STILL BLACK WATER — CRITICAL: the door is real black water standing upright, calm and dark like a night pond; its only light is a thin emerald line along its edges. When the arm pushes through, the water parts around it, drips, and sends out small, irregular, dark ripples that fade within a second. The surface stays dark from the first frame to the last, and the arm and hand are lit only by that emerald edge line.
```
- 드래프트에서 고리가 **실제로 다시 나오면** 그때 마지막에 `Never concentric rings.` 한 문장만 더합니다.

## 20. 형용사 대신 숫자

| 무엇 | 형용사 대신 | 예문 |
|---|---|---|
| 화각 | wide / close | `18° (120 mm) close on her face` |
| 위치 | 왼쪽에 | `centered around x 30 %, feet near y 88 %, occupying 45 % of frame height` |
| 거리·이동 | 다가간다 | `pulling back at 3 km/h for about 50 metres`, `8 m → 4 m` |
| 크기 | 작은 | `a 20 cm knife, noticeably shorter than the forearm` |
| 키 | 키가 크다 | `she stands 171 cm to her 165 cm` |
| 색 비율 | 차가운 톤 | `about 60% black, 30% wardrobe colour, 10% icy blue` |
| 색값 | 회청색 | HEX 코드(`#5f6468`) — 이미지 모델에 특히 유효 |
| 색온도 | 따뜻한 빛 | `1900 K candlelight as the key … 7500 K cold moonlight` |
| 시간 | 갑자기 | `hard cut at exactly 5.0 s`, 변신 `0.4 s` |
| 박자 | 신나게 | `about 110 BPM, one beat = 0.545 s` + 마디 시작 시각 목록 |

[숫자로 쓰기 반복 6]

## 21. 대사

크리에이터 문서(Shotcaller)의 대사 체계를 우리 말로 옮긴 것입니다. 조이는 화자가 바뀌는 문제를 크게 줄였다고 말합니다 [말, 미검증].
1. 대본을 첫 CRITICAL 블록 `THE SCRIPT`에 줄 번호와 화자를 붙여 **원문 그대로** 적습니다. 말투 지시는 여기 넣지 않습니다.
2. 두 명 이상이면 `ONE MOUTH SPEAKS AT A TIME`을 넣습니다.
3. ACTION에서 대사 한 줄을 몸 하나에 묶고, 듣는 사람은 `says nothing in this beat` + 행동.
4. 같은 대사를 SCRIPT·ACTION·AUDIO에 **글자 하나 다르지 않게** 세 번 씁니다. 말투(크기·속도·높이·강조어·감정)는 AUDIO에만.
5. **단어 예산**: 영어 기준 초당 2.5~3단어, 15초에 25~30단어. 한국어는 음절 기준으로 따로 재 봅니다. 넘치면 프롬프트를 나누거나 대사를 줄입니다(사용자와 상의).
6. 생성 대사에 입 모양 메커니즘(입술을 어떻게 움직이라는 지시)을 쓰지 않습니다. 과장된 발음이 됩니다.
7. 생성 뒤 받아쓰기(Whisper)로 대사가 대본과 같은지 확인합니다(`ai-video-qa-credits` 검수표).

## 22. 립싱크

1. 립싱크할 구간을 **정수 초**로 자릅니다(7.25초가 아니라 7초·8초) [반복 2 + 크리에이터 문서].
2. 보컬만 분리합니다.
3. mp3가 아니라 **영상 파일(검은 화면 + 보컬)**로 만들어 첨부합니다.
4. 머리말 끝: `The vocal in video 1 runs the full [N] seconds and owns all timing.`
5. CRITICAL 두 개(아래)와 립싱크 보컬 오디오 줄(13절)을 씁니다. **가사·곡 제목은 쓰지 않습니다.**
6. 컷은 최소로, 끊을 때는 숨 쉬는 곳에서. 스트로브 조명은 얼굴에 약하게(입 닫힘이 안 보임).
7. 립싱크는 **핵심 3~4컷만** 보여 주고, 나머지 노래 컷은 확실히 가립니다(뒷모습·원경·마이크가 입 전체를 가리는 각도). 반쯤 가린 입은 둘 다 실패입니다 [반복 13, 판정 C10].

```
ONE MOUTH SINGS — CRITICAL: [handle] sings out loud to the vocal in video 1 from the first frame until about [3.5] s — every syllable formed on her lips in time with it; closed consonants land as a full visible lip seal; on the long final note her mouth holds one open shape, jaw steady, until the note ends; then her lips close. A singer delivering the line, never a performer mouthing along.
```
```
THE MOUTH STAYS READABLE — CRITICAL: her face stays turned toward the light and her mouth stays unobstructed in every frame; hands, hair and props pass beside her face, never in front of it.
```

## 23. 넘기기 전 점검표

- [ ] 머리말: 샷 수·총 길이·샷별 초 합계가 맞음, 컷 정책·속도 정책, `NO BGM`(또는 노래·보컬 줄)
- [ ] STYLE·NO ON-SCREEN TEXT 문단이 프로젝트 고정본과 글자까지 같음
- [ ] CRITICAL은 글자 금지 포함 4개 이하, 원하는 모습이 먼저
- [ ] 참조마다 역할 줄, 얼굴이 든 참조는 한 장에 얼굴 하나, 후보·폼보드 없음
- [ ] 본문에 이름·도구 이름·화면비·곡 제목·가사·다른 장면 언급 없음
- [ ] CAST 문구가 단어 고정표와 글자까지 같음, 얼굴 형용사·나이 단어 없음, 미결정 항목은 `as in image N`
- [ ] 2명 이상이면 좌표·좌우 잠금, 3명 이상이면 첫 와이드
- [ ] 첫 프레임이 이미 움직이는 중
- [ ] 카메라 움직임 하나, 숫자, 화각(°)
- [ ] 시간 표기가 컷 정책과 맞음(원테이크에 초 구간·순서 단어 없음)
- [ ] 보이는 사람마다 할 일, 듣는 사람 침묵 명시, 감정은 몸으로
- [ ] 빛마다 출처, 효과를 부르는 단어(glow, swirl, ripples across the surface) 없음
- [ ] 오디오 줄 고정본, 대사는 세 곳에서 글자 동일
- [ ] POSITIVE LOCKS 순서 사슬 + 피부 꼬리말
- [ ] 금지는 이미 나온 실패에만, 그 줄 안에 한 문장
- [ ] 수정이 쌓여 길어졌으면 생성 전에 압축(지시끼리 충돌 방지)
