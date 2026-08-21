# RELAY — View-Only Screen Share

Share your screen with someone else via a short room code — they can only
**watch**, never control or type on your device.

## How to use it

**Sharing your screen:**
1. Open `relay-screen-share.html`, stay on "Share my screen."
2. Click "Generate room code" → you get a 6-character code and a link.
3. Send the code or link to the other person (WhatsApp, anything).
4. When they join, you'll see "Viewer is here" — click **Start sharing**.
5. Your browser's own system prompt asks which screen/window to share.
   Nothing shares until you approve that.
6. Click **Stop sharing** anytime to end it instantly.

**Watching a share:**
1. Open the tool, switch to "Watch a share" (or just open the link you
   were sent — it fills the code in automatically).
2. Enter the code, tap **Join session**.
3. Wait for the other person to approve — video appears once they do.

## What it can't do (by design)

- **No remote control.** There is no code path anywhere in this tool that
  sends input back to the sharer — it's structurally impossible for the
  viewer to click or type on your device.
- **iOS can't be the sharer.** Safari on iOS doesn't support screen capture
  from a web page. iOS works fine as a *viewer*, just not as the source.
- **Different mobile networks may fail to connect.** This uses direct
  peer-to-peer WebRTC with STUN only, no TURN relay server. Same Wi-Fi is
  the most reliable case. Across two different cellular networks, a
  connection can sometimes fail — that's a NAT/firewall limitation, not a
  bug, and fixing it would require running a TURN relay server.

## Tech

- WebRTC for the actual video stream (peer-to-peer, not routed through any
  server once connected).
- [PeerJS](https://peerjs.com) + its free public broker for signaling
  (exchanging connection info between the two browsers). This is why it
  works between two independent devices/browsers with no backend of our
  own — Claude's in-app storage APIs only work inside Claude's own artifact
  viewer, not in a plain shared HTML file, so this had to use an external
  signaling service instead.
- Single self-contained HTML file, no build step.

## Known troubleshooting

If the video shows up black:
- Check the sharer's own local preview (shown right after they approve the
  screen prompt) — if *that's* black too, it's almost always because you
  tested by sharing "This Tab" while both roles were open in the same
  browser. Browsers deliberately blank self-referential tab capture to
  avoid infinite mirror loops. Choose "Entire Screen" or "Window" instead,
  or test across two actual separate devices.
- If the sharer's preview looks fine but the viewer's stays black, tap the
  video once — some browsers block autoplay until there's a user
  interaction.
