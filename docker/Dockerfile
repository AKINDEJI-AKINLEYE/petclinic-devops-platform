FROM eclipse-temurin:21-jre

WORKDIR /app

COPY application/spring-petclinic/target/spring-petclinic-4.0.0-SNAPSHOT.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]