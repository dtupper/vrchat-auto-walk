# VRChat Auto Walk

Save your index controller's thumbstick. I got tired of holding the stick forward every time I wanted to walk long distances in a VRChat world. Start walking with a quick flick or a press, then let go. It's a small Windows app that sits in the tray, and it works with VRChat through SteamVR or in desktop mode.

It never touches the game itself. It reads your controllers through SteamVR, or your keyboard and mouse while VRChat is the window in front, and tells VRChat to walk using OSC, which is built into VRChat.

## Setting it up

1. Download the zip from the [latest release](../../releases/latest) and unzip the whole thing. The exe needs the files that come with it, so keep them together.
2. In VRChat, open the round action menu and go to Options > OSC, then switch Enabled on.
3. Open `VRChat Auto Walk.exe`. There's no window. Look for the purple icon in the tray by your clock (it may be hiding behind the little ^ arrow).

If you play in VR, you can open it before or after SteamVR. To have SteamVR open it for you from then on, right-click the tray icon while SteamVR is running and tick "Start with SteamVR".

Windows may warn you the first time, because the app isn't signed. If you don't want to run an exe from a stranger, fair enough: the source is all here and you can build it yourself with the steps below.

## Walking on desktop

Right-click the tray icon to pick how you want to start walking. You can tick both methods and use whichever you like, or untick both to turn the desktop controls off.

| Method | Forward | Backward | To stop |
| --- | --- | --- | --- |
| Mouse 5 / Mouse 4 (on by default) | Press Mouse 5 | Press Mouse 4 | Press the same button again |
| Double-tap W / S | Tap W twice, quickly | Tap S twice, quickly | Press the opposite key |

Mouse 4 and Mouse 5 are the thumb buttons on the side of the mouse, which go back and forward in a web browser. If you're walking one way and press the button for the other, you turn around and keep walking.

S stops you when you're walking forward and W stops you when you're walking backward, even if you started with the mouse.

You keep walking when you switch to another window, but your keys can't stop you until you switch back. "Stop walking" in the tray menu works from anywhere.

Auto Walk can't tell when you're typing in VRChat's chatbox. Typing the opposite letter there stops you, and with double-tap a "www" or "ss" on its own can start you walking. Typing can't start you walking if only the mouse buttons are ticked.

## Walking in VR

Right-click the tray icon to pick how you want to start walking and which hand to use.

| Method | Forward | Backward | Works on |
| --- | --- | --- | --- |
| Double-flick the stick (default) | Flick up twice | Flick down twice | Any controller |
| Press the pad | Press the top | Press the bottom | Index |
| Slide on the pad | Slide forward | Slide back | Index |
| Double-tap the pad | Tap the top twice | Tap the bottom twice | Index |
| D-pad | Up | Down | Steam Frame, left hand only |

You'll get a little buzz on your controller when you start walking, and lighter one when you stop.

To stop, push the left stick the opposite way, or do your chosen gesture in the opposite direction. There's also a "Stop walking" option in the tray menu.

## Things worth knowing

- You always move at running speed, as if you were holding Shift, in worlds that allow running.
- You keep walking while the SteamVR overlay is open, but your controllers can't stop you until you close it.
- You stop if VRChat or SteamVR closes. If you started walking with a controller, you also stop when it turns off.
- If SteamVR opened Auto Walk, it closes with SteamVR. If you opened it yourself, it stays open.
- The desktop controls also work in VR while VRChat is the window in front on your monitor. You can turn them off in the tray menu.
- If you run VRChat as administrator, run Auto Walk as administrator too, or Windows won't let it see your keys.
- If you move the folder, tick "Start with SteamVR" again so SteamVR can find it.

I've used the stick, pad press and pad slide on Index controllers. I haven't been able to try it on the Steam Frame D-pad, or Touch and Vive controllers on real hardware. If you have, [tell me how it went](../../issues).

## If it isn't working

Start walking with your chosen method, then check whether you got a buzz from the controller. On desktop, point at the tray icon instead and see whether it says "forward" or "backward".

- If it did, but your avatar doesn't walk: VRChat isn't getting the command. Open the action menu, go to Options > OSC, and turn Enabled off and on again.
- If it didn't: Auto Walk didn't pick up your input. Make sure VRChat is running, then right-click the tray icon and check that the correct method and hand are selected.

## Building it yourself

Run `build.bat`. It uses the C# compiler that already comes with Windows, so you don't have to install anything.

There's a set of built-in checks you can run from PowerShell:

```powershell
Start-Process '.\VRChat Auto Walk.exe' '--selftest' -RedirectStandardOutput test.txt -Wait; Get-Content test.txt
```

## License

[MIT](LICENSE). This is a fan project and has nothing to do with VRChat or Valve.
