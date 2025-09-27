# Features

SPARQLWorks™ offers a comprehensive set of features designed to make SPARQL querying and RDF data visualization accessible to both beginners and advanced users.

## 🔍 Query Composition

### Dual Query Modes
SPARQLWorks provides two distinct modes for composing SPARQL queries:

- **Basic Mode**: User-friendly interface for building queries through simple WHERE clauses
  - Automatic CONSTRUCT query generation
  - Intuitive triple pattern editing
  - Built-in LIMIT controls

- **Advanced Mode**: Full SPARQL query editing with syntax highlighting
  - Complete CONSTRUCT/SELECT query support
  - Custom DEFINE/PREFIX declarations
  - Advanced SPARQL features

### Smart Query Building
- **Automatic CONSTRUCT Generation**: Basic mode automatically builds CONSTRUCT queries from WHERE clauses
- **Prefix Expansion**: Intelligent handling of CURIEs (Compact URIs) with common prefixes
- **Query Synchronization**: Changes in Basic mode are reflected in Advanced mode and vice versa
- **Query Validation**: Real-time feedback on query syntax and structure

## 📊 Graph Visualization

### Interactive Graph Display
- **Force-Directed Layout**: D3.js-powered dynamic graph layout with physics simulation
- **Multiple Node Types**: Visual distinction between IRI nodes, literals, and classes
- **Smart Coloring**: Automatic color coding by RDF type and node category
- **Scalable Rendering**: Handles graphs from small datasets to thousands of nodes

### Graph Interactions
- **Zoom & Pan**: Mouse wheel zoom and drag-to-pan navigation
- **Node Hover Focus**: Highlight connected nodes and relationships on hover
- **Clickable Nodes**: Open entity descriptions in new tabs
- **Edge Annotations**: Toggle between predicate icons and full names
- **Node Dragging**: Manually reposition nodes for better layout

### Visual Customization
- **Node Sizing**: Different sizes for different node types (classes, roles, literals)
- **Edge Styling**: Directional arrows with custom markers
- **Label Display**: Configurable IRI labeling with language preferences
- **Animation**: Smooth transitions and physics-based movement

## 🎛️ Advanced Controls

### Physics Engine Controls
- **Charge Strength**: Adjust node repulsion forces (-1000 to 0)
- **Link Distance**: Control edge lengths (10-300 pixels)
- **Simulation Parameters**: Fine-tune graph layout behavior

### Filtering System
- **RDF Type Filtering**: Include/exclude nodes by their `rdf:type` values
- **Property Filtering**: Show only relationships using specific predicates
- **Node Group Filtering**: Filter by entity categories (external, literal, etc.)
- **Type Relationship Hiding**: Option to hide `rdf:type` edges for cleaner graphs

### Label Management
- **Friendly Labels**: Use human-readable labels instead of URIs
- **Language Preferences**: Prioritize labels by language (e.g., 'en', 'fr', 'de')
- **Label Priority**: Customizable order of label predicate preference
- **IRI Display**: Show compact CURIEs instead of full URIs

## 🔐 Authentication & Security

### OAuth 2.0 Support
- **PKCE Flow**: Secure authorization code flow with Proof Key for Code Exchange
- **Dynamic Client Registration**: Automatic client registration for compatible servers
- **Token Management**: Secure storage and automatic refresh of access tokens

### Bearer Token Support
- **Manual Token Entry**: Direct input of bearer tokens for authenticated endpoints
- **Token Validation**: Verification of token validity against endpoints
- **Secure Storage**: Local storage of credentials with user consent

### Endpoint Flexibility
- **Multiple Endpoints**: Connect to any SPARQL 1.1 compliant endpoint
- **Default Endpoints**: Pre-configured options for popular datasets:
  - OpenLink Demo SPARQL endpoint
  - Wikidata SPARQL endpoint
  - DBpedia SPARQL endpoint
  - LinkedBrainz SPARQL endpoint

## 🔗 Sharing & Collaboration

### URL-Based Configuration
- **Shareable Links**: Encode complete query configurations in URLs
- **Bookmarkable States**: Save and restore exact application states
- **Query Sharing**: Share queries with colleagues and collaborators

### URL Parameters
- **Query Encoding**: Full SPARQL queries in URL parameters
- **Visualization Settings**: Graph layout, filters, and display options
- **Authentication State**: Secure sharing of authenticated sessions

## 📱 User Experience

### Responsive Design
- **Cross-Platform**: Works on desktop, tablet, and mobile devices
- **Touch Support**: Optimized interactions for touch interfaces
- **Adaptive Layout**: Interface adapts to screen size and orientation

### Accessibility
- **Keyboard Navigation**: Full keyboard accessibility
- **Screen Reader Support**: ARIA labels and semantic markup
- **High Contrast**: Clear visual hierarchy and readable text

### Performance
- **Efficient Rendering**: Optimized graph rendering for large datasets
- **Lazy Loading**: Progressive loading of large result sets
- **Memory Management**: Automatic cleanup and resource optimization

## 🛠️ Developer Features

### Technical Integration
- **REST API**: Programmatic access to SPARQL endpoints
- **JSON-LD Processing**: Native support for Linked Data formats
- **CORS Handling**: Proxy support for cross-origin requests
- **Error Handling**: Comprehensive error reporting and recovery

### Extensibility
- **Custom Prefixes**: Support for domain-specific URI prefixes
- **Plugin Architecture**: Extensible visualization and query components
- **API Hooks**: Integration points for custom functionality

## 📈 Analytics & Monitoring

### Query Metrics
- **Execution Time**: Performance monitoring of query execution
- **Result Statistics**: Node and edge counts, data size information
- **Error Tracking**: Detailed error reporting and diagnostics

### Usage Tracking
- **Local Storage**: Client-side preferences and settings persistence
- **Session Management**: State preservation across browser sessions
- **Privacy-First**: No server-side tracking or data collection

---

[← Back to Home](Home.md) | [Next: User Guide →](User-Guide.md)
