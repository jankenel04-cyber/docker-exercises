FROM ubuntu:24.04

EXPOSE 5001

WORKDIR /usr/src/app

RUN apt-get update && apt-get install -y nodejs npm

COPY . .

RUN npm install

RUN NODE_OPTIONS=--openssl-legacy-provider npm run build

RUN npm install -g serve

CMD ["serve", "-s", "-l", "5001", "build"]
