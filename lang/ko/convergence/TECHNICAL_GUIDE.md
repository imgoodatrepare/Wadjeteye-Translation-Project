[English (Main)](../../../convergence/TECHNICAL_GUIDE.md) | **한국어** | [번역 가이드](TRANSLATION_GUIDE.md)

# 《블랙웰 컨버전스 (The Blackwell Convergence)》 기술 가이드

> [!NOTE]
> **적용 범위 및 안전 원칙**  
> 본 문서는 《블랙웰 컨버전스》 **PC (Windows)** 판의 비침습적 로컬라이제이션 구조를 다룹니다.  
> - 공식 런타임·Steam 연동 DLL(`agsteam-unified.dll` 등)을 교체하거나 우회하는 방식은 사용하지 않습니다.

---

## 1. 엔진 및 식별 주의사항
- **엔진**: Adventure Game Studio (AGS) `3.6.1.35` (포맷 `3060114`), 32-bit x86 PC 빌드, 네이티브 해상도 **`320×240`**.
- **`uniqueid` 중복 경고**: *Convergence*는 *Blackwell Unbound*와 `uniqueid`(`1178134605` / `0x463870CD`)가 동일합니다. 자동화 패치 스크립트는 반드시 `gamename`을 함께 검증해야 합니다.
- **텍스트 인코딩 (`uformat` 및 `.trs` 헤더 필수 조건)**:
  - `game28.dta`의 `OPT_GAMETEXTENCODING = 65001`(UTF-8)로 설정하고 `acsetup.cfg`에 `translation=korean`(또는 대상 `.tra`)을 지정하며, `korean.tra`와 `default.tra`를 동기화합니다.
  - **중요 (`ext_sopts` 모지바케 함정)**: `options[49] = 65001`을 설정해도, AGS는 `.tra` 로드 시 내부 `ext_sopts` 블록의 `"encoding"` 키를 확인합니다. `.trs` 최상단에 `//#Encoding=UTF-8`과 `//#GameEncoding=UTF-8` 헤더가 빠져 있으면 엔진이 `set_uformat(U_ASCII)`로 리셋되어 UTF-8 한글이 CP1252 깨짐 문자(`ê·¸...`)로 출력됩니다. 반드시 두 헤더를 `.trs` 맨 위에 포함하세요.

---

## 2. 폰트 슬롯 및 UI 레이아웃 (`agsfnt0.ttf` – `agsfnt14.ttf`)
| 슬롯 | 용도 | 권장 폰트 |
| :--- | :--- | :--- |
| `agsfnt0`, `1`, `2`, `4`, `5`, `11` | 메인 대사, 독백, 시스템 메뉴 | `DOSMyungjo.ttf` (`16px`, `antialias=0`) |
| `agsfnt3` | Oogle / Bmail 본문, `gNoteNew` 팝업 본문 | `Galmuri9.ttf` (`10px`, 일반 두께) |
| `agsfnt6`–`10`, `12`–`14` | 수첩 단서 목록, 호버 툴팁, 지도, `gOptions`, Bmail 목록 | `Galmuri11-Bold.ttf` (`12px`) |

- **순정 폰트 테이블 `size = 1` 찌그러짐 함정**: *Convergence*의 순정 `game28.dta` 폰트 테이블은 기존 WFN 비트맵 슬롯(`Font 0~4, 6~7, 9, 14`)의 `size`가 `1`로 되어 있습니다. 폰트 테이블의 `size`와 `linespacing`을 함께 수정하지 않고 TTF만 교체하면 1px 크기로 뭉개지므로, 반드시 `game28.dta`에서 대사 슬롯(`size=16, lspace=18`)과 UI 슬롯(`size=10~12, lspace=12~14`) 메트릭을 재지정해야 합니다.
- **UI 박스 제약**:
  - `gNoteNew` (`newnote_text`): `(72, 6, 118, 70)`으로 확장하고 `"제목[[설명"` 결합 문구는 `10px` 기준 5~6줄 이내로 맞춥니다.
  - `gBmail_text` / `gBmail_text2`: `Font 3`(`10px`)으로 통일하고 각 메일 페이지를 3~4줄 이내로 다듬습니다.
  - `gOptions`: `Label19`–`Label21` 너비를 넓히고 `Font 6`(`12px`)을 지정해 설정 메뉴(`로드`, `음성 대사`, `자막`, `코멘터리`, `도전 과제`) 겹침을 방지합니다.

