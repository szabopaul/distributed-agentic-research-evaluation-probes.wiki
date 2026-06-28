The goal of this project is to stand up a self-hosted pipeline for "deep research".

## Some assembly required

The parts to be assembled are:
- Self-hosted "AI" ([LLM](https://en.wikipedia.org/wiki/Large_language_model)) (Ollama in this case, which can expose [OpenAI spec](https://github.com/openai/model_spec/blob/main/CHANGELOG.md) compliant models, provided you have the required hardware resources)
- Workflow management platform ([Apache Airflow](https://airflow.apache.org/)), which contains modules to connect to your chosen model, any external tools, "skills", etc.
- Directed acyclic graphs (pipelines), or workflows which are a representation in code ([Python](https://en.wikipedia.org/wiki/Python_(programming_language)))

### Why bother?

The pattern shared by mmajurski/(U.S.) NIST in the [repo this project was forked from](https://github.com/usnistgov/agentic-research-evaluation-probes) contains an [example.py](http://github.com/usnistgov/agentic-research-evaluation-probes/blob/main/example.py). You run this from a terminal. It generates a report.md containing the (annotated) resulted "deep research", along with citations in a separate file. Everything is designed to be machine readable.

The value of the shared pattern is that it contains everything required to do _**a whole lot more**_ ..what that means to you is an exercise left to the reader.