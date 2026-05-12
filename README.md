# Confero - Video Conferencing App

A modern, feature-rich video conferencing application built with TypeScript and React Native. Confero enables seamless real-time communication with support for hosting meetings, scheduling, and meeting history tracking.

## 🌟 Features

- **Real-time Video Conferencing** - Connect with multiple participants in high-quality video calls
- **Meeting Management** - Create, join, and manage video meetings effortlessly
- **Participant Tracking** - Track participants with join/leave timestamps
- **Meeting History** - Access past meeting records with detailed information
- **Meeting Scheduling** - Schedule meetings for future dates
- **Meeting Summaries** - Generate detailed meeting summaries with notes
- **Dark Mode UI** - Beautiful dark-themed interface for comfortable viewing
- **Cross-Platform Support** - Works on iOS, Android, and Web platforms

## 🛠️ Tech Stack

- **Frontend Framework:** React Native with Expo
- **Language:** TypeScript (99.9%), JavaScript (0.1%)
- **Navigation:** React Navigation
- **State Management:** Built-in with React hooks
- **Build Tool:** Babel, Metro bundler

## 📋 Project Structure

```
Confero-Video-Conferencing-App/
├── screens/              # Screen components for different views
├── components/           # Reusable UI components
├── navigation/           # Navigation configuration
├── hooks/                # Custom React hooks
├── store/                # State management
├── constants/            # App constants and configuration
├── assets/               # Images, icons, and other assets
│   ├── images/
│   │   ├── facIcon.png
│   │   ├── splash.png
│   │   └── adaptive-icon.png
├── types.tsx             # TypeScript type definitions
├── App.tsx               # Root application component
├── app.json              # Expo configuration
├── tsconfig.json         # TypeScript configuration
├── babel.config.js       # Babel configuration
└── package.json          # Dependencies and scripts
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)
- iOS Simulator (for macOS) or Android Emulator

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Soumika649/Confero-Video-Conferencing-App.git
   cd Confero-Video-Conferencing-App
   ```

2. **Install dependencies:**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start the development server:**
   ```bash
   expo start
   ```

4. **Run on your device:**
   - **iOS:** Press `i` to open in iOS Simulator
   - **Android:** Press `a` to open in Android Emulator
   - **Web:** Press `w` to open in web browser
   - **Mobile Device:** Scan the QR code with Expo Go app

## 📱 App Configuration

The app is configured in `app.json` with:

- **App Name:** Confero
- **Version:** 1.0.0
- **Orientation:** Portrait
- **Bundle IDs:**
  - iOS: `com.confero.app`
  - Android: `com.confero.app`
- **Splash Screen:** Custom dark-themed splash
- **Icon:** Custom Confero icon

## 🎯 Core Data Types

### Participant
```typescript
{
  id: string;
  name: string;
  joinTime: number;
  leaveTime?: number;
}
```

### Meeting Record
```typescript
{
  roomId: string;
  topic: string;
  hostName: string;
  startTime: number;
  endTime?: number;
  participants: Participant[];
  notes: string;
}
```

## 📲 Screen Navigation

The app features the following screens:

- **Home** - Main dashboard and meeting options
- **MeetingRoom** - Create new meetings
- **JoinMeeting** - Join existing meetings
- **VideoCall** - Active video conferencing interface
- **MeetingSummary** - Meeting recap and details
- **Schedule** - Schedule future meetings
- **MeetingHistory** - View past meetings

## 🔧 Development

### Scripts

```bash
# Start development server
npm start

# Build for iOS
expo build:ios

# Build for Android
expo build:android

# Build for Web
expo build:web
```

### Code Style

- Uses TypeScript for type safety
- Follows React best practices
- Uses React Hooks for state management
- Component-based architecture

## 📦 Key Dependencies

- `react-native` - UI framework
- `@react-navigation/native-stack` - Navigation
- `react-native-safe-area-context` - Safe area handling
- `expo` - Development platform
- `typescript` - Type checking

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open-source and available under the MIT License.

## 👤 Author

**Soumika649**
- GitHub: [@Soumika649](https://github.com/Soumika649)

## 🐛 Issues & Support

If you encounter any issues or have suggestions, please [open an issue](https://github.com/Soumika649/Confero-Video-Conferencing-App/issues) on the GitHub repository.

---

**Made with ❤️ by Soumika649**
