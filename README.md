#  Dream Diary

Dream Diary is a cross-platform application built with Flutter that allows users to record, categorize, and deeply analyze their dream experiences. 

Whether it's a lucid dream, a nightmare, or an abstract fantasy, Dream Diary provides a secure and intuitive space to track your subconscious mind, complete with rich analytics and offline capabilities.

##  Features

* **Secure Authentication:** User registration and login powered by Firebase Authentication.
* **Dream Recording:** Capture detailed dream descriptions, set categories (e.g., Lucid, Nightmare, Abstract), log your emotional state, and add custom tags.
* **Smart Dashboard:** Browse your dream history with powerful filtering options (by date range, category, or emotional state).
* **Analytics & Statistics:** Visual insights into your dream patterns, including top categories, dream quality distribution, and average sleep duration metrics.
* **Offline Mode:** Drafts and dream entries are cached locally for offline access and seamlessly synced to the cloud once the connection is restored.
* **Export Functionality:** Easily export specific dream entries as local text files.
* **Adaptive UI:** Fully responsive Material Design with automatic Light and Dark mode support.

##  Tech Stack

* **Frontend:** [Flutter](https://flutter.dev/) & Dart
* **Backend as a Service (BaaS):** * **Firebase Auth** (User management)
  * **Firebase Firestore** (Cloud database for dream storage)
  * **Firebase Hosting** (Web application deployment)
* **CI/CD:** [Bitrise](https://bitrise.io/) (Automated testing, building, and deployment to Firebase)
* **Local Storage:** IndexedDB / Shared Preferences (for offline caching)

##  Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

* Install [Flutter SDK](https://docs.flutter.dev/get-started/install) (Version 3.0.0 or higher)
* Install Google Chrome (for web debugging)
* An active Firebase project with Auth and Firestore enabled.

### Installation

1. **Clone the repo**
   ```sh
   git clone [url]