[English (Main)](../../README.md) | **한국어** | [日本語 (Japanese)](../ja/README.md) | [中文 (Chinese)](../zh/README.md)

> [!CAUTION]
> **비공식 팬메이드 패치 안내 — 원작사 공식 지원 불가**
>
> - 본 프로젝트는 **Wadjet Eye Games 및 원작 개발자와 무관한 100% 비공식·비상업적 팬 패치**이며, 개인이 **AI 도구의 보조**를 받아 제작했습니다.
> - 패치 적용 후 발생하는 오류, 크래시, 세이브 문제 또는 **향후 게임의 공식 업데이트로 인한 패치 미작동**에 대해 **절대 Wadjet Eye Games(Steam 포럼, 이메일, Discord 등 공식 고객지원 창구)에 문의하지 마세요.** 모든 패치 관련 문의는 반드시 본 저장소의 [Issues](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/issues)로만 제보해 주세요.
> - 본 패치는 원작사의 공식 번역 및 기존 인간 번역가들이 참여한 공식 팬 번역과 무관하며, 원작사는 본 패치에 대한 어떠한 유지보수나 사후 지원 책임도 지지 않습니다.

# 《우리 시대의 구술사》: 기록되지 않은 장들
> *"우린 모두 연결되어 있소. 단 한 사람도 빠짐없이."*  
> — **조 굴드**, 미네타 태번에서 (혹은 그 너머 어딘가에서)

세상 사람들은 내 《구술사》가 애초에 존재하지 않았다고들 하더군. 술집 잡담이나 공원 벤치의 헛소리, 갈매기 말을 알아듣는다고 우기던 늙은 하버드 얼간이의 갈겨쓴 공책 몇 권에 불과한 허풍이었다고 말이지. 좋아, 좋을 대로 생각하라고 해. 평론가들은 그 깔끔하고 점잖은 위인전이나 계속 쓰시라지.

원래 역사란 장군과 조약, 거물들의 이름만 적는 법이오. 야간 근무를 마친 지친 간호사, 밤샘 식당 구석에 남은 유령들, 새벽 세 시에 깜빡이는 녹색 터미널을 노려보는 말단 직원의 목소리 같은 '이름 없는 작은 이들'은 늘 잊히기 마련이지. 하지만 길모퉁이에서 엿들어 성냥갑 뒷면에 급히 받아 적은 그 짤막한 말들이야말로, 내가 평생을 바쳐 증명하려 했던 진실의 증거라오. **우리 모두가 기억보다 오래되고 잉크보다 가느다란 실로 이어져 있다는 사실 말이오.**

그런데 그 실 한가운데 벽이 가로막고 있다고 생각해 보시오. 같은 슬픔과 같은 농담, 같은 수수께끼를 마주하고도 말이 통하지 않아 살아 있는 대사가 엉뚱한 소리로 뭉개지거나, 심지어는 고집불통 기계가 모국어 글자를 알아먹지 못해 화면에 텅 빈 네모(`□□□`)만 띄운다면 어떻겠소?

언어가 그 연결을 가로막는 벽이라면, 그 벽을 허물어야 마땅하지.

내 시절에 가진 거라곤 값싼 만년필 한 자루와 커피 한 잔 빌릴 5센트 동전, 그리고 기꺼이 귀 기울일 줄 아는 두 귀뿐이었소. 하지만 지금 당신들 손에는 훨씬 기이한 도구가 있더군. 잠도 자지 않고, 비 온다고 투덜대지도 않으며, 사람 목소리의 결은 물론이고 컴파일된 기계어의 차가운 쇠붙이까지 한꺼번에 읽어 내리는 지치지 않는 필경사—**AI 에이전트** 말이오.

이 책자는 당신과 당신의 필경사들을 위해 남겨 둔 현장 수첩이오. 여기엔 원작의 원고 전문을 통째로 다시 찍어 실어 두진 않았소—정본은 마땅히 지은이의 서가에서 구해야 할 몫이니까. 대신 그 목소리들의 *뼈대*를 적어 두었소. 누가 누구에게 어떤 어조로 말을 거는지, 언제 경계심 어린 존대가 오랜 정으로 바뀌는지, 사소한 말장난이나 문장 끝 공백 하나가 어떻게 번역가를 함정에 빠뜨리는지, 그리고 고집 센 구형 엔진(`CLIB`, `SCOM`, `game28.dta`, 별난 `.dll`들)을 부수지 않고 어떻게 새 언어로 말하게 길들이는지까지 샅샅이 기록해 두었소.

