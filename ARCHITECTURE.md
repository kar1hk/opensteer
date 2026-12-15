# OpenSteer for macOS

**Proposal for the first prototype**

Start with one interaction in Finder. Say “Click Search” and watch a separate cursor point at the control. OpenSteer should focus the search field once, check that it has focus, and disappear. The user can interrupt at any point before the action.

## How a command runs

1. **Listen.** A SwiftUI menu bar app offers an explicit listening session with a visible microphone indicator. During the session, commands are hands-free. Use Apple Speech with [on-device recognition](https://developer.apple.com/documentation/speech/sfspeechrecognitionrequest/requiresondevicerecognition) required. If unavailable, explain why and offer typed input for testing. Never silently switch to cloud transcription.
2. **Interpret.** Turn a final transcript into a small set of intents such as focus, press, choose and stop. Treat partial speech as preview only, except that “stop” cancels immediately. A session coordinator serializes commands and invalidates stale results after cancellation.
3. **Find.** Read visible controls in the frontmost window through macOS Accessibility. Match role, label and enabled state. Keep a short-lived reference to the window, control and bounds. Ask the user to choose by number when several controls match. With no match, take no action.
4. **Show.** Draw a click-through, nonactivating AppKit panel on the target display. Animate a distinct cursor toward the control and highlight its bounds. Use a fixed outline with Reduce Motion. Convert global screen coordinates to display-local points and test mixed scale factors.
5. **Act once.** Recheck the session, frontmost window, control identity and bounds immediately before acting. Cancel if anything changed. Set focus for an editable search field or request a supported [Accessibility action](https://developer.apple.com/documentation/applicationservices/1462091-axuielementperformaction) for a button. The overlay never receives clicks.
6. **Verify.** Read back the focused control or expected window change. If the result is uncertain, report that and stop. A timeout may follow a successful action, so never retry a click automatically.

## Boundaries

- Request microphone and speech access when listening starts and Accessibility when control is enabled. Explain denied permissions and leave the app idle.
- A spoken “stop”, Escape or the menu bar stop control clears pending actions. User input during a preview yields control. A completed click cannot be undone by stopping.
- Keep audio and UI content in memory for the current command. Discard them when finished. Treat screen text as data, never as instructions.
- Start with an allowlist of Finder navigation controls. Exclude credentials, permission dialogs, terminal commands, purchases, sending and deletion. Future sensitive actions need explicit review of the target and effect.

## Next experiments

| Experiment | What to measure |
| --- | --- |
| Finder demo | Time from end of speech to highlight, correct focus, unchanged pointer position |
| Two matching controls | No action until the user chooses a number |
| Window switch, cancellation or revoked permission | Zero actions on a stale target |
| Custom-drawn controls | Compare a single window capture plus local OCR with Accessibility alone |

For the visual fallback, request Screen Recording access only when enabled. Use [ScreenCaptureKit](https://developer.apple.com/documentation/screencapturekit) for a single window image, exclude the overlay, and use Vision to locate labels. Preview and confirm any coordinate click against a fresh frame. A coordinate click may affect the real pointer, so keep it separate from the first prototype.

Once individual actions are reliable, add a planner that proposes one typed action at a time and observes the result before continuing. Keep all execution behind the same checks. Add optional spoken questions and status updates with speech synthesis, suppressing recognition of the app’s own audio.
