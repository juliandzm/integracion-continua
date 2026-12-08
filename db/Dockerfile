# syntax=docker/dockerfile:1
# PostgreSQL database container for task-manager-ci.
# Exact pinned official image (never "latest").
FROM postgres:17.11-alpine3.24

LABEL org.opencontainers.image.title="task-manager-db" \
      org.opencontainers.image.description="PostgreSQL 17 database for task-manager-ci" \
      org.opencontainers.image.source="https://github.com/juliandzm/integracion-continua"

EXPOSE 5432
