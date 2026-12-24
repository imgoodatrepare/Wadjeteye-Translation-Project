[English (Main)](../../../unbound/TECHNICAL_GUIDE.md) | **한국어** | [번역 가이드](TRANSLATION_GUIDE.md)

# 《블랙웰 언바운드 (The Blackwell Unbound)》 기술 가이드

> [!NOTE]
> **적용 범위 및 안전 원칙**  
> 본 문서는 《블랙웰 언바운드》 **PC (Windows)** 판의 비침습적 로컬라이제이션 구조를 다룹니다.  
> - 공식 런타임·Steam 연동 DLL(`agsteam-unified.dll` 등)을 교체하거나 우회하는 방식은 사용하지 않습니다.

---

## 1. 엔진 및 인코딩 기본 사양
- **엔진**: Adventure Game Studio (AGS) `3.6.1.35` (포맷 `3060114`), 32-bit x86 PC 빌드, 네이티브 해상도 **`320×240`**.
- **텍스트 인코딩 (`uformat`)**:
  - `game28.dta`의 `OPT_GAMETEXTENCODING = 65001`(UTF-8)로 설정하고 `acsetup.cfg`에 `translation=korean`(또는 대상 `.tra` 이름)을 지정합니다.
  - `korean.tra`와 `default.tra`를 함께 배치해 항상 번역 테이블이 로드되도록 유지합니다.

---

## 2. 폰트 슬롯 및 호버 툴팁 레이아웃
- **권장 폰트 슬롯 배치 (`agsfnt0.ttf` – `agsfnt9.ttf`)**:
  - `agsfnt0` – `agsfnt5`, `agsfnt9`: 메인 대사·독백·메뉴 (`DOSMyungjo.ttf`, `16px`, `1px` 외곽선 유지 — 밤하늘·네온 배경에서도 글자가 묻히지 않도록 외곽선 필수).
  - `agsfnt6` – `agsfnt8`: 수첩 단서 목록·설명 (`Galmuri11.ttf` Regular `11px` — 굵은체 대신 레귤러를 써야 좁은 픽셀 공간에서 글자가 뭉개지지 않음).
- **호버 툴팁 확장 (`gTooltip`, GUI ID 4)**:
  - 원본 `gTooltip`(`95×10`)과 내부 라벨(`93×10`)은 높이가 `10px`에 불과해 한글 받침이 잘립니다.
  - `gTooltip`을 **`240×28`**(내부 라벨 **`236×26`**, `X=2, Y=1`)로 확장하고, 화면 좌우 끝에서 잘리지 않도록 X 좌표를 `[0, 80]` 범위로 클램핑해야 합니다.

---

## 3. 수첩 단서 조합(`CompareNotes`) 키 분리 구조
- **원인**: `Module1.asc`의 `CompareNotes()`가 라벨의 `.Text` 값을 영문 하드코딩 문자열(`"Ghost on the promenade"`, `"Ghost at construction site"` 등)과 직접 비교합니다. 라벨 텍스트 자체를 번역해 덮어쓰면 단서 조합이 실패하며, `notes_list` 리스트박스는 번역 플래그(`kGUICtrl_Translated = 0x80`)가 꺼져 있습니다(`0x54`).
- **해결 구조**:
  1. `notes_list` 컨트롤 플래그에 `0x80`을 활성화(`0x54` → `0xD4`)해 단서 목록을 번역 출력합니다.
  2. `Sc_Label_SetText` / `GUIListBox::PrepareTextToDraw` / `GUIButton::PrepareTextToDraw` 경로를 분리해 **화면에는 한글(`"공사 현장의 유령"`)을 그리되 내부 `note1.Text`/`note2.Text`에는 영문 키가 그대로 남도록** 처리해야 단서 조합이 100% 정상 작동합니다.

---

## 4. 전화번호부 한글 키워드 검색 (`PhoneLookUp`)
- **원인**: `Module3.asc`의 `PhoneLookUp` 함수가 사용자 입력을 소문자화(`input.LowerCase()`)한 뒤 약 40여 개의 하드코딩된 영문 소문자 리터럴(`"jambalaya records"`, `"cecil sharpe"`, `"harriet sherman"`, `"johnny ivory's"`, `"the new yorker"`, `"columbia university"`, `"seagram realty"` 등)과 `==` 비교합니다.
- **해결 구조**:
  - `PhoneLookUp` 진입부에 바이트코드 정규화기(Normalizer)를 주입해, 띄어쓰기·호칭 변형을 포함한 다국어 검색 키워드를 원작의 영문 소문자 키 문자열로 매핑한 뒤 기존 비교 로직에 넘깁니다.

---

## 5. 그래픽 텍스트(`room14.crm`, `room16.crm`) 및 클린 패키징
- **룸 배경 문서**: 14호실 공사 현장 편지(`room14.crm`) 및 `room16.crm` 그래픽은 인벤토리 스프라이트가 아니라 **룸 배경(Room Background)**입니다. 리터칭한 비트맵은 AGS LZW(`lzwcompress`)로 재압축해 `Unbound.exe` 내장 `CLIB v30`에 반영합니다.
- **클린 델타 패키징 & 독립 코멘터리 플러그인**:
  - 원본 `Unbound.exe`와 `agsteam-unified*.dll`은 배포 파일에 포함하지 않습니다. `unbound_spec.gz`, `room14_gfx.bin`, `room16_gfx.bin` 같은 경량 델타만 배포해 사용자 PC에서 로컬 패치합니다.
  - 개발자 코멘터리 자막은 원본 `agsteam-unified.dll`을 건드리지 않고 `game28.dta` 플러그인 테이블에 `<lang>_commentary.dll`을 보조 플러그인으로 추가 등록하는 방식을 권장합니다.
