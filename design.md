# APOD Mood Gallery - Design Document

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Browser                          │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              React Application (SPA)                  │  │
│  │  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐  │  │
│  │  │ Components  │  │   Services   │  │   Utils     │  │  │
│  │  │  - Gallery  │  │  - APOD API  │  │  - Mood     │  │  │
│  │  │  - Search   │  │  - Analysis  │  │  - Color    │  │  │
│  │  │  - Builder  │  │  - Storage   │  │  - Share    │  │  │
│  │  └─────────────┘  └──────────────┘  └─────────────┘  │  │
│  │                                                         │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │           Web Workers (Background)              │  │  │
│  │  │  - Pixel Analysis  - Color Filter               │  │  │
│  │  │  - Collection Suggestions                       │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              Client-Side Storage                      │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌────────────┐  │  │
│  │  │  IndexedDB   │  │ localStorage │  │   Cache    │  │  │
│  │  │  - APOD Data │  │ - Preferences│  │  - Images  │  │  │
│  │  │  - Analysis  │  │ - Collections│  │  - Assets  │  │  │
│  │  └──────────────┘  └──────────────┘  └────────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              AI/ML Processing                         │  │
│  │  ┌──────────────┐  ┌──────────────┐                  │  │
│  │  │ TensorFlow.js│  │  MobileNet   │                  │  │
│  │  │  - Runtime   │  │  - Model     │                  │  │
│  │  └──────────────┘  └──────────────┘                  │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTPS
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    External APIs                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  NASA APOD   │  │  Exoplanet   │  │   Astronomy  │      │
│  │     API      │  │   Archives   │  │    Engine    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Technology Stack

#### Frontend
- **Framework:** React 19.2.0 with hooks
- **Build Tool:** Vite 7.2.4
- **Styling:** TailwindCSS 3.4.19
- **State Management:** React hooks (useState, useEffect, useMemo, useCallback)
- **Routing:** Client-side navigation with URL parameters

#### AI/ML
- **TensorFlow.js:** 4.22.0 for browser-based ML
- **MobileNet v2:** Image classification model
- **Custom Algorithms:** Mood classification, color analysis

#### 3D Graphics
- **Three.js:** 0.160.0 for 3D rendering
- **React Three Fiber:** 9.0.0 for React integration
- **React Three Drei:** 10.7.4 for helpers

#### Utilities
- **HTTP Client:** axios 1.13.2
- **Date Handling:** date-fns 4.1.0
- **PDF Generation:** jspdf 4.0.0
- **ZIP Creation:** jszip 3.10.1
- **QR Codes:** qrcode 1.5.4
- **Screenshots:** html-to-image 1.11.13
- **Virtualization:** react-virtuoso 4.18.1
- **Astronomy:** astronomy-engine 2.1.19

#### PWA
- **Service Worker:** vite-plugin-pwa 1.2.0
- **Manifest:** Custom PWA configuration
- **Caching:** Workbox strategies

## 2. Component Architecture

### 2.1 Component Hierarchy

```
App
├── NavButton (reusable)
├── APODGallery
│   ├── WhereArePlanetsNow
│   ├── CardSkeleton
│   ├── ApodCard
│   └── Modal
├── DailyDiscovery
├── MoodSearch
│   ├── MoodButton
│   └── Search filters
├── SemanticSearch
├── CollectionBuilder
│   ├── CollectionItemRow
│   ├── SuggestionCard
│   └── CandidateCard
├── ForYouFeed
│   └── MiniCard
├── MoodBoardCreator
├── TimelineExplorer
├── ExoplanetExplorer
├── SolarSystem (3D)
├── SpaceQuiz
├── ColorPalette
└── About
```

### 2.2 Key Components

#### 2.2.1 APODGallery
**Purpose:** Main gallery view with infinite scroll

**State:**
- `items`: Array of APOD entries
- `favorites`: Set of favorite item keys
- `status`: Loading/error state
- `cursorDate`: Current pagination cursor
- `selected`: Currently selected item for modal

