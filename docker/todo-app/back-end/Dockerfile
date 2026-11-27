# Use a imagem base do Node.js 16 no Alpine Linux
FROM node:16-alpine
# Defina o diretório de trabalho para /app/back-end
WORKDIR /app/back-end
# Exponha a porta 3001
EXPOSE 3001
# Adicione o arquivo node_modules.tar.gz à imagem
ADD node_modules.tar.gz .
COPY . .
# Permite que o comando start seja sobrescrito ao iniciar um contêiner
ENTRYPOINT [ "npm" ]
CMD [ "start" ]
