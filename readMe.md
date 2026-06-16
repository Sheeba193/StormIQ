# StormIQ

StormIQ is a hyper-local flood prediction, prevention, and community alert platform designed to help communities anticipate, respond to, and reduce the impact of flooding before disaster strikes.

---

## Problem Statement

Flooding is one of the most devastating climate-related challenges affecting urban and rural communities, especially during heavy rainfall seasons.

In cities like Nairobi, areas such as Mathare, Mukuru kwa Njenga, and parts of Westlands frequently experience severe flooding. These events often lead to:

* Loss of lives
* Displacement of families
* Destruction of homes and businesses
* Transport disruption
* Delayed or ineffective warnings

Most existing systems provide broad, delayed, or non-localized alerts, leaving communities unprepared when disaster strikes.

---

## Our Solution

StormIQ bridges this gap by delivering hyper-local flood intelligence that empowers communities with timely, actionable information.

Instead of generic weather updates, StormIQ focuses on neighborhood-level predictions, prevention, and real-time reporting.

---

## Key Features

### Hyper-Local Flood Prediction

Provides flood risk analysis at the neighborhood and estate level using:

* Weather forecasts
* Historical flood data
* Location-based risk modeling

---

### Real-Time Alerts (App + SMS)

* Instant flood warnings
* SMS notifications for low-connectivity users
* Location-specific alerts

---

### Prevention Insights

StormIQ focuses on reducing flood risks before they happen:

* Reporting blocked drainage systems
* Community clean-up recommendations
* Flood risk reduction tips

---

### Community Reporting

Users can:

* Upload photos of flooded areas
* Report blocked drains
* Share real-time local updates

This creates a crowdsourced flood intelligence network.

---

### Safety Guidance

During flood events, users receive:

* Road safety alerts
* Suggested alternative routes
* Risk avoidance guidance

---

## Impact

StormIQ shifts communities from:
Reactive disaster response → Proactive flood prevention

It helps:

* Save lives
* Reduce property damage
* Improve emergency response
* Strengthen climate resilience

---

## Tech Stack

* Frontend: React / React Native / HTML, CSS, JavaScript
* Backend: Java (Spring Boot)
* Database: PostgreSQL / MySQL / Firebase (optional depending on implementation)
* APIs: Weather APIs, Location services
* Notifications: SMS Gateway (Africa’s Talking / Twilio)

---
## System Architecture

<img width="1536" height="1024" alt="StormIQ system architecture overview" src="https://github.com/user-attachments/assets/83b71757-5693-4f99-bbca-6a20530b99ab" />

---

## Project Structure

A full-stack structure:

```
StormIQ/
│
├── frontend/                      # Web or mobile frontend
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── assets/
│   │   ├── utils/
│   │   └── App.js / App.tsx
│   └── package.json
│
├── backend/                       # Java Spring Boot backend
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/stormiQ/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── model/
│   │   │   │   └── config/
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       └── static/
│   │   └── test/
│   └── pom.xml
│
├── docs/                          # Documentation and diagrams
│   ├── architecture.md
│   ├── api-spec.md
│   └── wireframes/
│
├── database/                      # DB scripts or migrations
│   ├── schema.sql
│   └── seed.sql
│
├── README.md
└── LICENSE
```

---

## Team

* Bathsheba Kerubo – Team Lead & UI/UX Designer
* Brian Wagura – Backend Developer (Java)
* Margaret Faith – Frontend Developer

---

## Vision

To build smarter, safer, and more resilient communities by making flood prediction and prevention accessible to everyone, especially in high-risk, underserved areas.

---

## Future Improvements

* AI-powered flood prediction models
* Government dashboard integration
* Offline-first mobile features
* Expanded regional coverage
* Community gamification for reporting

---

## Demo

Live App: [Insert link here]
Demo Video: [Insert link here]

---

## Contribution

Contributions are welcome. Feel free to fork the repository, open issues, or suggest improvements.

---

## License

This project is open-source and available under the MIT License.

---