**Key Features:**
- Masonry grid layout (CSS columns)
- Infinite scroll with IntersectionObserver
- Batch loading (35-day windows, 16 items target)
- Favorite persistence (localStorage)
- Modal detail view
- Background analysis queue

#### 2.2.2 MoodSearch
**Purpose:** Advanced mood and filter-based search

**State:**
- `selectedMoods`: Array of selected moods
- `moodLogic`: "and" | "or"
- `palette`: Color palette filter
- `subjectGroups`: Object of subject filters
- `minBrightness`: 0-1 brightness threshold
- `dateStart/dateEnd`: Date range
- `candidateItems`: Fetched APOD items
- `analysisByKey`: Map of analysis results
- `presets`: Saved search configurations

**Key Features:**
- Real-time filtering
- Preset management
- Surprise me functionality
- Progress tracking for analysis
- Color and subject filtering

#### 2.2.3 CollectionBuilder
**Purpose:** Create and manage themed collections

**State:**
- `collectionItems`: Array of items in collection
- `collectionName`: Auto or manual name
- `theme`: Collection theme
- `analysisByKey`: Analysis cache
- `suggestionCandidates`: AI-suggested items
- `shareUrl`: Generated share link

**Key Features:**
- Drag-and-drop reordering
- AI-powered suggestions
- Multiple export formats (JSON, ZIP, PDF)
- Share URL generation with payload
- Local storage persistence

#### 2.2.4 ForYouFeed
**Purpose:** Personalized recommendations

**State:**
- `items`: Candidate items
- `analysisBySrc`: Analysis cache
- `personalizationTick`: Trigger for updates

**Key Features:**
- Preference learning integration
- Real-time scoring
- Exclude seen items
- Match percentage display
- Profile summary

## 3. Service Layer Architecture

### 3.1 Service Organization

```
services/
├── apodService.js          # NASA APOD API integration
├── imageAnalysis.js        # AI-powered image analysis
├── preferenceLearner.js    # User preference tracking
├── collectionStore.js      # Collection persistence
├── storageService.js       # IndexedDB wrapper
├── styleAnalysis.js        # Style and aesthetic analysis
├── nasaApod.js            # Additional APOD utilities
└── Worker Clients
    ├── pixelAnalysisWorkerClient.js
    ├── colorFilterWorkerClient.js
    └── collectionSuggestionsWorkerClient.js
```

### 3.2 Key Services

#### 3.2.1 apodService
**Responsibilities:**
- Fetch APOD data from NASA API
- Implement caching strategy (localStorage + IndexedDB)
- Batch API requests for efficiency
- Handle rate limiting and retries
- Background sync for new entries

**Key Functions:**
```javascript
fetchAPODByDate(date)
fetchAPODRange(startDate, endDate, count)
fetchRandomAPODs(count)
syncNewApods({ maxLookbackDays })
startBackgroundApodSync({ intervalMs, maxLookbackDays })
```

**Caching Strategy:**
- Two-tier: localStorage (fast) + IndexedDB (persistent)
- TTL: 24 hours for regular, 30 minutes for random
- Batch requests to minimize API calls
- Automatic revalidation for stale data

#### 3.2.2 imageAnalysis
**Responsibilities:**
- Analyze images using TensorFlow.js + MobileNet
- Extract visual features (colors, brightness, complexity)
- Classify subjects
- Calculate mood scores
- Cache analysis results

**Key Functions:**
```javascript
analyzeImage(input, options)
initImageAnalysis({ signal })
deleteImageAnalysisCache(cacheKey)
```

**Analysis Pipeline:**
1. Load image (with CORS proxy in dev)
2. Normalize to square canvas (256x256)
3. Extract pixel features (Web Worker if available):
   - Dominant colors (quantized RGB)
   - Brightness, contrast, complexity
   - Color temperature
4. Classify with MobileNet:
   - Top 5 predictions
   - Map to astronomy subjects
