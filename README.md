# 🌟 Lumina: Mental Health Chat (Cactus Engine Integration)

Lumina is a privacy-first, on-device mental health companion designed as a distraction-free "Sacred Space" for emotional reflection. The application utilizes the local **Cactus Engine** for intelligent, low-latency AI conversations without relying on cloud servers.

---

## 🌻 Design Intent: Therapeutic Minimalism & Terminal Functionalism

The user interface is designed to reduce cognitive load and create a welcoming, secure environment:

* **Sacred Space:** All standard mobile chrome (status bars, navigation bars, sticky headers) has been removed to create a distraction-free space.
* **Warm, Accessible Palette:** Utilizes high-contrast pure black text on a clean white/light grey background, accented by a friendly **Sunny Yellow (`#facc15`)** for key actions, highlighted thoughts, and the blinking input cursor.
* **Soft Terminal Geometry:** Merges technical terminal functionalism (blinking block cursor `█`, all-caps label indicators) with warm, safe rounded corners (`0.5rem` to `1rem`) and the soft, geometric **Plus Jakarta Sans** typeface.
* **Mindful Layouts:** AI responses are indented by `24px` and bordered with a thick Sunny Yellow left-edge indicator to clearly distinguish agent thoughts from user input.

---

## 🌵 How It Works: The Cactus Engine

Lumina runs entirely on-device by embedding the **Cactus Engine** via Flutter/Dart bindings. This architecture offers:

1. **Absolute Therapeutic Privacy:** Since LLM inference runs locally, conversational therapy data is kept entirely private on the user's device and never transmitted to the cloud.
2. **True Offline Capability:** Users can access support anywhere, even without cellular connection or internet access.
3. **Zero API Cost:** Eliminates hosting costs and external LLM API fees.
4. **Latency-Free Interactions:** Avoids network delays, ensuring prompt support during critical times.

---

## 🚀 Quick Start

### Prerequisites

Ensure you have the Flutter SDK installed on your system. Refer to the [official Flutter installation guide](https://docs.flutter.dev/get-started/install).

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/flutter_chat.git
   cd flutter_chat
   ```

2. **Fetch dependencies:**
   ```bash
   flutter pub get
   ```

3. **Run the app:**
   ```bash
   flutter run
   ```

---

## 📂 Project Structure

```
lib/
└── main.dart             # Application entrypoint & UI layout
```

---

## 🛠️ Built With

* [Flutter](https://flutter.dev/) - Multi-platform UI toolkit.
* [Cactus Engine](https://github.com/cactus-engine) - High-performance local AI inference engine.
* [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) - Soft geometric typography.
