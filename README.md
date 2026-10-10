# Jenkins Zero to Hero: Practice Repository

A copy of the Jenkins course project `Jenkins-Zero-To-Hero`, covering Jenkins from installation
to end-to-end pipelines. The original project is MIT licensed, copyright 2023 Abhishek Veeramalla.
See `Jenkins-Zero-To-Hero-main/LICENSE`.

The course code is in `Jenkins-Zero-To-Hero-main/`. That folder has its own README and
a folder per project:

| Project | Stack |
|---------|-------|
| `python-jenkins-argocd-k8s/` | Django to-do app, Jenkins, Argo CD and Kubernetes |
| `java-maven-sonar-argocd-helm-k8s/` | Spring Boot app, Maven, SonarQube, Argo CD and Helm |
| `multi-stage-multi-agent/` | Multi-stage pipelines on several agents |
| `my-first-pipeline/` | First pipeline |
| `shared-libraries/`, `vars/` | Jenkins shared libraries |

## Changes made in this copy

- Dockerfiles: the Spring Boot image uses Eclipse Temurin (the `adoptopenjdk` images are no longer published). Both Dockerfiles run as a non-root user.
- The Django Dockerfile pins Python 3.9, which Django 3.2 supports, and excludes `db.sqlite3` from the build with `.dockerignore`.

## Known issues in the course code

- `settings.py` in the Django project has `DEBUG = True` and `ALLOWED_HOSTS = ['*']`. These are fine for learning and must not be used in production.
