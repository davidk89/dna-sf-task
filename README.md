# SwipeFinder Recruitment Task

This is a recruitment task that involves implementing a simple application that allows users to browse content from the `cards.json` file in the form of swipeable cards.

## Requirements

- **Application Dimensions**: 320x320px
- **Functionality**: Swipeable card interface for browsing card content
- **Performance**: Optimized for queues that may contain hundreds of cards
- **Data Source**: Content loaded from `public/cards.json`

## Card Data Structure

The application should display cards with the following information:
- Product title
- Product image
- Price with currency
- Product URL (for navigation)

## Performance Considerations

The application should be optimized to handle large datasets efficiently:
- Implement virtual scrolling or card recycling for large card queues
- Lazy loading of images
- Smooth swipe animations without performance degradation

## Technology Stack

- TypeScript
- Vite (build tool)
- Modern ES modules

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to the local development URL

## Implementation Notes

The application should provide an intuitive swipe interface where users can:
- Swipe left/right to navigate between cards
- View product details in an engaging card format
- Handle smooth transitions between cards
- Maintain performance even with hundreds of cards in the queue
