# SF6 리플레이 코치

스트리트 파이터 6 리플레이 녹화 영상을 브라우저에서 읽고 피드백을 주는 페이지.

**열기: https://t015p.github.io/sf6-replay-coach/**

- 영상은 보는 사람의 브라우저 안에서만 처리하고 어디로도 보내지 않음
- "총평 받기"를 누르면 찾은 장면과 숫자, 의도 질문의 답을 글로 만들어 중계 서버(Cloudflare)를 거쳐 Claude에게 보냄. 영상과 닉네임은 보내지 않고, 중계 서버는 내용을 저장하지 않음. 하루 횟수를 세려고 IP를 알아볼 수 없게 바꿔 잠시 둠
- Chrome이나 Edge 최신 버전에서 열 것
- 리플레이에서 프레임 미터, 입력 이력, 공격 데이터 표시를 켜고 화면 전체를 녹화한 영상이 필요함 (60fps)

## 출처와 라이선스

- 이 저장소의 코드: GPL-3.0 (`LICENSE`)
- `framedata.json`: [FAT](https://github.com/D4RKONION/FAT)의 SF6 프레임 데이터를 줄이고 필드를 더한 것, GPL-3.0
- `combos.json`, `gaps.json`: [SuperCombo Wiki](https://wiki.supercombo.gg/w/Street_Fighter_6)의 콤보와 프레임 표에서 옮긴 것. 잉그리드 콤보 일부는 직접 정리한 것
- `movenames.json`: 한국어 기술 이름. 철자는 [나무위키 '스트리트 파이터 6/기술표'](https://namu.wiki/w/스트리트%20파이터%206/기술표)를 따름
- `guides.json`: 공략 글의 요지를 새로 쓴 것. 원문 주소는 파일 안에 있음
- `mp4box.mjs`: [mp4box.js](https://github.com/gpac/mp4box.js), BSD-3-Clause (`LICENSE-mp4box.txt`)

Street Fighter 6은 CAPCOM의 게임이며, 이 페이지는 CAPCOM과 관계없는 개인 제작물임.
