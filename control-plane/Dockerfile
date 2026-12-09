FROM ghcr.io/vectorize-io/hindsight-control-plane:0.10.3@sha256:bf436b78e85b0438afda8d2e4b1fce01b9d12f135a742d1cc276b741766f212d

COPY control-plane-start /usr/local/bin/control-plane-start
USER 1000:1000
ENTRYPOINT ["/usr/local/bin/control-plane-start"]
CMD []
