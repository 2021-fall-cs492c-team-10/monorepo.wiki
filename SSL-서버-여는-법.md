1. [`mkcert` 설치](https://github.com/FiloSottile/mkcert) 
2. `.env`에 `NGINX_HOST` 추가하기; 외부에서 접속할 수 있는 아이피나 도메인으로 설정
```
# SSL: Nginx Host
NGINX_HOST="..."
```
3. Root에서 `yarn dev:s` 실행
* \*NIX 환경에서는 `openssh`가 설치되어 있어야 합니다.
* Windows에서는 Git Bash를 이용해서 위 command를 실행해 주세요. (`openssh`를 사용하기 위해서)
