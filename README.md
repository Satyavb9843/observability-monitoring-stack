# observability-monitoring-stack

Monitoring and observability stack templates covering metrics, logging, tracing, and alerting for cloud-native applications.

## Overview

This repository provides reference configurations and templates for building a complete observability stack. It covers the three pillars of observability – metrics, logs, and traces – along with alerting rules that integrate into common incident response workflows.

## Components

- **Metrics** – Prometheus configuration, exporters, and Grafana dashboard templates.
- **Logging** – Centralized log aggregation pipelines (Fluentd/Fluent Bit, Loki) and structured log examples.
- **Tracing** – Distributed tracing setup using OpenTelemetry with example instrumentation.
- **Alerting** – Alertmanager rules and routing configurations for Slack, email, and PagerDuty integrations.

## Tech Stack

- Prometheus & Grafana
- Loki / Fluent Bit
- OpenTelemetry
- Alertmanager
- Kubernetes (for stack deployment manifests)

## Usage

Each component folder contains deployment manifests and configuration files that can be adapted to your environment. Templates are designed to work in Kubernetes clusters but can be adjusted for VM-based deployments.

## License

MIT
