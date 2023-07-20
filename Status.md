| status code                    | custom status code | message                                |
| ------------------------------ | ------------------ | -------------------------------------- |
| HttpStatus.OK                  | T01                | 카드 요청 성공!                        |
| HttpStatus.OK                  | H01                | 히스토리 요청 성공!                    |
| HttpStatus.SERVICE_UNAVAILABLE | FT01               | Task 생성에 실패 했습니다.             |
| HttpStatus.SERVICE_UNAVAILABLE | FH01               | History 생성에 실패 했습니다.          |
| HttpStatus.BAD_REQUEST         | FV01               | 제목 글자 수는 1에서 50자 이하입니다.  |
| HttpStatus.BAD_REQUEST         | FV01               | 내용 글자 수는 1에서 500자 이하입니다. |