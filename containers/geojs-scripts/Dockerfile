# synxtax=docker/dockerfile:1

FROM python:3.13@sha256:def32d6e9780cf554d693678b68fa7f93c44e667c053cc1332d6407cce4ea902

ENV \
	PIP_NO_CACHE_DIR=1

USER root
WORKDIR /app

COPY ./requirements.txt /requirements.txt

RUN \
	pip install --upgrade pip && \
	pip install --requirement /requirements.txt && \
	rm -rf /root/.cache /tmp/*

USER nobody:nogroup
