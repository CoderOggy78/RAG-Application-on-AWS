# RAG-Application-on-AWS
Build a document-question-answering application and understand every stage: document ingestion, chunking, embeddings, vector search, prompt augmentation, and answer generation.

Hands-on stack

Amazon Bedrock Titan Text Embeddings V2 — embeddings
FAISS — lightweight in-memory vector index for this Colab lab
Amazon Bedrock Converse API — answer generation
Optional Amazon S3 — source document storage
Optional Amazon Bedrock Knowledge Bases — managed retrieval alternative
Pipeline: Documents → Extract → Chunk → Embed → Index → Retrieve → Augment → Generate

FAISS is used here to make each RAG stage visible and easy to inspect. It is not a managed AWS production database. Production options include Amazon OpenSearch Serverless, Amazon Aurora PostgreSQL with pgvector, and Amazon S3 Vectors where supported. Bedrock Knowledge Bases can manage much of the ingestion and retrieval workflow.
