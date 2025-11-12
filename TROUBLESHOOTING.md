# Troubleshooting Guide for AutoVoiceNote

## "Error connecting to Google Drive" Issue

If you're seeing the error message "Error connecting to Google Drive. Please check the console for details.", follow these steps to resolve the issue:

### Step 1: Install Node.js

The most common reason for this error is that Node.js is not installed on your system. The application requires Node.js to run both the frontend and backend servers.

1. Download Node.js from [nodejs.org](https://nodejs.org/)
2. Choose the LTS (Long Term Support) version for stability
3. Run the installer and follow the instructions
4. **Important**: Restart your computer after installation to ensure PATH variables are updated

To verify Node.js is installed, open a command prompt and run:
```
node -v
```
You should see a version number like `v16.15.0` or similar.

### Step 2: Install Dependencies

After installing Node.js, you need to install the project dependencies:

```
cd c:\xampp\htdocs\AutoVoiceNote
npm install

cd client
npm install

cd ..\server
npm install
```

### Step 3: Start the Backend Server

The backend server handles the Google OAuth flow and API requests:

```
cd c:\xampp\htdocs\AutoVoiceNote\server
node server.js
```

You should see a message: "Server running on port 5000"

### Step 4: Start the Frontend Server

In a new command prompt window:

```
cd c:\xampp\htdocs\AutoVoiceNote\client
npm start
```

This will open a browser window to http://localhost:3000

### Step 5: Verify Google OAuth Configuration

If you're still having issues after starting both servers:

1. Go to the [Google Cloud Console](https://console.cloud.google.com/)
2. Select your project
3. Navigate to "APIs & Services" > "Credentials"
4. Check your OAuth 2.0 Client ID settings:
   - Make sure the authorized redirect URI includes: `http://localhost:5000/api/auth/google/callback`
   - Ensure the Google Drive API is enabled for your project
   - Verify that the client ID and secret in your `.env` file match those in the Google Cloud Console

### Step 6: Check for Network Issues

If you're still having problems:

1. Open your browser's developer tools (F12 or right-click > Inspect)
2. Go to the Network tab
3. Click the "Connect Google Drive" button
4. Look for a request to `/api/auth/google` and check its status:
   - If it's red (failed), check the error message
   - If there's no request at all, there might be a JavaScript error

### Step 7: Check for CORS Issues

If you see CORS errors in the console:

1. Make sure both servers are running on the correct ports
2. Verify the CORS configuration in `server.js`
3. Check that the frontend is making requests to the correct backend URL

### Step 8: Debug Environment Variables

Make sure your `.env` file in the server directory has the correct values:

```
# Google OAuth Configuration
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-client-secret
REDIRECT_URI=http://localhost:5000/api/auth/google/callback
CLIENT_URL=http://localhost:3000
```

### Step 9: Test with the OAuth Test Page

For a simple test of your Google OAuth configuration:

1. Open `oauth-test.html` in your browser
2. Click the "Test Google OAuth" button
3. Follow the link to test the OAuth flow
4. If Google shows an error about the client ID or redirect URI, your Google Cloud Console configuration needs updating

## Common Error Messages and Solutions

### "Failed to fetch" or Network Error
- The backend server is not running
- Solution: Start the server with `node server.js` in the server directory

### "Invalid client" from Google
- Your Google OAuth credentials are incorrect
- Solution: Double-check your client ID and secret in the `.env` file

### "redirect_uri_mismatch" from Google
- The redirect URI doesn't match what's configured in Google Cloud Console
- Solution: Add `http://localhost:5000/api/auth/google/callback` to your authorized redirect URIs

### "API not enabled" from Google
- The Google Drive API is not enabled for your project
- Solution: Enable the Google Drive API in the Google Cloud Console

## Still Having Issues?

If you've followed all these steps and are still experiencing problems:

1. Try clearing your browser cache and cookies
2. Restart both servers
3. Check if your firewall or antivirus is blocking connections
4. Verify that ports 3000 and 5000 are not being used by other applications
