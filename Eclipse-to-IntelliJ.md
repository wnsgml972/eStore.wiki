
## 하는 방법 Reference
* <https://medium.com/duckuism/intellij%EC%97%90%EC%84%9C-eclipse-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-import-%ED%95%98%EA%B8%B0-9e222b5548db>
* 그대로 하면 됨

## IntellJ 단축기 -> 기본은 다 외우자 그냥
* <https://gmlwjd9405.github.io/2019/05/21/intellij-shortkey.html>

## 오랜만에 빌드하며 발생했던 문제들
- Eclipse에서 Intellij로 포팅
  1) 포팅 성공 후, maven update
  2) 전체 텍스트 인코딩 설정 변경
- 빌드 안되서 버그 여러개 해결
  1) hibernate 버젼은 upgrade 됐는데 mysql connecter 버젼은 낮으면 빌드가 안됨;;  -> mysql connecter 버젼 5에서 8로 업데이트
      hibernate는 auto upgrade로 되어 있음  -> connecter url도 바껴서 다시 바꿔야 함!
  2) 보안 관련 SSL 자꾸 경고 떠서 jdbc 설정 파일 연결할 때 SSL=false 옵션 추가
  3) 타임존 관련 mysql에서 설정하던가, 연결할 때 설정하던 가 둘중 하나 해야 함 -> 연결 할 때 time존을 UTC로 설정할 수 있도록 jdbc 설정 파일 변경
