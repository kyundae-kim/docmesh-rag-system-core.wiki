# docmesh-rag-system-core

`rag-system-core`는 DocMesh 환경에 삽입하는 조립형 Python RAG core library입니다.

이 Wiki는 다른 애플리케이션이 현재 구현의 공개 API를 안전하게 재사용할 수 있도록 **API → 예제 → 구현/테스트/요구사항**을 연결합니다.

## 현재 제품 경계

- 사용자 scope 기반 문서 ingestion·retrieval·generation
- SQLite + SQLAlchemy metadata persistence
- 주입된 Milvus client를 사용하는 `MilvusLiteVectorStore`
- dms-core + MinIO 원문 asset lifecycle adapter
- Ollama embedding/generation adapter
- 명시적 `ServiceConfigs`/`ServiceBundle` composition과 health aggregation
- HTTP 서버가 아닌 라이브러리

## Wiki 문서

- [공개 API 레퍼런스](API-Reference)
  - canonical import path
  - package/submodule `__all__` 전체 export
  - protocol, facade, factory, configuration, storage, adapter
  - 구현 source·테스트·PRD/SRS·예제 추적표
- [사용 예제](Examples)
  - 외부 서비스 없는 첫 성공
  - user scope와 document lifecycle
  - Factory와 host-owned client
  - 명시적 runtime settings와 ServiceBundle
  - health 및 concrete adapter
- [설정 레퍼런스](Configuration)
  - 명시적 RAG `ServiceConfigs`
  - Milvus/Ollama 기본값
  - DMS client assembly 경계
  - lifecycle ownership

## 권장 시작점

| 사용 목적 | 시작점 |
|---|---|
| 애플리케이션 기본 facade | `from rag_system_core import RAGCore` |
| 외부 서비스 없는 검증 | [Examples §1](Examples#1-외부-서비스-없는-첫-성공) |
| DMS와 RAG collaborator 직접 조립 | `DocmeshRAGServiceFactory.from_clients(...)` |
| host raw client에서 adapter 조립 | `DocmeshRAGServiceFactory.from_host_clients(...)` |
| Ollama/Milvus bundle 조립 | `build_docmesh_runtime_plan(...)` + `assemble_docmesh_services(...)` |

## 구현 기준

- package: `rag-system-core`
- package version: `0.4.0` (`pyproject.toml`)
- Python: `>=3.11`
- declared runtime dependencies: `dms-core>=0.9.0`, `ollama>=0.6.2`, `pydantic-settings>=2.14.1`, `pymilvus[milvus-lite]>=3.0.1`
- user identity: `rag_system_core.types.AuthenticatedUser.sub`
- RAG/DMS composition은 process environment를 자동으로 읽지 않음

이전 버전의 API·설정 별칭은 현재 Wiki 계약이 아닙니다. [API-Reference](API-Reference)의 import path와 export 표를 기준으로 사용하십시오.

## 검증

저장소 root에서 canonical test command를 실행합니다.

```bash
uv run pytest -q
```

`uv.lock`가 `pyproject.toml`과 불일치한 환경에서는 `--locked` 실행이 먼저 setup 오류로 중단될 수 있습니다. 그 경우 lockfile을 문서 발행 목적으로 변경하지 말고 환경 상태를 별도로 해결하십시오.
