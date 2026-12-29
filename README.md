# 카게로 ~또 하나의 프린세스~ 한글패치

플레이스테이션 3 「Deception IV: The Nightmare Princess」의 비공식 팬 한글패치입니다. 현재 버전은 v0.9.2입니다.

패치 파일은 [Releases](../../releases)에서 받을 수 있습니다. **게임 파일과 라이선스 파일(rap)은 들어 있지 않으며, 요청하셔도 드리지 않습니다.**

## 먼저 확인하세요

**북미 디지털판 `NPUB31752` 전용입니다.** RPCS3 게임 목록의 시리얼 칸에서 확인할 수 있습니다. 전작 「Blood Ties」나 일본판, 디스크판에는 적용할 수 없습니다. `FILE_PS3/ARCHIVE` 폴더가 없다면 다른 판일 가능성이 큽니다.

## 옮긴 것

- 메뉴, 함정, 적 프로필, 미션, 퀘스트 대화, 스토리 13장 등 8,316줄
- 메뉴와 제목의 그림 글자 435장, 타이틀 로고
- 오프닝 영상의 로고, 타이틀 화면의 데모 영상
- 1.01 업데이트로 추가된 레이첼 퀘스트

## 받을 파일

| 파일 | 내용 |
|---|---|
| `Deception4_KR_v0.9.2.zip` | 본 패치 (필수) |
| `Deception4_KR_v0.9.2_update1.01.zip` | 1.01 업데이트를 설치한 경우에 추가 |
| `Deception4_KR_v0.9.2_demo-movie.zip` | 데모 영상 (선택, 약 350MB) |
| `Deception4_KR_RPCS3_dialog.yml` | 영어로 남은 확인 창 하나를 한글로 바꾸는 RPCS3 게임 패치 (선택) |

## 적용 방법 (RPCS3)

1. 게임을 설치하고 한 번 실행해 정상인지 확인합니다. 1.01을 쓰려면 업데이트도 먼저 설치합니다.
2. `dev_hdd0/game/NPUB31752/USRDIR/FILE_PS3` 폴더를 백업합니다.
3. Delta Patcher(윈도우)나 xdelta3로 이름이 같은 파일에 `.xdelta`를 적용하고, 결과를 원래 이름으로 바꿔 넣습니다.
4. PS3 시스템 언어를 영어(English)로 둡니다. 한국어가 영어 자리에 들어 있습니다.
5. 확인 창 패치를 쓰려면 RPCS3의 Manage Game Patches에서 `.yml` 파일을 가져와 켭니다.

`archive00.lnk`, `load_img.bin`, `ARCHIVE/archive001.lnk`, `ARCHIVE/load_img001.bin` 네 개는 반드시 함께 적용하세요. 일부만 바꾸면 부팅 중 멈춥니다. 1.01용 두 파일도 함께 적용해야 합니다.

| 파일 (`FILE_PS3` 아래) | 원본 CRC32 | 결과 CRC32 |
|---|---|---|
| `archive00.lnk` | `E23185A2` | `DE5F28C2` |
| `load_img.bin` | `B709AD80` | `C6A5508D` |
| `ARCHIVE/archive001.lnk` | `9C40F6BF` | `5B75FBB2` |
| `ARCHIVE/load_img001.bin` | `53941F5D` | `C6B2326C` |
| `MOVIE/Opening.pam` | `B53F46DD` | `34AFCFFF` |
| `MOVIE/Advertise.pam` | `5DC960B8` | `AC6EAADB` |
| `ARCHIVE/archive002.lnk` | `66D6EDBA` | `0DE0BE4E` |
| `ARCHIVE/load_img002.bin` | `A62CCFB9` | `AE2B936E` |

## 알아 두실 것

- 음성은 원음 그대로입니다. 데모 영상 속 게임 화면의 글자와 일본판에서도 영문인 표시는 그대로 두었습니다.
- 일부 이름이 좁은 칸에서 잘리거나 겹쳐 보일 수 있습니다.
- RPCS3에서 메뉴, 퀘스트, 전투, 스토리 앞부분을 확인했습니다. 처음부터 끝까지의 플레이, 레이첼 퀘스트 화면, 확인 창 패치의 실제 화면은 확인하지 않았습니다.
- 실제 PS3에서는 확인하지 않았습니다. 확인 창 패치는 RPCS3에서만 쓸 수 있습니다.

## 제작과 권리

글꼴: 나눔스퀘어라운드, 나눔명조 (OFL).

게임의 권리는 각 원저작자에게 있습니다. 패치와 패치를 적용한 게임을 판매하지 마세요. 권리자가 요청하면 내리겠습니다.

오류와 오역은 Issues에 적어 주세요.
