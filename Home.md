Overview
4 min
[Open in GitHub](https://github.com/project-marimo/marimo/tree/master/)
Introduction
Welcome to the marimo project! marimo is a comprehensive vehicle management application designed to empower drivers with tools for vehicle diagnostics, maintenance, and cost optimization. By leveraging OBD2 data, AI-powered analysis, and user-friendly features, marimo helps you keep your car running smoothly while saving time and money.

Description
This repository contains the source code for marimo, a mobile application that provides a range of features for vehicle management:

OBD2 Data Analysis: Retrieves and analyzes diagnostic trouble codes (DTCs) from your vehicle's OBD2 port, providing insights into potential issues and recommended solutions.
AI-Powered Tire Wear Analysis: Uses a custom-built AI model to analyze tire images and predict wear levels, helping you determine when it's time for a replacement.
Fuel Efficiency Optimization: Recommends optimal gas stations based on your location, fuel prices, and credit card rewards, maximizing your savings at the pump.
Mileage Tracking and Insurance Optimization: Tracks your mileage and provides insights into optimizing your insurance premiums based on mileage-based discounts.
Expense Tracking: A built-in expense tracker to log and categorize vehicle-related expenses.
AI Vehicle Expert: An on-device AI assistant to answer your vehicle-related questions.
Architecture
The marimo application follows a modular architecture, comprising the following key components:

marimo_client (Flutter Frontend): The Flutter-based mobile application provides the user interface and handles user interactions.
lib/main.dart: The entry point of the Flutter application, responsible for initializing providers, setting up routing, and rendering the main UI.
lib/screens: Contains various screens of the application, such as HomeScreen, MapScreen, SignInScreen, etc.
lib/providers: Manages the application's state and data, including authentication, car information, map data, and OBD2 data.
lib/models: Defines the data structures used throughout the application.
lib/services: Contains services for interacting with external APIs and data sources.
marimo-server (Spring Boot Backend): The Java-based backend handles data storage, API endpoints, and business logic.
Built with Spring Boot, Spring Security, and Spring Data JPA.
Utilizes MySQL for persistent data storage and Redis for caching.
Exposes RESTful APIs for the mobile application to consume.
AI Models: Custom-built AI models for tire wear analysis and vehicle diagnostics.
MobileNetV2-based model for tire wear analysis, optimized for on-device inference.
ChatGPT 4o model for vehicle state code analysis.
Infrastructure: The application is deployed on AWS, utilizing EC2 instances, RDS for MySQL, and other AWS services.
Jenkins is used for continuous integration and continuous deployment (CI/CD).
Docker is used for containerization.
Nginx is used as a reverse proxy and load balancer.
Usage Instructions
To get started with the marimo project, follow these steps:

Set up the backend (marimo-server):
Ensure you have Java 21, MySQL 8.0.40, and Redis 7.0 installed.
Configure the database connection settings in the application.properties file.
Build the project using Gradle: ./gradlew build.
Run the application: java -jar build/libs/marimo-server.jar.
Set up the frontend (marimo_client):
Ensure you have Flutter v3.29.0 and Dart v3.7.0 installed.
Install the required dependencies: flutter pub get.
Configure the environment variables in the .env file, including API keys for Kakao and Naver Maps.
Run the application: flutter run.
Configure the AI models:
Download the pre-trained AI models for tire wear analysis.
Integrate the models into the Flutter application using TensorFlow Lite or a similar framework.
Deploy the application:
Build Docker images for the backend and frontend.
Deploy the images to AWS EC2 instances.
Configure Nginx as a reverse proxy and load balancer.