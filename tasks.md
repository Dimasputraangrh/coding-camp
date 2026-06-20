# Implementation Plan: To-Do List Life Dashboard

## Overview

This implementation plan breaks down the To-Do List Life Dashboard into discrete coding tasks. The dashboard is a single-page web application built with vanilla HTML, CSS, and JavaScript that combines a live clock, time-based greeting, Pomodoro-style focus timer, task management system, and quick website bookmarks. All data is persisted using browser Local Storage with no backend required.

The implementation follows a modular approach despite using vanilla JavaScript, organizing code into logical components (GreetingModule, TimerModule, TaskModule, QuickLinksModule, StorageManager, ThemeModule). Each task builds incrementally toward a fully functional, responsive dashboard with all core and challenge features.

## Tasks

- [x] 1. Set up project structure and HTML foundation
  - Create the project directory structure with folders: `css/` and `js/`
  - Create `index.html` with complete HTML structure including all sections: greeting card, timer card, task card, quick links card, and theme toggle
  - Include semantic HTML with proper IDs for all interactive elements
  - Add viewport meta tag for responsive design
  - Link to `css/style.css` and `js/script.js` in the HTML head/body
  - _Requirements: 15.1, 15.2, 12.2_

- [x] 2. Implement CSS styling and layout
  - [x] 2.1 Create base styles and color system
    - Set up CSS custom properties (variables) for light mode colors in `:root`
    - Define dark mode color overrides using `body.dark-mode` selector
    - Implement diagonal gradient background from indigo to purple
    - Set up base typography using system font stack
    - _Requirements: 12.1, 14.1, 14.5_
  
  - [x] 2.2 Build card-based layout system
    - Style the main container with centered layout (~500-550px width)
    - Create card component styles with white background, border-radius (12-16px), and box-shadow
    - Implement padding (20-24px) for card interiors
    - Add spacing (16-20px) between cards
    - _Requirements: 12.2, 12.3, 12.6, 12.7, 14.7, 14.8_
  
  - [x] 2.3 Implement responsive grid layout
    - Use CSS Grid or Flexbox for side-by-side timer and task cards
    - Implement media query for mobile breakpoint (~768px)
    - Stack timer and task cards vertically on mobile
    - Ensure full-width cards on mobile devices
    - _Requirements: 12.4, 12.5, 13.1, 13.2, 13.3_
  
  - [x] 2.4 Style individual components
    - Style time display with large, bold, light-blue monospace font
    - Style buttons with appropriate colors: blue for primary, light gray for secondary, red for delete
    - Style input fields with consistent appearance
    - Style task list items with checkbox and delete button layout
    - Style quick links as clickable buttons
    - Add hover and focus states for interactive elements
    - _Requirements: 14.2, 14.3, 14.4, 14.6_

- [ ] 3. Build Storage Manager module
  - [ ] 3.1 Create StorageManager object with core methods
    - Implement `saveItem(key, value)` method that uses `localStorage.setItem()` with JSON serialization
    - Implement `loadItem(key)` method that uses `localStorage.getItem()` with JSON parsing
    - Implement `removeItem(key)` method that uses `localStorage.removeItem()`
    - Wrap localStorage operations in try-catch blocks for error handling
    - Handle JSON parse errors by returning null
    - Log errors to console when storage operations fail
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 11.1, 11.2, 11.3, 11.4, 15.4_

- [ ]* 3.2 Write unit tests for StorageManager
  - Test successful save and load operations
  - Test handling of missing keys (should return null)
  - Test handling of corrupted JSON data
  - Test handling of storage quota exceeded errors
  - Mock localStorage API for testing

- [ ] 4. Implement Greeting Module with clock and date
  - [ ] 4.1 Create GreetingModule with clock functionality
    - Create GreetingModule object with `init()` method
    - Implement `updateClock()` method that gets current Date object
    - Implement `displayTime(date)` method that formats time as HH:MM:SS and updates #time element using textContent
    - Set up `setInterval` to call `updateClock()` every 1000ms (1 second)
    - Store interval ID for potential cleanup
    - _Requirements: 1.1, 1.2, 1.4, 1.5_
  
  - [ ] 4.2 Add date display functionality
    - Implement `displayDate(date)` method that formats date as "Day, Month DD, YYYY"
    - Use `toLocaleDateString()` with appropriate options for formatting
    - Update #date element with formatted date string using textContent
    - _Requirements: 1.3, 1.4_
  
  - [ ] 4.3 Implement time-based greeting
    - Create `getGreetingText(hours)` helper function that returns greeting based on hour
    - Return "Good Morning" for hours 0-11
    - Return "Good Afternoon" for hours 12-17
    - Return "Good Evening" for hours 18-23
    - Implement `displayGreeting(date)` method that calls getGreetingText and updates #greeting element
    - _Requirements: 2.1, 2.2, 2.3, 2.4_

