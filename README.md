Snaplet

Snaplet is a custom macOS window snapper that allows you to instantly move and resize the currently active window to predefined screen positions.

Built natively in Swift using SwiftUI and the macOS Accessibility APIs, Snaplet provides fast, clean, distraction-free window management without bloated window manager features.

⸻

What It Does

Snaplet detects the last active application window and resizes it to:
	•	Left half of the screen
	•	Right half of the screen

It focuses on simplicity and reliability — no complex layouts, no heavy background services.

⸻

Why Snaplet?

macOS does not provide native one-click half-screen snapping like Windows.

Snaplet fills that gap with:
	•	Immediate snapping
	•	Lightweight footprint
	•	Minimal UI
	•	Native macOS integration

It’s a focused utility built for speed.

⸻

Features
	•	Detects frontmost window
	•	Snaps window to left or right half
	•	Uses macOS Accessibility APIs for control
	•	Native SwiftUI interface
	•	Minimal resource usage

⸻

Requirements
	•	macOS
	•	Accessibility permission enabled

⸻

Installation

Run Locally (Developer Mode)
	1.	Clone the repository
	2.	Open in Xcode
	3.	Build and run

Accessibility Permission

Snaplet requires permission to control other apps:
	1.	Open System Settings
	2.	Go to Privacy & Security
	3.	Select Accessibility
	4.	Enable Snaplet

Without this permission, window snapping will not function.

⸻

Built With
	•	Swift
	•	SwiftUI
	•	macOS Accessibility API
	•	Xcode

⸻

Future Improvements
	•	Keyboard shortcuts
	•	Custom snap ratios (⅓, ¼, etc.)
	•	Multi-monitor support
	•	Menu bar mode
	•	User preferences panel

⸻

License

MIT License
