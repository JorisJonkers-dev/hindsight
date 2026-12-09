FROM ghcr.io/vectorize-io/hindsight-api:0.10.3@sha256:f80f304db313cbc8775acd601fda7d094f5854ebf9bc252d8134eb9276d56b40

COPY hindsight-start /usr/local/bin/hindsight-start
USER 1000:1000
ENTRYPOINT ["/usr/local/bin/hindsight-start"]
