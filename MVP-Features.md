## MVP Features & Impact-Effort Matrix

The following outlines the feature prioritization based on the Impact-Effort Matrix.

### Quick Wins (High Impact, Low Effort)

- **Manual mode:** Manually input vocabulary.
- **Dictionary integration:** Integrated dictionary lookup.
- **Flashcard management:** Manage created Flashcards.
- **Simple review mode:** Basic review functionality.

### Major Projects (High Impact, High Effort) 

- **OCR (Optical Character Recognition):** Capture photos and extract text from those images.
- **Quick Add:** Tap on a word to add it to a Flashcard.
- **Auto-fill:** Automatically look up dictionary data and fill in necessary vocabulary information.
- **Text to Speech:** Audio generation for vocabulary.

### Fill-ins (Low Impact, Low Effort)

- **Image Editing:** Edit photos before OCR.
- **History:** Save images from previous scans.

### Time Waster (Low Impact, High Effort)

- **AI Suggestion:** Use AI to suggest words to add to Flashcards.
- **Leaderboards:** Rankings between users.

---

## Features for First Release

The following details the specific features selected for the first initial release.

### 1. Extract Text from Images

- **Description:** Users take a photo of a document or upload an existing image which contains text. The system processes the image data into raw text.
- **Reason:** This feature helps differentiate the product from other products currently on the market.

### 2. Tap to Select Vocabulary 

- **Description:** The system displays the text after OCR processing, allowing the user to highlight the specific word or phrase that they want to learn.
- **Reason:** This helps users select words directly from the text without typing them manually.

### 3. Automatic Lookup and Creation

- **Description:** After user's selection, the system automatically looks up the dictionary to retrieve word information including: Meaning, Phonetics, Part of Speech, and Audio.
- **Data Structure:** Retrieved data is saved to the back of the Flashcard, while the word are saved to the front.
- **Reason:** Minimizes Flashcard creation time compared to manual input. This feature creates a competitive advantage.

### 4. Manual Flashcard Creation

- **Description:** A manual vocabulary input interface.
- **Reason:** Allows users to add specific words that they want or words that the OCR failed to read.

### 5. Basic Review Mode

- **Description:** Displays the card with a "tap to flip" button and simple rating buttons (Remember or Forgot).
- **Reason:** A simple review way for users to learn vocabulary.