# 용도별 템플릿

- 블록 작성법은 `prompt-standard.md`, 실패했을 때 고칠 문장은 `troubleshooting.md`에 있습니다.
- 모든 템플릿은 **견본**입니다. `[ ]`를 채우고, 쓰지 않는 블록은 지웁니다.
- 크레딧 견적·생성·검수는 `ai-video-qa-credits`가 맡습니다. 이 파일의 어떤 템플릿도 사용자 승인 없이 생성에 넣지 않습니다.

## 목차
- 공통 고정 문단 `{{STYLE}}` `{{NO_TEXT}}`
- T1. 대사 컷(2인, 원테이크)
- T2. 군무·안무 컷(여러 명, 노래 첨부, 박자 컷)
- T3. 세계 전환 컷(한 생성 안의 매치컷) + 두 생성 잇기·섬광 브리지
- T4. 단체 컷(5인 안팎, 첫 와이드로 자리 고정)
- T5. 감정 클로즈업(말 없음) + T5-S 노래 립싱크 클로즈업
- T6. Kling 3.0 짧은 문장(시작 프레임과 짝)
- T7. 키프레임(시작 프레임) 이미지 + 장소 플레이트·9칸 보드·위치 지도
- T8. 캐릭터 시트 이미지(3칸)
- T9. 부분 수정(영상·이미지 일부만 고치기)

---

## 공통 고정 문단

템플릿의 `{{STYLE}}`, `{{NO_TEXT}}` 자리에 아래 문단을 **글자 그대로** 넣습니다. 프로젝트가 다른 화풍을 정했다면 그 고정본을 넣습니다(`prompt-standard.md` 4절).

`{{STYLE}}` (영상용)
```
STYLE: photoreal live action, photographed on a real set with a real cinema camera on 35 mm motion-picture film — fine organic grain, soft halation, natural lens depth of field. Real people: skin with visible pores and fine peach fuzz, natural asymmetry, matte finish, gentle idealization only. Practical light only — every light comes from a source inside the scene. Real-time 24 fps with natural motion blur.
```
`{{STYLE_STILL}}` (이미지용) = 위 문단의 마지막 문장을 `A single still photograph.`로 바꾼 것.

`{{NO_TEXT}}`
```
NO ON-SCREEN TEXT — CRITICAL: no on-screen text of any kind anywhere in frame at any point — no captions, no subtitles, no burned-in dialogue or lyrics, no titles, no credits, no logos, no watermark, no timecode, no UI or social-media overlays, no Korean or Chinese characters. The frame stays clean of overlay graphics from the first frame to the last.
```

`{{SKIN_TAIL}}` (POSITIVE LOCKS 마지막 문장)
```
Skin reads true and matte, with fine natural pore texture and peach fuzz — natural, never plastic.
```

---

## T1. 대사 컷 (2인, 원테이크)

**언제**: 두 사람이 한 화면에 있고 한 사람(또는 둘)이 짧은 대사를 할 때. 6초 안팎.
**메모 양식**: 컷 ID / 상황 / 참조 image 1 = A 시트, image 2 = B 시트, image 3 = 시작 프레임, image 4 = 장소 / 생성 6초 원테이크 / 대사 원문과 화자

