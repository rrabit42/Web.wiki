# 처음 HTML/CSS 배웠을 때 노트에 날려썼던 필기들 정리(2018.12 ~ 2019.2-피로그래밍)

* \<!DOCTYPE html> : 웹 브라우저에게 HTML 버전을 알려주는 역할(이렇게 쓰면 자동으로 html5 사용), 항상 위치는 맨 위

* \<meta charset="utf-8"> : utf-8 인코딩 방식

* HTML 태그(HTML 요소)  
<태그>   내용   </태그>  
_시작태그_   _종료태그_


\<title>: 웹사이트의 제목  
\<h1>: heading 1(가장 큰 머리말, h6까지 있음)  
\<p>: 문단 paragraph  
\<b>: 텍스트를 굵게 bold  
\<i>: 텍스트를 날려서(italic)  
\<string>: 시각적으로는 bold 태그와 같다. 그러나 의미적으로 강조. 감싸고 있는 텍스트가 중요하다는 뜻. ex)스크린리더가 읽어줄 때 얘는 강조해서 읽음  
\<em>: 시각적으로는 italic 태그와 같다. 강조의 의미를 가진 태그

* HTML: 내용 / CSS: 스타일

* CSS 기본 문법  
```
<style>
h1 {
   font-size: 64px;
   text-align: center;
}
</style>
```

h1: 선언자 selector
{ }: 효과 decorator
font-size, text-align: 속성 property
64px, center: 속성값 property value

* Optional tag
```
<html> ~ </html>
<head> ~ </head>
<body> ~ </body>
```
꼭 쓰지 않아도 괜찮지만(?) 파일의 구조가 더 눈에 잘들어옴!

* \<a>: 하이퍼링크(anchor)
```
<a href="folder1/page1.html"> ~ </a>
```
href: 속성, 그 뒤에 가고 싶은 주소는 속성 값  
target="_blank" 속성은 새탭에서 링크 열림  
상대경로, 절대경로 둘다 가능

* \<img>: 이미지