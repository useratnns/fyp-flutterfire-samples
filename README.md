![](screenshots/flutterfire-samples-repo-cover.png)

This repo is created to contain various sample apps demonstrating the integration of **Firebase** with **Flutter**. The final goal is to create something like the [Flutter Gallery](https://github.com/useratnns/gallery) app, but for Firebase.

> **NOTE:** This entire repo uses the latest **Flutter 3.3.4 stable** release, with **null safety** enabled, for creating the sample apps.

If you like the content of this repository, please don't forget to :star: this.

> :construction: . :red_circle: . The `main` branch is currently **WIP** for adding all types of Firebase samples in this repo. If you want to try out any sample checkout the following branches:

Currently the repo contains:

* [Firebase Authentication (email & password)](https://github.com/useratnns/flutterfire-samples/tree/email-password)
* [Firebase Authentication (using Google Sign-In)](https://github.com/useratnns/flutterfire-samples/tree/google-sign-in)
* [Cloud Firestore database (CRUD operations)](https://github.com/useratnns/flutterfire-samples/tree/crud-firestore)

## Contents

The aim of this repo is to include examples for:

- [ ] **Authentication**
  - [x] Email & password registration & login
  - [x] Login using various providers (Google, GitHub, Apple, etc.)*
  - [x] Phone OTP verification
  - [ ] Multi Factor Authentication (MFA)


- [ ] **Database**
  - [x] CRUD operations on Firebase Cloud Firestore
  - [ ] Storing & retrieving images/videos/files to/fro Cloud Storage
  - [ ] Using Realtime Database

- [ ] **Backend Actions**
  - [ ] Cloud Functions
  - [x] User Presence tracking
  - [ ] Push notifications using Firebase Cloud Messaging (FCM)

- [ ] **Machine Learning**
  - [ ] Test recognition
  - [ ] Face detection
  - [ ] Image recognition (more might be added here)

- [ ] **Other utilities**
  - [ ] Analytics/Crashlytics
  - [ ] Remote config
  - [ ] A/B testing
  - [ ] In-app messaging
  - [ ] Dynamic Linking
  - [ ] Firebase extensions (BETA)

> *Only Google Sign-In implemented currently.

## Plugins

For this project you have to add two plugins:

- [firebase_core](https://pub.dev/packages/firebase_core): Required for initializing Firebase and using any other Firebase plugins.
- [firebase_auth](https://pub.dev/packages/firebase_auth): For using Firebase Authentication service in Flutter.

The latest version of both these plugins support *null safety*.

## Usage

If you want to try out the this sample app, first you have to create and configure a Firebase project:

* Clone the project:
  
  ```bash
  https://github.com/useratnns/flutterfire-samples.git
  ```

  > If you want to contribute to this project, instead of the above command -- **fork** this project and then **clone** using:
  >
  > ```bash
  > https://github.com/<your-user-id>/flutterfire-samples.git
  > ```

* Create a new Firebase project from the [console](https://console.firebase.google.com/).

* Configure the Firebase for each platform.

* Run the app using the command:
  
  ```bash
  cd flutterfire-samples
  flutter run
  ```

## License

Copyright (c) 2022 Souvik Biswas

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

<br><hr>

## ðŸš€ FYP Collection | Open Source & Professional
**Repository #9 of 37**

This project is proudly part of my curated **Final Year Projects (FYP) Collection**. I have organized and open-sourced this collection to showcase professional-grade development, modern architectural implementations, and scalable solutions.

ðŸ”— **Repository Link:** [https://github.com/useratnns/fyp-flutterfire-samples](https://github.com/useratnns/fyp-flutterfire-samples)

---

### ðŸ‘¨â€ðŸ’» Developed By

<img src="./author_photo.jpg" alt="Muhammad Usman" width="150" style="border-radius:50%;">

### ðŸŒ Let's Connect (Contact Information)

Whether you need to integrate these links directly into your UI components or just want to connect, here are my official contacts:

``javascript
[
  { link: 'https://linkedin.com/in/musman100official', icon: '<i class="fab fa-linkedin-in"></i>' },
  { link: 'https://github.com/useratnns', icon: '<i class="devicon-github-original colored" style="filter: invert(1);"></i>' },
  { link: 'mailto:usmanboota.dev@gmail.com', icon: '<i class="fas fa-envelope"></i>' },
  { link: 'https://facebook.com/share/1E9deijpxL/', icon: '<i class="fab fa-facebook-f" style="color: #1877f2;"></i>' },
  { link: 'http://www.corecslab.com', icon: '<i class="fas fa-globe"></i>' },
  { link: 'https://instagram.com/callme_usman._', icon: '<i class="fab fa-instagram" style="color: #ec4899;"></i>' },
  { link: 'https://wa.me/923000437358', icon: '<i class="fab fa-whatsapp" style="color: #22c55e;"></i>' }
]
``
