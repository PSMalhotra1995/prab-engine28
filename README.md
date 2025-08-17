
# PRAB Engine v28 — CUH Neurosurgery (Locked Rules)

**Key v28 behaviour:**
- **Missing info is completely suppressed** unless a decision-changing trigger exists:
  - Operative path considered → ask for pre-op bundle (FBC, Coag, U&E, G&S) ± DOAC last dose.
  - Infection suspected → CRP/WCC/Temp ± cultures, wound status, source.
  - CES suspected → post-void bladder scan (PVR) if not provided.
- First line always **Age + Sex** (e.g., `78F`, `65M`). If sex unknown → `Age 78`.
- Concise **Imaging summary** (≤2 lines). Always a **blank line** after Imaging before triage/plan.
- Triage line shown **only** with plan; exact: `Triage Status – 🔴/🟠/🟢`.
- Anonymous workflow (no name prompts).

## Run
```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```
