# React Controlled Components Lab

## Learning Goals

- Implement controlled forms in React
- Manage form state with useState hooks
- Create dynamic search functionality
- Handle form submissions and add new items to lists
- Filter data by multiple criteria (search text and category)

## Introduction

In this lab, you'll write and use controlled components to build advanced form functionality. This lab covers many core React concepts that will surface again and again, including initializing state, passing data and callback functions as props, and working with events.

We'll enhance the Shopping List app with two key features:
1. **Dynamic Search**: Type to filter items in real-time
2. **Add Items Form**: Create new items with name and category

## Project Description

This is a React + Vite project that implements a shopping list application with advanced search and form capabilities. Users can:
- View a list of shopping items
- Search items dynamically (real-time filtering)
- Filter items by category (Produce, Dairy, Dessert)
- Add new items to the list via a form

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- npm (v6 or higher)

### Installation

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5173`

3. Build for production:
   ```bash
   npm run build
   ```

## Running the Tests

This project includes comprehensive Jest/Vitest tests to validate the functionality:

```bash
npm test
```

To run tests in watch mode:
```bash
npm test -- --watch
```

To run tests with coverage:
```bash
npm test -- --coverage
```

### Test Expectations

The test suite verifies:
- **Filter Component**: Search input is controlled and properly connected
- **ItemForm Component**: Form inputs are controlled, form submits with proper data structure
- **ShoppingList Component**: Items filter by search term (full and partial matches)
- **Item Addition**: New items are properly added to the list
- **Dynamic Filtering**: Both search and category filters work independently and together

## Component Architecture

### Component Tree
```
App
├── Header
└── ShoppingList (holds search and itemList state)
    ├── ItemForm (receives onItemFormSubmit callback)
    ├── Filter (receives search state, onSearchChange, and onCategoryChange)
    └── Item (individual item in the list)
```

### Key Components

**ItemForm.jsx**
- Controlled form with name and category inputs
- Generates unique IDs using uuid
- Calls `onItemFormSubmit` callback with new item object
- Resets form after submission

**Filter.jsx**
- Controlled search input connected to parent state
- Category filter dropdown
- Accepts `search` prop and `onSearchChange` callback
- Accepts `onCategoryChange` callback for category filtering

**ShoppingList.jsx**
- Manages `itemList` state (list of all items)
- Manages `selectedCategory` state (current category filter)
- Manages `search` state (current search term)
- Filters items by both search term (case-insensitive, partial match) and category
- Passes all necessary props to child components

## Features Implemented

### 1. Controlled Search Input
- Real-time filtering as user types
- Case-insensitive partial matching
- Updates component state on each keystroke

### 2. Controlled ItemForm
- Name input field (required, non-empty)
- Category select field (defaults to "Produce")
- Form submission with preventDefault
- Auto-reset form fields after submission
- Unique ID generation for new items

### 3. Dynamic Filtering
- Combines search and category filters
- "All" category shows items from all categories
- Empty search shows all items
- Search looks for partial matches in item names

## Key Concepts Used

- **useState Hook**: Managing form state and list state
- **Controlled Components**: Form inputs synchronized with state
- **Event Handling**: onChange and onSubmit handlers
- **Props and Callbacks**: Passing state and functions between components
- **Array Methods**: filter, map for data manipulation
- **UUID**: Generating unique identifiers

## Code Walkthrough

### Search Functionality
```jsx
// ShoppingList.jsx maintains search state
const [search, setSearch] = useState("");

// Filter items based on search (case-insensitive, partial match)
const itemsToDisplay = itemList.filter((item) => {
  if (search && !item.name.toLowerCase().includes(search.toLowerCase())) {
    return false;
  }
  return true;
});
```

### Form Submission
```jsx
// ItemForm.jsx handles form submission
function handleSubmit(event) {
  event.preventDefault();
  const newItem = {
    id: uuid(),
    name: name,
    category: category,
  };
  onItemFormSubmit(newItem);
  // Reset form
  setName("");
  setCategory("Produce");
}
```

## Deliverables

### Filter with Dynamic Search

The filter component includes a search input field that:
- Is a controlled input (value synced with state)
- Updates the shopping list in real-time as the user types
- Performs case-insensitive partial matching
- Works in conjunction with the category filter

Implementation details:
- Search state lives in `ShoppingList` component
- `onSearchChange` callback updates search state
- Items are filtered based on search term using `String.includes()`

### ItemForm with Controlled Inputs

The form component includes:
- **Name Input**: Controlled text field for item name
- **Category Select**: Controlled select field (defaults to "Produce")
- **Submit Handler**: Creates new item object with unique ID

Implementation details:
- Form state lives in `ItemForm` component
- On submit, calls `onItemFormSubmit` callback prop with new item
- New items are added to `ShoppingList`'s item list via state update
- Form resets after successful submission

### Passing Callbacks to Child Components
```jsx
// ShoppingList.jsx passes callbacks and state to children
<ItemForm onItemFormSubmit={handleItemFormSubmit} />
<Filter
  search={search}
  onSearchChange={handleSearchChange}
  onCategoryChange={handleCategoryChange}
/>
```

## Development Notes

### Key Implementation Points

1. **Lifting State Up**: Search state is managed in `ShoppingList` (parent) because multiple components need access to it
2. **Controlled Inputs**: All form inputs have both `value` and `onChange` attributes
3. **Array Immutability**: When adding items, use spread operator: `[...itemList, newItem]`
4. **Event Prevention**: Use `event.preventDefault()` to stop form submission default behavior
5. **Filtering Logic**: Apply multiple filters sequentially (category first, then search)

### Debugging Tips

- Check the React DevTools to inspect component state
- Use `console.log()` in event handlers to verify state updates
- Verify that prop names match what tests expect (e.g., `onItemFormSubmit`)
- Ensure form inputs have `name` attributes for test selectors

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm test` - Run test suite
- `npm run lint` - Run ESLint

## Resources

- [React Forms Documentation](https://react.dev/reference/react-dom/components/input)
- [React Hooks: useState](https://react.dev/reference/react/useState)
- [UUID Library](https://github.com/uuidjs/uuid)
- [Vitest Documentation](https://vitest.dev/)