```
1 continuous shot. Total [6] seconds, no cuts, no transitions. Real-time 24 fps throughout — no slow motion, no speed ramp. The shot opens already in motion. NO BGM.

{{STYLE}}

{{NO_TEXT}}

THE SCRIPT — CRITICAL: these are the only words spoken in this take, exactly as written, in this order, each by its assigned speaker. Nothing added, paraphrased, reordered or skipped.
1. [handle B]: "[대사 1]"
2. [handle B]: "[대사 2]"
[handle A] says nothing at all.

ONE MOUTH SPEAKS AT A TIME — CRITICAL: only [handle B] forms words. [handle A] keeps her lips closed or gently parted for breathing; she reacts with her eyes and breath only.

THE LANGUAGE — CRITICAL: every spoken word is Korean, with natural native pronunciation, rhythm and intonation.

REFERENCES:
image 1 = approved character sheet of [handle A] — take her face only from the close-up panel on the right; take her outfit, hair fall and body proportions from the headless front and back panels; never reproduce a cropped or cut-off head; ignore the grey studio background. 100% match.
image 2 = approved character sheet of [handle B] — same reading rules as image 1. 100% match.
image 3 = start frame — open on this composition exactly, already in motion.
image 4 = [place] — STYLE REFERENCE ONLY, not a fixed keyframe: it controls geography, materials and light direction only; do not reproduce the frame 1:1.

CAST — HARD LOCK:
[handle A] (image 1): [hair]; [markers]; [wardrobe, one clause per garment]. [height] cm. 100% match to image 1.
[handle B] (image 2): [hair]; [markers]; [wardrobe]. [height] cm. 100% match to image 2.
THIS SCENE: [state — e.g. hair dry; she is still catching her breath].
Voice — [handle B]: [range], [texture], [pace habit].

GEOMETRY: [place]. [handle A] stands frame-left at about x [35] %; [handle B] stands frame-right at about x [62] %, [half a step nearer the camera]. [landmark] stays behind [handle A]; [landmark] stays behind [handle B]. Left and right never swap.
FIRST FRAME: already [mid-breath] — [what is happening at frame one].

[CAMERA]
Movement: [one movement — e.g. a slow 45-degree arc around the pair].
Speed: [very slow and constant; the move settles at about 4.3 s].
Framing: [starts as a medium two-shot; ends as a medium close-up of handle B], 50 mm (47°), eye level.
End: [hold on her face through the last beat].

ACTION: [One paragraph, no time ranges and no "then / next / finally" — join with as / while / until. Who does what; the listener's reaction with eyes and breath; which line is said while doing what.] At about [4.4] s [the one beat that must land on time].

LIGHT & COLOUR ([world]): [key light and its source]; [second light and its source]; about 60% [dominant], 30% [wardrobe colours], 10% [accent from its source].

AUDIO: environmental SFX and the scripted lines only — line 1 near [1.5–2.5] s, [soft and close]; line 2 near [2.8–4.0] s, [warm and teasing]; [ambience 1], [ambience 2]. No music. No subtitles.

POSITIVE LOCKS: one unbroken take from the first frame to the last. The action runs in this order: [A → line 1 → B → line 2 → C]. Two different people, each identical to her own sheet, never merging. [Markers that must stay visible]. Left and right never swap. Light direction and temperature stay the same throughout. {{SKIN_TAIL}}
```

- CRITICAL 4개(글자·대본·한 입·언어)로 상한이 찼습니다. 닮은 두 사람 구분 블록이 필요하면 언어 블록 대신 넣거나 대사를 다른 컷으로 나눕니다.
- 대사는 SCRIPT·ACTION·AUDIO에서 글자까지 같게. 말투는 AUDIO에만.
- 대사 길이 예산: 15초에 25~30단어(영어 기준). 넘치면 나눕니다.
- 중요한 대사 중에는 카메라를 고정하거나 아주 느리게.

## T2. 군무·안무 컷 (여러 명, 노래 첨부, 박자 컷)

**언제**: 후렴 군무처럼 여러 명이 노래에 맞춰 움직이는 시퀀스. Seedance 2.5 기준 15~30초(2.0은 15초까지).
**메모 양식**: 곡 구간(원곡 몇 초~몇 초), BPM, 마디 시작 시각 목록, 참조 image 1~N = 각자 시트(대형 순서), image N+1 = 블로킹 맵, audio 1 = 곡 조각
**기본 = 입 다묾.** 립싱크는 클로즈업을 따로 생성합니다(판정: 동작과 노래를 한 생성에 몰지 않음).

```
[N] shots. Total [30.00] seconds — shot 1 runs 0.00–[a] s, shot 2 [a]–[b] s, … shot N [x]–30.00 s. Hard cuts only, each landing exactly on its listed time. Real-time 24 fps; no slow motion. Audio 1 is the only sound.

{{STYLE}}

{{NO_TEXT}}

THE STAGING — CRITICAL: exactly [five] people perform. Base line, left to right as seen by the camera: [handle 1], [handle 2], [handle 3], [handle 4], [handle 5]. Formation changes happen only at the times written below.

NO SPEAKING — CRITICAL: nobody sings or mouths words in this take. Mouths stay closed or naturally parted for breathing; the eyes, hands and shoulders carry the performance.

[선택: 닮은 두 사람이 있으면 TWO DISTINCT … — CRITICAL 블록]

REFERENCES:
image 1–[5] = the approved character sheets of the [five] people, in this order: [handle 1] … [handle 5]. For each, take the face only from the close-up panel; take the outfit, hair fall and body proportions from the headless front and back panels; never reproduce a cropped head; ignore the grey background. 100% match to each sheet.
image [6] = overhead blocking guide — positions, spacing and facing only; never render its lines, dots, labels or colours.
audio 1 = the song — the sole and complete soundtrack; every cut and every hit lands on its beat.

CAST — HARD LOCK:
[handle 1] (image 1): [hair]; [markers]; [wardrobe]. [height] cm.
… (한 사람에 한 줄, 단어 고정표에서 복사)

GEOMETRY: the base line stands at about x [28 / 39 / 50 / 61 / 72] %, [0.8] m apart, feet near y [89] %, on [floor]. [Formation change 1 with time]. [Formation change 2 with time]. Nobody is ever hidden.
FIRST FRAME: already moving — [hair and fabric already in motion].

[CAMERA]
Shot 1: [size], [lens] mm ([°]), [one movement].
Shot 2: …
Group and full-body shots: camera at waist-to-hip height, slightly low, feet in frame.

ACTION (about [110] BPM, one beat = [0.545] s; bar downbeats [0.00, 2.20, 4.40, …]):
0.00–[a] s (SHOT 1): [named moves — e.g. a soft knee bounce; one palm drifts across the face].
[a] s HARD CUT. [a]–[b] s (SHOT 2): [named moves with their beat times].
…

LIGHT & COLOUR ([world]): [sources]; about 60% [ ], 30% [outfit colours], 10% [ ]. [Light cues tied to times, if any].

AUDIO: audio 1 is the sole and complete audio source — use it exactly as provided: no remix, no pitch or tempo change, no added music, effects or voices. No subtitles.

POSITIVE LOCKS: the routine runs in the written order and every cut and hit lands on its beat of audio 1. Exactly [five] people, each identical to her own sheet, never merging; the base-line order and the formation changes happen only where written. [Markers that must stay]. Hands have five fingers and carry the choreography. All light comes from [world sources]. {{SKIN_TAIL}}
```

