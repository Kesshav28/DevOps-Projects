FROM eclipse-temurin:8-jre

WORKDIR /app

COPY target/demo-workshop-2.1.2.jar sample_app.jar

EXPOSE 8000

ENTRYPOINT ["java", "-jar", "sample_app.jar"]
