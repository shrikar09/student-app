# Build stage
FROM maven:3.9.6-eclipse-temurin-17 AS builder
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:17-jre
WORKDIR /app

COPY --from=builder /app/target/student-app.jar app.jar

EXPOSE 8080


ENTRYPOINT ["java", "-jar", "app.jar"]







# ---------- Build stage ----------
#FROM maven:3.9.6-eclipse-temurin-17 AS builder

#WORKDIR /app

# Copy pom first (better cache, but still safe)
#COPY pom.xml .
#RUN mvn dependency:resolve

# Copy source code
#COPY src ./src

# Build fat jar
#RUN mvn clean package -DskipTests

# ---------- Runtime stage ----------
#FROM eclipse-temurin:17-jre

#WORKDIR /app

# Copy EXACT jar name (NO wildcard)
#COPY --from=builder /app/target/student-app.jar app.jar

#EXPOSE 8080
