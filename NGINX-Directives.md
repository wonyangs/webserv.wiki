> [Module ngx_http_core_module](https://nginx.org/en/docs/http/ngx_http_core_module.html#server) <br>
> [Module ngx_http_index_module](https://nginx.org/en/docs/http/ngx_http_index_module.html#index) <br>
> [Module ngx_http_rewrite_module](https://nginx.org/en/docs/http/ngx_http_rewrite_module.html#rewrite) <br>
> [Module ngx_http_autoindex_module](https://nginx.org/en/docs/http/ngx_http_autoindex_module.html)

## server
    
<img width="278" alt="Screen Shot 2024-02-02 at 9 30 11 PM" src="https://github.com/wonyangs/webserv/assets/44529556/9888ec63-c5a3-4d90-9982-4e8f52c48dd2">

- virtual server의 구성을 설정
- IP 기반과 이름 기반 가상 서버를 명확하게 구분짓지 않음
    - IP-based: IP 주소를 기반
    - named-based: request 헤더 필드의 `Host` 기반
- [**listen**](https://nginx.org/en/docs/http/ngx_http_core_module.html#listen) : 서버에 대한 연결을 수락해야 하는 모든 주소와 포트를 설명
- [**server_name**](https://nginx.org/en/docs/http/ngx_http_core_module.html#server_name) : 모든 서버 이름 나열


## listen
    
<img width="400" alt="Screen Shot 2024-02-02 at 9 31 35 PM" src="https://github.com/wonyangs/webserv/assets/44529556/920ea5b9-6e43-4607-8d6b-619d7c69158d">

- IP의 `port`와 `address` 또는 UNIX-domain socket의 경로를 설정합니다.
- `address`와 `port`, 또는 `address`만, 또는 `port`만 지정할 수 있습니다.
- `address`는 hostname일 수도 있습니다.

### 예시

```
listen 127.0.0.1:8000;
listen 127.0.0.1;
listen 8000;
listen *:8000;
listen localhost:8000;
```

- IPv6 주소는 대괄호 안에 지정됩니다.
    
    ```
    listen [::]:8000;
    listen [::1];
    ```
    
- UNIX-domain 소켓은 `unix:` 접두사로 지정됩니다.
    
    ```
    listen unix:/var/run/nginx.sock;
    ```
    
- `address` 만 주어진다면, port는 80번이 사용됩니다.
- 지시어가 없으면 nginx가 수퍼유저 권한으로 실행되는 경우 `*:80`, 그렇지 않으면 `*:8000`이 사용됩니다.
- `default_server` 매개변수가 있으면 해당 서버가 `address:port` 쌍의 기본 서버가 됩니다. 존재하지 않는 경우 `address:port` 쌍을 가진 첫 번째 서버가 이 쌍의 기본 서버가 됩니다.
- 기타 다른 옵션 설명 있음 (필요하면 찾아보기)

## server_name
    
<img width="334" alt="Screen Shot 2024-02-02 at 9 32 37 PM" src="https://github.com/wonyangs/webserv/assets/44529556/0c8df8a5-a1a2-4e61-8cab-1f83cc493e97">

### 작성 예시

- 첫 번째 이름이 기본 서버 이름이 됨

```
server {
    server_name example.com www.example.com;
}
```

- 서버 이름에는 이름의 첫 번째 또는 마지막 부분을 대체하는 별표(`*`)를 포함할 수 있음

```
server {
    server_name example.com *.example.com www.example.*;
}
```

- 와일드 카드 및 정규식 예시는 필요하면 추가적으로 보기!

- 이름으로 가상 서버를 검색하는 동안, 이름이 둘 이상과 매칭되는 경우(와일드카드와 정규식 모두 매칭), 우선순위에 따라 먼저 일치하는 경우가 선택됨
    1. 정확한 이름
    2. 별표로 시작하는 가장 긴 와일드카드 이름
    3. 별표로 끝나는 가장 긴 와일드카드 이름
    4. 가장 먼저 일치하는 정규식 (구성 파일에 나타나는 순서대로)
    
    디테일: Detailed description of server names is provided in a separate [Server names](https://nginx.org/en/docs/http/server_names.html) document.

## error_page
    
<img width="515" alt="Screen Shot 2024-02-02 at 9 33 40 PM" src="https://github.com/wonyangs/webserv/assets/44529556/7ca87eaa-945f-4099-9575-396cdbe16306">

지정된 오류에 대해 표시할 URI를 정의합니다. `uri` 값에는 변수를 포함할 수 있습니다.

### 예시

```
error_page 404             /404.html;
error_page 500 502 503 504 /50x.html;
```

- 클라이언트 요청 메서드가 `GET`으로 변경되어 지정된 URL로 **내부 리다이렉션(internal redirect)**됩니다.
    - `GET` 및 `HEAD` 이외의 모든 메서드에 대해
- `=response` 구문을 사용하여 응답 코드를 다른 응답 코드로 변경할 수도 있습니다.
    
    ```
    error_page 404 =200 /empty.gif;
    ```
    
- 오류 응답이 프록시 서버 또는 CGI 서버에 의해 처리되고, 서버가 다른 응답 코드를 반환할 수 있는 경우 해당 서버가 반환하는 코드로 응답할 수 있습니다.
    
    ```
    error_page 404 = /404.php;
    ```
    
- 내부 리다이렉션 중 URI와 메서드를 변경할 필요가 없는 경우 오류 처리를 지정된 위치로 전달할 수 있습니다.
    
    ```
    location / {
        error_page 404 = @fallback;
    }
    
    location @fallback {
        proxy_pass http://backend;
    }
    ```
    
    `uri` 처리로 인해 오류가 발생하면 마지막으로 발생한 오류의 상태 코드가 클라이언트에 반환됩니다.
    
- 오류 처리를 위해 URL 리다이렉션을 사용할 수도 있습니다.
    
    ```
    error_page 403      http://example.com/forbidden.html;
    error_page 404 =301 http://example.com/notfound.html;
    ```
    
    - 이 경우 기본적으로 응답 코드 302가 클라이언트에 반환됩니다.
    리다이렉션 상태코드 중 하나로만 변경할 수 있습니다.
- 이러한 지시어들은 현재 레벨에 정의된 error_page 지시어가 없는 경우에만 이전 구성 레벨에서 상속됩니다.

### GPT 예시

```
server {
    ...
    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;
    location = /404.html {
        root /usr/share/nginx/html;
        internal;
    }
    location = /50x.html {
        root /usr/share/nginx/html;
        internal;
    }
}
```

- `internal`: 특정 페이지나 자원에 대한 접근 제한
    - 주로 오류 페이지나 특정 리다이렉션에 사용됨
    - 이러한 페이지들은 일반적으로 특정 조건 하에서만 보여주어야 하므로, 외부에서 직접 접근을 막게됨

## client_max_body_size
    
<img width="445" alt="Screen Shot 2024-02-02 at 9 34 43 PM" src="https://github.com/wonyangs/webserv/assets/44529556/629eb4d6-6756-44b8-9dc2-3a86d8dac8cb">

- 클라이언트 요청 본문 최대 허용 크기 설정
- 요청의 크기가 구성된 값을 초과하면 클라이언트에 413(Request Entity Too Large) error 오류가 반환됩니다. 브라우저에서 이 오류를 올바르게 표시할 수 없다는 점에 유의하세요. 크기를 0으로 설정하면 클라이언트 요청 본문 크기 확인이 비활성화됩니다.

## location
    
<img width="500" alt="Screen Shot 2024-02-02 at 9 35 04 PM" src="https://github.com/wonyangs/webserv/assets/44529556/781bf9f3-f83b-4b8d-8f5f-0e120f21bb7f">

- 요청 URI에 따라 구성을 설정합니다.
- %XX 형식으로 인코딩된 텍스트를 디코딩하고, 상대 경로 구성 요소 . 및 .. 에 대한 참조를 확인하고, 인접한 두 개 이상의 슬래시를 하나의 슬래시로 압축할 수 있는지 확인한 후 정규화된 URI에 대해 매칭을 수행합니다.
    - [merge_slashes](https://nginx.org/en/docs/http/ngx_http_core_module.html#merge_slashes) 옵션: 인접한 두 개 이상의 슬래시를 하나의 슬래시로 압축할 지 여부 설정
- 위치는 접두사 문자열 또는 정규식으로 정의할 수 있습니다. 정규식은 앞에 ~* 수정자 또는 ~ 수정자를 사용하여 지정합니다.
- 주어진 요청과 일치하는 위치를 찾기 위해 nginx는 먼저 접두사 문자열을 사용하여 정의된 location을 확인합니다. 그 중에서 일치하는 접두사가 가장 긴 위치를 선택하여 기억합니다. (정규식 설명 더 있지만 사용 X)
- 위치 블록을 중첩할 수 있지만, 아래의 언급된 몇 가지 예외 사항이 있습니다.
    - 대소문자를 구분하지 않는 운영체제(macOS)의 경우 접두사 문자열과 일치하면 대소문자가 무시됩니다. 그러나 비교는 1-byte locales로 제한됩니다.
    - 가장 긴 일치하는 접두사 위치에 ^~ 수정자가 있는 경우 정규식을 확인하지 않습니다.
- 또한 = 수정자를 사용하여 URI와 위치가 정확히 일치하도록 정의할 수도 있습니다. 정확히 일치하는 항목이 발견되면 검색이 종료됩니다.
    - 예를 들어 `/` 요청이 자주 발생하는 경우 `location = /` 를 정의하면 첫 번째 비교 직후 검색이 종료되므로 이러한 요청의 처리 속도가 빨라집니다. 이러한 위치는 중첩된 위치를 포함할 수 없습니다.

### 예시

```
location = / {
    [ configuration A ]
}

location / {
    [ configuration B ]
}

location /documents/ {
    [ configuration C ]
}

location ^~ /images/ {
    [ configuration D ]
}

location ~* \.(gif|jpg|jpeg)$ {
    [ configuration E ]
}
```

- `"/"` 요청은 구성 A와 일치하고, `"/index.html"` 요청은 구성 B와 일치하며, `"/documents/document.html"` 요청은 구성 C와 일치하고, `"/images/1.gif"` 요청은 구성 D와 일치하며, `"/documents/1.jpg"` 요청은 구성 E와 일치하게 됩니다.
- @ 접두사는 명명된 위치를 정의합니다. 이러한 위치는 일반 요청 처리에는 사용되지 않고, 요청 리다이렉션에 사용됩니다. 중첩될 수 없으며 중첩된 위치를 포함할 수 없습니다.
- 위치가 슬래시 문자로 끝나는 접두사 문자열로 정의되고 요청이 `proxy_pass`, `fastcgi_pass`, `uwsgi_pass`, `scgi_pass`, `memcached_pass` 또는 `grpc_pass` 중 하나에 의해 처리되는 경우 특수 처리가 수행됩니다. 이 문자열과 같지만 뒤에 슬래시가 없는 URI 요청에 대한 응답으로 코드 301이 포함된 영구 리디렉션이 슬래시가 추가되어 요청된 URI로 반환됩니다. 이를 원하지 않는 경우 다음과 같이 URI와 위치가 정확히 일치하도록 정의할 수 있습니다:
    
    ```
    location /user/ {
        proxy_pass http://user.example.com;
    }
    
    location = /user {
        proxy_pass http://login.example.com;
    }
    ```

### limit_except
   
<img width="503" alt="Screen Shot 2024-02-02 at 9 35 46 PM" src="https://github.com/wonyangs/webserv/assets/44529556/18f5790b-12b4-4c99-8483-3164de2ffcb8">
 
- location 내에서 허용되는 HTTP 메서드를 제한합니다.
- 메서드 매개변수는 다음 중 하나일 수 있습니다: **GET**, HEAD, **POST**, PUT, DELETE, MKCOL, COPY, MOVE, OPTIONS, PROPFIND, PROPPATCH, LOCK, UNLOCK 또는 PATCH. GET 메서드를 허용하면 HEAD 메서드도 허용됩니다.
- 이렇게 하면 GET과 HEAD를 제외한 모든 메서드에 대한 액세스가 제한된다는 점에 유의하세요.
    
    ```
    limit_except GET {
        allow 192.168.1.0/32;
        deny  all;
    }
    ```
    

### GPT 예시

1. GET과 HEAD 메서드만 허용하고, 다른 메서드는 모두 거부:
    
    ```
    location / {
        limit_except GET HEAD {
            deny all;
        }
    }
    
    ```
    
2. GET, HEAD, POST 메서드는 허용하되, 그 외 메서드는 특정 IP 주소만 허용:
    
    ```
    location / {
        limit_except GET HEAD POST {
            allow 192.0.2.0/24;
            deny all;
        }
    }
    
    ```
    
3. GET, HEAD, POST 메서드는 허용하되, 그 외 메서드는 인증을 요구:
    
    ```
    location / {
        limit_except GET HEAD POST {
            auth_basic "Administrator’s Area";
            auth_basic_user_file conf/htpasswd;
        }
    }
    
    ```
    

이렇게 `limit_except` 지시어는 특정 HTTP 메서드에 대한 접근을 제어하고, 필요에 따라 인증을 요구하거나 특정 IP 주소만 허용하는 등의 처리를 적용하는 데 사용될 수 있습니다. 이를 통해 웹 서버의 보안을 강화하고, 웹 서비스의 동작을 세밀하게 제어할 수 있습니다.
    
## root
    
<img width="563" alt="Screen Shot 2024-02-02 at 9 36 14 PM" src="https://github.com/wonyangs/webserv/assets/44529556/118773b6-bb36-4a12-bcfe-ad2050b53600">

- 요청의 루트 디렉토리 설정
- `path` 에는 `$document_root` 및 `$realpath_root` 를 제외한 변수를 포함할 수 있습니다.
- 파일 경로는 `root` 지시어 값에 URI를 추가하기만 하면 만들어집니다. URI를 수정해야 하는 경우 `alias` 지시어를 사용합니다.

### 예시

```
location /i/ {
    root /data/w3;
}
```

"/i/top.gif" 요청에 대한 응답으로 /data/w3/i/top.gif 파일이 전송됩니다.
    
## return

<img width="338" alt="Screen Shot 2024-02-02 at 9 36 44 PM" src="https://github.com/wonyangs/webserv/assets/44529556/ee1a4124-8ccc-4993-976d-767685e2da4c">

- 처리를 중지하고 지정된 코드를 클라이언트에 반환
- 비표준코드 444는 응답 헤더를 보내지 않고 연결을 닫습니다.
- 또한 코드 302가 포함된 임시 리다이렉션용 URL을 유일한 매개변수로 지정할 수 있습니다. 이러한 매개변수는 `http://`, `https://` 또는 `$scheme` 문자열로 시작해야 합니다. URL에는 변수를 포함할 수 있습니다.
    
## autoindex
    
<img width="392" alt="Screen Shot 2024-02-02 at 9 37 16 PM" src="https://github.com/wonyangs/webserv/assets/44529556/7aaaf1ba-2934-44aa-9a2c-9e3d5908a926">
    
- 디렉토리 목록 출력을 활성화 또는 비활성화합니다.

Nginx의 `autoindex` 지시어가 `on`으로 설정되어 있을 때 디렉토리 경로에 대한 요청이 들어오면, Nginx의 동작 과정은 다음과 같습니다:

1. 클라이언트가 디렉토리 경로에 대한 HTTP 요청을 보냅니다. 예를 들어, "http://yourwebsite.com/images/"와 같은 요청일 수 있습니다.
2. Nginx는 해당 디렉토리의 위치 블록을 찾아 `autoindex` 지시어가 `on`으로 설정되어 있는지 확인합니다.
3. `autoindex`가 `on`으로 설정되어 있다면, Nginx는 해당 디렉토리를 읽고 파일과 하위 디렉토리의 목록을 가져옵니다.
4. Nginx는 이 정보를 바탕으로 HTML 페이지를 생성합니다. 이 페이지에는 각 파일과 디렉토리의 이름, 수정 날짜, 크기 등의 정보가 포함됩니다.
5. Nginx는 생성된 HTML 페이지를 HTTP 응답으로 클라이언트에게 보냅니다.
6. 클라이언트는 받은 HTTP 응답을 웹 브라우저에서 렌더링하여 사용자에게 보여줍니다. 이 때 사용자는 디렉토리의 파일 목록을 볼 수 있습니다.

이러한 방식으로, `autoindex` 기능을 통해 사용자는 웹 브라우저를 통해 서버의 디렉토리 구조를 탐색하고 파일을 다운로드 받을 수 있습니다. 그러나 이 기능은 서버의 파일 시스템에 대한 정보를 노출할 수 있으므로, 보안 상의 이유로 사용을 제한하거나 필요한 디렉토리에만 적용해야 합니다.
    
### index
    
<img width="389" alt="Screen Shot 2024-02-02 at 9 37 48 PM" src="https://github.com/wonyangs/webserv/assets/44529556/76eac37c-6c62-482b-9100-9099c19e0431">

- `index`로 사용할 파일을 정의
    
    특정 디렉토리에 대한 요청이 왔을 때 기본적으로 제공할 파일을 지정하는 역할
    
- 파일 이름에는 변수를 포함할 수 있습니다.
- 파일은 지정된 순서대로 확인합니다. 목록의 마지막 요소는 절대 경로를 가진 파일일 수 있습니다.
- 인덱스 파일을 사용하면 내부 리다이렉션이 발생하여 요청이 다른 위치에서 처리될 수 있습니다.