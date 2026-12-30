# Bilingual Homework Coach — plan

## Understanding
Build a family-friendly Reachy Mini app that helps a student practice spelling words from a worksheet. A parent selects or captures a word sheet and the practice language, checks the extracted word list, then starts a session. Reachy reads one word aloud at a time; the student signals when ready for the next word. At the end, the student presents their written answers for checking and receives a score and corrections.

## Proposed technical approach (pending choices)
- Prefer a Reachy Mini JS Live/Web app unless local/offline operation is important; use the supported Reachy Mini SDK and host shell.
- Provide a parent review/edit step for words extracted from a photo, since multilingual OCR can misread worksheets.
- Speak words sequentially in the selected language using browser speech synthesis, with a clear repeat-word action and a large “Done / next word” control.
- Allow the completed answer sheet to be photographed or uploaded, then compare recognized answers to the source list. Show the per-word result, score, and corrections; make uncertain handwriting recognition easy to review rather than silently treating it as wrong.
- Keep camera/microphone use explicit and request access only when needed. Do not send worksheet images to a service unless the user chooses an approach that requires it.

## Decisions needed before scaffolding
Please fill in or reply with these choices:

1. **App type** — JS Live/Web (recommended; browser-based, internet/Hugging Face account needed) or Python (local/on-robot; better fit for offline/private workflows)?
   - Answer: 
2. **Worksheet and answer capture** — take photos with a phone/tablet camera, upload photos, or support both? For the student’s completed work, should checking use a photo of handwriting, typed answers, or both?
   - Answer: 
3. **Languages** — which languages should the first version support? Should each session use one target language, or mix languages word-by-word?
   - Answer: 
4. **Student flow** — is a large on-screen “I’m done” button the preferred way to move to the next word, or should voice confirmation also be supported?
   - Answer: 
5. **Grading** — should accents/diacritics and capitalization be required? For uncertain handwriting recognition, should the app ask the parent/student to confirm the OCR result before scoring?
   - Answer: 

I will wait for your answers/approval before creating the app scaffold or implementing features.
