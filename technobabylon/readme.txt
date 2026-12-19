================================================================================
  《테크노바빌론 (Technobabylon)》 PC 한국어 패치 v1.0
================================================================================
  * 원작 개발사: Technocrat Games / Wadjet Eye Games
  * 패치 버전: v1.0 (본편 + 개발자 코멘터리 완역 · UTF-8 타자기 및 폰트 최적화판)
  * 대상 플랫폼: PC Windows (Steam / GOG / Steam Deck 호환)
================================================================================

【 1. 패치 적용 방법 】

  ■ 권장 방법 — 원클릭 자동 설치기 (Windows):
    1. 'Technobabylon_KR_Setup.exe'를 실행합니다.
       (공인 코드 서명이 없어 Windows SmartScreen 경고가 뜨면
        '추가 정보' -> '실행'을 눌러 주세요.)
    2. Steam / GOG 설치 폴더가 자동으로 감지됩니다.
       (다른 경로에 설치한 경우 [찾아보기...]로 게임 폴더를 선택하세요.)
    3. [한국어 패치 설치 / 업데이트] 버튼을 누르면 원본 백업('Technobabylon.exe.bak') 후
       자동으로 패치가 완료됩니다.

  ■ 수동 설치 / Steam Deck (Linux) 적용법:
    1. 'Technobabylon_PC_Korean_Patch.zip' 압축을 게임 설치 폴더('Technobabylon.exe'가
       있는 폴더)에 그대로 풉니다.
    2. 엔진(CLIB v30) 내부 데이터 패치를 적용합니다:
       - Windows: 동봉된 'Technobabylon_Korean_Patcher.exe'를 실행해
         [한국어 패치 설치 / 업데이트]를 클릭하거나, Python 3이 있다면
         'python patch_technobabylon.py'를 실행하세요.
       - Steam Deck / Linux: 게임 폴더에서 터미널을 열고 아래 명령을 실행하세요.
         python3 patch_technobabylon.py
    3. Steam에서 [플레이]를 누르거나 'Technobabylon.exe'를 실행하세요.


【 2. 주요 특징 및 개선 사항 】

  * 본편 전 대사 · UI · 터미널/TRANCE · 개발자 코멘터리 완역:
    - 게임 내 12,739개 전 번역 항목(네이티브 코멘터리 자막 포함) 탑재.
    - 이동(Transit) 화면 미번역 장소명(아파트, 발코니, 사건 현장) 및 누락 대사
      2줄(센티넬 뒤 위치 누락분) 위치 교정 반영 완료.
    - 폰 연락처 'S&S 합성사(S&S Synthetics)' 전화 연결 스크립트 비교 버그 수정.

  * UTF-8 타자기(Teletype) 멀티바이트 출력 패치:
    - 터미널·TRANCE·이메일 화면 등에서 한 글자씩 출력할 때 한글 3바이트 UTF-8
      문자가 깨지던 문제를 엔진 스크립트(`game28.dta`) 패치로 완벽 해결했습니다.
    - 이메일 본문 줄바꿈 너비를 PC 640x400 화면에 맞게 최적화했습니다.

  * 레트로 도트 폰트 갈무리14 (Galmuri14) 3종 커스텀 변형 탑재:
    - agsfnt0, 3~7.ttf: 기본 갈무리14 (UI · 터미널 · 시스템)
    - agsfnt1.ttf: 대사 전용 Y+5px 오프셋 보정 갈무리14
    - agsfnt2.ttf: 대사 외곽선 전용 Y+5px 오프셋 보정 갈무리14
    - KS X 1001 넘어 현대 한글 11,172자 전부 지원 (글자 깨짐 없음).


【 3. 자주 묻는 질문 (FAQ) & 문제 해결 】

  Q. 글자가 네모(□)로 깨지거나 영문으로 출력됩니다.
  A. 1) 게임 폴더에 'korean.tra', 'default.tra', 'agsfnt0.ttf'~'agsfnt7.ttf'가
        모두 존재하는지 확인해 주세요.
     2) 'acsetup.cfg'의 '[language]' 섹션 아래가 'translation=korean'인지
        확인하거나, 'winsetup.exe'에서 Language를 'korean'으로 선택해 주세요.

  Q. 게임 폴더에 외부 'game28.dta' 파일을 복사하기만 하면 안 되나요?
  A. AGS 3.6.1 'Technobabylon.exe'는 실행 파일 내부(CLIB)에 내장된 'game28.dta'를
     우선 로드합니다. 반드시 설치기('Technobabylon_KR_Setup.exe') 또는
     'patch_technobabylon.py'를 통해 실행 파일 내장 데이터를 패치해야
     UTF-8 타자기 루프와 이메일·전화 수정사항이 정상 적용됩니다.

  Q. 기존 영문판 세이브 파일과 호환되나요?
  A. 네! 기존 세이브 파일과 호환됩니다. 다만 이미 열려 있던 일부 GUI 텍스트는
     다음 화면 전환 시부터 갱신되거나 '새 게임'에서 가장 깔끔하게 반영됩니다.

  Q. 원본으로 복구(패치 제거)하고 싶습니다.
  A. 'Technobabylon_KR_Setup.exe'에서 [패치 제거 (원본 복원)]을 클릭하시거나,
     Steam 라이브러리 -> [속성] -> [설치된 파일] -> [게임 파일 무결성 검사]를 실행하세요.


【 4. 라이선스 및 안내 】

  * 본 패치는 Technocrat Games / Wadjet Eye Games의 《Technobabylon》을
    한국 게이머들이 언어 장벽 없이 즐길 수 있도록 제작된 비상업적 순수 팬 패치입니다.
  * 게임 원본 바이너리/음성/그래픽 자산은 포함하지 않으므로 Steam 또는 GOG 정품이
    필요합니다. 원작 구매로 개발사를 응원해 주세요!
================================================================================
