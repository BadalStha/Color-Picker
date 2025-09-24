# Color Picker

A simple and elegant color picker application built with React and Vite. This interactive tool allows users to select colors using an intuitive color picker interface and displays the selected color in real-time.

## Features

- **Interactive Color Selection**: Easy-to-use color picker input
- **Real-time Color Display**: Live preview of the selected color in a styled container
- **Color Code Display**: Shows the hex code of the currently selected color
- **Responsive Design**: Clean and centered layout that works across different screen sizes
- **Smooth Transitions**: Animated color transitions for a polished user experience

## Screenshots

The application features a centered layout with:
- A large color display area that updates in real-time
- Color code display showing the hex value
- An intuitive color picker control

## Technologies Used

- **React 19.1.1** - Frontend framework
- **Vite 7.1.7** - Build tool and development server
- **CSS3** - Styling with modern features like transitions and flexbox
- **ESLint** - Code linting for better code quality

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/BadalStha/Color-Picker.git
   cd Color-Picker
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and navigate to `http://localhost:5173`

### Available Scripts

- `npm run dev` - Starts the development server
- `npm run build` - Builds the app for production
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint for code linting

## Project Structure

```
my-react-app/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   │   ├── 02.png
│   │   └── react.svg
│   ├── App.jsx          # Main app component
│   ├── ColorPicker.jsx  # Color picker component
│   ├── index.css        # Global styles
│   └── main.jsx         # Application entry point
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## How It Works

The Color Picker component uses React's `useState` hook to manage the selected color state. When a user interacts with the color input, the `handleColorChange` function updates the state, which immediately reflects in both the color display area and the hex code display.

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

**BadalStha** - [GitHub Profile](https://github.com/BadalStha)

---

Built with ❤️ using React and Vite
