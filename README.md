# 🚀 Simple Java Docker App

This is a beginner-friendly project demonstrating how to run a simple Java application using Docker.

---

## 📌 Project Overview

This project contains a basic Java program that prints the current date and time. The application is containerized using Docker to demonstrate how to build and run Java applications inside containers.

---

## 🛠️ Technologies Used

* Java (JDK 17)
* Docker
* Git & GitHub

---

## 📂 Project Structure

```
simple-java-docker/
│── Dockerfile
│── src/
│   └── Main.java
```

---

## 🧾 Java Code

```java
import java.util.Date;

public class Main {
    public static void main(String[] args) {
        Date currentDate = new Date();
        System.out.println("Hello, Docker! Current date: " + currentDate);
    }
}
```

---

## 🐳 Dockerfile

```dockerfile
FROM eclipse-temurin:17-jdk-alpine

WORKDIR /app

COPY src/Main.java /app/Main.java

RUN javac Main.java

CMD ["java", "-cp", "/app", "Main"]
```

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository

```
git clone https://github.com/your-username/simple-java-app.git
cd simple-java-app/simple-java-docker
```

---

### 2️⃣ Build Docker Image

```
docker build -t java-app .
```

---

### 3️⃣ Run Docker Container

```
docker run java-app
```

---

## 🎯 Expected Output

```
Hello, Docker! Current date: Thu Mar 27 ...
```

---

## ❗ Common Issues

* Make sure Docker Desktop is running
* Ensure correct file naming (`Main.java`)
* Check correct folder before running `docker build`

---

## 📚 Learning Outcome

* Basics of Dockerfile
* Building Docker images
* Running containers
* Containerizing a Java application

---

## 🔥 Future Improvements

* Convert project to JAR-based execution
* Use multi-stage Docker builds
* Add Docker Compose support

---

## 🙌 Author

**Nagesh Jaybhaye**

---

⭐ If you like this project, give it a star on GitHub!
