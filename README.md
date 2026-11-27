# Pixel River Financial Bank Application

COMP-4001: Developing in a DevOps Environment

Module 6 - Sprint 3 - Part 3

## Student

- Name: Timur Karimov
- College: RRC Polytech
- Program: Application Development and Delivery
- GitHub: https://github.com/TimurKarimovRRC

## Project Overview

This project demonstrates an automated CI/CD pipeline using
GitHub Actions, GitHub Container Registry, Kubernetes,
Minikube, Helm, and Argo CD.

## Architecture

- Flask banking backend
- Node.js transactions service
- Student portfolio
- NGINX gateway
- MongoDB backend database
- MongoDB transactions database
- Transactions syncer

The syncer copies transaction records from the banking
database to the transactions database every 300 seconds.

## Local Development

    docker compose up -d --build

Application URL: http://localhost:8081

## CI/CD Pipeline

GitHub Actions builds and publishes Docker images to GHCR.
The GitOps repository stores Kubernetes manifests with
commit-specific image tags.

Argo CD monitors the GitOps repository and synchronizes
the desired application state with Kubernetes.

## GitOps Repository

https://github.com/timurkarimovrrc/module_6_part3gitops

## Note

This application is intended for educational purposes.
