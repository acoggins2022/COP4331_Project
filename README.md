# Java Daily Planner Application

**Portfolio Case Study:** [Java Daily Planner](https://acoggins2022.github.io/project-planner.html) | **Portfolio:** [https://acoggins2022.github.io](https://acoggins2022.github.io)

## Description

A personal desktop planner application built with **Java 21**, **Swing GUI**, and **Apache Maven** for creating and tracking personalized events. The planner automatically identifies the current day, week, and month from the user's machine and displays the related events in the interface. Events support customizable metadata (title, date, time, priority, status, and description), and users can switch between daily, weekly, and monthly views.

## Basic Functionality

* Create user account and log in with unique username validation
* Create, view, and delete planner events
* Switch between multiple calendar views:
  * Day view
  * Week view
  * Month view
* Check for scheduling conflicts across events
* View detailed event information
* Manage account credentials and delete user accounts
* Persist user accounts and events locally via Java Serialization

## Architecture & Technologies

* **Language & Build:** Java 21, Apache Maven (`pom.xml`)
* **UI Toolkit:** Java Swing
* **Design Patterns:**
  * **Strategy** (`cop4331.CalendarStrategy`) for interchangeable daily, weekly, and monthly views
  * **Composite** (`cop4331.EventComposite`) for event modeling and conflict detection
  * **Decorator** (`cop4331.CurrentDateDecorator`) for current day and week date tracking
* **Persistence:** Java Serialization (`ObjectOutputStream` / `ObjectInputStream`)

## Prerequisites

* **Java Development Kit (JDK) 21** or newer
* **Apache Maven 3.x**

## How to Build & Run

### Command Line (Maven)

```bash
git clone https://github.com/acoggins2022/COP4331_Project.git
cd COP4331_Project
mvn clean package
java -jar target/Project_COP4331-1.0-SNAPSHOT.jar
```

### IDE (NetBeans / IntelliJ IDEA / Eclipse)

1. Clone the repository and open it as a Maven project in your IDE.
2. Run **Clean and Build** (or `mvn clean package`).
3. Execute the generated JAR inside `target/` (`Project_COP4331-1.0-SNAPSHOT.jar`).

## Project Documentation

* [Application Requirements (PDF)](./docs/Application%20Requirements.pdf)
* [Design Specification (PDF)](./docs/Design%20Specification.pdf)
* [Final Report (PDF)](./docs/Final%20Report.pdf)