**선택 블록 — 구간별 립싱크를 이 생성에 넣을 때** (`NO SPEAKING`과 바꿈, 가사는 쓰지 않음)
```
ONE MOUTH SINGS AT A TIME — CRITICAL: only the person whose part is playing in audio 1 moves her mouth, matched syllable by syllable to that vocal; every other mouth stays closed. [0.00–1.50] s [handle]; [1.50–8.60] s [handle]; … after [25.40] s backing vocals only, every mouth barely parted.
```

**선택 블록 — 군무가 아닌 단체 장면(대기실·리액션)**
```
EVERYONE ON THEIR OWN CLOCK — CRITICAL: this is not choreography. Each person moves at her own moment and pace; reactions ripple from one person to the next, never in unison.
```

- 안무는 "dance" 한 단어 대신 동작 이름을 박자와 함께. 느낌만 필요한 몽타주는 "K-pop" 한 단어 + 편집에서 재정렬하는 방법도 있습니다(6컷 중 2컷만 박자에 맞음 [1개 영상], 판정 C5).
- 정해진 포인트 안무를 정확히 옮기려면 동작 전송(실제 사람이 춘 영상을 참조로)이나 블렌더 대역 영상을 씁니다(7절 참조 줄).
- 편집에서 군무 컷은 2.8초 이하, 사이에 0.6초 눈·손 인서트를 넣으면 오류가 덜 보입니다 [1개 영상 실측].
- 노래 조각은 원곡을 무수정으로 잘라 씁니다. 생성 안 컷은 ±0.3~0.6초 흔들리므로 최종 박자 정렬은 편집에서 합니다.

## T3. 세계 전환 컷 (한 생성 안의 매치컷)

**언제**: 같은 사람이 같은 동작·같은 구도로 다른 세계로 넘어가는 순간. 8초 안팎 2샷.
**메모 양식**: 참조 image 1 = 세계 A 의상 시트, image 2 = 세계 B 의상 시트, image 3 = 샷 1 시작 프레임, image 4 = 세계 B 장소(STYLE ONLY)

