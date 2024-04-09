# jenga style-guide

생성자: 재민 최
생성 일시: 2024년 4월 8일 오후 2:00

# Back-end coding style guide

## 규칙 정의

- Jenga 팀 백엔드 코드에 공통적으로 적용되는 전반적인 코드 스타일 가이드입니다. 네이밍 규칙, 코드 작성 규칙 등이 포함되어있습니다.
- 스타일 가이드는 팀원 모두의 동의가 있으면 수정 될 수 있습니다.

## 🖐️General Rules

- 명시되어있지 않은 룰은 구글의 자바 스타일 가이드를 따른다
    - [https://google.github.io/styleguide/javaguide.html](https://google.github.io/styleguide/javaguide.html)

## Java Rules

다음은 구글 자바 스타일 가이드 중 핵심적이고 우리 팀에서 주로 사용되는 내용을 정리한 것이다.

### 포매팅

- `if`, `else`, `for`, `do` and `while` statements와 사용되는 괄호는 어느 경우에도 생략되지 않는다
    - 내용이 비어있거나 한줄의 내용만을 포함하여도 괄호를 사용한다
- 한 블럭의 들여쓰기는 두개의 스페이스로 정의한다
    - Each time a new block or block-like construct is opened, the indent increases by two spaces. When the block ends, the indent returns to the previous indent level. The indent level applies to both code and comments throughout the block.
- 한 줄에는 하나의 statement만 들어간다
    - Each statement is followed by a line break.
- **Column limit: 100**
    - 100개의 characters를 한 줄에 넣지 않도록 함
    - 다음의 예외는 제외한다
        1. Lines where obeying the column limit is not possible (for example, a long URL in Javadoc, or a long JSNI method reference).
        2. `package` and `import` statements (see Sections 3.2 [Package statement](https://google.github.io/styleguide/javaguide.html#s3.2-package-statement) and 3.3 [Import statements](https://google.github.io/styleguide/javaguide.html#s3.3-import-statements)).
        3. Command lines in a comment that may be copied-and-pasted into a shell.
        4. Very long identifiers, on the rare occasions they are called for, are allowed to exceed the column limit. In that case, the valid wrapping for the surrounding code is as produced by [google-java-format](https://github.com/google/google-java-format).
- 한 번의 선언마다 하나의 변수만 선언한다.
    - Every variable declaration (field or local) declares only one variable: declarations such as `int a, b;` are not used.
- 필요 시에 선언한다
- C-style array declarations를 사용하지 않는다.
    - The square brackets form a part of the *type*, not the variable: `String[] args`, not `String args[]`.
- 수식어
    - 수식어 리스트
        
        ```
        public protected private abstract default static final transient volatile synchronized native strictfp
        
        ```
        

### 네이밍 룰

- 변수명 규칙
    - identifiers use only ASCII letters and digits, and, in a small number of cases noted below, underscores. Thus each valid identifier name is matched by the regular expression `\w+` .
    
    In Google Style, special prefixes or suffixes are **not** used. For example, these names are not Google Style: `name_`, `mName`, `s_name` and `kName`.
    
- 패키지 명 규칙
    - Package names use only lowercase letters and digits
    - underscores나 camel case를 사용하지 않는다
- 클래스명 규칙
    - 클래스 네임은 UpperCamelCase를 사용한다
- 메소드명 규칙
    - 메소드 네임은 lowerCamelCase를 사용한다
    - 메소드 명은 동사로 설정한다
- 상수명 규칙
    - UPPER_SNAKE_CASE
- 이외의 상수가 아닌 변수, 파라미터, 지역변수명은 모두 lowerCamelCase를 사용한다