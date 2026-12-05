# Christ Linux Ricing Config

> My visual customization environment and terminal settings for studying and working in a Christ-centered Linux environment.

---

## Linux Prompt

\<img src="images/promptImage.png" alt="Custom Linux prompt">

To set up this prompt, follow the instructions in [`promptSteps.txt`](promptSteps.txt), located in this repository.

---

## Fastfetch

\<img src="images/fastfetch.png" alt="Custom Fastfetch configuration">

Fastfetch is a command-line tool that displays information about your system. This section explains how to customize its appearance to match the configuration shown above.

### 1. Install Fastfetch

Run the following commands:

```bash
sudo add-apt-repository ppa:zhangsongcui3371/fastfetch
sudo apt update
sudo apt install fastfetch
```

After installation, run:

```bash
fastfetch
```

This will verify that Fastfetch is working correctly.

### 2. Generate the configuration file

Run:

```bash
fastfetch --gen-config
```

This generates the default configuration file at:

```text
~/.config/fastfetch/config.jsonc
```

This is the file we will customize.

### 3. Apply the custom configuration

Copy the `config.jsonc` file from this repository into the Fastfetch configuration directory.

If you cloned this repository into your Downloads folder, run:

```bash
cp ~/Downloads/Christ-Linux-Ricing/config.jsonc ~/.config/fastfetch/config.jsonc
```

You also need to copy the custom ASCII art:

```bash
cp ~/Downloads/Christ-Linux-Ricing/Cross.txt ~/.config/fastfetch/Cross.txt
```

**Note:** I got the ASCII art from [Emoji Combos](https://emojicombos.com/). You can find or create your own designs there.

---

## Dock

I'm using **Ubuntu Dock**, which is included by default in Ubuntu.

### 1. Enable transparency

First, set the transparency mode to `FIXED`:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock transparency-mode 'FIXED'
```

### 2. Set the dock opacity

I personally use 65% opacity:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock background-opacity 0.65
```

You can adjust this value according to your preferences.

### 3. Configure the dock

For basic settings such as icon size and screen position, navigate to:

**Settings -> Ubuntu Desktop -> Dock**

My configuration:

- Icon size: 32
- Position on screen: Bottom

---

## Icons: WhiteSur

I'm using **WhiteSur Icons** to give GNOME a cleaner, macOS-inspired appearance.

### 1. Install WhiteSur Icons

Clone the official repository:

```bash
cd ~/Downloads
git clone --depth=1 https://github.com/vinceliuice/WhiteSur-icon-theme.git
cd WhiteSur-icon-theme
```

Install the blue icon theme:

```bash
./install.sh -t blue
```

### 2. Apply the icon theme

Open **GNOME Tweaks** and navigate to:

**Appearance → Icons**

Select the installed WhiteSur icon theme.

The exact theme name may vary depending on the installation.

---

## Credits

- [Fastfetch](https://github.com/fastfetch-cli/fastfetch)
- [WhiteSur Icon Theme](https://github.com/vinceliuice/WhiteSur-icon-theme)
- [Emoji Combos](https://emojicombos.com/)
