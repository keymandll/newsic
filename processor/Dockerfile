FROM alpine:latest as builder

RUN apk update
RUN apk add openssl nodejs npm jq curl git
RUN npm install -g npm
RUN node -v

WORKDIR "/build"

COPY ./ /build/
RUN npm install
RUN npm run build

FROM alpine:latest

ENV SERVICE_USER "processor"
ENV SERVICE_GROUP "newsic"
ENV SERVICE_HOME "/home/${SERVICE_USER}"
ENV SERVICE_PORT 5555
ENV REDIS_URL "redis://cache:6379"
ENV DATABASE_URL "mongodb://database:27017/newsic"
ENV QUEUE_URL "amqp://queue"
ENV OPENAI_KEY "UPDATE_THIS"

EXPOSE ${SERVICE_PORT}
WORKDIR ${SERVICE_HOME}

RUN apk update
RUN apk add openssl nodejs
RUN node -v

RUN addgroup ${SERVICE_GROUP}
RUN adduser -h ${SERVICE_HOME} -D -G ${SERVICE_GROUP} ${SERVICE_USER}

COPY --from=builder /build/node_modules ${SERVICE_HOME}/node_modules/
COPY --from=builder /build/dist ${SERVICE_HOME}/

USER ${SERVICE_USER}:${SERVICE_GROUP}

ENTRYPOINT ["node", "./index.js"]
