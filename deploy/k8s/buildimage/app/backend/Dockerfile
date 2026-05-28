# Use an OpenJDK base image for Java
FROM ubi8/openjdk-17:1.23

# Use ADD to download the JAR directly from GitHub
ADD https://github.com/dbrugger946/spring-boot-reactjs-app-3/raw/refs/heads/main/backend/target/weather-0.0.1-SNAPSHOT.jar main.jar

EXPOSE 7890

# RUN chmod 755 main.jar

USER root 
RUN chgrp -R 0 main.jar && \
    chmod -R g=u main.jar
USER 1001

CMD ["java", "-Dserver.port=7890", "-jar", "main.jar"]
