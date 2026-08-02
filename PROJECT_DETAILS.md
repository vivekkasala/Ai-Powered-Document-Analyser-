# Project Documentation: AI-powered Document Scanner & Analyser

This document provides a comprehensive technical breakdown of the project, covering its architecture, core functionalities, and specific configurations for AI and UI.

---

## 1. Detailed Project Explanation

The **AI-powered Document Scanner and Analyser** is a high-performance Android application designed to bridge the gap between physical documentation and digital intelligence. Unlike traditional scanners that merely create images, this tool "understands" the content it captures.

### Core Workflow
1.  **Digital Capture:** Utilizing Google's ML Kit Document Scanner API, the app provides a professional-grade scanning interface. It handles edge detection, perspective correction (auto-flattening), and image cleaning (removing shadows/crinkles).
2.  **Contextual Prompting:** Once a document is scanned, the user is presented with a text input. Here, they can ask specific questions or give instructions (e.g., "Summarize the key points," "Extract the total amount and date," "Translate this to French").
3.  **Intelligent Analysis:** The scanned image and the user's prompt are sent to the **Gemini 1.5 Flash** model. The AI processes the visual data in the context of the user's request and returns a structured or descriptive text response.

---

## 2. Technical Architecture (MVVM)

The project is built using the **Model-View-ViewModel (MVVM)** architectural pattern to ensure scalability, testability, and a responsive user experience.

*   **View (Jetpack Compose):** 
    *   `MainActivity.kt`: Manages the lifecycle and acts as the host for the UI and the scanner intent.
    *   `ScannerScreen.kt`: A declarative UI that dynamically updates based on the application state.
*   **ViewModel (`ScannerViewModel.kt`):** 
    *   Maintains the state of the scanned document and the AI analysis.
    *   Uses **Kotlin Coroutines** and **StateFlow** to handle background tasks without blocking the UI.
*   **Model/State (`UiState.kt`):** 
    *   A sealed interface representing the discrete states of the analysis process: `Initial`, `Loading`, `Success`, and `Error`.

---

## 3. Deep Dive: AI Configuration

The "intelligence" of the app is powered by **Firebase Vertex AI** using the **Gemini 1.5 Flash** model.

### Key Technical Details:
*   **Model Selection:** `gemini-1.5-flash` is used for its superior speed and efficiency in multimodal tasks.
*   **Multimodal Input:** The request sent to the AI is unique because it contains both **Image Data** (the scanned Bitmap) and **Text Data** (the user's prompt).
*   **Implementation Snippet:**
    ```kotlin
    val response = generativeModel.generateContent(
        content {
            image(bitmap)
            text(prompt)
        }
    )
    ```
*   **Concurrency:** Requests are executed on `Dispatchers.IO` to offload network operations from the Main thread.

---

## 4. Deep Dive: Compose UI Layout

The UI is built entirely with **Jetpack Compose** and follows **Material 3** design guidelines for a modern look and feel.

### UI Highlights:
*   **Reactive Layout:** The `ScannerScreen` automatically adjusts its contents based on whether a document has been scanned. For example, the prompt input field and "Analyze" button only appear after an image is captured.
*   **Visual Feedback:** Uses standard Material 3 components like `ElevatedCard` for document previews and `CircularProgressIndicator` during AI processing to keep the user informed.
*   **Top Bar Integration:** Uses `CenterAlignedTopAppBar` for branding and a clean navigation header.
*   **Error Handling:** Displays user-friendly error messages inside cards if the network or AI processing fails.

---

## 5. Technology Stack Summary

*   **Language:** Kotlin
*   **UI Framework:** Jetpack Compose (Material 3)
*   **Scanning:** Google ML Kit (GmsDocumentScanning)
*   **AI Engine:** Google Gemini (via Firebase Vertex AI)
*   **Concurrency:** Coroutines & Flow
