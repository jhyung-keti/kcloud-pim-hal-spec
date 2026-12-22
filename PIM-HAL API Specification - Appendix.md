# PIM-HAL API Specification - Appendix

|     |     |     |
| --- | --- | --- |
| **Version  <br>** | **Date  <br>** | **Changes** |
| v0<br> | 2026.10.15 | Initial Release |
| v1<br> | 2026.12.09 | Added type definitions, device kind, maximum number of resident weights, element-range copy, HOST/DEVICE/MODEL origin of CounterSample values, GEMV/GEMM data movement and arithmetic intensity |

본 부록은 본문 1~5장의 실행 규칙을 API 원형과 자료형으로 정리하고, 요청을 구성하는 방법과 결과의 사용 시점을 예시로 설명한다. API 표기는 언어 독립적인 호출 규약이며, 자원의 소속·실행 순서·오류 처리는 본문과 같은 규칙을 적용한다.

<br>

## A.1 표기와 공통 규칙

API 표기의 `→` 뒤에는 정상 반환값의 자료형을 적으며, `void`는 정상 반환 시 별도 데이터가 없음을 나타낸다. `T[]`는 T 값의 배열, `map<K,V>`는 키와 값의 대응표, `T?`는 T 또는 `null`이다. 선택 인자의 기본값인 `None`은 값을 지정하지 않은 상태를 뜻한다. 호출에 실패하면 정상 반환값 대신 `HALError`를 반환한다.

정수 자료형의 숫자는 비트 수를 나타낸다. `uintN`은 부호 없는 N비트 정수, `intN`은 부호 있는 N비트 정수이므로 uint64의 범위는 0~2⁶⁴−1이다. `string`은 문자열, `bytes`는 바이트열, `float64`는 64비트 부동소수점 수를 의미한다.

인자 이름 `ctx`, `d`, `b`, `q`, `list`, `s`, `m`, `k`는 각각 실행 환경, 디바이스, 버퍼, 커맨드 큐, 커맨드 리스트, 세마포어, 프로그램, 실행 함수를 지정한다. 같은 호출에서 사용하는 HAL 자원은 동일 HALContext에 소속되며, 연산 버퍼와 실행 함수는 커맨드 큐의 디바이스에 소속된다. 다른 디바이스의 버퍼를 복사하거나 세마포어를 기다리는 경우에는 A.4와 A.6의 예외를 적용한다.

연산·복사·완료 기록·커맨드 큐 대기는 요청 접수에 성공하면 작업 식별자를 반환하고, 디바이스 작업의 완료까지 기다리지 않는다. HAL은 선행 의존성과 자원 조건이 충족되면 추가 실행 개시 호출 없이 작업을 진행하며, 런타임은 세마포어의 완료값으로 작업 완료를 확인한다. 작업 식별자는 오류·계측 기록을 접수한 요청과 연결하는 데 사용한다.

생성·접수 전에 오류를 확인하면 해당 호출에서 새로 확보한 자원을 정리하고, 기존 자원과 이미 접수한 작업은 유지한다. 접수 후에는 작업이 사용하는 저장 영역·프로그램·동기화 자원을 완료 또는 안전한 중단까지 유지하며, 오류를 보고한 시점과 디바이스의 접근이 종료된 시점을 구분한다. 사용 중인 자원의 해제와 수명·상태 조건 위반에는 `INVALID_STATE`를 반환한다.

### 공통 자료형

| 자료형 | 정의  |
| --- | --- |
| `HALContext` | 사용할 백엔드·디바이스와 생성 자원을 관리하는 실행 환경을 지정하는 값 |
| `HALDevice` | HALContext에 포함된 개별 디바이스를 지정하는 값 |
| `DevBuffer` | 디바이스에서 사용할 데이터 저장 영역을 지정하는 값 |
| `CmdQueue` | 개별 디바이스의 커맨드 큐를 지정하는 값 |
| `CmdList` | 개별 디바이스에 기록한 커맨드 리스트를 지정하는 값 |
| `Semaphore` | 완료값과 실패 상태를 관리하는 동기화 자원을 지정하는 값 |
| `Module` | 디바이스에 로드한 프로그램을 지정하는 값 |
| `Kernel` | 프로그램에서 선택한 실행 함수를 지정하는 값 |
| `CommandId` | HALContext에서 접수한 개별 요청을 구분하는 식별자. 값의 형식은 언어 바인딩에서 정의 |
| `DeviceId` | `{backend: string, id: string}`. 백엔드 이름과 해당 백엔드의 디바이스 식별자 |
| `DLDevice` | DLPack의 `{device_type: int32, device_id: int32}` |
| `DLDataType` | DLPack의 `{code: uint8, bits: uint8, lanes: uint16}` |
| `Scalar` | `{dtype: DLDataType, value: 스칼라 값}`. 값은 지정 자료형의 표현 범위 안에 해당 |
| `ExternalTensor` | DLPack 1.0 이상의 `DLManagedTensorVersioned`에서 취득한 텐서 정보와 수명 관리 정보를 유지하는 외부 텐서 값 |
| `HALError` | `{code: 오류 코드, detail: string}`. detail에는 실패한 API·원인과 확인 가능한 디바이스·작업 식별자를 포함 |
| `DeviceRef` | `HALDevice` 또는 `DLDevice`. 전송 경로 조회와 전송 통계에서 호스트 메모리를 포함한 디바이스를 지정 |
| `CopyOperand` | `DevBuffer` 또는 `ExternalTensor`. 한 복사에는 DevBuffer가 적어도 하나 포함 |
| `DevAddress` | 디바이스 커널에 전달해 다른 디바이스의 버퍼를 지정하는 주소. 값의 형식은 언어 바인딩에서 정의 |
| `PeerRmaInfo` | `{rank: uint32, ranks: uint32, bases: DevAddress[]}`. 이 디바이스의 순번, RMA에 참여하는 디바이스 수, 디바이스별 주소 변환 기준 |

런타임의 언어 바인딩은 DLPack 텐서를 ExternalTensor로 받아 수명을 관리하고, HAL은 버전·디바이스·자료형·형상과 메모리 접근 조건을 검사한다. 

`strides`는 각 차원에서 다음 원소까지의 간격을 원소 수로, `byte_offset`은 저장 영역에서 데이터가 시작되는 위치를 바이트 수로 나타낸다. 읽기 전용 플래그는 쓰기 요청의 허용 여부를 판단하는 데 사용하며, 8비트 미만 자료형은 비트 포장·패딩 방식까지 확인해 지원 여부를 판정한다.

HAL은 작업이 종료될 때까지 원래 저장 영역과 관리 정보를 유지한다. 지원하지 않는 버전·디바이스·자료형에는 `UNSUPPORTED_CAPABILITY`를, 잘못된 형상·접근 요청에는 `INVALID_ARGUMENT`를 반환한다. 해석할 수 없는 major 버전에서는 텐서의 나머지 필드에 접근하지 않고 텐서의 deleter를 호출한다.

### 열거값

| 구분  | 값   |
| --- | --- |
| 디바이스 상태 `DeviceStatus` | `AVAILABLE`, `UNAVAILABLE` |
| 커맨드 큐 상태 `QueueState` | `READY`, `FAILED` |
| 커맨드 큐 모드 `QueueMode` | `DISPATCH`, `IN_ORDER`, `RELAXED_ORDERING` |
| 완료 조회 `QueryStatus` | `PENDING`, `REACHED`. 실패 상태이면 HALError |
| 메모리 종류 `MemoryKind` | `DEVICE`, `PIM` |
| 버퍼 용도 `BufferUsage` | `GENERAL`, `WEIGHT`, `INPUT`, `OUTPUT`, `WORKSPACE` |
| 접근 권한 `Access` | `READ`, `WRITE`, `READ_WRITE` |
| 공통 배치 | `ROW_MAJOR`, `COLUMN_MAJOR`, `AUTO`. 추가 배치는 백엔드가 공개한 식별자 |
| 전송 방식 `PathKind` | `DIRECT`, `HOST_STAGED` |
| 결과 단계 `ResultStage` | `FINAL`, `PARTIAL` |

공통 오류 코드의 의미는 다음과 같으며, API별 발생 조건은 각 절에서 구체화한다.

| 오류 코드 | 의미  |
| --- | --- |
| `INVALID_ARGUMENT` | 인자 값·차원·자료형 조합 또는 접근 권한이 요청 조건과 맞지 않음 |
| `INVALID_DEVICE` | 자원의 HALContext 또는 디바이스 소속이 호출 조건과 맞지 않음 |
| `INVALID_STATE` | 해제된 자원, 사용 중인 자원의 해제 등 수명·상태 규칙 위반 |
| `PLACEMENT_MISMATCH` | 버퍼나 연산에 필요한 메모리 영역·배치 조건 불충족 |
| `OUT_OF_MEMORY` | 메모리 확보 실패 |
| `UNSUPPORTED_CAPABILITY` | 요청한 연산·기능·입력 형식·버전 등의 미지원 |
| `EXECUTION_FAULT` | 접수한 작업을 실행하는 중 발생한 오류 |
| `TIMEOUT` | 호스트 대기의 제한시간 초과 |
| `DEVICE_UNAVAILABLE` | 디바이스 연결 또는 안전한 실행 상태를 확인할 수 없어 요청 수행 불가 |
| `DEVICE_BUSY` | 다른 사용자의 독점 등으로 접수에 필요한 디바이스 제어권 확보 불가 |

<br>

## A.2 실행 환경·디바이스·기능 조회

런타임은 실행 환경에 포함된 디바이스를 조회한 뒤, 연산과 메모리 조건을 충족하는 디바이스를 선택한다. 디바이스 특성과 지원 기능은 정적 판단에 사용하고, 상태·가용량 조회는 현재 요청을 처리할 수 있는지 판단하는 데 사용한다.

