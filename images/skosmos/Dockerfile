# Build context: repository root. Upstream web root verified at Skosmos v3.6.
ARG SKOSMOS_UPSTREAM_TAG=v3.6
FROM quay.io/natlibfi/skosmos:${SKOSMOS_UPSTREAM_TAG}

# Ubuntu 24.04 backports the November PHP security fixes in USN-9185-1.
RUN set -eu; \
    php_min_version=8.3.6-0ubuntu0.24.04.14; \
    php_packages="$(dpkg-query -W -f='${binary:Package} ${source:Package} ${db:Status-Status}\n' \
        | awk '$2 == "php8.3" && $3 == "installed" {print $1}')"; \
    test -n "$php_packages"; \
    apt-get update; \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --only-upgrade --no-install-recommends \
        -o Dpkg::Options::=--force-confold $php_packages; \
    for package in php8.3-cli libapache2-mod-php8.3 $php_packages; do \
        version="$(dpkg-query -W -f='${Version}' "$package")"; \
        if ! dpkg --compare-versions "$version" ge "$php_min_version"; then \
            echo "$package $version is older than $php_min_version" >&2; \
            exit 1; \
        fi; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY images/skosmos/apply-entity-accept.php /tmp/apply-entity-accept.php
RUN php /tmp/apply-entity-accept.php \
    && php -l /var/www/html/src/controller/EntityController.php \
    && rm /tmp/apply-entity-accept.php
COPY branding/custom-templates/ /var/www/html/custom-templates/
COPY branding/plugins/ /var/www/html/plugins/
COPY branding/css/ /var/www/html/resource/css/acdh/
COPY branding/images/ /var/www/html/resource/pics/acdh/
