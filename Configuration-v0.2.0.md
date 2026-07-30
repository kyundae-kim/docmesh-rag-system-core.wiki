# 설정 레퍼런스

이 문서는 `rag-system-core`의 constructor 인자와 환경변수, 기본값, 선택 규칙, lifecycle을 정의합니다.

- 공개 API: [API 레퍼런스](api.md)
- 실행 흐름: [사용 예제](examples.md)
- 복사 가능한 전체 템플릿: [`.env.example`](../.env.example)

## 1. 설정 원천과 우선순위

### Production bootstrap

`bootstrap_rag_core_from_env()`는 두 개의 분리된 설정 namespace를 읽습니다.

1. RAG service runtime: `DOCMESH_*`, `OLLAMA_*`, `MILVUS_*`
2. DMS runtime: `DMS_DOCMESH_*`, `DMS_POSTGRES_*` 또는 `DMS_SQLITE_*`, `DMS_MINIO_*`, 그리고 `DMS_METADATA_BACKEND`/`DMS_CONFIGURATION_STRICT`
3. 함수 인자: `metadata_path`, 청킹 값, startup health-check 정책

RAG와 DMS의 SQLite metadata 파일은 서로 다릅니다.

- `metadata_path`: RAG 문서/청크/진행 상태
- `DMS_SQLITE_PATH`: DMS 문서 lifecycle metadata
- `MILVUS_URI`: vector 저장소 URI 또는 Milvus Lite 파일

### 명시적 생성 인자

직접 adapter를 생성하면 명시 인자가 환경 설정보다 우선합니다. 반면 `load_docmesh_settings()`와 `load_dms_settings()`는 현재 프로세스 환경을 읽습니다. 설정 loader에 임의 mapping이나 SDK kwargs를 전달하는 API는 없습니다.

## 2. 최소 production bootstrap 구성

로컬 개발에서 SQLite DMS metadata, MinIO, Milvus Lite, Ollama를 사용하는 최소 예입니다.

```dotenv
DOCMESH_ENV=development

OLLAMA_HOST=http://ollama:11434
OLLAMA_EMBEDDING_MODEL=bge-m3
OLLAMA_GENERATION_MODEL=gpt-oss:20b

MILVUS_URI=./data/rag-vectors.db

DMS_DOCMESH_ENV=development
DMS_METADATA_BACKEND=sqlite
DMS_SQLITE_PATH=./data/dms.db
DMS_MINIO_ENDPOINT=minio:9000
DMS_MINIO_ACCESS_KEY=replace-me
DMS_MINIO_SECRET_KEY=replace-me
DMS_MINIO_BUCKET=documents
DMS_MINIO_SECURE=false
DMS_MINIO_CERT_CHECK=false
```

추가 전제:

- `metadata_path`, `DMS_SQLITE_PATH`, local `MILVUS_URI`의 상위 경로가 쓰기 가능해야 합니다.
- MinIO bucket이 존재하거나 DMS SDK가 사용할 수 있도록 준비되어야 합니다.
- Ollama에 embedding/generation model이 설치되어 있어야 합니다.
- production security mode에서는 MinIO/Milvus/Ollama transport 보안 제한을 충족해야 합니다.
- `.env` 파일을 이 라이브러리가 자동으로 읽는다고 가정하지 마십시오. 실행 환경이나 상위 애플리케이션이 process environment에 로드해야 합니다.

## 3. 공통 RAG runtime

| 환경변수 | 타입 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `DOCMESH_ENV` | `str` | `development` | RAG Ollama/Milvus runtime 환경 이름 |
| `DOCMESH_SECURITY_MODE` | `development \| production` | 미설정 | 설정 시 환경 alias 판정보다 우선 |
| `DOCMESH_PRODUCTION_ALIASES` | CSV | `prod,production` | production으로 판정할 환경 이름 |

`DOCMESH_LOG_LEVEL`은 의존 패키지의 logging helper용이며 `rag-system-core`가 직접 읽지 않습니다.

## 4. Ollama

