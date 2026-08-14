# Minecraft Bosses Overlay

A simple Minecraft-themed OBS overlay for tracking boss progression and deaths through Twitch chat.

## Setup

### 1. Download the overlay

Download `overlay.html` from this repository.

### 2. Get a Twitch OAuth token

You need a Twitch OAuth token for the Twitch account that will connect to chat.

You can get an OAuth token from various Twitch OAuth generators.

**Recommended:** [AntiScuff OAuth Generator](https://antiscuff.com/oauth/)

It is one of the easiest options for getting a token.

Log in with the Twitch account you want to use and generate an access token.

**Never share your OAuth token with anyone.**

### 3. Configure the overlay

Open `overlay.html` with a text editor such as Notepad.

Press ctrl + f and type "oauth" and you will find:

```js
const NICK="your_channel_name";
const OAUTH_TOKEN="paste_your_oauth_here";
const CONTROL_CHANNEL="#your_channel_name";
```

Change these three values:

- `NICK` — the Twitch username of the account that owns the OAuth token.
- `OAUTH_TOKEN` — the OAuth token you generated.
- `CONTROL_CHANNEL` — the Twitch channel where you will send the commands.

For example:

```js
const NICK="kaicenat";
const OAUTH_TOKEN="your_oauth_token";
const CONTROL_CHANNEL="#kaicenat";
```

Save the file after making the changes.

### 4. Add the overlay to OBS

Open OBS Studio.

1. Open the scene where you want the overlay.
2. Go to **Sources**.
3. Click **+**.
4. Select **Browser**.
5. Enable **Local file**.
6. Click **Browse**.
7. Select `overlay.html`.
8. Set **Width** to `1920`.
9. Set **Height** to `1080`.
10. Click **OK**.

The area around the overlay is transparent, so it can be placed directly over your gameplay.

## Twitch Commands

Commands are read from the channel specified by `CONTROL_CHANNEL`.

### Unlock bosses



```text
!unlock enderdragon 
!unlock wither 
!unlock warden 
!unlock elderguardian
```


### Unlock all bosses

```text
!unlock all
```

### Lock a boss again

```text
!lock enderdragon
!lock wither
!lock warden
!lock elderguardian
```

### Lock all bosses

```text
!lock all
```

## Death Counter

### Add one death

```text
!death +1
```

### Remove one death

```text
!death -1
```

### Set the death counter to a specific number

For example:

```text
!death 10
```

This sets the counter to:

```text
Deaths: 10
```

### Reset the death counter

```text
!death 0
```

You can also use `!deaths` instead of `!death`:

```text
!deaths +1
!deaths -1
!deaths 10
!deaths 0
```

## Features

- Minecraft-style boss cards
- Four Minecraft bosses
- Locked bosses are shown in grayscale
- Unlock bosses through Twitch chat
- Unlocked bosses get a green border
- Unlocked bosses get a green checkmark
- Death counter
- Transparent background
- Designed for OBS Browser Sources
- Single HTML file
- No external server required

## Bosses

The overlay currently includes:

- Ender Dragon
- Wither
- Warden
- Elder Guardian

## Requirements

- OBS Studio
- A Twitch account
- A Twitch OAuth access token
- A text editor such as Notepad or VS Code

## Customization

The overlay is contained in a single HTML file.

You can edit the HTML and CSS to customize things such as:

- Position
- Size
- Spacing
- Borders
- Fonts
- Colors
- Boss images
- Death counter

If you make changes to the overlay, simply save the HTML file and refresh the Browser Source in OBS.

## Security

Your Twitch OAuth token is a private credential.

**Never publish your personal OAuth token in a public GitHub repository or share it with anyone.**

The `overlay.html` included in this repository uses placeholders instead of a real OAuth token.

If you accidentally publish your token, revoke it and generate a new one.

## Troubleshooting

### The overlay is blank

Make sure:

- `overlay.html` is opening correctly.
- Your OAuth token is entered correctly.
- `NICK` matches the Twitch account associated with the token.
- `CONTROL_CHANNEL` starts with `#`.
- OBS is using the correct `overlay.html` file.

### Commands are not working

Check that:

- The OAuth token is valid.
- The Twitch account can connect to the control channel.
- `CONTROL_CHANNEL` is the correct channel.
- You are sending the command in the control channel.
- The command is spelled correctly.

For example:

```text
!unlock warden
```

### The overlay does not update in OBS

Right-click the Browser Source in OBS and select:

**Refresh**

You can also enable:

**Shutdown source when not visible**

and reopen the source if necessary.

## License

This project is licensed under the MIT License.
