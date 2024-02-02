### webserv 설정 파일 서버 블록 명세 정의
> 예시 파일 : https://github.com/wonyangs/webserv/blob/main/conf/default.conf
- 빈 줄은 무시
- 첫 줄은 무조건 project_root 입력
  - error_page의 uri, cgi path 및 upload_dir은 project_root를 제외한 경로를 작성
- server_name 지시자 및 error_page 지시자는 중복 허용
- 이 외의 지시자는 중복 사용 불가능

```bnf
project_root [SP] path[ENTER]

server [SP] { [ENTER]
  [TAB] listen [SP] host [SP] port; [ENTER]
* [TAB] server_name [SP] name [SP] ...; [ENTER]

  [TAB] location [SP] / [SP] { [ENTER]
  [TAB] [TAB] root [SP] path; [ENTER]
  [TAB] [TAB] index [SP] file; [ENTER]
* [TAB] [TAB] allow_method [SP] method [SP] ...; [ENTER]
* [TAB] [TAB] client_max_body_size [SP] size; [ENTER]
* [TAB] [TAB] autoindex [SP] on | off; [ENTER]
* [TAB] [TAB] error_page [SP] code [SP] ... [SP] uri; [ENTER]
* [TAB] [TAB] cgi [SP] extension path upload_dir; [ENTER]
* [TAB] [TAB] redirect [SP] path; [ENTER]
  [TAB] } [ENTER]

* [TAB] location [SP] uri [SP] { [ENTER]
  [TAB] [TAB] root [SP] path; [ENTER]
  [TAB] [TAB] index [SP] file; [ENTER]
* [TAB] [TAB] allow_method [SP] method [SP] ...; [ENTER]
* [TAB] [TAB] client_max_body_size [SP] size; [ENTER]
* [TAB] [TAB] autoindex [SP] on | off; [ENTER]
* [TAB] [TAB] error_page [SP] code [SP] ... [SP] uri; [ENTER]
* [TAB] [TAB] cgi [SP] extension path upload_dir; [ENTER]
* [TAB] [TAB] redirect [SP] path; [ENTER]
  [TAB] } [ENTER]
}
```