# Sharing and presenting

Share your screen, a window, or live content in calls and meetings, as in
Teams.

## The share tray

**Share** in the call toolbar opens Teams' share tray:

- **Include sound**: share your computer's sound too.
- **Presenter mode**: **Content only**, **Standout** (you in front of your
  content), **Reporter** (the content beside you, news style) and
  **Side-by-side**; the camera-based modes need your camera on. **Add
  background** picks the backdrop behind you in Standout. People watching
  in Teams desktop see your Standout or Reporter camera with a black box
  where the background was cut out; people in OST see it cut out (see
  [Differences from Teams](Differences-from-Teams#known-limits)).
- **Screen** and **Window**: pick what to share.
- **Share content**: **PowerPoint Live**, **Excel Live**, **Microsoft
  Whiteboard**, **Content from camera** and **Video**.

![The share tray](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-tray.png)

**Screen** and **Window** go through your desktop's screen-cast picker
(xdg-desktop-portal), where you choose the screen or window to share; it
needs `xdg-desktop-portal` and your desktop's backend. Starting OST with
`OST_SCREENCAST_RESTORE=<file>` shares the same screen or window again
without the picker.

![The desktop's screen-cast picker](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-portal.png)

- **Share in a 1:1 call** works the same way (and a chat's **More chat
  options ▸ Share screen**, Ctrl+Shift+E, calls the chat and shares).
- **Receiving**: when someone shares, their content fills the stage with
  their video beside it; **View ▸ Focus on content** hides the videos.

![Sharing in a 1:1 call](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-1to1.png)

![Someone's share on the stage](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-receive.png)

## Presenting

- While you share, Teams' **sharing control bar** sits at the top of the
  screen: "You're sharing your screen", **Chat**, **People**, **Camera**,
  **Mic**, **Layout** (presenter modes), **Give control**, **Annotate**,
  **Share sound**, **Optimize** (for video content), **Pin toolbar**, and
  **Stop sharing**.
- **Presenter modes** put you in front of or beside your content
  (**Standout**, **Reporter**, **Side-by-side**), with the background you
  added.
- **Give control**: pick someone; they can then control your shared
  screen until you **Take back**. Someone can also ask to **Take control**,
  and you **Give control** or **Deny** from the alert. When you share a
  single window on Wayland, OST can't find where the window is, so it
  answers that control isn't allowed, as Teams does when control is off.
- **Viewers**: **Take control** in the bar asks "Request control?"
  (**Request**); the button then reads **Waiting for approval** until the
  presenter answers. People who join while someone already shares can
  take control too. While you control someone's screen, your clicks and
  typing go to it; **Stop control** ends it. On Linux the desktop asks the
  presenter once (Remote Control) before input reaches their screen.
- Your second share in the same call, and a camera turned off and on
  again, reach everyone, OST and Teams alike.

![The sharing control bar](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-control-bar.png)

![The share tray with Standout picked under Presenter mode](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-presenter-tray.png)

![A viewer's stage: OST Test 3 presenting a window in Standout, the presenter cut out in front of the content](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-presenter.png)

![A viewer's bar with Waiting for approval after Take control ▸ Request](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-control.png)

![The presenter's alert under the sharing bar: "OST Test 1 is requesting control." with Deny / Give control](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-control-alert.png)

## Content

- **PowerPoint Live**: share a presentation from OneDrive (**Browse
  OneDrive**, **Browse my computer**); you see your notes, slides and the
  audience, others follow along (or browse on their own). **Cameo** puts
  your video into the slides.
- **Excel Live**: share a workbook for everyone to work on together.
- **Microsoft Whiteboard**: **Start Whiteboard** to draw together.
- **Annotate**: while you share your screen, **Start annotation** lets
  everyone draw on it.
- **Content from camera**: share a **Whiteboard** or a **Document** through
  a camera (edge detection, **Overlay presenter**, **Rotate**), or live
  **Video**.

![Whiteboard in a meeting](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-whiteboard.png)

![Excel Live on the stage](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-excel.png)

![PowerPoint Live presenter view with a test deck](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-ppt.png)

![Annotate on a shared screen as a viewer sees it, with Whiteboard's annotation toolbar](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-annotate.png)

![Content from camera: a whiteboard through a camera, cleaned up, with Scan Again and Share](https://raw.githubusercontent.com/wiki/RandyNorthrup/ost/images/share-camera.png)
