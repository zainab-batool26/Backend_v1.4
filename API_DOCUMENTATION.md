# AI Qaari Backend API Documentation

Welcome to the **AI Qaari** Backend API documentation. This API provides tools for Quranic recitation analysis, including transcription, Tajweed rule checking, and visual feedback.

---

## 📖 Reference Data Endpoints

### 1. Get List of All Surahs
Returns metadata for all 114 Surahs.

- **URL:** `/api/surahs`
- **Method:** `GET`
- **Response:** `SurahListResponse`

**Example Response:**
```json
{
  "success": true,
  "data": [
    {
      "number": 1,
      "name_arabic": "الفاتحة",
      "name_english": "Al-Fatihah",
      "total_ayahs": 7,
      "revelation": "Makkah"
    },
    ...
  ]
}
```

### 2. Get Ayah Reference Data
Returns Arabic text, translations, and Tajweed rules for a specific ayah.

- **URL:** `/api/reference/{surah_number}/{ayah_number}`
- **Method:** `GET`
- **Path Parameters:**
  - `surah_number` (int): 1-114
  - `ayah_number` (int): Ayah index
- **Response:** `AyahReference`

**Example Response:**
```json
{
  "surah": "الفاتحة",
  "surah_number": 1,
  "ayah": 1,
  "arabic_text": "بِسۡمِ ٱللَّهِ ٱلرَّحۡمَـٰنِ ٱلرَّحِیمِ",
  "translation_en": "In the name of Allah, the Entirely Merciful, the Especially Merciful.",
  "translation_ur": "اللہ کے نام سے شروع جو بڑا مہربان نہایت رحم والا ہے",
  "tajweed_rules": [
    {
      "type": "MADD",
      "position": 2,
      "letter": "م",
      "word": "ٱلرَّحۡمَـٰنِ",
      "description_en": "Madd Asli...",
      "description_ur": "مد اصلی..."
    }
  ],
  "audio_url": "..."
}
```

---

## 🎤 Transcription Endpoints

### 3. Transcribe Quranic Recitation
Upload audio and get Arabic transcription with accuracy comparison.

- **URL:** `/api/transcribe`
- **Method:** `POST`
- **Content-Type:** `multipart/form-data`
- **Parameters:**
  - `audio` (file): .wav, .mp3, or .m4a
  - `surah` (int): Surah number
  - `ayah` (int): Ayah number
- **Response:** `TranscriptionResponse`

**Example Response:**
```json
{
  "success": true,
  "transcription": "بسم الله الرحمن الرحيم",
  "confidence": 0.98,
  "arabic_text": "بِسۡمِ ٱللَّهِ ٱلرَّحۡمَـٰنِ ٱلرَّحِیمِ",
  "match_percentage": 100.0,
  "word_comparison": [
    {
      "position": 0,
      "user": "بسم",
      "reference": "بِسۡمِ",
      "match": true
    },
    ...
  ]
}
```

---

## ✨ Tajweed Evaluation Endpoints

### 4. Check Tajweed Rules (Basic)
Analyze recitation for Tajweed errors (Madd, Qalqalah, Ghunnah).

- **URL:** `/api/check-tajweed`
- **Method:** `POST`
- **Content-Type:** `multipart/form-data`
- **Parameters:**
  - `audio` (file): .wav, .mp3, or .m4a
  - `surah` (int): Surah number
  - `ayah` (int): Ayah number
- **Response:** `TajweedCheckResponse`

**Example Response:**
```json
{
  "success": true,
  "overall_accuracy": 95.0,
  "transcription_match": 100.0,
  "total_errors": 1,
  "errors": [
    {
      "rule_type": "MADD",
      "word": "ٱلرَّحۡمَـٰنِ",
      "position": 2,
      "error_message_en": "Madd too short...",
      "error_message_ur": "مد بہت چھوٹی ہے..."
    }
  ],
  "feedback_summary_en": "Found 1 error in MADD",
  "feedback_summary_ur": "1 غلطیاں ملیں: MADD"
}
```

---

## 🎨 Tajweed Visualizer Endpoints

### 5. Get Tajweed Visual Highlights (Static)
Returns word-by-word visual annotations (colors) for an ayah. No audio required.

- **URL:** `/api/tajweed-highlight/{surah_number}/{ayah_number}`
- **Method:** `GET`
- **Response:** `VisualizerResponse`

