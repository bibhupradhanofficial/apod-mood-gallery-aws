# APOD Mood Gallery - Requirements Document

## 1. Project Overview

### 1.1 Purpose
APOD Mood Gallery is a web application that provides an innovative way to explore NASA's Astronomy Picture of the Day (APOD) archive through mood-based classification, AI-powered image analysis, and personalized recommendations.

### 1.2 Target Audience
- Space enthusiasts and astronomy hobbyists
- Educators and students
- Content creators seeking space imagery
- General public interested in space photography

### 1.3 Core Value Proposition
Transform the traditional chronological browsing of APOD images into an emotional and aesthetic discovery experience through AI-powered mood classification, color analysis, and personalized recommendations.

## 2. Functional Requirements

### 2.1 Image Gallery & Browsing

#### FR-2.1.1 APOD Gallery View
- Display APOD images in a responsive masonry grid layout
- Support infinite scroll with automatic loading of historical images
- Show image metadata: title, date, mood tags
- Provide quick preview on hover
- Support favorite/save functionality
- Display loading skeletons during data fetch
- Show current statistics (total images loaded, favorites count)

#### FR-2.1.2 Image Detail Modal
- Full-screen image viewing with HD quality
- Display comprehensive metadata:
  - Title, date, copyright information
  - Full explanation/description
  - Mood breakdown with percentage scores
  - Image characteristics (brightness, complexity, temperature)
  - Detected subjects
- Provide sharing options (social media, direct link, embed code)
- Support multiple download variants (original, HD, thumbnail)
- Enable favorite toggle from detail view

### 2.2 Mood-Based Search & Filtering

#### FR-2.2.1 Mood Search Interface
- Support selection of multiple moods:
  - Calming
  - Energizing
  - Mysterious
  - Inspiring
  - Cosmic
- Provide AND/OR logic for mood combinations
- Adjustable mood confidence threshold (0-100%)
- Real-time result count display

#### FR-2.2.2 Advanced Filtering
- **Color Palette Filters:**
  - Warm, Cool, Vibrant, Muted, Any
- **Subject Type Filters:**
  - Galaxies, Planets, Nebulae, Earth, Stars, Phenomena
- **Brightness Control:**
  - Adjustable minimum brightness slider (0-100%)
- **Date Range Selection:**
  - Start and end date pickers
  - Default to last 30 days

#### FR-2.2.3 Search Presets
- Save custom search configurations
- Name and manage saved presets
- Quick apply saved searches
- Limit to 30 saved presets per user

#### FR-2.2.4 Surprise Me Feature
- Random image selection matching current filters
- Fallback to broader search if no matches found
- Support up to 3 retry attempts with random batches

### 2.3 Collection Builder

#### FR-2.3.1 Collection Management
- Create themed collections of APOD images
- Auto-generate collection names based on content
- Manual name override option
- Set collection theme/description
- Drag-and-drop reordering of items
- Add/remove images from collection
- Clear entire collection

#### FR-2.3.2 AI-Powered Suggestions
- Analyze collection profile:
  - Visual characteristics (color, brightness, complexity)
  - Mood coherence
  - Temporal patterns (seasonal, events)
- Suggest similar images with match scores
- Display reasoning for suggestions
- Real-time suggestion updates as collection changes

#### FR-2.3.3 Collection Sharing & Export
- Generate shareable URLs with embedded payload
- Save collections to local storage with unique IDs
- Load collections by ID
- Export formats:
  - JSON (full metadata)
  - ZIP (images + metadata)
  - PDF mood board (visual grid layout)
- Copy embed code for external sites
- Social media sharing (Twitter, Pinterest, Reddit)

### 2.4 Personalized Feed

#### FR-2.4.1 For You Recommendations
- Learn from user interactions:
  - Liked/favorited images
  - View duration
  - Search queries
  - Created collections
- Generate personalized recommendations
- Display match percentage for each recommendation
- Exclude previously seen images
- Show current preference profile (top moods, palettes, subjects)

#### FR-2.4.2 Preference Learning
- Track interaction history:
  - Likes/favorites
  - View time per image
  - Search patterns
  - Collection creation
- Apply time-based decay (28-day half-life default)
- Store preferences locally (localStorage)
- Provide reset functionality
- Real-time profile updates

### 2.5 Daily Discovery

#### FR-2.5.1 Today's APOD
- Display current day's APOD prominently
- Show full metadata and analysis
- Provide all standard interaction options
- Auto-refresh for new daily content

### 2.6 Educational Features

#### FR-2.6.1 Solar System Explorer
- Interactive 3D solar system visualization
- Real-time planetary positions
- Planet information cards
- Orbital mechanics display

#### FR-2.6.2 Exoplanet Explorer
- Browse confirmed exoplanets database
- Filter by discovery method, year, characteristics
- Display exoplanet properties
- Visualization of exoplanet systems

#### FR-2.6.3 Timeline Explorer
- Chronological APOD browsing
- Date-based navigation
- Historical event correlation

#### FR-2.6.4 Space Quiz
- Interactive astronomy quiz
- Multiple difficulty levels
- Score tracking
- Educational feedback

#### FR-2.6.5 Where Are Planets Now
- Current planetary positions
- Real-time astronomical calculations
- Visibility information

### 2.7 Mood Board Creator

#### FR-2.7.1 Visual Mood Board
- Create custom visual compositions
- Grid layout with multiple images
- Export as PDF
- Customizable themes and layouts

### 2.8 Semantic Search

#### FR-2.8.1 Content-Based Search
- Search by image characteristics
- Natural language queries
- Similarity-based results

## 3. Non-Functional Requirements

