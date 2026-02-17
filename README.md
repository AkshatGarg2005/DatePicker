# DatePicker

A simple Android application that demonstrates how to implement a `DatePickerDialog` to allow users to select a date.

## Features

- **Date Selection**: Users can click a button to open a date picker dialog.
- **Holo Light Theme**: The date picker uses the `THEME_HOLO_LIGHT` style for a clean look.
- **Max Date Restriction**: The picker is restricted to select dates only up to the current day.
- **Formatted Date Display**: The selected date is displayed on the button in a "MONTH DAY YEAR" format (e.g., JAN 01 2024).

## How it Works

1.  **Initialization**: On app startup, the current date is fetched and set as the default text for the selection button.
2.  **DatePickerDialog**: A `DatePickerDialog` is initialized with a listener to handle the date selection event.
3.  **Opening the Picker**: When the user clicks the "Select Date" button, `openDatePicker` is called, which displays the dialog.
4.  **Updating UI**: Once a date is chosen, the `onDateSet` callback updates the button text with the formatted date string.

## Tech Stack

- **Language**: Java
- **UI**: XML (ConstraintLayout)
- **Minimum SDK**: Android API 24+ (based on common modern defaults)

## Getting Started

1.  Clone the repository.
2.  Open the project in Android Studio.
3.  Sync Gradle and run the app on an emulator or physical device.
