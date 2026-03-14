# LCVSR — Local Communications & Frequency Scanner Resource
### by KJ7TNY | Built with Apache Cordova 13 | Android SDK 36 | Linux Mint

---

## 📡 About This App

LCVSR is an Android app that provides local radio frequency listings for businesses, public safety, and other licensed users in the area. The app is updated approximately every 6 months as new licenses are issued and frequency data is collected.

---

## 🔧 Developer Workflow

This is a simple Cordova-based Android app. Updates involve editing HTML files, building the APK, and publishing a new release. Here's how it all works:

---

### SECTION 1 — Edit Your HTML Files

**Step 1 — Open the File Manager**

Navigate to:
```
Home Folder → LCVSR → www
```
The `www` folder contains all your HTML files. These are the files you edit to add new frequencies, update business info, or make any content changes.

**Step 2 — Edit an HTML File**

- Right-click on the HTML file you want to edit (e.g. `index.html`)
- Select **"Open With Text Editor"** from the menu
- Make your changes — add a new frequency, update a business name, whatever you need
- Save the file with **Ctrl + S** then close the editor

> ✅ All HTML files share the same structure so edits are quick and consistent.

---

### SECTION 2 — Build the Android APK

**Step 3 — Open a Terminal in Your Project Folder**

Option A (easiest): In the File Manager, right-click inside the LCVSR folder and select:
```
"Open Terminal Here"
```

Option B: Open a terminal normally and type:
```bash
cd ~/LCVSR
```

Your terminal prompt should show:
```
minty@HS-P1:~/LCVSR$
```

**Step 4 — Build the APK**

```bash
cordova build android
```

The first build after a reboot takes a couple of minutes. Subsequent builds are faster. When done you will see:
```
BUILD SUCCESSFUL
```

**Step 5 — Find Your APK File**

Your finished APK is always located at:
```
~/LCVSR/platforms/android/app/build/outputs/apk/debug/app-debug.apk
```

---

### SECTION 3 — Push Updates to GitHub

**Step 6 — Configure Git (first time only on a new machine)**

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```
Use the same email address as your GitHub account.

**Step 7 — Push Your Edited Files to GitHub**

Make sure you are in the LCVSR folder (prompt shows `~/LCVSR$`), then run:

```bash
git add .
git commit -m "Updated frequencies and business listings"
git push
```

> ✅ Change the message in quotes to describe what you updated, e.g. `"Added new police freq"` or `"Spring 2026 update"`.

---

### SECTION 4 — Publish a New Release on GitHub

**Step 8 — Upload the APK as a GitHub Release**

1. Go to [https://github.com/KJ7TNY/LCVSR](https://github.com/KJ7TNY/LCVSR) in your browser
2. Click **"Releases"** on the right side of the page
3. Click **"Draft a new release"**
4. Click **"Choose a tag"** and type a new version number like `v1.4` then click **"Create new tag"**
5. Give the release a title, e.g. `Spring 2026 Update`
6. Add notes about what changed in the description box
7. Drag and drop your `app-debug.apk` file into the **"Attach binaries"** area at the bottom
8. Click **"Publish release"** — Done! 🎉

> ✅ Tip: Rename the APK before uploading so users know the version, e.g. `LCVSR-v1.4.apk`

---

### SECTION 5 — Quick Reference Cheat Sheet

Every update from start to finish:

```bash
# 1. Edit HTML files in ~/LCVSR/www/ using the text editor

# 2. Navigate to project folder
cd ~/LCVSR

# 3. Build the APK
cordova build android

# 4. APK is at:
#    platforms/android/app/build/outputs/apk/debug/app-debug.apk

# 5. Push to GitHub
git add .
git commit -m "your update message here"
git push

# 6. Go to GitHub → Releases → Draft new release → upload APK
```

---

## 🛠️ Full Fresh Install (New Machine)

If you ever need to set up Cordova from scratch on a new Linux Mint machine:

```bash
# Install NVM and Node.js
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
# Close and reopen terminal, then:
nvm install --lts

# Install Java JDK 17
sudo apt update && sudo apt install openjdk-17-jdk -y

# Add to ~/.bashrc
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' >> ~/.bashrc
echo 'export PATH=$PATH:$JAVA_HOME/bin' >> ~/.bashrc

# Download Android Command Line Tools from:
# https://developer.android.com/studio#command-tools
# Then:
mkdir -p ~/Android/Sdk/cmdline-tools
unzip ~/Downloads/commandlinetools-linux-*.zip -d ~/Android/Sdk/cmdline-tools/
mv ~/Android/Sdk/cmdline-tools/cmdline-tools ~/Android/Sdk/cmdline-tools/latest

# Add to ~/.bashrc
echo 'export ANDROID_HOME=$HOME/Android/Sdk' >> ~/.bashrc
echo 'export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin' >> ~/.bashrc
echo 'export PATH=$PATH:$ANDROID_HOME/platform-tools' >> ~/.bashrc
source ~/.bashrc

# Install Android SDK platforms
sdkmanager --licenses
sdkmanager "platform-tools" "platforms;android-36" "build-tools;36.0.0"

# Install Gradle
sudo apt install gradle -y

# Install Cordova
npm install -g cordova

# Clone project and set up
git clone https://github.com/KJ7TNY/LCVSR.git
cd LCVSR
cordova platform add android
cordova requirements
```

When `cordova requirements` shows all green checkmarks — you're ready to build! ✅

---

## 📦 Releases

Check the [Releases](https://github.com/KJ7TNY/LCVSR/releases) page for the latest APK download.

---

*LCVSR — KJ7TNY | Apache Cordova 13 | Android SDK 36 | Linux Mint*