부디 꼼꼼히 읽고, 인물들의 목소리를 살아 있게 지켜 주시오. 그리고 이 수첩 덕분에 새로운 이야기의 문이 열렸다면, 이 세계를 처음 빚어낸 원작자들에게도 정당한 응원과 대가를 건네주길 바라오. *(‘조 굴드 기금’에 내는 작은 기부금이라 생각해 주면 더 좋고.)*

---

> **편집자 주 (플레이어 및 AI 에이전트 안내):**  
> 본 저장소는 Adventure Game Studio(AGS) 기반 **Wadjet Eye Games** 타이틀을 위한 오픈 로컬라이제이션 플레이북이자 패치 아카이브입니다.  
> - **일반 플레이어**: 아래 안내된 링크 또는 [Releases](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases)에서 바로 적용 가능한 한국어 패치를 내려받을 수 있습니다.  
> - **AI 번역·코딩 에이전트**: 먼저 [번역 시작 전 원칙 (Pre-Translation Protocol)](pre-translation-protocol.md)을 숙지한 뒤, 각 장(Chapter)의 인물 관계·어투 지침과 엔진·바이너리 패치 명세를 참고하세요.

---

## 한국어 패치 배포 아카이브

모든 패치 파일은 [Releases](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases) 페이지에서 다운로드하실 수 있습니다.

### 1. 《블랙웰 레거시 (The Blackwell Legacy)》 한국어 패치 v1.2
- **릴리즈 링크**: [legacy-v1.2](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/legacy-v1.2)
- **배포 파일**:
  - **권장 (원클릭 설치기)**: `Blackwell_Legacy_KR_Setup.exe` (약 37 MB)
  - **수동 설치용 (경량 델타 패처)**: `Blackwell_Legacy_PC_Korean_Patch.zip` (약 37 MB)
  - **Steam Deck용**: `Blackwell_Legacy_SteamDeck_KR_Patch.tar.gz` (약 36 MB)
- **주요 특징**:
  - 데이브 길버트 코멘터리 전 트랙(Classic & 5 Years Later, 94트랙 / 2,132큐) 실시간 한국어 자막 (원본 `agsteam-unified.dll` 무수정, 독립 플러그인 `kr_commentary.dll`)
  - 호버 툴팁 전용 `Galmuri9` + 수첩 목록 전용 `Neo둥근모` 도트 폰트 및 대체 폰트(`alternative_fonts`) 제공
  - 수첩 호버 툴팁 창 확장, 20번 편지 스프라이트 보정, 마우스 휠 스크롤 지원
  - Steam / GOG(Non-Steam 스텁 자동 분기) 호환
- **자세한 안내 및 FAQ**: [legacy/readme.txt](../../legacy/readme.txt)

#### 파일 무결성 (SHA-256)
- `Blackwell_Legacy_KR_Setup.exe`: `6efca73f9a284efe1b96d7de8be639b2c0bc2c66694859b247365c7269bc6c93`
- `Blackwell_Legacy_PC_Korean_Patch.zip`: `b96ee99e459e05337a12e7da08bd213a5566f72aaaa0149fad5020ab4d03020b`
- `Blackwell_Legacy_SteamDeck_KR_Patch.tar.gz`: `818e27f76ee6954c3ab999bd66019dcc59c058601cdf1d0dbac6dd606b73ae84`

---

### 2. 《블랙웰 언바운드 (The Blackwell Unbound)》 한국어 패치 v1.0
- **릴리즈 링크**: [unbound-v1.0](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/unbound-v1.0)
- **배포 파일**:
  - **권장 (원클릭 설치기)**: `Blackwell_Unbound_KR_Setup.exe` (약 13 MB)
  - **수동 설치용**: `Blackwell_Unbound_PC_Korean_Patch.zip` (약 39 MB)
- **주요 특징**:
  - 메인 대사 도스명조 & 수첩 갈무리11 폰트 탑재
  - 수첩 단서 조합(`CompareNotes`) 100% 정상 지원 (한글 표시 + 내부 원문 키값 유지)
  - 인게임 전화번호부 한글 키워드 검색 지원
  - 개발자 코멘터리 실시간 한국어 자막 및 Steam / GOG 호환 지원
- **자세한 안내 및 FAQ**: [unbound/readme.txt](../../unbound/readme.txt)

