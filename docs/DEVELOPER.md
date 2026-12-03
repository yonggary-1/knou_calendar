# 개발자 문서

Knou calendar를 직접 빌드하거나, 자신의 구글 OAuth 클라이언트로 바꿔 쓰려는 경우를 위한 문서입니다.

## 폴더 구조

| 경로 | 내용 |
|---|---|
| `src/` | 확장 소스 (manifest 템플릿, 백그라운드, 팝업, 설정 화면) |
| `src/lib/` | 핵심 로직 — `knou.js`(MyKNOU 읽기), `nuxt.js`(Nuxt payload 해석), `schedule.js`(일정 변환·비교), `gauth.js`(구글 인증), `gcal.js`(Calendar API), `dropbox.js`(위젯용 Dropbox 내보내기), `sync.js`(동기화 흐름) |
| `src/config.json` | 빌드에 내장할 구글 OAuth 클라이언트 ID |
| `src/chromium_key.txt` | Chromium 확장 ID를 고정하는 **공개키** (비밀 아님) |
| `build.js` | `dist/chromium`, `dist/firefox` 생성 후 `tools/pack.js`로 첨부 zip까지 만듦 |
| `tools/pack.js` | 릴리즈 첨부 zip 두 개 생성 (Node 기본 모듈만 사용) |
| `test/run_test.js` | 저장한 MyKNOU 대시보드 HTML로 파서·일정 변환 점검 |
| `test/dropbox_test.js` | 가짜 Dropbox로 내보내기·과제 메모 양식·위젯 배포·편집기 저장/충돌 점검 (네트워크 사용 안 함) |
| `test/scope_test.js` | 확장과 위젯의 과제 메모 해석·저장 규칙이 같은지 위젯 스크립트와 직접 비교 |
| `src/lib/scope.js` | 과제 메모 `knou_scope.txt` 해석·저장 (위젯과 같은 규칙) |
| `src/lib/scopestore.js` | 과제 메모의 브라우저 저장소 (`storage.sync`, 조각 저장) |
| `src/lib/memo.js` | 과제 메모의 원본 결정(Dropbox / 브라우저), 백업, 다시 연결 때 올리기·충돌 |
| `test/memo_test.js` | 브라우저 저장·백업·끊김·다시 연결·충돌 시나리오 점검 |
| `test/harness.js` | 테스트 공용 가짜 저장소(storage.sync 한도 흉내)·가짜 Dropbox |
| `src/editor/` | 과제 메모 편집기 화면 |
| `src/widget/KnouWidget.js` | 아이패드·아이폰 Scriptable 위젯 스크립트 (빌드에 포함, 릴리즈 첨부) |

## 빌드 (Windows, Node.js 18 이상)

```
winget install OpenJS.NodeJS.LTS
cd C:\경로\knou_calendar
node build.js
```

- `dist\chromium` — Chrome·Edge·웨일·오페라용 (확장 ID `akolhboefakmfcodlklbicmaiplebfgp`로 고정)
- `dist\firefox` — Firefox 140 이상용
- `dist\knou_calendar_chromium.zip` — 릴리즈 첨부용. 최상위에 `knou_calendar_chromium\` 폴더가 하나 있음
- `dist\knou_calendar_firefox.zip` — 릴리즈 첨부용. `manifest.json`이 최상위 (Mozilla 서명 제출 형식)

> 릴리즈할 때는 두 zip을 손으로 묶지 말고 `node build.js`가 만든 것을 그대로 쓰세요. 손으로 묶다가 구조가 달라진 적이 있습니다(1.4.0).

## 점검

MyKNOU 대시보드(m.knou.ac.kr)를 `Ctrl+S`로 저장한 뒤:

```
node test\run_test.js "C:\경로\저장한_대시보드.html"
```

Dropbox·과제 메모 점검:

```
node test\dropbox_test.js
node test\memo_test.js
node test\scope_test.js
```

> 저장한 대시보드 HTML에는 이름·학번·이메일이 들어 있습니다. **저장소에 올리지 마세요.** (`.gitignore`로 막혀 있습니다)

## 자신의 구글 OAuth 클라이언트 쓰기

1. https://console.cloud.google.com/ 에서 새 프로젝트를 만듭니다. 이름에 밑줄(`_`)은 쓸 수 없습니다.
2. **Google Calendar API**를 사용 설정합니다.
3. **Google 인증 플랫폼 → 시작하기**: 앱 정보, 대상 **외부**, 연락처를 입력합니다.
4. **대상(Audience) → 테스트 사용자**에 사용할 Gmail을 추가합니다. 테스트 단계에서는 여기 등록된 계정만 연결할 수 있습니다(최대 100명).
5. **클라이언트 → 클라이언트 만들기**
   - 유형: **웹 애플리케이션**
   - 승인된 리디렉션 URI:
     - Chromium: `https://akolhboefakmfcodlklbicmaiplebfgp.chromiumapp.org/`
     - Firefox: 확장 설정 → 고급에 표시되는 `https://….extensions.allizom.org/`
