# Design Document: CreatorOS

## Overview

CreatorOS is a cloud-native Creative Development Environment (CDE) built as a modern web application with a microservices architecture. The system provides content creators with an IDE-like experience for managing multi-platform content creation workflows, powered by AI assistance with persistent memory and file awareness.

### Design Philosophy

1. **File-Centric Architecture**: All content and metadata stored as structured files within Stickers
2. **AI as Copilot**: AI assists but never acts autonomously; human approval required for all modifications
3. **Platform Abstraction**: Clean separation between platform-specific adapters and core business logic
4. **Progressive Enhancement**: Core functionality works without AI; AI features enhance the experience
5. **Scalability First**: Designed for horizontal scaling from day one

### Technology Stack Justification

**Frontend:**
- **React 18** with TypeScript: Industry standard for complex UIs, excellent ecosystem, strong typing
- **TanStack Query**: Declarative data fetching with caching, perfect for file-heavy operations
- **Monaco Editor**: VSCode's editor component, provides IDE-like editing experience
- **Tailwind CSS**: Utility-first CSS for rapid UI development with consistent design system

**Backend:**
- **Node.js with TypeScript**: Unified language with frontend, excellent async I/O for file operations
- **NestJS Framework**: Enterprise-grade architecture with dependency injection, perfect for microservices
- **PostgreSQL 15**: ACID compliance for metadata, JSONB for flexible schemas, excellent performance
- **Redis**: Caching layer for AI responses and session management

**Storage:**
- **AWS S3** (or GCS): Object storage for media files, cost-effective with lifecycle policies
- **PostgreSQL**: Metadata, relationships, version history, user data

**AI/ML:**
- **OpenAI GPT-4**: Primary AI model for text analysis, generation, and reasoning
- **Anthropic Claude 3**: Fallback model for long-context operations (200K tokens)
- **Whisper API**: Audio transcription for video/podcast content
- **Custom ML Models**: Video analysis (silence detection, highlight extraction) using PyTorch

**Infrastructure:**
- **AWS ECS Fargate**: Containerized microservices with auto-scaling, no server management
- **AWS RDS PostgreSQL**: Managed database with automated backups and read replicas
- **AWS ElastiCache Redis**: Managed caching layer
- **AWS CloudFront**: CDN for static assets and media delivery
- **AWS Lambda**: Serverless functions for event-driven processing (webhooks, scheduled jobs)

**Observability:**
- **DataDog**: Distributed tracing, metrics, logs, APM
- **Sentry**: Error tracking and performance monitoring
- **AWS CloudWatch**: Infrastructure metrics and alarms

---

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        WebApp[React Web Application]
    end
    
    subgraph "API Gateway Layer"
        Gateway[API Gateway + Auth]
    end
    
    subgraph "Application Services"
        WorkspaceService[Workspace Service]
        StickerService[Sticker Service]
        FileService[File Service]
        AIService[AI Service]
        AnalyticsService[Analytics Service]
        PlatformService[Platform Integration Service]
    end
    
    subgraph "AI Processing Layer"
        ThinkingEngine[Thinking Engine]
        EditingEngine[Editing Engine]
        PerformanceEngine[Performance Engine]
        AdaptationEngine[Adaptation Engine]
        ResearchEngine[Research Engine]
    end
    
    subgraph "Data Layer"
        PostgreSQL[(PostgreSQL)]
        Redis[(Redis Cache)]
        S3[(S3 Object Storage)]
    end
    
    subgraph "External Services"
        OpenAI[OpenAI API]
        Anthropic[Anthropic API]
        YouTube[YouTube API]
        Instagram[Instagram API]
        Twitter[X API]
        LinkedIn[LinkedIn API]
    end
    
    WebApp --> Gateway
    Gateway --> WorkspaceService
    Gateway --> StickerService
    Gateway --> FileService
    Gateway --> AIService
    Gateway --> AnalyticsService
    Gateway --> PlatformService
    
    AIService --> ThinkingEngine
    AIService --> EditingEngine
    AIService --> PerformanceEngine
    AIService --> AdaptationEngine
    AIService --> ResearchEngine
    
    WorkspaceService --> PostgreSQL
    StickerService --> PostgreSQL
    FileService --> S3
    FileService --> PostgreSQL
    AIService --> Redis
    AIService --> OpenAI
    AIService --> Anthropic
    
    PlatformService --> YouTube
    PlatformService --> Instagram
    PlatformService --> Twitter
    PlatformService --> LinkedIn
    
    AnalyticsService --> PlatformService
    AnalyticsService --> PostgreSQL
```

### Service Responsibilities

**Workspace Service**
- CRUD operations for Workspaces
- Platform-specific configuration management
- Workspace state persistence and restoration

**Sticker Service**
- CRUD operations for Stickers (content units)
- File slot management and organization
- Tagging, search, and filtering
- Version history tracking

**File Service**
- File upload/download with resumable support
- File storage orchestration (S3)
- File metadata management (PostgreSQL)
- Thumbnail generation and preview creation
- File validation and virus scanning

**AI Service**
- Request routing to appropriate AI engines
- Context management and token budget allocation
- Response caching and deduplication
- Confidence scoring and explainability
- Human-in-the-loop approval workflows

**Analytics Service**
- Platform API integration for metrics
- Data aggregation and normalization
- Performance dashboard generation
- Trend analysis and reporting

**Platform Integration Service**
- OAuth flow management for all platforms
- API abstraction layer with unified interface
- Rate limit management and request batching
- Webhook receivers for platform events
- Data synchronization and reconciliation

---

## Components and Interfaces

### Core Data Models

#### Workspace Model

```typescript
interface Workspace {
  id: string;                    // UUID
  userId: string;                // Owner reference
  platform: Platform;            // YouTube | Instagram | X | LinkedIn | Reddit | Podcast
  name: string;                  // User-defined name
  configuration: PlatformConfig; // Platform-specific settings
  createdAt: Date;
  updatedAt: Date;
  state: WorkspaceState;         // UI state (scroll position, open files, etc.)
}

