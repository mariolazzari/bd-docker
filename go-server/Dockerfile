FROM golang:latest AS builder

WORKDIR /src

COPY go.mod main.go ./

RUN CGO_ENABLED=0 go build -o goserver .

FROM scratch

COPY --from=builder /src/goserver /bin/goserver

ENV PORT=8991

CMD ["/bin/goserver"]
