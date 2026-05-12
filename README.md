# Confero  
### One Platform. Infinite Connections.

<p align="center">
  <img src="assets/images/icon.png" alt="Confero Logo" width="120"/>
</p>

<p align="center">
  A smart video conferencing and collaboration mobile application built using <b>React Native</b>, <b>Expo</b>, and <b>Jitsi Meet</b>.
</p>

---

## 📌 Overview

Confero is a cross-platform mobile application designed to provide seamless virtual communication and intelligent collaboration. The platform combines real-time video conferencing, attendance tracking, scheduling, collaboration tools, and AI-powered meeting summaries into a single unified application.

The project was developed as a mini project by students of the Department of Computer Science and Engineering, RGUKT Basar.

---

# ✨ Features

## 🎥 Real-Time Video Conferencing
- High-quality video and audio meetings using Jitsi Meet
- Create and join meetings instantly
- Unique Meeting ID generation
- Cross-platform support (Android & iOS)

## 📅 Meeting Management
- Schedule future meetings
- Meeting history tracking
- Manage participant lists
- Invite users using Meeting IDs

## 📊 Attendance Tracking
- Automatic attendance generation
- Join/leave time monitoring
- Participant statistics and session duration tracking

## 🤝 Collaboration Tools
- Screen sharing
- Whiteboard collaboration
- Polls and live interaction
- Chat support
- Tile view and fullscreen mode

## 🤖 AI-Powered MoM Generation
- Automatic Minutes of Meeting (MoM)
- AI-generated summaries using Claude API
- Discussion points and action item extraction

## ⚙️ Advanced Features
- Noise suppression
- Background selection
- Performance settings
- Secure meeting access

---

# 🛠️ Tech Stack

## Frontend
- React Native
- Expo SDK
- TypeScript
- React Navigation

## Video Conferencing
- Jitsi Meet SDK

## APIs & Services
- Claude API
- Expo Linking
- Expo Clipboard
- React Native Share API

## Development Tools
- VS Code
- Git & GitHub
- Expo CLI

---

# 📂 Project Structure

```bash
Confero/
│
├── App.tsx
├── types.tsx
│
├── navigation/
│   ├── index.tsx
│   └── meetingStore.ts
│
├── screens/
│   ├── HomeScreen.tsx
│   ├── MeetingRoomScreen.tsx
│   ├── JoinMeetingScreen.tsx
│   ├── VideoCallScreen.tsx
│   ├── MeetingSummaryScreen.tsx
│   ├── ScheduleScreen.tsx
│   └── MeetingHistoryScreen.tsx
│
├── components/
│   ├── MenuButton.tsx
│   ├── ContactsMenu.tsx
│   ├── SearchBar.tsx
│   └── CustomButton.tsx
│
├── constants/
│   ├── index.ts
│   ├── tempData.ts
│   └── Colors.ts
│
├── hooks/
│   └── useCachedResources.ts
│
└── assets/
    ├── fonts/
    └── images/
```

---

# 🚀 Installation

## Prerequisites

Make sure you have installed:

- Node.js
- Expo CLI
- Git
- Android Studio / Emulator (optional)

---

## Clone the Repository

```bash
git clone https://github.com/your-username/confero.git
cd confero
```

---

## Install Dependencies

```bash
npm install
```

or

```bash
yarn install
```

---

## Start the Application

```bash
npx expo start
```

---

# 📱 Running on Device

## Android

```bash
npx expo run:android
```

## iOS

```bash
npx expo run:ios
```

---

# 🧠 How Confero Works

1. User creates or joins a meeting
2. Jitsi Meet handles real-time communication
3. Attendance is tracked automatically
4. Notes and discussions are processed
5. Claude API generates Minutes of Meeting
6. Meeting summaries are stored and displayed

---

# 📸 Screenshots

## Home Screen
- New Meeting
- Join Meeting
- Schedule Meeting
- Meeting History

## Collaboration Features
- Whiteboard
- Polls
- Chat
- Screen Sharing

## Meeting Summary
- Attendance Statistics
- Meeting Duration
- AI-generated MoM

> Add screenshots inside the `/assets/images/` folder and update paths here.

---

# 🔐 Security Features

- Secure meeting access
- HTTPS communication
- Meeting ID validation
- Participant management controls
- Protected API interactions

---

# 🧪 Testing

The project includes:

- System Testing
- Unit Testing
- Security Testing
- Integration Testing

## Tools Used
- Jest
- Expo Testing Tools
- Jitsi SDK Testing

---

# 📈 Future Enhancements

- Firebase / Cloud Firestore integration
- Smart transcription & live captions
- Calendar integration
- Cloud storage for recordings
- AI-based meeting insights
- Analytics dashboard
- Multi-language support
- End-to-end encryption

---

# 🎯 Objectives

- Provide seamless virtual collaboration
- Reduce manual meeting documentation
- Improve productivity using AI
- Offer an all-in-one conferencing solution




<p align="center">
  <b>Confero — Smart Meetings. Smarter Collaboration.</b>
</p>
