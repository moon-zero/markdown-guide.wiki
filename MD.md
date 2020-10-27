# Markdown 가이드

## heading
heading은 기본적으로 글자가 두껍습니다.  
글자를 두껍게 하기 위한 문법을 따로 쓸 필요 없습니다.
```
# H1
## H2
.
.
.
###### H6
```

```
H1
===

H2
---
```

## bold, emphasis, strike

공백없이 사용

#### bold
```
**bold**
__bold__
```

#### em
```
*em*
_em_
```

단어 안에서 띄어쓰기없는 싱글언더바 사용불가능  
언더바를 단어 자체로 인식합니다.
```
_em_text
text_em_text
```

사용 가능
```
_em_ text
text _em_ text

OR

*em*text
text*em*text
```

#### strike
```
~~strike~~
```

#### 혼합 사용
bold em
```
**_strong emph_**
__*strong emph*__

_**emph strong**_
*__emph strong__*
```

bold em strike
```
~~**_strong emph_**~~
~~__*strong emph*__~~

**_~~strong emph~~_**
__*~~strong emph~~*__

**~~_strong emph_~~**
__~~*strong emph*~~__
```

strike em or bold or heading
```
~~*strike em*~~

~~_strike em_~~

*~~strike em~~*

_~~strike em~~_

~~**strike bold**~~

~~__strike bold__~~

**~~strike bold~~**

__~~strike bold~~__

### ~~strike heading~~
```

#### 혼합 사용 불가능
```
~~ strike ~~

~~### strike heading~~
```

#### 문자 그대로 쓰고 싶은경우
`*` or `_` or `~` 를 따로 쓰고싶다면 ` \ `백슬래쉬로 이스케이핑 해주세요
```
\*\*\*\*

\_\_\_\_

\~\~\~\~
```

## thematic break

```
 ___
 ---
 ***
```

## link

#### 기본사용방법
```
[링크텍스트](https://www.airklass.com "타이틀")

<a href="https://www.airklass.com" title="타이틀">링크텍스트</a>
```

```
www.airklass.com

http://www.airklass.com

https://www.airklass.com
```

#### 타이틀 추가
```
[링크텍스트](https://www.airklass.com "타이틀")

<a href="https://www.airklass.com" title="타이틀">링크텍스트</a>
```

#### 타이틀 여러줄
```
[링크텍스트](https://www.airklass.com
"타
이
틀")

<a href="https://www.airklass.com" title="타
이
틀">링크텍스트</a>
```

## img

#### 기본사용방법
```
![대체텍스트](https://www.airklass.com/test.jpg)

<img src="https://www.airklass.com/test.jpg" alt="대체텍스트">
```

#### 타이틀 추가
```
![대체텍스트](https://www.airklass.com/test.jpg "타이틀")

<img src="https://www.airklass.com/test.jpg" title="타이틀" alt="대체텍스트">
```

#### 타이틀 여러줄
```
![대체텍스트](https://www.airklass.com/test.jpg
"타
이
틀")

<img src="https://www.airklass.com/test.jpg" title="타
이
틀" alt="대체텍스트">
```

## link inside img
```
[![대체텍스트](https://www.airklass.com/test.jpg)](https://www.airklass.com)

<a href="https://www.airklass.com">
  <img src="https://www.airklass.com/test.jpg" alt="대체텍스트">
</a>
```

## blockquote
```
> blockquote
> blockquote
> blockquote
```

#### 빈 줄 삽입
```
> blockquote
>
> sfsfsfsd

> blockquote
> (two blank)
> sfsfsfsd

> blockquote
> &nbsp;
> sfsfsfsd
```

## list

리스트 중첩은 TAB 사용

#### Defines an unordered list

리스트 분리를 문법 다르게 시작
```
* list1
* list2
    * list2
        * list2
            * list2

- list1
- list2
    - list2
        - list2
            - list2
```

동일한 레벨에서 새로운 리스트 만들지 않고 줄바꿈하고 싶은 경우  
포함된 리스트 들여쓰기 + 들여쓰기 2칸
```
* list1
* list2
    * list2
      list2 text
      list2 text
```

html entity 삽입
```
* list1
* list2
    * list2
        * list2
            * list2

&#10; or &#13;

- list1
- list2
    - list2
        - list2
            - list2
```

#### Defines an ordered list
```
5. list1
2. list2
    1. list2
        1. list2
            1. list2

&#10; or &#13;

1. list1
2. list2
    1. list2
        1. list2
            1. list2
```

## table

```
| foo | bar |
| --- | --- |
| baz | bim |

| abc | def |
| --- | --- |
| bar |
| bar | baz | boo |


| abc |
| --- |
| bar |
```

정렬

- ` --- ` 기본 좌측 정렬
- `:--- ` 좌측 정렬
- ` ---:` 우측 정렬
- `:---:` 가운데 정렬

```
| abc | defghi |
|:---:|:---:|
| bar | baz |

| h1 | h2 | h3 |
|:------|:-------:|--------:|
| 100 | [a][1] | ![b][2] |
| *foo* | **bar** | ~~baz~~ |
```

## multiple line break
```
&nbsp;
&nbsp;
&nbsp;
```

```
&#10;
&#10;
&#10;
```

```
&#13;
&#13;
&#13;
```

## HTML 태그 사용하는 경우
`<br>` `<hr>`...등
HTML 태그와 마크다운 문법을 같이 사용하려는 경우 HTML 태그 아래 한줄 개행해야 합니다.
```
<br>

- 리스트
- 리스트
<br>

## 타이틀
```

