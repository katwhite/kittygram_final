FROM node:18
WORKDIR /app

COPY package.json package.json
COPY package-lock.json package-lock.json

RUN npm ci

COPY . .
RUN npm run build
RUN npm install --global http-server

# При старте контейнера копируем собранные файлы из /app/build
# в папку /static, которая будет примонтирована как Docker volume
CMD ["cp", "-r", "/app/build/.", "/static/"]
