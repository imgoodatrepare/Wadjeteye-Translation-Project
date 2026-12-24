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

## 2. 폰트 슬롯, 외곽선 소실 및 UI 박스 레이아웃
- **권장 폰트 슬롯 배치 (`agsfnt0.ttf` – `agsfnt9.ttf`)**:
  - `agsfnt0` – `agsfnt5`, `agsfnt9`: 메인 대사·독백·메뉴 (`DOSMyungjo.ttf`, `16px`).
  - `agsfnt6` – `agsfnt8`: 수첩 단서 목록·설명 (`Galmuri11.ttf` Regular `11px` — `Galmuri11-Bold`처럼 굵은체를 쓰면 좁은 픽셀 공간에서 글자가 뭉개집니다).
- **대사 외곽선(Outline) 소실 버그 (`outline = -1` vs `-10`)**:
  - *증상*: 밤하늘의 별, 네온사인, 창문 등 밝은 배경 위에서 흰색/노란색 대사 글자의 검은색 1px 테두리가 사라져 배경에 묻힙니다.
  - *원인*: 순정 언바운드는 Font 1의 Outline 속성이 Font 2(`outline = 2`) 또는 `-10` (`FONT_OUTLINE_AUTO`)으로 지정되어 있는데, 폰트 테이블 수정 시 `outline = -1` (`FONT_OUTLINE_NONE`)로 덮어쓰면 외곽선 드로잉이 비활성화됩니다.
  - *해결*: `game28.dta`의 대사 폰트 슬롯(`Font 0`, `Font 1`) `outline` 파라미터를 **`-10` (`FONT_OUTLINE_AUTO`)**으로 설정해 AGS가 8방향 1px 검은색 외곽선을 자동 렌더링하도록 해야 합니다.
- **1비트 모노크롬 TTF 주의**:
  - *Legacy*와 마찬가지로, 내부에 1비트 모노크롬 비트맵 스트라이크(`ft_pixel_mode_mono`)가 있는 TTF를 `alfont_textout_aa` 환경에서 사용하면 첫 글자가 공백으로 누락될 수 있으므로 8비트 그레이/아웃라인 TTF를 사용합니다.
- **호버 툴팁 확장 (`gTooltip`, GUI ID 4)**:
  - 원본 `gTooltip`(`95×10`)과 내부 라벨(`93×10`)은 높이가 `10px`에 불과해 한글 받침이 잘립니다.
  - `gTooltip`을 **`240×28`**(내부 라벨 **`236×26`**, `X=2, Y=1`)로 확장하고, 화면 좌우 끝에서 잘리지 않도록 X 좌표를 `[0, 80]` 범위로 클램핑해야 합니다.
- **수첩 단서 설명창 확장 (`gNoteinfo` / `noteinfo_text`)**:
  - 갈색 단서 설명 박스의 `noteinfo_text` 라벨 크기를 그대로 두면 3~4줄 설명 문장이 우측/하단에서 잘립니다.
  - `noteinfo_text` 영역을 **`x=8, y=6, w=153, h=50`** 수준으로 확장하고 `Galmuri11.ttf` Regular(`11px`, `linespacing=12`)을 적용하면 잘림 없이 수용됩니다.
- **줄바꿈 토큰 키 함정 (`"The C[Sharps"`)**:
  - `The promenade ghost was in a band called "The C[Sharps", managed by Jambalaya Records.`처럼 고유명사 중간에 `[` 줄바꿈 토큰이 들어간 문장은 `.tra` 키의 `[` 위치까지 정확히 일치시켜야 미번역으로 남지 않습니다.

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
