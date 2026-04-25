# 📱 Screen Guide — Habit Tracker App

**Prepared by:** Rana Israr | israrrana900@gmail.com

---

## Screen 1 — Onboarding / Welcome
**File:** `design-screens/Onboarding.png`

### Purpose
First impression screen that introduces the app's value to new users.

### Key Elements
- Vibrant habit-building illustration
- App name and motivational tagline
- **"Get Started"** primary CTA button
- **"Skip"** text link (top right)

**Flow:** Onboarding → Auth (Sign Up)

---

## Screen 2 — Auth (Login / Sign Up)
**File:** `design-screens/Auth.png`

### Purpose
Handles authentication for both new and returning users.

### Key Elements
- Email input field
- Password field (show/hide toggle)
- **"Login"** / **"Sign Up"** primary button
- Social login: Google, Apple
- Toggle between Login ↔ Sign Up
- "Forgot password?" link

**Flow:** Auth → Dashboard (on success)

---

## Screen 3 — Dashboard / Home
**File:** `design-screens/Dashboard.png`

### Purpose
Central hub — shows today's habits and overall streak progress.

### Key Elements
- User greeting with current date
- 7-day streak indicator
- Habit list with completion percentages
- Checkbox per habit
- **"Add New Habit"** floating action button (FAB)
- Bottom navigation bar

**Flow:** Dashboard → Habit Details | Add Habit | Profile

---

## Screen 4 — Add Habit
**File:** `design-screens/Add_Habit.png`

### Purpose
Lets users create and fully customise a new habit.

### Key Elements
- Title text input
- Frequency: Daily / Weekly / Custom
- Time picker (for reminder)
- Reminder on/off toggle
- Color picker (habit card color)
- Icon selector grid
- **"Create Habit"** button

**Flow:** Add Habit → Dashboard (on save)

---

## Screen 5 — Habit Details
**File:** `design-screens/Habit_Details.png`

### Purpose
Deep-dive view of a single habit's history and progress.

### Key Elements
- Habit title + icon
- 7-day weekly bar graph
- Completion percentage
- Current streak count
- Notes / journal text area
- **"Mark Done"** action button
- Edit / Delete options (⋯ menu)

**Flow:** Habit Details → Dashboard (back) | Edit Habit

---

## Screen 6 — Profile & Settings
**File:** `design-screens/Profile_&_Settings.png`

### Purpose
User account management and app preferences.

### Key Elements
- Avatar + display name
- Email address display
- Notification toggle
- Theme selector (Light / Dark)
- Reminder time preference
- Change password link
- **"Logout"** button
- App version footer

**Flow:** Profile → Auth (on logout)

---

## Navigation Map

```
Onboarding
    └── Auth (Login / Sign Up)
              └── Dashboard  ◄──────────────────┐
                    ├── Add Habit ───────────────┘
                    ├── Habit Details ───────────┘
                    └── Profile & Settings
                              └── Auth (Logout)
```