interface WorkspaceState {
  scrollPosition: number;
  openStickerIds: string[];
  selectedStickerId: string | null;
  viewMode: 'grid' | 'list' | 'calendar';
}

type Platform = 'youtube' | 'instagram' | 'x' | 'linkedin' | 'reddit' | 'podcast';

interface PlatformConfig {
  apiCredentials?: OAuthCredentials;
  defaultSettings: Record<string, any>;
  customTemplates: Template[];
}
```

#### Sticker Model

```typescript
interface Sticker {
  id: string;                    // UUID
  workspaceId: string;           // Parent workspace
  userId: string;                // Owner reference
  name: string;                  // User-defined name
  status: StickerStatus;         // Draft | InProgress | Review | Published | Archived
  tags: string[];                // User-defined tags
  files: FileSlot[];             // Associated files
  metadata: StickerMetadata;     // Performance data, dates, etc.
  createdAt: Date;
  updatedAt: Date;
  publishedAt: Date | null;
}

type StickerStatus = 'draft' | 'in_progress' | 'review' | 'published' | 'archived';

interface FileSlot {
  slotType: FileSlotType;        // script | hook | storyboard | strategy | asset | analytics
  files: FileReference[];        // Multiple versions/variants
}

type FileSlotType = 'script' | 'hook' | 'storyboard' | 'strategy' | 'asset' | 'analytics' | 'transcript';

interface FileReference {
  fileId: string;                // Reference to File entity
  version: number;               // Version number
  isPrimary: boolean;            // Primary version flag
  createdAt: Date;
}

interface StickerMetadata {
  topic: string;
  targetAudience: string;
  estimatedDuration: number;     // seconds
  actualDuration: number | null; // seconds
  performanceMetrics: PerformanceMetrics | null;
  scheduledPublishDate: Date | null;
}

interface PerformanceMetrics {
  views: number;
  likes: number;
  comments: number;
  shares: number;
  ctr: number;                   // Click-through rate
  avgWatchTime: number;          // seconds
  retentionCurve: number[];      // Retention at 10s intervals
}
```

#### File Model

```typescript
interface File {
  id: string;                    // UUID
  userId: string;                // Owner reference
  stickerId: string;             // Parent sticker
  name: string;                  // Original filename
  mimeType: string;              // MIME type
  size: number;                  // Bytes
  storageKey: string;            // S3 key
  storageBucket: string;         // S3 bucket
  checksum: string;              // SHA-256 hash
  metadata: FileMetadata;
  versions: FileVersion[];       // Version history
  createdAt: Date;
  updatedAt: Date;
}

interface FileMetadata {
  width?: number;                // For images/videos
  height?: number;               // For images/videos
  duration?: number;             // For audio/video (seconds)
  frameRate?: number;            // For videos
  bitrate?: number;              // For audio/video
  codec?: string;                // For audio/video
  thumbnailKey?: string;         // S3 key for thumbnail
}

interface FileVersion {
  version: number;
  storageKey: string;
  checksum: string;
  size: number;
  createdAt: Date;
  createdBy: 'user' | 'ai';      // Attribution
  changeDescription: string;
}
```

#### AI Context Model

```typescript
interface AIContext {
  id: string;                    // UUID
  userId: string;                // Owner reference
  stickerId: string;             // Associated sticker
  conversationHistory: Message[];
  fileContext: FileContext[];    // Loaded files
  memoryLayers: MemoryLayers;
  tokenUsage: TokenUsage;
  createdAt: Date;
  updatedAt: Date;
  expiresAt: Date;               // Auto-cleanup after 90 days
}

interface Message {
  role: 'user' | 'assistant' | 'system';
  content: string;
  timestamp: Date;
  metadata: MessageMetadata;
}

interface MessageMetadata {
  fileReferences: string[];      // Referenced file IDs
  confidenceScore?: number;      // For AI responses
  modelUsed?: string;            // Model identifier
  tokenCount: number;
}

interface FileContext {
  fileId: string;
  fileName: string;
  content: string;               // File content (truncated if needed)
  tokenCount: number;
  loadedAt: Date;
}

interface MemoryLayers {
  conversationMemory: string[];  // Key insights from conversation
  projectMemory: ProjectMemory;  // Patterns from this sticker
  workspaceMemory: WorkspaceMemory; // Platform-level patterns
  creatorIdentity: CreatorIdentity; // User-level profile
}

interface ProjectMemory {
  contentThemes: string[];
  successfulFormats: string[];
  userPreferences: Record<string, any>;
}

interface WorkspaceMemory {
  platformStrategy: string;
  performanceBaselines: PerformanceMetrics;
  audienceInsights: string[];
}

interface CreatorIdentity {
  voice: string;                 // Writing style description
  style: string;                 // Visual/content style
  values: string[];              // Core values
  audienceCharacteristics: string[];
}

interface TokenUsage {
  inputTokens: number;
  outputTokens: number;
  totalTokens: number;
  estimatedCost: number;         // USD
}
```

### API Interfaces

#### Workspace API

```typescript
interface WorkspaceAPI {
  // Create new workspace
  createWorkspace(request: CreateWorkspaceRequest): Promise<Workspace>;
  
  // Get workspace by ID
  getWorkspace(workspaceId: string): Promise<Workspace>;
  
  // List user's workspaces
  listWorkspaces(userId: string): Promise<Workspace[]>;
  
  // Update workspace
  updateWorkspace(workspaceId: string, updates: Partial<Workspace>): Promise<Workspace>;
  
  // Delete workspace
  deleteWorkspace(workspaceId: string): Promise<void>;
  