| 환경변수 | 타입 | 요구 여부 | 기본값 |
| --- | --- | --- | --- |
| `OLLAMA_HOST` | `str` | 필수 | 없음 |
| `OLLAMA_VERIFY_SSL` | `bool` | 선택 | `true` |
| `OLLAMA_FOLLOW_REDIRECTS` | `bool` | 선택 | `true` |
| `OLLAMA_GENERATION_MODEL` | `str` | RAG 생성에 필수 | 없음 |
| `OLLAMA_EMBEDDING_MODEL` | `str` | RAG embedding에 필수 | 없음 |
| `OLLAMA_REQUEST_TIMEOUT_SECONDS` | `int >= 1` | 선택 | `120` |
| `OLLAMA_MAX_RETRIES` | `int >= 0` | 선택 | `2` |

DocMesh client 생성 자체에는 model이 선택값이지만 RAG adapter는 빈 model을 `ValueError`로 거부합니다. production에서는 `OLLAMA_VERIFY_SSL=true`가 필요합니다.

`OllamaEmbeddingClient`/`OllamaGenerationClient`를 직접 생성할 때 `model=` 인자가 환경 설정을 대신합니다. `client=`는 호출자가 생성하고 lifecycle을 소유합니다.

## 5. Milvus

| 환경변수 | 타입 | 요구 여부 | 기본값 |
| --- | --- | --- | --- |
| `MILVUS_URI` | `str` | 필수 | 없음 |
| `MILVUS_TOKEN` | `str` | 선택 | 미설정 |
| `MILVUS_DB_NAME` | `str` | 선택 | `default` |
| `MILVUS_COLLECTION` | `str` | 선택 | RAG에서 `rag_chunks` |
| `MILVUS_SECURE` | `bool` | 선택 | `false` |
| `MILVUS_CONNECT_TIMEOUT_SECONDS` | `int >= 1` | 선택 | `10` |
| `MILVUS_REQUEST_TIMEOUT_SECONDS` | `int >= 1` | 선택 | `30` |
| `MILVUS_MAX_RETRIES` | `int >= 0` | 선택 | `3` |

`MilvusConfig.collection`은 의존 패키지에서는 선택값이며 RAG vector adapter가 `rag_chunks`를 적용합니다. request timeout은 adapter operation timeout으로도 사용됩니다. production에서는 `MILVUS_SECURE=true`가 필요합니다.

직접 생성:

```python
MilvusLiteVectorStore(
    collection_name="rag_chunks",
    timeout=30.0,
    client=milvus_client,
)
```

명시 인자는 환경변수를 읽지 않습니다.

## 6. DMS namespace

RAG bootstrap은 같은 process 안에서 RAG service 설정과 DMS 저장소 설정이 충돌하지 않도록 DMS용 변수에 `DMS_`를 한 번 더 붙입니다.

| RAG bootstrap 변수 | DMS canonical 의미 |
| --- | --- |
| `DMS_DOCMESH_*` | `DOCMESH_*` |
| `DMS_POSTGRES_*` | `POSTGRES_*` |
| `DMS_SQLITE_*` | `SQLITE_*` |
| `DMS_MINIO_*` | `MINIO_*` |
| `DMS_METADATA_BACKEND` | 동일한 DMS control key |
| `DMS_CONFIGURATION_STRICT` | 동일한 DMS control key |

`load_dms_settings()`는 복사한 환경 mapping만 canonical key로 진단하며 전역 `os.environ`을 변경하지 않습니다. 진단 메시지의 key는 다시 `DMS_` namespace로 보고합니다.

### Backend 선택

1. `DMS_METADATA_BACKEND=postgresql|sqlite`가 있으면 해당 backend를 선택합니다.
2. 없고 `DMS_POSTGRES_*`가 하나라도 있으면 PostgreSQL을 선택합니다.
3. PostgreSQL 단서가 없고 `DMS_SQLITE_PATH`가 있으면 SQLite를 선택합니다.
4. 자동 선택에서 둘 다 있으면 PostgreSQL을 선택하고 경고합니다.
5. `DMS_CONFIGURATION_STRICT=true`는 모호한 자동 선택을 거부합니다.

`DMS_POSTGRES_DSN` 같은 legacy DSN은 지원하지 않습니다.

### DMS 공통

| 환경변수 | 타입 | 기본값 |
| --- | --- | --- |
| `DMS_DOCMESH_ENV` | `str` | `development` |
| `DMS_DOCMESH_SECURITY_MODE` | `development \| production` | 미설정 |
| `DMS_DOCMESH_PRODUCTION_ALIASES` | CSV | `prod,production` |
| `DMS_METADATA_BACKEND` | `postgresql \| sqlite` | 자동 선택 |
| `DMS_CONFIGURATION_STRICT` | `bool` | `false` |