### 3.1 Performance

#### NFR-3.1.1 Load Times
- Initial page load: < 3 seconds
- Image analysis: < 2 seconds per image
- Search results: < 1 second
- Infinite scroll: < 500ms per batch

#### NFR-3.1.2 Optimization
- Lazy loading for images
- Web Workers for CPU-intensive tasks:
  - Pixel analysis
  - Color filtering
  - Collection suggestions
- IndexedDB caching for:
  - APOD data
  - Image analysis results
  - User preferences
- Service Worker for offline support

### 3.2 Scalability

#### NFR-3.2.1 Data Management
- Support 1000+ cached APOD entries
- Handle 200+ cached images
- Manage 220+ seen items in preference history
- Store 30+ collections per user

#### NFR-3.2.2 API Rate Limiting
- Respect NASA API rate limits
- Batch API requests when possible
- Implement exponential backoff
- Support DEMO_KEY and custom API keys

### 3.3 Usability

#### NFR-3.3.1 Responsive Design
- Mobile-first approach
- Breakpoints: mobile, tablet, desktop
- Touch-friendly interactions
- Adaptive layouts (masonry grid, flex, grid)

#### NFR-3.3.2 Accessibility
- Semantic HTML structure
- ARIA labels and roles
- Keyboard navigation support
- Screen reader compatibility
- Sufficient color contrast

#### NFR-3.3.3 User Experience
- Smooth animations and transitions
- Loading states and progress indicators
- Error handling with user-friendly messages
- Confirmation dialogs for destructive actions

### 3.4 Reliability

#### NFR-3.4.1 Error Handling
- Graceful degradation for API failures
- Offline mode support
- Retry logic with backoff
- User-friendly error messages

#### NFR-3.4.2 Data Persistence
- Local storage for preferences
- IndexedDB for structured data
- Automatic data synchronization
- Background sync for new APOD entries

### 3.5 Security

#### NFR-3.5.1 API Security
- Secure API key storage (environment variables)
- CORS-compliant requests
- Image proxy for development (CORS bypass)
- Whitelist for proxied domains

#### NFR-3.5.2 Data Privacy
- Client-side only data storage
- No server-side user tracking
- Transparent data usage
- User-controlled data deletion

### 3.6 Compatibility

#### NFR-3.6.1 Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- ES2020+ JavaScript features
- WebGL for 3D visualizations
- IndexedDB support required
- Service Worker support for PWA

#### NFR-3.6.2 Progressive Web App
- Installable on mobile and desktop
- Offline functionality
- App-like experience
- Custom splash screen and icons

## 4. Technical Requirements

### 4.1 Frontend Framework
- React 19.2.0
- Vite 7.2.4 build tool
- TailwindCSS 3.4.19 for styling

### 4.2 AI/ML Libraries
- TensorFlow.js 4.22.0
- MobileNet v2 for image classification
- Custom mood classification algorithms

### 4.3 Data Sources
- NASA APOD API (https://api.nasa.gov/planetary/apod)
- Exoplanet Archive API
- Astronomy Engine for calculations

### 4.4 Key Dependencies
- axios for HTTP requests
- date-fns for date manipulation
- three.js + react-three-fiber for 3D graphics
- jspdf for PDF generation
- jszip for ZIP creation
- qrcode for QR code generation
- html-to-image for screenshot capture

### 4.5 Storage
- localStorage for preferences and small data
- IndexedDB for structured data (APOD cache, analysis results)
- Service Worker cache for offline assets

## 5. Data Requirements

### 5.1 APOD Data Structure
```javascript
{
  date: "YYYY-MM-DD",
  title: "string",
  url: "string",
  hdurl: "string",
  explanation: "string",
  copyright: "string",
  media_type: "image"
}
```

### 5.2 Image Analysis Data
```javascript
{
  dominantColors: [{ hex, rgb, weight }],
  subjects: ["string"],
  brightness: 0-1,
  temperature: "warm" | "cool",
  complexity: 0-1,
  moods: ["string"],
  moodScores: { mood: 0-100 }
}
```

### 5.3 User Preferences
```javascript
{
  version: 1,
  stats: { likes, views, viewTimeMs, searches, collectionsCreated },
  weights: { moods, palettes, subjects },
  complexity: { mean, weight },
  seen: { itemKey: timestamp },
  collections: [{ id, kind, name, createdAt }]
}
```

## 6. Integration Requirements

### 6.1 NASA APOD API
- Endpoint: https://api.nasa.gov/planetary/apod
- Authentication: API key (VITE_NASA_API_KEY)
- Rate limit: 1000 requests/hour (demo key)
- Supported parameters: date, start_date, end_date, count

### 6.2 Exoplanet APIs
- NASA Exoplanet Archive
- Exoplanet.eu database

## 7. Constraints & Assumptions

### 7.1 Constraints
- NASA API rate limits
- Browser storage limits (IndexedDB ~50MB typical)
- Client-side processing limitations
- CORS restrictions for external images

### 7.2 Assumptions
- Users have modern browsers with JavaScript enabled
- Stable internet connection for initial load
- Users understand basic astronomy terminology
- Images are primarily in JPEG/PNG format

## 8. Future Enhancements (Out of Scope)

### 8.1 Potential Features
- User accounts and cloud sync
- Social features (comments, ratings)
- Advanced image editing tools
- AR/VR viewing modes
- Multi-language support
- Custom mood definitions
- Collaborative collections
- API for third-party integrations

### 8.2 Technical Improvements
- Server-side rendering
- GraphQL API
- Real-time collaboration
- Advanced caching strategies
- Image CDN integration
- Analytics and telemetry
