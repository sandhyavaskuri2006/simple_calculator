# Docker Calculator

Simple Calculator built using

- HTML
- CSS
- JavaScript
- Docker
- Nginx

## Build Image

```bash
docker build -t calculator-app .
```

## Run Container

```bash
docker run -d -p 8080:80 --name calculator calculator-app
```

Open

http://localhost:8080