---

## 3. 수첩 (`Notes.asc`) 및 결합 키 구조
- **`CompareNotes$2` 안전성**: 1·2편과 달리 *Convergence*의 `CompareNotes$2`는 **정수 ID**를 비교하므로 단서 제목을 번역해도 조합 소프트락이 걸리지 않습니다.
- **`ListBox_AddItem` 크래시 vs 드로우타임 번역**: `ListBox_AddItem` 단계에서 번역하면 `Notes.asc` line 304에서 `Null pointer` 크래시가 발생합니다. 반드시 `GUIListBox::Draw` 드로우타임 번역 방식을 사용해야 합니다.
- **`제목[[설명` 결합 키**: `gNoteNew` 단서 팝업뿐 아니라 **지도 위치 해금 팝업 6종(`New location: ...`)**도 `"제목[[설명"` 결합 문자열로 `.tra`를 조회하므로, 분리된 문장 외에 결합 키도 `.trs`에 포함해야 합니다.

---

## 4. Oogle 웹 검색 & Bmail 한글 입력 정규화
- **Oogle 검색 (`Computer.asc`, `ComputerSearchProcess$0`)**: `TextBox1.Text.LowerCase()` 결과를 영문 소문자 리터럴(`"claude udin"`, `"meltzer foundation"`, `"joseph mitchell"`, `"lazarus technologies"`, `"days gone by"` 등)과 비교합니다. `LowerCase()` 직후에 바이트코드 정규화기(`SCMD_CREATESTRING` → `MEMWRITEPTR` 순서 준수)를 주입해 다국어 키워드를 영문 키로 치환합니다.
- **Bmail 로그인**: 아이디(`찰스`, `폴`, `로사`) 및 비밀번호(`스쿠터`, `테니스53`)도 동일하게 원문 ASCII 로그인 키로 매핑합니다.

---

## 5. `.trs` 컴파일 함정, 세이브 호환 및 클린 패키징
- **`trac` 빈 줄 밀림 버그**: `trac` 컴파일러는 `//#` 헤더 4줄 이후 빈 줄을 건너뛰지 않고 홀수/짝수 줄로 그대로 짝짓습니다. 중간에 빈 줄이 1줄만 들어가도 그 아래 모든 문장이 **역방향(`번역문→원문`)**으로 밀리므로, 컴파일 후 총 줄 수(짝수)와 빈 번역(`dst == ""`)이 센티넬 1건뿐인지 반드시 검증하세요.
- **룸 배경(`room4.crm`, `room26.crm`) 및 신문/부고(`gRosaNewspaper`, `gObit`)**: 5개 라벨이 겹치기 쉬운 신문/부고 화면은 라벨을 비우고 배경 스프라이트·룸 그래픽에 직접 조판하는 편이 깔끔합니다.
- **세이브 파일 캐싱**: AGS 세이브(`Saved Games\Blackwell Convergence\agssave.*`)는 저장 시점의 GUI 폰트 번호와 `GUIListBox` 문자열을 함께 저장하므로, 최신 UI 패치 검증 시 새 게임 또는 갱신된 세이브를 사용하세요.
- **클린 델타 & 독립 코멘터리 플러그인**: `Convergence.exe`를 재배포하지 말고 `CLIB v30` 델타(`game28.dta`, `room4.crm`, `room26.crm`)만 로컬 적용하며, `agsteam-unified.dll`은 무수정 유지한 채 `game28.dta`에 `<lang>_commentary.dll`을 보조 등록합니다.