#### 파일 무결성 (SHA-256)
- `Blackwell_Unbound_KR_Setup.exe`: `c89aa80625f0d831fb5ff1c36ed38e8afefd7773b24f54c81b3e951a68a0690d`
- `Blackwell_Unbound_PC_Korean_Patch.zip`: `bd3e96382fc999026fe4a07520c7968d4d169d8445e16d34a3f103f7081deaa5`

---

### 3. 《블랙웰 컨버전스 (The Blackwell Convergence)》 한국어 패치 v1.0
- **릴리즈 링크**: [convergence-v1.0](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/convergence-v1.0)
- **배포 파일**:
  - **권장 (원클릭 설치기)**: `Blackwell_Convergence_KR_Setup.exe` (약 3.8 MB)
  - **수동 설치 / 경량 패처용**: `Blackwell_Convergence_PC_Korean_Patch.zip` (약 3.8 MB)
- **주요 특징**:
  - 본편 대사 · UI · 수첩 · 신문/부고장 · 지도 한국어화
  - Oogle 웹 검색 & Bmail 한글 키워드 입력, 수첩 마우스 휠 스크롤 지원
  - 데이브 길버트 개발자 코멘터리 전 트랙(49트랙 / 418구간) 실시간 한국어 자막 및 Steam / GOG 호환 지원
  - 영역별 맞춤 레트로 폰트(도스명조 / 갈무리9 / 갈무리11 Bold) 적용
- **자세한 안내 및 FAQ**: [convergence/readme.txt](../../convergence/readme.txt)

#### 파일 무결성 (SHA-256)
- `Blackwell_Convergence_KR_Setup.exe`: `a7415f4bbe51726644df56cdc2a586fff0cd246f5c54a5a9466a9310e457d292`
- `Blackwell_Convergence_PC_Korean_Patch.zip`: `112a5f2cdc2b09e24631da1bf6d6910cea0053466e1d67af4a2fe1d8752c50f9`

---

### 4. 《블랙웰 디셉션 (The Blackwell Deception)》 한국어 패치 v0.9 (미완성 / 베타)
> **※ 주의**: 본 버전(`v0.9`)은 1차 전수 QA와 프롤로그 검수를 거친 **미완성(Work in Progress) 테스트판**입니다. 중·후반부 인게임 플레이 검수가 아직 완료되지 않았으며, 일부 어색한 문장이나 레이아웃 이슈가 남아 있을 수 있습니다.

- **릴리즈 링크**: [deception-v0.9](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/deception-v0.9) *(Pre-release)*
- **배포 파일**:
  - **수동 설치용 (경량 델타 패처)**: `Blackwell_Deception_PC_Korean_Patch_v0.9.zip` (약 20.2 MB)
- **주요 특징**:
  - 본편 대사 · UI · 이메일 · 수첩 설명 · 개발자 코멘터리 한국어화 (7,496키 반영)
  - 방 핫스팟(145종) · 오브젝트(38종) · 인벤토리 · 캐릭터 호버 툴팁 추출 및 번역
  - 원본 끝 공백 불일치로 미번역 출력되던 137개 대사 키 복원
  - 수첩(`Note Collector`) 단서 조합(`CompareNotes`) 정상 작동 처리 (조합 호환용 노트 제목 키 24종 영문 원형 유지)
  - 도스명조 기반 가독성 폰트 패치 및 포스트잇 스프라이트(`Sprite 220`) 한국어화
- **자세한 안내 및 주의사항**: [deception/readme.txt](../../deception/readme.txt)

#### 파일 무결성 (SHA-256)
- `Blackwell_Deception_PC_Korean_Patch_v0.9.zip`: `0e3d37eb2d718294f53dd7b074d91b04bdd88016aa3826c24cfdb58ab4fd3732`

---

### 5. 《테크노바빌론 (Technobabylon)》 한국어 패치 v1.0
> **※ 주의 (GOG 버전 안내)**: 본 패치는 Steam 버전을 기준으로 테스트 및 검증되었습니다. **GOG 버전에서는 실행 환경 및 빌드 차이로 인해 초반 진행 중 스크립트 오류(`Scrollers.asc` 등)가 발생할 수 있습니다.**

- **릴리즈 링크**: [technobabylon-v1.0](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/technobabylon-v1.0)
- **배포 파일**:
  - **권장 (원클릭 설치기)**: `Technobabylon_KR_Setup.exe` (약 4.6 MB)
  - **수동 설치 / Steam Deck용**: `Technobabylon_PC_Korean_Patch.zip` (약 9.2 MB)
