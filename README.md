# Wadjeteye Translation Project

Wadjet Eye Games 어드벤처 게임들의 비상업적 한국어 패치 배포 및 설치기 소스 저장소입니다.

## 배포 목록

### 《블랙웰 컨버전스 (The Blackwell Convergence)》 한국어 패치 v1.0
- **다운로드**: [Releases](https://github.com/imgoodatrepare/Wadjeteye-Translation-Project/releases) 페이지에서 받으실 수 있습니다.
  - **권장 (원클릭 설치기)**: `Blackwell_Convergence_KR_Setup.exe` (약 3.6 MB)
    - Steam / GOG 설치 폴더 자동 탐지, 원본 백업(`Convergence.exe.bak`, `agsteam-unified_orig.dll`), 패치 제거(원본 복원) 지원
  - **수동 설치 / Steam Deck용**: `Blackwell_Convergence_PC_Korean_Patch.zip` (약 50 MB)
- **주요 특징**:
  - 본편 대사 · UI · 수첩 · 신문/부고장 · 지도 한국어화
  - Oogle 웹 검색 & Bmail 한글 키워드 입력 지원
  - 수첩 마우스 휠 스크롤 지원
  - 데이브 길버트 개발자 코멘터리 전 트랙(49트랙 / 418구간) 실시간 한국어 자막 지원
  - 영역별 맞춤 레트로 폰트(도스명조 / 갈무리9 / 갈무리11 Bold) 적용
- **설치기 소스**: [convergence/ConvergenceSetup.cs](convergence/ConvergenceSetup.cs)
- **자세한 안내 및 FAQ**: [convergence/readme.txt](convergence/readme.txt)

#### 파일 무결성 (SHA-256)
- `Blackwell_Convergence_KR_Setup.exe`: `c08c2172d36dffc28a2e82e703d99b6a790a7dbfa58e5540b517a1150a64c63e`
- `Blackwell_Convergence_PC_Korean_Patch.zip`: `29574387d98c141f295d2cc93031d9ca9ae8be792f75a512cc94d5f49eedc958`

> **안내**: 개인 팬 패치 특성상 공인 코드 서명이 되어 있지 않아 Windows SmartScreen("Windows의 PC 보호") 경고가 표시될 수 있습니다. `추가 정보` → `실행`을 눌러 진행하시거나, 위의 설치기 소스코드를 직접 확인하실 수 있습니다.

---

## 라이선스 및 안내
본 프로젝트는 원작사 **Wadjet Eye Games**의 게임을 한국어 사용자가 즐길 수 있도록 제작된 비상업적 순수 팬 패치입니다. 게임 원본 파일은 포함하지 않으며, 공식 스토어(Steam / GOG 등)에서 정품을 구매하여 원작사를 응원해 주세요.
