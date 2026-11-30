# FastGPT Knowledge Retrieval

**Author:** xiaozie-xy  
**Version:** 0.0.2  
**Type:** Tool plugin

## Overview

FastGPT Knowledge Retrieval is a Dify tool plugin. It calls the FastGPT [searchTest](https://cloud.fastgpt.cn/apidoc/devapi#tag/%E7%9F%A5%E8%AF%86%E5%BA%93%E7%AE%A1%E7%90%86/POST/core/dataset/searchTest) API to retrieve chunks.

It helps developers who want to use a FastGPT knowledge base from Dify. Search parameters follow the payload used by the FastGPT knowledge-base test page.

## Features

- **Dataset selection.** Pick from Select dataset in input variables, or pass / bind `datasetId` (ID wins when set).
- **Search mode.** Semantic, full-text, or mixed search.
- **Semantic search weight.** For mixed search, set the vector weight.
- **Citation limit and similarity.** `limit` is a token budget, not top K. Use `similarity` to filter results.
- **Rerank.** Toggle rerank and pick a rerank model from the saved FastGPT account, plus a weight. When rerank is off, the model and weight are not sent.
- **Query extension.** Optionally rewrite the query with a model and background text. When extension is off, the model and background are not sent.
- **Temporary image keys.** Optional. Accepts only FastGPT presign temporary keys.
- **Two outputs.** `result` is the chunk list. `context` is the joined text.

## Installation

Upload `fastgpt_knowledge-0.0.2.difypkg` on the Dify plugins page. If a self-hosted instance rejects the unsigned local package, turn off forced plugin signature checks in the deployment configuration and install it again. Then enter the FastGPT site URL and an API key.

## Configuration

### Provider credentials

Configure these once. This key is not a key from an application publish page.

| Parameter | Description | Required |
|-----------|-------------|:--------:|
| `api_base` | FastGPT site URL without `/api`. Cloud: `https://cloud.fastgpt.cn`. Self-hosted: your own site URL. The plugin calls `{base}/api/core/dataset/searchTest`. | Yes |
| `api_key` | Create it under Account → API Keys. See [How to get an API key](https://doc.fastgpt.io/zh-CN/openapi/intro#%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96-api-key). The account must be the dataset creator or a collaborator, or search returns `unAuthDataset`. Do not use a key from an app publish page. | Yes |

### Tool parameters

**Bound from workflow variables**

| Parameter | Description | Required |
|-----------|-------------|:--------:|
| `datasetSelect` | Select dataset from the saved FastGPT account. Used when `datasetId` is empty. Choose (None) to clear. | No |
| `datasetId` | FastGPT dataset ID for this run. When filled or bound to a variable, it overrides Select dataset. Choose either this or Select dataset. | No |
| `text` | Content to search. | Yes |

**Set on the tool node**

| Parameter | Description | Default |
|-----------|-------------|---------|
| `searchMode` | `embedding`, `fullTextRecall`, or `mixedRecall`. | embedding |
| `embeddingWeight` | From 0 to 1. Sent only when search mode is mixed. | 0.5 |
| `limit` | Maximum cited tokens, from 1 to 20000. | 5000 |
| `similarity` | Minimum relevance from 0 to 1. Applied to semantic search and reranked results. 0 keeps every recalled chunk. | 0 |
| `usingReRank` | Whether FastGPT reranks the result. When off, the rerank model and weight are not sent. | false |
| `rerankModelId` | Rerank model from the saved FastGPT account. Sent only when rerank is on. | Empty |
| `rerankWeight` | From 0 to 1. Sent only when rerank is on. | 0.5 |
| `datasetSearchUsingExtensionQuery` | Rewrite the query before search. When off, the extension model and background are not sent. | false |
| `datasetSearchExtensionModelId` | Language model from the saved FastGPT account. Sent only when query extension is on. | Empty |
| `datasetSearchExtensionBg` | Background for query rewriting. When extension is on, an empty value is still sent as an empty string. | Empty |
| `queryImageUrls` | Comma-separated FastGPT temporary image keys. Leave empty for text search; the request then sends `[]`. Public URLs and Dify file IDs are not accepted. | Empty |

Save the FastGPT URL and API key successfully before opening a dropdown. The dataset list uses `POST /api/core/dataset/listV2` (falls back to `list`). Model lists use `GET /api/core/ai/model/catalog`. Provide either `datasetId` or `datasetSelect`; when both are set, `datasetId` wins.

## Screenshots

Parameters follow FastGPT's knowledge-base search settings, such as search mode, citation limit, similarity, rerank, and query extension:

![FastGPT knowledge search settings](_assets/fastgpt-search-config.png)

In the Dify tool node, input variables are Select dataset (dropdown, with (None) to clear), dataset ID (bindable; choose either), and the search text; settings continue from search mode:

![Dify node input variables](_assets/dify-node-inputs-top.png)

Settings also cover similarity, rerank (model and weight), query extension (model and background), and temporary image keys. Rerank and query-extension models load from the saved FastGPT account:

![Dify node settings](_assets/dify-node-inputs-settings.png)

## Examples

Semantic search of one knowledge base:

```text
# Option A: pass the ID in input variables
datasetId: your-dataset-id
text: content to search

# Option B: pick datasetSelect in settings and leave datasetId empty
text: content to search
searchMode: embedding
limit: 5000
similarity: 0
```

Mixed search with rerank and query extension:

```text
searchMode: mixedRecall
embeddingWeight: 0.65
usingReRank: true
rerankModelId: (choose from dropdown)
rerankWeight: 0.5
datasetSearchUsingExtensionQuery: true
datasetSearchExtensionModelId: (choose from dropdown)
datasetSearchExtensionBg: The current dialogue is about HR policies
limit: 5000
similarity: 0.13
```

## Workflow

```text
Start
  datasetId = FastGPT dataset ID for this task (optional; or pick datasetSelect in settings)
  text      = content to search
        |
        v
FastGPT Knowledge Retrieval
  Resolve datasetId / datasetSelect
  Build the searchTest body from searchMode / rerank / query extension
  Call FastGPT {base}/api/core/dataset/searchTest
        |
        v
Downstream LLM
  Use context as the retrieved text
  Use result when scores, sources, or chunk details are needed
```

Creating, uploading, and indexing datasets stay on the FastGPT side. The target dataset should already be searchable before this tool runs.

## Outputs

| Output | Description |
|--------|-------------|
| `result` | Chunks in FastGPT's return order. Each item has `content`, `q`, `a`, `score`, `score_details`, `id`, `dataset_id`, `collection_id`, `source_name`, `source_id`, `chunk_index`, `update_time`, and `position`. Document chunks often have an empty `a`. `score` prefers rerank, then embedding, full text, and RRF. `score_details` keeps each `type`, `value`, and `index`. Full-text values can be greater than 1. |
| `context` | Chunk `content` values joined with blank lines, ready for an LLM prompt. |
| Text message | Same as `context`. When nothing matches, the text says that no chunks were retrieved. |

The JSON message also includes `duration`, `limit`, `searchMode`, `usingReRank`, `similarity`, and `queryExtensionModel` from the FastGPT response.

## Limitations

- `limit` is a token budget. This API does not take a top-K count.
- `queryImageUrls` accepts only FastGPT temporary keys from the presign API, not public URLs or Dify file IDs.
- Semantic search weight is sent only for mixed search. When rerank or query extension is off, the related model and weight (or background) are not sent.
- If the account is neither the dataset creator nor a collaborator, search returns `unAuthDataset`.
- This plugin does not create, upload to, or delete FastGPT knowledge bases.
- Select dataset and model dropdowns need saved plugin credentials; Select dataset is in input variables, models are in settings.
- Provide at least one of `datasetId` or `datasetSelect`; when both are set, `datasetId` wins.

## Requirements

- Dify 1.20.0 or newer
- A FastGPT API key created by the dataset creator or a collaborator on that dataset
- Python 3.12

## License

[Apache License 2.0](https://github.com/xiaozie-xy/dify_plugin_fastgpt_knowledge/blob/main/LICENSE).

## Links

- [Source repository](https://github.com/xiaozie-xy/dify_plugin_fastgpt_knowledge)
- [FastGPT dataset API](https://cloud.fastgpt.cn/apidoc/devapi#tag/%E7%9F%A5%E8%AF%86%E5%BA%93%E7%AE%A1%E7%90%86/POST/core/dataset/searchTest)
- [How to get an API key](https://doc.fastgpt.io/zh-CN/openapi/intro#%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96-api-key)
- [Dify](https://dify.ai/)
