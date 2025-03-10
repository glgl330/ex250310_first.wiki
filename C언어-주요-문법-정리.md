C 언어는 고전적인 프로그래밍 언어로, 시스템 프로그래밍과 임베디드 시스템 개발 등에서 널리 사용됩니다. C 언어의 주요 문법은 다음과 같습니다:

### 1. **주석 (Comments)**
주석은 프로그램 내에서 코드 설명을 추가하는 데 사용됩니다.
- **한 줄 주석**: `//`로 시작
- **여러 줄 주석**: `/*`로 시작하고 `*/`로 끝남
```c
// 이건 한 줄 주석입니다
/*
   여러 줄 주석입니다.
   여러 줄에 걸쳐 설명을 적을 수 있습니다.
*/
```

### 2. **변수 선언 (Variable Declaration)**
변수를 사용하기 전에 선언해야 합니다.
```c
int a;         // 정수형 변수 a 선언
float b;       // 실수형 변수 b 선언
char c;        // 문자형 변수 c 선언
```

### 3. **입출력 (Input/Output)**
C 언어에서는 `printf`와 `scanf`를 주로 사용하여 입출력을 처리합니다.
```c
printf("Hello, World!\n");  // 화면에 출력
scanf("%d", &a);            // 사용자 입력을 받음
```

### 4. **자료형 (Data Types)**
C 언어에서 사용되는 주요 자료형은 다음과 같습니다:
- `int`: 정수형
- `float`: 단정도 실수형
- `double`: 배정도 실수형
- `char`: 문자형
- `void`: 반환값이 없는 함수의 자료형
```c
int x = 10;
float y = 3.14f;
char z = 'A';
```

### 5. **연산자 (Operators)**
연산자는 값을 계산하거나 비교하는 데 사용됩니다.
- **산술 연산자**: `+`, `-`, `*`, `/`, `%`
- **비교 연산자**: `==`, `!=`, `<`, `>`, `<=`, `>=`
- **논리 연산자**: `&&`, `||`, `!`
- **대입 연산자**: `=`, `+=`, `-=`, `*=`, `/=`

### 6. **조건문 (Conditional Statements)**
조건에 따라 프로그램 흐름을 제어하는 문법입니다.
```c
if (조건) {
    // 조건이 참일 때 실행
} else {
    // 조건이 거짓일 때 실행
}

if (조건1) {
    // 조건1이 참일 때 실행
} else if (조건2) {
    // 조건2가 참일 때 실행
} else {
    // 조건이 모두 거짓일 때 실행
}
```

### 7. **반복문 (Loops)**
반복문은 특정 조건이 참인 동안 계속해서 코드를 실행합니다.
- **for 문**:
```c
for (int i = 0; i < 10; i++) {
    printf("%d ", i);
}
```
- **while 문**:
```c
int i = 0;
while (i < 10) {
    printf("%d ", i);
    i++;
}
```
- **do-while 문**:
```c
int i = 0;
do {
    printf("%d ", i);
    i++;
} while (i < 10);
```

### 8. **함수 (Functions)**
함수는 특정 작업을 수행하는 코드의 집합입니다.
```c
int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 5);
    printf("%d\n", result);
    return 0;
}
```

### 9. **배열 (Arrays)**
배열은 동일한 데이터 타입의 여러 값을 저장할 수 있는 변수입니다.
```c
int arr[5] = {1, 2, 3, 4, 5}; // 정수형 배열 선언
printf("%d", arr[0]); // 배열의 첫 번째 값 출력
```

### 10. **포인터 (Pointers)**
포인터는 다른 변수의 메모리 주소를 저장하는 변수입니다.
```c
int a = 10;
int *ptr = &a;  // a의 메모리 주소를 ptr에 저장
printf("%d", *ptr);  // ptr이 가리키는 값을 출력
```

### 11. **구조체 (Structures)**
구조체는 여러 다른 타입의 데이터를 하나로 묶는 데 사용됩니다.
```c
struct Person {
    char name[50];
    int age;
};

struct Person person1 = {"Alice", 25};
printf("%s, %d\n", person1.name, person1.age);
```

### 12. **헤더 파일 (Header Files)**
`#include`를 사용하여 외부 라이브러리나 표준 라이브러리를 포함할 수 있습니다.
```c
#include <stdio.h>   // 표준 입출력 라이브러리 포함
#include <stdlib.h>  // 표준 라이브러리 함수들 포함
```

### 13. **매크로 (Macros)**
`#define`을 사용하여 매크로를 정의할 수 있습니다.
```c
#define PI 3.14
#define SQUARE(x) ((x) * (x))

printf("%f\n", PI);        // PI 출력
printf("%d\n", SQUARE(5)); // 5의 제곱 출력
```

### 14. **파일 입출력 (File I/O)**
C 언어에서는 파일을 열고 읽고 쓸 수 있는 함수들이 제공됩니다.
```c
FILE *file = fopen("test.txt", "w");  // 파일 열기
fprintf(file, "Hello, File!");        // 파일에 쓰기
fclose(file);                         // 파일 닫기

FILE *file = fopen("test.txt", "r");  // 파일 열기
char buffer[100];
fgets(buffer, sizeof(buffer), file); // 파일에서 읽기
printf("%s", buffer);                 // 파일 내용 출력
fclose(file);                         // 파일 닫기
```

이것이 C 언어의 주요 문법과 기능입니다. C 언어는 강력하고 유연한 언어로, 시스템 프로그래밍과 저수준 작업에 적합한 많은 기능을 제공합니다.