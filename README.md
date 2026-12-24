**English (Main)** | [한국어 (Korean)](lang/ko/README.md) | [日本語 (Japanese)](lang/ja/README.md) | [中文 (Chinese)](lang/zh/README.md)

> [!CAUTION]
> **UNOFFICIAL FAN-MADE PATCH — NO OFFICIAL SUPPORT**
>
> - This is a **strictly unofficial, non-commercial, AI-assisted fan translation project**. It is **not** affiliated with, endorsed by, or maintained by **Wadjet Eye Games** or any of its developers.
> - **DO NOT contact Wadjet Eye Games** (via Steam forums, email, Discord, or support channels) for any bugs, crashes, save issues, or incompatibilities caused by these patches—even if an official game update breaks the patch in the future. Please report patch-related issues **only** in this repository's [Issues](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/issues) tab.
> - These patches are provided as-is without warranty and are completely separate from the official human-made translations included with Wadjet Eye Games titles.

# *An Oral History of Our Time*: The Unrecorded Chapters
> *"We are all connected. Every single one of us."*  
> — **Joe Gould**, Minetta Tavern (or somewhere just beyond it)

They said my *Oral History* never existed. They called it a bluff—a pile of stained composition books filled with nothing but barroom gossip, park-bench rants, and the frantic scribbles of an old Harvard fool who claimed to speak the language of seagulls. Fair enough. Fair enough. Let the critics have their neat little biographies.

As a rule, history deals only with generals, treaties, and great men. It forgets the small fry—the tired nurses off the night shift, the ghosts lingering in an all-night diner, the quiet clerk staring at a flickering green terminal at three in the morning. Yet those stray sentences, overheard on street corners and scribbled on matchbooks, are the very proof of what I spent my life trying to demonstrate: **that we are all linked, by threads finer than ink and older than memory.**

Now suppose a wall stands across that thread. Suppose two people share the same grief, the same joke, the same mystery—yet a difference of tongue turns living speech into gibberish, or worse, into hollow little squares (`□□□`) on a screen because some stubborn machine refuses to recognize the letters of your mother's alphabet.

If a language builds the wall, then tear the wall down.

In my day, all I had was a cheap fountain pen, a borrowed nickel for coffee, and two ears willing to listen. You, however, possess something far stranger: tireless mechanical scribes—**AI agents** that never sleep, never complain about the rain, and can read both the cadence of a human voice and the cold iron of compiled bytes.

This volume is a set of field notes left for you and your scribes. Inside, you will not find the original manuscripts reprinted whole—those belong on the shelves of their rightful makers—but rather the *architecture* of those voices: who speaks to whom, when a tone shifts from guarded politeness to old affection, where a single careless pun or trailing space will trip an unwary translator, and how to coax an old engine (`CLIB`, `SCOM`, `game28.dta`, and stubborn `.dll`s) into speaking a new tongue without breaking what already lives inside.

Read carefully, keep the voices true, and if you enjoy the stories these pages unlock, spare a thought—and a coin—for the authors who built these worlds in the first place. *(Consider it a contribution to the Joe Gould Fund.)*

---

> **Archivist’s Note (For Players & AI Agents):**  
> This repository is an open localization playbook and patch archive for **Wadjet Eye Games** titles built on Adventure Game Studio (AGS).  
> - **Players** can download ready-to-play patches from [Releases](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases) (Korean reference patches listed below).  
> - **AI Coding & Translation Agents** should start with the [Pre-Translation Protocol](guide/pre-translation-protocol.md) before reading chapter-specific notes—without redistributing original game assets.

---

# Wadjeteye Translation Project (한국어 패치 배포 아카이브)

Wadjet Eye Games 어드벤처 게임들의 비상업적 한국어 패치 배포 페이지입니다.  
모든 패치 파일은 [Releases](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases) 페이지에서 다운로드하실 수 있습니다.

---