  // Save workspace state
  saveWorkspaceState(workspaceId: string, state: WorkspaceState): Promise<void>;
}

interface CreateWorkspaceRequest {
  platform: Platform;
  name: string;
  configuration?: Partial<PlatformConfig>;
}
```

#### Sticker API

```typescript
interface StickerAPI {
  // Create new sticker
  createSticker(request: CreateStickerRequest): Promise<Sticker>;
  
  // Get sticker by ID
  getSticker(stickerId: string): Promise<Sticker>;
  
  // List stickers in workspace
  listStickers(workspaceId: string, filters?: StickerFilters): Promise<PaginatedResult<Sticker>>;
  
  // Update sticker
  updateSticker(stickerId: string, updates: Partial<Sticker>): Promise<Sticker>;
  
  // Delete sticker
  deleteSticker(stickerId: string): Promise<void>;
  
  // Search stickers
  searchStickers(query: SearchQuery): Promise<PaginatedResult<Sticker>>;
}

interface CreateStickerRequest {
  workspaceId: string;
  name: string;
  tags?: string[];
  metadata?: Partial<StickerMetadata>;
}

interface StickerFilters {
  status?: StickerStatus[];
  tags?: string[];
  dateRange?: { start: Date; end: Date };
}

interface SearchQuery {
  userId: string;
  query: string;
  filters?: StickerFilters;
  pagination: { page: number; pageSize: number };
}

interface PaginatedResult<T> {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
  hasMore: boolean;
}
```

#### File API

```typescript
interface FileAPI {
  // Upload file
  uploadFile(request: UploadFileRequest): Promise<UploadSession>;
  
  // Resume upload
  resumeUpload(sessionId: string, chunk: Buffer, offset: number): Promise<UploadProgress>;
  
  // Complete upload
  completeUpload(sessionId: string): Promise<File>;
  
  // Download file
  downloadFile(fileId: string): Promise<DownloadURL>;
  
  // Get file metadata
  getFile(fileId: string): Promise<File>;
  
  // Update file
  updateFile(fileId: string, content: Buffer): Promise<File>;
  
  // Delete file
  deleteFile(fileId: string): Promise<void>;
  
  // Get file versions
  getFileVersions(fileId: string): Promise<FileVersion[]>;
  
  // Restore file version
  restoreFileVersion(fileId: string, version: number): Promise<File>;
}

interface UploadFileRequest {
  stickerId: string;
  slotType: FileSlotType;
  fileName: string;
  mimeType: string;
  size: number;
  checksum: string;
}

interface UploadSession {
  sessionId: string;
  uploadURL: string;
  expiresAt: Date;
}

interface UploadProgress {
  bytesUploaded: number;
  totalBytes: number;
  percentComplete: number;
}

interface DownloadURL {
  url: string;
  expiresAt: Date;
}
```

#### AI Service API

```typescript
interface AIServiceAPI {
  // Analyze content structure
  analyzeStructure(request: AnalyzeStructureRequest): Promise<StructureAnalysis>;
  
  // Generate hooks
  generateHooks(request: GenerateHooksRequest): Promise<HookSuggestions>;
  
  // Analyze video/audio
  analyzeMedia(request: AnalyzeMediaRequest): Promise<MediaAnalysis>;
  
  // Predict performance
  predictPerformance(request: PredictPerformanceRequest): Promise<PerformancePrediction>;
  
  // Adapt content for platform
  adaptContent(request: AdaptContentRequest): Promise<AdaptedContent>;
  
  // Chat with AI panel
  chat(request: ChatRequest): Promise<ChatResponse>;
  
  // Apply AI suggestion
  applySuggestion(request: ApplySuggestionRequest): Promise<ApplyResult>;
}

interface AnalyzeStructureRequest {
  stickerId: string;
  fileId: string;              // Script file
  platform: Platform;
}

interface StructureAnalysis {
  confidenceScore: number;     // 0-100
  narrativeStructure: {
    opening: string;
    body: string[];
    conclusion: string;
  };
  pacingIssues: Issue[];
  recommendations: Recommendation[];
  reasoning: string;
}

interface Issue {
  type: 'pacing' | 'clarity' | 'structure' | 'engagement';
  severity: 'low' | 'medium' | 'high';
  location: { start: number; end: number }; // Character positions
  description: string;
  suggestion: string;
}

interface Recommendation {
  type: string;
  description: string;
  impact: 'low' | 'medium' | 'high';
  reasoning: string;
}

interface GenerateHooksRequest {
  stickerId: string;
  contentSummary: string;
  platform: Platform;
  count: number;               // Number of variations
}

interface HookSuggestions {
  hooks: Hook[];
  confidenceScore: number;
  reasoning: string;
}

interface Hook {
  text: string;
  strength: number;            // 0-100
  rationale: string;
  targetAudience: string;
}

interface AnalyzeMediaRequest {
  stickerId: string;
  fileId: string;              // Video/audio file
  analysisTypes: ('silence' | 'fillers' | 'highlights' | 'transcription')[];
}

interface MediaAnalysis {
  duration: number;            // seconds
  silenceSegments: TimeSegment[];
  fillerWords: FillerWord[];
  highlights: Highlight[];
  transcription?: Transcription;
  timeline: TimelineVisualization;
}

interface TimeSegment {
  start: number;               // seconds
  end: number;                 // seconds
  duration: number;            // seconds
}

interface FillerWord {
  word: string;
  timestamp: number;           // seconds
  confidence: number;
}

interface Highlight {
  start: number;               // seconds
  end: number;                 // seconds
  score: number;               // 0-100
  reason: string;
}

interface Transcription {
  text: string;
  segments: TranscriptionSegment[];
}

interface TranscriptionSegment {
  text: string;
  start: number;
  end: number;
  confidence: number;
}

