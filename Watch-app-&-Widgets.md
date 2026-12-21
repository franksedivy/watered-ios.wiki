## Apple Watch in 0.7

Today shows progress towards your daily goal. Scroll down to Today’s Drinks for names, amounts and times, newest first. On first setup, wait for preferences to arrive through iCloud before logging.

On a paired iPhone, open **Profile → Syncing → Apple Watch → Drink availability**. Choose drinks by category. Still water is always available. Energy drink, sports drink and electrolyte drink start selected too. The Watch uses the last settings it received, even offline.

Tap **Add**, turn the Digital Crown to choose a serving in your saved unit and tap to select a drink. With only still water enabled, just choose the amount. The list uses default preparations and stays fixed while Add is open. If saving fails, the draft stays available for retry.

A success haptic confirms a local save. Today updates immediately. Private iCloud sync can deliver the entry to iPhone later, even if the phone was away when you logged it. Watch entries never start Apple Health exports.

### Circular complication

Tap the progress ring to open Today. The complication reads a summary saved by Today on the Watch. WidgetKit schedules refreshes, so the ring can lag behind the app. See [device observations](Testing-Approach#07-device-evidence).

## iPhone widgets

Watered’s iPhone widgets show today’s estimated hydration progress using your saved goal and display units.

| Widget | What it shows |
| --- | --- |
| Small Home Screen | Progress and daily goal. |
| Medium Home Screen | Progress, daily goal, remaining hydration and an Add Drink shortcut. |
| Circular Lock Screen | A progress ring and percentage. |

Tap a widget to open Today. On the medium widget, Add Drink opens the form or resumes an unfinished draft.

## Updates

Widgets reflect saved changes to drinks, your goal and display units. iOS controls when they refresh, so the display can lag behind Today.

At the start of a new local day, the widget can show 0% with your saved goal and units without opening Watered. A dash means the hydration estimate is unknown. If the summary is unavailable, for example after a time zone change, the widget shows a water drop. Open Watered to refresh it from your saved data.

## Lock Screen privacy

iOS controls whether progress is visible while the phone is locked. The widget uses a daily summary containing progress, goal and units. Drink history and Apple Health records stay in their respective stores.

[Implementation details](https://github.com/franksedivy/watered-ios/blob/main/Docs/ARCHITECTURE.md#widget-summary-boundary-189) · [Testing](https://github.com/franksedivy/watered-ios/blob/main/Docs/TESTING.md#widget-layouts-and-navigation-192)