```
2 shots. Total [8.0] seconds — shot 1 runs 0.0–[4.0] s, shot 2 runs [4.0]–[8.0] s. Exactly one HARD CUT, at [4.0] s: a match cut that changes only the world — same framing, same hand, same motion, same pose. Real-time 24 fps throughout; no dissolve, no flash, no morph. NO BGM.

{{STYLE}}

{{NO_TEXT}}

THE MATCH CUT — CRITICAL: at [4.0] s the frame cuts from [world A place] to [world B place]. Her [right hand on the lever], her shoulders, her position in frame, the camera position, the [50] mm lens and the [slow push-in] stay identical across the cut; only the room, the light and her clothes change. Same person, same moment, another life.

THE [DOOR] IS AN ORDINARY [DOOR] — CRITICAL: both [doors] are plain, real [doors] — painted surface, worn metal lever handle, real hinges. Only the light and the room behind them differ; each [door] stays ordinary with no light of its own.

REFERENCES:
image 1 = approved [world A] character sheet of [handle] — applies only to shot 1 (0.0–[4.0] s). Take her face only from the close-up panel; outfit and proportions from the headless panels; never reproduce a cropped head; ignore the grey background.
image 2 = approved [world B] character sheet of the same person — applies only to shot 2 ([4.0]–[8.0] s). Same reading rules as image 1.
image 3 = start frame of shot 1 — open on this composition exactly, already in motion.
image 4 = [world B place] — STYLE REFERENCE ONLY, not a fixed keyframe: geography, materials and light direction only.

CAST — HARD LOCK:
[handle]: [hair]; [markers that stay in both worlds]. [height] cm. 100% match to image 1 and image 2.
THIS SCENE — shot 1: [world A wardrobe]. Shot 2: [world B wardrobe].

GEOMETRY: [over-the-shoulder medium shot from behind her right shoulder; her hand at about x 62 %; the door fills the right half of the frame]; identical in both shots.
FIRST FRAME: [her hand is already reaching for the lever].

[CAMERA]
Movement: [slow push-in], continuing across the cut at the same speed.
Speed: [about 10 percent closer over the full 8 seconds, constant].
Framing: [medium over-the-shoulder], [50] mm (47°), eye level.
End: [her hand and the opening gap fill the right half of the frame].

ACTION:
0.0–[4.0] s (SHOT 1, [world A]): [she reaches the door, rests her hand on the lever and starts to press it down, holding her breath].
[4.0] s HARD CUT — match cut.
[4.0]–[8.0] s (SHOT 2, [world B]): [her hand completes the same press on a plain dark door; the door opens a few centimetres; she stops, lips parting slightly].

LIGHT & COLOUR:
Shot 1 ([world A]): [sources]; about 60% [ ], 30% [ ], 10% [ ].
Shot 2 ([world B]): [sources]; about [70]% [ ], [20]% [ ], 10% [ ].

AUDIO: Environmental SFX only. No music. No subtitles. SFX in order: [world A sounds]; from [3.5] s a faint [world B sound] begins under it; at [4.0] s the [world A] sound cuts out completely.

POSITIVE LOCKS: exactly one cut, at [4.0] s, and it is a match cut — the same hand, pose, framing, lens and push-in speed on both sides. The same person, identical to her sheets, [with her fixed hair marker] in both shots. [World A] clothes only before [4.0] s; [world B] clothes only after. Both [doors] stay ordinary. {{SKIN_TAIL}}
```

**변형 B — 두 생성을 이어 붙일 때**(장소·화풍이 크게 달라 한 생성에 넣기 어려울 때)
- 생성 1의 마지막 프레임(또는 잘 나온 각도의 캡처)을 생성 2의 시작 프레임으로 씁니다.
- 확장(Extend) 기능이면 머리말 바로 다음에 `prompt-standard.md` 17-B의 이어짐 문단을 넣고 FIRST FRAME 줄을 지웁니다.

**변형 C — 섬광 브리지**
- 생성 1 끝: `… she pulls the door open and bright light floods the lens. The final 6 frames are a pure white frame.`
- 생성 2 시작: `Extend video 1. Continue exactly from the white flash of the last frame. The white fades within the first 0.3 s, revealing [the next world], [her hand still on the lever].`
- 생성 2도 STYLE·CAST·POSITIVE LOCKS를 처음부터 다시 씁니다.
- 0크레딧 대안: 같은 레이아웃의 시작 프레임 2장(세계 A / 세계 B)으로 각각 짧은 영상을 만들고 편집에서 자르는 방법이 먼저입니다(무료 모델로 가능할 때).

## T4. 단체 컷 (5인 안팎, 첫 와이드로 자리 고정)

**언제**: 3명 이상이 함께 움직이거나 정렬할 때. 6초 안팎.
**메모 양식**: 대형 순서(관객 기준 왼쪽부터), 참조 image 1~5 = 시트(대형 순서), image 6 = 시작 프레임, image 7 = 블로킹 맵. 편집에서는 첫 와이드를 버리고 둘째 샷만 씁니다.

