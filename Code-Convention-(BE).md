기본적으로 42Seoul의 norm을 따르며, java와 관련한 추가적인 사항들은 다음의 문서를 따릅니다.
[캠퍼스 핵데이 Java 코딩 컨벤션](https://naver.github.io/hackday-conventions-java/)

## 이름

1. 식별자에는 영문/숫자/언더스코어만 허용
- 변수명, 클래스명, 메서드명 등에는 영어-숫자만 사용. 상수에는 단어 사이 구분을 위해 언더스코어 사용, 정규표현식에 부합해야한다.
2. 패키지 이름은 소문자로 구성
```java
package com.navercorp.apigateway
```
3. 클래스/인터페이스 이름에 대문자 카멜표기법 적용
클래스 이름은 단어의 첫 글자를 대문자로 시작.
```java
public class Reservation

public class AccessToken
```
4. 클래스 이름에 명사 사용
클래스 이름은 명사(절)로 짓는다.
5. 인터페이스 이름에는 명사 / 형용사 사용
```java
public interface RowMapper {

public interface AutoClosable {
```
6. 테스트 클래스는 'Test'로 끝난다.
7. 메서드 이름에 소문자 카멜표기법 적용
- 메서드 이름 첫 단어는 소문자, 이어지는 단어 첫 글자를 대문자로 작성. 테스트 클래스 메서드 이름에는 언더스코어 허용.
8. 메서드 이름은 동사 / 전치사로 시작.
- 동사사용 : renderHtml()
- 전환메서드의 전치사 : toString()
- Builder 패턴 적용한 클래스의 메서드의 전치사 : withUserId(String id)

9. 상수는 대문자 / 언더스코어로 구성한다
상태를 가지지 않는 자료형이면서 `static final`로 선언되어 있는 필드일 때 상수로 간주한다.
상수 이름은 대문자로 작성하며, 복합어는 언더스코어를 사용하여 단어를 구분한다.
```java
public final int UNLIMITED = -1;
public final String POSTAL_CODE_EXPRESSION = “POST”;
```
10. 변수에 소문자 카멜 표기법 적용
상수가 아닌 클래스의 멤버변수 / 지역변수 / 메서드 파라미터에는 소문자 카멜표기법 사용.
```java
private boolean authorized;
private int accessToken;
```
11. 임시변수 외에는 한글자 이름 사용을 금한다.

## 들여쓰기 indentation
들여쓰기가 필요할 때 고려하는 규칙

1. 4개의 빈칸을 들여쓰기 단위로 사용한다
2. 한줄의 길이는 80자 내로 하는 것이 좋다 -> 터미널과 Tool에서 다룰 수 없기 때문

## 줄 나누기
하나의 식이 한줄에 들어가지 않을 때 다음과 같은 원칙을 따른다
```java
//1. ',' 후 두줄로 나눈다
public void insertCoin(String name, String game, Long id, Long coinNumber, 
			Long tryNumber .....)
//2. 연산자 앞에서 두줄로 나눈다
if (a + b + c + d + e + f + g + h + j
    * (a + b + c) != 0){
        ....;
}
//3. 위의 예제와 같이 앞줄과 같은 레벨의 식이 시작되는 줄은 앞줄과 들여쓰기로 일치시킨다
//bad example
if (a + b + c + d + e + f + g + h + j
* (a + b + c) != 0){
	....;
}
```
## 주석
2가지의 주석 방식을 제공한다

```java
1) //
2) /*...*/
```

1. 주석은 특수 문자를 포함해서는 안된다
2. 1)번과 같은 짧은 주석은 뒤따라 오는 코드와 같은 동일한 들여쓰기를 하는 한줄로 작성해야한다
2. 2)번과 같은 블록주석
- 파일, 메서드, 자료구조, 알고리즘에 대한 설명을 제공할 때 사용된다
- 각각의 파일이 시작될 때와 메서드 전에 사용된다
- 메서드 안에 존재하는 블록 주석은 주석이 설명하는 코드와 같은 단위로 들여쓰기를 해야한다
```java
public class ApiController(){
 public void getName(){
	/*
	 이름을return 한다
	*/
 }
}
```
## 선언
클래스, 필드, 메서드, 변수값, import문 등의 소스 구성요소를 선언할 때 고려하는 규칙

