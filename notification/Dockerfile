FROM golang:latest as builder

WORKDIR /build
COPY ./ ./
RUN go build

FROM golang:latest

ENV QUEUE_URL "amqp://queue"
ENV SMTP_SERVER "UPDATE_THIS"
ENV SMTP_SERVER_PORT 587
ENV SMTP_USERNAME "UPDATE_THIS"
ENV SMTP_PASSWORD "UPDATE_THIS"
ENV MAIL_FROM_ADDRESS "UPDATE_THIS"

COPY --from=builder /build/notification ./bin/service
COPY --from=builder /build/templates ./bin/templates/

WORKDIR /go/bin

CMD [ "service" ]
