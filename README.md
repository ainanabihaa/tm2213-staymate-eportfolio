# 📱 TM2213 — StayMate e-Portfolio

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=github&logoColor=white)

## 🌐 Live e-Portfolio

**[Visit My e-Portfolio](https://ainanabihaa.github.io/tm2213-staymate-eportfolio/)**

## 📖 Overview

A personal academic e-Portfolio developed for **TM2213 Mobile Application Programming** at Universiti Kebangsaan Malaysia (UKM).

This portfolio documents my learning journey in Android application development through five laboratory activities, two application development projects, video self-reports, technical skills, and personal reflections.

It showcases **StayMate**, a student-focused rental discovery and housing management application aligned with **SDG 11: Sustainable Cities and Communities**.

The portfolio demonstrates the progression from fundamental Android development concepts to a cloud-integrated mobile application with persistent data storage, user authentication, location-aware features, and real-time communication.

## ✨ Portfolio Content

| Section | Description |
|---|---|
| Home | Personal introduction and featured project |
| Labs | Five laboratory activities, video self-reports, and reflections |
| Projects | Project 1 and Project 2 documentation, demonstrations, and application screenshots |
| Reflection | Personal learning journey, development challenges, and SDG impact |
| Skills | Technical skills, technologies, and development tools |
| Resources | Official documentation, learning materials, and AI acknowledgement |

## 📚 Laboratory Activities

| Lab | Topic |
|---|---|
| Lab 1 | UI Development |
| Lab 2 | Interaction |
| Lab 3 | Material Design |
| Lab 4 | Navigation |
| Lab 5 | Room Database |

Each laboratory activity includes a description, video self-report, and personal reflection documenting the knowledge and skills gained.

## 📱 StayMate Application

**StayMate — Find a place. Feel at home.**

StayMate is an Android mobile application designed to help university students, particularly students around UKM, discover suitable rental accommodation and manage shared living arrangements.

The application was developed progressively through two projects, demonstrating the transition from a functional mobile application prototype to a connected, cloud-integrated application.

### Project 1 — Student Rental Discovery and Housing Management

Project 1 builds upon Lab 4 by extending navigation, user interface development, and application state management into a functional mobile application.

**Key Features:**

- Browse student rental listings
- View rental prices, locations, and property details
- Check room availability and occupancy
- Save preferred rental listings to a wishlist
- Create and manage rental listings
- Manage tenants and shared living arrangements
- Access MyStay information
- Simulated messaging and automated chat responses
- Navigate between multiple application screens

**Technologies:**

Kotlin, Jetpack Compose, Material 3, Navigation Compose, ViewModel, and Android Studio.

**Project Links:**

- [GitHub Repository](https://github.com/ainanabihaa/A212411_NurAinaNabiha_Norizal_Project1)
- [Video Self-Report (VSR)](https://youtu.be/w97rat79MYc)

### Project 2 — Cloud-Integrated Student Rental Application

Project 2 extends StayMate by integrating persistent local storage, cloud-based services, user authentication, and location-aware functionality.

Building upon Lab 5 and Project 1, the application integrates Room Database and Firebase services to support more realistic rental management and communication between users.

**Key Features:**

- User registration and authentication
- Google Sign-In integration
- Cloud-based rental listings
- Create and manage rental listings
- Dynamic distance detection to UKM campuses
- Location services and map integration
- Real-time messaging between users
- Persistent local data storage

**Technologies:**

Kotlin, Jetpack Compose, Material 3, Navigation Compose, ViewModel, Room Database, Firebase Authentication, Cloud Firestore, Google Sign-In, Location Services, and Android Studio.

**Project Links:**

- [GitHub Repository](https://github.com/ainanabihaa/A212411_NurAinaNabiha_Norizal_Project2)
- [Video Self-Report (VSR)](https://youtu.be/ozA_kT_xCTE)

## 📈 Application Development Progression

| Component | Project 1 | Project 2 |
|---|---|---|
| Authentication | Demo account | Firebase Authentication and Google Sign-In |
| Data Storage | In-memory application data | Room Database and Cloud Firestore |
| Rental Listings | Local application data | Cloud-based rental listings |
| Messaging | Simulated messaging | Real-time messaging |
| Location | Predefined rental distances | Dynamic distance detection |
| Map Integration | Not implemented | Integrated map functionality |
| User Interface | Initial functional interface | Enhanced application interface |

Both versions of StayMate are documented separately in the e-Portfolio, including their respective application screenshots, video demonstrations, project reflections, and GitHub repositories.

## 🎨 Website Features

- Responsive design for desktop and mobile devices
- Sticky navigation with smooth scrolling
- Embedded YouTube video demonstrations
- Separate interactive screenshot galleries for Project 1 and Project 2
- Horizontal screenshot scrolling with navigation controls
- Screenshot enlargement through a lightbox viewer
- GitHub repository links
- Accessible navigation and reduced-motion support

## 🛠️ Technology Stack

### e-Portfolio Development

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Styling, responsive layouts, and animations |
| JavaScript | Navigation, video embedding, and interactive features |
| Google Fonts | Website typography |
| GitHub Pages | Website hosting and deployment |
| YouTube | Video demonstration hosting |

### Android Application Development

| Technology | Purpose |
|---|---|
| Kotlin | Android application programming |
| Jetpack Compose | Declarative user interface development |
| Material 3 | Application design system |
| Navigation Compose | Navigation between application screens |
| ViewModel | Application state management |
| Room Database | Persistent local data storage |
| SQLite | Local relational database |
| Firebase Authentication | User authentication |
| Google Sign-In | Google account authentication |
| Cloud Firestore | Cloud data storage and real-time synchronisation |
| Location Services | Device location and distance detection |
| Map Integration | Location visualisation |
| Android Studio | Application development and testing |
| Git and GitHub | Version control and source code management |

## 📂 Project Structure

```text
tm2213-staymate-eportfolio/
├── index.html
├── images/
│   ├── home.png
│   ├── wishlist.png
│   ├── managed-listings.png
│   ├── my-stay.png
│   ├── profile.png
│   ├── messages.png
│   ├── rental-details.png
│   ├── add-listing.png
│   ├── automated-chat.png
│   │
│   └── project2/
│       ├── home.png
│       ├── login.png
│       ├── rental-details.png
│       ├── map.png
│       ├── wishlist.png
│       ├── managed-listings.png
│       ├── add-listing.png
│       ├── messages.png
│       ├── chat.png
│       ├── my-stay.png
│       └── profile.png
│
└── README.md
```

The website uses a single-file HTML architecture with embedded CSS and JavaScript.

Project 1 screenshots are stored in the `images/` directory, while Project 2 screenshots are stored separately in the `images/project2/` directory to preserve the visual documentation of both application versions.

## 🚀 How to Run Locally

No additional dependencies, frameworks, or build tools are required.

### Option 1 — Open Directly in a Browser

1. Download or clone this repository.
2. Open the project folder.
3. Double-click `index.html`.
4. The website will open in your default browser.

### Option 2 — Using Visual Studio Code

1. Open the project folder in Visual Studio Code.
2. Install the **Live Server** extension.
3. Right-click `index.html`.
4. Select **Open with Live Server**.
5. The website will open automatically in your browser.

### Option 3 — Using GitHub Codespaces

1. Open this repository on GitHub.
2. Click **Code → Codespaces → Create codespace on main**.
3. Open the terminal and run:

   ```bash
   python3 -m http.server 8000
   ```

4. Open the **Ports** tab.
5. Open the forwarded port `8000` in your browser.

An internet connection is required to load external fonts and YouTube video demonstrations. Using a local HTTP server is recommended for testing embedded videos.

## 🌐 Deployment

This website is hosted using **GitHub Pages**.

Deployment configuration:

- Source: Deploy from a branch
- Branch: `main`
- Folder: `/ (root)`

Changes pushed to the main branch will be deployed automatically through GitHub Pages.

**Live Website:**

https://ainanabihaa.github.io/tm2213-staymate-eportfolio/

## 📝 Updating the Portfolio

To update video demonstrations or GitHub repository links, locate the `portfolioConfig` object in `index.html` and modify the corresponding URLs.

Application screenshots can be updated in their respective image directories while maintaining the correct filenames.

After making changes, commit and push the updated files:

```bash
git add .
git commit -m "Update e-Portfolio content"
git push origin main
```

## 🌍 Sustainable Development Goal

![SDG 11](https://img.shields.io/badge/SDG_11-Sustainable_Cities_and_Communities-F99D26?style=for-the-badge)

StayMate supports **SDG 11: Sustainable Cities and Communities** by improving access to student rental accommodation information and promoting more accessible and inclusive housing opportunities.

Through centralised rental information, room availability details, location-aware features, and communication between users, StayMate supports informed housing decisions and addresses practical accommodation challenges faced by university students.

## 📖 Learning Outcomes

Throughout this course, I gained practical experience in:

- Android user interface design and development
- User interaction and application state management
- Navigation and application architecture
- Local database management and persistent storage
- Firebase authentication and cloud integration
- API integration and location-aware application development
- Real-time data management and communication
- Application debugging and systematic testing
- Version control and technical documentation

The development of StayMate through Project 1 and Project 2 strengthened my understanding of how mobile application components work together to deliver practical and meaningful software solutions.

## 🤖 AI Acknowledgement

AI-assisted tools were used to support learning, concept clarification, debugging, documentation, and website development.

All submitted work was reviewed and adapted to ensure that it reflects my understanding and the requirements of the course.

## 👩‍💻 Author

**Nur Aina Nabiha binti Muhd Hisham**

- Matric Number: A212411
- Programme: Computer Science (Software Technology)
- Course: TM2213 Mobile Application Programming
- Instructor: Dr Norizal
- University: Universiti Kebangsaan Malaysia (UKM)
- GitHub: [ainanabihaa](https://github.com/ainanabihaa)

---

<p align="center">
  <b>Learning through building.</b>
  <br><br>
  TM2213 Mobile Application Programming
  <br>
  Universiti Kebangsaan Malaysia (UKM)
  <br><br>
  © 2026 Nur Aina Nabiha
</p>