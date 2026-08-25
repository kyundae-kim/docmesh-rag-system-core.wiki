# docmesh-rag-system-core

`rag-system-core`는 DocMesh 환경에 삽입하는 조립형 Python RAG core library입니다. 이 Wiki는 다른 애플리케이션이 현재 구현의 공개 API를 안전하게 재사용하도록 **API → 예제 → 설정 → 구현/테스트/요구사항**을 연결합니다.

## 문서 기준

| 항목 | 값 |
|---|---|
| package | `rag-system-core` |
| package version | `0.5.0` (`pyproject.toml`) |
| 구현 기준 source revision | `f812b6d78299e9d1179cdbeb88ee9c0aca7864e3` |
| Python | `>=3.11` |
| dependencies | `dms-core>=0.10.0`, `ollama>=0.6.2`, `pydantic-settings>=2.14.1`, `pymilvus[milvus-lite]>=3.0.1` |
| export 기준 | source tree의 비어 있지 않은 literal `__all__` 14개 모듈 |

현재 저장소에는 `v0.5.0` tag가 없으므로 API를 재현할 때 package version과 전체 commit hash를 함께 확인하십시오. PRD/SRS는 requirement ID 근거이며 이 Wiki의 source version을 대신하지 않습니다.

## 현재 제품 경계

- `AuthenticatedUser.sub` 기반 user scope 문서 ingestion·retrieval·generation
- SQLite + SQLAlchemy metadata persistence
- 주입된 Milvus client를 사용하는 `MilvusLiteVectorStore`
- dms-core + MinIO 원문 asset lifecycle adapter
- Ollama embedding/generation adapter
- 명시적 `ServiceConfigs`/`ServiceBundle` composition
- HTTP 서버가 아닌 동기 Python library

## Wiki 문서

- [공개 API 레퍼런스](API-Reference)
  - version-identifiable API baseline
  - package/submodule `__all__` 전체 export
  - protocol, facade, factory, configuration, storage, adapter
  - 구현 source·테스트·PRD/SRS·예제 추적표
- [사용 예제](Examples)
  - 외부 서비스 없는 first-success
  - user scope와 document lifecycle
  - Factory와 host-owned client
  - 명시적 runtime settings와 ServiceBundle
  - DMS asset와 advanced domain service
- [설정 레퍼런스](Configuration)
  - explicit `ServiceConfigs`
  - Milvus/Ollama 기본값과 우선순위
  - DMS client assembly 경계
  - MetadataStore/ServiceBundle lifecycle ownership

## 권장 시작점

| 사용 목적 | 시작점 |
|---|---|
| 애플리케이션 기본 facade | `from rag_system_core import RAGCore` |
| 외부 서비스 없는 검증 | [Examples §1](Examples) |
| 파일·문서·progress lifecycle | [Examples §2](Examples) |
| DMS와 RAG collaborator 직접 조립 | `DocmeshRAGServiceFactory.from_clients(...)` |
| host raw client에서 adapter 조립 | `DocmeshRAGServiceFactory.from_host_clients(...)` |
| Ollama/Milvus bundle 조립 | `build_docmesh_runtime_plan(...)` + `assemble_docmesh_services(...)` |
| 전체 export 추적 | [API-Reference §9](API-Reference) |

## 공개 API의 기준

정상 애플리케이션은 package root 또는 API page에 명시된 public module-qualified import만 사용해야 합니다. `__all__`에 없는 내부 helper와 process environment 자동 loader는 호환성 계약이 아닙니다. 현재 구현에는 health-check API가 없습니다.

## 검증

저장소 root에서 canonical test command를 실행합니다.

```bash
uv run pytest -q
```

문서 기준이 바뀌면 API/Examples/Configuration의 version block과 traceability table을 함께 갱신하십시오.
