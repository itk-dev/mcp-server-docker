FROM python:3.13-slim
WORKDIR /app

RUN apt-get update && \
    apt-get install -y git curl npm && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN npm install -g leantime-mcp

RUN pip install uv
RUN uv pip install --system "git+https://github.com/open-webui/mcpo@dev"
#RUN pip install mcpo uv

ENV API_KEY="top-secret"

# Create a wrapper script
RUN echo '#!/bin/sh\nuvx mcpo --api-key $API_KEY --host 0.0.0.0 --port 8000 --config /config.json' > /entrypoint.sh \
 && chmod +x /entrypoint.sh

# Use the wrapper script
CMD ["/entrypoint.sh"]
