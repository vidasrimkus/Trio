# Later carbs (CUSTOMIZATIONS §13) — deferred review items

- History labels the later row "Fat / Protein" (`HistoryRootView+Meals.swift`); cosmetic.
- Bolus button reads "Log Meal" / "Log FPU" when only later carbs are added (`TreatmentsRootView.swift`); cosmetic.
- History edit/delete on the later row is disabled while Fat and Protein Conversion is off; the parent row still works.
- A failed batch insert only `debugPrint`s (upstream `saveFPUToCoreDataAsBatchInsert`); no user feedback.
- A backdated meal can put the later entry in the past, where it counts at once (same as upstream FPU).
- Upstream: Nightscout `updateCarbsAsUploaded` matches `id IN` against `fpuID`, so FPU rows are re-POSTed each
  upload (Nightscout upserts, no duplicates); not ours to fix.
- No test drives `TreatmentsStateModel.saveMeal` or `History.updateEntry` end to end (storage paths are tested).
