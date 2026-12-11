# 먹먹모모몽 (Mukmuk Momomong)

한지 수묵 오토배틀러 — 5장 75문 · 45종 영수 · 아이디 클라우드 세이브.

## 플레이
https://min-is-max.github.io/Mukmukmomomong/

- 첫 화면: **ㅁㅁㅁㅁㅁ 타이틀**(배경 대기 영상 위에서 로고·영수가 아주 천천히 떠 있음) · **화면을 터치하세요** → 터치하면 5.4초 인트로(재터치로 스킵) → **아이디 입력** → 로비
- 인트로가 끝나면 장면 전환 없이 아이디 카드가 바로 올라옵니다(v21.5 — 로비/스테이지 배경이 0.2초 스치던 장면 전환 제거).
- 로딩 화면은 없습니다(v21.4). `prefers-reduced-motion: reduce` 에서는 로고 모션·배경 영상이 멈춥니다.
- 아이디만 있으면 됩니다(비밀번호 없음). 같은 아이디로 다시 오면 구름에 저장된 진행이 이어집니다.
- 진행은 아이디별로 `localStorage`에도 백업되고, 1.6초 디바운스로 구름(textdb.online)에 올라갑니다.

## 구성
| 경로 | 내용 |
|---|---|
| `index.html` | 게임 본체(v16.5, 아트 인라인 27MB) |
| `audio/` | CC0 사운드 50종(효과음 46 · BGM 4) — `audio/…` 상대 경로 |

## 사운드
전부 **CC0 1.0**(퍼블릭 도메인). 출처: Kenney, OpenGameArt(untamedpixels·rubberduck·StarNinjas·artisticdude·Vehicle·JaggedStone·remaxim·Wuzzy·Kistol·Dizzy Crow·qubodup·iamoneabe). 자세한 파일별 출처는 `audio/README.md`.

## 저장 데이터
아이디는 해시 키로 바뀌어 저장됩니다(원문 아이디는 데이터 안에만). 비밀번호가 없는 구조라, 아이디를 아는 사람은 그 기록을 열 수 있습니다. 개인적인 아이디는 쓰지 마세요.
