# HTML Authentication System POC

## Project Description

This is a simple HTML-based authentication system proof of concept (POC) that demonstrates basic authentication flow using only plain HTML. No CSS, JavaScript, or any frameworks are used in this project.

## Pages

This project contains exactly 5 HTML pages:

1. **login.html** - User login page
2. **register.html** - New user registration page
3. **forgot-password.html** - Password recovery request page
4. **reset-password.html** - Password reset page
5. **dashboard.html** - User dashboard after successful login

## Redirection Flow

The navigation flow between pages works as follows:

- **Login → Dashboard**: After submitting login credentials
- **Login → Register**: Click "Register" link
- **Login → Forgot Password**: Click "Forgot Password?" link
- **Register → Login**: After submitting registration or clicking "Login" link
- **Forgot Password → Reset Password**: After submitting email
- **Forgot Password → Login**: Click "Back to Login" link
- **Reset Password → Login**: After submitting new password
- **Dashboard → Login**: Click "Logout" link

## Features

- Proper HTML5 structure with DOCTYPE and semantic elements
- Form validation using HTML5 required attributes
- Working navigation between all pages using anchor tags and form actions
- Clean and simple user interface using only HTML

## Important Notes

- This is a **simple HTML-based authentication POC**
- **No CSS or JavaScript is used**
- **Repository is public**
- This is for demonstration purposes only
- No actual authentication or data storage is implemented

## GitHub Repository

https://github.com/YOURUSERNAME/html-authentication-poc

## How to Use

1. Clone or download this repository
2. Open `login.html` directly in any web browser (double-click the file)
3. Navigate through the authentication flow using the links and forms
4. All redirections work through HTML form actions and anchor tags

## Technical Details

- **Language**: HTML5 only
- **Frameworks**: None
- **Styling**: None (Plain HTML)
- **Scripting**: None
- **Server**: Not required (runs locally in browser)

## Troubleshooting

If you see "Cannot GET" errors:
- Don't use a Node.js/Express server unless configured for static files
- Simply open `login.html` by double-clicking it in File Explorer
- The URL should look like: `file:///c:/Users/reddy/Desktop/html/login.html`
- All navigation will work properly when opened as local files
