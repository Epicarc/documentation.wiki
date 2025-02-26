# Epicarc UI Implementation

## Overview
This PR implements the core UI components for Epicarc's web interface, providing a modern and intuitive interface for Data Vault automation. The implementation includes a terminal-inspired theme option and a complete workflow for schema upload, visualization, and DBT code generation.

## Key Features

### 1. Dual Theme Support
- Terminal mode with green-on-black theme for a classic developer experience
- Light mode with modern UI elements
- Real-time theme switching capability

### 2. Interactive Schema Visualization
- Draggable table nodes with relationship lines
- Zoom controls for large schemas
- Visual representation of table relationships
- Interactive table positioning with state persistence

### 3. Workflow Integration
- Step-by-step workflow guidance
- Schema file upload functionality
- DBT code generation preview
- Model type segregation (Hubs, Satellites, Links, Staging)

### 4. Code Preview Features
- Syntax-highlighted SQL preview
- File navigation system
- Model-specific file organization
- Copy-to-clipboard functionality

## Technical Implementation Details

### Components
- `TableNode`: Handles individual table visualization with drag functionality
- `SchemaVisualizer`: Manages the overall schema visualization including relationships
- `EpicarcMockup`: Main application component with routing and state management

### State Management
- Uses React's useState for local state management
- Implements useCallback and useEffect for performance optimization
- Maintains separate states for:
  - Active tab selection
  - Theme mode
  - File selection
  - Model type selection

### Styling
- Tailwind CSS for responsive design
- Dynamic theme classes based on mode selection
- SVG-based relationship lines
- Smooth transitions and animations

## Testing Instructions
1. Clone the repository
2. Install dependencies: `npm install`
3. Run the development server: `npm run dev`
4. Test the following workflows:
   - Theme switching
   - Schema upload
   - Schema visualization
   - Code generation preview

## Screenshots
<img width="1444" alt="image" src="https://github.com/user-attachments/assets/d1b9568f-36f7-4432-8baf-a95325b5939d" />

## Future Improvements
- Add file export functionality
- Implement actual schema parsing
- Add error handling for file uploads
- Integrate with backend services
- Add user preferences persistence
- Integrate with `retejs`