| API 원형 | 인자와 정상 반환값 |
| --- | --- |
| `create(backends: string[], device_ids=ALL) → HALContext` | 등록된 백엔드 이름과 사용할 DeviceId 목록. ALL이면 지정한 백엔드의 디바이스 전체 선택 |
| `destroy(ctx: HALContext) → void` | 실행 환경과 소속 자원 정리. 사용 중인 자원이 있으면 INVALID\_STATE |
| `versions(ctx: HALContext) → VersionInfo` | 런타임 API와 HAL 인터페이스 버전 |
| `devices(ctx: HALContext) → HALDevice[]` | 실행 환경에 포함된 디바이스 목록 |
| `properties(d: HALDevice) → DeviceInfo` | 디바이스 특성과 메모리 제약 |
| `status(d: HALDevice) → DeviceStatus` | AVAILABLE 또는 UNAVAILABLE |
| `capacity(d: HALDevice) → CapacityInfo` | 현재 메모리 가용량과 같은 HALContext의 가중치 버퍼 목록 |
| `operations(d: HALDevice) → OperationInfo[]` | 지원하는 사전 정의 연산 정보 |
| `query_capability(d: HALDevice, key: string) → bool` | 지원하면 true, 미지원 또는 알 수 없는 key이면 false |

`device_ids`에 목록을 전달하면 `DeviceId[]`를 사용한다. DeviceId는 백엔드 이름과 디바이스 식별자를 묶은 선택 정보이며, 실제 연산 API에는 `devices`로 받은 HALDevice를 전달한다. 식별자를 모르는 경우에는 ALL로 환경을 생성하고 각 HALDevice의 properties에서 DeviceId를 확인할 수 있다.

| 반환 자료형 | 필드  |
| --- | --- |
| `VersionInfo` | `api`, `hal`. 각각 `{major: uint32, minor: uint32}` |
| `DeviceInfo` <br>(본문 2.1절) | `identifier`, `device_kind`, `attachment`, `issuer`, `mem_layout_spec`, `dev_shmem`, `arbitrate_level`, `semaphore_max_value` |
| `CapacityInfo` | `available_bytes: map<MemoryKind, uint64>`, `resident_weights: DevBuffer[]`, `max_resident_weights: uint32 또는 null`. 상주 가중치의 수를 제한하지 않으면 null |
| `OperationInfo` | 연산 이름, 피연산자 이름, 매개변수 정의·기본값·허용값 집합, 지원 자료형 조합과 크기·배치·접근·작업 공간·수치 처리 조건 |

DeviceInfo는 다음 필드로 디바이스의 연결 구성과 메모리 제약을 제공한다.

available\_bytes는 DEVICE·PIM 등 디바이스가 지원하는 메모리 종류별 가용 바이트 수를 반환한다. DEVICE와 PIM의 가용량에 같은 물리 메모리 영역이 포함되면 두 값을 합산하지 않는다. 조회 결과는 메모리를 예약하거나 이후 할당의 성공을 보장하지 않는다.

| 필드  | 반환 정보 |
| --- | --- |
| `identifier` | `device_id: DeviceId`, `name: string`, `vendor: string`, `driver_version: string?`, `firmware_version: string?` |
| `device_kind` | PIM/GPU/CPU/OTHER |
| `attachment` | DIMM/GPU\_PACKAGE/PCIE\_CARD/OTHER. PIM이 아니면 null |
| `issuer` | HOST\_CPU/XPU/PIM\_CORE/CARD\_CONTROLLER. PIM이 아니면 null |
| `mem_layout_spec` | 지원 메모리 종류·배치 식별자·정렬 단위와 타일·뱅크 조건 |
| `dev_shmem` | 같은 HALContext에서 물리 메모리 영역을 공유하는 DeviceId 목록 |
| `arbitrate_level` | DEVICE/RANK/CHANNEL/BANK/NONE |
| `semaphore_max_value` | 정상 완료값의 상한인 uint64 값 |

attachment는 물리 연결 형태, issuer는 PIM 제어 명령을 발행하는 주체를 나타낸다. 예를 들어 issuer=XPU인 PIM 백엔드는 xPU를 통해 제어 명령을 발행하면서 선택한 PIM 디바이스에서 계산을 수행한다. 물리 메모리 공유 여부는 dev\_shmem으로 확인하되, 실제 접근·배치·캐시 조건은 별도로 검사한다.

arbitrate\_level은 PIM 연산과 일반 메모리 접근이 충돌할 때 함께 사용을 제한하는 범위이다. BANK이면 서로 다른 버퍼라도 같은 뱅크를 사용하면 제한 대상이며, NONE이면 장치가 추가적인 PIM 접근 제한을 요구하지 않음을 의미한다. 데이터 생성·사용 순서는 제한 단위와 별개로 런타임이 지정한다.

제조사별 배치 조건의 세부 표현은 백엔드가 공개하며, 실제 할당·연산 가능 여부는 A.3과 A.5의 검사 API로 확인한다. PIM의 주소 매핑과 뱅크 관계는 백엔드가 실제 저장 위치를 기준으로 검사하므로 런타임이 HAL 참조 값을 물리 주소로 해석할 필요는 없다.

status가 AVAILABLE이면 요청 대상으로 사용할 수 있지만, 개별 커맨드 큐의 접수 상태나 메모리 여유까지 보장하지는 않는다. UNAVAILABLE은 연결 단절·실행 장애 등으로 디바이스를 안전하게 사용할 수 있는지 확인되지 않은 상태이며, 새 작업을 접수하지 않는다. 런타임은 queue\_status와 capacity를 함께 확인하고, available\_bytes는 조회 시점의 가용량으로 사용하며 이후 할당을 보장하는 예약으로 해석하지 않는다. 물리 메모리를 공유하는 디바이스의 가용량에는 같은 저장 영역이 포함될 수 있으므로 중복을 반영해 할당 계획을 세운다.

resident\_weights는 해당 디바이스에 소속된 같은 HALContext의 `usage=WEIGHT` 버퍼 목록이다. 실제 가중치 적재 여부와 내용의 유효성·재사용 가능 여부는 런타임이 관리한다. operations는 사전 정의 연산만 열거하며, 로드한 프로그램의 함수는 A.8의 kernel\_metadata로 확인한다.

### 기능 식별자

| key | 지원 기능 |
| --- | --- |
| `EXTERNAL_MEMORY` | 외부 메모리를 복사 없이 사용하도록 등록 |
| `NATIVE_SYNC` | HAL과 외부 프레임워크 사이의 완료점 연동 |
| `IN_ORDER_QUEUE` | IN\_ORDER 커맨드 큐 |
| `RELAXED_ORDERING_QUEUE` | RELAXED\_ORDERING 커맨드 큐 |
| `TIMING` | 작업별 실행 시간 조회 |
| `PROFILING` | 프로파일링 세션과 지표 수집 |
| `COUNTERS` | 링크·메모리·디바이스 카운터 조회 |
| `PEER_RMA` | 같은 HALContext의 다른 디바이스가 소유한 DevBuffer를 디바이스 커널이 주소 변환 정보로 직접 읽고 쓰는 접근<br>미지원 시 디바이스 간 데이터 이동은 2.3.1절의 복사로 수행한다. |

<br>

프로그램 로드 지원 여부는 A.8의 `code_formats` 결과로 확인하고, NATIVE\_SYNC의 지원 방향·버전·외부 디바이스는 A.9의 `interop_formats`로 확인한다. 기능 조회의 true는 해당 기능이 제공됨을 나타내며, 실제 메모리·버전·디바이스 조합에는 세부 지원 조건을 적용한다. HAL 내부의 다른 디바이스 세마포어를 기다리는 queue\_wait는 공통 기능으로 제공한다.

신규 백엔드는 이름·지원 HAL 버전·디바이스 열거 방법·공통 API 구현과 기능·형식 명세를 등록한다. HAL은 초기화 전에 등록된 major 버전의 호환성을 확인하며, 기존 호출 의미를 유지하는 minor 기능은 지원 여부 조회로 구분한다. 제조사 고유 항목은 제조사 이름을 포함해 등록한다.

<br>

## A.3 버퍼 형식·검사·할당

런타임은 BufferDesc로 데이터의 논리 형상과 저장 조건을 지정하고, HAL은 장치별 정렬·패딩·배치 규칙을 적용해 메모리를 할당한다. `memory_kind=PIM`은 PIM 연산에 필요한 영역과 배치 조건을 적용한다는 의미이며, CPU·xPU와 같은 DRAM을 사용하는 구성에서도 PIM용 주소·타일·뱅크 조건을 적용할 수 있다.

### BufferDesc

| 필드  | 자료형과 값 |
| --- | --- |
| `shape` | `int64[]`. 차원 크기는 양수. 빈 배열은 스칼라 한 개 |
| `dtype` | DLDataType |
| `memory_kind` | DEVICE 또는 PIM |
| `usage` | GENERAL/WEIGHT/INPUT/OUTPUT/WORKSPACE |
| `layout` | ROW\_MAJOR/COLUMN\_MAJOR/AUTO 또는 공개된 배치 식별자 |

| API 원형 | 인자와 정상 반환값 |
| --- | --- |
| `check_buffer_desc(d: HALDevice, desc: BufferDesc) → BufferCheck` | 할당 조건의 지원 여부, 필요 바이트와 적용 배치 |
| `allocate(d: HALDevice, desc: BufferDesc) → DevBuffer` | 지정한 디바이스에 메모리 할당 |
| `buffer_info(b: DevBuffer) → BufferInfo` | 버퍼의 소속·실제 형식·배치·저장 영역 크기·접근 권한 |
| `free(b: DevBuffer) → void` | 할당 메모리 또는 외부 메모리 등록 해제 |
| `import_buffer(d: HALDevice, tensor: ExternalTensor, access: Access, desc: BufferDesc?=None) → DevBuffer` | 직접 접근·배치 조건을 충족한 외부 저장 영역 등록 |