1. 소스 파일당 1개의 탑 레벨 클래스를 담기.

```java
// 나쁜 예
public class LogParser {
}

class LogType{
}

//좋은 예

public class Logparser {
	class LogType{
    }
}
```

2. static import에만 와일드 카드(*) 허용
클래스 import 시, 와일드카드 없이 모든 클래스명을 다 쓰도록 한다.

3. 어노테이션 선언 후 새 줄 사용
클래스, 인터페이스, 메서드, 생성자에 붙는 어노테이션은 선언 후 새줄 사용. 파라미터가 없는 어노테이션 1개는 같은 줄에 선언 가능.
```java
@RequestMapping("/guests")
public void findGuests() {}

@Override public void destroy() {}

```

4. 한 줄에 한 문장만 사용하도록
5. 하나의 선언문에는 하나의 변수만 사용하도록 한다
```java
int base = 0;
int weight = 0;
```

6. 배열에서 대괄호는 타입 뒤에 선언한다.
```java
String[] names;
```

7. 'long'형 값의 마지막에 'L' 붙이기
1이랑 헷갈리지 않기로해~
```java
long base = 54423234211L;
```

## 중괄호
클래스, 메서드, 제어문의 블럭을 구분한다.

1. K&R(Kernighan and Ritchie style) 스타일로 중괄호 선언

```java
public class SearchConditionParser {
    public boolean isValidExpression(String exp) {

        if (exp == null) {
            return false;
        }

        for (char ch : exp.toCharArray()) {
            ....
        }

        return true;
    }
}
```

2. 닫는 중괄호와 같은 줄에 else, catch, finally, while 선언
- 닫는 중괄호와 같은 줄에 쓴다.

```java
if (line.startWith(WARNING_PREFIX)) {
    return LogPattern.WARN;
} else if (line.startWith(DANGER_PREFIX)) {
    return LogPattern.NORMAL;
} else {
    return LogPattern.NORMAL;
}


try {
    writeLog();
} catch (IOException ioe) {
    reportFailure(ioe);
} finally {
    writeFooter();
}


do {
    write(line);
    line = readLine();
} while (line != null);

```

3. 빈 블럭에 새 줄 없이 중괄호 닫기 허용.
4. 조건 / 반복문에 중괄호 필수 사용
- 조건, 반복문이 한 줄로 끝나더라도 중괄호 사용. 

```java
if (exp == null) {
    return false;
}

for (char ch : exp.toCharArray()) {

    if (ch == 0) {
        return false;
    }

}
```

## 빈 줄
명령문 그룹의 영역을 표시하기 위해

1. package 선언 후 빈 줄 삽입
```java
package com.naver.lucy.util;

import java.util.Date;
```

2. import 선언의 순서와 빈 줄 삽입
각 그룹 사이에는 빈 줄을 삽입하고, 같은 그룹 내에서는 알파벳 순으로 정렬한다.
팀원들과 IDE 설정을 일치시키면 신경 딱히 안써두 댈듯?

3. 메소드 사이에 빈 줄 삽입
메서드의 선언이 끝난 후 다음 메서드 선언이 시작되기 전에 빈 줄을 삽입한다.

## 공백
빈줄을 포함하여 모든 줄은 탭이나 공백으로 끝내지 않는다.

1. 대괄호 뒤에 공백 삽입
닫는 대괄호 뒤에 ';'으로 문장이 끝나지 않고, 다른 선언이 올 경우 공백 삽입.
```java
int[] masks = new int[] {0, 1, 1};
```
2. 주석문 기호 전후의 공백 삽입
```java
/*
 * 공백 후 주석내용 시작
 */

System.out.print(true); // 주석 기호 앞 뒤로 공백

/* 주석내용 앞에 공백, 뒤에도 공백 */
```
이외의 것들은 42 norm을 따르면 될것 같읍니다..