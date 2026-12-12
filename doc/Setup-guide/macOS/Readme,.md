# How to Install Burp Suite on macOS | Setup Guide

![Tested](https://img.shields.io/badge/Tested-macOS-2D2D2D?style=flat&logo=apple&logoColor=white)
![Java](https://img.shields.io/badge/Java-25-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-Professional-FF6633?style=flat&logo=burpsuite&logoColor=FF6633)
![Guide](https://img.shields.io/badge/Guide-Beginner_Friendly-2E8B57?style=flat)
![Purpose](https://img.shields.io/badge/Purpose-Educational-007EC6?style=flat)
![Package](https://img.shields.io/badge/Package-JAR-2D2D2D?style=flat&logo=java&logoColor=white)


A beginner-friendly guide to installing and setting up **Burp Suite on macOS** for web application penetration testing.

## Prerequisites

Before starting, make sure you have the following:

| Requirement | Description |
|---|---|
| Operating System | macOS |
| Java | Java 17 or later for JAR installations |
| Burp Suite | Official Burp Suite `JAR` file only. |

**Note:** The native macOS installer includes its own Java runtime, so a separate Java installation is not required when using it.

## Step 1: Prepare the Installation Directory

I created a folder named `burpsuite` inside my Documents directory and placed the downloaded JAR files inside it.

My directory structure looks like this:

```text
Documents/
└── burpsuite/
    ├── burpsuite.jar
    └── burp-loader.jar
```

## Step 2: Check Java Installation

I checked the installed Java version using:

```bash
java -version
```

Java 25 is already installed on my macOS system.

<div align="center">
  <img width="1450" height="356" alt="Burp Suite installation directory" src="https://github.com/user-attachments/assets/6a6aa00f-1ed4-4d43-9479-0854be689851" />
</div>

## Step 3: Launch Burp Suite

After confirming Java is installed, I navigate to my Burp Suite directory and launch the `burp-loader.jar` using:

```bash
cd ~/Documents/burpsuite
java -jar burp-loader.jar
```

<div align="center">
  <img width="1600" height="802" alt="launch" src="https://github.com/user-attachments/assets/b21a5be2-f46c-4547-9193-454e9a47f12a" />
</div>

After opening Burp Loader, click the **Run** button to launch Burp Suite.

The first launch may take some time, so wait for it to load. Avoid clicking Run repeatedly, as this may open multiple Burp Suite windows.

## Step 4: Complete Initial Setup

Once Burp Suite opens, the startup wizard will appear.

I select **Burp Suite Professional** and proceed with the setup.

<div align="center">
  <img width="1280" height="800" alt="2" src="https://github.com/user-attachments/assets/c24d6086-385c-4052-851c-8dda5d3d0d4a" />
</div>

Next, I review and accept the terms and conditions to continue.

<div align="center">
  <img width="1280" height="800" alt="3" src="https://github.com/user-attachments/assets/70d6fb97-4355-44f4-8c6b-9e00100b6eec" />
</div>

## Step 5: Activate Burp Suite

Copy the licence key from `Burploader`, paste it into `Burp Suite`, and click **Next**.

<div align="center">
  <img width="1280" height="800" alt="4" src="https://github.com/user-attachments/assets/2222b01a-bc85-4762-96df-968edda30dd4" />
</div>

## Step 6: Manual Licence Activation

Then click the **Manual Activation** tab in Burp Suite.

<div align="center">
  <img width="1280" height="800" alt="5" src="https://github.com/user-attachments/assets/ec104f2a-19fa-456c-aa3b-e9d91698ed3c" />
</div>

**Now the manual activation process begins.:**

<div align="center">
  <img width="1280" height="800" alt="7" src="https://github.com/user-attachments/assets/4b9bddab-10aa-44d8-a255-3b4c8d0f34b1" />
</div>

1. I click **Copy request** in Burp Suite and paste it into the **Activation Request** tab in Burp Loader.
2. Copy the `Activation Response` from Burp Loader, paste it into the `Paste Response` field in Burp Suite, and click **Next**.

<div align="center">
  <img width="1280" height="800" alt="6" src="https://github.com/user-attachments/assets/1ed844f3-2109-4519-a1d6-4a75da11a4ab" />
</div>

3. Click **Next** to complete the activation.

<div align="center">
  <img width="1280" height="800" alt="Burp Suite activation completed" src="https://github.com/user-attachments/assets/19249b0c-cedc-49e0-ae31-86d9e102f65b" />
</div>

That's it! Burp Suite Professional is ready to use.

To launch Burp Suite next time, open Terminal, navigate to the installation directory, and run:

```bash
cd ~/Documents/burpsuite
java -jar burpsuite.jar
```

<div align="center">
  <img width="1280" height="800" alt="7" src="https://github.com/user-attachments/assets/19249b0c-cedc-49e0-ae31-86d9e102f65b" />
</div>

## Step 7: Create a Burp Suite Shortcut on macOS (Optional)

Unlike Windows or Linux, Burp Suite does not automatically create a desktop shortcut on macOS.

After configuring Burp Suite, open Burp Loader, click **Create Shortcut**, and create the shortcut.

<div align="center">
  <img width="1600" height="1149" alt="Create Burp Suite shortcut on macOS" src="https://github.com/user-attachments/assets/f3b9fc94-a8ec-4f11-816e-acbebe437ee0" />
</div>

Once the shortcut is created, locate `Burp Suite Pro.command` in your Home directory.

Move the shortcut to the **Applications** folder.

<div align="center">
  <img width="1600" height="1516" alt="Move shortcut to Applications folder" src="https://github.com/user-attachments/assets/9aaacfc5-dfd9-4bcf-95fc-e336cfcc7d9a" />
</div>

You can now find the launcher in Applications and double-click it to open Burp Suite.

<div align="center">
  <img width="1280" height="800" alt="Burp Suite launched on macOS" src="https://github.com/user-attachments/assets/fdca3db9-777f-49db-ab9b-30f3dcc3b8b5" />
</div>

**Done!**

**Happy Hacking!**

