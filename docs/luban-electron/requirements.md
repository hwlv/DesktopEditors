# Luban Electron Integration Requirements

## Executive Summary

This document outlines the requirements and scope for integrating the ONLYOFFICE Desktop Editors ecosystem into an Electron-based offline document editing application ("Luban"). The integration focuses on enabling local file viewing and editing capabilities without external network dependencies or cloud connectivity.

---

## 1. Functional Requirements

### 1.1 Core Document Editing

- **Document Viewing**: Support for viewing Microsoft Office formats (.docx, .xlsx)
  - Render files without modification through the embedded editor interface
  - Display document metadata and properties where applicable
  
- **Document Editing**: Full editing capabilities for opened documents
  - Modify document content and structure offline
  - Apply formatting, styles, and document properties
  - Support undo/redo operations
  
- **Document Saving**: Persist edited content to disk
  - Save changes to original file format (.docx, .xlsx)
  - Support "Save As" to alternative formats where applicable
  - Maintain document integrity and compatibility after save operations
  - Offline-first persistence (no cloud synchronization required)

### 1.2 Supported Formats

- **Primary**: Microsoft Office Open XML formats
  - Word Documents (.docx)
  - Spreadsheets (.xlsx)
  
- **Secondary**: Legacy and alternative formats (out-of-scope for initial integration)
  - Presentations (.pptx)
  - Text files, CSV, ODF formats
  - PDF viewing and editing

### 1.3 UI/UX Behavior

- **Single-Window Architecture**: All document editing occurs within a single Electron window
  - Already implemented in target application
  - Consistent document tab or switching mechanism
  
- **Offline-First Mode**: No external network calls for core editing operations
  - Exception: Optional spell-checking with bundled dictionaries
  - No cloud storage connectivity
  - No real-time collaboration features
  
- **Local File Integration**: Native file system integration
  - Open files via file dialogs or drag-and-drop
  - Recent files list (optional enhancement)
  - File association for .docx/.xlsx with application launcher

---

## 2. Out-of-Scope Features

The following capabilities are explicitly excluded from this integration:

- **Plugin System**: No support for ONLYOFFICE plugins or macros
- **Media Embedding**: Advanced media handling, embedded video/audio playback
- **Cloud Connectors**: Integration with cloud storage services (ONLYOFFICE, Nextcloud, Moodle, etc.)
- **Real-Time Collaboration**: Multi-user co-editing, change tracking with cloud sync
- **AI-Powered Features**: AI assistants and auto-completion services requiring remote APIs
- **Advanced Presentations**: Full PowerPoint editing (viewing may be supported later)
- **PDF Forms**: Complex PDF form filling with validation
- **Diagram Editing**: Full diagram creation/editing (viewing may be supported)
- **Document Server Deployment**: No embedded Document Server instance (already removed from target app)
- **Network Communication**: External APIs, telemetry, or license server connectivity

---

## 3. Current State of Target Electron Application

### 3.1 Completed Work

- **DocumentServer Removal**: Embedded Document Server component has been removed from the target Electron application
- **Editor Preload Script**: `editor-preload.js` file exists and provides preload functionality for the editor context
- **DocumentCoreManager**: Core manager component already present for handling document operations
- **Single-Window Framework**: Window management and document switching already implemented

### 3.2 Outstanding Defects

- **Blank Embedded View on Local File Open**: When opening a local file, the embedded editor view renders as blank
  - Root Cause: TBD through debugging (likely initialization, file path handling, or message bridge issues)
  - Impact: Users cannot view or edit opened files
  - Priority: Critical blocker for integration

### 3.3 Application Architecture

- Electron-based desktop application framework
- Headless integration with document editing engine
- Preload script pattern for secure IPC between main process and renderer
- Local file system access enabled (Electron sandbox configuration)

---

## 4. Platform Constraints

### 4.1 Runtime Environment

- **Framework**: Electron (specific version: TBD, recommend v25.x or later)
- **Runtime**: Chromium-based browser engine (bundled with Electron)
- **OS Support**: Windows, macOS, Linux (consistent with ONLYOFFICE Desktop Editors support)
- **Execution Model**: Offline-only, no external network access

### 4.2 Security and Sandbox

- Electron security model with preload scripts
- Main process ↔ Renderer process IPC via message passing
- File system access restricted to user-specified directories
- No execution of untrusted code or plugins

### 4.3 Performance Expectations

- Initial document load: Target < 3 seconds for typical documents
- Editing responsiveness: Real-time input feedback with <200ms latency
- Memory footprint: Reasonable usage for bundled editing engine and Chromium
- Battery impact: Minimal idle CPU usage (off-focus window)

---

## 5. Dependencies and Repository Assets

### 5.1 From This Repository

