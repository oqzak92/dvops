FROM node:25.6.1-alpine3.23
WORKDIR /app
RUN apk add --no-cache python3 make g++
COPY . .
RUN yarn install
CMD ["yarn", "dev"]
