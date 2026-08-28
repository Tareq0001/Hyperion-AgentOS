FROM golang:1.21-alpine
WORKDIR /app
COPY go.mod ./
COPY main.go ./
RUN go build -o coordinator main.go
CMD ["./coordinator"]
