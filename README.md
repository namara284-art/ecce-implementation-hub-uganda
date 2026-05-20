# ECCE AI Hub Uganda — Parent Safe Centre Guide Build

This build adds the third tool:

## Tool 1
ECCE AskDesk

## Tool 2
Is My Centre Ready?
ECCE Standards & Licensing Readiness Checker

## Tool 3
Is This Centre Safe for My Child?
Parent Safe Centre Guide

The Parent Safe Centre Guide includes:
- 20 parent-facing safety questions
- Safety score
- Guidance categories
- Questions to ask the centre
- Warning signs to watch for
- Downloadable parent checklist
- Child protection caution

Menu order:
1. Home
2. About
3. What to Expect
4. Use the Tool
5. Is My Centre Ready?
6. Is This Centre Safe for My Child?
7. FAQs
8. Resources
9. Feedback
10. Support

Render settings remain:

Build Command:
```bash
python -m pip install --upgrade pip setuptools wheel && pip install -r requirements.txt
```

Start Command:
```bash
python -m uvicorn app:app --host 0.0.0.0 --port $PORT
```

Leave Pre-deploy Command empty.
Leave Root Directory empty.
