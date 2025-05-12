FROM python:3.13-slim
WORKDIR /app
RUN pip install mcpo uv

ENV API_KEY="top-secret"

# Create a wrapper script
RUN echo '#!/bin/sh\nuvx mcpo --api-key $API_KEY --host 0.0.0.0 --port 8000 --config /config.json' > /entrypoint.sh \
 && chmod +x /entrypoint.sh

# Use the wrapper script
CMD ["/entrypoint.sh"]
