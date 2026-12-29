# smap

[![Go Reference](https://pkg.go.dev/badge/github.com/hanull09/smap.svg)](https://pkg.go.dev/github.com/hanull09/smap)

**보일러플레이트 없는 Go struct 매핑 코드 생성기**

`smap`은 struct tag나 별도 DSL 없이 **일반 Go 코드로 매핑 규칙을 선언**하면, AST/Types 정적 분석을 통해 **빠르고 타입 안전한 매핑 코드를 자동 생성**하는 라이브러리입니다.

```go
user, err := smap.MapE[domain.User](entUser)
```

---

## 왜 `smap`인가요?

- **일반 Go 코드로 선언**: `init()` 안에서 Go 제네릭 함수로 규칙을 작성하므로 IDE 자동완성과 컴파일러 타입 검사를 그대로 누릴 수 있습니다.
- **정적 코드 생성**: `init()`을 실행하지 않고 `go/packages`, `go/ast`, `go/types`로 선언을 분석해 결정적(deterministic)인 Go 코드를 생성합니다.
- **최소한의 런타임 오버헤드**: 필드 매핑, resolver 호출, 타입 변환은 모두 생성된 정적 코드에서 직접 수행합니다. 런타임에는 `Map[D]`의 Destination 타입을 찾는 최소한의 reflection만 사용합니다.
- **생성 단계의 강력한 진단**: 잘못된 필드명, 타입 불일치, 중복 등록 등을 `파일:줄:열` 형식으로 즉시 잡아내며, 오류가 있으면 파일을 생성하지 않습니다.
- **Ent 등 ORM 친화적**: `RegisterFieldPath`로 이미 로드된 `Edges.*` 중첩 필드를 별도 mapper 함수 없이 깔끔하게 매핑할 수 있습니다.

---

## 설치

```bash
go get [github.com/hanull09/smap](https://github.com/hanull09/smap)
go install [github.com/hanull09/smap/cmd/smap@latest](https://github.com/hanull09/smap/cmd/smap@latest)
```

> **Fork 시 참고**: 모듈 경로를 fork했다면 `register.go`의 `smap.ImportPath`와 `go.mod`의 module 경로를 함께 변경하세요. Generator는 `smap.ImportPath`를 import 경로로 사용합니다.

---

## 빠른 시작

### 1. 프로젝트 초기화

```bash
go run [github.com/hanull09/smap/cmd/smap](https://github.com/hanull09/smap/cmd/smap) init
```

다음 두 파일이 생성됩니다.
- `smap/smap.go` — `go:generate` 지시문과 매핑 규칙을 작성할 패키지
- `smap/tools.go` — `go mod tidy`가 generator 의존성을 유지하도록 고정 (`//go:build tools` 태그 포함, 일반 빌드 제외, 기존 파일 유지)

### 2. 매핑 규칙 선언 (`smap/smap.go`)

```go
//go:generate go run [github.com/hanull09/smap/cmd/smap](https://github.com/hanull09/smap/cmd/smap)

package smap

import (
    "strconv"

    "[example.com/app/model](https://example.com/app/model)"
    "[github.com/hanull09/smap](https://github.com/hanull09/smap)"
)

func fullName(src model.EntUser) string {
    return src.FirstName + " " + src.LastName
}

func init() {
    // 특정 필드 계산 (Resolver)
    smap.RegisterField[model.EntUser, model.User]("FullName", fullName)
    // 전역 타입 변환 (Type Converter)
    smap.RegisterType[int, string](strconv.Itoa)
}
```

### 3. 코드 생성

```bash
go mod tidy
go generate ./...
```

`smap/smap_gen.go`가 생성됩니다.

### 4. 사용

```go
import (
    "[github.com/hanull09/smap](https://github.com/hanull09/smap)"
    _ "[example.com/app/smap](https://example.com/app/smap)" // 생성된 dispatcher의 init 등록
)

user, err := smap.MapE[model.User](entUser)
```

> 생성된 파일이 속한 패키지가 import되어야 `init()`에서 dispatcher가 등록됩니다. 테스트 코드나 별도 사용처에서는 위처럼 blank import(`_`)를 추가하는 것이 안전합니다.

---

## API

```go
// 오류를 반환하는 기본 API
user, err := smap.MapE[domain.User](entUser)

// 오류 시 panic
user := smap.Map[domain.User](entUser)
user := smap.MustMap[domain.User](entUser)
```

- 지원하지 않는 Source 타입이면 `MapE`는 `*smap.MappingError`를 반환하고, `Map`/`MustMap`은 panic합니다. 잘못된 매핑을 조용히 zero value로 처리하지 않습니다.
- `RegisterFieldPath` 탐색 중 중간 포인터가 `nil`이면 `MapE`는 `*smap.NilPathError`를 반환하고, `Map`/`MustMap`은 panic합니다.

---

## 매핑 규칙 선언

| 함수 | 용도 | 비고 |
|---|---|---|
| `Register[S, D](fn)` | **전체 Struct Converter** | 해당 타입 쌍에서 필드 규칙·자동 매핑보다 최우선 |
| `RegisterField[S, D](field, fn)` | **필드 Resolver** | 여러 필드 조합, nullable 처리, 관계 참조 |
| `RegisterFieldPath[S, D](field, path)` | **Source 경로 매핑** | 중첩 필드(`Edges.Profile` 등)를 함수 없이 직접 매핑 |
| `RegisterType[S, D](fn)` | **Type Converter** | 의미가 항상 동일한 타입 변환을 여러 필드에서 재사용 |

### 전체 Struct Converter

```go
func toDomainUser(src *ent.User) domain.User {
    return domain.User{
        ID:       src.ID,
        FullName: src.Name,
    }
}

func init() {
    smap.Register[*ent.User, domain.User](toDomainUser)
}
```

### 필드 Resolver

`func(S) V` 시그니처는 Go 컴파일러가, 반환 타입과 Destination 필드의 일치 여부는 Generator가 검증합니다.

```go
func resolveNickname(src *ent.User) string {
    if src.Nickname == nil {
        return ""
    }
    return *src.Nickname
}

func init() {
    smap.RegisterField[*ent.User, domain.User]("Nickname", resolveNickname)
}
```

### Inline 함수

바깥 함수의 지역 변수를 캡처하지 않는 함수 리터럴도 사용할 수 있습니다.

```go
func init() {
    smap.RegisterField[model.A, model.B]("Name", func(src model.A) string {
        return strings.ToUpper(src.Name)
    })
}
```

### Source 경로 매핑 (`RegisterFieldPath`)

`any`를 사용하지 않고 필드명과 경로 문자열만으로 중첩 값을 매핑합니다.

```go
func init() {
    smap.RegisterFieldPath[*ent.User, domain.User]("Profile", "Edges.Profile")
    smap.RegisterFieldPath[*ent.User, domain.User]("Posts", "Edges.Posts")
    smap.RegisterFieldPath[*ent.User, domain.User]("Owner", "Edges.Author")
}
```

- **순수 필드 경로**: `Edges`는 특수 키워드가 아니라 일반 필드 경로입니다. 이미 로드된 값만 읽으며 DB 조회나 관계 순회 코드는 생성하지 않습니다.
- **포인터 & nil 처리**: 첫 값으로 포인터 Source(`*ent.User`)를 허용합니다. 중간 경로는 struct 또는 pointer to struct여야 하며, 중간 포인터가 `nil`이면 `*smap.NilPathError`(또는 panic)가 발생합니다. 마지막 경로 값이 `nil`이면 기존 nil 정책(Destination zero value)을 따릅니다.
- **자동 재귀 변환**: 마지막 값이 struct이거나 struct를 포함한 slice/array/map/pointer이면 생성된 `Map` dispatcher를 재귀 호출하며, 하위 타입 쌍의 helper도 함께 생성됩니다. 중첩 타입에도 경로 기반 필드가 있다면 해당 타입 쌍에 `RegisterFieldPath`를 추가 선언하세요.
- **정적 검증**: 경로 필드가 없거나 접근·변환할 수 없으면 Generator가 오류를 냅니다.

### Type Converter

```go
func init() {
    smap.RegisterType[int, string](strconv.Itoa)
}
```

> 특정 필드에서만 유효한 규칙은 Type Converter 대신 Field Resolver를 사용하세요.

---

## 동작 방식 및 정책

### 적용 우선순위

전체 Struct Converter가 등록된 타입 쌍은 아래 규칙을 건너뛰고 즉시 실행됩니다. 그 외에는 Destination 필드마다 다음 순서를 따릅니다.

1. `RegisterField` Resolver 또는 `RegisterFieldPath` 규칙
2. 필드명이 동일한 Source 필드
3. 값 변환 순서: 직접 대입 → 등록된 Type Converter → 중첩 struct / slice / array / map / pointer helper
4. 매핑 불가 시 Destination 필드는 zero value 유지 (Source에만 있는 필드는 무시)

### Pointer & nil 정책

| 변환 방향 | 동작 |
|---|---|
| `*S -> *D` | `nil`이면 `nil`, 아니면 값을 매핑해 새 포인터 생성 |
| `S -> *D` | 항상 새 포인터를 생성해 값 채움 |
| `*S -> D` (struct) | `nil`이면 Destination zero value |
| `*S -> D` (non-struct) | 자동 매핑 안 함 (필요 시 Type Converter 또는 Field Resolver 등록) |
| `[]S -> []D`, `map[K]V -> map[K2]V2` | `nil`이면 `nil`, 빈 slice/map은 빈 값 유지, 각 요소 재귀 매핑 |
| Named slice / map / array | 동일하게 매핑 지원 |

### 지원 타입

- 동일하거나 assignable한 타입
- 중첩 struct 및 포인터 기반 재귀 구조
- slice, array, map (요소/키/값 재귀 변환)
- Type Converter, 전체 Struct Converter, 필드 Resolver, `RegisterFieldPath`

---

## Ent 실전 예시

### 1. Nullable 필드 → `RegisterField`

```go
func resolveNickname(src *ent.User) string {
    if src.Nickname == nil {
        return ""
    }
    return *src.Nickname
}

func init() {
    smap.RegisterField[*ent.User, domain.User]("Nickname", resolveNickname)
}
```

### 2. 로드된 Edge → `RegisterFieldPath`

```go
func init() {
    smap.RegisterFieldPath[*ent.User, domain.User]("Profile", "Edges.Profile")
    smap.RegisterFieldPath[*ent.User, domain.User]("Posts", "Edges.Posts")
    smap.RegisterFieldPath[*ent.User, domain.User]("Owner", "Edges.Author")
}
```

`Edges.Profile`이 `nil`이면 zero value가 되고, `Edges.Posts`가 로드되지 않았으면 `nil`이 됩니다. DB 조회 없이 안전하게 매핑됩니다.

### 3. Aggregate (복합 검증) → `Register`

여러 Edge와 필드를 조합하며 invariant 검증이나 관계 로딩 확인이 필요할 때 사용합니다.

```go
func toDomainUser(src *ent.User) domain.User {
    // 관계 로딩 확인, 하위 객체 변환, invariant 검증
    return domain.User{}
}

func init() {
    smap.Register[*ent.User, domain.User](toDomainUser)
}
```

---

## CLI 레퍼런스

```bash
go run [github.com/hanull09/smap/cmd/smap](https://github.com/hanull09/smap/cmd/smap)          # generate (기본 명령)
go run [github.com/hanull09/smap/cmd/smap](https://github.com/hanull09/smap/cmd/smap) generate # 코드 생성
go run [github.com/hanull09/smap/cmd/smap](https://github.com/hanull09/smap/cmd/smap) init     # 패키지 초기화
go run [github.com/hanull09/smap/cmd/smap](https://github.com/hanull09/smap/cmd/smap) help     # 도움말
```

### `init` 옵션

| 옵션 | 기본값 | 설명 |
|---|---|---|
| `-dir` | `.` | 프로젝트 기준 디렉터리 |
| `-force` | `false` | 기존 `smap/smap.go` 덮어쓰기 |

### `generate` 옵션

| 옵션 | 기본값 | 설명 |
|---|---|---|
| `-dir` | `.` | 패키지 로딩 기준 디렉터리 |
| `-pattern` | `.` | 선언 패키지를 찾는 `go/packages` 패턴 |
| `-output` | `smap_gen.go` | 생성 파일 이름/경로 |
| `-scan` | `module` | `Map` 호출 지점 탐색 범위 (`module`, `package`, `none`) |

**Call-site 탐색 (`-scan`)**: 자동 매핑만 사용하는 타입 쌍은 등록 선언이 없으므로 `Map`/`MapE`/`MustMap` 호출 지점에서 타입을 수집합니다. 모듈 전체 스캔 비용을 줄이거나, 일부 패키지가 type-check되지 않거나, 외부 모듈에서 `Map`을 호출하는 경우 `-scan package` 또는 `none`을 사용하고 명시적 등록 선언을 활용하세요.

---

## 진단 · 생성 파일 · 제한 사항

<details>
<summary><strong>Generator 진단 오류 목록 (클릭하여 펼치기)</strong></summary>

진단은 `파일:줄:열` 형식으로 출력되며, 오류가 있으면 생성 파일을 쓰지 않습니다.

- 존재하지 않는 Destination 필드에 Resolver 등록
- Resolver 반환 타입과 Destination 필드 타입 불일치
- 동일 타입 쌍의 전체 Struct Converter 중복
- 동일 Destination 필드 Resolver 또는 Source 경로 중복
- 동일 타입 변환 Converter 중복
- `RegisterFieldPath` 경로에 존재하지 않거나 접근할 수 없는 필드 존재
- `RegisterFieldPath` 경로의 중간 값이 struct/pointer to struct가 아님
- `RegisterFieldPath` 경로 값을 Destination 필드로 변환할 수 없음
- 접근할 수 없는 unexported 타입/필드
- resolver/converter로 사용할 수 없는 함수 참조
- 지역 변수를 캡처한 inline 함수 리터럴
- 최상위 타입 쌍에 대해 생성 가능한 매핑이 없음

</details>

<details>
<summary><strong>생성 파일 특징 및 제한 사항 (클릭하여 펼치기)</strong></summary>

**생성 파일**
- `// Code generated by smap. DO NOT EDIT.` 헤더를 포함하며, 선언 순서와 무관하게 정렬된 결정적 출력을 생성합니다.
- 직접 수정하지 말고 `go generate ./...`로 다시 생성하세요.

**제한 사항**
- `Map[D](src)`의 Destination 타입 선택에는 최소한의 reflection을 사용합니다. (필드 탐색과 변환은 모두 생성 코드가 수행)
- 하나의 Destination 타입에 여러 선언 패키지가 dispatcher를 등록하면 마지막 등록이 적용됩니다. Destination 타입별로 하나의 선언 패키지를 사용하세요.
- `Map` 호출 지점의 Source 타입이 interface이거나 type parameter이면 정적 타입을 알 수 없어 생성할 수 없습니다. 구체 타입으로 호출하거나 등록 선언을 사용하세요.
- `RegisterFieldPath`의 마지막 값이 struct를 포함해 `Map` dispatcher를 재귀 호출하는 경우, 선언 패키지가 프로그램에 포함(보통 blank import)되어 있어야 합니다.
- 테스트 파일(`_test.go`)은 Generator의 패키지 로딩 대상이 아닙니다.
- `go build`는 Generator를 자동 실행하지 않으므로 `go generate ./...`를 명시적으로 실행해야 합니다.

</details>

---

## 테스트

```bash
go test ./...
```

`internal/fixture`에서 자동 매핑, resolver, type converter, 중첩 struct, slice/array/map, 포인터, 재귀 타입, inline resolver, Ent 스타일 nullable 및 Edge 매핑 예제를 확인할 수 있습니다.
