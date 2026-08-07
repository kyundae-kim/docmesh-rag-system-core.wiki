# docmesh-rag-system-core

`rag-system-core`는 DocMesh 환경에 삽입하는 조립형 Python RAG core library입니다.

현재 구현은 다음 경계를 제공합니다.

- 사용자 scope 기반 문서 ingestion·retrieval·generation
- SQLite + SQLAlchemy RAG metadata persistence
- Milvus/Milvus Lite vector adapter
- DMS + MinIO 원문 asset lifecycle adapter
- Ollama embedding/generation adapter
- DocMesh RAG runtime plan, service bundle, health aggregation

이 패키지는 HTTP 서버가 아닙니다. 애플리케이션이 공개 API를 사용해 `RAGCore`와 필요한 collaborator를 조립합니다.

## Wiki 문서

- [공개 API 레퍼런스](API-Reference)
  - 패키지 루트·submodule export
  - port protocol
  - `RAGCore`, Factory, runtime bundle, storage, adapter
  - 전체 `__all__` export 추적표
- [사용 예제](Examples)
  - 외부 서비스 없는 첫 실행
  - user-scope와 document lifecycle
  - Factory와 host-owned client 조립
  - runtime bundle, settings, health
  - concrete adapter와 advanced domain service
- [설정 레퍼런스](Configuration)
  - `DOCMESH_*`, `OLLAMA_*`, `MILVUS_*`
  - `DMS_*` backend/MinIO 설정
  - runtime plan과 resource ownership

## 공개 API의 권장 선택

| 사용 목적 | 시작점 |
|---|---|
| 애플리케이션 기본 facade | `rag_system_core.RAGCore` |
| 외부 서비스 없는 테스트/로컬 검증 | `RAGCore` + `rag_system_core.ports` 구현체 |
| DMS와 RAG collaborator를 직접 조립 | `DocmeshRAGServiceFactory.from_clients(...)` |
| host raw client에서 adapter 조립 | `DocmeshRAGServiceFactory.from_host_clients(...)` |
| Ollama/Milvus client bundle 조립 | `build_docmesh_runtime_plan(...)` + `assemble_docmesh_services(...)` |
| 설정·health만 점검 | `load_docmesh_settings(...)`, `load_dms_settings(...)`, `run_health_checks(...)` |

## 구현 기준

- package version: `0.3.0`
- Python: `>=3.11`
- DMS source: `dms-core` tag `v0.7.0`
- canonical Milvus setting: `MILVUS_ENDPOINT`
- user identity: `rag_system_core.types.AuthenticatedUser.sub`

이전 버전의 API·설정 별칭은 현재 Wiki 계약이 아닙니다.

## 검증

저장소에서 전체 테스트를 실행합니다.

```bash
uv run --locked pytest -q
```
