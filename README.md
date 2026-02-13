# 📅 Micro Habit Streak Tracker

A classic Windows-style habit tracking application with persistent storage and interactive calendar.

## Features

- **Habit Configuration**: Set habit name, start date, and goal duration
- **Interactive Calendar**: Click days to mark as complete/incomplete
- **Real-time Statistics**: Track streak days, completion percentage, and remaining days
- **Persistent Storage**: Data saved in browser localStorage
- **Classic UI**: Windows 98/2000 inspired design

## How to Use

1. Open `index.html` in your web browser
2. Fill in the habit details:
   - **Habit Name**: Enter your habit (e.g., "Morning meditation")
   - **Start Date**: Select when you started (defaults to today)
   - **Goal Duration**: Set your target in days (1-365)
3. Click **Start** to begin tracking
4. Click calendar days to mark them as complete (blue) or incomplete (gray)
5. Use **Reset** to clear and start over

## Calendar Legend

- 🔵 **Blue**: Completed days
- ⬜ **Light Gray**: Pending days (available to mark)
- ⬛ **Dark Gray**: Future days (not yet available)

## Technical Details

- **Single File**: All HTML, CSS, and JavaScript in one file
- **No Dependencies**: Pure vanilla JavaScript
- **Storage**: Browser localStorage for data persistence
- **Responsive**: Works on desktop and mobile browsers

## Browser Compatibility

Works on all modern browsers with localStorage support:
- Chrome/Edge
- Firefox
- Safari
- Opera

## Data Storage

Your habit data is stored locally in your browser. To clear data:
- Click the **Reset** button, or
- Clear browser localStorage manually

---

Built with classic UI/UX design principles
