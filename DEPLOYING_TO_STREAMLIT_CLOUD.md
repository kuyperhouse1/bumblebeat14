# Deploying to Streamlit Cloud (Wellness Build)

These steps update copy/labels to the **general-wellness** lane and add a user-facing result label (**Consistent / Slightly changed / Changed**).

## 1) What changed
- App title → “Bumblebeat — Heart-Sound Journal (Wellness)”
- Disclaimers → “Not for diagnosis, treatment, or disease monitoring.” (header + footer)
- Results → shows a **Result** label mapped from internal status:
  - Similar → **Consistent**
  - A little different (pending) → **Slightly changed**
  - Different (needs confirm) → **Changed**
- Added friendly explanation under the result and improved wording on baseline/check-in sections.
- No algorithm changes.

## 2) Files to commit
- Replace your app files with the versions in this bundle:
  - `bumblebeat_streamlit_app_v2_3_3.py`
  - `bumblebeat_streamlit_app_v2_3_3_hotfix.py`
- Add docs (optional but recommended): `docs_bundle/` (contains README, ONBOARDING, RESULTS, REGULATORY_SAFETY, etc.)

## 3) Local test
```bash
pip install -r requirements.txt
streamlit run bumblebeat_streamlit_app_v2_3_3.py
```

## 4) Streamlit Cloud
- Push these changes to GitHub.
- In Streamlit Cloud, set **App file** to `bumblebeat_streamlit_app_v2_3_3.py` (or keep your existing setting if it already points there).
- Deploy. No secrets or environment variables are required.

## 5) Notes
- This build is **copy-only**: the classification thresholds and logic are unchanged.
- The UI shows a user-facing label and wellness disclaimers, per your regulatory intent.
- The `docs_bundle/` directory includes `i18n/UI_STRINGS.json` for future externalized strings (not yet wired into the code).
- Timestamp: 2025-08-09 22:45 CDT
