# LAB17-Security - OWASP MSTG UnCrackable Level 3 – Reverse Engineering Lab

## Objective

The goal of this lab is to reverse engineer the Android application **OWASP MSTG UnCrackable Level 3** in order to recover the hidden secret validated by the application.

This challenge introduces:

* Native code reverse engineering
* Anti-Frida protections
* JNI analysis
* XOR-based obfuscation
* Dynamic and static analysis

---

# 1. Tools Used

## Android / Reverse Engineering

* Android Studio Emulator
* ADB
* JADX
* Ghidra
* Frida
* Objection
* Python 3

---

# 2. Launching the Application

Install and run the APK:

```bash
adb install UnCrackable-Level3.apk
```
<img width="1104" height="146" alt="Screenshot 2026-05-23 101509" src="https://github.com/user-attachments/assets/8590a449-9b3f-450e-b8df-d3c9bb482e6b" />

Launch the app manually from the emulator.

The application immediately implements protections against:

* Root
* Frida instrumentation
* Dynamic tampering

---
Oui exactement — cette partie est importante parce que c’est la **première analyse statique Java** qu’on a faite avec JADX avant de passer au natif et à Ghidra.

Tu dois donc l’ajouter avant la partie Objection/Ghidra dans ton README.

Tu peux ajouter cette section :

---

# 3. Initial Java Static Analysis with JADX

The APK was first analyzed using JADX in order to understand the application logic and identify protection mechanisms.

Open the APK:

```bash
jadx-gui UnCrackable-Level3.apk
```

Navigate to:

```text
sg.vantagepoint.uncrackable3.MainActivity
```
<img width="1919" height="982" alt="Screenshot 2026-05-23 100503" src="https://github.com/user-attachments/assets/66b21c86-28e6-4b4b-b1ae-3223e2b71a00" />

Inside `onCreate()`, several security checks were identified:

```java
if (RootDetection.checkRoot1()
    || RootDetection.checkRoot2()
    || RootDetection.checkRoot3()
    || IntegrityCheck.isDebuggable(getApplicationContext())
    || tampered != 0) {

    showDialog("Rooting or tampering detected.");
}
```

These protections detect:

* Rooted devices
* Debuggers
* Tampering
* Runtime instrumentation

The application also contains a verification method:

```java
public void verify(View view)
```

which retrieves the user input and validates it through:

```java
this.check.check_code(string)
```

This indicates that the real validation logic is implemented inside the native library through JNI.

---

# 4. Smali Analysis

The APK was also decompiled using Apktool to inspect the Smali bytecode.

Decompile the APK:

```bash
apktool d UnCrackable-Level3.apk
```
<img width="1102" height="179" alt="Screenshot 2026-05-23 101151" src="https://github.com/user-attachments/assets/bc6930fb-d34d-4cd0-ba60-1291534f92ad" />

Open:

```text
smali/sg/vantagepoint/uncrackable3/MainActivity.smali
```
<img width="1867" height="955" alt="Screenshot 2026-05-23 100918" src="https://github.com/user-attachments/assets/464a93fc-9df2-439d-b974-5297320eb4b9" />

The same tampering detection logic appears in Smali form:

```smali
if-nez v0, :cond_0

sget v0, Lsg/vantagepoint/uncrackable3/MainActivity;->tampered:I

if-eqz v0, :cond_1

:cond_0
const-string v0, "Rooting or tampering detected."
invoke-direct {p0, v0},
Lsg/vantagepoint/uncrackable3/MainActivity;->showDialog(Ljava/lang/String;)V
```

This confirms that the application performs integrity and anti-tampering checks before allowing execution.

The method:

```smali
verify(Landroid/view/View;)V
```

calls the native verification function through:

```smali
invoke-virtual {v0, v1},
Lsg/vantagepoint/uncrackable3/CodeCheck;->check_code(Ljava/lang/String;)Z
```
<img width="1853" height="901" alt="Screenshot 2026-05-23 101045" src="https://github.com/user-attachments/assets/a7813c09-3bf5-4994-8f50-dcde3fa14ec8" />

This confirmed that the secret validation is implemented in native code (`libfoo.so`).

---


# 5. Root Detection Bypass with Objection

Start Frida server on the emulator/device.

Check that the device is detected:

```bash
adb devices
```

Launch Objection:

```bash
objection -g owasp.mstg.uncrackable3 explore
```
<img width="1106" height="412" alt="Screenshot 2026-05-23 105624" src="https://github.com/user-attachments/assets/e31705d6-fc95-444c-b372-700e307a957c" />

Inside Objection:

```bash
android root disable
```

This bypasses the root detection implemented in the application.

---

# 6. SSL Pinning Bypass

Still inside Objection:

```bash
android sslpinning disable
```

---

# 7. Identifying Native Protections

The application still crashes when using Frida directly.

This indicates native anti-instrumentation protections.

The library used by the application is:

```text
libfoo.so
```

---

# 8. Static Analysis with Ghidra

## Opening the Native Library

Extract the APK:

```bash
apktool d UnCrackable-Level3.apk
```
<img width="1101" height="361" alt="Screenshot 2026-05-23 100021" src="https://github.com/user-attachments/assets/9d221dfe-6a88-4873-9e99-d8d66940bfd5" />
<img width="1919" height="515" alt="Screenshot 2026-05-23 100106" src="https://github.com/user-attachments/assets/63731039-cb5d-4db4-b114-6669ab4c31db" />

Navigate to:

```text
lib/x86_64/libfoo.so
```
<img width="1917" height="826" alt="Screenshot 2026-05-23 102915" src="https://github.com/user-attachments/assets/e80dc21a-098e-4f51-a281-ce8e052bdc62" />

