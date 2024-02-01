### In general
I don't have time for more specific instructions to guide you through the entire migration process
But here are some general steps:
- create your own filebase project and admin accounts
- this project is already setup to connect to my firebase project in google cloud, therefore you need to reissue the filebase init command under the working directory
- once your firebase project is created in google cloud, copy the api keys and other settings, something like this
`apiKey: "xxxx",
  authDomain: "centerobackend.firebaseapp.com",
  projectId: "centerobackend",
  storageBucket: "centerobackend.appspot.com",
  messagingSenderId: "780428703318",
  appId: "1:780428703318:web:670d5ac13609f2e9fb6df7",
  measurementId: "G-VDDP4KG3DZ",`
to /lib/firebase_options.dart(create yourself and put it under variable "web") /web/firebase-messaging-sw.js(needs to create your self) /functions/src/firebase_config.ts