| 반환 자료형 | 필드  |
| --- | --- |
| `BufferCheck` | `supported: bool`, `required_bytes: uint64?`, `layout: string?`, `code: string`, `detail: string` |
| `BufferInfo` | `device: HALDevice`, `desc: BufferDesc`, `allocated_bytes: uint64`, `access` |

check\_buffer\_desc가 지원 가능으로 판정하면 code=OK와 함께 정렬·패딩을 포함한 required\_bytes 및 적용할 layout을 반환한다. 지원하지 않으면 원인을 code·detail로 반환하고 required\_bytes·layout은 null로 둔다. 잘못된 HALDevice 등 검사 요청 자체의 오류는 HALError로 반환한다.

검사와 할당에는 같은 배치 규칙을 적용하지만, 검사는 메모리를 예약하지 않으므로 실제 주소·뱅크 위치와 할당 성공을 확정하지 않는다. 검사에서 반환한 배치 형식을 고정하려면 해당 식별자를 desc.layout에 지정해 할당한다. AUTO를 유지하면 백엔드가 지원 범위에서 배치를 선택하며, buffer\_info는 실제 배치가 반영된 desc와 allocated\_bytes를 반환한다. 할당 조건을 충족하지 않으면 PLACEMENT\_MISMATCH, 필요한 메모리를 확보하지 못하면 OUT\_OF\_MEMORY를 반환한다.

버퍼를 사용하는 복사·연산이 접수되어 대기 중이거나 실행 중이면 free는 INVALID\_STATE로 해제를 거절하며, 이미 접수한 작업은 유지한다. 오류가 발생한 작업도 디바이스의 버퍼 접근 종료를 확인하기 전에는 해제하지 않는다.

### 외부 메모리 등록

import\_buffer는 기존 저장 영역을 지정하는 DevBuffer와 관리 정보를 생성하며, 데이터를 복사하거나 저장 배치를 변환하지 않는다. desc를 지정하면 shape·dtype은 외부 텐서와 일치해야 하며, memory\_kind·layout·usage는 기존 저장 영역에서 충족할 조건으로 검사한다. PIM의 가중치나 작업 공간으로 등록할 때도 같은 방법으로 용도와 배치를 지정한다.

desc를 생략하면 외부 텐서와 백엔드가 확인한 저장 정보를 기준으로 BufferDesc를 구성하고 usage는 GENERAL로 설정한다. 등록에서 layout=AUTO는 기존 저장 영역에 적용된 지원 배치를 확인하는 요청이며, 데이터를 재배치하는 요청은 아니다.

배치를 확인할 수 없거나 PIM 조건을 충족하지 않으면 PLACEMENT\_MISMATCH, 직접 접근을 지원하지 않으면 UNSUPPORTED\_CAPABILITY를 반환한다. 원래 메모리의 권한을 넘는 access와 형상·자료형 불일치는 INVALID\_ARGUMENT이다. 등록이 불가능한 데이터는 런타임이 실행 디바이스에 버퍼를 할당한 뒤 복사한다.

등록한 버퍼의 allocated\_bytes는 등록된 저장 영역의 크기를 나타낸다. free는 모든 사용이 종료된 뒤 HAL 등록과 유지 참조를 해제하며, 원래 저장 영역의 해제는 메모리 소유자의 규약을 따른다.

### PIM 접근 제어

HAL은 실제 메모리 위치와 arbitrate\_level을 기준으로 충돌하는 HAL 작업의 실행을 조정한다. 백엔드는 PIM 모드 전환이 영향을 주는 범위도 arbitrate\_level에 반영한다. 외부 프로세스의 독점 등으로 접수에 필요한 제어권을 확보하지 못하면 DEVICE\_BUSY를 반환하지만, HAL 내부 작업 사이의 충돌은 실행 순서를 조정해 처리한다.

런타임은 PIM 실행 전에 같은 제한 범위의 외부 CPU·xPU 접근을 완료하고, PIM의 접근이 끝난 뒤 후속 외부 접근을 시작하도록 연결한다. 백엔드는 장치가 요구하는 uncacheable 매핑·캐시 비우기·무효화·PIM 모드 전환과 요청 순서를 처리하며, 필요한 처리를 작업 완료 조건에 포함한다.

CPU 주소 매핑, 디바이스 직접 접근, 캐시 일관성은 각각의 지원 조건으로 확인한다. MMIO나 도어벨을 사용하는 장치의 제어 레지스터 접근은 백엔드가 처리하고, DevBuffer에는 입출력·가중치 등 연산 데이터를 지정한다.

### 다른 디바이스 버퍼의 직접 접근

| API 원형 | 정상 반환값 |
| --- | --- |
| `peer_rma(d: HALDevice) → PeerRmaInfo` | `{rank: uint32, ranks: uint32, bases: DevAddress[]}`. 이 디바이스의 순번, 같은 HALContext에서 RMA에 참여하는 디바이스 수, 디바이스별 주소 변환 기준 |
| `rma_address(b: DevBuffer) → DevAddress` | 커널에 전달해 같은 순번의 다른 디바이스 버퍼를 지정하는 주소 |

RMA를 지원하지 않는 디바이스에는 UNSUPPORTED\_CAPABILITY, 주소 변환 대상이 아닌 메모리 영역의 버퍼에는 PLACEMENT\_MISMATCH를 반환한다. 상대 버퍼의 주소는 자기 버퍼의 주소에 두 디바이스의 변환 기준 차이를 더해 얻으며, 읽기 전 완료 대기와 재사용 규칙은 본문 3.5.2절을 따른다.

## A.4 데이터 전송

데이터를 사용하는 디바이스에서 원본 저장 영역에 직접 접근할 수 없거나 연산 배치가 다르면 런타임은 복사 경로를 선택한다. 전송 경로 조회의 DeviceRef에는 HALDevice 또는 DLDevice를 지정하며, 복사 인자인 CopyOperand에는 DevBuffer 또는 ExternalTensor를 전달한다. 한 복사에는 DevBuffer가 적어도 하나 포함된다. DevBuffer 인자에는 복사할 원소 범위(첫 원소의 위치와 원소 수)를 함께 지정할 수 있고, 지정하지 않으면 버퍼 전체를 복사한다.

| API 원형 | 인자와 정상 반환값 |
| --- | --- |
| `transfer_paths(src_device: DeviceRef, dst_device: DeviceRef) → PathInfo[]` | 디바이스 조합의 전송 경로 후보 |
| `enqueue_copy(q: CmdQueue, dst: CopyOperand, src: CopyOperand, path_id=AUTO) → CommandId` | 선택 경로로 복사를 접수 |

PathInfo는 다음 공통 필드로 경로의 지원 범위를 제공한다. path\_id는 해당 HALContext와 원본·목적지 디바이스 조합에서 사용하며, 생략하거나 AUTO로 지정하면 HAL이 실제 버퍼 조건에 맞는 경로를 선택한다.

| 필드  | 자료형과 의미 |
| --- | --- |
| `path_id` | string. 복사 요청에 전달할 경로 식별자 |
| `kind` | PathKind. DIRECT는 호스트 중간 버퍼 없이 전달하고, HOST\_STAGED는 호스트 중간 버퍼를 거쳐 전달 |
| `dtypes` | DLDataType\[\]. 지원 자료형 목록 |
| `layout_conditions` | string\[\]. 지원 배치 변환과 크기·정렬 조건 |

| 원본  | 목적지 | 사용할 커맨드 큐 |
| --- | --- | --- |
| DevBuffer | DevBuffer | 목적지 버퍼의 디바이스 |
| ExternalTensor | DevBuffer | 목적지 버퍼의 디바이스 |
| DevBuffer | ExternalTensor | 원본 버퍼의 디바이스 |

복사에 참여하는 HAL 자원은 동일 HALContext에 소속되며, 커맨드 큐의 디바이스는 위 표의 기준을 충족해야 한다. 소속 조건을 어기면 INVALID\_DEVICE, 형상·자료형이 다르거나 읽기·쓰기 권한이 부족하면 INVALID\_ARGUMENT를 반환한다. 경로나 배치 변환을 지원하지 않으면 UNSUPPORTED\_CAPABILITY로 거절한다.

경로 조회는 디바이스 조합의 후보를 제공하고, enqueue\_copy는 실제 버퍼의 권한·배치·저장 영역을 검사한다. 원본과 목적지로 접근하는 메모리 범위가 겹치는 복사는 허용하지 않으며 `INVALID_ARGUMENT`를 반환한다.

복사가 완료되면 필요한 배치 변환·호스트 경유·캐시 처리와 최종 목적지 기록이 끝나고, 목적지에는 복사한 원본과 같은 논리 인덱스의 값이 저장된다.

런타임은 원본 생성 작업의 완료 후 복사를 시작하고, 복사 완료 후 결과를 사용하는 작업을 실행하도록 의존성을 연결한다. 저장 영역의 수명 유지가 다른 작업의 접근까지 막지는 않으므로, 외부 작업이 복사 중인 데이터를 변경하지 않도록 실행 순서를 정한다. 외부 프레임워크가 결과를 후속 작업에 보이게 하는 동기화 처리도 해당 프레임워크의 규약에 따라 연결한다.

호스트 동기식 `copy_h2d(dst, host)`와 `copy_d2h(host, src)`는 런타임의 보조 API이다. 런타임이 같은 복사 규칙으로 작업을 제출하고 완료까지 기다린다.

<br>

## A.5 연산 요청과 커맨드 큐

