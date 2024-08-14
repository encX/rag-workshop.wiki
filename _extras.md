## Technical notes

### Embedding model

Embedding in this workshop is based on OpenAI's `text-embedding-3-small` which requires 1,536 dimensions of vector.
As you can see [here](https://github.com/encX/rag-workshop/blob/pre-workshop-3.5/embedding_api/storage.py#L21) in the database initialization. And [here](https://github.com/encX/rag-workshop/blob/pre-workshop-3.5/common/llm.py#L9) is where the model name is configured. 

If you want to try to change the embedding model to something else. You need to also adjust the vector size accordingly.

> Explore more embedding models from [OpenAI](https://platform.openai.com/docs/guides/embeddings) or [VoyageAI](https://www.voyageai.com/) or [Mistral AI](https://docs.mistral.ai/capabilities/embeddings/)


### Chat completion model

This workshop uses OpenAI's `gpt-4o-mini` for it's speed and cost effectiveness for demonstration purpose.

> Explore more text models from [] or [Anthropic/Claude](https://docs.anthropic.com/en/docs/about-claude/models)