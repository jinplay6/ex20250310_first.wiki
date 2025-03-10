<html>
<body>
<!--StartFragment--><html><head></head><body><p>C 언어의 주요 문법을 간단하게 정리해 줄게.</p>
<hr>
<h3>🔹 1. 기본 문법</h3>
<h4>1.1. 프로그램 구조</h4>
<pre><code class="language-c">#include &lt;stdio.h&gt;  // 표준 입출력 라이브러리

int main() {        // 프로그램의 시작점
    printf("Hello, World!\n");  // 문자열 출력
    return 0;       // 프로그램 종료 (0: 정상 종료)
}
</code></pre>
<hr>
<h3>🔹 2. 변수 및 자료형</h3>
<h4>2.1. 기본 자료형</h4>

자료형 | 크기 (byte) | 범위
-- | -- | --
char | 1 | -128 ~ 127 (또는 0 ~ 255)
short | 2 | -32,768 ~ 32,767
int | 4 | -2,147,483,648 ~ 2,147,483,647
long | 4 또는 8 | 시스템에 따라 다름
float | 4 | 약 6~7자리 정밀도
double | 8 | 약 15~16자리 정밀도


<h4>3.2. 관계 연산자 (비교 연산자)</h4>
<pre><code class="language-c">a == b  // 같다
a != b  // 같지 않다
a &gt; b   // 크다
a &lt; b   // 작다
a &gt;= b  // 크거나 같다
a &lt;= b  // 작거나 같다
</code></pre>
<h4>3.3. 논리 연산자</h4>
<pre><code class="language-c">&amp;&amp;   // 논리 AND
||   // 논리 OR
!    // 논리 NOT
</code></pre>
<h4>3.4. 증감 연산자</h4>
<pre><code class="language-c">a++;  // a를 1 증가
a--;  // a를 1 감소
</code></pre>
<hr>
<h3>🔹 4. 제어문</h3>
<h4>4.1. 조건문 (<code inline="">if</code>, <code inline="">else</code>)</h4>
<pre><code class="language-c">if (a &gt; 10) {
    printf("a는 10보다 큽니다.\n");
} else if (a == 10) {
    printf("a는 10입니다.\n");
} else {
    printf("a는 10보다 작습니다.\n");
}
</code></pre>
<h4>4.2. 선택문 (<code inline="">switch</code>)</h4>
<pre><code class="language-c">switch (a) {
    case 1:
        printf("a는 1입니다.\n");
        break;
    case 2:
        printf("a는 2입니다.\n");
        break;
    default:
        printf("a는 1, 2가 아닙니다.\n");
}
</code></pre>
<h4>4.3. 반복문 (<code inline="">for</code>, <code inline="">while</code>, <code inline="">do-while</code>)</h4>
<pre><code class="language-c">// for 문
for (int i = 0; i &lt; 5; i++) {
    printf("i: %d\n", i);
}

// while 문
int i = 0;
while (i &lt; 5) {
    printf("i: %d\n", i);
    i++;
}

// do-while 문
int j = 0;
do {
    printf("j: %d\n", j);
    j++;
} while (j &lt; 5);
</code></pre>
<h4>4.4. 반복문 제어 (<code inline="">break</code>, <code inline="">continue</code>)</h4>
<pre><code class="language-c">// break: 반복문 종료
for (int i = 0; i &lt; 10; i++) {
    if (i == 5) break;  // i가 5이면 종료
    printf("%d ", i);
}

// continue: 다음 반복으로 넘어감
for (int i = 0; i &lt; 10; i++) {
    if (i == 5) continue;  // i가 5이면 건너뜀
    printf("%d ", i);
}
</code></pre>
<hr>
<h3>🔹 5. 함수</h3>
<h4>5.1. 함수 정의 및 호출</h4>
<pre><code class="language-c">#include &lt;stdio.h&gt;

// 함수 선언
int add(int x, int y);

int main() {
    int sum = add(3, 5);
    printf("합: %d\n", sum);
    return 0;
}

// 함수 정의
int add(int x, int y) {
    return x + y;
}
</code></pre>
<h4>5.2. 재귀 함수</h4>
<pre><code class="language-c">int factorial(int n) {
    if (n == 1) return 1;
    return n * factorial(n - 1);
}
</code></pre>
<hr>
<h3>🔹 6. 배열</h3>
<h4>6.1. 1차원 배열</h4>
<pre><code class="language-c">int arr[5] = {1, 2, 3, 4, 5};
printf("%d\n", arr[0]);  // 첫 번째 요소 출력
</code></pre>
<h4>6.2. 다차원 배열</h4>
<pre><code class="language-c">int matrix[2][3] = { {1, 2, 3}, {4, 5, 6} };
printf("%d\n", matrix[1][2]);  // 6 출력
</code></pre>
<hr>
<h3>🔹 7. 포인터</h3>
<h4>7.1. 포인터 선언 및 사용</h4>
<pre><code class="language-c">int a = 10;
int *p = &amp;a;    // 포인터 변수 p는 a의 주소를 저장
printf("%d\n", *p);  // 포인터를 사용해 값 출력 (10)
</code></pre>
<h4>7.2. 포인터와 배열</h4>
<pre><code class="language-c">int arr[] = {10, 20, 30};
int *p = arr;  // 배열 이름은 첫 번째 요소의 주소를 가리킴
printf("%d\n", *(p + 1));  // 20 출력
</code></pre>
<hr>
<h3>🔹 8. 구조체 (<code inline="">struct</code>)</h3>
<pre><code class="language-c">struct Student {
    char name[20];
    int age;
    float score;
};

struct Student s1 = {"Alice", 20, 95.5};
printf("%s의 점수: %.1f\n", s1.name, s1.score);
</code></pre>
<hr>
<h3>🔹 9. 파일 입출력</h3>
<h4>9.1. 파일 쓰기 (<code inline="">fwrite</code>)</h4>
<pre><code class="language-c">FILE *fp = fopen("data.txt", "w");  // 쓰기 모드
fprintf(fp, "Hello, File!\n");
fclose(fp);
</code></pre>
<h4>9.2. 파일 읽기 (<code inline="">fread</code>)</h4>
<pre><code class="language-c">FILE *fp = fopen("data.txt", "r");  // 읽기 모드
char buffer[100];
fgets(buffer, 100, fp);
printf("%s", buffer);
fclose(fp);
</code></pre>
<hr>
<p>이제 C 언어의 주요 문법을 정리했어! 필요하면 더 자세한 설명도 해줄 수 있어. 😊</p></body></html><!--EndFragment-->
</body>
</html>