런타임은 디바이스가 제공하는 사전 정의 연산이나 로드한 프로그램의 함수를 요청으로 구성해 커맨드 큐에 제출한다. HAL은 요청의 지원 조건을 검사하고 접수한 뒤, 해당 커맨드 큐의 순서 규칙에 따라 실행한다.

### 요청 형식

| 표기  | 구성과 의미 |
| --- | --- |
| `OP(name, operands, params)` | 사전 정의 연산. name은 문자열, operands는 `map<string,DevBuffer>`, params는 연산별 매개변수 |
| `LAUNCH(kernel, grid, args)` | 프로그램 함수 실행. kernel은 Kernel, grid는 1~3개의 양의 정수, args는 DevBuffer 또는 Scalar의 순서 있는 목록 |
| `COPY(dst, src, path_id=AUTO)` | 커맨드 리스트에 기록할 복사 |
| `BARRIER` | 커맨드 리스트에 기록할 배리어 |

`ExecCommand`는 OP 또는 LAUNCH이다. `ListCommand`는 OP, LAUNCH, COPY 또는 BARRIER이다. 완료 기록과 커맨드 큐 대기는 ListCommand에 포함하지 않는다.

| API 원형 | 인자와 정상 반환값 |
| --- | --- |
| `check_operation(d: HALDevice, name: string, buffer_descs, params) → OperationCheck` | 피연산자 이름별 BufferDesc와 매개변수의 사전 검사 |
| `create_queue(d: HALDevice, mode=DISPATCH) → CmdQueue` | 개별 디바이스의 커맨드 큐 생성 |
| `submit(q: CmdQueue, command: ExecCommand) → CommandId` | 연산 요청 접수 |
| `barrier(q: CmdQueue) → CommandId` | 선행 작업 전체의 완료·메모리 동기화 후 후속 작업 실행 허용 |
| `queue_status(q: CmdQueue) → QueueStatus` | 커맨드 큐의 현재 상태 |
| `destroy_queue(q: CmdQueue) → void` | 사용이 종료된 커맨드 큐 해제 |

check\_operation의 buffer\_descs는 피연산자 이름을 키로 하는 `map<string,BufferDesc>`이며, params에는 연산별 스칼라 계수와 전치 설정을 전달한다. 반환하는 OperationCheck는 `{supported: bool, code: string, detail: string}`로 구성하며, 지원 시 code=OK와 빈 detail을, 미지원 시 원인을 반환한다.

사전 검사는 연산을 실행하거나 메모리를 예약하지 않는다. submit은 사전 검사 항목과 함께 실제 버퍼의 접근 권한·저장 영역 중복·뱅크 관계를 확인하며, 실패하면 요청을 접수하지 않는다. 실행 디바이스를 바꾸거나 후처리 작업을 추가하는 판단은 런타임이 수행한다.

### 커맨드 큐의 순서와 상태

커맨드 큐는 개별 디바이스에 생성하며, 지원되는 모드 중 하나를 선택한다. 생성한 커맨드 큐의 개수나 실제 중첩 실행 수는 장치와 백엔드 자원에 따르며, 여러 커맨드 큐를 사용하는 경우에도 각 큐의 소속 디바이스는 바뀌지 않는다.

| 모드  | 실행 순서 |
| --- | --- |
| `DISPATCH` | 기본 모드로 접수 순서대로 시작하며, 앞선 작업 완료 전에 다음 작업이 시작될 수 있음 |
| `IN_ORDER` | 앞선 작업의 완료와 메모리 동기화 후 다음 작업 시작 |
| `RELAXED_ORDERING` | 작업 시작 순서를 바꿀 수 있으나 배리어·완료 기록·커맨드 큐 대기의 의존성을 준수 |

지원하지 않는 모드에는 UNSUPPORTED\_CAPABILITY를 반환한다. 같은 버퍼를 함께 사용하는 요청의 데이터 의존성은 런타임이 지정하며, DISPATCH·RELAXED\_ORDERING에서 앞선 결과를 사용하는 작업에는 배리어 또는 완료 대기를 연결한다. 서로 다른 커맨드 큐 사이의 의존성은 같은 디바이스라도 완료 기록·대기 또는 호스트 대기로 지정한다.

여러 호스트 스레드가 같은 커맨드 큐에 동시에 제출하면 스레드 사이의 접수 순서를 보장하지 않으므로, 순서가 필요한 런타임은 호스트 스레드의 호출을 동기화한다. 자원 해제와 커맨드 리스트 변경의 동시 호출 제한에는 본문 1.2.4절을 적용한다.

QueueStatus는 `{state: QueueState, device: DeviceStatus, outstanding_count: uint64, error: HALError?}`로 구성한다. READY는 새 작업을 접수할 수 있는 상태이며 실행 중인 작업이 있어도 성립한다. FAILED는 해당 커맨드 큐의 실행 오류이다. device는 소속 디바이스의 상태이며, UNAVAILABLE이면 큐의 state와 관계없이 새 작업을 접수하지 않는다. READY의 error는 null이고 FAILED이면 원인 오류를 반환하며, 자원 접근 종료가 확인되지 않은 작업은 오류를 보고한 뒤에도 `outstanding_count`에 포함한다.

실행 오류가 발생한 커맨드 큐는 FAILED로 전환하고 미실행 작업을 시작하지 않는다. 이미 실행 중인 작업은 완료 또는 안전한 중단을 확인한 뒤 미완료 작업 수에서 제외한다. FAILED 커맨드 큐에 새 작업을 제출하면 INVALID\_STATE, UNAVAILABLE 디바이스에 제출하면 DEVICE\_UNAVAILABLE을 반환한다. 실패한 작업의 출력은 유효한 결과로 사용하지 않으며, 이미 수행한 메모리 쓰기는 자동으로 되돌리지 않는다.

FAILED 커맨드 큐는 모든 작업의 실행 종료를 확인한 뒤 해제하고 새로 생성한다. 디바이스가 UNAVAILABLE이면 드라이버 복구 등을 통해 메모리 접근 종료와 필요한 일반 모드 복귀를 확인한 뒤 기존 자원을 정리하고 HALContext를 재생성한다. 하나의 커맨드 큐에서 `outstanding_count`가 0이어도 같은 자원을 사용하는 다른 커맨드 큐와 외부 연동의 사용 종료를 함께 확인한다.

### 사전 정의 연산의 인자

| 이름  | operands의 키 | params와 기본값 |
| --- | --- | --- |
| GEMV | A, x, y | alpha=1, beta=0, trans\_a=N |
| GEMM | A, B, C | alpha=1, beta=0, trans\_a=N, trans\_b=N |
| AXPY | x, y | alpha=1 |
| DOT | x, y, z | 빈 매개변수 목록 |

alpha·beta는 연산이 허용하는 자료형의 스칼라 계수이며, 생략한 1과 0은 해당 계수 자료형으로 해석한다. trans\_a·trans\_b는 N이면 원래 행렬, T이면 행과 열을 바꿔 계산에 사용하며, 입력 버퍼의 데이터를 재배치하지 않는다. GEMV·GEMM에서 beta=0이면 기존 출력값을 읽지 않고, beta가 0이 아니면 준비된 출력값과 읽기·쓰기 권한이 필요하다. DOT의 z는 shape가 빈 배열인 스칼라 버퍼이다.

위 표는 공통 요청 형식이며 디바이스별 제공 여부는 operations로 확인한다. 추가 BLAS 계열 연산은 이름·피연산자·매개변수와 수치 조건을 같은 방식으로 공개하며, 계산 정의와 자료형별 조건은 본문 3.1절을 따른다.

### GEMV·GEMM의 데이터 이동량과 arithmetic intensity

가중치 op(A)를 PIM 메모리에 상주시킨 GEMM의 메모리 접근량은 형상(M, K, N)과 원소 크기 s 바이트로 정해진다. GEMV는 N = 1인 경우이다. 아래 표의 PIM 값은 op(B)의 열을 하나씩 실행해 열마다 가중치 전체를 뱅크에서 읽는 디바이스의 값이고 xPU 값은 가중치를 한 번만 읽는 경우의 값이다.

| 접근 | 바이트 | 열 수 N과의 관계 |
| --- | --- | --- |
| PIM 뱅크의 가중치 읽기 | N·s·MK | N에 비례 |
| xPU의 가중치 읽기 | s·MK | N과 무관 |
| 디바이스 사이의 입력·출력 이동 | s·(KN + MN) | N에 비례 |
| 부분합 회수(출력마다 부분합 L개를 남기는 디바이스) | L·s·MN | N에 비례 |

arithmetic intensity는 접근한 메모리 바이트당 연산량이며 PIM에서는 뱅크에서 읽는 바이트를 센다. 연산량은 어느 쪽에서 실행해도 2MKN FLOP이므로 두 값의 차이는 가중치 읽기에서 나온다. PIM 뱅크는 가중치 읽기만으로 N·s·MK 바이트를 접근하므로 arithmetic intensity가 2MKN / (N·s·MK) = 2/s FLOP/B를 넘지 않는다. 이 상한은 N과 무관하다. xPU는 가중치를 한 번 읽어 N개 열에 모두 쓰므로 2MKN / (s·(MK + KN + MN)) FLOP/B까지 오르고 이 값은 N과 함께 커진다.

예를 들어 4096×4096 FP16 가중치(s = 2)에서 PIM 뱅크의 arithmetic intensity는 N과 무관하게 1 FLOP/B 이하이다. xPU는 N = 1에서 1.00 FLOP/B(= 33,554,432 / 33,570,816)까지, N = 32에서 31.5 FLOP/B(= 1,073,741,824 / 34,078,720)까지 오른다. 같은 형상의 GEMV가 디바이스 사이로 옮기는 데이터는 입력과 출력 16,384 B(= 2·4096 + 2·4096)이다. 같은 GEMV를 xPU에서 실행하려면 가중치 33,554,432 B(= 2·4096·4096)를 xPU 메모리로 옮기거나 그곳에 따로 두어야 한다.

