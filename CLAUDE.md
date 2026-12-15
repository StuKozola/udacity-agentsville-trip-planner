# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Udacity course project: an LLM trip-planning agent for the fictional city of AgentsVille. It shows role-based prompting, chain-of-thought, ReAct (Thought → Action → Observation) and eval-driven feedback loops. The repo is just two files:

- `project.ipynb`: the assignment. Students fill in the parts marked `**********`, which are mostly prompt text (system prompts, examples, docstrings) and a few date arguments. Cells labelled "No changes needed here" are scaffolding and should stay as they are.
- `project_lib.py`: support code the notebook imports (`ChatAgent`, `do_chat_completion`, `print_in_box`, the `Interest` enum, mocked APIs, `narrate_my_trip`).

## Running

- Dependencies are pinned in a `%pip install` cell: `json-repair==0.47.1 numexpr==2.11.0 openai==1.74.0 pandas==2.3.0 pydantic==2.11.7 python-dotenv==1.1.0`.
- The OpenAI client points to the Vocareum proxy (`base_url="https://openai.vocareum.com/v1"`) and needs an API key. Comment out `base_url` to use OpenAI directly. The default model is `gpt-4.1-mini` (the `OpenAIModel` enum).
- In the Udacity workspace, the notebook adds `/workspace` to `sys.path` so it can import `project_lib`.
- There is no test suite. `do_chat_completion` has a doctest (`python -m doctest project_lib.py`), and the notebook checks itself with inline `assert`s and ✅/❌ prints.

## Architecture (notebook pipeline)

1. **Input:** `VACATION_INFO_DICT` is validated into the Pydantic models `VacationInfo` and `Traveler`. Interests must be values from `project_lib.Interest`.
2. **Context gathering:** `call_weather_api_mocked` and `call_activities_api_mocked` return data only when the city is `"AgentsVille"` and the date falls between 2025-06-10 and 2025-06-15. Anything else returns empty results. The data comes from `WEATHER_FORECAST` and `ACTIVITY_CALENDAR` in `project_lib.py`.
3. **ItineraryAgent** (a `ChatAgent` subclass, chain-of-thought): its system prompt must contain the weather and activity data, and sections named "TASK" and "OUTPUT FORMAT", which asserts check. It replies with `ANALYSIS:` and then `FINAL OUTPUT:` holding a fenced `json` code block, which is parsed into `TravelPlan`. The output models are `TravelPlan` → `ItineraryDay` → `ActivityRecommendation` → `Activity`, plus `Weather`.
4. **Evals:** each `eval_*(vacation_info, final_output)` function raises `AgentError` when it fails. `get_eval_results` runs them all and returns `EvaluationResults`. Two evals call the LLM themselves: weather compatibility (answers `IS_COMPATIBLE`/`IS_INCOMPATIBLE`) and `eval_traveler_feedback_is_incorporated`. The full set is `ALL_EVAL_FUNCTIONS`.
5. **Tools:** `calculator_tool`, `get_activities_by_date_tool`, `run_evals_tool` and `final_answer_tool`. The LLM learns about them through `get_tool_descriptions_string`, which builds the descriptions from each function's **docstring**, so docstrings are part of the prompt.
6. **ItineraryRevisionAgent** (ReAct): each reply must contain `THOUGHT:` and a single `ACTION:` written as JSON: `{"tool_name": ..., "arguments": {...}}`. `run_react_cycle` repairs the JSON with `json_repair`, dispatches the call by matching the tool function's `__name__`, and appends an `OBSERVATION:` user message. The loop ends when `final_answer_tool` is called. The system prompt is an f-string, so literal JSON braces in it must be doubled (`{{ }}`).
7. **Optional:** `narrate_my_trip` turns the final itinerary into an mp3 with OpenAI text-to-speech.

## Gotchas

- `ChatAgent.chat()`/`get_response()` take `model` and `client` per call, which override the instance values. `do_chat_completion` raises an error if either one is missing. When `response_format` is passed, it switches to `client.beta.chat.completions.parse`.
- `ChatAgent.reset()` runs `dedent` on the system prompt and starts the message history over. `ChatAgent` is a class-level template: subclasses set `system_prompt` (and `tools`) as class attributes.
- The model copies activities into its output, and `eval_itinerary_events_match_actual_events` compares those copies with the mocked API data. Changing `ACTIVITY_CALENDAR` therefore changes what counts as valid.