- [ ]* 4.4 Write unit tests for greeting logic
  - Test `formatTime()` helper with various time values (25 minutes, single digits, zero)
  - Test `getGreetingText()` for all three time ranges (morning, afternoon, evening)
  - Test boundary cases (11:59, 12:00, 17:59, 18:00)
  - _Requirements: 1.1, 2.1, 2.2, 2.3_

- [ ] 5. Build Focus Timer module
  - [ ] 5.1 Create TimerModule with state management
    - Create TimerModule object with properties: defaultDuration (25 * 60 seconds), remainingTime, intervalId, isRunning
    - Implement `init()` method that loads custom duration from storage, sets up initial display, and attaches event listeners
    - Implement `formatTime(seconds)` helper that converts seconds to MM:SS format with zero-padding
    - Implement `updateDisplay()` method that calls formatTime and updates #timer-display element
    - _Requirements: 3.1, 3.3_
  
  - [ ] 5.2 Implement timer control functions
    - Implement `start()` method that sets isRunning to true, creates setInterval calling `tick()` every 1000ms
    - Clear any existing interval before starting to prevent multiple timers
    - Implement `stop()` method that sets isRunning to false and clears the interval
    - Implement `tick()` method that decrements remainingTime, updates display, and checks if time reached zero
    - When time reaches 00:00, automatically call stop()
    - Implement `reset()` method that stops timer, restores remainingTime to defaultDuration, and updates display
    - Attach click event listeners to #start-btn, #stop-btn, and #reset-btn
    - _Requirements: 3.2, 3.3, 3.4, 3.5, 3.6_

- [ ]* 5.3 Write unit tests for timer functions
  - Test `formatTime()` with various second values
  - Test timer state transitions (stopped → running → stopped)
  - Test timer countdown logic
  - Test timer stops at zero
  - Test reset functionality

- [ ] 6. Implement Task Module core functionality
  - [ ] 6.1 Create TaskModule with initialization
    - Create TaskModule object with properties: tasks array, currentSort
    - Implement `init()` method that calls loadTasks(), renders initial UI, and attaches event listeners
    - Implement `loadTasks()` method that uses StorageManager to load tasks from localStorage key "tasks"
    - Handle missing data by initializing empty array
    - _Requirements: 7.4, 7.5_
  
  - [ ] 6.2 Implement task creation and validation
    - Implement `addTask()` method that gets input value from #task-input
    - Trim input and validate it's not empty
    - Create task object with `{ id: generateId(), text: trimmedInput, completed: false }`
    - Implement `generateId()` helper that returns `Date.now() + "_" + random string`
    - Add task to tasks array
    - Call `saveTasks()` to persist to localStorage using StorageManager
    - Call `renderTasks()` to update DOM
    - Clear input field
    - Attach event listener to #add-task-btn for click events
    - Attach event listener to #task-input for Enter key press
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 7.1_
  
  - [ ] 6.3 Implement task completion toggle
    - Implement `toggleComplete(id)` method that finds task by id in tasks array
    - Toggle the task's completed boolean property
    - Call `saveTasks()` to persist changes
    - Call `renderTasks()` to update DOM
    - Use event delegation on #task-list to handle checkbox clicks
    - Extract task ID from checkbox data attribute
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 7.2_
  
  - [ ] 6.4 Implement task deletion
    - Implement `deleteTask(id)` method that filters out task with matching id from tasks array
    - Call `saveTasks()` to persist changes
    - Call `renderTasks()` to update DOM
    - Use event delegation on #task-list to handle delete button clicks
    - Extract task ID from button data attribute
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 7.3_
  
  - [ ] 6.5 Implement task rendering with XSS protection
    - Implement `saveTasks()` method that uses StorageManager to save tasks array to localStorage key "tasks"
    - Implement `renderTasks()` method that clears #task-list and creates DOM elements for each task
    - Implement `createTaskElement(task)` helper that creates <li> element with checkbox, label, and delete button
    - Use `textContent` (NOT innerHTML) to set task text to prevent XSS
    - Add "completed" class to <li> if task.completed is true
    - Add data-id attribute to checkbox and delete button for event delegation
    - Apply appropriate CSS classes for styling
    - _Requirements: 4.6, 5.3, 5.4, 6.1, 7.1, 7.2, 7.3_

- [ ]* 6.6 Write unit tests for task logic
  - Test task validation (empty input, whitespace-only input)
  - Test generateId() produces unique IDs
  - Test task CRUD operations (add, toggle, delete)
  - Mock localStorage for testing

