ITD x DDA Assignment 1 – Diploma in Immersive Media, Year 2 Semester 2.2 (Oct 2026)
Team: [YOUR NAME] ([ADMIN NO.]) and [PARTNER NAME] ([ADMIN NO.]) – delete the partner line if working solo
GitHub: [PASTE REPO LINK]
---
1. Overview
NP Poster Quest is an Augmented Reality mobile app for visitors and prospective students at Ngee Ann Polytechnic. Users log in, then scan a poster for each of four schools. Each scan makes a 3D model of the school's name appear over the poster and opens an info card, with the description loaded live from a Firebase database. Users collect all four schools to finish the quest.
What content is displayed: a short description of each school and its diplomas, taken from the school pages on np.edu.sg (paraphrased, see References).
Who it is for: visitors and prospective students exploring the campus.
Theme: AR enhancement of existing physical content (posters), with a light collection game (gamification).
The four posters
Poster file	Image name in library	School
`ict.png`	`ict`	School of InfoComm Technology
`de.png`	`de`	School of Design & Environment
`eng.png`	`eng`	School of Engineering (shown as SOE)
`fms.png`	`fms`	School of Film & Media Studies
The poster files are in `[FOLDER, e.g. Assets/AR/Posters]`. Print them at A4 or show them on a second screen.
---
2. How the experience works (game flow)
```
Start screen
   -> Login / Register (Firebase Authentication)
      -> Scan screen ("0 / 4 collected")
         -> Poster detected: 3D model appears + Info Card opens
            -> Collect (saved to Firebase) or Close
               -> repeat for all 4 schools
                  -> End screen ("Quest complete") -> Return to start
```
Wireframes / mockups: [INSERT SCREENSHOTS OF YOUR FIGMA OR CLICKABLE MOCKUP HERE]
Controls
Tap buttons on screen (Start, Log In, Register, Collect, Close, Return to start).
Point the camera at a poster to scan it. The info card opens once per detection. Look away and back to open it again.
Objective and feedback
Objective: collect all 4 schools.
Progress: on-screen counter ("n / 4 collected").
Feedback: the card shows "Already collected" for a repeat, the End screen appears after the fourth school, and login errors show friendly messages.
Answer key / cheats
There is no puzzle to solve. A test account for the marker: `[TEST EMAIL]` / `[TEST PASSWORD]`. Any new email with a 6+ character password can also be registered.
---
3. How the must-haves are met
ITD (AR)
Requirement	Where
Works in the Unity Editor	Uses AR Foundation XR Simulation (Edit > Project Settings > XR Plug-in Management > PC, Mac & Linux Standalone > XR Simulation)
Clear start and end	Start screen, and End screen with "Return to start"
Image tracking	AR Tracked Image Manager + `PosterLibrary` (4 reference images)
Spawned objects interactable through UI	Detection opens an Info Card with Collect / Close buttons
Overarching objective, progress, feedback	See section 2
Non-primitive, textured models	Custom 3D letter models with textures (section 7)
DDA (Firebase)
Requirement	Where
Linked to Realtime Database	`FirebaseManager.cs`
Sensible data structure	Section 5
Authentication	Email/password register and login
Database interaction shown	School info is read on every scan. Collected schools are written on Collect
Database JSON with sample data	`DDA_Asg1_[ProjectName]_Database.json`
---
4. Platforms and how to run
Requirements
Unity 6.3 LTS (6000.3.27f1), Windows or Mac, with the Android Build Support module for the phone build
Packages: AR Foundation (via the AR Mobile template), TextMesh Pro, Firebase Unity SDK (FirebaseAuth, FirebaseDatabase)
Phone build: an ARCore-supported Android device, with a camera and internet connection
Run in the Editor
Open the project folder in Unity Hub and open `Assets/Scenes/SampleScene`.
Make sure `google-services.json` is in `Assets/`, and a copy plus `google-services-desktop.json` are in `Assets/StreamingAssets/` (already included).
Enable XR Simulation (see the table above) and press Play.
Wait about 2 seconds for "Firebase ready" in the Console, then register or log in.
Move the simulated camera so a simulated poster is in view. The model appears and the info card opens.
Run on a phone
Install `ITD_Asg1_[ProjectName].apk`, log in, then scan the printed or on-screen posters.
---
5. Database design (Firebase Realtime Database)
```
schools
  ict:  { name, description }
  de:   { name, description }
  eng:  { name, description }
  fms:  { name, description }
users
  {uid}
    collected
      ict: true
      de: true
      ...
```
`schools` holds the content shown on each info card, so it can be updated in the Firebase console without a new build.
`users/{uid}/collected` records which schools each logged-in user has collected.
Rules
`schools`: readable only by logged-in users, no writes from the app.
`users/{uid}`: readable and writable only by that user.
---
6. Scripts (`Assets/Scripts`)
Script	Purpose
`UIManager.cs`	Shows one panel at a time (Start, Login, Scan, End), progress and error text
`FirebaseManager.cs`	Firebase init, register, login, load school, save collected, friendly auth errors
`LoginController.cs`	Reads the email and password fields and calls FirebaseManager
`GameManager.cs`	Info Card logic, collected set, progress, End screen, reset
`ImageTrackingManager.cs`	Watches tracked posters, spawns and spins the 3D model, triggers the Info Card
---
7. Assets and original work
Original (created for this project, with AI assistance):
The four school posters (`ict`, `de`, `eng`, `fms`)
Login and End screen background images
3D letter models ICT, DE, SOE, FMS and their textures, plus a graduation cap model (`GradCap`) (delete if unused)
UI design: [DESCRIBE YOUR OWN WORK: layout, colours, panels built in Unity]
---
8. References and credits
Unity AR Mobile template and AR Foundation (Unity Technologies): the starting scene, XR Origin and AR Session.
Firebase Unity SDK (Google): Authentication and Realtime Database.
TextMesh Pro (Unity Technologies): UI text.
School information: paraphrased from the Ngee Ann Polytechnic school pages (np.edu.sg/schools-courses/academic-schools/...), accessed December 2026.
Generative AI: Claude (Anthropic) was used to help write the scripts in `Assets/Scripts` (the starter code, then debugged and wired up by the team), and to generate the posters, backgrounds, 3D models and textures listed in section 7. All code from Gen-AI is cited here as required.
[ADD ANY TUTORIALS OR OTHER SOURCES YOU USED]
---
9. Known limitations and bugs
Collected schools are saved to Firebase, but progress is not reloaded after login, so the counter starts at 0 each session.
The info card opens once per detection and will not reopen while the poster stays in view.
Description text is short, and long text is shrunk with Auto Size.
Tested mainly in the Editor with XR Simulation. [STATE WHETHER YOU TESTED ON A PHONE AND ON WHICH DEVICE]
Tracking works best with good lighting and a flat, uncreased poster.
[ADD ANY OTHER BUGS YOU FIND]
---
10. Additional features claimed (see the Feature Checklist PDFs)
Tick only what is shown in the demo video.
Feature	Done?
Deployed to a mobile device	[YES / NO]
Realtime Database rules	[YES / NO]
Handling of user authentication issues	[YES / NO]
User-friendly error messages	[YES / NO]
Custom assets (posters, backgrounds, models)	[YES / NO]
UI elements purposefully used and placed	[YES / NO]
Mobile screen requirements considered	[YES / NO]