<br>

## A.6 완료 기록·조회·대기

세마포어는 작업 완료 지점을 증가하는 정수 값으로 관리한다. 런타임이 완료 기록에 값을 지정하면 HAL은 선행 작업이 끝난 뒤 그 값을 기록하고, 호스트나 다른 커맨드 큐는 같은 세마포어와 목표값으로 완료를 확인한다.

| API 원형 | 정상 동작 |
| --- | --- |
| `create_semaphore(d: HALDevice, initial=0) → Semaphore` | 초기 완료값과 정상 상태의 세마포어 생성 |
| `record_completion(q: CmdQueue, s: Semaphore, value: uint64) → CommandId` | q의 선행 작업 전체가 완료된 뒤 value 기록 |
| `query(s: Semaphore, value: uint64) → QueryStatus` | 실패 상태를 먼저 확인한 뒤 PENDING 또는 REACHED 반환 |
| `wait(s: Semaphore, value: uint64, timeout_ns=None) → void` | 목표값 도달 시 성공. 실패 또는 제한시간 초과 시 HALError |
| `queue_wait(q: CmdQueue, s: Semaphore, value: uint64) → CommandId` | 목표값 도달·메모리 동기화 뒤 q의 후속 작업 실행 허용 |
| `destroy_semaphore(s: Semaphore) → void` | 사용이 종료된 세마포어 해제 |

<br>

### 완료값의 기록과 상한

세마포어의 완료값은 기록 요청이 지정한 완료점을 나타내며, 단순히 접수한 작업 수에 따라 증가하지 않는다. initial·value는 0~semaphore\_max\_value로 지정하고, 범위 밖의 입력에는 INVALID\_ARGUMENT를 반환한다. 기록 큐는 최초 완료 기록을 접수한 커맨드 큐로 고정한다. 기록 큐와 세마포어의 HALContext 또는 디바이스가 다르면 INVALID\_DEVICE를 반환한다.

첫 기록값은 초기값보다 크고, 후속 기록값은 이전에 접수한 기록값보다 크도록 지정한다. 이전 요청이 아직 실행되지 않았어도 증가 조건을 적용하며, 기록 큐나 증가 조건을 어기면 INVALID\_STATE를 반환한다. 초기값 또는 접수한 기록값이 상한이면 같은 세마포어에 후속 값을 기록할 수 없으므로 새 세마포어로 전환한다.

새 세마포어를 사용해도 기존 기록·대기는 원래 세마포어로 완료한다. 기존 세마포어는 모든 사용이 끝난 뒤 해제하며, 런타임과 언어 바인딩은 값 증가·변환 전에 범위를 검사해 순환·초기화·상위 비트 잘림을 방지한다.

record\_completion은 같은 커맨드 큐의 선행 작업 전체가 계산·결과 기록·메모리 동기화를 마친 뒤 값을 갱신한다. PIM 연산은 요청에 포함된 타일 계산·부분합 처리·레지스터 결과 기록과 필요한 캐시 처리·모드 복구까지 완료 범위에 포함하며, 명령이나 입력 데이터의 전송 완료만으로 완료값을 갱신하지 않는다.

### 커맨드 큐 대기와 실행 조건

queue\_wait는 동일 HALContext의 다른 디바이스 세마포어도 기다릴 수 있다. 네이티브 디바이스 간 대기가 없으면 HAL이 호스트 측에서 완료를 확인해 후속 작업을 진행하며, 호출한 호스트 스레드나 다른 커맨드 큐의 제출을 막지 않는다. 목표값의 기록 요청보다 먼저 대기를 접수할 수도 있으나, 런타임은 기록 작업이 해당 대기에 막히는 순환 의존성을 구성하지 않는다.

대기 중인 PIM 작업에 사용하는 버퍼는 해제되지 않도록 유지하되, 선행 의존성이 충족되기 전에는 PIM 모드 전환이나 뱅크·채널의 독점 사용을 시작하지 않는다. 이미 실행 중인 작업의 접근 제한은 필요한 처리가 끝날 때까지 유지한다.

DISPATCH·RELAXED\_ORDERING에서 완료 기록은 선행 작업의 완료를 확인하지만 후속 작업을 막지는 않는다. queue\_wait도 지정한 완료점에 대한 의존성만 추가하므로, 같은 커맨드 큐의 선행 작업 전체를 기다리려면 배리어를 지정한다. IN\_ORDER에서는 커맨드 큐의 순서 규칙에 따라 앞선 작업이 끝난 뒤 대기를 처리한다.

### 호스트 조회·대기와 오류

query는 작업 완료를 기다리지 않고 현재 상태를 반환한다. 디바이스 SDK가 완료까지 기다리는 호출만 제공하더라도 백엔드는 별도로 추적한 작업 상태를 사용해 같은 조회 동작을 제공한다. wait의 timeout\_ns는 호스트 단조 시계로 측정하는 상대 시간이며, 0이면 즉시 판정하고 None이면 무기한 대기한다. 백엔드는 대기에서 깨어난 뒤에도 실패 상태·완료값·제한시간을 다시 확인하며, TIMEOUT은 호스트 대기만 종료한다.

목표 완료점을 보장할 수 없는 실행 오류가 발생하면 세마포어를 실패 상태로 전환한다. query·wait·queue\_wait는 완료값보다 실패 상태를 먼저 확인하며, 실패 상태는 해제까지 유지한다. 접수한 queue\_wait가 실패하면 해당 커맨드 큐의 의존 작업을 시작하지 않고, 수행할 수 없는 후속 완료 기록에도 실패를 전파한다. 자원은 오류 통지 후에도 실제 접근 종료를 확인한 뒤 해제한다.

<br>

## A.7 커맨드 리스트

커맨드 리스트는 반복 실행할 연산·복사·배리어를 미리 기록하는 목록이다. 런타임은 기록을 닫은 뒤 동일 디바이스의 커맨드 큐에 제출하며, 완료 기록과 커맨드 큐 대기는 목록 앞뒤에서 별도로 요청한다.

| API 원형 | 정상 동작 |
| --- | --- |
| `create_list(d: HALDevice) → CmdList` | 기록 상태의 목록 생성 |
| `append(list: CmdList, command: ListCommand) → void` | 커맨드와 인자 기록 |
| `close_list(list: CmdList) → void` | 기록한 요청 검사 후 닫힌 상태로 전환 |
| `submit_list(q: CmdQueue, list: CmdList) → CommandId[]` | 전체 검사 후 목록을 한 묶음으로 접수 |
| `reset_list(list: CmdList) → void` | 기록을 삭제하고 기록 상태로 전환 |
| `destroy_list(list: CmdList) → void` | 사용이 종료된 목록 해제 |

커맨드 리스트는 기록 상태로 생성하고, close\_list가 기록한 요청을 검사해 성공하면 닫힌 상태로 전환한다. 검사에 실패하면 오류를 반환하고 기록 상태를 유지하며, 잘못 기록한 요청을 교체하려면 reset\_list 후 다시 기록한다. 닫힌 목록을 제출하면 전체를 검사한 뒤 기록 순서대로 작업을 접수하고 식별자를 반환하며, 검사 실패 시에는 작업을 하나도 접수하지 않는다.

기록 상태의 목록을 제출하면 INVALID\_STATE, 목록과 커맨드 큐의 HALContext 또는 디바이스가 다르면 INVALID\_DEVICE를 반환한다. 한 번의 목록 제출로 접수한 작업 사이에는 다른 제출의 작업이 끼지 않지만, 실제 실행 순서는 커맨드 큐 모드와 기록한 배리어를 따른다. 목록은 커맨드·인자값·대상 자원 정보를 보관하며 버퍼 데이터는 복제하지 않으므로, 기록 후 버퍼·프로그램이 해제되거나 유효 조건이 바뀌면 재제출을 거절한다.

닫힌 목록은 이전 제출이 끝나기 전에도 반복 제출할 수 있다. 이전 출력을 다음 제출에서 사용하면 같은 커맨드 큐에서는 IN\_ORDER 또는 제출 사이의 배리어를 적용하고, 서로 다른 커맨드 큐에서는 완료 기록·대기로 연결한다.

목록의 모든 제출이 완료되거나 안전하게 중단된 뒤 reset\_list로 기록을 삭제하거나 destroy\_list로 목록을 해제한다. 그 전에 초기화·해제를 요청하거나 닫힌 목록에 append·close\_list를 호출하면 INVALID\_STATE를 반환하며, 동일 목록의 동시 변경·제출에는 본문 1.2.4절을 적용한다. 접수 후 자원 수명과 실행 오류는 A.1·A.5·A.6의 규칙을 따른다.

<br>

## A.8 프로그램 입력·함수 정보

런타임은 코드 형식 조회로 입력 형식과 대상 디바이스를 확인한 뒤 ModuleDesc를 구성한다. load\_module은 IR이면 지원 컴파일 경로를 적용하고, 바이너리이면 해당 형식과 대상 조건을 검사해 사용 준비를 마친 뒤 Module을 반환한다. 이후 함수 이름으로 Kernel을 선택하고, kernel\_metadata의 조건에 맞춰 실행 인자를 준비한다.

| API 원형 | 정상 반환값 |
| --- | --- |
| `code_formats(d: HALDevice) → CodeFormat[]` | 지원 입력 형식과 호환 조건. 프로그램 로드 미지원이면 빈 배열 |
| `load_module(d: HALDevice, desc: ModuleDesc) → Module` | 입력을 검사·컴파일·로드한 프로그램 |
| `kernel(m: Module, name: string) → Kernel` | 이름으로 선택한 실행 함수 |
| `kernel_metadata(k: Kernel) → KernelMetadata` | 함수의 호출·배치·수치 조건 |
| `unload_module(m: Module) → void` | 사용이 종료된 프로그램 해제. 소속 Kernel도 이후 사용할 수 없음 |

