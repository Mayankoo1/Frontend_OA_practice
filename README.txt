FRONTEND OA PRACTICE STUDIO V4.0 — OBSIDIAN GOLD INTELLIGENT IDE

DEPLOY
1. Back up your existing progress using Backup on the live website.
2. Extract index.html from this ZIP. Replace the existing root index.html in your GitHub Pages repository. Commit and wait for successful deployment. Refresh the existing URL.
3. To try locally, open index.html in a modern browser. Some browser APIs may require a hosted origin.

WHAT IS NEW
- Run checks: separate sandbox for the selected question; 158 sample-test assertions evaluated in a starter-code smoke scan across all 43 questions. Some checks cover only part of a sample test; REVIEW is not PASS.
- Expand a test to see original criteria, actual and expected assertion values, assertion duration, and failure evidence. Older checks use boolean predicates and DOM snapshots.
- Submit solution: stores the code snapshot and verification result locally. All sample tests verified means the available complete assertions/manual checks passed; not an official OA grade.
- Console: filters, warnings, errors, timestamps, duplicate grouping, bounded object inspection, console.table, timing, supported script.js line navigation, error hints, export and preserve logs.
- Submissions: restore code or export records; up to 60 total, subject to a 1.5 MB history budget and local browser quota. Original progress Backup does not contain submission history; use Export all separately.

LIMITS
- The original 43 question data records and 215 sample cases are unchanged. Remaining criteria require manual review; some assertions use synthetic events and a fixed 1000x650 sandbox. Q20 uses a controlled users.json/404 fixture in tests only; live preview still uses the actual authored fetch code.
- A suite starts fresh, but its actions can be sequential. Test duration is assertion evaluation time, not application performance.
- Static client-side verification is for practice, not tamper-proof assessment. Browser isolation cannot guarantee interruption of synchronous infinite loops.
- Native URL navigation was blocked in the test environment; Chromium testing used loaded HTML and simulated local storage. Actual GitHub Pages persistence was not tested. Full correct implementations of all questions have not been independently validated.
- Advanced DOM inspector, network/performance panels, hidden server-side tests and custom-test authoring are not included in this priority release.