```
2 shots. Total [6.0] seconds — shot 1 runs 0.0–1.5 s (wide establish that anchors positions), shot 2 runs 1.5–6.0 s. Exactly one HARD CUT, at 1.5 s. Real-time 24 fps throughout. NO BGM.

{{STYLE}}

{{NO_TEXT}}

THE STAGING — CRITICAL: exactly [five] people. Left to right as seen by the camera: [handle 1], [handle 2], [handle 3], [handle 4], [handle 5]. This order holds in both shots; left and right always refer to the opening wide. [Crew stay in the background, small and soft.]

[선택: 닮은 두 사람 구분 블록 / 화면 밖 목소리 한 줄이면 THE SCRIPT]

REFERENCES:
image 1–5 = the approved character sheets in staging order: [handle 1] … [handle 5]. For each, take the face only from the close-up panel; outfit and proportions from the headless panels; never reproduce a cropped head; ignore the grey background. 100% match to each sheet.
image 6 = start frame — [the five scattered at different depths]; open on this composition, already in motion.
image 7 = overhead blocking guide — positions and facing only; never render its lines, dots or labels.

CAST — HARD LOCK:
(한 사람에 한 줄, 단어 고정표에서 복사)
THIS SCENE: [shared state — e.g. all five wear one in-ear monitor; hair dry].

GEOMETRY: [place]. In shot 2 they end in one line at [landmark], at about x [29 / 40 / 50 / 60 / 71] %, feet near y [90] %, each filling about [40] % of the frame height. One landmark stays behind each person: [landmark 1] … [landmark 5].
FIRST FRAME: already moving — [what they are doing].

[CAMERA]
Shot 1: locked-off wide, 24 mm (84°), all five fully visible.
Shot 2 — Movement: [reverse tracking in front of the group as they walk].
Speed: [their walking pace, easing to a stop with them].
Framing: full shot of all five, head to toe, 28 mm (75°), eye level.
End: [they stop in one line facing the camera]; hold.

ACTION:
0.0–1.5 s (SHOT 1): [the five stand scattered; at 1.2 s all five do one shared small action].
1.5 s HARD CUT.
1.5–6.0 s (SHOT 2): [they gather into the staging order and walk together toward the camera, stop, chins level, breathing steady].

LIGHT & COLOUR ([world]): [sources]; about 60% [ ], 30% [the five outfit colours], 10% [ ].

AUDIO: Environmental SFX only. No music. No subtitles. [footsteps on concrete, distant crowd].

POSITIVE LOCKS: one hard cut at 1.5 s; shot 2 is one unbroken tracking move. Exactly [five] people, each identical to her own sheet, never merging; the staging order never changes. Eyes stay level and natural throughout. {{SKIN_TAIL}}
```

- 5인 풀샷은 얼굴 폭이 80~110px로 작아집니다. 얼굴 확인이 필요한 순간은 2~3인 미디엄을 따로 만들고, 풀샷은 표식(머리 실루엣·옷 색)으로 식별합니다.
- 좌우 잠금은 Seedance 2.5가 지켰고 2.0은 바꿔 놓았습니다 [1개 영상] → 5인 컷은 2.5.
- 자리가 계속 틀리면 위치 지도(T7-d)나 블렌더 대역 영상을 더합니다.

## T5. 감정 클로즈업 (말 없음)

**언제**: 한 사람의 감정 정점. 4~6초, 아주 느린 카메라. 동작이 큰 컷과 분리해서 만듭니다.
**메모 양식**: 감정의 이유(why) 한 줄, 시선 대상, 참조 image 1 = 시트, image 2 = 시작 프레임

```
1 continuous shot. Total [4] seconds, no cuts, no transitions. Real-time 24 fps throughout — no slow motion, no speed ramp. The shot opens already in motion. NO BGM.

{{STYLE}}

{{NO_TEXT}}

NO SPEAKING — CRITICAL: nobody speaks or sings in this take. Her lips stay closed or gently parted for breathing; the eyes, the jaw and the breath carry the moment.

REFERENCES:
image 1 = approved character sheet of [handle] — take her face only from the close-up panel on the right; take her outfit and hair fall from the headless panels; never reproduce a cropped head; ignore the grey background. 100% match.
image 2 = start frame — open on this composition exactly, already in motion.

CAST — HARD LOCK:
[handle] (image 1): [hair]; [markers]; [wardrobe visible in a close-up]. 100% match to image 1.
THIS SCENE: [state — e.g. eyes wet but no tears fall; loose strands lifted by moving air].

GEOMETRY: close-up, her face at frame centre, eyes on the upper third line, [chin slightly lowered].
FIRST FRAME: already [breathing out slowly, eyes lowered].

[CAMERA]
Movement: very slow push-in.
Speed: about [8] percent closer over the full [4] seconds, constant.
Framing: close-up, 85 mm (29°) [or extreme close-up, 135 mm (18°)], eye level.
End: her eyes and mouth; hold.

ACTION: [One clause of situation and why — e.g. she has just recognised a place she has never been]. [Body reactions in order, joined with as / while — e.g. her lower lip trembles once as she swallows, her eyes lift slowly to the window and hold there, a slow breath leaves through her nose]; then a three-second stillness in which only her eyes move. She looks at [target], never into the lens.

LIGHT & COLOUR ([world]): [soft key from a source in the room]; [rim light and its source]; about 60% [ ], 30% [ ], 10% [ ].

AUDIO: Environmental SFX only — [her slow breath, the room's low hum]. No music. No subtitles.

POSITIVE LOCKS: one unbroken take in real time. The action runs in this order: [eyes lowered → the swallow → eyes lift → stillness]. Her face stays identical to image 1; [hair marker] exactly as in image 1. {{SKIN_TAIL}}
```

