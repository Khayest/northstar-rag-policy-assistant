# Policy Q&A Assistant: RAG Workflow in n8n

A retrieval-augmented generation (RAG) workflow built in **n8n** that answers employee questions from company policy PDFs, names the policy it used, and says so when the answer is not in the documents.

> **Portfolio demo, not client work.** The documents are sample policies for a fictional company ("Northstar Technologies"). Nothing here was built for, or tested with, a paying client.

## The problem

Policy questions ("How many leave days do I get?", "Can I expense a minibar?") get asked again and again, and a plain chatbot tends to guess. This workflow answers only from the supplied documents and refuses to invent an answer when the documents don't cover the question.

## How it works

Two n8n workflows:

**1. Ingestion** (run once, or when documents change)

```text
Manual Trigger
   -> Read Policy PDFs (4 files)
   -> Extract PDF Text
   -> Chunk Text (1,000 characters, 150 overlap)
   -> Gemini - Embed Chunks (gemini-embedding-001, 768 dimensions)
   -> Merge Chunks and Vectors (checks dimensions and counts)
   -> Build Vector File
   -> Save Vector File (northstar_vectors.json)
```

**2. Question answering**

```text
Manual Trigger
   -> Edit Fields (the question)
   -> Embed Question
   -> Read Vector File
   -> Search Chunks (cosine similarity, top 3)
   -> Gemini - Generate Answer (answers only from the 3 chunks)
   -> Format Answer (question, answer, sources)
```

The 4 sample PDFs produce 12 chunks (3 per policy).

## Screenshots

![Ingestion workflow](Screenshots/ingestion-workflow.png)
![Question answering workflow](Screenshots/qa-workflow.png)
![Answer with sources](Screenshots/qa-answer.png)

## Example

Question: *How many annual leave days do Northstar employees receive?*

```json
{
  "question": "How many annual leave days do Northstar employees receive?",
  "answer": "Full-time employees receive 20 working days of paid annual leave per calendar year.\n\nSource: Employee Leave Policy",
  "sources": [
    { "policy_name": "Employee Leave Policy", "similarity": 0.785 },
    { "policy_name": "Employee Leave Policy", "similarity": 0.675 },
    { "policy_name": "Remote Work Policy", "similarity": 0.662 }
  ]
}
```

Question: *Who is the CEO of Northstar Technologies?* (not in the documents)

```text
I could not find this information in the available Northstar policy documents.
```

## Error handling and safeguards

- The chunking step stops with an error if a PDF has no extractable text.
- The merge step stops if the number of embeddings differs from the number of chunks, or if a vector is not 768 dimensions.
- The Gemini embedding nodes retry up to 5 times, and the answer node up to 3 times, to ride out temporary service errors.
- The answer prompt tells the model to use only the supplied context, keep to a low temperature (0.1), name the policy it used, and reply with a fixed "not found" sentence when the context does not contain the answer.
- There is no human-review step in this demo.

## Testing

I ran 11 questions: 8 answerable, 2 not covered by the documents, and 1 instruction-injection attempt. All 11 behaved as expected after one fix I made along the way. Full answers, the bug I found, and the limits are in [TEST-RESULTS.md](TEST-RESULTS.md).

## Tech stack

| Tool | Purpose |
|---|---|
| n8n (tested on 2.39.7) | Workflow orchestration |
| Google Gemini API | Embeddings (`gemini-embedding-001`) and answers (`gemini-3.5-flash-lite`) |
| JavaScript (n8n Code nodes) | Chunking, merging, cosine-similarity search, answer formatting |
| Local JSON file | Vector store for the demo |

## Setup

1. Import `workflows/01-ingestion-local.json` and `workflows/02-question-answering-local.json` into n8n.
2. Create a **Header Auth** credential for the Gemini API (a Google AI Studio key sent in the `x-goog-api-key` header) and attach it to the three Gemini HTTP Request nodes. Never put the key in a workflow or commit it.
3. Replace `/REPLACE_WITH_PATH_TO/sample-docs/` in the file-reading and file-writing nodes with the real path to the `sample-docs` folder.
4. n8n restricts file access, so set `N8N_RESTRICT_FILE_ACCESS_TO` to that folder before starting n8n.
5. Run the ingestion workflow, then the question-answering workflow. Change the question in the **Edit Fields** node to try your own.

Notes:
- Model names change over time. If a model is unavailable, list the models your key can use and update the model name in the node URLs.
- Free-tier Gemini keys have daily request limits per model. A "too many requests" error usually means the limit was reached.

## Limitations

- Tested on 4 short sample documents (12 chunks), not large or messy real-world files.
- The vector store is a local JSON file, which is fine for a demo but not for a production system. A real deployment would use a vector database such as Supabase (pgvector). That version is not included here.
- Answers depend on the language model and retrieval, so accuracy is not guaranteed and wording varies between runs.
- Each question was tested once.

## Repository structure

```text
.
├── README.md
├── TEST-RESULTS.md
├── workflows/
│   ├── 01-ingestion-local.json
│   └── 02-question-answering-local.json
├── sample-docs/        (4 sample policy PDFs, fictional company)
└── Screenshots/
```

## About

Built by Khayest Aman as part of an AI automation portfolio.
