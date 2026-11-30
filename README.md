## 📥 Download Android App (APK)
👉 **[Click here to download TreeMeasure v1.0.0 (.apk)](https://github.com)**


# 🌲 TreeMeasure (Open Source)

TreeMeasure is a 100% offline, open-source Android application designed for foresters, researchers, and nature enthusiasts to measure tree height, Diameter at Breast Height (DBH), and wood volume using only a smartphone—without needing clinometers, hypsometers, measuring tapes, or an internet connection.

---

## ✨ Features
- Zero Extra Equipment: Uses your phone's built-in accelerometer and camera.
- 100% Offline: Works deep in forests and remote areas without internet or GPS signal.
- No Manual Distance Entry: Calculates horizontal distance automatically using the user's height and ground tilt angle.
- DBH & Wood Volume: Interactive dual-line visual caliper on the live camera feed to measure trunk diameter and estimate timber volume ($m^3$).

---

## 📐 How It Works (Methodology)
1. User Height Setup: Enter your height (cm) once at the top of the screen (eye level is estimated as $\text{Height} - 15\text{ cm}$).
2. **Distance Calculation (1. SET BASE):** Aim the center crosshair (+) at the base of the tree trunk where it meets the ground. Using the downward tilt angle ($\theta_{\text{base}}$), distance is calculated via trigonometry:
   $$D = \frac{H_{\text{eye}}}{\tan(|\theta_{\text{base}}|)}$$
3. **Tree Height (2. SET TOP):** Without moving your position, aim the crosshair at the top of the tree crown ($\theta_{\text{top}}$):
   $$H_{\text{tree}} = H_{\text{eye}} + D \cdot \tan(\theta_{\text{top}})$$
4. Trunk Diameter (DBH) & Volume: Align the two green vertical lines with the left and right edges of the trunk at breast height ($1.3\text{ m}$). Volume is estimated using the standard forestry form-factor formula ($f = 0.45$):
   $$V = \frac{\pi}{4} \cdot \text{DBH}^2 \cdot H_{\text{tree}} \cdot f$$

---

## 🛠️ Tech Stack
- Language: Kotlin
- Camera: Android CameraX
- Sensors: Android SensorManager (Accelerometer gravity vector pitch calculation)
- License: MIT License

---

## 🤝 Contributing
Contributions, bug reports, species-specific form factors, and UI improvements are warmly welcome! Feel free to fork this repository and submit a Pull Request.
