# Student Handout: Update Visual Studio Code on Your Lab VM

Your lab VM may contain an older version of Visual Studio Code. Follow these steps to update VS Code to the latest version before using GitHub Copilot.

## Step 1 — Open Firefox

From your VM, open **Firefox** and go to:

[Visual Studio Code download page](https://code.visualstudio.com/Download?utm_source=chatgpt.com)

## Step 2 — Download VS Code for Debian

The lab VM uses **Debian Linux**.

On the download page, choose:

**Linux → `.deb` → x64**

The VS Code `.deb` installation file will download to your VM, normally into the **Downloads** folder.

> **Important:** Choose `.deb`, not `.rpm`.

## Step 3 — Ignore the "Older Version" Message

If you try to open the downloaded file, you may see:

> **An older version is available in a software channel**

This simply means that the VM's configured software repository contains an older version of VS Code.

**Close this message.**

We will install the newer downloaded version from the terminal instead.

## Step 4 — Open a Terminal

Open a terminal in the VM.

Then go to your Downloads directory:

```bash
cd ~/Downloads
```

Check that the VS Code installer is there:

```bash
ls
```

You should see a file with a name similar to:

```text
code_1.xxx.x-xxxxxx_amd64.deb
```

The exact version number may be different.

## Step 5 — Install the New Version

Run:

```bash
sudo apt install ./code*.deb
```

If prompted:

```text
Do you want to continue? [Y/n]
```

enter:

```text
Y
```

and press **Enter**.

Wait for the installation to finish.

## Step 6 — Verify the Update

Run:

```bash
code --version
```

You should now see the version of VS Code you just installed.

For example:

```text
1.138.x
```

Your version may be newer.

## Step 7 — Restart VS Code

If VS Code is currently running, completely close it:

**File → Exit**

Then reopen VS Code by **double-clicking the Visual Studio Code icon on the VM desktop**.

The existing desktop shortcut will launch the newly installed version.

You can also launch VS Code from the terminal:

```bash
code
```

## Step 8 — Double-Check the Version

Inside VS Code, select:

**Help → About**

Confirm that the version shown is the new version you installed.

## Quick Reference

The main commands you'll use are:

```bash
cd ~/Downloads
ls
sudo apt install ./code*.deb
code --version
```

**Why are we doing this?** The VM may ship with an older VS Code installation. Updating VS Code provides compatibility with current versions and features of extensions such as **GitHub Copilot and Copilot Chat**.