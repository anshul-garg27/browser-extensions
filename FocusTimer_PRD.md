# Product Requirements Document: Focus Timer (Pomodoro + Site Blocker) Chrome Extension

## 1. Problem Statement
Distractions from social media and entertainment sites reduce productivity. Users need a simple, effective way to focus using the Pomodoro technique, with automatic blocking of distracting sites during focus sessions.

## 2. Target Users
- Students
- Remote workers
- Developers and writers
- Anyone seeking to improve focus and productivity

## 3. Goals & Objectives
- Help users maintain focus using Pomodoro intervals
- Automatically block distracting websites during focus sessions
- Provide clear feedback and analytics on focus habits

## 4. User Stories
- As a user, I want to start a Pomodoro timer and be notified when to take breaks.
- As a user, I want distracting sites to be blocked automatically during focus sessions.
- As a user, I want to customize my list of blocked sites.
- As a user, I want to view my focus/break history and stats.
- As a user, I want to adjust Pomodoro and break durations.

## 5. Features
### MVP Features
- Start/stop Pomodoro timer with notifications
- Customizable focus and break durations
- Blocklist management for distracting sites
- Automatic blocking/unblocking of sites during focus/break
- Simple analytics: number of sessions, time focused

### Advanced Features (Stretch Goals)
- Whitelist mode (only allow certain sites during focus)
- Sound/vibration notifications
- Sync focus stats across devices (Chrome sync)
- Motivational quotes or sounds during breaks
- Dark mode UI

## 6. Competitive Analysis
- **Marinara:** Good timer, but site blocking is basic.
- **StayFocusd:** Powerful blocker, but not Pomodoro-focused.
- **Forest:** Gamified, but requires account and is mobile-centric.
- **Our Edge:** Seamless Pomodoro + site blocking, privacy-first, no account needed.

## 7. Technical Approach
- **Manifest V3**
- Use `chrome.alarms` for timer
- Use `chrome.declarativeNetRequest` for site blocking
- Use `chrome.storage` for settings and stats
- Popup UI in React or vanilla JS
- Service worker for background logic

## 8. Privacy & Security
- All data stored locally or via Chrome sync
- No browsing history or content is collected
- No external analytics

## 9. Success Metrics
- Number of Pomodoro sessions started
- Total focus time per user
- User retention and feedback
- Reduction in time spent on blocked sites

## 10. Roadmap
1. MVP: Timer, site blocking, blocklist, notifications
2. Add analytics and customization
3. Add sync and advanced notifications
4. UI/UX polish, dark mode, user feedback