5. Calculate mood scores
6. Cache results (IndexedDB)

**Performance Optimizations:**
- Web Worker for pixel analysis
- Queued processing to prevent blocking
- Abort signal support
- Yield to main thread during processing
- Cached results (30-day TTL)

#### 3.2.3 preferenceLearner
**Responsibilities:**
- Track user interactions
- Learn preferences over time
- Generate personalized recommendations
- Apply time-based decay

**Key Functions:**
```javascript
recordLike({ item, features, liked })
recordView({ item, features, durationMs })
recordSearchQuery(query)
recordCollectionCreated({ name, query })
recommend(items, options)
getProfile()
reset()
```

**Learning Algorithm:**
- Weight-based scoring for moods, palettes, subjects
- Complexity preference tracking
- Time decay (28-day half-life)
- Seen item tracking (max 220 items)
- Multi-factor scoring:
  - Mood alignment (40%)
  - Palette match (20%)
  - Subject relevance (25%)
  - Complexity similarity (15%)

#### 3.2.4 collectionStore
**Responsibilities:**
- Persist collections to localStorage
- Generate shareable URLs
- Encode/decode collection payloads
- Manage collection lifecycle

**Key Functions:**
```javascript
createCollectionId()
upsertCollection(collection)
loadCollection(id)
listCollections()
deleteCollection(id)
encodeCollectionPayload(collection)
decodeCollectionPayload(payload)
```

**Payload Encoding:**
- Base64URL encoding for URL safety
- Compression through JSON minification
- Size limit: 12KB for URL embedding
- Fallback to ID-only sharing

## 4. Data Models

### 4.1 APOD Item
```typescript
interface APODItem {
  date: string;              // YYYY-MM-DD
  title: string;
  url: string;               // Standard resolution
  hdurl?: string;            // High definition
  explanation: string;
  copyright?: string;
  media_type: "image";       // Only images supported
}
```

### 4.2 Image Analysis
```typescript
interface ImageAnalysis {
  dominantColors: Array<{
    hex: string;
    rgb: [number, number, number];
    weight: number;          // 0-1
  }>;
  subjects: string[];        // e.g., ["galaxies", "nebulae"]
  brightness: number;        // 0-1
  temperature: "warm" | "cool";
  complexity: number;        // 0-1
  moods: string[];          // Top 3 moods
  moodScores: {             // All mood scores
    Calming: number;        // 0-100
    Energizing: number;
    Mysterious: number;
    Inspiring: number;
    Cosmic: number;
  };
}
```

### 4.3 Collection
```typescript
interface Collection {
  id: string;
  version: number;
  name: string;
  theme: string;
  createdAt: string;        // ISO timestamp
  updatedAt: string;
  items: APODItem[];
  profile?: CollectionProfile;
}

interface CollectionProfile {
  size: number;
  avgBrightness: number;
  avgComplexity: number;
  warmRatio: number;
  dominantMonth: number | null;
  season: { id: string; label: string };
  eventCounts: Record<string, number>;
  mood: Record<string, number>;
  avgColor: { r: number; g: number; b: number } | null;
  subjects: Array<[string, number]>;
}
```

### 4.4 User Preferences
```typescript
interface UserPreferences {
  version: number;
  createdAt: number;
  updatedAt: number;
  lastDecayAt: number;
  stats: {
    likes: number;
    views: number;
    viewTimeMs: number;
    searches: number;
    collectionsCreated: number;
  };
  weights: {
    moods: Record<string, number>;
    palettes: Record<string, number>;
    subjects: Record<string, number>;
  };
  complexity: {
    mean: number;
    weight: number;
  };
  seen: Record<string, number>;  // itemKey -> timestamp
  collections: Array<{
    id: string;
    kind: string;
    name: string;
    createdAt: number;
  }>;
  limits: {
    maxSeen: number;
    maxCollections: number;
  };
}
```

## 5. Algorithm Design

### 5.1 Mood Classification

