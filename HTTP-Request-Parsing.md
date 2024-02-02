1. request line을 CRLF를 입력받을 때까지로 정의한다.
    - SP를 기준으로 나누었을 때 size가 3이 아닌 경우 400 Bad Request
    - Request 객체에 저장
        - method가 GET, POST, DELETE가 아닌 경우 **[405 Not Allowed](https://developer.mozilla.org/ko/docs/Web/HTTP/Status/405)**
    - RequestLine 입력할 때 CRLF만 들어올 경우는 무시하고 넘어간다.
2. header 한 줄을 CRLF를 입력받을 때까지로 정의한다.
만약 CRLF만 들어올 경우, header 입력이 종료된다.
    - 처음 나오는 :을 기준으로 field-name과 field-value를 나눈다.
        - Host: www.example.com:8080 과 같은 경우가 있기 때문
        - 이 때 size가 2가 아닌 경우 404 Bad Request
    - field-name의 길이가 1 미만이거나 Whitespace로 끝나는 경우 400 Bad Request
    - field-name은 대소문자를 구분하지 않음 → 소문자로 통일
    - field-value의 선행, 후행 공백 제거
3. GET → Content-length가 0으로 정의한다.
    - Content-length가 0이 아니거나 body가 존재하는 경우 400 Bad Request
    
    POST → Content-length 만큼 읽기, 또는 chunked 만큼
    

## Chunked Transfer Coding

```
transfer-coding    = "chunked";  Section4.1

chunked-body   = *chunk
                 last-chunk
                 trailer-part
                 CRLF

chunk          = chunk-size [ chunk-ext ] CRLF
                 chunk-data CRLF
chunk-size     = 1*HEXDIG
last-chunk     = 1*("0") [ chunk-ext ] CRLF

chunk-data     = 1*OCTET ; a sequence of chunk-size octets

chunk-ext      = *( ";" chunk-ext-name [ "=" chunk-ext-val ] )

chunk-ext-name = token
chunk-ext-val  = token / quoted-string
```

1. Transfer-Encoding 헤더 필드에 chunked 가 있으면 chunked 입력 모드
    - TODO: 콤마 기준으로 나누는 것
2. chunk-size 확인
    - CRLF 들어오면 확인하러 가기
    - ;가 있으면 처음 나오는 ; 기준으로 split해서 앞을 chunk-size로 설정
    - chunk-size가 0이면 last-chunk로 처리
    - chunk-size가 16진수로 올바르게 들어왔는지 확인 (아니라면 예외처리)
        - 대문자 소문자 구분하는지 확인하기
    - chunk-size가 올바르게 들어왔을 경우 16진수를 10진수로 변경해서 저장
    - chunk-size만큼 chunk-data 읽기
        - 다 읽고 CRLF가 안오면 예외 발생
    - last-chunk이 나올때까지 반복
3. trailer-part
    → 무시
4. CRLF 입력 시 입력 끝

