# 🇮🇳 MoodTravel India

**AI-powered travel planner for Indian destinations based on mood, style, budget and duration.**

---

## ✨ Features

- 🔐 **User Authentication** – Register, login, logout with BCrypt password encryption
- 😊 **Mood-Based Discovery** – 6 moods: Relaxed, Adventure, Romantic, Nature, Culture, Party
- 🗺️ **20+ Indian Destinations** – From Ladakh to Kerala, Goa to Ziro Valley
- ✈️ **AI Trip Planner** – Day-by-day itineraries with budget customisation
- 💎 **Hidden Gems** – 5 underrated destinations: Ziro Valley, Tirthan Valley, Chopta, Majuli, Gokarna
- 📊 **User Dashboard** – Save, view and manage planned trips
- 🎨 **Stunning UI** – Glassmorphism cards, TailwindCSS, responsive design

---

## 🚀 Quick Start

### Prerequisites
- Java 17+
- Maven 3.8+

### Run the Application

```bash
cd moodtravel-india
mvn spring-boot:run
```

Then open: **http://localhost:8080**

### Demo Credentials
```
Email:    demo@moodtravel.in
Password: demo123
```

---

## 🗄️ Database

Uses **H2 in-memory** database by default (no setup required).

H2 Console: http://localhost:8080/h2-console  
JDBC URL: `jdbc:h2:mem:moodtraveldb`  
Username: `sa` | Password: *(empty)*

### Switch to MySQL (Production)

In `application.properties`:
1. Comment out the H2 section
2. Uncomment the MySQL section
3. Update `spring.datasource.url`, `username`, `password`
4. Change dialect to `org.hibernate.dialect.MySQL8Dialect`
5. Add MySQL dependency in `pom.xml`

---

## 📁 Project Structure

```
src/main/java/com/moodtravel/
├── MoodTravelApplication.java      ← Entry point
├── config/
│   ├── SecurityConfig.java         ← Spring Security config
│   └── DataInitializer.java        ← Demo data seeder
├── controller/
│   ├── AuthController.java         ← Login & registration
│   ├── HomeController.java         ← Home, destinations, hidden gems
│   ├── PlannerController.java      ← Trip planner + itinerary gen
│   └── DashboardController.java    ← User dashboard
├── service/
│   ├── UserService.java            ← User registration logic
│   ├── CustomUserDetailsService.java ← Spring Security integration
│   ├── DestinationService.java     ← 20+ India destinations catalogue
│   └── TripService.java            ← Itinerary generation + trip CRUD
├── repository/
│   ├── UserRepository.java         ← JPA user queries
│   └── TripRepository.java         ← JPA trip queries
└── model/
    ├── User.java                   ← User entity
    ├── Trip.java                   ← Trip entity
    └── Destination.java            ← Destination model (in-memory)

src/main/resources/
├── templates/
│   ├── login.html                  ← Login page (glassmorphism)
│   ├── register.html               ← Registration page
│   ├── index.html                  ← Home page
│   ├── destinations.html           ← Destination explorer
│   ├── planner.html                ← Trip planner
│   ├── dashboard.html              ← User dashboard
│   └── hidden-gems.html            ← Hidden gems page
└── application.properties          ← App configuration
```

---

## 🌍 All Indian Destinations

| Destination | State | Moods |
|---|---|---|
| Manali | Himachal Pradesh | Adventure, Nature, Relaxed |
| Leh Ladakh | Ladakh | Adventure, Culture, Nature |
| Rishikesh | Uttarakhand | Adventure, Relaxed, Nature |
| Goa | Goa | Party, Relaxed, Romantic |
| Jaipur | Rajasthan | Culture, Romantic, Adventure |
| Udaipur | Rajasthan | Romantic, Culture, Relaxed |
| Jaisalmer | Rajasthan | Adventure, Culture, Romantic |
| Kerala Backwaters | Kerala | Relaxed, Romantic, Nature |
| Darjeeling | West Bengal | Nature, Relaxed, Culture |
| Shimla | Himachal Pradesh | Relaxed, Romantic, Nature |
| Spiti Valley | Himachal Pradesh | Adventure, Nature, Culture |
| Coorg | Karnataka | Nature, Relaxed, Romantic |
| Munnar | Kerala | Relaxed, Nature, Romantic |
| Hampi | Karnataka | Culture, Adventure, Nature |
| Andaman & Nicobar | A&N Islands | Romantic, Adventure, Nature |
| 💎 Gokarna | Karnataka | Relaxed, Party, Adventure |
| 💎 Tirthan Valley | Himachal Pradesh | Nature, Relaxed, Adventure |
| 💎 Ziro Valley | Arunachal Pradesh | Culture, Nature, Adventure |
| 💎 Majuli Island | Assam | Culture, Nature, Relaxed |
| 💎 Chopta | Uttarakhand | Nature, Adventure, Relaxed |

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Backend | Java 17, Spring Boot 3.2 |
| Frontend | HTML, TailwindCSS, JavaScript |
| Templates | Thymeleaf |
| Security | Spring Security 6 + BCrypt |
| Database | H2 (dev) / MySQL (prod) |
| ORM | Spring Data JPA / Hibernate |
| Build | Maven |

---

*All destinations are 100% within India. 🇮🇳*