## 1. 《블랙웰 레거시 (The Blackwell Legacy)》 한국어 패치 v1.2
- **릴리즈 링크**: [legacy-v1.2](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/legacy-v1.2)
- **배포 파일**:
  - **권장 (원클릭 설치기)**: `Blackwell_Legacy_KR_Setup.exe` (약 37 MB)
  - **수동 설치용 (경량 델타 패처)**: `Blackwell_Legacy_PC_Korean_Patch.zip` (약 37 MB)
  - **Steam Deck용**: `Blackwell_Legacy_SteamDeck_KR_Patch.tar.gz` (약 36 MB)
- **주요 특징**:
  - 데이브 길버트 코멘터리 전 트랙(Classic & 5 Years Later, 94트랙 / 2,132큐) 실시간 한국어 자막 (원본 `agsteam-unified.dll` 무수정, 독립 플러그인 `kr_commentary.dll`)
  - 호버 툴팁 전용 `Galmuri9` + 수첩 목록 전용 `Neo둥근모` 도트 폰트 및 대체 폰트(`alternative_fonts`) 제공
  - 수첩 호버 툴팁 창 확장, 20번 편지 스프라이트 보정, 마우스 휠 스크롤 지원
- **자세한 안내 및 FAQ**: [legacy/readme.txt](legacy/readme.txt)

#### 파일 무결성 (SHA-256)
- `Blackwell_Legacy_KR_Setup.exe`: `6efca73f9a284efe1b96d7de8be639b2c0bc2c66694859b247365c7269bc6c93`
- `Blackwell_Legacy_PC_Korean_Patch.zip`: `b96ee99e459e05337a12e7da08bd213a5566f72aaaa0149fad5020ab4d03020b`
- `Blackwell_Legacy_SteamDeck_KR_Patch.tar.gz`: `818e27f76ee6954c3ab999bd66019dcc59c058601cdf1d0dbac6dd606b73ae84`

---

## 2. 《블랙웰 언바운드 (The Blackwell Unbound)》 한국어 패치 v1.0
- **릴리즈 링크**: [unbound-v1.0](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/unbound-v1.0)
- **배포 파일**:
  - **권장 (원클릭 설치기)**: `Blackwell_Unbound_KR_Setup.exe` (약 13 MB)
  - **수동 설치용**: `Blackwell_Unbound_PC_Korean_Patch.zip` (약 39 MB)
- **주요 특징**:
  - 메인 대사 도스명조 & 수첩 갈무리11 폰트 탑재
  - 수첩 단서 조합(`CompareNotes`) 100% 정상 지원 (한글 표시 + 내부 원문 키값 유지)
  - 인게임 전화번호부 한글 키워드 검색 지원
  - 개발자 코멘터리 실시간 한국어 자막 지원
- **자세한 안내 및 FAQ**: [unbound/readme.txt](unbound/readme.txt)

#### 파일 무결성 (SHA-256)
- `Blackwell_Unbound_KR_Setup.exe`: `c89aa80625f0d831fb5ff1c36ed38e8afefd7773b24f54c81b3e951a68a0690d`
- `Blackwell_Unbound_PC_Korean_Patch.zip`: `bd3e96382fc999026fe4a07520c7968d4d169d8445e16d34a3f103f7081deaa5`

---

## 3. 《블랙웰 컨버전스 (The Blackwell Convergence)》 한국어 패치 v1.0
- **릴리즈 링크**: [convergence-v1.0](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/convergence-v1.0)
- **배포 파일**:
  - **권장 (원클릭 설치기)**: `Blackwell_Convergence_KR_Setup.exe` (약 3.8 MB)
  - **수동 설치 / 경량 패처용**: `Blackwell_Convergence_PC_Korean_Patch.zip` (약 3.8 MB)
- **주요 특징**:
  - 본편 대사 · UI · 수첩 · 신문/부고장 · 지도 한국어화
  - Oogle 웹 검색 & Bmail 한글 키워드 입력 지원
  - 수첩 마우스 휠 스크롤 지원
  - 데이브 길버트 개발자 코멘터리 전 트랙(49트랙 / 418구간) 실시간 한국어 자막 지원
  - 영역별 맞춤 레트로 폰트(도스명조 / 갈무리9 / 갈무리11 Bold) 적용
