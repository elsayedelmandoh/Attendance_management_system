# Attendance_management_system

Face-recognition attendance: a webcam spots a known face, matches it against the encodings of the photos in `AttendanceImages/`, and writes the name with the time to `Attendance.csv`.

## How it works
`main.py` does the whole job:

1. Reads every photo in `AttendanceImages/` and takes each file name as the person's name.
2. Converts each photo into a face encoding with `face_recognition`.
3. Opens the webcam through OpenCV at 25% frame scale, finds faces in each frame and compares them to the known encodings.
4. On a match, appends `name,HH:MM:SS` to `Attendance.csv`. A name already in the sheet is not written again.

## Files
| file | what it is |
|---|---|
| `main.py` | the program |
| `AttendanceImages/` | one photo per person; the file name is the name written to the sheet |
| `Attendance.csv` | the attendance sheet it writes |
| `Presentation.pptx` | the project presentation |

## Run it
```bash
pip install cmake dlib face_recognition numpy opencv-python
python main.py
```

A webcam is required. Add one photo per person to `AttendanceImages/` before running; the name comes from the file name.

## Limits
- It only recognises people whose photo is in `AttendanceImages/`, so a new person means a new photo and a restart.
- The time recorded is the time of the match, and only the clock time is stored, not the date.

## Author

Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
