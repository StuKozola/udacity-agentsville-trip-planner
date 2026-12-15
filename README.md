# AgentsVille Trip Planner

The final project for Udacity's **Prompting for Effective LLM Reasoning and Planning** course (Agentic AI). It's a Jupyter notebook that uses an LLM to plan a trip to the fictional city of AgentsVille, then improves that plan through a tool-using feedback loop.

It demonstrates:

- **Role-based prompting:** the agents act as an expert travel planner and an itinerary reviser.
- **Chain-of-thought:** a step-by-step planning prompt that produces structured JSON (`TravelPlan`, a Pydantic model).
- **ReAct:** a THOUGHT → ACTION → OBSERVATION loop with real Python tools.
- **Eval-driven feedback loops:** the agent checks its own plan with evaluation functions, some of which use an LLM, and revises it until they all pass.

## How it works

1. **Vacation details.** The trip details are validated with the `VacationInfo` and `Traveler` Pydantic models.
2. **Context.** Mocked weather and activity APIs (`project_lib.py`) return data for AgentsVille, 2025-06-10 to 2025-06-15.
3. **ItineraryAgent.** A chain-of-thought prompt turns the vacation info, weather and activities into a day-by-day `TravelPlan`.
4. **Evals.** The plan is checked for:
   - the right dates;
   - an accurate total cost that is within budget;
   - no made-up activities;
   - activities matching each traveler's interests;
   - weather compatibility (checked by an LLM);
   - the traveler's feedback being incorporated (checked by an LLM).
5. **ItineraryRevisionAgent.** A ReAct agent applies the traveler's feedback ("at least two activities per day") using four tools: `calculator_tool`, `get_activities_by_date_tool`, `run_evals_tool` and `final_answer_tool`. It keeps going until all evals pass.
6. **Just for fun.** The final trip is narrated with OpenAI text-to-speech.

## Setup

The pinned dependencies need **Python 3.12**; pandas 2.3.0 has no wheels for newer versions. With [uv](https://docs.astral.sh/uv/):

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
python -m ipykernel install --user --name agentsville --display-name "AgentsVille (.venv)"
```

Without uv, use `python3.12 -m venv .venv` and then `pip install -r requirements.txt`.

### API key

```bash
cp .env.example .env   # then edit .env and set OPENAI_API_KEY
```

- The notebook loads the key from `.env` with `python-dotenv`.
- By default the client sends requests through the Udacity Vocareum endpoint (`https://openai.vocareum.com/v1`), which needs a `voc-…` key.
- To use your own OpenAI key instead, comment out the `base_url` line in the client cell. Usage will then be billed to your OpenAI account.

## Run

```bash
jupyter notebook project.ipynb        # choose the "AgentsVille (.venv)" kernel
# or run it headless:
jupyter nbconvert --to notebook --execute --inplace project.ipynb
```

The LLM's output varies from run to run. If the ReAct cell runs out of steps, look at the printed traces and run it again.

## Files

| File | Purpose |
| --- | --- |
| `project.ipynb` | The project notebook: prompts, agents, evals, tools |
| `project_lib.py` | Course-provided helpers: `ChatAgent`, OpenAI wrapper, mocked APIs, narration |
| `requirements.txt` | Pinned dependencies |
| `PLAN.md` | Implementation plan mapped to the course rubric |
| `CLAUDE.md` | Guidance for Claude Code when working in this repo |

## Security

Never commit `.env`; it is already in `.gitignore`. Before committing, also make sure the notebook's saved outputs don't contain your API key.
