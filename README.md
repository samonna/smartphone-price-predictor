# Smartphone Price Predictor

A Firebase-backed web application for collecting smartphone specifications, running TensorFlow.js linear regression to predict prices, and visualizing results interactively. Includes a companion Android app for data entry.

## Features

- Collect smartphone records (price, display size, memory, resolution, condition) via an Android app
- Store all records in Firebase Realtime Database
- Train a TensorFlow.js regression model in the browser and plot predictions
- Single-price prediction: enter a price and get a predicted feature value with chart
- Training loss visualization: plot MSE loss over configurable epochs
- Password-protected dashboard with system reset capability
- Browse raw database records in the browser

## Technologies Used

- HTML / CSS / JavaScript
- Bootstrap 5
- Firebase Realtime Database (web SDK v8)
- TensorFlow.js + tfvis
- Android (Java / XML)

## Project Structure

| File or Folder | Purpose |
| --- | --- |
| `index.html` | Main dashboard (login + navigation) |
| `all-predictions.html` | Train model on all records and plot prediction line |
| `single-prediction.html` | Predict a feature value from a single price input |
| `show-loss.html` | Plot training loss (MSE) over epochs |
| `check-db.html` | Browse Firebase database records as JSON |
| `firebase-config.example.js` | Example Firebase config template |
| `android-src/` | Android Java/XML source for the data-entry app |
| `firebase/` | Firebase demo/reference file |

## Setup

1. Create a Firebase project with Realtime Database enabled.
2. Copy `firebase-config.example.js` to `firebase-config.js`.
3. Replace the placeholder values in `firebase-config.js` with your Firebase project settings.
4. Set `SYSTEM_PASSWORD` in `firebase-config.js` to a private password of your choice.
5. Open the HTML files in a browser or serve the folder from a static web server.

### Android App Setup

1. Open the `android-src/` files in Android Studio as a new project.
2. Replace the Firebase database URL in `MainActivity.java` and `ViewDataActivity.java` with your own project URL.
3. Update the package name in `build.gradle`, `AndroidManifest.xml`, and all Java files to match your app ID.
4. Add your `google-services.json` from the Firebase console to the app module.

## Security Notes

`firebase-config.js` is excluded by `.gitignore`. Firebase web API keys are not server secrets, but project-specific config and passwords should be kept out of public commits. Use Firebase security rules to restrict database reads and writes.
