# Gate

Answer your MyGate visitors from the notch of your Mac, and pre-approve the ones you expect, without your phone.

![One visitor at the gate, in the three themes of Gate](cards.png)

- When somebody is at the gate or an order is on its way, a card comes out of the notch with the photo, the name and large buttons. Gate makes one sound, and the app you work in keeps the keyboard.
- Approve, deny or leave at gate, from the card or from the notification.
- Click the notch or the Dock icon to pre-approve a guest, a delivery, a cab or a service such as a plumber, and to see who came.
- A guest gets an invite image with a QR code and the entry code. You share it yourself. Gate never sends it.

**Gate is an unofficial personal tool.** MyGate did not make it, does not support it and can break it with any update. Gate can miss somebody, so keep the MyGate app and its alerts on your phone.

## Install

You need a Mac with Apple silicon (M1 or later) and macOS 15 or later.

1. Open Terminal: press Command-Space, type `Terminal` and press Return.
2. Copy this line with the button at its right end, paste it in Terminal and press Return:

   ```sh
   curl -fsSL --connect-timeout 10 --retry 5 https://github.com/heytulsiprasad/gate-releases/releases/latest/download/install.sh | sh
   ```

3. Gate opens at the top of the screen. Allow its notifications and choose a theme.
4. Sign in with the phone number from your MyGate app and the code from the text message. Your phone stays signed in.
5. Turn on "Open Gate when I log in" in the "…" menu of the panel.

The line runs [this script](https://github.com/heytulsiprasad/gate-releases/releases/latest/download/install.sh), and you can read it first. It downloads Gate from this page, checks that its developer signed it, puts it in Applications and opens it. Like any program from the internet, run it only if you trust the person who sent you here.

- **"Possible malware, Paste blocked"?** macOS shows this to people who seldom use Terminal, for every command from a browser or a chat, because scammers also ask people to paste commands. If you trust this one, click "Paste Anyway".
- **The download does not work?** Some internet providers slow down or block GitHub. Run the line again, or use the hotspot of your phone.
- **Do not download `Gate.zip` with a browser.** Gate is signed but Apple has not checked it ("notarized"), so macOS blocks a copy from a browser.

## Updates

Gate updates itself. It looks for a new version one minute after each start and then every six hours. It changes to the new version when nobody is at the gate and you have not used Gate for five minutes. It waits while a form is half filled, for up to an hour while an invite is open, and as long as you are signed out.

The "…" menu shows the version. There you can also choose "Update now", or turn off "Update automatically".

If Gate does not start or does not update, quit it and run the line above again. You stay signed in.

## Good to know

- Your phone rings first, because Gate asks MyGate about every 10 seconds. A visitor that the guard clears quickly can be missed.
- Nothing arrives while the Mac sleeps, while it is offline or while Gate is not open.
- Gate never approves anybody without your click.
- Gate uses the flat that was active in the phone app when you signed in.
- On a Mac without a notch the card opens below the menu bar. Use the Dock icon to open the panel.

## Your data

- Gate talks to MyGate, loads the photos and logos that MyGate names, and asks GitHub for updates. It sends nothing to its developer.
- Your sign-in stays in the Keychain of your Mac.

## Remove Gate

Choose "Sign out" in the "…" menu, quit Gate and move it from Applications to the Trash.
