C 언어는 기본적인 문법과 구조가 간단하고 효율적인 프로그래밍 언어입니다. C 언어의 주요 문법을 간략하게 정리해 보겠습니다:

1. 주석 (Comment)
주석은 프로그램에서 설명을 추가할 때 사용합니다. C 언어에서는 두 가지 방식의 주석이 있습니다.

한 줄 주석: //를 사용합니다.
```c
복사
// 이것은 한 줄 주석입니다.
여러 줄 주석: /*로 시작하고 */로 끝납니다.
```
```c
복사
/* 이것은
   여러 줄 주석입니다. */
```
2. 헤더 파일 포함 (Include)
```C 프로그램에서 다른 파일을 포함하려면 #include 지시어를 사용합니다.
```
표준 라이브러리 함수들을 사용하기 위해서는 해당 헤더 파일을 포함해야 합니다.
```c
복사
#include <stdio.h>  // 표준 입출력 함수
```
3. 메인 함수 (Main Function)
```C 프로그램은 항상 main 함수에서 시작됩니다.
```
```c
복사
int main() {
    // 프로그램 실행 코드
    return 0;  // 프로그램 종료
}
```
4. 변수 선언 (Variable Declaration)
변수를 선언할 때는 데이터 타입과 변수 이름을 사용합니다.

정수형 변수: int
실수형 변수: float, double
문자형 변수: char
```c
복사
int a = 10;
float b = 3.14;
char c = 'A';
```
5. 입력과 출력 (Input/Output)
C에서 표준 입출력을 위한 함수는 printf와 scanf입니다.

출력: printf
```c
복사
printf("Hello, World!\n");
입력: scanf
```
```c
복사
int x;
scanf("%d", &x);
```
6. 조건문 (Conditional Statements)
if 문
```c
복사
if (조건) {
    // 조건이 참일 때 실행
}
else 문
```
```c
복사
if (조건) {
    // 조건이 참일 때 실행
} else {
    // 조건이 거짓일 때 실행
}
else if 문
```
```c
복사
if (조건1) {
    // 조건1이 참일 때 실행
} else if (조건2) {
    // 조건2가 참일 때 실행
} else {
    // 조건이 모두 거짓일 때 실행
}
```
7. 반복문 (Loops)
for 반복문
```c
복사
for (int i = 0; i < 10; i++) {
    // 반복할 코드
}
while 반복문
```
```c
복사
while (조건) {
    // 조건이 참일 때 반복
}
do-while 반복문
```
```c
복사
do {
    // 반복할 코드
} while (조건);
```
8. 배열 (Array)
배열은 동일한 타입의 데이터를 여러 개 저장할 수 있는 자료구조입니다.

```c
복사
int arr[5] = {1, 2, 3, 4, 5};  // 크기 5인 정수 배열
```
9. 포인터 (Pointer)
포인터는 메모리 주소를 저장하는 변수입니다.

```c
복사
int a = 10;
int *ptr = &a;  // ptr은 a의 주소를 가리킴
```
10. 함수 (Function)
C에서 함수는 특정 작업을 수행하는 코드 블록입니다.

함수 선언
```c
복사
int add(int x, int y);  // 반환형, 함수명, 매개변수 선언
함수 정의
```
```c
복사
int add(int x, int y) {
    return x + y;
}
```
11. 연산자 (Operators)
C 언어에는 다양한 연산자가 있습니다:

산술 연산자: +, -, *, /, %
비교 연산자: ==, !=, <, >, <=, >=
논리 연산자: &&, ||, !
대입 연산자: =, +=, -=, *=, /=

12. 구조체 (Structure)
구조체는 여러 데이터 타입을 묶어서 하나의 데이터 구조로 만드는 데 사용됩니다.

```c
복사
struct Person {
    char name[50];
    int age;
};
```
13. 동적 메모리 할당 (Dynamic Memory Allocation)
동적 메모리 할당은 프로그램 실행 중에 메모리를 할당받는 방식입니다.

malloc(), calloc(), free() 등의 함수가 사용됩니다.
```c
복사
int *ptr = (int*)malloc(sizeof(int) * 10);  // 10개의 정수 크기만큼 메모리 할당
free(ptr);  // 동적 메모리 해제
```
14. 파일 입출력 (File I/O)
파일에 데이터를 읽거나 쓸 때는 fopen, fclose, fprintf, fscanf, fread, fwrite 등을 사용합니다.

```c
복사
FILE *file = fopen("example.txt", "w");
fprintf(file, "Hello, File!");
fclose(file);
```
이 정도가 C 언어의 주요 문법입니다. C 언어는 매우 효율적이고 강력한 언어지만, 포인터나 메모리 관리 등 세부적인 부분에 주의가 필요합니다.