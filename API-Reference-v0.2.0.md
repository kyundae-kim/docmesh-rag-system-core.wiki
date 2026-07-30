# 공개 API 레퍼런스

이 문서는 `rag-system-core`를 외부 애플리케이션에서 재사용하기 위한 공개 Python API 계약을 정의합니다. 공개 범위는 현재 소스의 `__all__` 선언이며, 이 문서의 import 경로·signature·반환 모델·의존성 계약을 통해 소스 코드를 읽지 않고도 API를 추적할 수 있어야 합니다.

- 실행 흐름: [사용 예제](examples.md)
- 환경변수와 생성 인자: [설정 레퍼런스](config.md)
- 복사 가능한 환경 템플릿: [`.env.example`](../.env.example)

## 0. 설치와 runtime 전제

현재 배포 baseline은 `rag-system-core` 0.2.0과 Python 3.11 이상입니다. 이 저장소에서는 다음으로 필수 runtime dependency를 설치합니다.

```bash
uv sync
```

패키지 루트가 Ollama adapter를 공개하므로 `rag_system_core` import 시 Python `ollama` 패키지도 import 가능해야 합니다. 기본 production bootstrap에는 추가로 접근 가능한 Ollama, Milvus 또는 Milvus Lite, DMS metadata backend, MinIO가 필요합니다. 외부 서비스 없이 contract를 먼저 검증하려면 [직접 조립 예제](examples.md#4-공개-port로-완전한-직접-조립)를 사용합니다.

## 1. 공개 범위와 import 규칙

### 1.1 권장 패키지 루트

일반 소비자는 다음 15개 이름을 `rag_system_core`에서 import합니다.

```python
from rag_system_core import (
    AuthenticatedUser,
    ChunkRecord,
    DocumentRecord,
    EmbeddingClient,
    GenerationClient,
    IngestionProgressRecord,
    IngestResult,
    OllamaEmbeddingClient,
    OllamaGenerationClient,
    QueryResult,
    RAGCore,
    bootstrap_rag_core,
    bootstrap_rag_core_from_env,
    DocmeshRAGServiceFactory,
    RAGServiceFactory,
)
```

### 1.2 공개 서브패키지

확장·직접 조립이 필요할 때만 다음 경로를 사용합니다.

```python
from rag_system_core.adapters import FixedWindowChunker
from rag_system_core.composition import assemble_docmesh_services, run_health_checks
from rag_system_core.ports import Chunker, DocumentAssetStorage, MetadataRepository, VectorStore
from rag_system_core.storage import MetadataStore, MilvusLiteVectorStore
from rag_system_core.types import QueryResult
```

### 1.3 고급 모듈 공개 경로

다음 이름은 해당 구현 모듈이 `__all__`로 명시한 고급 API입니다. 일반 사용에서는 패키지 루트/서브패키지를 우선합니다.

```python
from rag_system_core.composition.dms_runtime import load_dms_settings
from rag_system_core.domain.core import GenerationService, IngestionService, RetrievalService
from rag_system_core.storage.dms_document_storage import DocumentManagementSdk
```

`rag_system_core.domain` 자체는 공개 export가 없습니다. 또한 `create_rag_embedding_client`, `create_rag_generation_client`, `create_rag_vector_store`처럼 `__all__`에 없는 구현 모듈 이름은 현재 호환성 계약에 포함되지 않습니다.

## 2. 권장 조립 API

### `bootstrap_rag_core_from_env(...)`

```text
bootstrap_rag_core_from_env(
    *,
    metadata_path: str | Path,
    chunk_size: int = 512,
    chunk_overlap: int = 64,
    check_on_startup: bool = True,
    parallel_healthchecks: bool = True,
) -> Iterator[RAGCore]
```

Ollama, Milvus, DMS 설정을 프로세스 환경에서 읽고 완성된 `RAGCore`를 제공하는 동기 context manager입니다.

- `metadata_path`: RAG 문서·청크·진행 상태를 저장할 SQLite 파일입니다. DMS metadata 경로와 별개입니다.
- `chunk_size`, `chunk_overlap`: 문자 단위 fixed-window 청킹 설정입니다. 크기는 양수이고 overlap은 `0 <= overlap < size`여야 합니다.
- `check_on_startup`: Ollama/Milvus bundle과 DMS SDK 조립 시 상태 확인 여부입니다.
- `parallel_healthchecks`: DocMesh bundle의 startup 검사 병렬화 여부입니다.
- context가 끝나면 DMS SDK를 먼저 닫고 DocMesh service bundle을 닫습니다.
- 조립 실패 시 이미 만든 bundle을 정리한 뒤 원래 예외를 다시 발생시킵니다.

필수 환경은 [설정 레퍼런스의 최소 구성](config.md#2-최소-production-bootstrap-구성)을 참고합니다.

### `bootstrap_rag_core(...)`

```text
bootstrap_rag_core(
    *,
    service_factory: RAGServiceFactory,
    metadata_path,
    chunk_size=512,
    chunk_overlap=64,
) -> RAGCore
```

주입한 factory에서 모든 adapter를 생성해 `RAGCore`를 조립합니다. 이 함수는 factory나 생성된 자원의 lifecycle을 소유하지 않습니다. 호출자가 닫아야 하는 자원이 있으면 호출자가 정리합니다.

### `RAGServiceFactory`

구조적 typing을 위한 protocol입니다. 구현체는 다음 메서드를 제공해야 합니다.

```text
create_embedding_client() -> EmbeddingClient
create_generation_client() -> GenerationClient
create_vector_store() -> VectorStore
create_document_storage() -> DocumentAssetStorage
create_metadata_store(*, metadata_path: str | Path) -> MetadataRepository
create_chunker(*, chunk_size: int, chunk_overlap: int) -> Chunker
```

### `DocmeshRAGServiceFactory`

```text
DocmeshRAGServiceFactory(
    settings: docmesh_py_core.ServiceConfigs,
    dms_sdk: dms.DefaultDocumentManagementSDK,
    bundle: docmesh_py_core.ServiceBundle | None = None,
    owns_dms_sdk: bool = False,
)
```

DocMesh의 Ollama/Milvus client와 DMS SDK를 RAG adapter로 변환하는 기본 concrete factory입니다.

주요 API:

- `from_env(*, check_on_startup=False, parallel_healthchecks=True) -> DocmeshRAGServiceFactory`
- `create_embedding_client() -> EmbeddingClient`
- `create_generation_client() -> GenerationClient`
- `create_vector_store() -> VectorStore`
- `create_document_storage() -> DmsDocumentStorage`
- `create_metadata_store(*, metadata_path) -> MetadataStore`
- `create_chunker(*, chunk_size, chunk_overlap) -> FixedWindowChunker`
- `close() -> None`
- 동기 context manager

`from_env()`가 만든 factory는 DMS SDK와 service bundle을 소유합니다. 직접 생성할 때는 `owns_dms_sdk`와 `bundle`에 따라 소유권이 달라지므로 호출자가 명시적으로 결정해야 합니다.

## 3. `RAGCore`

### 생성자

```text
RAGCore(
    *,
    embedding_client: EmbeddingClient,
    generation_client: GenerationClient,
    vector_store: VectorStore,
    metadata_store: MetadataRepository,
    document_storage: DocumentAssetStorage,
    chunker: Chunker,
    health_check_runner: HealthCheckRunner,
)
```

모든 의존성은 필수입니다. 직접 생성은 테스트, 사용자 adapter, 기존 client 공유에 적합합니다. `RAGCore` 자체는 주입된 자원을 닫지 않습니다.

### 사용자 스코프

모든 소비자용 문서 작업은 `AuthenticatedUser`를 받고 `user.sub`를 저장·조회 격리의 `user_id`로 사용합니다. 인증 및 token 검증은 상위 애플리케이션 책임입니다.

### 적재

```text
ingest_text(*, user: AuthenticatedUser, text: str, source: str) -> IngestResult
ingest_file_stream(
    *, user: AuthenticatedUser, file_stream: BinaryIO, source: str | None = None
) -> IngestResult
ingest_file_path(
    *, user: AuthenticatedUser, file_path: str | Path, source: str | None = None
) -> IngestResult
```

- 입력은 UTF-8 text로 처리합니다. stream/path의 bytes가 UTF-8이 아니면 decode 오류가 전파됩니다.
- stream 적재의 `source`는 비어 있지 않아야 하며, 없으면 `ValueError`입니다.
- path 적재의 기본 `source`는 파일명입니다.
- 원문 asset 저장 후 RAG metadata, 진행 상태, 청크, embedding, vector, 청크 metadata를 기록합니다.
- 빈 text는 청킹 단계에서 `ValueError`입니다.
- embedding은 문서의 모든 청크를 한 batch로 요청합니다.
- vector ID 수가 청크 수와 다르거나 청크 metadata 기록이 실패하면 생성된 vector 삭제를 시도합니다. rollback 실패는 원래 예외의 note에 보존될 수 있습니다.
- 적재 중 이미 만든 원문 asset과 document row 전체를 transaction처럼 되돌린다고 보장하지 않습니다.

### 질의

```text
query(*, user: AuthenticatedUser, question: str, top_k: int = 3) -> QueryResult
```

질문을 embedding하고 `user.sub` 필터로 vector 검색한 뒤 다음 세 구역의 prompt를 생성합니다.

- `[System Prompt]`
- `[Retrieved Context]`
- `[User Query]`

`top_k <= 0`이면 기본 Milvus adapter는 빈 context를 반환합니다. `QueryResult.prompt`에는 실제 생성 client로 전달한 prompt가 들어갑니다.

### 조회

```text
list_documents(*, user: AuthenticatedUser) -> list[DocumentRecord]
get_document(doc_id: str, *, user: AuthenticatedUser) -> DocumentRecord | None
list_document_chunks(doc_id: str, *, user: AuthenticatedUser) -> list[ChunkRecord]
list_ingestion_progress(
    doc_id: str,
    *,
    user: AuthenticatedUser,
    job_id: str | None = None,
) -> list[IngestionProgressRecord]
```

모든 조회는 사용자 스코프를 적용합니다. 다른 사용자의 `doc_id`는 없는 문서처럼 취급됩니다.

### 삭제

```text
delete_document(doc_id: str, *, user: AuthenticatedUser) -> bool
```

- 문서가 없거나 사용자 스코프 밖이면 `False`입니다.
- 실행 순서는 vector 삭제 → DMS 원문 soft delete → RAG metadata/청크/진행 상태 삭제입니다.
- vector 또는 DMS 삭제가 실패하면 RAG metadata를 남겨 재시도를 가능하게 합니다.
- DMS adapter는 이미 없거나 이미 삭제된 원문을 성공한 멱등 삭제로 취급합니다.

### 상태 확인

```text
health_check() -> docmesh_py_core.HealthCheckResult
```

항상 metadata check를 포함하고, `check()` 메서드가 있는 vector, embedding, generation, document-storage adapter를 포함합니다. 수집된 모든 검사를 required로 전달합니다.

## 4. 공개 결과·사용자 모델

### `AuthenticatedUser`

`docmesh_py_core.AuthenticatedUser`의 package-root re-export입니다.

```text
AuthenticatedUser(
    sub: str,
    preferred_username: str | None,
    email: str | None,
    given_name: str | None,
    family_name: str | None,
    name: str | None,
    realm_roles: list[str],
    client_roles: dict[str, list[str]],
    claims: dict[str, Any],
)
```

### dataclass 결과

| 타입 | 필드 |
| --- | --- |
| `DocumentRecord` | `doc_id`, `user_id`, `source`, `created_at`, `asset_reference=None` |
| `ChunkRecord` | `chunk_id`, `doc_id`, `user_id`, `content`, `metadata={}` |
| `IngestResult` | `job_id`, `doc_id`, `user_id`, `source`, `created_at`, `chunk_count` |
| `IngestionProgressRecord` | `progress_id`, `job_id`, `doc_id`, `user_id`, `source`, `step_name`, `step_order`, `status`, `created_at` |
| `QueryResult` | `answer`, `prompt`, `context_chunks` |

현재 진행 단계는 `load`, `preprocess`, `chunking`, `embedding`, `vector_store`, `chunk_persistence`이며 상태는 `running`, `completed`, `failed` 중 하나입니다.

같은 모델은 `rag_system_core.types`에서도 공개됩니다. `EmbeddingClient`와 `GenerationClient`의 `types` re-export는 호환성 경로이며 canonical protocol 정의는 `rag_system_core.ports`입니다.

## 5. Adapter API

### `FixedWindowChunker`

```text
FixedWindowChunker(chunk_size: int, chunk_overlap: int)
chunk(text: str) -> list[str]
```

공백을 한 칸으로 정규화하고 문자 수 기준 window를 만듭니다. 빈 입력은 빈 목록입니다. 잘못된 크기/overlap은 `ValueError`입니다.

### `OllamaEmbeddingClient`

```text
OllamaEmbeddingClient(*, client: Any, model: str)
embed(texts: list[str]) -> list[list[float]]
check() -> None
```

주입 client 계약:

- `client.embed(model=<model>, input=<texts>)`
- 응답의 `response["embeddings"]`가 vector 목록이어야 함
- `check()`가 있으면 호출하고, 없으면 `ps()`를 호출

빈 text 목록은 빈 결과입니다. model이 비어 있으면 `ValueError`, transport 오류와 malformed 응답은 원인을 연결한 `RuntimeError`입니다.

### `OllamaGenerationClient`

```text
OllamaGenerationClient(*, client: Any, model: str)
generate(prompt: str) -> str
check() -> None
```

주입 client 계약:

- `client.chat(model=<model>, messages=[{"role": "user", "content": prompt}])`
- 응답의 `response["message"]["content"]`를 문자열로 변환
- health-check 계약은 embedding adapter와 동일

model이 비어 있으면 `ValueError`, transport 오류와 malformed 응답은 원인을 연결한 `RuntimeError`입니다.

## 6. Port protocol

| Protocol | 필수 호출 계약 |
| --- | --- |
| `EmbeddingClient` | `embed(texts) -> list[list[float]]`; 입력 순서와 같은 수의 같은 차원 vector |
| `GenerationClient` | `generate(prompt) -> str` |
| `Chunker` | `chunk(text) -> list[str]` |
| `VectorStore` | `add(chunks, vectors) -> list[str]`, `search(*, user_id, query_vector, top_k)`, `delete_document(doc_id)`, `delete_chunks(chunk_ids)` |
| `MetadataRepository` | document/chunk/progress 추가·조회·삭제 메서드와 `check()`; 모든 사용자 조회/삭제는 `user_id`를 적용 |
| `DocumentAssetStorage` | `store_text`, `store_file_stream`, `store_file_path`, `load`, `delete`; 저장 메서드는 opaque asset reference 반환 |
| `HealthCheckRunner` | `(service_checks, required_services=None) -> object` |

`DocumentAssetStorage.store_file_stream`에 전달된 stream과 `RAGCore.ingest_file_stream` 입력 stream은 호출자가 소유합니다. 구현체는 임의로 닫지 않아야 합니다.

## 7. Composition 공개 API

### `load_docmesh_settings(*, services=None) -> ServiceConfigs`

DocMesh v0.5.0의 `load_available_service_configs()`를 호출합니다. 기본 서비스는 `{"milvus", "ollama"}`입니다. 설정 객체는 현재 프로세스 환경을 직접 읽습니다.

### `assemble_docmesh_services(...) -> ServiceBundle`

```text
assemble_docmesh_services(
    *,
    services: set[str] | None = None,
    required: set[str] | None = None,
    one_of: tuple[set[str], ...] = (),
    check_on_startup: bool = False,
    parallel_healthchecks: bool = False,
) -> ServiceBundle
```

기본 선택은 Milvus와 Ollama입니다. 반환 bundle이 client lifecycle을 소유하므로 context manager 또는 `close()`로 정리합니다.

### `create_docmesh_service_client(...)`

```text
create_docmesh_service_client(
    service_name: str,
    *,
    settings: ServiceConfigs | None = None,
    bundle: ServiceBundle | None = None,
) -> object | None
```

- `bundle`이 있으면 bundle client를 우선합니다.
- 현재 지원 이름은 `ollama`, `milvus`입니다.
- 선택/설정되지 않은 서비스는 `None`, 그 외 이름은 `ValueError`입니다.
- bundle 없이 만든 wrapper lifecycle은 호출자가 관리합니다.

### `resolve_milvus_runtime_settings(...)`

```text
resolve_milvus_runtime_settings(
    *, fallback_uri: str, settings: ServiceConfigs | None = None
) -> tuple[str, str, float]
```

`(uri, collection, request_timeout)`을 반환합니다. collection 기본은 `rag_chunks`, timeout 기본은 `30.0`입니다.

### `run_health_checks(...)`

```text
run_health_checks(
    service_checks: dict[str, Callable[[], None]],
    required_services: set[str] | None = None,
) -> docmesh_py_core.HealthCheckResult
```

DocMesh의 동기 `check_all_services()` 경계입니다.

### `load_dms_settings()`

```text
from rag_system_core.composition.dms_runtime import load_dms_settings

load_dms_settings() -> docmesh_py_core.ServiceConfigs
```

`DMS_` namespace의 공통/SQLite 또는 PostgreSQL/MinIO 설정을 검증해 DMS SDK용 config bundle로 변환합니다. 프로세스 환경을 변경하지 않습니다. 누락·부분·미지원 설정은 `dms.ConfigurationError`입니다.

## 8. Storage 공개 API

### `MetadataStore`

```text
MetadataStore(path: Path)
```

SQLite ORM 기반 `MetadataRepository` 구현입니다. 상위 디렉터리를 만들고 schema를 초기화합니다.

공개 메서드:

```text
add_document(document) -> None
add_chunks(chunks) -> None
delete_chunks(chunk_ids) -> None
add_ingestion_progress(progress_rows) -> None
get_document(doc_id) -> DocumentRecord | None
get_document_for_user(*, doc_id, user_id) -> DocumentRecord | None
list_documents(user_id) -> list[DocumentRecord]
list_chunks(user_id=None) -> list[ChunkRecord]
list_document_chunks(*, doc_id, user_id) -> list[ChunkRecord]
list_ingestion_progress(*, doc_id, user_id, job_id=None) -> list[IngestionProgressRecord]
delete_document(*, doc_id, user_id) -> DocumentRecord | None
check() -> None
```

`get_document()`과 `list_chunks(user_id=None)`은 low-level 관리 API이며 자체 사용자 인증을 하지 않습니다. 외부 요청 경계에서는 `RAGCore` 또는 user-aware 메서드를 사용합니다.

`DocumentModel`, `ChunkModel`, `IngestionProgressModel`은 SQLAlchemy ORM 모델 공개 export입니다. 각각 `documents`, `chunks`, `ingestion_progress` table에 대응합니다. ORM을 직접 수정하면 `RAGCore`의 vector/DMS lifecycle 보장을 우회합니다.

### `MilvusLiteVectorStore`

```text
MilvusLiteVectorStore(
    *, collection_name: str, timeout: float = 30.0, client: Any
)
```

`VectorStore` 구현입니다. 첫 add에서 COSINE metric, auto integer ID의 collection을 만들고, 검색에는 `user_id` filter를 적용합니다.

```text
add(chunks, vectors) -> list[str]
search(*, user_id, query_vector, top_k) -> list[ChunkRecord]
delete_document(doc_id) -> None
delete_chunks(chunk_ids) -> None
check() -> None
```

### `DmsDocumentStorage`

```text
DmsDocumentStorage(sdk: DocumentManagementSdk)
```

DMS `document_id`를 opaque `asset_reference`로 사용하는 `DocumentAssetStorage` 구현입니다. 삭제는 soft delete입니다.

### `DocumentManagementSdk`

`DmsDocumentStorage`에 필요한 최소 protocol입니다.

```text
upload_document(request) -> dms.UploadDocumentResult
upload_document_stream(request) -> dms.UploadDocumentResult
get_document_content(document_id) -> dms.DocumentContent
soft_delete_document(document_id) -> dms.DeleteDocumentResult
check_health() -> dms.HealthStatus
```

## 9. 고급 domain service API

다음 클래스는 `rag_system_core.domain.core`의 명시적 export입니다. 일반 애플리케이션은 `RAGCore`를 사용합니다.

```text
IngestionService(
    *, chunker, embedding_client, vector_store, metadata_store, document_storage
)
ingest_text(*, user_id: str, text: str, source: str) -> IngestResult
ingest_file_stream(*, user_id: str, file_stream: BinaryIO, source: str) -> IngestResult
ingest_file_path(
    *, user_id: str, file_path: Path, source: str | None = None
) -> IngestResult
preprocess(text: str) -> str
chunk(text: str) -> list[str]
embed(chunks: list[str]) -> list[list[float]]
store(chunks: list[ChunkRecord], embeddings: list[list[float]]) -> None

RetrievalService(*, embedding_client: EmbeddingClient, vector_store: VectorStore)
search(*, user_id: str, question: str, top_k: int) -> list[ChunkRecord]
embed_query(question: str) -> list[float]
vector_search(
    *, user_id: str, query_vector: list[float], top_k: int
) -> list[ChunkRecord]

GenerationService(
    generation_client: GenerationClient, system_prompt: str | None = None
)
build_prompt(*, question: str, context_chunks: list[ChunkRecord]) -> str
call_llm(prompt: str) -> str
generate(*, question: str, context_chunks: list[ChunkRecord]) -> QueryResult
```

`GenerationService.system_prompt` 생성자 인자로 기본 prompt를 대체할 수 있습니다.

이 서비스는 `AuthenticatedUser` 대신 이미 해석된 `user_id`를 받으므로 인증·user-scope 경계를 호출자가 직접 보장해야 합니다.

## 10. 공개 export 추적표

아래 표는 저장소의 모든 비어 있지 않은 `__all__` 선언을 문서와 예제에 연결합니다. 중복 re-export는 한 행에 묶었습니다.

| 공개 경로 | export | API 절 | 예제/설정 |
| --- | --- | --- | --- |
| `rag_system_core` | `RAGCore`, `bootstrap_rag_core`, `bootstrap_rag_core_from_env` | [2](#2-권장-조립-api), [3](#3-ragcore) | [예제 1, 4](examples.md) · [config](config.md) |
| `rag_system_core` | `DocmeshRAGServiceFactory`, `RAGServiceFactory` | [2](#2-권장-조립-api) | [예제 1, 4](examples.md) |
| `rag_system_core` | `OllamaEmbeddingClient`, `OllamaGenerationClient` | [5](#5-adapter-api) | [예제 5](examples.md) · [Ollama 설정](config.md#4-ollama) |
| `rag_system_core` | `AuthenticatedUser` | [4](#4-공개-결과사용자-모델) | [예제 1](examples.md) |
| `rag_system_core`, `rag_system_core.types` | `DocumentRecord`, `ChunkRecord`, `IngestResult`, `IngestionProgressRecord`, `QueryResult` | [4](#4-공개-결과사용자-모델) | [예제 1, 2](examples.md) |
| `rag_system_core`, `rag_system_core.types`, `rag_system_core.ports` | `EmbeddingClient`, `GenerationClient` | [6](#6-port-protocol) | [예제 4, 5](examples.md) |
| `rag_system_core.adapters` | `FixedWindowChunker` | [5](#5-adapter-api) | [예제 3, 4](examples.md) |
| `rag_system_core.composition` | `assemble_docmesh_services`, `create_docmesh_service_client`, `load_docmesh_settings`, `resolve_milvus_runtime_settings`, `run_health_checks` | [7](#7-composition-공개-api) | [예제 3, 5, 6](examples.md) · [config](config.md) |
| `rag_system_core.composition` | `bootstrap_rag_core`, `bootstrap_rag_core_from_env`, `DocmeshRAGServiceFactory`, `RAGServiceFactory` | [2](#2-권장-조립-api) | [예제 1, 4](examples.md) |
| `rag_system_core.composition.dms_runtime` | `load_dms_settings` | [7](#7-composition-공개-api) | [예제 6](examples.md) · [DMS 설정](config.md#6-dms-namespace) |
| `rag_system_core.ports` | `Chunker`, `DocumentAssetStorage`, `HealthCheckRunner`, `MetadataRepository`, `VectorStore` | [6](#6-port-protocol) | [예제 4](examples.md) |
| `rag_system_core.storage` | `MetadataStore`, `MilvusLiteVectorStore`, `DmsDocumentStorage` | [8](#8-storage-공개-api) | [예제 3, 5](examples.md) |
| `rag_system_core.storage` | `DocumentModel`, `ChunkModel`, `IngestionProgressModel` | [8](#8-storage-공개-api) | [예제 3](examples.md) |
| `rag_system_core.storage.dms_document_storage` | `DmsDocumentStorage`, `DocumentManagementSdk` | [8](#8-storage-공개-api) | [예제 4](examples.md) |
| `rag_system_core.domain.core` | `RAGCore`, `GenerationService`, `IngestionService`, `RetrievalService` 및 re-export된 record/protocol | [9](#9-고급-domain-service-api) | [예제 7](examples.md) |

## 11. 현재 제한과 비목표

- 이 패키지는 HTTP API 서버가 아닌 동기 Python 라이브러리입니다.
- 기본 원문 저장 경로에는 DMS + MinIO가 필요합니다. 패키지는 production용 로컬 파일 원문 adapter를 제공하지 않습니다.
- 입력 파일 parsing/OCR은 제공하지 않으며 UTF-8 text만 처리합니다.
- `RAGCore`는 주입 client의 lifecycle을 소유하지 않습니다.
- 적재 전체가 단일 transaction은 아닙니다. vector/metadata 일부 rollback만 제공합니다.
- 사용자 인증과 `AuthenticatedUser` 생성은 상위 애플리케이션 책임입니다.
- 공개되지 않은 구현 모듈 이름과 `__all__` 밖 helper는 호환성 계약이 아닙니다.
