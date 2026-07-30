# 사용 예제

이 문서는 `rag-system-core`의 공개 import만 사용해 복사·조정할 수 있는 흐름을 제공합니다.

- 전체 signature와 계약: [API 레퍼런스](api.md)
- 환경변수와 기본값: [설정 레퍼런스](config.md)
- 복사 가능한 전체 템플릿: [`.env.example`](../.env.example)

## 1. Production bootstrap: 첫 적재와 질의

먼저 [최소 환경변수](config.md#2-최소-production-bootstrap-구성)를 설정하고 Ollama/MinIO가 접근 가능하도록 준비합니다. `metadata_path`는 환경변수가 아니라 함수 인자입니다.

```python
from rag_system_core import AuthenticatedUser, bootstrap_rag_core_from_env

user = AuthenticatedUser(
    sub="user-a",
    preferred_username="user-a",
    email=None,
    given_name=None,
    family_name=None,
    name=None,
    realm_roles=[],
    client_roles={},
    claims={},
)

with bootstrap_rag_core_from_env(
    metadata_path="./data/rag-metadata.db",
    chunk_size=512,
    chunk_overlap=64,
) as core:
    health = core.health_check()
    if not health.ok:
        raise RuntimeError(health.to_dict())

    ingested = core.ingest_text(
        user=user,
        text="DocMesh는 문서별 사용자 스코프를 적용한다.",
        source="guide.txt",
    )
    result = core.query(
        user=user,
        question="DocMesh는 어떤 스코프를 적용하나요?",
        top_k=3,
    )

    print(ingested.doc_id, ingested.chunk_count)
    print(result.answer)
    print([chunk.content for chunk in result.context_chunks])
```

context manager 종료 시 `from_env()`가 소유한 DMS SDK와 DocMesh service bundle이 정리됩니다.

## 2. Stream/path 적재와 문서 lifecycle

```python
from io import BytesIO
from pathlib import Path

stream_result = core.ingest_file_stream(
    user=user,
    file_stream=BytesIO("stream 문서".encode("utf-8")),
    source="stream.txt",
)

path_result = core.ingest_file_path(
    user=user,
    file_path=Path("./sample.txt"),
)

for document in core.list_documents(user=user):
    print(document.doc_id, document.source, document.asset_reference)
    print(core.list_document_chunks(document.doc_id, user=user))
    print(core.list_ingestion_progress(document.doc_id, user=user))

assert core.get_document(stream_result.doc_id, user=user) is not None
assert core.delete_document(stream_result.doc_id, user=user) is True
assert core.get_document(stream_result.doc_id, user=user) is None
```

stream의 `source`는 필수입니다. path의 `source`를 생략하면 파일명을 사용합니다. 입력은 UTF-8이어야 합니다.

## 3. Low-level metadata store

`MetadataStore`는 RAG metadata용 SQLite 저장소이며 DMS metadata store와 별개입니다.

```python
from pathlib import Path

from rag_system_core import DocumentRecord
from rag_system_core.storage import (
    ChunkModel,
    DocumentModel,
    IngestionProgressModel,
    MetadataStore,
)

store = MetadataStore(Path("./data/rag-metadata.db"))
store.add_document(
    DocumentRecord(
        doc_id="doc-1",
        user_id="user-a",
        source="manual.txt",
        created_at="2026-01-01T00:00:00+00:00",
        asset_reference=None,
    )
)

assert store.get_document_for_user(doc_id="doc-1", user_id="user-a") is not None
store.check()

# 공개 ORM 모델의 현재 table mapping을 확인할 수 있습니다.
assert DocumentModel.__tablename__ == "documents"
assert ChunkModel.__tablename__ == "chunks"
assert IngestionProgressModel.__tablename__ == "ingestion_progress"
```

외부 요청에서는 인증 없는 `get_document()`보다 `RAGCore.get_document(..., user=...)`를 우선합니다. ORM 직접 변경은 vector와 DMS lifecycle을 우회합니다.

## 4. 공개 port로 완전한 직접 조립

다음 예제는 외부 서비스 없이 조립 계약을 설명하는 최소 예제입니다. 애플리케이션 adapter는 `rag_system_core.ports` protocol을 구조적으로 구현할 수 있습니다.

```python
from pathlib import Path

from rag_system_core import AuthenticatedUser, bootstrap_rag_core
from rag_system_core.adapters import FixedWindowChunker
from rag_system_core.composition import RAGServiceFactory
from rag_system_core.storage import MetadataStore
from rag_system_core.types import ChunkRecord, DocumentRecord


class LocalEmbeddingClient:
    def embed(self, texts: list[str]) -> list[list[float]]:
        return [[float(len(text))] for text in texts]


class LocalGenerationClient:
    def generate(self, prompt: str) -> str:
        return "local answer"


class MemoryVectorStore:
    def __init__(self) -> None:
        self.rows: list[ChunkRecord] = []

    def add(self, chunks, vectors):
        del vectors
        ids = [str(index + 1) for index in range(len(chunks))]
        self.rows.extend(
            ChunkRecord(
                chunk_id=chunk_id,
                doc_id=chunk.doc_id,
                user_id=chunk.user_id,
                content=chunk.content,
                metadata=dict(chunk.metadata),
            )
            for chunk, chunk_id in zip(chunks, ids, strict=True)
        )
        return ids

    def search(self, *, user_id, query_vector, top_k):
        del query_vector
        return [row for row in self.rows if row.user_id == user_id][:top_k]

    def delete_document(self, doc_id):
        self.rows = [row for row in self.rows if row.doc_id != doc_id]

    def delete_chunks(self, chunk_ids):
        self.rows = [row for row in self.rows if row.chunk_id not in chunk_ids]


class MemoryDocumentStorage:
    def __init__(self) -> None:
        self.values: dict[str, str] = {}

    def store_text(self, *, doc_id, user_id, text, source, idempotency_key):
        del user_id, source, idempotency_key
        self.values[doc_id] = text
        return doc_id

    def store_file_stream(
        self, *, doc_id, user_id, file_stream, size, source, idempotency_key
    ):
        del user_id, size, source, idempotency_key
        self.values[doc_id] = file_stream.read().decode("utf-8")
        return doc_id

    def store_file_path(
        self, *, doc_id, user_id, file_path, source=None, idempotency_key
    ):
        del user_id, source, idempotency_key
        self.values[doc_id] = file_path.read_text(encoding="utf-8")
        return doc_id

    def load(self, document: DocumentRecord):
        return self.values.get(document.asset_reference or "")

    def delete(self, document: DocumentRecord):
        self.values.pop(document.asset_reference or "", None)


class LocalFactory:
    def __init__(self) -> None:
        self.vector_store = MemoryVectorStore()
        self.document_storage = MemoryDocumentStorage()

    def create_embedding_client(self):
        return LocalEmbeddingClient()

    def create_generation_client(self):
        return LocalGenerationClient()

    def create_vector_store(self):
        return self.vector_store

    def create_document_storage(self):
        return self.document_storage

    def create_metadata_store(self, *, metadata_path):
        return MetadataStore(Path(metadata_path))

    def create_chunker(self, *, chunk_size, chunk_overlap):
        return FixedWindowChunker(chunk_size, chunk_overlap)


factory: RAGServiceFactory = LocalFactory()
core = bootstrap_rag_core(
    service_factory=factory,
    metadata_path="./data/local-rag.db",
)
user = AuthenticatedUser(
    sub="local-user",
    preferred_username=None,
    email=None,
    given_name=None,
    family_name=None,
    name=None,
    realm_roles=[],
    client_roles={},
    claims={},
)

result = core.ingest_text(user=user, text="offline example", source="local.txt")
assert core.query(user=user, question="what?", top_k=1).answer == "local answer"
assert core.delete_document(result.doc_id, user=user)
```

이 경로에서는 factory와 주입 adapter의 lifecycle을 호출자가 소유합니다.

## 5. DocMesh client와 concrete adapter 직접 사용

구성 bundle을 직접 소유하려면 공개 composition API를 사용합니다.

```python
from rag_system_core import OllamaEmbeddingClient, OllamaGenerationClient
from rag_system_core.composition import assemble_docmesh_services
from rag_system_core.storage import MilvusLiteVectorStore

with assemble_docmesh_services(
    services={"ollama", "milvus"},
    required={"ollama", "milvus"},
    check_on_startup=True,
    parallel_healthchecks=True,
) as bundle:
    ollama = bundle.get_client("ollama")
    milvus = bundle.get_client("milvus")
    configs = bundle.configs

    embedding = OllamaEmbeddingClient(
        client=ollama,
        model=configs.require_ollama().embedding_model or "",
    )
    generation = OllamaGenerationClient(
        client=ollama,
        model=configs.require_ollama().generation_model or "",
    )
    vectors = MilvusLiteVectorStore(
        client=milvus,
        collection_name=configs.require_milvus().collection or "rag_chunks",
        timeout=float(configs.require_milvus().request_timeout_seconds),
    )

    print(embedding.embed(["alpha"]))
    print(generation.generate("Say alpha"))
    vectors.check()
```

Ollama model 환경변수가 비어 있으면 adapter 생성자가 `ValueError`를 발생시킵니다.

`create_docmesh_service_client()`로 한 서비스만 직접 만들 수도 있습니다.

```python
from rag_system_core.composition import (
    create_docmesh_service_client,
    load_docmesh_settings,
)

settings = load_docmesh_settings(services={"ollama"})
client = create_docmesh_service_client("ollama", settings=settings)
if client is None:
    raise RuntimeError("Ollama is not configured")
try:
    client.check()
finally:
    client.close()
```

bundle 밖에서 만든 wrapper는 호출자가 닫습니다.

## 6. 설정 사전 확인과 health 집계

```python
from rag_system_core.composition import (
    load_docmesh_settings,
    resolve_milvus_runtime_settings,
    run_health_checks,
)
from rag_system_core.composition.dms_runtime import load_dms_settings

rag_settings = load_docmesh_settings(services={"ollama", "milvus"})
dms_settings = load_dms_settings()

uri, collection, timeout = resolve_milvus_runtime_settings(
    fallback_uri="./data/fallback.milvus.db",
    settings=rag_settings,
)
print(uri, collection, timeout)
print(dms_settings.common.env)

result = run_health_checks(
    {
        "metadata": lambda: None,
        "custom": lambda: None,
    },
    required_services={"metadata", "custom"},
)
assert result.ok
```

`load_dms_settings()`는 `DMS_` namespace만 DMS의 canonical 설정으로 변환하며 process environment를 변경하지 않습니다.

## 7. 고급 domain service

상위 facade가 필요 없을 때 명시적 모듈 export를 사용할 수 있지만, 이 경로는 해석된 `user_id`를 직접 받으므로 호출자가 user scope를 보장해야 합니다.

```python
from rag_system_core.domain.core import GenerationService, RetrievalService

retrieval = RetrievalService(
    embedding_client=embedding_client,
    vector_store=vector_store,
)
generation = GenerationService(
    generation_client,
    system_prompt="주어진 context만 사용하세요.",
)

chunks = retrieval.search(user_id="user-a", question="alpha", top_k=3)
result = generation.generate(question="alpha", context_chunks=chunks)
print(result.answer)
```

`IngestionService`도 같은 모듈의 공개 export지만, 일반 문서 lifecycle에는 `RAGCore.ingest_*()`를 우선합니다.

## 8. 사용자 스코프 검증 패턴

```python
user_a_documents = core.list_documents(user=user_a)
user_b_documents = core.list_documents(user=user_b)

assert {doc.user_id for doc in user_a_documents} <= {user_a.sub}
assert {doc.user_id for doc in user_b_documents} <= {user_b.sub}

# 다른 사용자의 doc_id는 없는 것처럼 처리됩니다.
assert core.get_document(user_b_documents[0].doc_id, user=user_a) is None
assert core.delete_document(user_b_documents[0].doc_id, user=user_a) is False
```

상위 transport가 요청마다 검증된 `AuthenticatedUser`를 전달해야 합니다.
