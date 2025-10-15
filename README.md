# 🇳🇱➡️🇫🇷 Karabiner Remap – Dutch QWERTY → French AZERTY

This repository contains a **Karabiner-Elements configuration** (JSON file) that remaps almost every key from a **Dutch QWERTY** layout to a **French AZERTY** layout on macOS.

---

## 🧩 Requirements

- macOS  
- [Karabiner-Elements](https://karabiner-elements.pqrs.org/)

---

## ⚙️ Installation

### Download
1. Download the provided `.json` file in this repository.
2. Place it in the Karabiner configuration directory:

```bash
~/.config/karabiner/assets/complex_modifications/
```

3. Open **Karabiner-Elements**.
4. Go to the **Complex Modifications** tab → click **Add predefined ule** → enable the “Dutch QWERTY → French AZERTY” rule.

### Copy-and-paste
1. Go to the raw version of the file ([here](https://raw.githubusercontent.com/En0ri4n/Karabiner-Dutch-QWERTY-To-French-AZERTY/refs/heads/main/dutch-qwerty-to-french-azerty.json)).
2. Copy the content (Ctrl + A and Ctrl + C).
3. Open **Karabiner-Elements**.
4. Go to the **Complex Modifications** tab → click **Add your own rule** → paste the content of your clipboard (Ctrl + V)

---

## 🔧 Additional Simple Modifications

To complete the layout, add the following **Simple Modifications** manually in Karabiner:

| From | To             |
| ---- | -------------- |
| `a`  | `q`            |
| `q`  | `a`            |
| `w`  | `z`            |
| `z`  | `w`            |
| `fn` | `left_command` |

---

## 🗝️ Notes

* This setup is intended for users who have a **Dutch QWERTY physical keyboard** but prefer to type using a **French AZERTY layout**.
* The JSON file handles most key remappings automatically, but the few above require manual configuration.

---

## 🧑‍💻 Credits

Made with ❤️ for multilingual keyboard users who like a bit of layout chaos (or french people like me who don't like to change layout when doing internships abroad)

---

## 📄 License

MIT License – free to use, modify, and share.
