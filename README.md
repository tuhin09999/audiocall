# AutoVoiceNote

A web application that allows users to record audio, automatically transcribe it, and save both the recording and transcript to Google Drive.

## Features

- Record audio directly from the browser
- Automatic transcription of audio to text
- Language detection for transcription
- Date/time-based filenames for recordings and transcripts
- Automatic upload to Google Drive (after one-time consent)
- Minimal friction for users

## Technical Stack

- **Frontend**: React, TailwindCSS
- **Backend**: Node.js, Express
- **Authentication**: Google OAuth 2.0
- **APIs**: Google Drive API, Transcription API
- **Storage**: Google Drive for user files, secure token storage on server

## Project Structure

```
AutoVoiceNote/
├── client/                 # React frontend
│   ├── public/             # Static files
│   └── src/                # React source code
├── server/                 # Node.js backend
│   ├── controllers/        # Route controllers
│   ├── middleware/         # Express middleware
│   ├── models/             # Data models
│   ├── routes/             # API routes
│   └── services/           # Business logic
└── README.md               # Project documentation
```

## Setup Instructions

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Google Cloud Platform account with Drive API enabled

### Installation

1. Clone the repository
2. Install dependencies:
   ```
   # Install server dependencies
   cd server
   npm install

   # Install client dependencies
   cd ../client
   npm install
   ```
3. Configure environment variables:
   - Create a `.env` file in the server directory
   - Add your Google OAuth credentials and other configuration

### Running the Application

1. Start the backend server:
   ```
   cd server
   npm start
   ```

2. Start the frontend development server:
   ```
   cd client
   npm start
   ```

3. Open your browser and navigate to `http://localhost:3000`

## User Flow

1. User visits the site and sees a brief explanation of the app
2. User clicks "Allow Google Drive" to grant permission (one-time)
3. After consent, the app stores a refresh token securely
4. User can now record audio, which will be automatically transcribed and uploaded to their Google Drive
5. Files are named using date/time format: YYYYMMDD_HHMMSS_<lang>.<ext>

## Security & Privacy

- HTTPS is used for all communications
- Minimal Drive scope (drive.file) is requested
- Tokens are stored securely server-side
- Clear privacy policy explains data handling
- Users can revoke access at any time

## License

MIT