6. 발급된 클라이언트 ID를 `src\config.json`에 넣고 다시 빌드합니다.
   ```json
   { "clientId": "1234567890-xxxx.apps.googleusercontent.com" }
   ```
   빌드하지 않고 확장 설정 → **고급**에 직접 입력해도 됩니다. 이 경우 직접 입력한 값이 내장 ID보다 우선합니다.

권한 범위는 기본적으로 `calendar.app.created`입니다. 즉 확장이 직접 만든 캘린더에만 접근하고, 다른 캘린더는 읽지 않습니다.

## Dropbox 내보내기 (위젯용)

`lib/dropbox.js`가 담당합니다. 앱 키는 `src/config.json`의 `dropboxAppKey`로 내장하고(`build.js`가 `KS.env.dropboxAppKey`로 넣음), 설정 → 고급의 `settings.dropboxAppKey`가 있으면 그쪽을 씁니다(`KS.effectiveDropboxKey`). PKCE 방식이라 앱 시크릿은 어디에도 넣지 않습니다.

- **화면** (1.6.5~): 연결·해제는 설정의 **1. 계정**(`#acctDropbox`)에서만 합니다. 팝업 윗줄의 `#stDbx`는 표시만 합니다(녹색 = 연결됨, 빨강 = 연결 안 됨·내보내기 실패). 연결됨이면 주 버튼 이름이 `동기화 확인 & Dropbox 내보내기`가 됩니다. 내보내기는 `markDone`에서 자동으로 실행되므로 별도 버튼은 없습니다.
- **숨김**: 설정의 "연결하지 않을 때 팝업에서 Dropbox 숨기기" 체크 → `settings.dropboxHidden`(바로 저장). 백그라운드 `status()`의 `dropbox.hidden`은 **연결 안 됨이면서 숨김일 때만** 참입니다. `connectDropbox`가 성공하면 숨김을 풀고 바로 `exportAgenda`를 한 번 부릅니다. 이 처리는 백그라운드에서 하므로 팝업이 닫혀도 끝까지 진행됩니다.

### 내장 Dropbox 앱 (htxa03bfx70wl6i)

