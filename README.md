# DevOps Capstone Project: Customer Accounts Microservice

![Build Status](https://github.com/Ali-Akbar-Zaidi/devops-capstone-project/actions/workflows/ci-build.yaml/badge.svg)

A REST microservice that creates, reads, updates, deletes and lists customer accounts, built with Flask and PostgreSQL.

## Endpoints

| Method | URL | Action |
| --- | --- | --- |
| POST | /accounts | Create an account |
| GET | /accounts | List all accounts |
| GET | /accounts/{id} | Read an account |
| PUT | /accounts/{id} | Update an account |
| DELETE | /accounts/{id} | Delete an account |

## Run tests

```bash
nosetests
```
