

```mermaid
graph
	
```

Based on the architecture diagram and the codebase provided, your system
implements a highly robust, event-driven (RabbitMQ + Celery) Retrieval-Augmented
Generation (RAG) pipeline.

Here is a concise, interview-ready explanation of your entire RAG flow, broken
down by the specific modules you mentioned:

1. File Upload & Pre-processing (Data Ingestion)

When a client uploads a file, it goes to a Quarantine S3 bucket. A Celery task
(fpe_scan_request_queue) sends it to ClamAV for a virus scan. Once clean, it is
moved to a Clean S3 bucket, and a message is published to trigger the Extract &
Transform process in the Data Ingestion Service.

2. Partitioning Module (Data Extraction)

Partitioning is the process of breaking down raw files into readable text
elements with metadata. Your system intelligently switches strategies based on
the FileType:

  - Documents (PDF, DOCX, MD, HTML): Uses the unstructured library to partition
    the text into structural elements (titles, paragraphs, lists) and extracts
    page numbers.
  - Video/Audio (MP4): Extracts audio and splits it into 180-second sub-clips.
    It processes these clips in parallel using threads and transcribes them
    using OpenAI's Whisper model, subsequently merging the text back together
    with exact start/end timestamps.
  - Transcripts (VTT, SBV): Uses custom regex parsing to extract timeframes
    (start, end) and speaker names.

3. Chunking Module (Creating Context Windows)

After partitioning, the elements must be grouped into "chunks" that fit well
into LLM context windows. Your system uses highly tailored strategies rather
than blindly cutting text at a character count:

  - Chunk by Semantics (PDFs, Docs, MD): This is your most advanced chunking
    method. It batches sentences, generates embeddings for them, and calculates
    the cosine distance between adjacent sentences. If the distance spikes
    (exceeds the 95th percentile threshold), it means the topic changed. It
    splits the chunk exactly at that semantic breakpoint, ensuring context isn't
    lost.
  - Chunk by Speaker (Transcripts): Groups text spoken by the same person
    consecutively. If a speaker talks for a long time, it splits the chunk when
    the maximum token limit is reached.
  - Chunk by Sentences/Time (Video): Merges elements until a maximum sentence
    count (MAX_SENTENCES = 6) or a token limit is reached, appending start/end
    timestamps to the chunk metadata.

Once chunked, the JSON data is uploaded to S3, and a message is sent to the RAG
Service.

4. Embedding & Storage (RAG Service)

The RAG Celery Container receives the chunk S3 URL. It downloads the chunks,
cleans the text (removing bad unicode/null chars), and generates vector
embeddings using OpenAI (text-embedding-ada-002). The chunks and embeddings are
stored in a PostgreSQL database utilizing PGVector for later semantic/hybrid
searching.

5. Adaptive Summarization

After embeddings are stored, the pipeline triggers a file summarization task.
Your system uses an Adaptive Summarizer to save on token costs and avoid context
window limits:

  - Map-Reduce (For smaller files): Splits the document, summarizes each split
    individually, and then uses a "Reduce" prompt to combine those summaries
    into one final summary.
  - Cluster-Based Summarization (For large files): If the file exceeds a token
    threshold (e.g., 15k tokens), it uses K-Means clustering on the chunk
    embeddings. It finds the K clusters of topics in the document, extracts the
    chunks closest to the centroids of these clusters, and only passes those
    highly representative chunks into the Map-Reduce pipeline.

6. Post-Processing Module (Data Enrichment)

This is a proactive enrichment step. Once the file is embedded and summarized,
the system simulates a specific persona (e.g., product_owner).

  - It runs predefined queries against the newly ingested document (e.g.,
    "Identify key features and create epics/user stories" or "Extract key action
    items").
  - It uses the LLM to generate comprehensive answers.
  - Crucially: It takes these generated answers and ingests them back into the
    Vector Database as special chunks (type: post-processing). This enriches the
    database, so if a user later asks for action items, the database already has
    a perfectly synthesized chunk ready to be retrieved.

7. The Chat Flow (End-User Query)

When a user finally asks a question:

1.  Retrieval: PGVector performs a Hybrid Search (Semantic + Keyword) to
    retrieve the top 25 chunks.
2.  Reranking: It passes these chunks to Cohere's Reranking API to re-order them
    based on true relevance to the user's query and trims it down to the Top 7
    (CHAT_TOP_K).
3.  Generation: The top 7 chunks, along with the chat history and the previous
    chat summaries, are sent to gpt-4o to generate the final, highly accurate
    answer.

Interview Tip:

If asked to explain your system, focus heavily on the Adaptive Summarizer
(K-Means Clustering) and Semantic Chunking. Standard RAG tutorials just cut text
every 1000 characters. Your approach of splitting text by mathematical changes
in meaning (cosine distance outliers) and clustering to summarize large files
shows senior-level architectural thinking.
