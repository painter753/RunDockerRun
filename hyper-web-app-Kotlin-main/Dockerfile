FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY ["gradlew", "build.gradle", "settings.gradle", "./"]
COPY gradle ./gradle
COPY src ./src
RUN chmod +x ./gradlew
RUN ./gradlew bootJar --no-daemon


FROM eclipse-temurin:21-jre AS run
WORKDIR /app
COPY --from=build ./app/build/libs/hyper-web-app-0.0.1-SNAPSHOT.jar ./app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]