# Plan: Complete the AgentsVille Trip Planner project

## Context

This is the end-of-course project for the Udacity course "Prompting for Effective LLM Reasoning and Planning". The course docs (14.01–14.05 in the OneDrive course folder) describe the work. `project.ipynb` is the starter notebook (the docs call it `project_starter.ipynb`). Every `**********` placeholder in it has to be filled in so that:

- the ItineraryAgent (chain-of-thought) produces a valid `TravelPlan`;
- the ItineraryRevisionAgent (ReAct) revises that plan until every eval passes, including the traveler's request for "at least two activities per day";
- every rubric item in 14.05 is met.

The repo is **public**, and the course warns that the Vocareum key is "highly sensitive" and won't be reissued. The key must never appear in the notebook source or its saved outputs.

This plan is saved in the repo as `PLAN.md`.

## Feasibility check (already done against the mock data)

Trip: 2025-06-10 to 06-12, two travelers, budget 130.

- 06-10 is clear and 06-11 is partly cloudy. Every activity on those days is fine for the weather.
- 06-12 has a thunderstorm. The hiking and garden events `-0` and `-2` are outdoor-only and must be avoided. Two events still work:
  - `-1` Soundtrack Picnic (15) has an explicit indoor backup, Harmony Hall.
  - `-3` Tech & Film Night (15) is held indoors.
- A plan with 2 activities per day fits the budget, for example 20+20, 18+25 and 15+15 = 113 ≤ 130. Interest coverage also works: Yuri gets tennis, cooking and technology; Hiro gets art, music and theatre-adjacent events.

So all evals can pass, and the prompts should push the LLM toward this kind of answer.

## Project setup

### A. Python virtual environment
- Create `.venv` in the repo root with `python3 -m venv .venv`. `.venv/` is already in `.gitignore`.
- Add a `requirements.txt` with the course's pinned packages:
  - `json-repair==0.47.1`, `numexpr==2.11.0`, `openai==1.74.0`, `pandas==2.3.0`, `pydantic==2.11.7`, `python-dotenv==1.1.0`;
  - plus `jupyter`, `ipykernel` and `nbconvert` for running the notebook locally.
- `.venv/bin/pip install -r requirements.txt`.
- Register a kernel: `.venv/bin/python -m ipykernel install --user --name agentsville --display-name "AgentsVille (.venv)"`.
- The notebook's `%pip install` cell stays as it is (it's a "no changes needed" cell). With the venv active, it just confirms the pinned versions are installed.
- **Python version:** the system has Python 3.15.2. The pinned pandas 2.3.0 and numexpr 2.11.0 almost certainly have no prebuilt wheels for 3.15, so installing them would mean slow and risky source builds. `uv` is installed (`/opt/homebrew/bin/uv`), so create the venv with **Python 3.12** instead:
  - `uv venv --python 3.12 .venv`, which downloads 3.12 if it's missing;
  - `uv pip install -r requirements.txt`.

  The commands above using `python3 -m venv`/`pip` are the fallback if `uv` fails. Record the 3.12 choice in the README.

### B. README.md
A short, public-facing README with:
- **What it is:** the Udacity "Prompting for Effective LLM Reasoning and Planning" final project, and the techniques it shows (role prompting, chain-of-thought, ReAct, eval-driven feedback loop).
- **How it works:** the pipeline in a few bullets: VacationInfo → mock weather/activity APIs → ItineraryAgent → evals → ReAct ItineraryRevisionAgent → narration.
- **Setup:** create and activate the venv, `pip install -r requirements.txt`, then copy `.env.example` to `.env` and add the key. Explain the Vocareum `base_url` versus calling OpenAI directly.
- **Run:** `jupyter notebook project.ipynb` (select the "AgentsVille (.venv)" kernel), or headless with `jupyter nbconvert --to notebook --execute project.ipynb`.
- **Files:** `project.ipynb`, `project_lib.py`, `PLAN.md`, `CLAUDE.md`.
- **Security note:** never commit `.env` or a notebook with the key in its outputs.

## Changes, all in `project.ipynb`, one cell at a time

### 1. Cell 4: API client (rubric: none, but needed for security)
- Use `python-dotenv` to load `.env`, then `api_key=os.getenv("OPENAI_API_KEY")`, keeping the Vocareum `base_url`.
- `.env` is already in `.gitignore`. Add a `.env.example` file containing `OPENAI_API_KEY=voc-...`.

### 2. Cell 8: `VacationInfo` fields (rubric: Structured Output Validation)
```python
travelers: List[Traveler]
destination: str
date_of_arrival: datetime.date
date_of_departure: datetime.date
budget: int
```

### 3. Cells 10–11: date ranges (same rubric item: "read properly")
`start=vacation_info.date_of_arrival, end=vacation_info.date_of_departure` in both `pd.date_range` calls.

### 4. Cell 14: `ITINERARY_AGENT_SYSTEM_PROMPT` (rubric: General Prompt Design #1)
This is an f-string with these sections:
- **Role:** expert AgentsVille travel planner.
- **Task:** numbered chain-of-thought steps:
  1. Review the travelers' interests, the dates and the budget.
  2. Go through each day's weather.
  3. List each day's activities from the context only, by `activity_id`, and never invent any.
  4. Rule out outdoor-only activities on rainy or thunderstorm days, unless the description mentions an indoor backup.
  5. Pick activities that match interests so that each traveler gets at least one match.
  6. Include at least one activity per day; aim for two when the budget allows.
  7. Copy each chosen activity's fields **exactly** from the context.
  8. Add up the prices step by step, set `total_cost`, and check it is ≤ budget.
  9. Set `start_date`/`end_date` to the arrival and departure dates.
