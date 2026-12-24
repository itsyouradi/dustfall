![Dustfall — Snap to vanish. Snap to return.](screenshots/banner.png)

<p align="center">
  <strong><a href="https://dustfall-itsyouradi.netlify.app/">Launch Dustfall</a></strong> &nbsp; · &nbsp;
  <a href="#try-it">Try the demo</a> &nbsp; · &nbsp;
  <a href="#on-a-phone">Mobile gallery</a> &nbsp; · &nbsp;
  <a href="#controls">Controls</a>
</p>

A finger snap freezes one frame from your camera. Thousands of particles carry its colors away. Snap again halfway through and the particles turn around, retrace their paths and blend back into the live feed.

[![Dustfall’s start screen with a monochrome portrait, Start camera and Try demo](screenshots/desktop-home.webp)](https://dustfall-itsyouradi.netlify.app/)

## Try it

**Without a camera** — Open [Dustfall](https://dustfall-itsyouradi.netlify.app/) and select **Try demo**. The bundled portrait runs through the same effect without requesting camera or microphone access. Select **Restore** to bring it back or **Replay demo** for another pass.

| The dissolve begins | Particles drift away |
| :---: | :---: |
| ![The top of the sample portrait breaking into particles](screenshots/start.jpg) | ![Particles carrying the image across the preview](screenshots/desktop-dust.webp) |

**With your own camera** — Select **Start camera**, allow camera and microphone access, then wait for **Listening for snaps**. Snap near the microphone once to vanish and a second time to return. Leave about half a second between snaps.

<details>
<summary><strong>View the camera guide and replay controls</strong></summary>

![In-app guide to camera permissions, snap detection and restoring the image](screenshots/guide.png)

![The empty frame after the dissolve, with Restore and Replay demo controls](screenshots/replay.png)

</details>

## On a phone

<table>
<tr><th width="33%">Start</th><th width="33%">Dissolve</th><th width="33%">Settings</th></tr>
<tr>
<td valign="top"><a href="screenshots/phone-home.webp"><img src="screenshots/phone-home.webp" alt="Mobile camera and demo choices"></a></td>
<td valign="top"><a href="screenshots/phone-dust.webp"><img src="screenshots/phone-dust.webp" alt="Dust separating from the portrait in a vertical frame"></a></td>
<td valign="top"><a href="screenshots/phone-settings.webp"><img src="screenshots/phone-settings.webp" alt="Phone settings with direction and speed controls"></a></td>
</tr>
</table>

## Controls

| To do this | Use |
| --- | --- |
| Trigger the effect manually | **Vanish**, **Restore** or **Space** while the preview has focus |
| Adjust to the room | **Tune mic**, then snap twice about a second apart from your usual distance |
| Change how the dust moves | Choose left, up or right and slow, normal or fast in **Settings** |
| Keep snap detection but mute playback | Turn off **Sound effects** |
| Use only the camera | Disable the microphone and use the manual buttons |
| End a session | Select **Stop camera** to release both devices |

![Desktop settings with independent microphone, sound, mirror, direction and speed options](screenshots/desktop-settings.webp)

## Behind the effect

**Audio.** Web Audio measures how quickly a sound rises and fades, then compares its energy across frequency bands. A sharp keyboard click or a clap can still register as a snap. Try tuning again if you move to a noisier room.

**Rendering.** A noise map determines which parts of the captured frame disappear first. WebGL draws the particles, with a Canvas 2D fallback. The renderer can reverse the motion from the point where the second snap arrives.

**Privacy.** Camera frames and microphone audio are processed in the browser. Dustfall saves sensitivity and sound preferences on the device. Every screenshot here uses the demo portrait.

The vanish sound uses a [burning-paper recording by Kasfar Ember Ambience](https://www.youtube.com/shorts/ZTo9ktoql1U). This repository contains the public tour. The source stays private.
