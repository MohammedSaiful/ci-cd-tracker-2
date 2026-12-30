FROM node:22-alpine

WORKDIR /app

RUN npm install -g npm@latest

COPY package*.json ./
RUN npm install --omit=dev

COPY src ./src

EXPOSE 5000

CMD ["node", "src/server.js"]