- [ ]* 6.7 Write integration tests for task persistence
  - Test task persists to localStorage when added
  - Test task completion status persists to localStorage
  - Test tasks load correctly on page initialization
  - Test deleted tasks are removed from localStorage
  - Mock localStorage and DOM

- [ ] 7. Implement Quick Links module
  - [ ] 7.1 Create QuickLinksModule with initialization
    - Create QuickLinksModule object with properties: links array
    - Implement `init()` method that calls loadLinks(), renders initial UI, and attaches event listeners
    - Implement `loadLinks()` method that uses StorageManager to load links from localStorage key "quickLinks"
    - Handle missing data by initializing empty array
    - _Requirements: 11.3, 11.4_
  
  - [ ] 7.2 Implement link creation with validation
    - Implement `addLink()` method that gets values from #link-name-input and #link-url-input
    - Validate both fields are not empty
    - Create link object with `{ id: generateId(), name: trimmedName, url: trimmedUrl }`
    - Add link to links array
    - Call `saveLinks()` to persist to localStorage
    - Call `renderLinks()` to update DOM
    - Clear both input fields
    - Attach event listener to #add-link-btn for click events
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 11.1_
  
  - [ ] 7.3 Implement link removal and opening
    - Implement `removeLink(id)` method that filters out link with matching id from links array
    - Call `saveLinks()` to persist changes
    - Call `renderLinks()` to update DOM
    - Implement `openLink(url)` method that calls `window.open(url, '_blank')`
    - Use event delegation on #links-container to handle remove button and link button clicks
    - _Requirements: 9.1, 9.2, 9.3, 10.1, 10.2, 10.3, 10.4, 11.2_
  
  - [ ] 7.4 Implement link rendering with XSS protection
    - Implement `saveLinks()` method that uses StorageManager to save links array to localStorage key "quickLinks"
    - Implement `renderLinks()` method that clears #links-container and creates DOM elements for each link
    - Implement `createLinkElement(link)` helper that creates button element and remove button
    - Use `textContent` (NOT innerHTML) to set link name to prevent XSS
    - Add data-id and data-url attributes for event delegation
    - Apply appropriate CSS classes for styling
    - _Requirements: 8.6, 9.1, 10.1, 11.1, 11.2_

- [ ]* 7.5 Write integration tests for quick links
  - Test link creation and validation
  - Test link opens in new tab
  - Test link deletion
  - Test link persistence to localStorage
  - Mock window.open and localStorage

- [ ] 8. Implement Challenge Feature: Custom Name in Greeting
  - [ ] 8.1 Add custom name functionality to GreetingModule
    - Implement `loadUserName()` method that uses StorageManager to load userName from localStorage key "userName"
    - Implement `saveUserName()` method that gets value from #name-input and saves to localStorage
    - Implement `attachNameListener()` method that listens for input events on #name-input
    - Modify `displayGreeting()` to append custom name after greeting text if userName exists (e.g., "Good Morning, Alex")
    - Display only time-based greeting if no custom name
    - _Requirements: 17.1, 17.2, 17.3, 17.4, 17.5_

- [ ] 9. Implement Challenge Feature: Customizable Timer Duration
  - [ ] 9.1 Add custom duration functionality to TimerModule
    - Implement `setCustomDuration()` method that gets value from #duration-input
    - Validate duration is between 1 and 120 minutes
    - Convert minutes to seconds and update defaultDuration
    - Update remainingTime to new duration
    - Call updateDisplay()
    - Save custom duration to localStorage using StorageManager (key "timerDuration")
    - Implement `loadCustomDuration()` method that loads duration from localStorage
    - Apply loaded duration during init()
    - Attach event listener to #set-duration-btn
    - _Requirements: 18.1, 18.2, 18.3, 18.4, 18.5_

- [ ] 10. Implement Challenge Feature: Light/Dark Mode Toggle
  - [ ] 10.1 Create ThemeModule with theme toggle functionality
    - Create ThemeModule object with `init()` method
    - Implement `loadTheme()` method that uses StorageManager to load theme from localStorage key "theme"
    - Default to "light" if no saved theme
    - Implement `toggleTheme()` method that switches between "light" and "dark"
    - Implement `applyTheme(theme)` method that adds or removes "dark-mode" class from <body> element
    - Update #theme-btn text/icon based on current theme (🌙 for light mode, ☀️ for dark mode)
    - Save theme preference to localStorage using StorageManager
    - Attach event listener to #theme-btn
    - Call loadTheme() and applyTheme() during init()
    - _Requirements: 16.1, 16.2, 16.3, 16.4, 16.5_