#### Mood Definitions
1. **Calming:** Cool tones, low complexity, smooth gradients
2. **Energizing:** Bright, high-contrast, dynamic activity
3. **Mysterious:** Dark tones, complex structure, deep space
4. **Inspiring:** Earth views, vivid celestial scenes
5. **Cosmic:** Abstract patterns, spiral galaxies, phenomena

#### Scoring Algorithm
```javascript
function getMoodConfidenceScores(features) {
  const stats = computeColorStats(features.dominantColors);
  
  return {
    Calming: scoreCalming(features, stats),
    Energizing: scoreEnergizing(features, stats),
    Mysterious: scoreMysterious(features, stats),
    Inspiring: scoreInspiring(features, stats),
    Cosmic: scoreCosmic(features, stats)
  };
}
```

**Color Statistics:**
- Average saturation
- Average luminance
- Contrast (max - min luminance)
- Cool weight (hue 200-290°)
- Dark weight (luminance < 0.25)
- Bright weight (luminance > 0.75)
- Vivid weight (saturation > 0.65)

**Scoring Factors:**
- Color characteristics (35-40%)
- Complexity (20-35%)
- Subject matter (10-25%)
- Brightness/contrast (10-20%)

### 5.2 Collection Similarity Scoring

#### Profile Building
```javascript
function buildCollectionProfile(items, analysisByKey) {
  // Aggregate features
  - Average brightness, complexity
  - Color mixing (weighted average)
  - Mood centroid
  - Dominant month/season
  - Event patterns (meteor showers, eclipses, etc.)
  - Subject frequency
  
  return profile;
}
```

#### Candidate Scoring
```javascript
function scoreCandidateAgainstProfile(candidate, record, profile) {
  const visualScore = 
    0.55 * colorSimilarity +
    0.45 * (0.55 * complexitySimilarity + 0.45 * brightnessSimilarity);
  
  const moodScore = 1 - moodDistance(candidate.moods, profile.mood);
  
  const temporalScore = 
    0.7 * monthSimilarity +
    0.3 * eventAffinity;
  
  return 0.45 * visualScore + 0.35 * moodScore + 0.20 * temporalScore;
}
```

### 5.3 Personalization Algorithm

#### Preference Learning
```javascript
function learnFromFeatures(state, features, strength) {
  // Update mood weights
  for (mood in features.moodScores) {
    weight[mood] += strength * (confidence / 100);
  }
  
  // Update palette preference
  palette = derivePalette(features);
  weight[palette] += strength;
  
  // Update subject preferences
  for (subject in features.subjects) {
    weight[subject] += strength * 0.55;
  }
  
  // Update complexity preference (running average)
  complexity.mean = (complexity.mean * complexity.weight + features.complexity * strength) 
                    / (complexity.weight + strength);
  complexity.weight += strength;
}
```

#### Time Decay
```javascript
function applyDecay(state, now, halfLifeDays) {
  const deltaDays = (now - state.lastDecayAt) / (24 * 60 * 60 * 1000);
  const factor = 0.5 ** (deltaDays / halfLifeDays);
  
  // Apply to all weights
  for (weight in allWeights) {
    weight *= factor;
    if (weight < 0.0005) delete weight;
  }
}
```

#### Recommendation Scoring
```javascript
function scoreWithProfile(profile, features) {
  const moodScore = weightedMoodMatch(profile.moods, features.moodScores);
  const paletteScore = paletteMatch(profile.palettes, features);
  const subjectScore = subjectMatch(profile.subjects, features.subjects);
  const complexityScore = 1 - abs(features.complexity - profile.complexity.mean) * 1.6;
  
  return 0.4 * moodScore + 
         0.2 * paletteScore + 
         0.25 * subjectScore + 
         0.15 * complexityScore;
}
```

## 6. Storage Architecture

### 6.1 IndexedDB Schema

#### Database: `apod-gallery-db`

**Object Stores:**

