<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="Prosper Arineitwe Asiimwe — Applied AI Engineer" width="100%">
  </picture>
</div>

I build LLM-backed product systems: APIs, retrieval, evaluation, and local or cloud inference.

## What I build

- Retrieval-backed assistants with document ingest, embeddings, grounded generation, and LLM-as-judge evaluation
- Hybrid question-answering over structured data and documents (routing, SQL, RAG)
- Inference services: OpenAI-compatible local serving, tenant configuration, and request/response filtering
- Classical ML when the problem is tabular — train, select, freeze, and serve

## Featured work

**[Freight rate model](https://github.com/ProsperAsiimwe/spotter)**  
Temporal train/holdout on 48k labeled loads. LightGBM selected at **$108.58** holdout MAE versus XGBoost and CatBoost, then frozen and served as a FastAPI inference API.

- Live UI: [prosperasiimwe.dev/freight](https://prosperasiimwe.dev/freight)
- Model: [huggingface.co/Byteroot/lane-rate-lgbm](https://huggingface.co/Byteroot/lane-rate-lgbm)
- Space: [huggingface.co/spaces/Byteroot/lane-rate](https://huggingface.co/spaces/Byteroot/lane-rate)

**[RunyaNER](https://github.com/ProsperAsiimwe/runyankoreNER)**  
Named-entity corpus and cross-lingual transfer experiments for Runyankore, a low-resource Bantu language. Dataset, annotation pipeline, and multilingual NER baselines from MSc research at the University of Cape Town.

**Site:** [prosperasiimwe.dev](https://prosperasiimwe.dev) — portfolio assistant (Maria) over retrieved profile documents.

Additional LLM product work (orchestration APIs, local vLLM serving, hybrid SQL + RAG) is in private repositories and available on request.

## How I work

I treat the model as one component in a system. The interesting work is the boundary around it: auth, configuration, persistence, failure modes, and whether an answer is grounded. I would rather ship a frozen, evaluated artifact than an unbounded demo.

## Current focus

AI Engineer / Applied AI Engineer roles. Making more of the LLM systems above inspectable: public documentation that matches the code, evaluation artifacts, and CI on the APIs that already exist.

## Links

- Site: [prosperasiimwe.dev](https://prosperasiimwe.dev)
- Hugging Face: [huggingface.co/Byteroot](https://huggingface.co/Byteroot)
- LinkedIn: [prosper-arineitwe-asiimwe](https://www.linkedin.com/in/prosper-arineitwe-asiimwe-51261210b)
- Email: prox0591@gmail.com