- 감정 단어 대신 몸의 반응 표는 `prompt-standard.md` 11절. 절제된 놀람은 `brows lift slightly, eyes widen a little, lips part`.
- 감정 클로즈업 문법 근거: `ECU, 135mm, very slow push-in` + 미세 동작 + `three-second pause` [1개 영상], 상황 맥락 + 몸의 반응 + 이유 [1개 영상].
- 동작과 표정을 한 생성에 몰지 않습니다. 이 컷은 얼굴만.

### T5-S. 노래 립싱크 클로즈업

T5와 같고 아래만 바꿉니다. 보컬은 정수 초로 잘라 검은 화면 영상으로 첨부합니다(`prompt-standard.md` 22절).
- 머리말 끝: `The vocal in video 1 runs the full [4] seconds and owns all timing.` (`NO BGM` 대신)
- `NO SPEAKING` 대신 `ONE MOUTH SINGS — CRITICAL` + `THE MOUTH STAYS READABLE — CRITICAL`(22절 문장)
- REFERENCES에 `video 1 = the vocal — timing and lip shapes only; its picture is never reproduced.`
- AUDIO: `AUDIO: the vocal in video 1 is the sole and complete audio source — use it exactly as provided: no remix, no pitch or tempo change, no added music, effects or voices. No subtitles.`
- 립싱크는 실시간이어야 합니다. 느림은 팔 동작 같은 몸으로 보여 줍니다. 가사·곡 제목은 쓰지 않습니다.

## T6. Kling 3.0 짧은 문장 (시작 프레임과 짝)

**언제**: 무료·저가 모드로 4~10초 컷을 많이 만들 때. 얼굴·옷·장소는 **시작 프레임 이미지**(T7)가 정하고, 영상 문장은 짧게 씁니다.
**형식**: 카메라 1문장 + 동작 1~2문장 + 고정 꼬리.

```
[Camera move with amount and duration — e.g. Slow dolly push-in, about 6 percent closer over 5 seconds, camera at waist height, level.] [Action in 1–2 sentences, tied to a moment — e.g. She stops drying the cup, lifts her head and looks toward the glass door.] Her lips stay closed. Same face, hair and outfit as the start frame; nobody else appears. Real-time, natural motion blur, 35 mm film look. No on-screen text.
```

- **외모 단어를 쓰지 않습니다.** 얼굴·옷은 시작 프레임과 엘리먼트(등록 인물)가 맡습니다. 글이 참조와 싸우면 글이 이깁니다.
- 공식 카메라 용어(Push in, Pull back, Orbit, Pan, Tilt)를 맨 앞에. 한 컷에 움직임 하나.
- 카메라가 멈추는 지점은 동작의 순간에 묶습니다: `stops on her eyes just as she recognises herself` [1개 영상].
- 15초까지 되지만 12초 이하가 결과가 좋았습니다 [1개 영상]. 이미지→영상은 짧은 프롬프트가 낫다는 말도 있습니다 [1개 영상].
- 네이티브 소리를 쓰지 않을 때는 끕니다. 켤 때는 `NO TALKING, NO LIPSYNC`를 씁니다(시키지 않은 말소리 사례).
- 시작 프레임의 눈이 감겨 있거나 아래를 보면, 눈을 뜨는 순간 얼굴이 새로 그려질 수 있습니다. 시작 프레임을 이미 렌즈 쪽을 반쯤 본 그림으로 뽑습니다(I:MEAN 검수 기록).

## T7. 키프레임(시작 프레임) 이미지

**언제**: 영상의 첫 프레임으로 쓸 정지 이미지(Nano Banana Pro, GPT Image 등). 얼굴·자리·소품 위치가 핵심인 컷.
**순서의 이유**: Nano Banana Pro는 앞부분을 가장 세게 읽습니다 → 구도·카메라·빛을 앞에.

```
SHOT: [shot size and place], seen from [camera position], [lens] mm ([°]), camera at [height], [level / slight low angle]. [Where each person stands in frame — x %, depth]; [what fills the rest of the frame].

{{STYLE_STILL}}

{{NO_TEXT}}

REFERENCES:
image 1 = approved character sheet of [handle] — take her face only from the close-up panel on the right; take her outfit, hair fall and body proportions from the headless front and back panels; never reproduce a cropped or cut-off head; ignore the grey studio background. 100% match.
image 2 = [place] — STYLE REFERENCE ONLY, not a fixed keyframe: geography, materials and light direction only; do not reproduce the frame 1:1.
image 3 = layout render — camera position, height, lens and where she stands only; never copy its grey untextured look or its mannequin.

CAST — HARD LOCK:
[handle] (image 1): [hair]; [markers]; [wardrobe]. [height] cm. 100% match to image 1.
THIS SCENE: [state; what is in her hands].

SET: [materials, wear, props the scene needs; text on objects described as too small and soft to read].

LIGHT & COLOUR ([world]): [sources]; about 60% [ ], 30% [ ], 10% [ ].

POSITIVE LOCKS: one person only, identical to her sheet, [hair marker]; [the door stays an ordinary closed door]. {{SKIN_TAIL}}
```