**Color Codes:**
- 🔵 `#3b82f6` : **MADD** (Elongation)
- 🟠 `#f97316` : **QALQALAH** (Bouncing)
- 🟢 `#22c55e` : **GHUNNAH** (Nasalization)
- ⚪ `#94a3b8` : No Rule

### 6. Real-Time Correction + Visual Highlights (Combined)
Upload audio and get the visualizer structure back, but with colors indicating performance (Green=Correct, Red=Error).

- **URL:** `/api/check-tajweed-with-highlights`
- **Method:** `POST`
- **Content-Type:** `multipart/form-data`
- **Parameters:**
  - `audio` (file): .wav, .mp3, or .m4a
  - `surah` (int): Surah number
  - `ayah` (int): Ayah number
- **Response:** `TajweedEvaluationResponse`

**Evaluation Colors:**
- 🟢 `#22c55e` : Correct
- 🔴 `#ef4444` : Error
- 🟡 `#facc15` : Not Checked / Timing Unavailable
- ⚪ `#94a3b8` : No Rule

---

---

## 🔌 WebSocket (Real-Time Correction)

For the best user experience, use the WebSocket endpoint to provide real-time feedback while the user is still reciting.

- **URL:** `ws://{host}/ws/recite`

### 🔄 Protocol Sequence

1. **Phase 1: Session Initialization (Client → Server)**  
   Send a JSON start command:
   ```json
   {"type": "start", "surah": 1, "ayah": 1}
   ```
   *Server responds with a `ready` message:*
   ```json
   {"type": "ready", "reference_text": "...", "total_rules": 2, "audio_url": "..."}
   ```

2. **Phase 2: Audio Streaming (Client → Server)**  
   Continuously stream binary audio chunks (suggested format: 16kHz, 16-bit Mono PCM).  
   *Server periodically sends `partial` updates:*
   ```json
   {"type": "partial", "transcription": "بسم الله...", "words_heard": 3, "bytes_received": 32000}
   ```

3. **Phase 3: Finalization (Client → Server)**  
   When the user stops speaking, send a JSON finish command:
   ```json
   {"type": "done"}
   ```
   *Server runs deep acoustic analysis and sends final `result`:*
   ```json
   {
     "type": "result",
     "overall_accuracy": 90.0,
     "transcription_match": 100.0,
     "word_annotations": [ ...EvaluatedWordAnnotation[]... ]
   }
   ```

### 💬 Message Payloads

#### Server → Client: `partial`
Used for updating a live transcription bar on the UI.
- `transcription`: Current best guess of what was heard.
- `words_heard`: Word count for progress tracking.

#### Server → Client: `result`
This is the final report. It uses the exact same data structure as the `/api/check-tajweed-with-highlights` POST endpoint.

#### Server → Client: `error`
Sent if the session fails.
- `message`: Human-readable error description.

---

## 📅 Interaction Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant Server (Whisper + Tajweed API)
    
    Client->>Server: {"type": "start", "surah": 1, "ayah": 1}
    Server-->>Client: {"type": "ready", "reference_text": "..."}
    
    loop Streaming
        Client->>Server: Binary Audio Bytes (Chunk 1)
        Client->>Server: Binary Audio Bytes (Chunk 2)
        Server-->>Client: {"type": "partial", "transcription": "..."}
    end
    
    Client->>Server: {"type": "done"}
    Note over Server: Whisper final pass
    Note over Server: Acoustic rule evaluation
    Server-->>Client: {"type": "result", "word_annotations": [...]}
    Note over Client: UI Highlights Words (Green/Red)
```

---

## 📊 Data Models (Schemas)

### EvaluatedWordAnnotation
| Field | Type | Description |
|---|---|---|
| `position` | int | 0-based word index |
| `word` | string | Arabic text |
| `status` | string | `correct`, `error`, `no_rule`, `not_checked` |
| `color` | string | Hex color code |
| `feedback_en` | string | Feedback in English |
| `feedback_ur` | string | Feedback in Urdu |
| `rules` | list | List of `WordRuleAnnotation` |

---

## 🛠️ Errors
- `400 Bad Request`: Invalid file format or missing parameters.
- `404 Not Found`: Surah or Ayah index out of range.
- `503 Service Unavailable`: Models or data files not loaded correctly.
- `500 Internal Server Error`: An unexpected error occurred during processing.
