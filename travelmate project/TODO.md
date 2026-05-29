# TODO.md

## Voice Memory feature
- [ ] Inspect `index.html` for current diary upload + diary loader structure.
- [ ] Add Diary UI for voice recording (record/stop + timer).
- [ ] Implement MediaRecorder logic with 30s max, capture Blob.
- [ ] Upload audio Blob to Firebase Storage: `trips/{tripId}/voice/`.
- [ ] Save Firestore entry in `trips/{tripId}/diary` with `type: 'voice'` + `audioUrl`.
- [ ] Update diary rendering to support both photos and voice entries in `diary-photos-grid`.
- [ ] Add inline play controls + basic CSS.
- [ ] Quick manual test checklist in browser.