- [ ] 11. Implement Challenge Feature: Prevent Duplicate Tasks
  - [ ] 11.1 Add duplicate detection to TaskModule
    - Implement `isDuplicate(text)` helper method that checks if text already exists in tasks array
    - Perform case-insensitive comparison using toLowerCase()
    - Modify `addTask()` to check for duplicates before creating task
    - If duplicate detected, call `showDuplicateWarning()` method
    - Implement `showDuplicateWarning()` that removes "hidden" class from #duplicate-warning
    - Use setTimeout to re-add "hidden" class after 2000ms
    - Do not clear input field or create task when duplicate detected
    - _Requirements: 19.1, 19.2, 19.3, 19.4_

- [ ]* 11.2 Write unit tests for duplicate detection
  - Test `isDuplicate()` with exact match
  - Test case-insensitive duplicate detection
  - Test non-duplicate is allowed
  - Test duplicate is allowed after original is deleted

- [ ] 12. Implement Challenge Feature: Sort Tasks
  - [ ] 12.1 Add sorting functionality to TaskModule
    - Implement `sortTasks()` method that sorts tasks array based on currentSort value
    - For "alphabetical": sort by task.text using localeCompare()
    - For "status": sort with completed tasks after incomplete tasks
    - For "default": maintain original insertion order (no sorting)
    - Modify `renderTasks()` to call sortTasks() before rendering
    - Implement sort change handler that updates currentSort from #sort-select value
    - Save sort order to localStorage using StorageManager (key "sortOrder")
    - Load sort order during init() from localStorage
    - Call renderTasks() when sort order changes
    - Attach event listener to #sort-select for change events
    - _Requirements: 20.1, 20.2, 20.3, 20.4, 20.5, 20.6_

- [ ]* 12.2 Write unit tests for sorting logic
  - Test alphabetical sort orders tasks A-Z
  - Test status sort shows incomplete before completed
  - Test default sort preserves insertion order
  - Test sort persistence to localStorage

- [ ] 13. Initialize application and wire components together
  - [ ] 13.1 Create main application initialization
    - Add DOMContentLoaded event listener to ensure DOM is ready
    - Call init() methods for all modules in sequence: StorageManager (if needed), GreetingModule, TimerModule, TaskModule, QuickLinksModule, ThemeModule
    - Ensure all modules are defined before initialization
    - Test the complete application in browser
    - _Requirements: 15.1, 15.2, 15.3, 15.4, 15.5, 15.6_

- [ ] 14. Checkpoint - Manual testing and verification
  - Open index.html in modern browsers (Chrome, Firefox, Edge, Safari)
  - Verify clock updates every second with correct time and date
  - Verify greeting changes based on time of day
  - Test timer start, stop, reset functionality
  - Test task creation, completion toggle, and deletion
  - Test quick links creation, opening, and removal
  - Verify all data persists after page reload
  - Test custom name, timer duration, theme toggle, duplicate prevention, and task sorting
  - Test responsive layout on mobile devices (resize browser window)
  - Verify all styling matches design specifications
  - Check console for any JavaScript errors
  - Ensure all tests pass, ask the user if questions arise

## Notes

- Tasks marked with `*` are optional test tasks and can be skipped for faster MVP delivery
- All core features (Requirements 1-15) must be implemented for a functional dashboard
- Challenge features (Requirements 16-20) add enhanced functionality and can be prioritized based on time
- Each task references specific requirements for traceability to acceptance criteria
- XSS protection is critical: always use `textContent` for user-provided content, never `innerHTML`
- Error handling for localStorage is essential to handle quota exceeded and corrupted data scenarios
- The checkpoint task (14) ensures end-to-end validation before considering the feature complete
- All modules should be tested incrementally as they are built
- The application requires no build step or dependencies - it can be opened directly in a browser

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1", "2.2", "2.3", "2.4"] },
    { "id": 2, "tasks": ["3.1"] },
    { "id": 3, "tasks": ["3.2", "4.1", "4.2", "4.3"] },
    { "id": 4, "tasks": ["4.4", "5.1"] },
    { "id": 5, "tasks": ["5.2", "5.3"] },
    { "id": 6, "tasks": ["6.1", "6.2", "6.3", "6.4", "6.5"] },
    { "id": 7, "tasks": ["6.6", "6.7", "7.1", "7.2", "7.3", "7.4"] },
    { "id": 8, "tasks": ["7.5", "8.1", "9.1", "10.1", "11.1"] },
    { "id": 9, "tasks": ["11.2", "12.1"] },
    { "id": 10, "tasks": ["12.2", "13.1"] },
    { "id": 11, "tasks": ["14"] }
  ]
}
```
