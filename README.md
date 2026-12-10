# SVT Grade Pro — Android source project

## Configuration fixed from the user's choices
- Android application.
- French / Arabic interface toggle.
- Exactly 20 questions.
- Exactly four answers per question: A, B, C, D.
- Camera/document scanner workflow, one sheet per scan.
- Weighted grading: each question has an editable point value; the maximum is the sum of the 20 values.
- Local persistence with Room/SQLite. No account or cloud synchronization.
- Student roster with full name, class, and Massar code.
- Review/edit detected answers before saving a grade.
- CSV export for Excel.
- In-app PDF answer sheet generator.

## Open the project
1. Install Android Studio (current stable release).
2. Open this folder as a Gradle project. Room code generation is configured with Kotlin KAPT.
3. Sync Gradle dependencies.
4. Run on a physical Android phone (document scanner needs Google Play services).

## Important engineering notes
- The scan flow uses Google ML Kit Document Scanner to capture, crop and rectify one page.
- `OmrEngine` samples the 80 fixed bubble locations on the generated sheet. This is an initial OMR implementation tied to `AnswerSheetPdf`; it must be calibrated against printed sheets and tested across phone cameras, lighting, pen types, scan resolutions and filled/erased/double-marked bubbles before classroom deployment.
- The review screen is intentionally mandatory: never accept a low-confidence or ambiguous OMR read without human verification.
- Student identity is selected manually after scanning; OCR of the handwritten name/Massar code is not implemented.
- The PDF layout and OMR coordinates are paired. Do not alter one without recalibrating the other.
- Local database is app-private. Uninstalling the app or clearing app data removes its records. Export results regularly.
- This workspace does not contain Android SDK/Gradle, so an APK could not be built or device-tested here. The delivered artifact is the Android Studio source project, not an installable APK.

## Next validation steps
Print the PDF at 100% scale (no fit-to-page), fill sample sheets using dark pen, scan on multiple Android phones, compare all 20 answers against ground truth, then tune the thresholds in `OmrEngine.kt`.

## Règle de pénalité (mise à jour)
- Une réponse correcte rapporte le nombre de points défini pour la question.
- Une réponse fausse entraîne une pénalité fixe de **1 point**.
- Une réponse laissée blanche ne rapporte rien et n'entraîne aucune pénalité.
- La note finale ne peut pas être inférieure à 0.