#### web-apps Component
- **Purpose**: Browser-based editor UI for documents and spreadsheets
- **Assets Needed**:
  - Document Editor bundle (HTML, CSS, JavaScript)
  - Spreadsheet Editor bundle
  - Compiled/optimized asset distribution
- **Integration Point**: Embedded in Electron renderer process
- **Build Artifact**: Pre-built distribution folder or build output

#### core Component
- **Purpose**: Document conversion, rendering engine, and format support
- **Assets Needed**:
  - Fonts collection (TrueType/OpenType)
  - Spell-checking dictionaries (bundled)
  - Document conversion libraries (if applicable)
- **Integration Point**: Runtime asset delivery to editor process
- **Artifact Path**: fonts/ and dictionaries/ directories

#### desktop-sdk Component
- **Purpose**: Message bridge and desktop integration utilities
- **Assets Needed**:
  - Native bridge implementation for IPC
  - File system access wrappers
  - Electron-specific message channel handlers
- **Integration Point**: Preload script and main process modules
- **Artifact**: Compiled/packaged SDK modules

#### sdkjs Component
- **Purpose**: JavaScript SDK for editor API and document manipulation
- **Assets Needed**:
  - Editor API library (JavaScript)
  - Document model and event handling
- **Integration Point**: Bundled with web-apps or separately injected
- **Artifact**: SDK JavaScript distribution

### 5.2 External Dependencies

- **Node.js**: Build-time requirement for asset compilation
  - Minimum version: 14.x (recommend 16.x or 18.x LTS)
  - Used for bundling, transpilation, and asset processing
  
- **Electron**: Runtime framework
  - Specific version: TBD (current stable: v25.x or later)
  - Provides OS integration and window management
  
- **Build Tools**: npm/yarn, webpack/rollup, or custom build scripts
  - Asset bundling and optimization
  - TypeScript compilation (if applicable)

---

## 6. Build and Runtime Prerequisites

### 6.1 Build Prerequisites

- **Node.js Installation**: Required for development and asset builds
  - Version: 16.x LTS minimum, 18.x or 20.x recommended
  - Verify: `node --version`, `npm --version`
  
- **Git and Submodules**: All repository submodules must be initialized
  - Command: `git submodule update --init --recursive`
  - Ensures all component repositories are cloned and checked out
  
- **Dependency Installation**:
  - Root project: `npm install` (if applicable)
  - web-apps: `npm install` + build command (e.g., `npm run build`)
  - core: Font/dictionary extraction and packaging
  - desktop-sdk: SDK module compilation
  
- **Asset Build Steps** (to be detailed in build documentation):
  1. Clone and build web-apps component (outputs editor HTML/CSS/JS)
  2. Extract fonts from core/fonts directory
  3. Package spell-checking dictionaries
  4. Build desktop-sdk modules for Electron integration
  5. Generate optimized application bundle
  
### 6.2 Runtime Prerequisites

- **Electron Runtime**: Packaged with application binary
- **Assets Directory**: Bundled distribution including:
  - Editor HTML/CSS/JavaScript from web-apps
  - Fonts from core/fonts
  - Dictionaries from dictionaries/
  - Application-specific preload and bridge scripts
  
- **File System Access**: Requires Electron sandbox configuration to allow:
  - Reading user-selected document files
  - Writing modified documents to disk
  - Access to bundled asset directories

---

## 7. Integration Architecture

### 7.1 Message Bridge

- **IPC Pattern**: Main process ↔ Renderer process via Electron IPC
- **Channels**: To be defined, likely including:
  - `document:open` - Load file and pass to editor
  - `document:save` - Persist edited content
  - `document:export` - Export to alternative format (if applicable)
  - `ui:notify` - Status messages and user notifications
  
- **Preload Script**: `editor-preload.js` exposes safe methods to renderer

### 7.2 Document Flow

1. **User Open File**: File dialog → selected file path → Main process
2. **File Loading**: Main process reads file from disk
3. **Editor Initialization**: Pass file to renderer with document content
4. **Rendering**: web-apps editor renders document in Electron BrowserWindow
5. **User Edits**: Renderer-side edits tracked by editor engine
6. **Save**: User action → IPC to Main process → Write to disk
7. **Confirmation**: File saved successfully, UI updated

### 7.3 Asset Delivery

- **Bundled Distribution**: All assets pre-built and packaged with app binary
- **No Dynamic Downloads**: All required assets offline, no CDN or remote fetch
- **Directory Structure**: Clear separation of:
  - Editor bundles (web-apps output)
  - Fonts (core/fonts)
  - Dictionaries (dictionaries/)
  - Application code and preload scripts

---

## 8. Known Issues and Risks

### 8.1 Outstanding Defect: Blank Editor on File Open

**Issue**: Embedded editor view displays blank when opening local files

