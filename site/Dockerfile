FROM caddy:2-alpine
COPY Caddyfile /etc/caddy/Caddyfile
COPY dist/ /srv/
RUN caddy validate --config /etc/caddy/Caddyfile
