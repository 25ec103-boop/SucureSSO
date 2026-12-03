🔐 SecureSSO – A Hardened Single Sign-On Platform

Risk-Based Authentication and Centralized Session Control

SecureSSO is a security-focused Single Sign-On (SSO) platform designed to provide secure authentication and centralized access management for multiple connected applications.

Unlike traditional password-only SSO systems, SecureSSO introduces multiple layers of security to protect against unauthorized access, session hijacking, stolen credentials, and suspicious login activities.

🚀 Project Overview

Single Sign-On allows users to access multiple applications using a single login. However, compromising an SSO account can expose all connected applications.

SecureSSO addresses these security challenges through six major security enhancements:

1. Secure SSO Redirection – Prevents forged authentication responses and untrusted redirects using redirect URI validation, state, nonce, and token verification.
2. Session Security – Protects sessions through session ID regeneration, secure cookies, and session timeouts.
3. Multi-Factor Authentication (MFA) – Adds an additional authentication layer using One-Time Passwords (OTP).
4. Risk-Based Authentication – Evaluates login context and decides whether to allow access, request additional verification, or block the login.
5. Security Monitoring Dashboard – Provides administrators with visibility into login activities, suspicious events, and active sessions.
6. Centralized Session Revocation – Allows users to terminate active sessions across connected applications from a single location.

✨ Key Features

- Secure user authentication
- Multi-factor authentication (MFA)
- Risk-based login verification
- Secure redirect URI validation
- Session hijacking and fixation protection
- Secure cookie management (HttpOnly, Secure, SameSite)
- Idle and absolute session timeouts
- Administrator security monitoring dashboard
- Centralized logout and session revocation
- Login event tracking and audit logs

🏗️ System Architecture

SecureSSO consists of the following major components:

- User Browser
- Connected Applications
- SSO Authentication Server
- Session Manager
- MFA Service
- Risk Engine
- Centralized Session Revocation Service
- Security Monitoring Dashboard
- Database

The SSO server acts as the central authentication authority, coordinating authentication, session management, risk evaluation, and security monitoring.

🔄 Authentication Workflow

1. The user accesses a connected application.
2. The application redirects the user to the SecureSSO server.
3. The server validates the redirect URI and authentication request.
4. The user enters login credentials.
5. The risk engine evaluates contextual login signals.
6. MFA verification is requested when required.
7. The server validates the authentication response and creates a secure session.
8. The user accesses connected applications.
9. Users can view and revoke active sessions centrally.

🛡️ Security Technologies

Security Mechanism| Purpose
OAuth 2.0 / OpenID Connect| Authentication and authorization flow
PKCE| Authorization code protection
JWT| Secure token representation
TOTP| Multi-factor authentication
SHA-256| Cryptographic hashing
HTTPS / TLS| Secure communication
HttpOnly Cookies| Protection against script-based cookie theft
SameSite Cookies| Protection against unwanted cross-site requests

📊 Risk-Based Authentication

SecureSSO evaluates different contextual signals during login:

- New device detection
- New IP address or location
- Multiple failed login attempts
- Unusual login time

Based on the calculated risk score, the system makes one of three decisions:

- ALLOW: Continue normal authentication.
- STEP-UP: Request additional verification.
- BLOCK: Deny suspicious login attempts.

👥 User Roles

User

- Secure login and MFA verification.
- Access connected applications.
- View active sessions.
- Revoke individual sessions or sign out everywhere.

Administrator

- Monitor login activities.
- Review security events and risk decisions.
- View active sessions.
- Manage registered applications and redirect URIs.

🔮 Future Enhancements

- FIDO2 / WebAuthn passwordless authentication.
- AI-based anomaly detection.
- Impossible-travel detection.
- New-device login notifications.
- Advanced threat detection.
- Additional authentication protocols.
- Independent penetration and load testing.

👨‍💻 Project Team

KPR Institute of Engineering and Technology
Department of Electronics and Communication Engineering

Team Member| Register Number
Kavinesh D| 25EC103
Kanakashiyam M| 25EC091
Kittamani E| 25EC109
Maithili S M| 25EC119

Project Supervisor: Ms. Supriya M

🎓 Academic Project

Developed as an academic mini project under the Department of Electronics and Communication Engineering.

Project Title: SecureSSO – A Hardened Single Sign-On Platform with Risk-Based Authentication and Centralized Session Control.

---

⭐ If you find this project interesting, consider giving this repository a star!
