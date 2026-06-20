# Student Dashboard – Frontend Intern Challenge

## Overview

This project is a futuristic Student Dashboard built using Next.js App Router, Supabase, Tailwind CSS, and Framer Motion. The dashboard follows a modern Bento Grid layout and focuses on smooth animations, server-rendered data fetching, responsive design, and a premium user experience.

The application fetches live course data from a Supabase PostgreSQL database and displays it through interactive course cards, a personalized hero section, and an activity tracking component.

---

## Features

- Dark Mode UI with glowing gradient accents
- Bento Grid Dashboard Layout
- Dynamic Course Cards fetched from Supabase
- Animated Progress Indicators
- Learning Streak Hero Section
- Activity Visualization Tile
- Responsive Sidebar Navigation
- Loading Skeletons with Suspense
- Graceful Error Handling
- Fully Responsive Design
- Framer Motion Powered Interactions

---

## Tech Stack

- Next.js (App Router)
- Supabase
- Tailwind CSS
- Framer Motion
- Lucide React
- TypeScript

---

## Architecture Decisions

The project follows a modular component-based architecture to improve maintainability, scalability, and code reusability.

### Component Structure

- Sidebar Component
- Hero Tile Component
- Course Card Component
- Activity Tile Component
- Loading Skeleton Components

Each UI section is separated into reusable components to maintain clean and organized code.

---

## Server and Client Component Split

### Server Components

Server Components are used for:

- Fetching course data from Supabase
- Initial page rendering
- Improved performance
- Reduced client-side JavaScript

The dashboard data is fetched on the server before being passed to UI components.

### Client Components

Client Components are used for:

- Framer Motion animations
- Hover interactions
- Animated progress bars
- Sidebar navigation effects

This separation ensures efficient rendering while maintaining a highly interactive user experience.

---

## Database Structure

### Courses Table

| Column | Type |
|----------|----------|
| id | uuid |
| title | text |
| progress | integer |
| icon_name | text |
| created_at | timestamp |

---

## Animation Strategy

Framer Motion is used to create smooth, hardware-accelerated animations.

### Staggered Page Load

Dashboard tiles appear sequentially using fade and translate animations.

### Hover Interactions

Cards slightly elevate using spring-based scaling animations.

### Progress Animation

Progress bars animate from 0% to the course progress value retrieved from the database.

### Navigation Micro-interactions

Sidebar navigation uses layout animations for smooth active state transitions.

---

## Performance Considerations

To satisfy assignment requirements:

- Only transform and opacity properties are animated.
- Layout shifts are avoided during hover and entrance animations.
- Semantic HTML elements are used throughout the application.
- Data fetching is handled on the server for improved performance.
- Loading states are implemented using Suspense and skeleton loaders.

---

## Challenges Faced

### 1. Server Components and Framer Motion Integration

Framer Motion requires Client Components, while Supabase data fetching was implemented using Server Components.

**Solution:** Data is fetched on the server and passed as props to animated Client Components.

---

### 2. Dynamic Icon Rendering

Icons are stored as strings in the database.

**Solution:** An icon mapping system was created to dynamically render Lucide React icons based on database values.

---

### 3. Maintaining Zero Layout Shifts

Hover animations can cause unwanted layout movement.

**Solution:** All animations use transform and opacity properties instead of modifying dimensions or positioning.

---

### 4. Responsive Bento Grid Design

Creating a layout that adapts seamlessly across desktop, tablet, and mobile devices.

**Solution:** Tailwind CSS responsive breakpoints were used to restructure the grid for different screen sizes.

---

### 5. Loading Experience

Fetching data from Supabase can introduce delays.

**Solution:** Skeleton loaders and Suspense boundaries were implemented to provide visual feedback during loading.