### 코드 형식과 버전

CodeFormat은 `format: string`, `input_kind: IR/BINARY`와 지원 조합의 배열인 compatibility로 구성한다. IR 입력과 바이너리 로드는 서로 다른 입력 경로로 조회하며, 각 지원 조합은 다음 문자열 필드를 가진다.

| 필드  | 대조할 입력 |
| --- | --- |
| `target` | ModuleDesc.target |
| `producer_name` | ModuleDesc.producer.name |
| `producer_version` | ModuleDesc.producer.version |
| `schema_version` | ModuleDesc.schema\_version |

런타임이 전달한 입력은 지원 조합 중 하나를 충족하며, producer\_name·producer\_version의 `*`는 해당 항목의 제약이 없음을 나타낸다. 코드 형식 자체의 버전 판정 방식은 해당 형식 명세에서 정의하므로 모든 형식에 컴파일러 버전의 완전 일치를 일괄 적용하지 않는다.

메타데이터 구조의 기준 버전은 `1.0`이며, 필수 구조나 기존 의미를 바꾸면 major를 증가시킨다. 기존 해석을 유지하는 선택 필드 추가에는 minor를 사용하고, 실제 지원 버전은 CodeFormat에 명시한다. 로드 요청의 버전을 지원하지 않으면 UNSUPPORTED\_CAPABILITY, 필수 정보가 없거나 자료형이 잘못되었으면 INVALID\_ARGUMENT를 반환한다.

### ModuleDesc

| 필드  | 자료형 |
| --- | --- |
| `format` | string |
| `payload` | bytes |
| `target` | string |
| `producer` | `{name: string, version: string}` |
| `schema_version` | string. 본 구조의 기준값은 1.0 |
| `kernels` | `map<string,KernelMetadata>`. 키는 실행 대상 함수 이름 |

### KernelMetadata

| 필드  | 구성  |
| --- | --- |
| `arguments` | 인자 순서의 배열. 각 항목은 name, DevBuffer/Scalar 구분, dtype와 제약 |
| `execution` | `dimensions: uint32`, `sizes: SizeCondition[]`, `relations: string[]`. 작업 번호의 차원 수, 차원별 작업 수 조건과 인자·grid 사이의 관계 |
| `specialization` | 컴파일 시 고정한 매개변수의 이름별 자료형·값 |
| `numerics` | 입력·누산·출력 자료형, 반올림·FMA·합산 순서·정수 오버플로·포화 처리·허용 오차 |
| `result_stage` | FINAL 또는 PARTIAL |
| `requirements` | 필요한 디바이스 기능·작업 공간·메모리 조건. PARTIAL이면 중간 결과 형식·후처리 조건 포함 |

각 버퍼 인자에는 형상·배치·용도·접근 권한과 저장 영역 중복 조건을, 스칼라 인자에는 자료형의 표현 범위와 고정값·배수 조건을 기록한다. 제약이 없는 항목도 제약 없음으로 명시해 필드 누락과 구분하며, 형상 관계나 PIM 뱅크 관계의 세부 표현·평가 방법은 코드 형식 명세에 정의한다.

실행 범위 grid는 같은 함수를 실행할 작업 단위의 개수와 작업 번호의 차원을 지정한다. execution.dimensions는 1~3이며, sizes에는 같은 개수의 SizeCondition을 기록한다. SizeCondition은 `{min: uint64, max: uint64, multiple: uint64}`로 구성하고, 지정할 작업 수는 min~max 범위 안의 multiple 배수이다. min과 multiple은 1 이상, max는 min 이상이며, min=max이면 고정 크기이다. 텐서 형상·스칼라·grid 사이의 추가 관계는 relations에 명시하고 제출 시 검사한다.

컴파일 시 고정한 매개변수는 specialization에 기록하고 실행 args에는 포함하지 않는다. 실행 시에도 Scalar 인자로 받는 값이 있으면 arguments에 별도로 정의한다. 작업 공간도 런타임이 전달하는 DevBuffer이면 arguments에 기록하고 WORKSPACE 용도를 지정하며, 백엔드가 내부에서 확보하는 경우에는 필요한 크기·배치 조건과 수명 관리 책임을 requirements에 기록한다.

컴파일러는 함수의 수치 처리 조건을 제공하고, 백엔드는 지원 가능성과 코드에서 확인되는 인자·고정값·대상 조건을 대조한다. 컴파일과 코드 생성에는 명시된 수치 조건을 적용하며, 호출 시에는 실제 버퍼와 스칼라가 메타데이터 조건을 충족하는지 검사한다.

### 최종 결과와 부분 결과

result\_stage=FINAL인 함수는 해당 연산의 최종 결과를 기록하고 완료한다. PARTIAL인 함수는 명시된 중간 결과까지 계산·기록한 뒤 완료하며, requirements에는 중간 결과를 저장하는 출력 인자, 형상·자료형·배치, 필요한 결합·후처리와 수치 조건을 기록한다.

런타임은 PARTIAL 결과의 후처리를 별도 작업으로 제출하고, PIM 함수의 완료와 필요한 복사 완료를 후처리의 시작 조건으로 연결한다. 부분합을 합치는 작업이 남아 있으면 PIM 함수의 완료만으로 최종 결과를 사용하지 않으며, 최종 결과의 준비 시점은 후처리 완료점으로 확인한다. 사전 정의 GEMV·GEMM의 완료에는 정의된 최종 결과 생성이 포함된다.

로드에 성공한 프로그램의 코드와 메타데이터는 HAL이 사용 종료까지 유지하며, unload\_module이 성공하면 소속 Kernel 값도 더 이상 사용할 수 없다. 문법·인자·차원·고정 조건 위반은 INVALID\_ARGUMENT, 미지원 형식·버전·연산은 UNSUPPORTED\_CAPABILITY, 버퍼 배치 불일치는 PLACEMENT\_MISMATCH, 디바이스 소속 위반은 INVALID\_DEVICE로 반환한다.

<br>

## A.9 외부 완료점 연동

HAL 외부 프레임워크에서 생성한 데이터를 사용하거나 HAL 결과를 외부 스트림으로 전달할 때는 완료점을 서로 연결한다. 외부 완료점은 대기용 세마포어로 가져오고, HAL 완료점은 외부 API가 기다릴 수 있는 동기화 값으로 내보낸다.

| API 원형 | 정상 반환값 |
| --- | --- |
| `interop_formats(d: HALDevice) → InteropFormat[]` | 지원 외부 동기화 형식. 미지원이면 빈 배열 |
| `import_completion(d: HALDevice, kind: string, token: NativeValue, version=None) → (Semaphore, uint64)` | 외부 완료점을 기다릴 세마포어와 목표값 |
| `export_completion(s: Semaphore, value: uint64, kind: string, version=None) → NativeToken` | 외부 API의 대기에 사용할 동기화 정보 |
| `release_native(token: NativeToken) → void` | 내보낸 동기화 정보와 유지 참조 해제 |

런타임은 interop\_formats로 kind·version·연동 방향과 외부 디바이스 조합을 확인한 뒤 요청한다. 가져오기에서 version을 생략하면 토큰의 버전 정보나 형식 정의로 해석 버전이 유일하게 결정되는 경우에만 허용하며, 모호하면 INVALID\_ARGUMENT를 반환한다. 내보내기에서 version을 생략하면 백엔드가 지원 버전을 선택해 NativeToken에 기록한다. 미지원 형식·버전·디바이스 조합이나 연동 방향에는 UNSUPPORTED\_CAPABILITY를 반환한다.

`InteropFormat`의 필드는 다음과 같다.

| 필드  | 자료형과 의미 |
| --- | --- |
| `kind` | string. 동기화 형식 식별자 |
| `version` | string. 형식 버전 |
| `directions` | IMPORT/EXPORT의 배열 |
| `external_devices` | DLDevice\[\]. 연결할 수 있는 외부 디바이스 목록 |

NativeValue는 외부 API가 완료점을 지정할 때 사용하는 값이며, 자료형과 표현은 kind·version 명세를 따른다. 백엔드는 해당 값의 소유권 이전 여부와 참조 유지 방법, 완료 대상의 변경 제한과 해제 규칙을 함께 공개한다.

NativeToken은 `kind: string`, `version: string`과 외부 API에 전달할 `value: NativeValue`를 묶어 반환한다. HAL은 내부 수명 관리 정보를 유지하고, 런타임은 token.value를 해당 외부 API에 전달해 대기를 연결한다.

- 가져온 세마포어는 외부 완료점의 대기용이다. HAL의 완료 기록은 INVALID\_STATE로 거절한다.
- 런타임은 연동 형식의 규약에 따라 원본 완료점이 먼저 해제되거나 다른 완료점으로 변경되지 않도록 관리한다.
- 가져온 세마포어는 모든 사용 종료 후 destroy\_semaphore로 해제한다.
- 내보낸 NativeToken은 모든 외부 대기가 끝난 뒤 release\_native로 해제한다. 그때까지 연결된 세마포어는 사용 중인 자원으로 취급한다.
- 실행 실패와 동기화 자원의 수명 종료는 구분한다. 실패를 알렸다는 이유만으로 원본 동기화 정보나 저장 영역을 해제하지 않는다.

네이티브 연동을 지원하지 않는 외부 조합에서는 런타임이 생산자 측 API로 완료를 호스트에서 확인하고, 결과를 후속 작업에서 읽을 수 있도록 해당 프레임워크의 동기화 처리를 마친 뒤 소비 작업을 제출한다. 결과가 소비 디바이스에서 직접 접근할 수 없는 메모리에 있으면 데이터 복사도 별도로 연결한다.