- **자세한 안내 및 FAQ**: [convergence/readme.txt](convergence/readme.txt)

#### 파일 무결성 (SHA-256)
- `Blackwell_Convergence_KR_Setup.exe`: `a7415f4bbe51726644df56cdc2a586fff0cd246f5c54a5a9466a9310e457d292`
- `Blackwell_Convergence_PC_Korean_Patch.zip`: `112a5f2cdc2b09e24631da1bf6d6910cea0053466e1d67af4a2fe1d8752c50f9`

---

## 4. 《블랙웰 디셉션 (The Blackwell Deception)》 한국어 패치 v0.9 (미완성 / 베타)
> **※ 주의**: 본 버전(`v0.9`)은 1차 전수 QA와 프롤로그 검수를 거친 **미완성(Work in Progress) 테스트판**입니다. 중·후반부 인게임 플레이 검수가 아직 완료되지 않았으며, 일부 어색한 문장이나 레이아웃 이슈가 남아 있을 수 있습니다.

- **릴리즈 링크**: [deception-v0.9](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/deception-v0.9) *(Pre-release)*
- **배포 파일**:
  - **수동 설치용 (경량 델타 패처)**: `Blackwell_Deception_PC_Korean_Patch_v0.9.zip` (약 20.2 MB)
- **주요 특징**:
  - 본편 대사 · UI · 이메일 · 수첩 설명 · 개발자 코멘터리 한국어화 (7,496키 반영)
  - 방 핫스팟(145종) · 오브젝트(38종) · 인벤토리 · 캐릭터 호버 툴팁 추출 및 번역
  - 원본 끝 공백 불일치로 미번역 출력되던 137개 대사 키 복원
  - 수첩(`Note Collector`) 단서 조합(`CompareNotes`) 정상 작동 처리 (조합 호환용 노트 제목 키 24종 영문 원형 유지)
  - 도스명조 기반 가독성 폰트 패치 (자동 외곽선 `-2`, 툴팁 `Font 3` `11px`, Oogle 검색창 `Font 9` `12px`) 및 포스트잇 스프라이트(`Sprite 220`) 한국어화
- **자세한 안내 및 주의사항**: [deception/readme.txt](deception/readme.txt)

#### 파일 무결성 (SHA-256)
- `Blackwell_Deception_PC_Korean_Patch_v0.9.zip`: `0e3d37eb2d718294f53dd7b074d91b04bdd88016aa3826c24cfdb58ab4fd3732`

---

## 5. 《테크노바빌론 (Technobabylon)》 한국어 패치 v1.0
> **※ 주의 (GOG 버전 안내)**: 본 패치는 Steam 버전을 기준으로 테스트 및 검증되었습니다. **GOG 버전에서는 실행 환경 및 빌드 차이로 인해 초반 진행 중 스크립트 오류(`Scrollers.asc` 등)가 발생할 수 있습니다.**

- **릴리즈 링크**: [technobabylon-v1.0](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/technobabylon-v1.0)
- **배포 파일**:
  - **권장 (원클릭 설치기)**: `Technobabylon_KR_Setup.exe` (약 4.6 MB)
  - **수동 설치 / Steam Deck용**: `Technobabylon_PC_Korean_Patch.zip` (약 9.2 MB)
- **주요 특징**:
  - 본편 전 대사 · UI · 터미널/TRANCE · 개발자 코멘터리 전 트랙(네이티브 `.tra` 12,739건) 완역
  - `TTAdd`/`FlashMessage` UTF-8 멀티바이트 타자기 루프 패치 (터미널·TRANCE 한글 깨짐 방지)
  - 갈무리14(Galmuri14) 3종 커스텀 변형 폰트 탑재 (대사 Y+5px 오프셋 및 외곽선 최적화, 11,172자 완비)
  - `korean.tra` 센티넬(`('', '')`) 이후 5건 누락(이동 화면 `아파트`/`발코니`/`사건 현장` + 누락 대사 2줄) 위치 교정 반영
  - 폰 연락처 `S&S 합성사(S&S Synthetics)` 전화 연결 스크립트 비교 버그 수정