interface TimelineVisualization {
  // Data structure for visual timeline rendering
  segments: {
    type: 'silence' | 'filler' | 'highlight' | 'normal';
    start: number;
    end: number;
    metadata: Record<string, any>;
  }[];
}

interface PredictPerformanceRequest {
  stickerId: string;
  thumbnailFileId?: string;
  title: string;
  scriptFileId?: string;
  platform: Platform;
}

interface PerformancePrediction {
  confidenceScore: number;
  estimatedCTR: {
    value: number;             // Percentage
    confidenceInterval: [number, number];
  };
  estimatedRetention: {
    curve: number[];           // Retention at 10s intervals
    avgWatchTime: number;      // seconds
  };
  hookStrength: {
    score: number;             // 0-100
    improvements: string[];
  };
  comparisonToBaseline: {
    ctrDelta: number;          // Percentage points
    retentionDelta: number;    // Percentage points
  };
  reasoning: string;
}

interface AdaptContentRequest {
  sourceStickerI: string;
  targetPlatform: Platform;
  adaptationTypes: ('format' | 'tone' | 'metadata' | 'clips')[];
}

interface AdaptedContent {
  format: FormatAdaptation;
  tone: ToneAdaptation;
  metadata: MetadataAdaptation;
  clips: ClipSuggestion[];
}

interface FormatAdaptation {
  targetAspectRatio: string;   // "16:9", "9:16", "1:1", "4:5"
  targetDuration: number;      // seconds
  cropSuggestions: CropRegion[];
}

interface CropRegion {
  x: number;
  y: number;
  width: number;
  height: number;
  timestamp: number;           // For video
}

interface ToneAdaptation {
  originalTone: string;
  targetTone: string;
  adaptedScript: string;
  changes: ToneChange[];
}

interface ToneChange {
  original: string;
  adapted: string;
  reason: string;
}

interface MetadataAdaptation {
  title: string;
  description: string;
  hashtags: string[];
  captions: string;
}

interface ClipSuggestion {
  start: number;               // seconds
  end: number;                 // seconds
  score: number;               // 0-100
  reason: string;
  suggestedTitle: string;
}

interface ChatRequest {
  stickerId: string;
  message: string;
  fileReferences: string[];    // @file references
  contextId?: string;          // Resume existing conversation
}

interface ChatResponse {
  contextId: string;
  message: string;
  confidenceScore: number;
  fileReferences: FileReference[];
  suggestions: Suggestion[];
  tokenUsage: TokenUsage;
}

interface Suggestion {
  type: 'edit' | 'create' | 'delete';
  targetFileId: string;
  diff: string;                // Unified diff format
  description: string;
  confidenceScore: number;
}

interface ApplySuggestionRequest {
  suggestionId: string;
  approved: boolean;
}

interface ApplyResult {
  success: boolean;
  updatedFile: File;
  backupVersion: number;
}
```

---

## Data Models

### Database Schema (PostgreSQL)

```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255),
  oauth_provider VARCHAR(50),
  oauth_id VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  deleted_at TIMESTAMP
);

-- Workspaces table
CREATE TABLE workspaces (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  platform VARCHAR(50) NOT NULL,
  name VARCHAR(255) NOT NULL,
  configuration JSONB DEFAULT '{}',
  state JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_workspaces_user_id (user_id),
  INDEX idx_workspaces_platform (platform)
);

-- Stickers table
CREATE TABLE stickers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID NOT NULL REFERENCES workspaces(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  status VARCHAR(50) NOT NULL DEFAULT 'draft',
  tags TEXT[] DEFAULT '{}',
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  published_at TIMESTAMP,
  INDEX idx_stickers_workspace_id (workspace_id),
  INDEX idx_stickers_user_id (user_id),
  INDEX idx_stickers_status (status),
  INDEX idx_stickers_tags USING GIN(tags)
);

-- Files table
CREATE TABLE files (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  sticker_id UUID NOT NULL REFERENCES stickers(id) ON DELETE CASCADE,
  slot_type VARCHAR(50) NOT NULL,
  name VARCHAR(255) NOT NULL,
  mime_type VARCHAR(100) NOT NULL,
  size BIGINT NOT NULL,
  storage_key VARCHAR(500) NOT NULL,
  storage_bucket VARCHAR(255) NOT NULL,
  checksum VARCHAR(64) NOT NULL,
  metadata JSONB DEFAULT '{}',
  version INTEGER DEFAULT 1,
  is_primary BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  created_by VARCHAR(20) DEFAULT 'user',
  INDEX idx_files_sticker_id (sticker_id),
  INDEX idx_files_user_id (user_id),
  INDEX idx_files_slot_type (slot_type)
);

-- File versions table
CREATE TABLE file_versions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  file_id UUID NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  version INTEGER NOT NULL,
  storage_key VARCHAR(500) NOT NULL,
  checksum VARCHAR(64) NOT NULL,
  size BIGINT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  created_by VARCHAR(20) DEFAULT 'user',
  change_description TEXT,
  INDEX idx_file_versions_file_id (file_id),
  UNIQUE(file_id, version)
);

-- AI contexts table
CREATE TABLE ai_contexts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  sticker_id UUID NOT NULL REFERENCES stickers(id) ON DELETE CASCADE,
  conversation_history JSONB DEFAULT '[]',
  file_context JSONB DEFAULT '[]',
  memory_layers JSONB DEFAULT '{}',
  token_usage JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP DEFAULT NOW() + INTERVAL '90 days',
  INDEX idx_ai_contexts_sticker_id (sticker_id),
  INDEX idx_ai_contexts_user_id (user_id),
  INDEX idx_ai_contexts_expires_at (expires_at)
);