**Possible Root Causes**:
- File path not correctly passed to editor engine
- Message bridge IPC not properly configured
- Preload script missing required methods or context
- Editor HTML/CSS/JS not correctly bundled or sourced
- Chromium security policy blocking resource loading

**Investigation Steps**:
1. Verify file path format (URL vs. filesystem path) passed to editor
2. Check browser console for JavaScript errors in editor context
3. Validate IPC message delivery between main and renderer processes
4. Inspect Network tab to confirm no failed resource loads
5. Verify CORS/CSP headers compatible with file:// protocol

**Mitigation**: Must be resolved before feature testing

### 8.2 Security and Sandboxing

**Risk**: Preload script complexity may introduce security vulnerabilities

**Mitigation**:
- Minimal API surface in preload script
- Strict IPC message validation
- No eval() or dynamic code execution
- Regular security audits of bridge code

### 8.3 Asset Size and Performance

**Risk**: Large bundled assets may impact app size and startup time

**Considerations**:
- Optimize web-apps bundle (tree-shake unused code)
- Compress fonts and dictionaries
- Lazy-load optional language dictionaries
- Monitor cold-start time (<5 seconds target)

### 8.4 Format Compatibility

**Risk**: Edge cases in document formats may cause rendering issues

**Mitigation**:
- Testing against diverse .docx and .xlsx samples
- Fallback rendering for unsupported structures
- User feedback mechanism for format issues

### 8.5 Dictionary and Font Dependencies

**Risk**: Missing or incomplete dictionaries/fonts may degrade user experience

**Mitigation**:
- Bundle at least English dictionary
- Include common system fonts as fallback
- Document supported languages and fonts in UI

---

## 9. Acceptance Criteria

### 9.1 Requirements Document

- [x] Scope section completed with functional and out-of-scope feature lists
- [x] Constraints section documenting Electron/Chromium, offline-only, filesystem access
- [x] Risk section identifying blank view defect and mitigation strategies
- [x] Current state documented (DocumentServer removed, preload and manager present)
- [x] Dependencies section listing web-apps, core, desktop-sdk, sdkjs assets
- [x] Build/runtime prerequisites detailed
- [x] Acceptance criteria for final integration specified

### 9.2 Final Integration Acceptance Criteria (for future implementation phase)

- **Files Render**: Users can open .docx and .xlsx files; content displays without errors
- **Edits Persist**: User modifications are saved to disk in original format
- **No External Calls**: Zero network requests for core editing (exception: optional telemetry if explicitly disabled)
- **Offline Functionality**: Complete feature set available without internet connection
- **Single Window**: All editing occurs in single Electron window with proper state management
- **Performance**: Document load < 3 seconds, editing responsiveness < 200ms latency

---

## 10. Open Questions and Future Scope

### 10.1 Questions to Resolve

1. **DocumentServer Removal Justification**: Why was DocumentServer removed? Are its conversion capabilities needed?
   - Impact: May require alternative format handling or fall back to web-apps rendering only
   
2. **Preload Script API Surface**: What IPC methods does current `editor-preload.js` expose?
   - Impact: Determines message bridge capabilities and extensibility
   
3. **DocumentCoreManager Role**: What is the current implementation scope of DocumentCoreManager?
   - Impact: Clarifies separation of concerns between manager and IPC bridge
   
4. **Font and Dictionary Bundling**: Current approach for including fonts and dictionaries?
   - Impact: Determines build artifact structure and asset loading
   
5. **Electron Version Lock**: Specific Electron version required? Any runtime constraints?
   - Impact: May affect Node version compatibility and build tooling

### 10.2 Future Enhancements (Post-MVP)

- PowerPoint presentation viewing and editing
- PDF viewing and editing support
- Additional format support (CSV, ODF, RTF)
- Recent files list and quick access
- Document templates and new file creation
- Advanced formatting and styling options
- Print support with layout preview
- Find and replace functionality with regex support
- Multi-document support with tabs or workspaces
- Localization for additional languages beyond English

---

## 11. Reference Links

- [ONLYOFFICE Desktop Editors GitHub](https://github.com/ONLYOFFICE/DesktopEditors)
- [ONLYOFFICE web-apps Repository](https://github.com/ONLYOFFICE/web-apps-pro)
- [ONLYOFFICE desktop-sdk Repository](https://github.com/ONLYOFFICE/desktop-sdk)
- [Electron Documentation](https://www.electronjs.org/docs)
- [Microsoft Office Open XML Formats](https://en.wikipedia.org/wiki/Office_Open_XML)

---

## Document Metadata

- **Document Version**: 1.0
- **Created**: 2024
- **Status**: Draft - Awaiting Review
- **Target Audience**: Development Team, Architecture Review, Stakeholders
- **Next Review**: Post-implementation phase for refinements based on integration learnings