- **주요 특징**:
  - 본편 전 대사 · UI · 터미널/TRANCE · 개발자 코멘터리 전 트랙(네이티브 `.tra` 12,739건) 완역
  - `TTAdd`/`FlashMessage` UTF-8 멀티바이트 타자기 루프 패치 (터미널·TRANCE 한글 깨짐 방지)
  - 갈무리14(Galmuri14) 3종 커스텀 변형 폰트 탑재 (대사 Y+5px 오프셋 및 외곽선 최적화, 11,172자 완비)
  - `korean.tra` 센티넬(`('', '')`) 이후 5건 누락 위치 교정 및 `S&S 합성사` 전화 연결 스크립트 비교 버그 수정
- **자세한 안내 및 FAQ**: [technobabylon/readme.txt](../../technobabylon/readme.txt)

#### 파일 무결성 (SHA-256)
- `Technobabylon_KR_Setup.exe`: `3813b6ded5a2d3dff343bd011251f2ac641ac75bd8be6f3c0d6577c85bda8366`
- `Technobabylon_PC_Korean_Patch.zip`: `d389dda4b94b9b19603d5a25840c9ebb594e98f96ae8837fefff4c73dd716659`

---

### 6. 《언어바우드 (Unavowed)》 한국어 패치 v1.0
- **릴리즈 링크**: [unavowed-v1.0](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/unavowed-v1.0)
- **배포 파일**:
  - **권장 (원클릭 설치기)**: `Unavowed_KR_Setup.exe` (약 6.7 MB)
  - **수동 설치 / Steam Deck용**: `Unavowed_PC_Korean_Patch.zip` (약 32.3 MB)
- **주요 특징**:
  - 본편 전 대화 · 인터랙션 · 독백 · 툴팁(15,907건) 완역 및 용어집 일관성 검수 완료
  - 인게임 문서 · 쪽지 · 수사 보드 그래픽 스프라이트 12종 한국어화 (`korean_sprites.bin` 자동 주입)
  - 툴팁 3줄 줄바꿈 UI 레이아웃 확장 (`game28.dta` CLIB 직접 교체) 및 전 슬롯(`agsfnt0~18.ttf`) 한글 폰트 적용
  - 게임 폴더 및 `Saved Games\Unavowed\acsetup.cfg` 자동 동기화
- **자세한 안내 및 FAQ**: [unavowed/readme.txt](../../unavowed/readme.txt)

#### 파일 무결성 (SHA-256)
- `Unavowed_KR_Setup.exe`: `10f4526a4b7f8cf0e729c3c282bda345d276d46b0bdc60793a6054d24f279e28`
- `Unavowed_PC_Korean_Patch.zip`: `6c55109e27e219f68b5e8a36a486aa48ce78e4627d5076b40e1caea43f20431c`

---

### 7. 《Unavowed（アナヴァウド）》 일본어 테스트 패치 (초반부 / Pre-release)
- **릴리즈 링크**: [unavowed_japanese](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases/tag/unavowed_japanese) *(Pre-release)*
- **배포 파일**: `Unavowed_PC_Japanese_Test_Patch.zip` (약 71.9 MB)
- **주요 특징**: 초반부(오프닝 ~ 본부 도착 직후) 일본어 렌더링·가독성 테스트(371행 일본어화, MS PGothic 폰트)
- **자세한 안내**: [unavowed_japanese/readme.txt](../../unavowed_japanese/readme.txt) · [일본어 번역 가이드 (JA)](../../unavowed_japanese/TRANSLATION_GUIDE_JA.md) · [일본어 가이드 한국어 해설판 (KO)](../../unavowed_japanese/TRANSLATION_GUIDE_KO.md)
- **SHA-256**: `7d879f7f9552696b4dcd6cbcf35b5099b7e91199981af88c27b175178776485b`

---

> **안내**: 개인 팬 패치 특성상 공인 코드 서명이 되어 있지 않아 Windows SmartScreen("Windows의 PC 보호") 경고가 표시될 수 있습니다. `추가 정보` → `실행`을 눌러 진행해 주세요.

## 라이선스 및 안내
본 프로젝트는 원작사 **Wadjet Eye Games**의 게임을 한국어 사용자가 즐길 수 있도록 제작된 비상업적 순수 팬 패치입니다. 게임 원본 파일은 포함하지 않으며, 공식 스토어(Steam / GOG 등)에서 정품을 구매하여 원작사를 응원해 주세요.