Open `libfoo.so` inside Ghidra.
<img width="1919" height="1019" alt="Screenshot 2026-05-23 103109" src="https://github.com/user-attachments/assets/ce8201d8-97bb-423d-9e66-9715c057ac1a" />

---

# 9. Locating Anti-Frida Code

Search for suspicious strings:

```text
frida
xposed
ptrace
maps
```

A function checks:

```c
/proc/self/maps
```

and searches for:

```c
"frida"
"xposed"
```

This is the anti-Frida protection.

---

# 10. Patching the Anti-Frida Function

The protection function was patched directly in Ghidra.

Original function:

```c
FUN_001037c0()
```
<img width="1919" height="814" alt="Screenshot 2026-05-23 104252" src="https://github.com/user-attachments/assets/e9501ab6-f91d-411c-a87c-0e60b9968107" />



was modified to immediately return:

```asm
RET
```
<img width="1919" height="795" alt="Screenshot 2026-05-23 104633" src="https://github.com/user-attachments/assets/0bdcf259-70bb-4a07-bac4-787eb1a87619" />
This bypasses the anti-instrumentation logic.

---

# 11. Exporting the Patched Library

After patching:

```text
File → Export Program
```

Choose:

```text
Original File
```
<img width="1919" height="929" alt="Screenshot 2026-05-23 105010" src="https://github.com/user-attachments/assets/d266c674-6f9f-4a78-95d9-e06a05a4d089" />

Export the modified `libfoo.so`.

---

# 12. Replacing the Original Native Library

Replace the original library inside the APK directory:

```text
lib/x86_64/libfoo.so
```

with the patched version.

---

# 13. Rebuilding the APK

Rebuild using Apktool:

```bash
apktool b UnCrackable-Level3
```

---

# 14. Signing the APK

Sign the rebuilt APK:

```bash
apksigner sign --ks my-release-key.jks dist/UnCrackable-Level3.apk
```
<img width="1102" height="285" alt="Screenshot 2026-05-23 105203" src="https://github.com/user-attachments/assets/a1fbc3d0-3bca-43c7-9738-7be329882e64" />

---

# 15. Installing the Patched APK

```bash
adb install -r UnCrackable-Level3.apk
```
<img width="1099" height="146" alt="Screenshot 2026-05-23 105224" src="https://github.com/user-attachments/assets/d016384d-28f2-4185-a69e-c083c0a60f27" />

The application now launches without anti-Frida crashes.

---

# 16. Reverse Engineering the Secret Validation

Inside Ghidra, search for JNI functions:

```text
Java_sg_vantagepoint_uncrackable3
```

Important function discovered:

```c
Java_sg_vantagepoint_uncrackable3_CodeCheck_bar()
```
<img width="1919" height="908" alt="Screenshot 2026-05-23 112824" src="https://github.com/user-attachments/assets/97f7a441-9217-44e0-853e-f2fa3d721f6f" />

This function validates the secret entered by the user.

---

# 17. Understanding the Validation Logic

Inside the function:

```c
(*(byte *)(lVar2 + uVar4) != ((&DAT_00107040)[uVar4] ^ local_48[uVar4]))
```

The comparison logic is:

```text
user_input == encoded_data XOR xor_key
```

Where:

* `DAT_00107040` → encoded bytes
* `local_48` → XOR key
* `lVar2` → user input

---

# 18. Recovering the Encoded Secret

Recovered encoded bytes:

```python
encoded = bytes.fromhex(
    "1d0811130f1749150d0003195a1d1315080e5a0017081314"
)
```

Recovered XOR key:

```python
xor_key = b"pizzapizzapizzapizzapizza"
```

---

# 19. Python Decryption Script

Create:

```text
decode_key.py
```
<img width="1404" height="492" alt="Screenshot 2026-05-23 113545" src="https://github.com/user-attachments/assets/7d27b521-57df-46db-afef-ae1e3b98eec9" />

Content:

```python
# === Decode secret ===

encoded = bytes.fromhex(
    "1d0811130f1749150d0003195a1d1315080e5a0017081314"
)

xor_key = b"pizzapizzapizzapizzapizza"

secret = bytes(a ^ b for a, b in zip(encoded, xor_key))

print("Secret trouvé :", secret.decode())
```

---

# 20. Running the Script

Execute:

```bash
python decode_key.py
```
<img width="1102" height="86" alt="Screenshot 2026-05-23 113510" src="https://github.com/user-attachments/assets/09741c37-9cab-44cd-bb5e-c7f063452e5d" />

Output:

```text
Secret trouvé : making owasp great again
```

---

# 21. Final Validation

Enter the recovered secret inside the application:

```text
making owasp great again
```
<img width="659" height="671" alt="Screenshot 2026-05-23 113623" src="https://github.com/user-attachments/assets/917b55f0-d437-49a6-be5a-7681778fce6b" />

The application displays:

```text
Success!
This is the correct secret.
```

---

# 22. Conclusion

This lab demonstrated several advanced Android reverse engineering concepts:

## Static Analysis

* Native library analysis
* JNI reverse engineering
* Anti-Frida detection analysis

## Binary Patching

* Removing anti-instrumentation protections
* Patching native ARM/x86 instructions

## Cryptographic Logic Recovery

* XOR-based obfuscation
* Extraction of encoded constants
* Python-based decryption

## Dynamic Analysis

* Objection root bypass
* SSL pinning bypass
* Frida instrumentation

---

# Final Secret

```text
making owasp great again
```
# Auteur :
ASSEKNOUR Sana - ENSA Marrakech - Cybersecurity
