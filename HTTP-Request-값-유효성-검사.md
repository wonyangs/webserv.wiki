> https://github.com/wonyangs/webserv/pull/63

- client max body size 검사
    - 413 Payload Too Large
        - 클라이언트가 요청을 계속하지 못하도록 커넥션 닫기
- 405 응답 전송 시 Allow 추가하기
    - `Allow: GET, HEAD, PUT` 이런 느낌
    - 그러면 autoindex에서는 403을 보내야겠다?
- 505 HTTP Version Not Supported
    - Request에서 HTTP/1.0과 HTTP/1.1에 대한 값이 아닌 경우에 대해 처리
    - 애초에 HTTP 버전 형식과 맞지 않다면 400
    
1. Request Method
    - 지원하지 않는 메서드인 경우 501 (대소문자 구분)
        - config에서 저장될 때 대문자로 확인하기
        - 구현되지 않은 것 + 인식되지 않은 것(이상한 값)
        
2. URI
    - request-target 길이 검사 (414)
    - origin-form → `/`로 시작하는지 확인
    
    ```jsx
    absolute-path = 1*( "/" segment )
    segment = <segment, see [RFC3986], Section 3.3>
    segment       = *pchar
    pchar         = unreserved / pct-encoded / sub-delims / ":" / "@"
    unreserved    = ALPHA / DIGIT / "-" / "." / "_" / "~"
    pct-encoded   = "%" HEXDIG HEXDIG
    sub-delims    = "!" / "$" / "&" / "'" / "(" / ")"
                     / "*" / "+" / "," / ";" / "="
    ```
    
    - 저장할 때 decoded 해서 저장하기
3. HTTP Version
    - HTTP/<10진수>.<10진수> 형태가 아닌 경우 400
    - 1.0 1.1이 아닌 경우 505
    
4. Header
    - 중복된 헤더 처리(이미 되어있음)
    - 처리하려는 것보다 큰 요청 헤더 필드 또는 필드 집합을 수신하는 서버 → 적절한 4XX 코드 응답 (무시하면 smuggling 공격 취약성 증가, 근데 원래는 제한 없음)
    - Host
        - 필드값의 대소문자를 구분하지 않음 → 소문자로 저장하기 (config 파일에서도 마찬가지 → server_name)
        - getHost 함수 만들기
            - 호스트 문자열에 처음 나오는 : 을 기준으로 앞만 호스트로 보기
            - HTTP/1.1 → host 없는 경우 400
            - HTTP/1.0 → host 없는 경우 “”
            - host에 해당하는 값 반환
        - connection도 getConnection 만들기
            - HTTP/1.0 → close
            - HTTP/1.1
                - connection 헤더 있는 경우 그거 반환
                - 없으면 keep-alive
    - Connection: close라는 글자가 들어가만 있어도 닫힘 (nginx)
        - 정확히 close가 들어가있으면 그냥 끊게
        - 대소문자 구분 X
        
5. body
    - client-max-body-size 검사하기
    