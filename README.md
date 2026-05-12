# Real-time GPS Tracking System

This project provides a basic real-time GPS tracking system with two main components:

1.  **Tracker Side (Mobile Web):** A simple web interface for capturing and sending real-time GPS coordinates.
2.  **Viewer Side (Web Dashboard):** A dashboard to display the live position of a tracked device on a Google Map.

## Technical Stack

-   **Frontend:** HTML5, CSS3, JavaScript
-   **Backend/Database:** Firebase Realtime Database
-   **Mapping:** Google Maps API
-   **Hosting (Frontend):** Netlify or GitHub Pages

## Project Structure

```
.gitignore
firebase-config.js
README.md
tracker/
    index.html
viewer/
    index.html
```

## Setup Instructions

Follow these steps to get your GPS tracking system up and running.

### 1. Firebase Project Setup

1.  **Create a Firebase Project:**
    *   Go to the [Firebase Console](https://console.firebase.google.com/) and create a new project.
2.  **Add a Web App:**
    *   In your Firebase project, click on the "Web" icon (`</>`) to add a web app.
    *   Register your app and copy the `firebaseConfig` object.
3.  **Enable Realtime Database:**
    *   In the Firebase Console, navigate to "Develop" > "Database".
    *   Choose "Realtime Database" and click "Create database".
    *   Start in `test mode` for quick setup (you can change rules later for production).
4.  **Update `firebase-config.js`:**
    *   Open the `firebase-config.js` file in the project root.
    *   Replace the placeholder values with your copied `firebaseConfig` object.

    ```javascript
    // firebase-config.js
    const firebaseConfig = {
      apiKey: "YOUR_API_KEY",
      authDomain: "YOUR_AUTH_DOMAIN",
      projectId: "YOUR_PROJECT_ID",
      storageBucket: "YOUR_STORAGE_BUCKET",
      messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
      appId: "YOUR_APP_ID",
      measurementId: "YOUR_MEASUREMENT_ID"
    };

    // Initialize Firebase (uncomment these lines)
    const app = firebase.initializeApp(firebaseConfig);
    const database = firebase.database();
    ```

### 2. Google Maps API Key

1.  **Get an API Key:**
    *   Go to the [Google Cloud Console](https://console.cloud.google.com/)
    *   Create a new project or select an existing one.
    *   Navigate to "APIs & Services" > "Credentials".
    *   Click "Create Credentials" > "API Key".
    *   **Restrict your API Key:** It is highly recommended to restrict your API key to prevent unauthorized usage. Add HTTP referer restrictions (`*.yourdomain.com/*` or `*` for local testing) and restrict it to only the "Maps JavaScript API".
2.  **Update `viewer/index.html`:**
    *   Open `viewer/index.html`.
    *   Find the Google Maps API script tag and replace `YOUR_GOOGLE_MAPS_API_KEY` with your actual API key.

    ```html
    <script async defer
        src="https://maps.googleapis.com/maps/api/js?key=YOUR_GOOGLE_MAPS_API_KEY&callback=initMap">
    </script>
    ```

### 3. Deployment (Netlify / GitHub Pages)

#### Netlify

1.  **Connect to Git:** Sign up/log in to [Netlify](https://www.netlify.com/) and connect your Git repository (GitHub, GitLab, Bitbucket).
2.  **Deploy Site:** Choose your repository and configure build settings:
    *   **Build command:** Leave empty
    *   **Publish directory:** `./` (or the folder containing your `index.html` files if you structure differently)
3.  **Deploy:** Click "Deploy site". Netlify will automatically deploy your frontend.

#### GitHub Pages

1.  **Create a Repository:** Push your project to a new GitHub repository.
2.  **Enable GitHub Pages:**
    *   Go to your repository settings on GitHub.
    *   Navigate to "Pages" in the left sidebar.
    *   Under "Source", select the `main` (or `master`) branch and choose the `/ (root)` folder.
    *   Click "Save". Your site will be deployed to `https://<your-username>.github.io/<your-repo-name>/`.

## Usage

1.  **Open `tracker/index.html` on a mobile device** (or use browser developer tools to simulate geolocation). Click "Start Tracking" to begin sending your location to Firebase.
2.  **Open `viewer/index.html` on a desktop browser.** Enter the Tracking ID displayed on the tracker app and click "View Live" to see the real-time position on the map.

## Privacy Considerations

-   Location data is stored in Firebase under a unique ID. Only those with the ID can view the location.
-   Tracking only occurs when the "Start Tracking" button is active on the mobile device.
-   Users will be prompted by their browser to grant location permissions.