[Dropbox App Console](https://www.dropbox.com/developers/apps)에 만든 **Scoped access · App folder** 앱입니다.

- Permissions: `files.content.read`, `files.content.write`
- 앱 이름은 `KnouWidget`이고, 파일은 사용자 Dropbox의 `Apps\KnouWidget\`에 생깁니다.
- Redirect URIs (세 개 모두 등록)
  - Chromium 계열: `https://akolhboefakmfcodlklbicmaiplebfgp.chromiumapp.org/` (`chromium_key.txt`로 고정된 ID)
  - Firefox: `https://1d7b9eef5f79d53ebe1a136a2d2775845bb15396.extensions.allizom.org/` (`knou_calendar@yonggary.local`의 SHA-1)
  - 위젯(Scriptable): `scriptable:///run/KnouWidget` (스크립트 이름이 반드시 `KnouWidget`)
- 개발 단계(Development) 앱이라 연결할 수 있는 사용자 수에 제한이 있습니다. 배포 범위가 넓어지면 Dropbox에 Production 신청이 필요합니다.
- 확장 ID나 Gecko ID를 바꾸면 위 Redirect URI도 함께 바꿔야 합니다.
- 위젯(Scriptable 등)도 **같은 앱 키**로 PKCE 인증을 받아야 같은 앱 폴더의 파일을 읽을 수 있습니다.

### 직접 만든 앱을 쓸 때

같은 방식(Scoped access · App folder, 위 두 권한)으로 앱을 만들고, 설정 → 고급에 표시된 리디렉션 주소를 Redirect URIs에 등록한 뒤 앱 키를 고급에 입력합니다. 이미 연결한 사용자는 연결할 때의 앱 키(`ks_dropbox.appKey`)로 계속 갱신하므로, 키를 바꾸면 **다시 연결**해야 합니다.

### 동작

- **인증**: `identity.launchWebAuthFlow` + PKCE(S256), `token_access_type=offline`. 리디렉션 URI는 구글과 같은 `identity.getRedirectURL()`입니다. 갱신 토큰은 `storage.local`의 `ks_dropbox`, 접근 토큰(약 4시간)은 `storage.session`의 `ks_dbx_token`에 둡니다.
- **호출 시점**: `sync.js`의 `markDone`(반영 완료, 또는 변경 없음). **예외는 하나**뿐으로, 과제 메모 편집기에서 저장한 직후입니다(`saveScope` → `exportAgenda`). 이때는 MyKNOU를 다시 읽지 않고 저장된 `ks_agenda`에 새 `notes`만 붙여 내보냅니다. 연결하지 않았으면 아무것도 하지 않습니다. 실패해도 예외를 던지지 않고 `ks_dbx_last`에 기록합니다.
- **내보내기 순서** (`exportAgenda`): ① `knou_scope.txt` 양식 확인(`ensureScopeTxt`) → ② txt를 읽어 `notes` 만들기(`readNotes`, 실패하면 `notes` 없이 진행) → ③ `knou_agenda.json` 덮어쓰기 → ④ 위젯 스크립트 확인(`ensureWidget`, 실패해도 내보내기는 성공).
- **rev 읽기**: `get_metadata`로 rev를 먼저 받고 `download`에 `path: "rev:<rev>"`를 넘겨, 내용과 rev가 어긋나지 않게 합니다(브라우저에서는 `Dropbox-API-Result` 헤더를 읽을 수 없는 경우가 있어서).
- **권한**: 앱 폴더 범위만 씁니다. Dropbox API는 CORS를 지원하므로 `host_permissions`를 추가하지 않았습니다.
- **경로**: `Dropbox-API-Arg` 헤더는 ASCII만 허용하므로 파일 이름은 모두 영문입니다.

### 파일 형식 (`format: 1`)

`knou_agenda.json` — 동기화할 때마다 덮어씀:

```json
{
  "format": 1,
  "generator": "Knou calendar 1.4.0",
  "savedAt": "2026-11-05T05:00:00.000Z",
  "semester": "2026-2",
  "courses": ["행정학개론", "경영학원론"],
  "items": [
    { "course": "행정학개론", "kind": "final", "label": "기말평가", "detail": "과제물",
      "start": "2026-11-10T09:00:00+09:00", "end": "2026-11-20T18:00:00+09:00", "place": "", "due": true }
  ]
}
```

- `kind`: `class`(출석수업), `mid`, `final`, `formative`. `label`은 화면 표시용(`중간평가`, `기말평가`, `기말시험` 등)입니다.
- `due: true`면 `end`가 마감 시각, `false`면 `start`~`end`가 수업·시험 시간입니다. 시각은 모두 `+09:00`입니다.
- 형성평가는 `course`가 `형성평가`입니다.

- 1.6.0부터 과제 메모를 해석한 필드가 붙습니다. `format`은 1 그대로이며, 메모를 못 읽었으면 세 필드 모두 뺍니다.

```json
{
  "notes": {
    "인간과사회": { "mid": "", "final": "교재 3장의 …\nA4 3쪽 내외, …", "memo": "교재 2026 개정판 사용" }
  },
  "notesRev": "<knou_scope.txt의 Dropbox rev>",
  "notesSavedAt": "2026-11-11T05:00:00.000Z"
}
```

### 과제 메모 `knou_scope.txt` (1.6.0~)

해석과 저장은 `lib/scope.js`가 맡습니다. **위젯 `KnouWidget.js`의 `parseScopeTxt` / `memoOf` / `scopeToTxt`와 글자 하나까지 같아야 합니다.** 한쪽만 고치면 확장과 위젯이 번갈아 저장할 때 파일이 흔들리므로 반드시 둘 다 고치세요. `test/scope_test.js`가 위젯 스크립트에서 세 함수를 직접 꺼내 결과를 비교합니다.

- **읽기**: BOM 제거, `\r?\n`로 나눔. 공백을 모두 지운 값이 과목명(공백 지운 값)과 같은 줄이 과목 제목입니다. `^(중간평가|기말평가|기말시험|중간|기말)\s*[:：]\s*(.*)$`가 평가 표시이고, `중간…`이면 중간평가, 나머지는 기말평가입니다. 표시부터 다음 표시나 다음 과목 전까지가 내용입니다. 과목 제목 바로 아래, 표시 앞의 줄은 과목 메모이고, 첫 과목 위의 줄은 머리말입니다. 같은 과목·같은 종류가 두 번 나오면 빈 줄 하나를 사이에 두고 이어 붙입니다.
- **저장 모양**: 머리말 → 빈 줄 → 과목마다 `과목명` / 과목 메모(있을 때만) / `중간평가: …` / `기말평가: …` / 빈 줄. 내용이 비어도 평가 줄은 남깁니다. LF, UTF-8, BOM 없음입니다.
- **양식**: 파일이 없을 때만 `<학기>학기 과제 메모 — 첫 과목명 위에 적은 내용은 위젯에 나오지 않습니다.` 머리말과 빈 평가 줄로 만듭니다.
- **학기 전환**: 머리말 **첫 줄 맨 앞의 `YYYY-N학기`**가 지금 학기와 다를 때만 `/archive/knou_scope_<학기>.txt`로 옮기고 새 양식을 만듭니다. 머리말이 없거나 학기를 못 읽으면 손대지 않습니다.
- **편집기** (`editor/editor.html`): 팝업 [📝 과제 메모](1.6.2부터 항상 보임)로 엽니다. Dropbox 모드일 때: 열 때마다 `scopeLoad`로 최신 내용과 rev를 받고, `scopeSave`는 `mode: update(rev)`(파일이 없으면 `add`)로만 저장합니다. 409 `conflict`이면 덮어쓰지 않습니다. 이때 내가 바꾼 칸만 txt 모양으로 보여 주고 클립보드에 복사한 뒤, "새 내용 불러오고 내 변경 다시 채우기"를 고르면 **내가 바꾼 칸만** 새 내용 위에 다시 채웁니다.
- 옛 `knou_scope.json`은 만들지 않고 지우지도 않습니다. txt가 없고 브라우저 메모도 없을 때 편집기의 시작값으로만 씁니다.

### 과제 메모의 브라우저 저장 (1.6.2~)

`lib/memo.js`가 원본을 정하고, `lib/scopestore.js`가 `storage.sync`에 씁니다.

| mode | 조건 | 원본 | 저장 |
| --- | --- | --- | --- |
| `local` | Dropbox 연결 안 함 | 브라우저 | 브라우저 (`dirty: true`) |
| `dropbox` | 연결됨, 읽기 성공 | `knou_scope.txt` | Dropbox(rev 확인) 후 브라우저에 백업(`dirty: false`, `baseRev` = 새 rev) |
| `backup` | 연결됨, 읽기 실패(네트워크·인증) | 브라우저 백업 | 브라우저 (`dirty: true`, `baseRev` 유지) |

- **기록**: `ks_scope_meta` = `{ v: 1, n, semester, savedAt, dirty, baseRev }`, 내용은 `ks_scope_0`…`ks_scope_<n-1>`(조각마다 UTF-8 6,000바이트 이하, JSON 이스케이프 몫 포함). 조각을 먼저 쓰고 meta를 나중에 씁니다. 조각이 하나라도 빠지면 `get()`은 null(깨진 내용을 쓰지 않음). 용량 초과는 `SCOPE_QUOTA` 오류. `storage.sync`가 없는 환경에서는 `storage.local`.
- **백업 갱신**: Dropbox에서 읽을 때마다(`readNotes`, 편집기 열기) 내용·rev가 다르면 백업합니다. 단 `dirty`이면 덮어쓰지 않습니다.
- **다시 연결** (`reconcile`, Dropbox에서 읽은 직후): `dirty`이고 ① txt 내용이 같으면 깨끗한 백업으로, ② txt가 없거나 rev가 `baseRev`와 같으면 브라우저 내용을 `update(rev)`로 올림, ③ 그 밖에는 `ks_scope_conflict`를 남기고 아무것도 덮어쓰지 않습니다. 편집기가 충돌을 보여 주고 `scopeResolve { choice: 'dropbox' | 'local' }`로 정합니다. 버리는 브라우저 내용은 `storage.local`의 `ks_scope_discarded`에 보관합니다. 충돌을 고르지 않고 Dropbox 쪽에 저장해도 같은 곳에 보관합니다.
- **로컬 저장 충돌**: 열 때 받은 `savedAt`(`version`)과 지금 기록의 `savedAt`이 다르면(다른 창·다른 PC가 먼저 저장) 저장하지 않습니다.
- **학기 전환**: 기록의 `semester`가 지금 학기와 다르면 `storage.local`의 `ks_scope_archive_<학기>`로 옮기고 지웁니다.
- **txt 생성**: `ensureScopeTxt`는 txt가 없으면 이번 학기 브라우저 기록으로 만듭니다(없으면 빈 양식). 학기 전환으로 새로 만들 때는 항상 빈 양식입니다.
- **캘린더 설명란** (`memo.notesForCalendar`): 연결됨 → Dropbox(15초 제한), 못 읽거나 연결 안 함 → 브라우저 기록, 그것도 없으면 `ks_notes` 캐시.
- **txt 내보내기** (편집기): `KS.scope.scopeToTxt`로 화면 내용을 만들어 Chromium은 `showSaveFilePicker`, Firefox는 `downloads.download({ saveAs: true })`(빌드가 Firefox manifest에만 `downloads` 권한을 넣음), 둘 다 없으면 `<a download>`로 저장합니다. 파일 이름 `knou_scope_<학기>.txt`, LF.

### 기말시험 (1.6.8)

- 일시: `timeScheFin`. 2026-12 대시보드는 `2026.12.04. 17:30-18:45`처럼 날짜 한 번에 시작·끝 시각을 줍니다. `parsePeriod`가 `SAME_DAY_RE`로 이 꼴을 `2026.12.04 17:30-12.04 18:45`로 바꿔 읽습니다. 공지 전에는 이 칸이 빈칸(`" "`)이라 일정이 만들어지지 않습니다.
- 장소·차시: `lectExrmNm`("대전/충남지역대학 407호") → `final.place`, `dgeFin`("5차") → `final.round`. DOM 경로에서는 기말평가 칸의 `장소`·`차시`. `examRoom`이 지역대학 부분을 `resolvePlace`로 정식 명칭(`한국방송통신대학교 대전충남지역대학`, 설정의 장소 바꾸기 적용)으로 바꿔 일정 위치에 넣고, 원문은 설명란 첫 줄 `시험장:`에, 차시는 `차시:`에 넣습니다.

### 하루짜리 평가 (1.6.6 결정)

시험형이 아니면서(`isExamType` 거짓) 제출 기간이 **하루**(`range`이고 `startDate === endDate`)인 평가(`isOneDayTask`, 대개 "출석수업 맞춤형평가")를 이렇게 다룹니다.

- **그 과목 출석수업과 같은 날** (`mergedEvals`): 따로 그룹을 만들지 않고 그 회차 출석수업 일정에 합칩니다.
  - 제목 끝에 ` · 맞춤형평가`(`shortEval`)를 붙입니다.
  - 설명란 첫 줄에 `중간평가: 출석수업 맞춤형평가 (09:00~18:00)`를 넣습니다.
  - 평가 메모(📝)는 `applyNotes`가 그 출석수업 일정에 넣습니다(`g.merged`).
  - 남은 일정도 출석수업 줄 하나로 보입니다(`detail`에 "맞춤형평가").
- **날짜가 다름**: 예전처럼 따로 넣습니다. 하루짜리라 제출기간 일정 없이 마감 일정 하나만 만듭니다.
- **시험형**(중간·기말 시험)은 하루짜리여도 합치지 않습니다.
- 1.6.5 이하에서 만든 맞춤형평가 일정은 다음 동기화 때 "삭제"로, 합쳐진 출석수업은 "교체"로 정리됩니다.

### 캘린더 설명란 (1.6.0 결정)

`schedule.build(knou, settings, notes)`가 일정 설명란 맨 위에 메모를 넣습니다. 형식은 `📝 기말평가` / `📌 과목 메모` 머리줄 + 내용, 빈 줄, `────────`, 원래 설명입니다.

| 메모 | 들어가는 일정 |
| --- | --- |
| 평가 내용(중간·기말) | 그 평가의 **제출기간** 일정(시험형은 시험 일정). **마감 일정에는 넣지 않음** — 단, 제출기간 일정이 없을 때(`showPeriod` 끔, 하루짜리 기간)는 내용이 사라지지 않게 마감 일정에 넣음 |
| 과목 메모 | 그 과목의 모든 일정(출석수업·중간·기말, 마감 포함) |

- 설명란이 약 8,000자를 넘으면 메모를 자르고 `… (전체는 위젯·편집기에서)`를 붙입니다.
- **메모만 바뀐 경우**: 일정마다 `ks_base`(메모를 넣기 전 모양의 해시)를 저장합니다. `ks_base`는 같고 `ks_hash`만 다르면 `diff`가 `update`로 분류해, 일정을 다시 만들지 않고 `PATCH`로 설명란과 해시만 고칩니다(팝업에 "메모" 칩으로 표시). 1.5.0 일정에는 `ks_base`가 없으므로 `ks_hash`를 base로 봅니다. 그래서 업데이트 직후에도 교체가 일어나지 않습니다.
- **끄기** (1.6.6~): `settings.calendarNotes === false`이면 `sync.preview`가 `notes = null`로 만듭니다. `ks_base`가 같으므로 이미 들어간 메모는 `update`(설명란만 PATCH)로 지워집니다. 기본값은 켬입니다.
- 동기화 때 메모는 Dropbox에서 새로 읽습니다(15초 제한). 못 읽으면 마지막으로 읽은 `ks_notes`를 씁니다. 못 읽을 때마다 메모를 빼면 설명란이 매번 바뀌기 때문입니다.

### 위젯 스크립트 배포

- 원본은 `src/widget/KnouWidget.js`입니다. 첫 줄 `// KnouWidget v<버전> —`과 `const WIDGET_VERSION = "<버전>";`이 같아야 하며, 다르면 `node build.js`가 멈춥니다.
- 빌드하면 확장 안(`widget/KnouWidget.js`)과 릴리즈 첨부용 `dist/KnouWidget.js`에 함께 들어갑니다. 첨부 파일 이름은 고정이라 `https://github.com/yonggary-1/knou_calendar/releases/latest/download/KnouWidget.js`가 늘 최신을 가리킵니다.
- 내보낼 때 앱 폴더의 `/KnouWidget.js`가 없거나 버전이 다를 때만 올립니다. 마지막으로 확인한 rev·버전을 `ks_widget`에 두어, rev가 같으면 내려받지도 않습니다.
- 위젯을 새 버전으로 바꾸려면 `src/widget/KnouWidget.js`만 교체하고 확장을 릴리즈하면 됩니다.
- 위젯 v1.1.0부터는 **자동 업데이트**가 됩니다. 앱에서 실행될 때 Dropbox의 `/KnouWidget.js`가 **더 높은 버전**일 때만 자기 파일(`module.filename`)을 바꿉니다. 받은 파일은 첫 줄 버전과 `WIDGET_VERSION`이 같은지, 10KB 이상인지, `Script.complete();`로 끝나는지로 확인합니다. 확장의 `ensureWidget`은 "버전이 다르면" 올리지만, 위젯은 "더 높으면"만 바꾸므로 낮은 버전으로 되돌아가지 않습니다. 새 위젯을 낼 때 첫 줄·`WIDGET_VERSION`과 함께 **파일 끝의 `Script.complete();`를 지우지 마세요.**
- 위젯 v1.2.0 (1.6.7에 포함)
  - **Parameter**: 비움 = 과목 칸 격자, `0` = 마감 순 요약, `1`·`1,2`·과목명 = 고른 과목 크게. 뒤에 크기 낱말(`크게`, `0 작게`). v1.1.x의 `a`·`b`는 없앴습니다.
  - **과목 크게(꽉 채우기)**: 메모를 줄 수 제한 없이 원래 글자 크기(14pt × 글자 크기 설정)로 넣고, 남은 높이에 맞춰 채우고 "…"로 자르는 일은 iOS 레이아웃에 맡깁니다. v1.1.2의 `FILL_ROOM`·글자 크기 자동 조정은 없앴습니다. 위젯 맨 아래의 늘어나는 빈칸을 두지 않아 칸이 아래 끝까지 찹니다.
  - **격자**: 맨 아래 한 줄에 형성평가(왼쪽)와 "외 N과목 더 보기"(오른쪽)를 함께 둡니다(`formativeLine`). 간격을 줄이고(`compact`), 줄 수 어림은 글자 폭(`charEm`)과 띄어쓰기 단위 줄바꿈(`wrapLine`), 한 줄 너비 em(특대형 19, 대형 15)으로 셉니다.
  - **과목 화면**: [과제 내용 복사] 버튼. 웹 화면 안에서 `document.execCommand("copy")`로 복사합니다(`loadHTML` 화면에는 `navigator.clipboard`가 없음). 항목이 하나면 내용만, 여럿이면 제목을 붙여 빈 줄로 나눕니다(`scopeCopyText`).
  - **위젯 쪽에서 지킬 것** (위젯 세션 인계)
    - 과목 화면을 띄운 채로 `wv.evaluateJavaScript(…, true)`를 걸어 두지 않습니다. v1.1.6 시험판에서 실제 기기의 과목 화면이 통째로 비었습니다. `showDetail`은 `await wv.present(true)`만 합니다.
    - 과목을 크게 보는 화면의 메모에 줄 수 제한이나 글자 크기 계산을 다시 넣지 않습니다. 칸 높이는 스크립트가 알 수 없습니다.
    - 위젯 Parameter는 비움·`0`·과목 번호만 씁니다. 글자로 된 화면 이름(`a`, `b`)을 다시 만들지 않습니다(사용자 결정).
- 위젯 v1.1.0은 `knou_agenda.json`의 `notes`를 우선 씁니다. `get_metadata`로 txt의 rev만 확인해서 `notesRev`와 같으면 notes를 쓰고, 다르면 txt를 직접 읽습니다. 그래서 확장은 `notesRev`에 **notes를 만든 바로 그 txt의 rev**를 넣어야 합니다(`readNotes`가 rev와 내용을 함께 읽는 이유).

## 파이어폭스 배포

일반 파이어폭스는 서명되지 않은 확장을 영구 설치할 수 없습니다.

1. `node build.js`가 만든 `dist\knou_calendar_firefox.zip`을 씁니다. `manifest.json`이 zip 최상위에 있습니다.
2. https://addons.mozilla.org/developers/ → **Submit a New Add-on** → **On your own**을 선택하고 zip을 업로드합니다.
3. 서명된 `.xpi`를 받아 설치합니다.

## 동작 요약

1. MyKNOU 대시보드 HTML의 `__NUXT_DATA__`(Nuxt SSR payload)를 해석해 수강 과목을 읽습니다.
   - 실패하면 열린 방통대 탭에서 읽고, 그것도 안 되면 화면 DOM을 읽습니다.
2. 과목별로 출석수업·중간평가·기말평가 일정 묶음을 만들고, 내용 해시를 `extendedProperties.private`에 저장합니다.
3. 전용 캘린더의 기존 일정과 묶음 단위로 비교해 추가·교체·삭제 계획을 만듭니다.
   - 교체는 새 일정을 먼저 넣고 옛 일정을 지우는 순서로 합니다.
   - 지난 학기 일정은 건드리지 않습니다.
4. 미리보기에서 사용자가 확인하면 반영하고, 팝업의 "남은 일정"을 갱신합니다.

### 팝업과 설정 화면 (1.6.5~)

- **팝업 레이아웃**: `body`는 최대 600px 세로 flex. 머리줄·상태 줄·바로가기는 고정, 가운데 `.agenda`만 남은 높이를 채우며 스크롤합니다(이중 스크롤 금지). 다시 그릴 때 `.agenda`의 스크롤 위치를 유지합니다.
- **상태 줄** (`.status .ind`): 표시만 합니다(클릭 없음). 점은 녹색/빨강 두 가지뿐입니다. 방통대 = `state.knou.status === 'ok'`, 구글 = `ks_account` 있음 그리고 `phase !== 'need_google'`, Dropbox = 연결됨 그리고 마지막 내보내기 실패 아님. 자세한 내용은 `title`.
- **구글 연결**: 설정의 **1. 계정**에서만 합니다. `connectGoogle` 메시지는 토큰만 받고(`forceInteractive`), 동기화가 `need_google`에서 멈춰 있었으면 `preview({ interactive: false, trigger: 'resume' })`로 이어 갑니다. 팝업의 동기화 버튼은 `ks_account`가 없으면 동기화 대신 `openOptions('google')`을 부릅니다. 방통대 로그인은 예전처럼 동기화 흐름(`need_knou_login` → 로그인 탭 → 자동 재시도)이 맡습니다.
- **설정 열기** (`openOptions(focus)`): `runtime.openOptionsPage()`로 열고(이미 열려 있으면 그 탭), `storage.session`의 `ks_options_focus`로 보여 줄 칸(`google`/`dropbox`/`accounts`)을 알립니다. 처음 설치하면 `accounts`.
- **결과 문구는 한 번만**: `State.set`은 `phase`나 `message`가 바뀌면 `seen: false`, `msgAt`을 새로 붙입니다. 팝업은 `!seen`이거나 자기가 이미 보여 준 `msgAt`일 때만 문구를 그리고, 처음 그릴 때 `ackMessage(msgAt)`로 `seen: true`를 남깁니다. 경고 단계(`need_*`, `error`, `preview`, `confirm_empty`)는 이 규칙과 상관없이 그대로 보입니다.
- **지난 일정**: `ks_agenda.items`에는 학기의 지난 일정도 남아 있습니다. 팝업의 [지난 일정 n건 ▾]는 `settings.pastRange`(`'2w'` 기본, `'all'`) 안에서 끝난 일정을 과목 카드 안에 흐리게(`.todo.past`, 최근 것부터) 덧붙입니다. 펼침 상태는 팝업을 닫으면 사라집니다.
- **설정 저장**: 제목 줄(`.topbar`)은 `position: sticky`이고 [저장]이 그 안에 있습니다. `formValues()`를 처음 값과 비교해 바뀐 것이 있을 때만 [저장]을 켜고 "저장하지 않은 변경 있음"을 표시하며, 닫기 전에 `beforeunload`로 묻습니다. 계정 칸(`#accounts`)은 바로 적용이라 비교에서 뺍니다. Dropbox [연결]이 고급의 앱 키를 먼저 저장하므로 그 칸은 기준값도 맞춥니다.
5. Dropbox를 연결했으면 `knou_scope.txt` 양식을 확인하고, 과제 메모를 `notes`로 붙여 `knou_agenda.json`을 내보낸 뒤, 위젯 스크립트 버전을 확인합니다. 과제 메모는 3단계의 일정 설명란에도 들어갑니다(동기화 때 Dropbox에서 읽고, 못 읽거나 연결하지 않았으면 브라우저 저장본).
