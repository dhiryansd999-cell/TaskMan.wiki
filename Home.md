Welcome to the TaskMan wiki!

### How to Use the Overlay
1. Tap the **24/7 Screen Overlay** toggle on the TaskMan Home Screen.
2. Grant the system **"Display over other apps"** (`SYSTEM_ALERT_WINDOW`) permission if requested.
3. A sleek circular bubble appears on the right edge of your screen.
4. **Drag anywhere:** You can freely drag the circle to any position on your screen.
5. **Tap once:** The circle smoothly expands into a full frosted-glass task manager interface.
6. **Add or complete tasks:** Type a task, pick a category, set a reminder, or review scheduled tasks.
7. **Tap outside / Collapse button:** The window cleanly collapses back into the compact floating bubble.

---

## 2. 🎯 4-Second Smart Auto-Docking

To keep your screen clean and avoid obstructing videos, games, or work apps:

* **Idle Countdown:** If the floating bubble remains untouched for **4 seconds**, it automatically docks itself to the nearest screen edge.
* **Opacity Dimming:** While docked, the bubble fades to **38% opacity**, becoming nearly invisible.
* **Instant Wake-Up:** Simply tap or drag the docked half-circle to wake it up to 100% opacity, or tap again to immediately expand the task sheet.

---

## 3. 👆 Bouncy Swipeable Task Views

TaskMan organizes your tasks into 4 dedicated views powered by a physics-based `PageView`:

| Tab | Badge | Description |
| :--- | :--- | :--- |
| **Pending** | `activeCount` | Shows all active tasks that require your immediate attention. |
| **Scheduled** | `scheduledCount` | Filters for tasks with an upcoming reminder alarm. |
| **All** | `totalCount` | Comprehensive list of all items across categories. |
| **Completed** | `doneCount` | History of all finished tasks with completion timestamps. |

### Gestures & Navigation
* **Swipe Left / Right:** Seamlessly glide between tabs with natural spring physics.
* **Tap Filter Pill:** Tap any tab badge at the top to jump directly to that category with haptic feedback.
* **Quick Category Tags:** Assign tasks to **Office**, **Personal**, **Urgent**, **Work**, **Meetings**, or **Errands**.

---

## 4. ⏳ "Verification Vanishing" Mode (Undo Protection)

Accidentally marking a task as done is frustrating. TaskMan introduces a unique **Verification Vanishing** mechanism:

1. **Tap the check circle** on any active task.
2. The task does **not** instantly disappear. Instead, it enters an active **2.6-second verification countdown**.
3. A progress bar animates across the card, and an **"Undo"** button appears immediately.
4. If you made a mistake, tap **Undo** to instantly restore the task to active status.
5. If untouched after 2.6 seconds, the task triggers a subtle haptic feedback vibration and smoothly vanishes into the **Completed** tab.

---

## 5. ⏰ Intelligent Reminders & Snooze Engine

Never miss an important meeting or errand with TaskMan's multi-layered reminder service:

### In-App Due Dialog
When a task reaches its scheduled time while using the app or overlay, an immediate **Due Reminder Dialog** triggers with audible feedback and heavy haptic pulses.

### Quick Snooze Presets
Tap the alarm icon on any task or on the Due Dialog to access instant snooze shortcuts:
* **+ 15 Minutes:** Quick buffer for immediate focus.
* **+ 30 Minutes:** Short delay for calls or quick breaks.
* **+ 1 Hour:** Postpone to the next work block.
* **Tomorrow Morning:** Reschedules to 9:00 AM the following day.
* **Custom Date & Time:** Select any exact date and time with standard date/time pickers.
* **"Mark as Still Pending":** Clears the alarm but triggers a persistent reminder notification in your Android notification shade.

---

## 6. ⚡ 120Hz – 165Hz High Refresh Rate Engine

TaskMan is tuned for modern ultra-smooth displays (AMOLED, LTPO, OLED):

* Uses `flutter_displaymode` at startup to communicate with Android's SurfaceFlinger and request the highest available mode (90Hz, 120Hz, 144Hz, or 165Hz).
* Eliminates the 60Hz default throttle imposed by some device skins (MIUI, OneUI, ColorOS).
* The active refresh rate is displayed live on the top status pill of the home screen.

---

## 7. 🖤 Pure OLED & Paper Light Themes

TaskMan avoids generic grays and uses deliberate, high-contrast monochrome design tokens:

* **OLED Dark Mode:** Pure `#000000` background. On AMOLED screens, black pixels are completely powered off, maximizing battery longevity while providing punchy contrast.
* **Paper Light Mode:** Clean `#FFFFFF` paper-white background with subtle zinc borders and dark charcoal typography.
* **One-Tap Switcher:** Tap the pill in the upper-right corner at any time to toggle themes instantly across both the main app and system overlay.
