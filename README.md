# streaming-rag-capstone

A streaming RAG pipeline on Azure and Databricks that keeps the vector index fresh as new data arrives. New support-style content flows through Kafka into Delta, gets chunked and embedded, and the Q&A app answers from the latest data.

## Planned architecture

```
Azure SQL Database (source table) + replay script
        -> ADF -> ADLS Gen2
        -> Kafka or Event Hubs
        -> Structured Streaming -> Delta bronze / silver
        -> chunk + embed
        -> Databricks Vector Search (Delta Sync index)
        -> Gemini Q&A app with citations
```

Data: a public Q&A dataset from Hugging Face (Stack Overflow questions or GitHub issues), replayed as live events.

## Weekly checklist

- [ ] **Week 9:** Architecture diagram; load source table into Azure SQL; ADF ingest into ADLS Gen2; Kafka producer and bronze layer
- [ ] **Week 10:** Streaming chunking; auto-updating Vector Search index; Gemini key in Azure Key Vault
- [ ] **Week 11:** Q&A app; 20 test questions; inference logging; Unity Catalog permissions
- [ ] **Week 12:** CI/CD (GitHub Actions or Azure DevOps); final README and diagram; 3-minute demo video

## Results

_To be added: evaluation results and demo link._

## Security

Secrets live in Azure Key Vault and Databricks secret scopes. Nothing sensitive is committed.
