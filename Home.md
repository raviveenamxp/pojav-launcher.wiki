Welcome to the pojav-launcher wiki!
[Pojav-Launcher.com](Pojav-Launcher.com) works by allowing Android and iOS devices to run the **Java Edition** of Minecraft, which normally is only available for desktop operating systems. It does this by combining several technical components that emulate or adapt desktop Java environments for mobile platforms.

---

### 🧩 Core Components of How PojavLauncher Works

1. **🧱 Java Runtime Environment (JRE) for Android/iOS**

   * Minecraft: Java Edition is written in Java, so PojavLauncher includes a **custom JRE** that can run on Android or iOS.
   * This JRE is based on **OpenJDK** and optimized for mobile use.

2. **📦 Game File Management**

   * PojavLauncher downloads the same assets, libraries, and versions from Mojang’s servers that the desktop launcher does.
   * It replicates the **`.minecraft`** folder structure for storing saves, mods, configs, etc.

3. **🧠 OpenGL Translation**

   * Minecraft uses **OpenGL** for rendering. However, mobile devices use **OpenGL ES** or **Metal (on iOS)**.
   * PojavLauncher uses **GL4ES** (OpenGL for Embedded Systems) or **MoltenVK/Metal wrappers** to translate these desktop OpenGL calls to something mobile devices understand.

4. **⚙️ JVM Parameters & Mod Support**

   * Users can provide **custom JVM arguments**, just like on PC.
   * **Forge** and **Fabric mods** are supported, though performance and compatibility can vary by mod.

5. **🖱️ Input Handling**

   * Custom on-screen controls emulate keyboard and mouse input.
   * It also supports **external controllers**, **mouse**, and **keyboard** for a more PC-like experience.

6. **🔒 Security and Permissions**

   * The launcher requests storage access to store game files.
   * On iOS, especially, sandboxing and permission restrictions mean the app may require **jailbreaking** or **[TrollStore](https://github.com/opa334/TrollStore)** for full functionality.

7. **📲 Account Management**

   * You can log in with a **Microsoft or Mojang account**.
   * It supports both **online** and **offline** mode, depending on your login method.

---

### 🔁 Summary Flow

Here’s a simplified flow of what happens when you launch Minecraft using PojavLauncher:

1. Launch PojavLauncher.
2. Select Minecraft version (e.g., 1.20.1).
3. Launcher checks/downloads required assets.
4. Custom JRE starts the game.
5. GL4ES translates OpenGL to mobile-friendly graphics APIs.
6. Game runs in a mobile-compatible window with touch controls or external inputs.

---

### 🧪 Limitations and Performance

* **Performance depends** heavily on your device's CPU/GPU and RAM.
* **iOS** performance is typically better than Android due to tighter hardware/software optimization.
* Some **mods** or heavy shaders may not work due to graphics limitations or lack of Java memory.
* Battery consumption is high, and the game can heat up your device.

---

Would you like a **diagram** of this architecture, or help running/modding Minecraft through PojavLauncher on your device?
