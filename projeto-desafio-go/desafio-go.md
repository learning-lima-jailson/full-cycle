# Dockerfile.prod

Este arquivo [`Dockerfile.prod`] é utilizado para gerar uma imagem Docker extremamente enxuta para a aplicação Go, atendendo ao desafio de manter a imagem final com menos de 2MB.

## Como funciona

1. **Fase de build (builder):**
   - Utiliza a imagem oficial do Go (`golang:latest`).
   - Define o diretório de trabalho como `/app`.
   - Copia o código-fonte da aplicação para o container.
   - Compila o binário com flags de otimização para reduzir o tamanho (`-ldflags="-s -w"`).

2. **Fase final (scratch):**
   - Utiliza a imagem oficial do `scratch`, que é uma imagem vazia, garantindo o menor tamanho possível.
   - Copia apenas o binário gerado na etapa anterior para a imagem final.
   - Define o comando de inicialização para executar o binário.

## Como construir a imagem

```
docker build -t seu-usuario/fullcycle -f Dockerfile.prod .
```

## Como executar

```
docker run --rm seu-usuario/fullcycle
```

A saída esperada será:

```
Full Cycle Rocks!!
```

## Pulo do Gato

- O uso da imagem `scratch` garante que a imagem final seja mínima, contendo apenas o binário da aplicação.
- O binário é compilado estaticamente, tornando-o independente de bibliotecas externas.

---
Utilize a imagem em [`https://hub.docker.com/repository/docker/jailsonlima0924/fullcycle/general`](`docker pull jailsonlima0924/fullcycle`).
