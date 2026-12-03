## Knou calendar v1.6.8 — Final exam events fixed

### What's new
- **Fixed final exams not being added to the calendar.** KNOU announces exam times as `2026.12.04. 17:30-18:45`, a format the extension could not read. Exam events are now created at the announced time.
- **Exam room and session** are included too: the event location is the official campus name (searchable on maps), and the description starts with `시험장: 대전/충남지역대학 407호` (exam room) and `차시: 5차` (session). The popup's upcoming list shows them as well.

### How to update
Extract `knou_calendar_chromium.zip` one level above the folder your browser loads, overwrite, press reload (↻) on the extensions page, then **동기화 확인 → 반영** (Check sync → Apply). The preview shows the exam events as **add**. The widget is unchanged (v1.2.0).

### Assets
- `knou_calendar_chromium.zip`: for Chrome, Edge, Whale, and Opera.
- `knou_calendar_firefox.zip`: package for Mozilla signing (Firefox).
- `KnouWidget.js`: the iPad/iPhone Scriptable widget script (v1.2.0).
