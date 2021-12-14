1. [`mkcert` 설치](https://github.com/FiloSottile/mkcert) 
2. `.env`에 `NGINX_HOST` 추가하기; 외부에서 접속할 수 있는 아이피나 도메인으로 설정
```
# SSL: Nginx Host
NGINX_HOST="..."
```
3. Root에서 Git Bash로 `yarn dev:s` (`openssh`를 사용하기 위해서)