## A.10 실행 진단

실행 진단은 작업 식별자와 측정 정보를 연결해 전송량·실행 시간·장치 지표를 확인하는 기능이다. 전송 통계는 공통 기능으로 제공하고, 나머지 기능은 지원 여부와 측정 범위를 확인한 뒤 사용한다.

| API 원형 | 정상 반환값 |
| --- | --- |
| `transfer_stats(ctx: HALContext) → TransferStat[]` | 성공한 논리 복사의 누적 통계 |
| `timing(q: CmdQueue, id: CommandId) → TimingInfo` | 완료한 작업의 계측 정보 |
| `profiling_info(d: HALDevice) → ProfilingInfo` | 지원 지표와 측정 조건 |
| `profile_begin(d: HALDevice, keys: string[]) → Session` | 활성 프로파일링 세션 |
| `profile_end(session: Session) → Profile` | 세션의 측정 결과 |
| `read_counters(d: HALDevice, keys: string[]) → CounterSample[]` | 공개된 카운터의 현재 값 |

| 반환 자료형 | 필드와 의미 |
| --- | --- |
| `TransferStat` | 원본·목적지 DeviceRef, `logical_bytes: uint64`, `copy_count: uint64`. 호스트 경유도 복사로 처리 |
| `TimingInfo` | 작업 식별자, 시작·종료 시각 또는 소요 시간, HOST/DEVICE/MODEL 출처, 단위·시계 식별자·해상도·주파수·유효 비트·값의 순환 처리 규칙 |
| `ProfilingInfo` | 지원 지표 목록, 각 지표의 자료형·단위·측정 범위, 직렬화·재실행·독점 사용 조건 |
| `Profile` | 대상 디바이스와 지표별 측정값·자료형·단위·측정 범위 |
| `CounterSample` | 카운터 key, HOST/DEVICE/MODEL 출처, 값·자료형·단위·측정 범위·유효 비트·순환 처리 규칙 |

지표는 측정값과 함께 공개된 자료형·단위·측정 범위를 반환한다. 정수 카운터는 정밀도를 유지하는 자료형으로 전달하며, uint64 값을 float64로 바꾸어 유효 비트를 잃는 변환은 허용하지 않는다.

TimingInfo의 출처 HOST는 호스트 계측, DEVICE는 디바이스 계측, MODEL은 시뮬레이션 모델의 계산값을 나타낸다. 대기·전송·후처리 중 어떤 구간을 포함했는지 측정 범위에 기록하고, 서로 다른 시계의 시각은 변환 정보가 있는 경우에 비교한다. 변환 정보는 실행 중 다시 측정해 갱신하며, 한 번 정한 시계 차이를 실행 끝까지 쓰지 않는다. 지원 카운터의 key·자료형·단위·범위는 백엔드의 카운터 명세로 공개한다. CounterSample의 출처는 TimingInfo의 출처와 같은 뜻이며, 시뮬레이션 모델이 계산한 카운터 값은 MODEL로 반환한다.

timing에 미완료 작업을 지정하면 INVALID\_STATE, 해당 커맨드 큐에 속하지 않는 식별자를 지정하면 INVALID\_ARGUMENT를 반환한다. 실행에 실패한 작업은 해당 실행 오류를 반환하며, 지원하지 않는 지표·카운터·계측 기능에는 UNSUPPORTED\_CAPABILITY를 반환한다.

### 프로파일링 세션의 수명

Session은 생성한 디바이스와 HALContext에 소속되며, profile\_begin과 profile\_end는 해당 디바이스에 미완료 작업이 없을 때 수행한다. 런타임은 시작·종료 호출이 해당 디바이스의 제출 호출과 겹치지 않도록 동기화하고, 같은 디바이스에서 세션을 중첩하지 않는다.

profile\_end가 성공하면 측정 결과인 Profile을 반환하고 Session을 종료한다. 미완료 작업 등 사전 조건 위반으로 종료를 거절하면 세션을 유지하므로 조건을 충족한 뒤 다시 호출할 수 있다. 측정 결과 회수 중 복구할 수 없는 오류가 발생하면 측정 자원을 정리하고 세션을 종료한 뒤 HALError를 반환하며, 종료한 Session은 재사용하지 않는다.

HALContext를 해제할 때는 종료되지 않은 세션도 정리하되, 실행 중인 작업과 외부 연동 자원의 유지 규칙을 적용한다. 재실행이 필요한 측정은 단일 실행과 동일한 결과·메모리 효과를 유지할 수 있는 작업에 제공하며, 지원할 수 없는 작업·지표 조합은 UNSUPPORTED\_CAPABILITY로 거절한다.

<br>

## A.11 호출 예시와 의미

다음 예시는 요청 접수, 디바이스 실행과 결과 사용의 순서를 구분해 설명한다. 호출 표기는 본 부록의 인터페이스 규약을 사용하며, 실제 코드의 문법과 자료형 매핑은 각 언어 바인딩에서 정의한다.

### A.11.1 실행 환경 생성과 디바이스 정보 확인

backend\_names에는 등록된 백엔드 이름의 목록을 전달한다. 런타임은 환경을 생성한 뒤 디바이스 목록이 비어 있지 않은지 확인하고, 선택한 HALDevice로 특성과 자원 상태를 조회한다.

| 순서  | 호출  | 확인하는 내용 |
| --- | --- | --- |
| 1   | `ctx = create(backend_names)` | 사용할 실행 환경 생성 |
| 2   | `devs = devices(ctx)` | 해당 환경에 포함된 디바이스 목록 |
| 3   | `d = devs[0]` | 사용할 개별 디바이스 선택 |
| 4   | `info = properties(d)` | 디바이스 이름·메모리·배치·접근 제한 |
| 5   | `ops = operations(d)` | 지원하는 사전 정의 연산 |
| 6   | `formats = code_formats(d)` | 지원하는 IR·바이너리 입력 형식 |
| 7   | `cap = capacity(d)` | 조회 시점의 메모리 가용량과 가중치 버퍼 |

다른 디바이스의 정보를 확인하려면 devs에서 선택한 해당 HALDevice를 각 조회 API에 전달한다. 실제 연산 대상은 조회 결과와 메모리·전송 비용을 바탕으로 런타임이 결정한다.

<br>

### A.11.2 입력 복사, GEMV와 호스트 결과 회수

선택 디바이스가 GEMV와 지정한 배치를 지원하고, A·x·y는 해당 디바이스에 할당된 상태로 가정한다. host\_A·host\_x에는 준비된 입력을, host\_y에는 결과를 받을 외부 CPU 텐서를 지정하며, 각 복사 쌍의 형상·자료형·접근 권한과 경로는 지원 조건을 충족한다.

| 순서  | 호출  | 의미  |
| --- | --- | --- |
| 1   | `q = create_queue(d, DISPATCH)` | 커맨드 큐 생성 |
| 2   | `s = create_semaphore(d, 0)` | 완료 확인에 사용할 세마포어 |
| 3   | `enqueue_copy(q, A, host_A)` | 행렬 입력 복사 |
| 4   | `enqueue_copy(q, x, host_x)` | 벡터 입력 복사 |
| 5   | `barrier(q)` | 두 입력 복사가 끝난 뒤 연산 시작 |
| 6   | `submit(q, OP("GEMV", {A:A, x:x, y:y}, {}))` | 기본 계수의 GEMV 실행 |
| 7   | `barrier(q)` | 연산 결과가 준비된 뒤 결과 복사 시작 |
| 8   | `enqueue_copy(q, host_y, y)` | 결과를 호스트 메모리로 복사 |
| 9   | `record_completion(q, s, 1)` | 결과 복사까지의 완료 기록 |
| 10  | `wait(s, 1)` | 호스트가 결과 복사 완료 확인 |

10단계가 성공하면 입력 전송·GEMV·호스트 결과 복사가 모두 완료되어 host\_y를 사용할 수 있다. A의 내용이 유효하게 유지되면 반복 실행에서 행렬 전송을 생략할 수 있지만, 반복마다 입력·출력 재사용 순서와 세마포어 증가 조건은 유지한다. 모든 사용이 끝난 뒤 세마포어·커맨드 큐·버퍼·실행 환경을 해제한다.

<br>

### A.11.3 grid의 차원과 작업 수

grid는 같은 함수를 실행할 작업 단위의 개수를 지정하며, 작업 번호를 1~3차원으로 표현할 수 있다. 예를 들어 \[2,3\]이면 첫 좌표가 0~1, 둘째 좌표가 0~2인 작업을 각각 실행하므로 전체 작업 수는 6개이다.

| grid | 작업 번호의 차원 | 전체 작업 수 | 작업 번호 |
| --- | --- | --- | --- |
| `[4]` | 1차원 | 4   | 0~3 |
| `[2,3]` | 2차원 | 6   | 첫 좌표 0~1, 둘째 좌표 0~2 |
| `[2,3,4]` | 3차원 | 24  | 각 좌표가 해당 차원의 범위 안에 위치 |

작업 하나가 256개 원소를 처리하도록 컴파일된 함수는 1,024개 원소를 grid=\[4\]로 처리할 수 있다. 각 작업이 담당할 데이터 범위는 함수 코드와 컴파일 시 고정값으로 결정하고, 실제 동시 실행 수는 디바이스 자원이 허용하는 범위에서 정한다.

execution의 크기 조건이 min=1, max=64, multiple=4이면 해당 차원의 작업 수는 4·8·12·…·64 중 하나로 지정한다. 입력 텐서의 형상과 grid는 별도 값이지만, 함수가 전체 데이터를 올바르게 처리하도록 둘 사이의 관계를 실행 조건에 포함해 검사한다.