1. **apod-items**
   - Key: `date` (string, YYYY-MM-DD)
   - Indexes: `date`, `fetchedAt`
   - Data: APODItem + fetchedAt timestamp

2. **image-analysis**
   - Key: `key` (string, typically image URL)
   - Indexes: `createdAt`
   - Data: { key, version, createdAt, features }

3. **sync-state**
   - Key: `key` (string, e.g., "apod-sync")
   - Data: { lastSyncedDate, updatedAt }

### 6.2 localStorage Schema

**Keys:**
- `apod-favorites:v1`: Array of favorite item keys
- `apod-preferences:v1`: UserPreferences object
- `apod-collections:v1`: Map of Collection objects
- `apod-mood-search-presets:v1`: Array of saved search presets
- `apod-cache:v1:*`: Various cache entries with TTL

### 6.3 Service Worker Cache

**Cache Names:**
- `nasa-apod-api`: API responses (NetworkFirst, 14-day expiry)
- `apod-images`: Image files (CacheFirst, 30-day expiry)
- `workbox-precache`: App assets (CacheFirst)

## 7. UI/UX Design

### 7.1 Design System

#### Color Palette
```css
/* Space Theme */
--space-void: #050816;           /* Deep space background */
--space-stardust: #e0e7ff;       /* Light text */
--space-aurora: #a78bfa;         /* Accent color */

/* Mood Colors */
--mood-calming: sky-400;         /* Blue tones */
--mood-energizing: orange-400;   /* Warm, bright */
--mood-mysterious: indigo-400;   /* Deep purple */
--mood-inspiring: emerald-400;   /* Green */
--mood-cosmic: fuchsia-400;      /* Magenta */
```

#### Typography
- Font: System font stack (sans-serif)
- Headings: Bold, tracking-tight
- Body: Regular, leading-relaxed
- Small text: 0.75rem (12px)
- Base: 0.875rem (14px)
- Large: 1.125rem (18px)

#### Spacing
- Base unit: 0.25rem (4px)
- Common: 0.5rem, 1rem, 1.5rem, 2rem
- Sections: 2rem - 4rem

#### Border Radius
- Small: 0.5rem (8px)
- Medium: 0.75rem (12px)
- Large: 1rem (16px)
- XL: 1.5rem (24px)
- 2XL: 2rem (32px)

### 7.2 Layout Patterns

#### Masonry Grid (Gallery)
```css
.gallery {
  columns: 1;              /* Mobile */
  @media (min-width: 640px) { columns: 2; }
  @media (min-width: 1024px) { columns: 3; }
  @media (min-width: 1280px) { columns: 4; }
  gap: 1rem;
}
```

#### Responsive Grid
```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1rem;
}
```

#### Modal Overlay
```css
.modal {
  position: fixed;
  inset: 0;
  z-index: 50;
  background: rgba(0, 0, 0, 0.7);
  backdrop-filter: blur(8px);
}
```

### 7.3 Interaction Patterns

#### Hover Effects
- Scale: 1.01 - 1.03
- Opacity changes: 0.7 - 1.0
- Border color transitions
- Background color shifts

#### Loading States
- Skeleton screens for content
- Spinner for actions
- Progress bars for batch operations
- Shimmer animations

#### Transitions
- Duration: 200-300ms
- Easing: ease-in-out
- Properties: transform, opacity, colors

## 8. Performance Optimization

### 8.1 Code Splitting
- Route-based splitting (if implemented)
- Lazy loading for heavy components
- Dynamic imports for utilities

### 8.2 Image Optimization
- Lazy loading with IntersectionObserver
- Responsive images (url vs hdurl)
- Thumbnail generation
- Progressive loading

### 8.3 Computation Optimization
- Web Workers for:
  - Pixel analysis (CPU-intensive)
  - Color filtering
  - Collection suggestions
- Memoization with useMemo
- Callback stability with useCallback
- Debouncing for search inputs

