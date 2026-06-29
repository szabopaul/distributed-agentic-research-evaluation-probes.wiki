Stub for various benchmarks.

Roadmap:
- Compare execution time of the [example.py](https://github.com/usnistgov/agentic-research-evaluation-probes/blob/main/example.py) from mmajurski's repo with the DAG running as a task on Apache Airflow, for the same Ollama model

> **Note:** This is effectively a comparison of `from openai import AsyncOpenAI` vs. `from airflow.providers.common.ai.decorators.agent import agent_task`. I expect Airflow to perform better, but I don't actually know why.. **_yet_**

- Compare execution time of the "deep research" DAG running on a single host/worker vs. distributed architecture (Apache Airflow workers running on different hosts, subject to network delay, etc.)
- Compare execution time of the same running on distributed Airflow Workers vs. in Kubernetes Pods with the `apache-airflow-providers-cncf-kubernetes` provider (subject to network delay + container instantiation and teardown delay, etc.) 


