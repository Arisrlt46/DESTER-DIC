# DESTER

**An AI route planning studio that lets one person do the work of an airline network planning team.**

NYU Shanghai Digital Innovation Challenge 2026 · Theme: OPC, One Person Company · Track 01: AI-Native Business
Aris Rault, Duke Kunshan University · ar846@duke.edu · Individual entry

## Submission

| Item | Link |
|---|---|
| Proposal (PDF) | [`DESTER_Proposal.pdf`](DESTER_Proposal.pdf) |
| Pitch video (MP4, 3 to 5 min) | [`DESTER_Pitch.mp4`](DESTER_Pitch.mp4) (backup link: https://duke.box.com/s/5yyeodsjazir8fcuv4bb3az3b2opdb06 ) |
| Demo video (MP4, no voice) | [`DESTER_Demo.mp4`](DESTER_Demo.mp4) |
| Prototype | The DESTER route engine and dashboard, below |

## What DESTER does

You ask one question, for example "Which new route should Plattsburgh pitch?". A chain of AI agents does the work of a planning team:

1. **Scout** finds airport pairs with real travel but no nonstop.
2. **Researcher** scores seven hidden demand tests, each with a source.
3. **Analyst** runs the DESTER engine on US government flight data.
4. **Risk desk** stress tests 96 assumption mixes.
5. **Writer** drafts a one-page route card and airline pitch.
6. **Checker** rejects any number without a source before you see it.

You read, edit and sign off.

## Prototype: the DESTER engine (working today)

A five-layer Python pipeline on Bureau of Transportation Statistics data (DB1B, T-100, Form 41) with a Streamlit dashboard: featured markets, any custom airport pair run live, and a catalogue of 934 US markets.

### Run it

```bash
git clone https://github.com/Arisrlt46/Dester-.git
cd Dester-
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
streamlit run dashboard/app.py
```

The app opens at http://localhost:8501. No API keys are needed for the dashboard.

## Status

- Built: route engine, dashboard, 934-market catalogue, working paper.
- Stage II: agent chain, Checker agent and route card page (see Section 6 of the proposal).