DMS의 canonical `DOCMESH_HEALTHCHECK_ENABLED`는 이 composition 경로의 startup 정책 원천이 아닙니다. `bootstrap_rag_core_from_env(check_on_startup=...)` 또는 `DocmeshRAGServiceFactory.from_env(check_on_startup=...)` 인자를 사용합니다.

### DMS SQLite

| 환경변수 | 타입 | 요구 여부 | 기본값 |
| --- | --- | --- | --- |
| `DMS_SQLITE_PATH` | `str` | SQLite 선택 시 필수 | 없음 |
| `DMS_SQLITE_READONLY` | `bool` | 선택 | `false` |
| `DMS_SQLITE_ENABLE_WAL` | `bool` | 선택 | `false` |
| `DMS_SQLITE_BUSY_TIMEOUT_MS` | `int >= 0` | 선택 | `5000` |
| `DMS_SQLITE_CHECK_SAME_THREAD` | `bool` | 선택 | `false` |
| `DMS_SQLITE_ECHO` | `bool` | 선택 | `false` |

SQLite는 DMS metadata만 대체합니다. 원문 저장용 MinIO는 여전히 필수입니다.

### DMS PostgreSQL

| 환경변수 | 타입 | 요구 여부 | 기본값 |
| --- | --- | --- | --- |
| `DMS_POSTGRES_HOST` | `str` | 필수 | 없음 |
| `DMS_POSTGRES_PORT` | `int >= 1` | 선택 | `5432` |
| `DMS_POSTGRES_DB` | `str` | 필수 | 없음 |
| `DMS_POSTGRES_USER` | `str` | 필수 | 없음 |
| `DMS_POSTGRES_PASSWORD` | `str` | 필수 | 없음 |
| `DMS_POSTGRES_SSLMODE` | `str` | 선택 | `prefer` |
| `DMS_POSTGRES_CONNECT_TIMEOUT_SECONDS` | `int >= 1` | 선택 | `10` |
| `DMS_POSTGRES_POOL_SIZE` | `int >= 1` | 선택 | `5` |
| `DMS_POSTGRES_MAX_OVERFLOW` | `int >= 0` | 선택 | `10` |
| `DMS_POSTGRES_POOL_PRE_PING` | `bool` | 선택 | `false` |
| `DMS_POSTGRES_POOL_RECYCLE_SECONDS` | `int >= -1` | 선택 | `-1` |
| `DMS_POSTGRES_ECHO` | `bool` | 선택 | `false` |
| `DMS_POSTGRES_APPLICATION_NAME` | `str` | 선택 | 미설정 |

### DMS MinIO

| 환경변수 | 타입 | 요구 여부 | 기본값 |
| --- | --- | --- | --- |
| `DMS_MINIO_ENDPOINT` | `str` | 필수 | 없음 |
| `DMS_MINIO_ACCESS_KEY` | `str` | 필수 | 없음 |
| `DMS_MINIO_SECRET_KEY` | `str` | 필수 | 없음 |
| `DMS_MINIO_BUCKET` | `str` | DMS에서 필수 | 없음 |
| `DMS_MINIO_SECURE` | `bool` | 선택 | `true` |
| `DMS_MINIO_CERT_CHECK` | `bool` | 선택 | `true` |
| `DMS_MINIO_REGION` | `str` | 선택 | 미설정 |
| `DMS_MINIO_REQUEST_TIMEOUT_SECONDS` | `int >= 1` | 선택 | `30` |
| `DMS_MINIO_MAX_RETRIES` | `int >= 0` | 선택 | `3` |

production에서는 `DMS_MINIO_SECURE=true`와 `DMS_MINIO_CERT_CHECK=true`가 필요합니다.

## 7. 함수·생성자 설정