- **Output format:** `ANALYSIS:` (the per-day reasoning plus the cost arithmetic), then `FINAL OUTPUT:` followed by a ```json block that matches `TravelPlan`. The schema is inserted with `json.dumps(TravelPlan.model_json_schema(), indent=2)`.
- **Context:** `weather_for_dates_df` / `activities_for_dates_df` serialized as JSON (`to_json(orient="records")`), or the raw `weather_for_dates` / `activities_for_dates` lists via `json.dumps(..., default=str)`. The `VacationInfo` itself arrives as the user message in `get_itinerary`. I'll also state the key fields in the prompt so the rubric's "includes VacationInfo" item is clearly met.
- Literal braces in the f-string must be doubled; the inserted JSON goes in through `{...}` expressions, which is safe.

### 5. Cell 22: `ACTIVITY_AND_WEATHER_ARE_COMPATIBLE_SYSTEM_PROMPT` (rubric: General Prompt Design #2)
- **Role:** weather-safety evaluator for activities.
- **Task:**
  - Decide whether the activity can reasonably go ahead in the given weather.
  - Outdoor-only activities in rain or thunderstorms are `IS_INCOMPATIBLE`.
  - Indoor activities, or ones with a stated backup or indoor option, are `IS_COMPATIBLE`.
  - If there isn't enough information, the answer is `IS_COMPATIBLE`.
- **Output format:** `REASONING:` and then `FINAL ANSWER:` with exactly one token.
- **Examples:** three to four drawn from the real data:
  - the 06-12 trail hike in a thunderstorm → INCOMPATIBLE;
  - the Soundtrack Picnic in rain, which has a backup hall → COMPATIBLE;
  - the indoor VR theater in a thunderstorm → COMPATIBLE;
  - an outdoor amphitheater event on a clear day → COMPATIBLE.
- **Watch out:** the parser checks `"IS_COMPATIBLE" in resp` *first*. If the reasoning text mentions "IS_COMPATIBLE" before an INCOMPATIBLE verdict, the eval gets it wrong. The prompt will tell the model not to write either token anywhere except the final line. (I'm not changing the "no changes needed" parser.)

### 6. Cell 27: `get_activities_by_date_tool` docstring (rubric: Agent Reasoning #1)
The docstring will cover:
- what the tool is for: get the real activities for one date, to find replacements or add more;
- `date (str)` in `YYYY-MM-DD` format, within 2025-06-10..06-15;
- `city (str)`, where only `"AgentsVille"` is supported;
- the return value, `List[dict]` with the Activity fields;
- an example call written as the JSON tool-call format.

### 7. Cell 34: `ITINERARY_REVISION_AGENT_SYSTEM_PROMPT` (rubric: Agent Reasoning #2)
This is an f-string with these sections:
- **Role:** itinerary revision agent.
- **Task:**
  - Include `TRAVELER_FEEDBACK` dynamically.
  - Call `run_evals_tool` first to see what's failing.
  - Use `get_activities_by_date_tool` to find real activities, and `calculator_tool` to add up costs.
  - Fix every failure and apply the feedback (≥2 activities/day).
  - **Always call `run_evals_tool` on the final candidate, and only call `final_answer_tool` once it reports `success: true`.**
- **The THINK → ACT → OBSERVE cycle, described explicitly:** each reply is one THOUGHT plus exactly one ACTION. Python runs the tool and sends back `OBSERVATION:`. The agent never writes OBSERVATION itself.
- **Available tools:** `{get_tool_descriptions_string(ALL_TOOLS)}`, which is dynamic (the rubric calls this "nice").
- **Output format:**
  ```
  THOUGHT: ...
  ACTION: {{"tool_name": "[tool_name]", "arguments": {{"arg1": "value1", ...}}}}
  ```
  - For `run_evals_tool` the argument is `{{"travel_plan": <TravelPlan JSON>}}`.
  - For `final_answer_tool` it is `{{"final_output": <TravelPlan JSON>}}`.
  - Give a concrete example for each tool.
- **Context:** the `TravelPlan` JSON schema (the rubric says it's best to include it in both prompts), the vacation info (`vacation_info.model_dump_json()`) and the budget.
- **Exit:** the loop ends only through `final_answer_tool`.

## What stays the same
- I won't touch any cell marked "No changes needed here", or `project_lib.py`. I'm reusing `ChatAgent`, `do_chat_completion`, `print_in_box`, `get_tool_descriptions_string`, `run_react_cycle` and `json_repair` as they are.

## Verification
1. **Offline (free):** a script imports the notebook cells up to the prompt definitions using a fake client. It checks that the f-strings render without `KeyError`/`ValueError`, that the in-cell asserts pass (TASK and OUTPUT FORMAT present, VacationInfo asserts), and that the date ranges cover 3 days.
2. **Live (uses Vocareum credit, needs your key in `.env`):** run the notebook top to bottom with `jupyter nbconvert --execute`. Pass criteria:
   - cell 15 prints ✅;
   - cell 35's ReAct loop finishes in ≤15 steps;
   - cell 36's assert passes (all 7 evals succeed);
   - the THOUGHT/ACTION/`"tool_name"` checks in cell 34 all print ✅.
   - Because the LLM is stochastic, I'll run it 2–3 times and adjust the prompts if any run fails.
3. **Secret check before committing:** `grep -E "voc-|sk-"` over the notebook, including its outputs, must find nothing. Then commit and push.
4. **Rubric walk-through:** go through each criterion in 14.05 and point to the line in the prompt that meets it.
5. **Submission (optional):** zip `project.ipynb` and `project_lib.py` for Udacity upload.

## Files
- `project.ipynb`: cells 4, 8, 10, 11, 14, 22, 27, 34.
- New files: `PLAN.md` (this plan), `.env.example`, `requirements.txt` and `README.md`.
- Created locally but not committed: `.venv/`.
