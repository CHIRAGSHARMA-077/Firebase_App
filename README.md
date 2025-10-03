# Firebase RecyclerView App

This project demonstrates how to connect an Android app with **Firebase Realtime Database** and display the data using **RecyclerView** with **Data Binding**.

## Features
- Fetches user data from Firebase Realtime Database
- Displays the data in a **RecyclerView**
- Uses **Data Binding** to bind data directly to the UI
- Uses **CardView** for a clean UI design

## Project Structure

app/
├── java/
│ └── com.example.firebaseapp/
│ ├── MainActivity.java # Entry point, fetches data from Firebase
│ ├── MyAdapter.java # RecyclerView Adapter
│ ├── User.java # Model class (with Data Binding support)
│
├── res/
│ ├── layout/
│ │ ├── activity_main.xml # Contains RecyclerView
│ │ └── item_card.xml # Layout for individual items (CardView)
│ └── values/ # Colors, themes, strings

<img width="1366" height="768" alt="Image" src="https://github.com/user-attachments/assets/e87ff2d9-92b3-4aa0-9c28-19033b978203" />

## Firebase Database Structure
The app expects the following structure in your **Realtime Database**:
<img width="1366" height="768" alt="Image" src="https://github.com/user-attachments/assets/9e50c306-e4b4-451f-83cd-afe8f4bc12d5" />



How It Works

MainActivity:

Connects to Firebase Realtime Database

Listens for changes using ValueEventListener

Updates the users list and notifies the adapter

MyAdapter:

Binds each User object to the layout using Data Binding

Handles item view rendering with item_card.xml

User Class:

A simple model with three fields: username, phoneNumber, groupUser

Uses @Bindable for Data Binding updates

item_card.xml:

Displays each user’s details inside a CardView

<img width="413" height="589" alt="Image" src="https://github.com/user-attachments/assets/bc1cdf11-9c8a-4440-b6da-ba00489cadb7" />

Requirements

Android Studio

Firebase Realtime Database setup

Internet permission in AndroidManifest.xml:
<uses-permission android:name="android.permission.INTERNET"/>
Getting Started

Clone this repository

Connect your project to Firebase (Tools > Firebase > Realtime Database)

Update google-services.json in your app/ folder

Run the project on an emulator or device

Future Improvements

Add user authentication

Support adding new users from the app

Add search and filter functionality in RecyclerView



