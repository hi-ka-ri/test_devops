
# GIAI DOAN 1: BUILD
FROM gradle:8.10.2-jdk17 AS builder

WORKDIR /workspace

# Copy source code
COPY . .

# Cap quyen chay Gradle Wrapper
RUN chmod +x gradlew

# Build file JAR
RUN ./gradlew clean bootJar --no-daemon

# GIAI DOAN 2: RUNTIME
FROM eclipse-temurin:17-jre-jammy

WORKDIR /app

# Tao user thuong
RUN useradd --system --uid 10001 --create-home appuser

# Chi copy file JAR tu builder
COPY --from=builder /workspace/build/libs/*.jar app.jar

# Chuyen quyen so huu cho user thuong
RUN chown appuser:appuser /app/app.jar

# Chay bang user khong phai root
USER appuser

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