-- Platform credentials table
CREATE TABLE platform_credentials (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  platform VARCHAR(50) NOT NULL,
  access_token TEXT NOT NULL,
  refresh_token TEXT,
  token_expires_at TIMESTAMP,
  scopes TEXT[],
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, platform)
);

-- Audit logs table
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE SET NULL,
  action VARCHAR(100) NOT NULL,
  resource_type VARCHAR(50) NOT NULL,
  resource_id UUID,
  metadata JSONB DEFAULT '{}',
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_audit_logs_user_id (user_id),
  INDEX idx_audit_logs_resource (resource_type, resource_id),
  INDEX idx_audit_logs_created_at (created_at)
);
```

### Storage Structure (S3)

```
s3://creator-os-storage/
├── users/
│   └── {user_id}/
│       ├── stickers/
│       │   └── {sticker_id}/
│       │       ├── scripts/
│       │       │   └── {file_id}_v{version}.{ext}
│       │       ├── hooks/
│       │       │   └── {file_id}_v{version}.{ext}
│       │       ├── storyboards/
│       │       │   └── {file_id}_v{version}.{ext}
│       │       ├── assets/
│       │       │   ├── videos/
│       │       │   │   └── {file_id}_v{version}.{ext}
│       │       │   ├── audio/
│       │       │   │   └── {file_id}_v{version}.{ext}
│       │       │   └── images/
│       │       │       └── {file_id}_v{version}.{ext}
│       │       ├── analytics/
│       │       │   └── {file_id}_v{version}.json
│       │       └── thumbnails/
│       │           └── {file_id}_thumb.jpg
│       └── backups/
│           └── {file_id}_backup_{timestamp}.{ext}
└── temp/
    └── uploads/
        └── {session_id}/
            └── chunks/
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, I need to analyze the acceptance criteria from the requirements document to determine which are testable as properties, examples, or edge cases.


### Property 1: Workspace Creation for Valid Platforms
*For any* valid platform type (YouTube, Instagram, X, LinkedIn, Reddit, Podcast), creating a workspace should succeed and return a workspace object with that platform type.
**Validates: Requirements 1.1**

### Property 2: Platform-Specific Template Initialization
*For any* platform type, creating a workspace should initialize it with the correct platform-specific template structure and configuration fields.
**Validates: Requirements 1.2**

### Property 3: Workspace State Round-Trip Preservation
*For any* workspace state (scroll position, open files, selected sticker), saving the state, switching away, and switching back should preserve the exact state.
**Validates: Requirements 1.3, 1.5**

### Property 4: Complete Item Display
*For any* workspace or sticker with associated items (stickers in workspace, files in sticker), viewing should return all associated items in the response.
**Validates: Requirements 1.4, 2.3**

### Property 5: Sticker Initialization with Required Slots
*For any* sticker creation request, the created sticker should contain file slots for all required types: script, hook, storyboard, strategy, assets, and analytics.
**Validates: Requirements 2.1**

### Property 6: File Attachment Within Limits
*For any* valid file (text, video, audio, image, JSON) with size under the type-specific limit, attaching to a sticker should succeed.
**Validates: Requirements 2.2, 11.1, 11.2**

### Property 7: Version History Tracking with Attribution
*For any* file modification, a new version entry should be created in version history with timestamp and attribution (user or AI).
**Validates: Requirements 2.4, 13.5**

### Property 8: Search Returns Tagged Items
*For any* sticker with specific tags, searching by those tags should include that sticker in the results.
**Validates: Requirements 2.5**

### Property 9: Thinking Engine Produces Minimum Hook Count
*For any* valid content input, the Thinking Engine should generate at least 5 hook variations.
**Validates: Requirements 4.2**

### Property 10: Analysis Results Include Line References
*For any* content analysis result containing issues or recommendations, each issue should include specific line references (start and end positions).
**Validates: Requirements 4.3**

### Property 11: Confidence Scores Within Valid Range
*For any* AI-generated output with a confidence score (hook validation, performance prediction, etc.), the score should be between 0 and 100 inclusive.
**Validates: Requirements 4.4**

### Property 12: Silence Detection Accuracy
*For any* audio/video file with known silence segments exceeding 1 second, the Editing Engine should detect those segments with timestamps within ±0.5 seconds.
**Validates: Requirements 5.1**

### Property 13: Filler Word Detection
*For any* transcript containing known filler words (um, uh, like, you know), the Editing Engine should identify them with timestamps and correct frequency counts.
**Validates: Requirements 5.2**

### Property 14: Highlight Extraction Format
*For any* media file, highlight extraction should return a list of highlights where each highlight has start time, end time, score (0-100), and reason fields.
**Validates: Requirements 5.3**

### Property 15: Context Loading from Sticker Files
*For any* sticker with associated files, opening the sticker in the AI Panel should load file context containing content from all files (up to token limit).
**Validates: Requirements 9.2**

### Property 16: File Reference Parsing
*For any* message containing @file syntax with a valid file name, the system should parse and link the file reference correctly.
**Validates: Requirements 9.3**

### Property 17: AI Suggestions Include Citations
*For any* AI-generated suggestion or recommendation, it should include citations with specific file IDs and line numbers.
**Validates: Requirements 9.4, 13.1**

### Property 18: Edit Application with Backup
*For any* approved AI edit suggestion, applying it should create a backup of the original file before modification.
**Validates: Requirements 13.3**

### Property 19: Edit Undo Round-Trip
*For any* AI-applied file change, undoing the change should restore the file to its exact previous state (round-trip property).
**Validates: Requirements 13.4**

### Property 20: Atomic File Updates
*For any* file update operation, the file should be completely updated or remain unchanged - no partial updates should occur (atomicity).
**Validates: Requirements 13.2**

### Property 21: Transcript Timestamp Preservation
*For any* transcript file (SRT, VTT) with timestamps, importing and then exporting should preserve all timestamps exactly (round-trip property).
**Validates: Requirements 11.7**

