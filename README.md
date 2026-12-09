# 찬찬파파 데일리 (daily)

아이폰 사파리에서 열고 **홈 화면에 추가**해서 매일 아침 한눈에 보는 대시보드입니다.

- 주소: https://k01085961009-prog.github.io/pickle-meeting-room/daily/
- 파일: `index.html` · `data.json` · `apple-touch-icon.png`
- 개인정보 없음: 날씨(지역), 공개 증시·환율, 구단 소식, 상품 시세, 음악 링크만 담습니다.

## 매일 갱신하는 방법

`data.json`만 새 값으로 바꿔서 push하면 앱은 열 때마다(그리고 10분마다) 새 데이터를 받아 그립니다.
`index.html`은 그대로 두어도 됩니다.

로또 카드는 원본 상태(`work/archive/lotto_state.json`)만 고친 뒤 아래 스크립트를 돌리면 `data.json`의 `lotto` 블록이 다시 만들어집니다(번호 범위·중복·개인정보 검사 포함).

```bash
python3 work/archive/build_daily_lotto.py            # data.json 갱신
python3 work/archive/build_daily_lotto.py --dry-run  # 바뀔 블록만 확인
```

```bash
git add daily/data.json
git commit -m "daily: 2026-12-01 데이터"
git push origin main
git push origin main:gh-pages   # gh-pages 브랜치가 실제로 서빙됨
```

`data.json` 항목

| 키 | 내용 |
| --- | --- |
| `date` / `dateLabel` / `updatedLabel` / `greeting` | 오늘 날짜 표기 |
| `weather` | `place`, `now{temp,feels,cond,humidity,wind,obs}`, `hi`, `lo`, `precip`, `dust[]`, `days[]`, `attribution[]` |
| `market` | `krx[]`, `us[]`, `futures[]`, `fx[]` — 각 항목 `{name, value, dar, change, dir:'up'|'down'}` |
| `lotto` | `roundLabel`, `drawDate`, `drawLabel`, `status`, `statusKind:'wait'|'done'`, `games[{id, numbers[6], matched?[]}]`, `last?{roundLabel, drawDate, game, numbers[], matched[], result, prize}`, `routine[{when, what}]`, `note` — 번호 공은 1~10 노랑·11~20 파랑·21~30 빨강·31~40 회색·41~45 초록, `matched`는 ✓ 표시 |
| `papers` | `asOf`, `note`, `groups[{headline, papers[], photo?, lines[{paper,text,url?}], note?}]` — 신문 1면 이슈와 신문사별 제목 |
| `lions` | `asOf`, `items[{label,text}]` |
| `kayano` | `total`, `totalNum`, `target`, `targetNum`, `gap`, `standard{price,fees}`, `quick`, `overseas`, `checked` |
| `suno` | `note`, `songs[{title, meta, tracks[{dur,url}]}]` |