- 영상이 첫 프레임부터 움직이도록, 동작의 **중간** 순간을 그립니다(멈춘 포즈 대신).
- 같은 장소에서 다음 컷이 필요하면 새 키프레임을 만들기보다 잘 나온 영상 화면을 캡처해 씁니다(캡처는 시트와 대조 뒤).

**T7-b. 장소 플레이트(사람 없는 배경)**
```
SHOT: [time of day, shot size, camera position and height, lens], [mood in plain visible terms].

{{NO_TEXT}}

WORLD: [architecture, materials, wear, the props that belong here], exactly as in the references.

LIGHT AND AIR: [where the light comes from, its quality and temperature, where it falls off]; air gets slightly denser with distance; vapour only where something in frame gives it off.

CAPTURE: [the fixed photographic finish of the project]. A real photographic frame, no CGI look, no glossy sheen. No people anywhere in the frame. Leave clear floor space at [x % – y %] for the people added later.
```
- 사람·글자를 넣지 않고 여백을 남깁니다(크리에이터 문서). 같은 장소의 다른 각도는 **가장 넓은 마스터 컷을 먼저 승인**하고 그 그림을 첨부해 만들며, 반대 각도는 빛 방향을 다시 씁니다(복사하지 않음).
- Seedream 계열은 짧은 브리프처럼 읽고 지시끼리 더 세게 충돌합니다 → 서로 당기는 문장을 지우고 색은 HEX 코드로.

**T7-c. 9칸 스토리보드(3컷 이상 시퀀스, 영상 전에 구도 승인용)** — 원리는 [1개 영상], 문장은 우리 견본(미시험)
```
A 3×3 storyboard grid of nine frames in one image, read left to right and top to bottom, thin white gutters between frames. Each frame is one shot of the sequence below, in order. Keep the same people, outfits, place and light in every frame; vary only shot size, camera position and action. No text, no numbers, no labels, no arrows anywhere in the image.
Frame 1: [shot size, lens, who, action].
…
Frame 9: [ ].
```
- 칸 속 얼굴은 승인 얼굴이 아니므로 영상에는 **구도 참조로만** 넣습니다(REFERENCES의 '9칸 스토리보드' 줄).

**T7-d. 위치 지도(LOCATION SCHEME, 고정물·자리가 순간이동할 때)**
```
Put the [five] standing markers into image 1 where the circles are located and create a "LOCATION SCHEME" — a grey top-down layout with each position marked.
```

**T7-e. 글자가 꼭 필요한 소품**(편집 합성이 불가능할 때만)
```
The [book cover] carries exactly two pieces of physical lettering: "[WORD]" spelled [W-O-R-D] in [colour, material] across the [top third], and [ … ]. No other words, letters, numbers or marks appear anywhere.
```
- 한글은 생성하지 않습니다(오자 사례). 실물 글자 이미지를 참조로 넣거나 편집에서 넣고, 결과는 반드시 확대해서 봅니다.

## T8. 캐릭터 시트 이미지 (3칸)

**언제**: 의상 기준 그림(단독 전신 1장)이 승인된 뒤. 기준 그림 없이 시트를 만들지 않습니다.
**경계**: 시트 규격과 정식 문구의 **정본은 `idol-character-bible`**에 있습니다(언제·왜 만드는지, 얼굴 칸을 승인 얼굴 픽셀로 바꾸는 법, 10장 시험 포함). 아래는 그 규격을 따르는 **조립 예시**이고, 두 곳이 다르면 그쪽을 따릅니다.

**짧은 버전**(기준 그림이 디테일을 다 들고 있을 때) [1개 영상]
```
3 panel sheet of woman front and back and face
```

