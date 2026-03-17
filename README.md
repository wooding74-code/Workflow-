# WMS Scanner & RMA Tool 📦

An IKEA-themed (Blue & Yellow) warehouse management and return authorization mobile app. Designed to process batches of up to 1,000 items, scan barcodes, and handle missing or damaged inventory efficiently on the warehouse floor.

## 🚀 Features

* **Batch Processing:** Load up to 1,000 unique order numbers and reconcile them in real-time.
* **Barcode Scanning:** Uses the device's camera to scan and verify items against the master batch list.
* **Missing Item Logic:** Automatically isolates missing items and provides resolution options (Found vs. Replace).
* **Timestamped Evidence:** Captures photos of damaged items with automatically generated date and time stamps.
* **Comments & Notes:** Attach text comments to damage reports before triggering a replacement order.
* **Live Support:** Integrated UI for chatbot/live support messaging.
* **High-Contrast UI:** Custom IKEA blue (`#0058A3`) and yellow (`#FBD914`) styling for maximum visibility in industrial environments.

## 🛠 Tech Stack

* **Frontend:** React Native (Expo)
* **Camera Handling:** `expo-camera`

## ⚙️ Installation & Setup

To run this project locally, you will need Node.js installed on your machine.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/wooding74-code/Workflow-Missing-items-app.git](https://github.com/wooding74-code/Workflow-Missing-items-app.git)
