Build a mobile-first web app called "CI Voice Entry" for a manufacturing continuous improvement dashboard.

Tech stack:
- Next.js with TypeScript
- Tailwind CSS
- Local persistence with SQLite via Prisma OR JSON file persistence if faster for MVP
- PWA-ready UI
- Speech recognition using the browser Web Speech API with graceful fallback to typed entry
- Chrome/Edge support first

Primary goal:
A user presses one microphone button and speaks a CI issue. The app transcribes speech, parses structured fields, shows a review screen, and saves the entry in a dashboard-compatible format.

Target data model for CI Actions:
- dateIdentified
- area
- category
- problemDescription
- bandAidFixUsed
- rootCause
- permanentCountermeasure
- owner
- dueDate
- status
- priority
- escalationNeeded
- dateClosed
- comments

Controlled values:
area = ["Winding","Coil Finish","Lamination","Test","Weld","Varnish","Final"]
category = ["Maintenance","Production"]
status = ["Open","In Progress","Closed"]
priority = ["High","Medium","Low"]
escalationNeeded = ["Yes","No"]

Parser behavior:
Extract structured fields from natural speech. For example:
"Test area, high priority, insulation failure on hi-pot, assign to John, maintenance, open"
should map to:
area=Test
priority=High
problemDescription="insulation failure on hi-pot"
owner=John
category=Maintenance
status=Open

Requirements:
- Large mobile-friendly mic button
- Live transcript box
- Parse button and auto-fill form fields
- Editable review form before submit
- Save entries locally
- Table view of submitted entries
- Export CSV button with column names matching the field names above
- Clean architecture and comments
- Include sample parser rules using keyword matching for MVP
- Include fallback manual form entry if speech recognition is unavailable
- Include README with setup and run instructions

Also:
- create a sample dataset with 10 realistic CI entries
- make the UI look professional and simple for production floor use
- default dateIdentified to today if not provided
- default status to Open if not provided
- default escalationNeeded to No if not provided# ci-voice-app
CI Voice-Driven Dashboard App
