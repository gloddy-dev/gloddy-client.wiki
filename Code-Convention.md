## 1. 변수명 규칙

1. **기본 규칙**: 변수명은 `camelCase`로 작성합니다.
2. **Boolean 변수**: `is` 또는 `has` 접두사를 사용하여 명확히 합니다.
   - `is`는 상태를 나타내는 변수에 사용합니다. 예: `isActive`, `isLoaded`
   - `has`는 소유 여부를 나타내는 변수에 사용합니다. 예: `hasChildren`, `hasError`
3. **CSS 스타일 변수**: 스타일 관련 변수는 `kebab-case`를 사용합니다.

## 2. Type과 Interface
- `interface`는 컴포넌트의 props, 함수의 인자, API 응답과 요청에 대한 타입을 명시할 때 사용하고 그 외에는 `type`을 사용합니다.

### Type

- `type`은 `~Type` 접미사를 붙여 사용합니다.

### Interface

- 컴포넌트의 props의 경우 `Props` 접미사를 사용합니다.
- 함수의 인자에 대해서는 접미사를 붙이지 않습니다.
- API 응답과 요청에 대해서는 `~Response`, `~Request` 접미사를 사용합니다.
- **예시**:
      
    ```tsx
    // 댓글 조회 응답 Interface
    export interface CommentReadResponse extends BaseResponse {
      data?: PaginationResponse<CommentProps>;
    }

    // 기본 응답 구조
    export interface BaseResponse {
      message?: string;
      status?: number;
      code?: string;
    }

    // 페이지네이션 응답 구조
    export interface PaginationResponse<T> {
      content: T[];
      numberOfElements: number;
      offset: number;
      pageNumber: number;
      pageSize: number;
      totalElements: number;
      totalPages: number;
    }
    ```

## 3. 함수 규칙

1. **기본 규칙**: 함수명은 `camelCase`로 작성합니다.
2. **명명 방식**: 가능한 한 **동사 + 명사** 형태로 명명합니다.
3. **명확성**: 함수명은 축약하지 않고 명확하게 합니다.
4. **함수형 컴포넌트**: 첫 글자는 대문자(`PascalCase`)로 시작하며, `export default function` 형태로 선언합니다.
5. **일반 함수** : `export const`로 선언하며, 화살표 함수를 사용합니다.

### handle과 on 구분

- `on`: 이벤트를 연결할 때 사용하는 prop 명명에 사용합니다.
- `handle`: 이벤트 핸들러 함수명에 사용합니다.

## 컴포넌트 규칙

1. **기본 규칙**: 컴포넌트명은 `PascalCase`를 사용합니다.
2. **명명 방식**: 컴포넌트명은 명사로 하며 축약하지 않습니다.
3. **Export 방식**: `export default`를 사용하며, 관련 컴포넌트는 `index.ts`를 통해 관리합니다.

## 추가 규칙 및 참조

- 정해지지 않은 컨벤션이 있을 경우, 아래의 링크를 참고합니다.
  - [TOAST UI 코딩 컨벤션](https://ui.toast.com/fe-guide/ko_CODING-CONVENTION)
  - [Airbnb JavaScript 스타일 가이드](https://github.com/airbnb/javascript)