### 8.4 Rendering Optimization
- React.memo for expensive components
- Virtual scrolling for long lists (react-virtuoso)
- Avoid unnecessary re-renders
- Batch state updates

### 8.5 Caching Strategy
- Multi-tier caching (memory, localStorage, IndexedDB)
- Stale-while-revalidate pattern
- Background sync for fresh data
- Aggressive caching for analysis results

## 9. Error Handling

### 9.1 Error Categories

#### Network Errors
- API unavailable
- Rate limit exceeded
- Timeout
- CORS issues

**Handling:**
- Retry with exponential backoff
- Fallback to cached data
- User-friendly error messages
- Offline mode support

#### Processing Errors
- Image load failure
- Analysis failure
- Worker errors

**Handling:**
- Graceful degradation
- Skip failed items
- Log errors for debugging
- Continue processing remaining items

#### Storage Errors
- Quota exceeded
- IndexedDB unavailable
- localStorage blocked

**Handling:**
- Fallback to memory-only
- Clear old cache entries
- Notify user of limitations

### 9.2 Error UI Patterns
- Toast notifications for transient errors
- Inline error messages for forms
- Error boundaries for component crashes
- Retry buttons for recoverable errors

## 10. Security Considerations

### 10.1 API Key Management
- Store in environment variables
- Never commit to version control
- Support for DEMO_KEY fallback
- Client-side only (no server exposure)

### 10.2 Content Security
- CORS proxy for development
- Whitelist for proxied domains (*.nasa.gov)
- Sanitize user inputs
- No eval() or dangerous HTML

### 10.3 Data Privacy
- All data stored locally
- No server-side tracking
- No third-party analytics
- User-controlled data deletion

## 11. Testing Strategy

### 11.1 Unit Tests
- Utility functions (mood classification, color tools)
- Service layer functions
- Algorithm correctness

### 11.2 Integration Tests
- API integration
- Storage operations
- Worker communication

### 11.3 E2E Tests
- Critical user flows
- Gallery browsing
- Search and filter
- Collection creation

### 11.4 Performance Tests
- Load time benchmarks
- Analysis speed
- Memory usage
- Cache effectiveness

## 12. Deployment

### 12.1 Build Process
```bash
npm run build
```
- Vite production build
- Asset optimization
- Code minification
- Source maps generation

### 12.2 Environment Variables
```
VITE_NASA_API_KEY=your_api_key_here
```

### 12.3 PWA Configuration
- Service worker registration
- Manifest generation
- Icon preparation
- Offline fallback

### 12.4 Hosting Requirements
- Static file hosting
- HTTPS required for PWA
- No server-side processing needed
- CDN recommended for assets

## 13. Monitoring & Analytics

### 13.1 Performance Metrics
- Time to Interactive (TTI)
- First Contentful Paint (FCP)
- Largest Contentful Paint (LCP)
- Cumulative Layout Shift (CLS)

### 13.2 User Metrics (Client-Side)
- Feature usage (stored locally)
- Error rates
- Cache hit rates
- Analysis performance

### 13.3 Browser Console Logging
- Development: Verbose
- Production: Errors only
- Structured logging format

## 14. Accessibility

### 14.1 WCAG Compliance
- Target: WCAG 2.1 Level AA
- Color contrast ratios
- Keyboard navigation
- Screen reader support

### 14.2 Semantic HTML
- Proper heading hierarchy
- Landmark regions
- Form labels
- Button vs link usage

### 14.3 ARIA Attributes
- aria-label for icon buttons
- aria-hidden for decorative elements
- role attributes where needed
- Live regions for dynamic content

## 15. Future Architecture Considerations

### 15.1 Scalability
- Server-side rendering (SSR)
- API gateway for rate limiting
- CDN for image delivery
- Database for user accounts

### 15.2 Features
- Real-time collaboration
- Social features
- Advanced analytics
- Custom ML models

### 15.3 Technical Debt
- TypeScript migration
- Test coverage improvement
- Component library extraction
- Documentation generation