### Property 22: Format Preservation Round-Trip
*For any* script with formatting (bold, italic, headings), exporting to a format (PDF, DOCX) and re-importing should preserve the formatting structure.
**Validates: Requirements 12.1**

### Property 23: Video Export Aspect Ratio Correctness
*For any* video export request with a target aspect ratio (16:9, 9:16, 1:1, 4:5), the exported video should have that exact aspect ratio within ±1% tolerance.
**Validates: Requirements 12.4**

### Property 24: Resumable Upload Completion
*For any* file upload that is paused and resumed, the final uploaded file should have the same checksum as the original file (upload integrity).
**Validates: Requirements 11.2**

---

## Error Handling

### Error Categories

**Client Errors (4xx)**
- **400 Bad Request**: Invalid input data, malformed requests
- **401 Unauthorized**: Missing or invalid authentication
- **403 Forbidden**: Insufficient permissions
- **404 Not Found**: Resource does not exist
- **409 Conflict**: Resource state conflict (e.g., duplicate workspace)
- **413 Payload Too Large**: File size exceeds limits
- **429 Too Many Requests**: Rate limit exceeded

**Server Errors (5xx)**
- **500 Internal Server Error**: Unexpected server error
- **502 Bad Gateway**: External service failure (AI API, platform API)
- **503 Service Unavailable**: Service temporarily unavailable
- **504 Gateway Timeout**: External service timeout

### Error Response Format

```typescript
interface ErrorResponse {
  error: {
    code: string;              // Machine-readable error code
    message: string;           // Human-readable error message
    details?: any;             // Additional error context
    requestId: string;         // Request ID for debugging
    timestamp: string;         // ISO 8601 timestamp
  };
}
```

### Error Handling Strategies

**File Upload Errors**
- Checksum mismatch → Reject upload, request retry
- Size limit exceeded → Reject with clear limit message
- Unsupported format → Reject with list of supported formats
- Network interruption → Support resumable upload from last chunk

**AI Service Errors**
- Primary model failure → Automatic fallback to backup model
- Token limit exceeded → Truncate context with priority (recent > relevant > old)
- Timeout → Return partial results if available, otherwise error
- Rate limit → Queue request with estimated wait time

**Platform API Errors**
- Rate limit → Implement exponential backoff, queue requests
- OAuth token expired → Automatic refresh, retry request
- API unavailable → Return cached data with staleness indicator
- Data mismatch → Log discrepancy, use fallback defaults

**Database Errors**
- Connection failure → Retry with exponential backoff (max 3 attempts)
- Deadlock → Automatic retry with randomized delay
- Constraint violation → Return clear validation error
- Query timeout → Cancel query, return error

**Storage Errors**
- S3 upload failure → Retry with exponential backoff
- Insufficient storage → Alert user, suggest cleanup
- Corrupted file → Detect via checksum, reject with error

### Circuit Breaker Pattern

Implement circuit breakers for external services:

```typescript
interface CircuitBreaker {
  state: 'closed' | 'open' | 'half-open';
  failureThreshold: number;    // 50% error rate
  cooldownPeriod: number;      // 60 seconds
  successThreshold: number;    // 3 consecutive successes to close
}
```

**States:**
- **Closed**: Normal operation, requests pass through
- **Open**: Too many failures, requests fail immediately
- **Half-Open**: Testing if service recovered, limited requests allowed

### Graceful Degradation

**AI Panel Unavailable**
- Disable AI features
- Show cached suggestions if available
- Allow manual editing without AI assistance

**Platform API Unavailable**
- Show cached analytics data with staleness warning
- Disable real-time sync
- Queue operations for later sync

**Database Read Replica Unavailable**
- Route reads to primary database
- Accept increased latency
- Alert operations team

---

## Testing Strategy

### Dual Testing Approach

CreatorOS requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Verify specific examples, edge cases, and error conditions
- Specific file format validations
- Error handling paths
- Integration points between services
- Edge cases (empty files, maximum sizes, special characters)

**Property Tests**: Verify universal properties across all inputs
- Round-trip properties (state preservation, format conversion)
- Invariants (file integrity, data consistency)
- Universal rules (all AI outputs have confidence scores)
- Comprehensive input coverage through randomization

### Property-Based Testing Configuration

**Framework Selection:**
- **TypeScript/JavaScript**: fast-check library
- **Python** (for ML models): Hypothesis library

**Test Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `Feature: creator-os, Property {number}: {property_text}`

**Example Property Test Structure:**

```typescript
import fc from 'fast-check';

describe('Feature: creator-os, Property 1: Workspace Creation for Valid Platforms', () => {
  it('should create workspace for any valid platform', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.constantFrom('youtube', 'instagram', 'x', 'linkedin', 'reddit', 'podcast'),
        async (platform) => {
          const workspace = await workspaceService.createWorkspace({
            platform,
            name: `Test ${platform} workspace`,
          });
          
          expect(workspace).toBeDefined();
          expect(workspace.platform).toBe(platform);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Unit Testing Balance

- Focus unit tests on specific examples and edge cases
- Avoid writing too many unit tests for scenarios covered by properties
- Unit tests should focus on:
  - Specific error conditions (invalid file formats, size limits)
  - Integration between services (API gateway → service → database)
  - Edge cases (empty stickers, maximum file counts)
  - Platform-specific behavior differences

### Test Coverage Goals

- **Unit Test Coverage**: 80% line coverage minimum
- **Property Test Coverage**: All 24 correctness properties implemented
- **Integration Test Coverage**: All API endpoints tested
- **E2E Test Coverage**: Critical user flows (create workspace → create sticker → upload file → AI analysis)

### Testing Pyramid

```
        /\
       /E2E\          10% - Critical user flows
      /------\
     /  API   \       20% - Service integration
    /----------\
   / Property   \     30% - Universal properties
  /--------------\
 /   Unit Tests   \   40% - Specific cases
