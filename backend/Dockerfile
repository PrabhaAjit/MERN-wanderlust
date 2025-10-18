FROM node:latest

WORKDIR /app

COPY . .

RUN npm install --ignore-scripts

COPY .env.sample .env

EXPOSE 5000

CMD ["npm", "start"]
