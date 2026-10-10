# Eclipse Temurin JRE 11 (adoptopenjdk images are no longer published)
FROM eclipse-temurin:11-jre-alpine

# The name of the JAR file to copy
ARG artifact=target/spring-boot-web.jar

WORKDIR /opt/app

# Run as a non-root user
RUN adduser -D appuser
USER appuser

COPY --chown=appuser ${artifact} app.jar

# This should not be changed
ENTRYPOINT ["java","-jar","app.jar"]