/------------------\
```

### AI Model Testing

**Thinking Engine Tests:**
- Property: Hook generation count (min 5)
- Property: Confidence scores in range (0-100)
- Unit: Specific narrative structures (hero's journey, problem-solution)
- Unit: Platform-specific hook styles

**Editing Engine Tests:**
- Property: Silence detection accuracy (±0.5s)
- Property: Filler word detection completeness
- Unit: Specific audio formats (MP3, WAV, AAC)
- Unit: Edge cases (very short files, no speech)

**Performance Engine Tests:**
- Property: Confidence intervals provided for all predictions
- Property: Predictions within reasonable bounds (CTR 0-100%)
- Unit: Specific thumbnail/title combinations
- Unit: Historical data edge cases (new users, no history)

### Continuous Integration

**Pre-commit Hooks:**
- Run unit tests for changed files
- Run linting and type checking
- Run fast property tests (10 iterations)

**CI Pipeline:**
- Run all unit tests
- Run all property tests (100 iterations)
- Run integration tests
- Run E2E tests on staging environment
- Generate coverage reports
- Run security scans (SAST, dependency audit)

**Deployment Gates:**
- All tests must pass
- Coverage must meet thresholds (80% unit, 100% property)
- No critical security vulnerabilities
- Performance benchmarks met (API latency <500ms p95)

---

## Security Considerations

### Authentication and Authorization

**Authentication:**
- JWT tokens with 1-hour expiration
- Refresh tokens with 30-day expiration
- Multi-factor authentication support (TOTP, SMS, hardware keys)
- OAuth 2.0 for platform integrations

**Authorization:**
- Row-level security in PostgreSQL
- User can only access their own workspaces/stickers
- Service-to-service authentication via API keys
- Role-based access control for team features (future)

### Data Protection

**Encryption:**
- At rest: AES-256 encryption for all files in S3
- In transit: TLS 1.3 for all API communication
- Database: Encrypted RDS with encryption at rest
- Key management: AWS KMS with automatic rotation

**Data Isolation:**
- Separate S3 buckets per user (logical isolation)
- Database row-level security policies
- No cross-user data access in application logic
- Audit logs for all data access

### Input Validation

**File Uploads:**
- MIME type validation
- File size limits enforced
- Virus scanning (ClamAV integration)
- Checksum verification
- Content-type header validation

**API Inputs:**
- JSON schema validation
- SQL injection prevention (parameterized queries)
- XSS prevention (output encoding)
- CSRF protection (SameSite cookies)
- Rate limiting per user/IP

### AI Safety

**Prompt Injection Prevention:**
- System prompts isolated from user input
- Input sanitization for AI requests
- Output validation and filtering
- Confidence scoring for all AI outputs

**Data Privacy:**
- User data not used for model training without consent
- AI requests logged but content encrypted
- PII detection and redaction in logs
- Compliance with AI regulations (EU AI Act readiness)

### Secrets Management

- Environment variables for configuration
- AWS Secrets Manager for API keys
- Automatic secret rotation (90 days)
- No secrets in code or logs
- Encrypted secrets in CI/CD pipelines

---

## Performance Optimization

### Caching Strategy

**Redis Caching:**
- AI responses cached for 24 hours (keyed by content hash)
- User sessions cached for session duration
- Platform API responses cached for 1 hour
- File metadata cached for 5 minutes

**CDN Caching:**
- Static assets cached for 1 year (with versioning)
- Media files cached for 30 days
- Thumbnails cached for 7 days
- API responses not cached (dynamic content)

### Database Optimization

**Indexing:**
- B-tree indexes on foreign keys
- GIN indexes on JSONB fields
- Full-text search indexes on content fields
- Partial indexes for common queries (e.g., active stickers)

**Query Optimization:**
- Use read replicas for analytics queries
- Implement connection pooling (max 100 connections)
- Use prepared statements for repeated queries
- Implement query result pagination

**Data Archival:**
- Move stickers older than 2 years to cold storage
- Archive AI contexts after 90 days
- Compress old file versions
- Implement soft deletes with cleanup jobs

### Media Processing Optimization

**Video Processing:**
- Use GPU instances for video analysis
- Implement parallel processing for long videos
- Generate thumbnails asynchronously
- Use adaptive bitrate encoding

**Audio Processing:**
- Batch transcription requests
- Use streaming for real-time analysis
- Compress audio before storage
- Cache transcription results

### API Performance

**Response Time Targets:**
- GET requests: <200ms p95
- POST requests: <500ms p95
- File uploads: Progress updates every second
- AI requests: <3s p95 for text, <10min for video

**Optimization Techniques:**
- Implement request batching
- Use GraphQL for flexible data fetching
- Implement field-level caching
- Use compression (gzip, brotli)

---

## Deployment Architecture

### Infrastructure as Code

**Terraform Configuration:**
- VPC with public/private subnets
- ECS Fargate clusters for services
- RDS PostgreSQL with Multi-AZ
- ElastiCache Redis cluster
- S3 buckets with lifecycle policies
- CloudFront distributions
- Route53 DNS configuration

### Service Deployment

**Container Strategy:**
- Docker containers for all services
- Multi-stage builds for optimization
- Base images scanned for vulnerabilities
- Immutable deployments (no in-place updates)

**Scaling Configuration:**
- Auto-scaling based on CPU (target 70%)
- Auto-scaling based on request queue depth
- Minimum 2 instances per service (HA)
- Maximum 20 instances per service
- Scale-in cooldown: 5 minutes
- Scale-out cooldown: 1 minute

### Blue-Green Deployment

**Deployment Process:**
1. Deploy new version to "green" environment
2. Run smoke tests on green environment
3. Gradually shift traffic (10% → 50% → 100%)
4. Monitor error rates and latency
5. Rollback if error rate >1% or latency >2x baseline
6. Keep blue environment for 1 hour for quick rollback

### Disaster Recovery

**Backup Strategy:**
- Database: Automated daily backups, retained 30 days
- Point-in-time recovery enabled (5-minute granularity)
- S3: Versioning enabled, cross-region replication
- Configuration: Stored in version control (Git)

**Recovery Procedures:**
- Database restore: <1 hour (RTO)
- File restore: <15 minutes (RPO)
- Full system restore: <2 hours
- Regular DR drills: Quarterly

---

## Monitoring and Observability

### Metrics Collection

**Application Metrics:**
- Request rate, error rate, latency (RED metrics)
- AI token usage and cost per request
- File upload success rate and throughput
- Database query performance
- Cache hit rates

**Infrastructure Metrics:**
- CPU, memory, disk utilization
- Network throughput
- Container health and restart counts
- Database connections and query queue depth

**Business Metrics:**
- Active users (DAU, MAU)
- Stickers created per user
- AI requests per user
- Storage usage per user
- Platform API usage

### Distributed Tracing

**Implementation:**
- DataDog APM for distributed tracing
- Trace IDs propagated across all services
- Span annotations for key operations
- Trace sampling: 100% for errors, 10% for success

**Key Traces:**
- User request → API Gateway → Service → Database
- AI request → AI Service → OpenAI API → Response
- File upload → File Service → S3 → Completion
- Platform sync → Platform Service → Platform API → Database

### Logging

**Log Levels:**
- ERROR: Application errors, exceptions
- WARN: Degraded performance, retries
- INFO: Key business events (user actions)
- DEBUG: Detailed diagnostic information

**Log Structure:**
- Structured JSON logs
- Include: timestamp, level, service, trace_id, user_id, message
- Sensitive data redacted (PII, tokens)
- Logs shipped to DataDog in real-time

### Alerting

**Critical Alerts (PagerDuty):**
- Error rate >1% for 5 minutes
- API latency >1s p95 for 5 minutes
- Database connection pool exhausted
- Service health check failures
- AI API failures >50% for 2 minutes

**Warning Alerts (Slack):**
- Error rate >0.5% for 10 minutes
- Cache hit rate <70%
- Storage usage >80% of quota
- Unusual AI token usage spikes

### Dashboards

**Operations Dashboard:**
- Service health status
- Request rate and error rate
- API latency percentiles (p50, p95, p99)
- Database performance
- Infrastructure utilization

**Business Dashboard:**
- User growth trends
- Feature usage statistics
- AI request patterns
- Storage growth
- Cost per user

---

## Cost Optimization

### Cost Breakdown (Estimated Monthly for 10,000 Users)

**Compute (ECS Fargate):**
- Application services: $2,000
- AI processing: $3,000
- Total: $5,000

**Storage:**
- S3 (25 PB): $575,000 (hot: $23,000/TB × 10TB, cold: $4,000/TB × 15TB)
- RDS PostgreSQL: $1,500
- ElastiCache Redis: $500
- Total: $577,000

**Data Transfer:**
- CloudFront: $2,000
- Inter-service: $500
- Total: $2,500

**AI APIs:**
- OpenAI GPT-4: $10,000 (1M requests × $0.01)
- Anthropic Claude: $2,000 (fallback)
- Whisper: $3,000 (transcription)
- Total: $15,000

**Other:**
- DataDog: $1,000
- AWS support: $1,000
- Total: $2,000

**Grand Total: ~$601,500/month**
**Cost per user: ~$60/month**

### Cost Optimization Strategies

**Storage Optimization:**
- Implement aggressive lifecycle policies (hot → cold after 30 days)
- Compress old file versions
- Deduplicate identical files across users
- Target: Reduce storage costs by 40% → $345,000/month

**Compute Optimization:**
- Use spot instances for batch processing (60% savings)
- Right-size containers based on actual usage
- Implement request batching to reduce API calls
- Target: Reduce compute costs by 30% → $3,500/month

**AI Optimization:**
- Cache AI responses aggressively (24-hour TTL)
- Use smaller models for simple tasks
- Batch requests where possible
- Target: Reduce AI costs by 50% → $7,500/month

**Optimized Total: ~$360,000/month**
**Optimized cost per user: ~$36/month**

---

## Future Enhancements (Post-MVP)

### Phase 4: Real-Time Collaboration
- Multi-user editing with operational transforms
- Real-time cursor positions and selections
- Commenting and review workflows
- Conflict resolution for concurrent edits

### Phase 5: Mobile Applications
- Native iOS and Android apps
- Offline mode with sync queue
- Mobile-optimized AI panel
- Push notifications for insights

### Phase 6: API Marketplace
- Public API for third-party integrations
- Webhook support for external tools
- Plugin system for custom AI engines
- Revenue sharing for marketplace contributors

### Phase 7: Advanced Analytics
- Predictive analytics for content trends
- A/B testing framework for content variations
- Audience segmentation and targeting
- ROI tracking and attribution

---

## Conclusion

This design document provides a comprehensive technical architecture for CreatorOS, a production-grade Creative Development Environment for multi-platform content creators. The system is built on modern cloud-native principles with:

- **Microservices architecture** for scalability and maintainability
- **AI-powered assistance** with human-in-the-loop controls
- **File-centric workflows** with version control and collaboration
- **Platform abstraction** for multi-platform content management
- **Enterprise-grade security** with encryption, authentication, and audit logging
- **Comprehensive observability** with distributed tracing and metrics
- **Cost-effective infrastructure** with optimization strategies

The design addresses all 26 requirements from the requirements document, with 24 testable correctness properties ensuring system reliability and correctness through property-based testing.
