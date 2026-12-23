# Wajibati

An Android app that helps university students organize their assignments.

## Tech
- Java only. No Kotlin.
- XML Views only. No Jetpack Compose.
- Room for the local database.
- Package: `com.yosef.wajibati`

## Version 1
- Add, edit and delete an assignment.
- Mark an assignment as done.
- Sort assignments by due date.

## Assignment fields
- title (required)
- course (required)
- due date (required)
- notes (optional)
- done (yes / no)

## Not in Version 1
Do not build these yet: reminders, Supabase, Google Classroom, login.

## Languages
- The app supports Arabic and English.
- All user-facing text goes in `strings.xml`. No hardcoded text.
- Add every string in both `values/strings.xml` and `values-ar/strings.xml`.
- Support RTL: use `start` / `end`, not `left` / `right`.

## How to work
- Show a plan before writing code, and wait for approval.
- Do one small task at a time.
- Ask before adding any library.
- After each task, run the build command, make sure it passes, and tell me the result.
- Do not commit or push unless I ask.
- Never put keys or passwords in the code.

## Communication
- Explain things to me in Arabic, in simple words.
- Write commit messages in simple English.

## Build
`./gradlew assembleDebug`
