1. [`mkcert` 설치](https://github.com/FiloSottile/mkcert) 
2. Git Bash 열기 (`openssh`를 사용하기 위해서)
3. `.env`에 `NGINX_HOST` 추가하기; 외부에서 접속할 수 있는 아이피나 도메인으로 설정
```
# SSL: Nginx Host
NGINX_HOST="..."
```
4. Root에서 `yarn dev:s`
5. SSL 인증서 비밀번호 입력하고 (비워둘 수 있음) 기다린 후 `${NGINX_HOST}:${FRONTEND_PORT}` 접속