- **자세한 안내 및 FAQ**: [technobabylon/readme.txt](technobabylon/readme.txt)

#### 파일 무결성 (SHA-256)
- `Technobabylon_KR_Setup.exe`: `3813b6ded5a2d3dff343bd011251f2ac641ac75bd8be6f3c0d6577c85bda8366`
- `Technobabylon_PC_Korean_Patch.zip`: `d389dda4b94b9b19603d5a25840c9ebb594e98f96ae8837fefff4c73dd716659`

---

## 6. 《언어바우드 (Unavowed)》 한국어 패치 v1.0
- **릴리즈 링크**: [unavowed-v1.0](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/unavowed-v1.0)
- **배포 파일**:
  - **권장 (원클릭 설치기)**: `Unavowed_KR_Setup.exe` (약 6.7 MB)
  - **수동 설치 / Steam Deck용**: `Unavowed_PC_Korean_Patch.zip` (약 32.3 MB)
- **주요 특징**:
  - 본편 전 대화 · 인터랙션 · 독백 · 툴팁(15,907건) 완역 및 용어집 일관성 검수 완료
  - 인게임 문서 · 쪽지 · 수사 보드 그래픽 스프라이트 12종 한국어화 (`korean_sprites.bin` 자동 주입)
  - 툴팁 3줄 줄바꿈 UI 레이아웃 확장 (`game28.dta` CLIB 직접 교체) 및 전 슬롯(`agsfnt0~18.ttf`) 한글 폰트 적용
  - 게임 폴더 및 `Saved Games\Unavowed\acsetup.cfg` 자동 동기화
- **자세한 안내 및 FAQ**: [unavowed/readme.txt](unavowed/readme.txt)

#### 파일 무결성 (SHA-256)
- `Unavowed_KR_Setup.exe`: `10f4526a4b7f8cf0e729c3c282bda345d276d46b0bdc60793a6054d24f279e28`
- `Unavowed_PC_Korean_Patch.zip`: `6c55109e27e219f68b5e8a36a486aa48ce78e4627d5076b40e1caea43f20431c`

---

## 7. 《Unavowed（アナヴァウド）》 일본어 테스트 패치 (초반부 / Pre-release)
- **릴리즈 링크**: [unavowed_japanese](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/unavowed_japanese) *(Pre-release)*
- **배포 파일**: `Unavowed_PC_Japanese_Test_Patch.zip` (약 71.9 MB)
- **주요 특징**: 초반부(오프닝 ~ 본부 도착 직후) 일본어 렌더링·가독성 테스트(371행 일본어화, MS PGothic 폰트)
- **자세한 안내**: [unavowed_japanese/readme.txt](unavowed_japanese/readme.txt) · [Japanese Translation Guide (JA)](unavowed_japanese/TRANSLATION_GUIDE_JA.md) · [Korean Annotated Guide (KO)](unavowed_japanese/TRANSLATION_GUIDE_KO.md)
- **SHA-256**: `7d879f7f9552696b4dcd6cbcf35b5099b7e91199981af88c27b175178776485b`

---

> **안내**: 개인 팬 패치 특성상 공인 코드 서명이 되어 있지 않아 Windows SmartScreen("Windows의 PC 보호") 경고가 표시될 수 있습니다. `추가 정보` → `실행`을 눌러 진행해 주세요.

## 라이선스 및 안내
본 프로젝트는 원작사 **Wadjet Eye Games**의 게임을 한국어 사용자가 즐길 수 있도록 제작된 비상업적 순수 팬 패치입니다. 게임 원본 파일은 포함하지 않으며, 공식 스토어(Steam / GOG 등)에서 정품을 구매하여 원작사를 응원해 주세요.