| API | 인자 | 기본값 | 검증/효과 |
| --- | --- | --- | --- |
| `bootstrap_rag_core_from_env` | `metadata_path` | 필수 | RAG SQLite metadata 파일 |
|  | `chunk_size` | `512` | 양수 |
|  | `chunk_overlap` | `64` | 0 이상, size 미만 |
|  | `check_on_startup` | `True` | RAG bundle 및 DMS startup 검사 |
|  | `parallel_healthchecks` | `True` | RAG bundle 검사 병렬화 |
| `DocmeshRAGServiceFactory.from_env` | `check_on_startup` | `False` | 직접 factory 경로의 기본은 검사 안 함 |
|  | `parallel_healthchecks` | `True` | RAG bundle 검사 병렬화 |
| `assemble_docmesh_services` | `services` | Milvus, Ollama | 선택 서비스 |
|  | `required` | `None` | required failure 정책 |
|  | `one_of` | `()` | 대안 서비스 그룹 |
|  | `check_on_startup` | `False` | bundle 생성 전 상태 검사 |
|  | `parallel_healthchecks` | `False` | 검사 병렬화 |
| `FixedWindowChunker` | `chunk_size`, `chunk_overlap` | 기본 없음 | `size > 0`, `0 <= overlap < size` |
| `MilvusLiteVectorStore` | `collection_name`, `timeout`, `client` | timeout `30.0` | client lifecycle은 호출자 소유 |
| `OllamaEmbeddingClient` | `client`, `model` | 기본 없음 | 공백 model 거부 |
| `OllamaGenerationClient` | `client`, `model` | 기본 없음 | 공백 model 거부 |

## 8. Lifecycle과 소유권

| 조립 경로 | 소유자 | 정리 방법 |
| --- | --- | --- |
| `bootstrap_rag_core_from_env()` | context manager | 반드시 `with` 사용 |
| `DocmeshRAGServiceFactory.from_env()` | factory | `with factory` 또는 `factory.close()` |
| `assemble_docmesh_services()` | 반환 `ServiceBundle` | `with bundle` 또는 `bundle.close()` |
| `create_docmesh_service_client(..., bundle=None)` | 호출자 | wrapper의 `close()` |
| `bootstrap_rag_core(custom_factory)` | 호출자 | factory/client별 정리 |
| `RAGCore(...)` 직접 생성 | 호출자 | 주입 자원별 정리 |

`RAGCore`는 공통 `close()`를 제공하지 않습니다.

## 9. Production 보안

`DOCMESH_SECURITY_MODE=production` 또는 production alias 환경에서는 RAG service runtime이 다음을 요구합니다.

- `OLLAMA_VERIFY_SSL=true`
- `MILVUS_SECURE=true`

`DMS_DOCMESH_SECURITY_MODE=production` 또는 DMS production alias에서는 다음을 요구합니다.

- `DMS_MINIO_SECURE=true`
- `DMS_MINIO_CERT_CHECK=true`

예시 placeholder credential과 localhost/example endpoint는 실제 배포값으로 교체합니다. secret을 로그나 오류 응답에 출력하지 않습니다.

## 10. 지원하지 않는 legacy/암시적 설정

다음 패턴은 지원하지 않습니다.

- `OLLAMA_EMBED__*`
- `OLLAMA_GENERATE__*`
- `MILVUS__*`
- `DMS_POSTGRES_DSN`
- 함수에 임의 SDK `**kwargs` 전달
- `.env`가 라이브러리에 의해 자동 로드된다는 가정

## 11. 설정 추적표

| 설정 영역 | 적용 공개 API | `.env.example` 절 | 예제 |
| --- | --- | --- | --- |
| RAG 공통 | `load_docmesh_settings`, `assemble_docmesh_services`, `DocmeshRAGServiceFactory.from_env` | RAG common | [1, 5, 6](examples.md) |
| Ollama | `OllamaEmbeddingClient`, `OllamaGenerationClient`, production bootstrap | Ollama | [1, 5](examples.md) |
| Milvus | `MilvusLiteVectorStore`, `resolve_milvus_runtime_settings`, production bootstrap | Milvus | [1, 5, 6](examples.md) |
| DMS backend | `load_dms_settings`, `DocmeshRAGServiceFactory.from_env` | DMS backend | [1, 6](examples.md) |
| DMS MinIO | `DmsDocumentStorage`, production bootstrap | DMS MinIO | [1](examples.md) |
| RAG SQLite metadata | `MetadataStore`, `bootstrap_rag_core*` | 함수 인자 주석 | [1, 3, 4](examples.md) |
| 청킹 | `FixedWindowChunker`, `bootstrap_rag_core*` | 함수 인자 주석 | [1, 4](examples.md) |
| startup health | `bootstrap_rag_core_from_env`, `DocmeshRAGServiceFactory.from_env`, `assemble_docmesh_services` | 함수 인자 주석 | [1, 5](examples.md) |
