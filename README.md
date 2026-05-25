# AI Study Assistant App

## What does it do?

This is a comprehensive study companion application designed to help students organize their learning, track study time, and test their knowledge. It combines note-taking, search functionality, a study timer, and an intelligent quiz generator all in one terminal-based application.

## Features

1. **Add Notes** - Create and save study notes by subject
2. **View Notes** - Display all stored notes organized by subject
3. **Search Notes** - Find specific notes by keyword
4. **Study Timer** - Time your study sessions to track productivity
5. **Quiz Generator** - Auto-generate random quiz questions from your notes
6. **Exit** - Safely close the application

## How to use

1. Run the program: `python Terminal_App.py`
2. The main menu will appear with 6 options
3. Choose an option by typing 1-6
4. Follow the prompts for each feature:
   - **Option 1**: Type your subject and note content
   - **Option 2**: View all notes stored
   - **Option 3**: Enter a keyword to search for matching notes
   - **Option 4**: Set your study duration in minutes
   - **Option 5**: Generate quiz questions from your notes
   - **Option 6**: Exit the application

## Technical Features

- **File Persistence** - Notes are saved to a JSON file, so your data is preserved between sessions
- **Search Functionality** - Keyword-based search system to find notes quickly
- **Random Quiz Generation** - Uses Python's random module to create varied quizzes
- **Timer Integration** - Built-in study timer using the time module
- **Error Handling** - Gracefully handles missing files and invalid inputs

## What I learned

Building this project taught me:
- File handling in Python (reading/writing JSON)
- Working with dictionaries and data structures
- Creating interactive menus with user input
- Using Python's random module for quiz generation
- Using the time module for timer functionality
- Error handling and exception management
- Building a complete, functional application with multiple features

## Future Improvements

- Add difficulty levels to quiz questions
- Export notes to PDF format
- Add progress tracking and statistics
- Implement subject categories for better organization
- Add a spaced repetition algorithm for better learning