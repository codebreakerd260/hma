# Router Documentation - InnovateHub 2024

This document outlines the routing structure and navigation flow for the InnovateHub 2024 hackathon landing page application.

## 🗺️ Route Structure

### Main Routes

| Route        | File Path                    | Description               | Access Level  |
| ------------ | ---------------------------- | ------------------------- | ------------- |
| `/`          | `domain/code.html`           | Main landing page         | Public        |
| `/dashboard` | `domain/dashboard/code.html` | Participant dashboard     | Authenticated |
| `/sponsors`  | `domain/sponsors/code.html`  | Sponsors and partners     | Public        |
| `/subevents` | `domain/subevents/code.html` | Sub-events and activities | Public        |
| `/summary`   | `domain/summary/code.html`   | Results and summary       | Public        |

## 🧭 Navigation Flow

### Public Navigation (Unauthenticated Users)

```
Landing Page (/)
├── About Section
├── Problem Statements
├── Tracks
├── Sponsors & Partners
└── Registration Buttons
    ├── Register → Registration Form
    └── Team Formation → Team Formation Page
```

### Authenticated Navigation (Logged-in Participants)

```
Dashboard (/dashboard)
├── Problem Statement
├── Solution Progress
├── Team Management
│   ├── Team Code: Alpha123
│   └── Team Chat
├── Task Management
│   ├── To-do List
│   └── Progress Tracking
├── Submission Form
└── Leaderboard
```

### Event Navigation (All Users)

```
Sub-events (/subevents)
├── Mini-Games
│   └── Code Combat Challenge
├── Workshops
│   └── AI and Machine Learning Workshop
└── Breaks
    ├── Dance Break
    └── Fire Camp
```

### Results Navigation (Post-Event)

```
Summary (/summary)
├── Event Gallery
├── Final Leaderboard
├── Project Submissions
├── Certificates
├── Prizes & Rewards
└── Testimonials
```

## 🔗 Internal Links and Navigation

### Header Navigation

#### Main Landing Page Header

```html
<nav>
  <a href="#about">About</a>
  <a href="#problem-statements">Problem Statements</a>
  <a href="#tracks">Tracks</a>
  <button>Register</button>
  <button>Team Formation</button>
</nav>
```

#### Dashboard Header

```html
<nav>
  <a href="/dashboard">Dashboard</a>
  <a href="/subevents">Events</a>
  <a href="#teams">Teams</a>
  <a href="#profile">Profile</a>
  <button>Logout</button>
</nav>
```

#### Admin/Organizer Header

```html
<nav>
  <a href="/dashboard">Dashboard</a>
  <a href="#projects">Projects</a>
  <a href="#participants">Participants</a>
  <a href="/subevents">Events</a>
  <a href="#challenges">Challenges</a>
</nav>
```

#### Results Page Header

```html
<nav>
  <a href="/dashboard">Dashboard</a>
  <a href="#explore">Explore</a>
  <a href="#my-challenges">My Challenges</a>
  <a href="#profile">Profile</a>
</nav>
```

## 📱 Responsive Navigation

### Mobile Navigation

- Collapsible hamburger menu for smaller screens
- Touch-friendly navigation elements
- Simplified header for mobile devices

### Desktop Navigation

- Full horizontal navigation bar
- Hover effects on navigation items
- Dropdown menus for complex sections

## 🔐 Authentication Routes

### Public Routes (No Authentication Required)

- `/` - Landing page
- `/sponsors` - Sponsors page
- `/subevents` - Sub-events page
- `/summary` - Results page

### Protected Routes (Authentication Required)

- `/dashboard` - Participant dashboard
- `/profile` - User profile management
- `/team-formation` - Team creation/joining

## 🎯 Route Parameters

### Dynamic Routes (Future Implementation)

```
/dashboard/:teamId          # Team-specific dashboard
/subevents/:eventId         # Specific sub-event details
/summary/:projectId         # Individual project details
/profile/:userId            # User profile pages
/leaderboard/:round         # Round-specific leaderboard
```

## 🔄 State Management

### Route State

- **Current Page**: Tracks active route
- **User Authentication**: Login/logout state
- **Team Information**: Current team context
- **Event Progress**: Hackathon timeline state

### Navigation State

- **Previous Route**: For back navigation
- **Breadcrumbs**: Current location in app hierarchy
- **Active Tab**: Currently selected section

## 🚀 Implementation Notes

### Current Implementation

- Static HTML files with manual navigation
- No JavaScript routing framework
- Direct file linking between pages

### Recommended Future Implementation

```javascript
// Example routing structure for future enhancement
const routes = {
  "/": "landing",
  "/dashboard": "dashboard",
  "/sponsors": "sponsors",
  "/subevents": "subevents",
  "/summary": "summary",
};

// Navigation handler
function navigate(route) {
  // Update URL
  // Load appropriate content
  // Update navigation state
}
```

## 📋 Navigation Checklist

### Landing Page Navigation

- [x] Hero section with call-to-action
- [x] About section anchor
- [x] Problem statements section
- [x] Tracks information
- [x] Registration buttons
- [x] Countdown timer

### Dashboard Navigation

- [x] Team management section
- [x] Problem statement display
- [x] Progress tracking
- [x] Task management
- [x] Submission form
- [x] Team chat
- [x] Leaderboard

### Sub-events Navigation

- [x] Mini-games section
- [x] Workshops section
- [x] Breaks section
- [x] Event registration buttons

### Results Navigation

- [x] Event gallery
- [x] Final leaderboard
- [x] Project submissions
- [x] Certificates download
- [x] Prizes and rewards
- [x] Testimonials

## 🔧 Technical Considerations

### SEO Optimization

- Semantic HTML structure
- Proper heading hierarchy
- Meta tags for each route
- Open Graph tags for social sharing

### Performance

- Lazy loading for images
- Minimal JavaScript for navigation
- CSS optimization for fast rendering
- CDN usage for external resources

### Accessibility

- Keyboard navigation support
- Screen reader compatibility
- High contrast mode support
- Focus management

## 📞 Support

For questions about routing or navigation implementation, please refer to the main README.md or contact the development team.

---

**Last Updated**: December 2024  
**Version**: 1.0.0
