```
type: [#issueNumber]Subject  // -> 제목
(한 줄을 띄워 분리합니다.)
body(옵션) //  -> 본문 
(한 줄을 띄워 분리합니다.)
footer(옵션) // -> 꼬리말

ex)----------------
${type}: 제목

본문 내용

${footerType}: ${issueNumber}

ex)----------------

Docs: [S06P12A104-82] Edit README.MD

add team info

Resolves: S06P12A104-82
```

| 태그명(첫자는 대문자) | 태그 설명 |
| --- | --- |
| Feature | 기능 추가, 변경의 경우 |
| Design | UI 추가, 변경의 경우 |
| Test | 테스트케이스 추가, 변경의 경우 |
| Comment | 주석 추가, 변경의 경우 |
| Docs | 문서 추가, 변경의 경우 |
| Remove | 파일 삭제의 경우 |
| Fix | 버그 수정의 경우 |

> 1. 꼬리말은 optional이고 이슈 트래커 ID를 작성합니다.
> 2. 꼬리말은 "유형: #이슈 번호" 형식으로 사용합니다.
> 3. 여러 개의 이슈 번호를 적을 때는 쉼표로 구분합니다.
> 4. 이슈 트래커 유형은 다음 중 하나를 사용합니다.
> - Fixes: 이슈 수정중 (아직 해결되지 않은 경우)
> - Resolves: 이슈를 해결했을 때 사용
> - Ref: 참고할 이슈가 있을 때 사용
> - Related to: 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)  
> **ex) Fixes: #45 Related to: #34, #23**