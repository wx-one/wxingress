# ModSecurity in your own image

wxingress does not ship or support ModSecurity. The image has no ModSecurity
module, the ingress-nginx annotations `enable-modsecurity`,
`enable-owasp-core-rules` and `modsecurity-snippet` make an Ingress answer 503
(see [Annotations](../reference/annotations.md)), and the ConfigMap keys
`enable-modsecurity`, `enable-owasp-modsecurity-crs` and `modsecurity-snippet`
are only warned about (see [ConfigMap](../reference/configmap.md)).

!!! tip
    With WX-ONE, its WAF usually sits in front of wxingress and needs nothing
    in wxingress itself. The rest of this page is for those who want
    ModSecurity in nginx.

Nothing in wxingress stops you from loading the module yourself. This page
shows one way to do that. You build and maintain that image; problems with
ModSecurity or its rules are not wxingress bugs.

## 1. Build an image with the module

The module must be built against the exact nginx version of the wxingress
image, or `load_module` refuses it. The nginx of the image is nginx.org's
mainline package, which is built with `--with-compat`, so a module built with
`--with-compat` against the same source tree loads. Look the version up with
`nginx -v` in the image you start from, and rebuild your image for every
wxingress release.

```dockerfile
# The wxingress image to extend, pinned by digest after cosign verify.
ARG WXINGRESS_IMAGE

FROM debian:trixie-slim AS build
# nginx -v of WXINGRESS_IMAGE; the SHA-256 of nginx.org's tarball
ARG NGINX_VERSION=1.31.10
ARG NGINX_SHA256=a9b690957fca84abdae8a9b52d66b1bb459282d7f01fe4b94b498ed8e977bdb3
# ModSecurity-nginx v1.0.5
ARG CONNECTOR_COMMIT=8fc992d721b82261831f986d76187aa57d84ec95
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates curl git libmodsecurity-dev libpcre2-dev zlib1g-dev
WORKDIR /src
RUN curl -fsSL -o nginx.tar.gz https://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz \
 && echo "${NGINX_SHA256}  nginx.tar.gz" | sha256sum -c - \
 && tar xzf nginx.tar.gz \
 && git clone https://github.com/owasp-modsecurity/ModSecurity-nginx.git \
 && git -C ModSecurity-nginx checkout ${CONNECTOR_COMMIT}
RUN cd nginx-${NGINX_VERSION} \
 && ./configure --with-compat --add-dynamic-module=../ModSecurity-nginx \
 && make modules \
 && cp objs/ngx_http_modsecurity_module.so /src/

FROM ${WXINGRESS_IMAGE}
USER root
# libmodsecurity 3.0.14 and the OWASP Core Rule Set 3.3.7 from Debian trixie
RUN apt-get update \
 && apt-get install -y --no-install-recommends libmodsecurity3t64 modsecurity-crs \
 && rm -rf /var/lib/apt/lists/*
COPY --from=build /src/ngx_http_modsecurity_module.so /usr/lib/nginx/modules/
COPY modsecurity.conf /etc/nginx/modsecurity/modsecurity.conf
USER 101
```

Debian ships no base configuration for libmodsecurity, so put one next to the
Dockerfile as `modsecurity.conf`:

```
# DetectionOnly logs and lets everything through; On blocks with 403
SecRuleEngine DetectionOnly
SecRequestBodyAccess On
SecResponseBodyAccess Off
SecAuditEngine RelevantOnly
SecAuditLogParts ABHZ
SecAuditLogFormat JSON
SecAuditLog /dev/stdout

Include /etc/modsecurity/crs/crs-setup.conf
Include /usr/share/modsecurity-crs/rules/*.conf
```

Build it and run it in place of the wxingress image (`controller.image` in
the chart):

```sh
docker build --build-arg WXINGRESS_IMAGE=<wxingress image>@sha256:<digest> -t <your registry>/wxingress-modsecurity:<version> .
```

For CRS 4 instead of Debian's 3.3.7, download a release of
[coreruleset](https://github.com/coreruleset/coreruleset) with its checksum and
include its `crs-setup.conf` and `rules/*.conf` in place of the two
`Include` lines.

## 2. Load and switch it on

`main-snippets` and `http-snippets` of the ConfigMap work without
`-enable-snippets`. To check every server:

```yaml
controller:
  config:
    entries:
      main-snippets: |
        load_module modules/ngx_http_modsecurity_module.so;
      http-snippets: |
        modsecurity on;
        modsecurity_rules_file /etc/nginx/modsecurity/modsecurity.conf;
```

To check only some hosts, leave out `modsecurity on;` in `http-snippets` and
switch it on per Ingress. That needs `controller.enableSnippets=true`:

```yaml
metadata:
  annotations:
    nginx.org/server-snippets: |
      modsecurity on;
      # this host blocks, the rest only logs
      modsecurity_rules 'SecRuleEngine On';
```

`modsecurity off;` in `nginx.org/location-snippets` exempts one path.

## 3. Coming from ingress-nginx

Remove the ingress-nginx ModSecurity annotations from the Ingresses and the
keys from the ConfigMap once the snippets above are in place. As long as an
Ingress carries `enable-modsecurity: "true"`, wxingress answers it with 503:
it does not translate them, and it does not serve an Ingress without the
protection it asks for.

## Limits

- ModSecurity checks a request in nginx's access phase. A location that
  answers in the rewrite phase, with `return` (redirects such as the
  HTTP-to-HTTPS one, `nginx.org/server-snippets` with `return`), is answered
  before it is checked.
- Tested: the module above built against nginx 1.31.10 (wxingress 5.8.1-wx2) and loaded into
  nginx.org's 1.31.10 package; with CRS 3.3.7 in `On`, SQL injection and path
  traversal in the query got 403 and normal requests 200, `modsecurity off`
  in a location and `DetectionOnly` let them through. Not tested: a full
  wxingress image in a cluster, Gateway API routes, request bodies,
  performance.
- The image you build is no longer the signed wxingress image; sign it
  yourself if you verify signatures at admission.