<br>

### A.11.4 부분 결과와 함수 완료

PIM이 두 부분으로 나눈 계산의 부분합을 기록하고, xPU가 부분합을 더해 최종 결과를 만드는 경우를 가정한다. 단계별 완료점은 다음 범위의 작업이 끝났음을 나타낸다.

| 단계  | 메모리에 기록되는 값 | 완료의 의미 |
| --- | --- | --- |
| PIM 부분합 함수 | 부분합 30과 20 | PARTIAL 함수 완료. 부분합을 읽을 수 있는 상태 |
| xPU 결합 함수 | 최종값 50 | 해당 연산의 최종 결과 준비 |
| 호스트 결과 복사 | 호스트 버퍼의 50 | 호스트에서 최종 결과 사용 가능 |

PIM 함수의 완료는 부분합 30과 20의 계산·기록이 끝났다는 뜻이며, 최종값 50은 xPU 결합 함수가 완료된 뒤 준비된다. 런타임은 xPU가 부분합에 접근할 수 있도록 데이터를 전달하고, PIM 완료와 필요한 복사 완료를 기다린 뒤 결합 함수를 실행한다.

최종 결과가 소비 디바이스에서 직접 접근 가능한 저장 영역에 있으면 복사를 생략할 수 있다. CPU가 직접 읽을 수 없는 디바이스 메모리에 결과가 있으면 런타임이 호스트 버퍼로 복사하고, 복사 완료 후 CPU가 결과를 사용한다.

### A.11.5 xPU 전처리·PIM 연산·xPU 후처리

같은 HALContext에서 선택한 xPU 디바이스를 d\_x, PIM 디바이스를 d\_p로 표기한다. gpu\_in·gpu\_x·gpu\_y·gpu\_out은 d\_x의 버퍼이고, W\_p·x\_p·y\_p는 d\_p의 버퍼이다. gpu\_in의 입력과 W\_p의 가중치는 이미 준비되어 있으며, 두 디바이스 사이의 복사와 GEMV의 형상·자료형·배치 조건을 충족한다고 가정한다.

k\_pre와 k\_post는 d\_x에 로드한 전처리·후처리 함수이다. 두 함수는 아래의 버퍼 인자와 grid=\[1\]을 지원하며, host\_out은 gpu\_out과 형상·자료형이 같고 쓰기 및 호스트 복사가 가능한 외부 CPU 텐서이다. 예시는 디바이스마다 DISPATCH 커맨드 큐 하나를 사용한다.

```
q_x = create_queue(d_x, DISPATCH)
q_p = create_queue(d_p, DISPATCH)
s_x = create_semaphore(d_x, 0)
s_p = create_semaphore(d_p, 0)

# xPU 전처리가 끝난 뒤 PIM 입력 복사
submit(q_x, LAUNCH(k_pre, [1], [gpu_in, gpu_x]))
record_completion(q_x, s_x, 1)
queue_wait(q_p, s_x, 1)
enqueue_copy(q_p, x_p, gpu_x)

# 입력 복사가 끝난 뒤 PIM 연산
barrier(q_p)
submit(q_p, OP("GEMV", {A:W_p, x:x_p, y:y_p}, {}))
record_completion(q_p, s_p, 1)

# PIM 연산이 끝난 뒤 xPU로 결과 복사
queue_wait(q_x, s_p, 1)
enqueue_copy(q_x, gpu_y, y_p)

# 결과 복사가 끝난 뒤 xPU 후처리와 호스트 결과 회수
barrier(q_x)
submit(q_x, LAUNCH(k_post, [1], [gpu_y, gpu_out]))
barrier(q_x)
enqueue_copy(q_x, host_out, gpu_out)
record_completion(q_x, s_x, 2)
wait(s_x, 2)
```

서로 다른 디바이스 사이에는 완료 기록·커맨드 큐 대기를, 같은 DISPATCH 커맨드 큐의 복사와 연산 사이에는 배리어를 지정한다. 마지막 호스트 대기가 성공하면 전체 실행과 결과 복사가 끝나 host\_out을 읽을 수 있다. HAL 내부의 디바이스 간 대기는 NATIVE\_SYNC 지원 여부와 관계없이 A.6의 공통 규칙을 따른다.

다중 PIM에서도 결과를 생성한 디바이스의 완료를 기다린 뒤 목적지 디바이스의 커맨드 큐로 복사하고, 복사 완료 후 소비 연산을 실행한다. 복사 원본은 복사가 끝날 때까지 변경하지 않으며, 공유 저장 영역을 사용하는 구성에서는 A.3의 등록·접근 조건을 충족하고 모든 소비자의 사용 종료 후 데이터를 변경한다.

런타임은 위 실행 순서의 지원 여부를 확인한 뒤, 데이터 이동·배치 변환·대기·연산·후처리 비용과 가중치 재사용 효과를 비교해 PIM 오프로딩 여부를 결정한다. HAL은 지원 조건과 관측 정보를 제공하며 실행 대상을 자동 변경하지 않는다.

<br>

## A.12 참고문헌

API 이름·자료구조·지원 기능·기본 커맨드 큐 모드·오류 코드는 본 스펙의 설계 정의이다. 아래 문헌은 실행 모델, 동기화 의미, 외부 데이터 형식과 PIM 구현 특성을 검토한 기술적 근거이다. 문헌별 참고 범위는 표에 표시한다. 

| 번호  | 문헌  | 참고 내용과 관련 절 |
| --- | --- | --- |
| \[1\] | NVIDIA. _CUDA Programming Guide_, [Asynchronous Execution](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/asynchronous-execution.html), [Advanced CUDA APIs and Features](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-host-programming.html). | 비동기 작업 제출, 스트림·이벤트 의존성, 동시 실행과 계측. 본문 3.2·3.3·5.3절, A.5·A.6·A.10절 |
| \[2\] | oneAPI. _Level Zero Specification_, [Core Programming Guide](https://oneapi-src.github.io/level-zero-spec/level-zero/latest/core/PROG.html). | 커맨드 큐·커맨드 리스트·동기화와 실행 순서 모델. 본문 3.2·3.4절, A.5·A.7절 |
| \[3\] | Khronos Group. [_SYCL 2020 Specification_](https://registry.khronos.org/SYCL/specs/sycl-2020/html/sycl-2020.html), §§4.6.5–4.6.6 및 §4.13. | 기본 out-of-order 큐와 선택 속성인 in-order 큐, 이벤트 의존성과 비동기 오류 처리. 본문 3.2·3.3·5.2절, A.5·A.6절 |
| \[4\] | IREE Project. [_CUDA HAL Driver_](https://iree.dev/developers/design-docs/cuda-hal-driver/), [HAL semaphore 인터페이스](https://github.com/iree-org/iree/blob/main/runtime/src/iree/hal/semaphore.h). | 공통 HAL과 백엔드의 역할, 증가하는 완료값, 호스트 보조 대기, 세마포어 실패 상태와 외부 완료점 연동. 본문 1.1·3.3·3.5·5.2절, A.6·A.9절 |
| \[5\] | DLPack Project. [_C API_](https://dmlc.github.io/dlpack/latest/c_api.html), [_Python Specification_](https://dmlc.github.io/dlpack/latest/python_spec.html). | 디바이스·자료형·형상·strides·byte\_offset, 버전 관리형 텐서, 읽기 전용 표시와 메모리 수명. 본문 2.2·2.3절, A.1·A.3·A.4절 |
| \[6\] | Triton Project. [_Vector Addition_](https://triton-lang.org/main/getting-started/tutorials/01-vector-add.html), [program\_id](https://triton-lang.org/main/python-api/generated/triton.language.program_id.html), [compiler.py](https://github.com/triton-lang/triton/blob/main/python/triton/compiler/compiler.py). | grid와 작업 번호, 컴파일 시 고정값, IR 입력과 컴파일 메타데이터의 구성 사례. 본문 4.1·4.2절, A.8·A.11.3절 |
| \[7\] | Netlib. [_BLAS: Basic Linear Algebra Subprograms_](https://www.netlib.org/blas/), [DGEMV](https://www.netlib.org/blas/dgemv.f), [DGEMM](https://www.netlib.org/blas/dgemm.f). | GEMV·GEMM·AXPY·DOT의 계산 정의와 계수·전치 조건. 본문 3.1절, A.5절 |
| \[8\] | Kim, Jin Hyun, et al. "Aquabolt-XL: Samsung HBM2-PIM with in-memory processing for ML accelerators and beyond." _2021 IEEE Hot Chips 33 Symposium (HCS)_, [발표 자료](https://www.hc33.hotchips.org/assets/program/conference/day1/20210813_HC33_Aquabolt-XL_PIM_Jin_Kim_slide.pdf). | DRAM 커맨드에 의한 PIM 명령 실행(p.8·p.9), 두 뱅크가 공유하는 PIM 실행 유닛(p.9), 레지스터·뱅크 사이의 데이터 이동(p.10), PIM 동작 모드와 모드 전환, PIM용 예약 메모리 공간에 매핑된 레지스터(p.11), PIM 소프트웨어 스택(p.12). 본문 1.1·2.1·2.2·3.3·3.5·5.2·5.4절, A.2·A.3·A.6절 |
| \[9\] | Kim, Jin Hyun, et al. "Samsung PIM/PNM for Transformer Based AI: Energy Efficiency on PIM/PNM Cluster." _2023 IEEE Hot Chips 35 Symposium (HCS)_, [발표 자료](https://www.hc2023.hotchips.org/assets/program/conference/day1/PIM/23_HC35_PIM_PNM_Samsung_final.pdf). | PIM 소프트웨어 스택(p.16), PIM-SYCL의 큐 제출과 PIM handler(p.17), OneMCC(p.18). 본문 1.1·3.5.1절 |

<br>