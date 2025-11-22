# Stage 1: build (overkill now, but good habit)
FROM ubuntu:22.04 as builder

RUN apt-get update && apt-get install -y bash

WORKDIR /app
COPY src/ /app/

# Stage 2: runtime
FROM ubuntu:22.04

WORKDIR /app
COPY --from=builder /app /app

RUN chmod +x /app/amf.sh

ENTRYPOINT ["/app/amf.sh"]