**정식 버전**
```
A three-panel character reference sheet composed as one horizontal frame, three vertical panels side by side with thin clean white separation lines, the same woman and the same outfit rendered identically in all three panels. No text, no labels and no numbering anywhere in the image.

The first attached image is the outfit reference: it governs every garment, the footwear, the fit and the body proportions in all three panels. The second attached image is the face reference: it governs the face only, and only in the right panel.

The woman: [build], [height] cm, natural proportions. [Hair — fixed words]. [Markers — fixed words]. Dry hair, dry clothes.
Outfit: [one clause per garment, top to bottom, including shoes — describe what IS there, e.g. plain all-white leather low-tops with white laces and a white sole].

LEFT PANEL — full body front view, no head, no neck and no hair. The body faces the camera dead-on from the shoulders down to the shoes, shoulders and hips square and level, arms relaxed at the sides, feet parallel and pointing straight at the camera. [Neckline A: the collar holds its own shape and its opening is an empty dark hollow / Neckline B: the neck ends in a clean, level cut just above the neckline]. Nothing rises above the shoulder line. The panel keeps full headroom so the figure sits at the same scale as a normal full-body portrait.

CENTER PANEL — full body rear view, head attached, seen dead-on from directly behind, shoulders and hips square, feet parallel. [How the hair falls down the back].

RIGHT PANEL — tight chest-up face, from just above the crown to the collarbones, the face filling the panel. The head is dead-on to the camera and level, eyes into the lens, neutral expression, lips closed and relaxed. [The neckline enters at the bottom of the frame].

Skin renders at its true natural tone, identical across the face, neck and hands in every panel.

The background is one flat 18% neutral grey field, the same value in every corner of every panel — no gradient, no floor, no wall, no horizon. Flat shadowless light from the front, both sides of the body equally bright, no cast shadow and no contact shadow anywhere. Real fabric weave, real hair strands, matte natural skin texture. Even sharpness across the whole frame.
```
- 18% 회색 무지 배경 + 그림자 없는 평평한 빛 [반복 10], 얼굴은 오른쪽 칸 하나에만 [반복 12]. 흰 배경은 얼굴 가장자리가 날아가 '붙여 넣은 플라스틱 얼굴'이 됩니다.
- 머리 없는 칸: 옷깃·후드·라운드넥 = A형(빈 옷깃), 끈·원숄더·넓은 목선 = B형(깨끗한 절단). 흐림·페이드·잔상이 남지 않게 구체적으로 씁니다.
- 모든 칸은 정면·정후면. 3/4로 돌리지 않습니다. 피부톤 일치 문장은 필수(뒷면 칸이 어두워지기 쉬움).
- 승인 얼굴이 있으면 생성된 오른쪽 칸 얼굴은 임시입니다 → 승인 픽셀로 교체(`idol-character-bible`).
- 실존 인물 사진을 얼굴 참조로 넣지 않습니다.

## T9. 부분 수정 (영상·이미지 일부만 고치기)

**언제**: 컷 대부분은 좋고 **얼굴이 아닌** 작은 부분(소품, 배경 잡물, 옷 색, 문 표면)만 틀렸을 때. 영상은 4~8초 구간으로 짧게 [반복 2].
**쓰지 않을 때**: 얼굴 정체성, 몸 전체 자세, 카메라 움직임 → 부분 수정으로 거의 안 바뀝니다. 재생성합니다(I:MEAN 기록: 부분 수정 뒤에도 얼굴 유사도가 그대로).

**영상 부분 수정**(Draw to video, video_edit, Kling O1 Edit 등) — 바꿀 곳을 첫 프레임에 칠하고 **"동사 + 대상 + 목표 상태" 한 줄** [반복 2]
```
Remove the [extra ring on her left hand].
```
```
Change the [gold leaf embroidery] to [silver leaf embroidery]; keep everything else unchanged.
```
```
Make the [door surface] calm, dark water with small irregular ripples that fade within a second; keep her arm, her hand and the light unchanged.
```
- 카메라·조명 묘사를 붙이지 않습니다(원본이 이미 들고 있음).
- 결과에서 **칠하지 않은 곳까지 바뀌지 않았는지** 원본과 겹쳐 봅니다(칠하지 않은 바지까지 바뀐 사례 [1개 영상]). 글자는 부분 수정에서도 뭉개집니다.
- 정지·중복·누락 프레임이 섞일 수 있어 검수가 필요합니다(`ai-video-qa-credits`).

**이미지 부분 수정**(Target / Change / Protected 형식)
```
Target: [the sneakers on the woman in image 1].
Change: [plain all-white leather low-tops with smooth white side panels, white laces and a white sole].
Protected: her face, hair, hands, the rest of the outfit, the pose, the background and the light stay exactly as in image 1.
```
- **한 번에 한 가지만**(옷 → 머리 → 자세 → 배경 → 소품 순서). 여러 개를 한 번에 바꾸면 얼굴까지 흔들립니다 [1개 영상].
- 바꾼 결과를 다음 수정의 참조로 이어 쓸 때도 매번 "바꿀 것 + 지킬 것"을 함께 씁니다.
