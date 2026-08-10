FROM fluent/fluentd:v1.16-debian-1
USER root

RUN buildDeps="make gcc g++ libc-dev" \
 && apt-get update \
 && apt-get install -y --no-install-recommends $buildDeps \
 && gem install fluent-plugin-elasticsearch -v 5.4.3 \
 && gem install elasticsearch -v 8.18.0 \
 && gem install elasticsearch-api -v 8.18.0 \
 && gem install elastic-transport -v 8.4.0 \
 && gem install fluent-plugin-docker_metadata_filter \
 && apt-get purge -y --auto-remove $buildDeps \
 && rm -rf /var/lib/apt/lists/* \
 && rm -rf /tmp/* /var/tmp/* /usr/lib/ruby/gems/*/cache/*.gem
