# 🧪 Quick API Testing Guide

This guide shows you how to test each API endpoint after starting the server.

## 🚀 Start the Server

```bash
cd Al-Qari-Backend
python3 -m venv venv
source venv/bin/activate  # macOS/Linux
pip install -r requirements.txt
python main.py
```

Wait for:
```
✅ Transcription service loaded OK
✅ Tajweed checker loaded OK
✨ AI Qaari API is ready!
📖 API Documentation: http://localhost:8000/docs
```

---

## 📖 Test 1: Get Ayah Reference (Works Immediately)

### Request
```bash
curl http://localhost:8000/api/reference/1/1
```

### Expected Response
```json
{
  "surah": "الفاتحة",
  "surah_number": 1,
  "ayah": 1,
  "arabic_text": "بِسۡمِ ٱللَّهِ ٱلرَّحۡمَـٰنِ ٱلرَّحِیمِ",
  "translation_en": "In the name of Allah, the Most Gracious, the Most Merciful",
  "translation_ur": "شروع اللہ کے نام سے جو بڑا مہربان نہایت رحم والا ہے",
  "tajweed_rules": [
    {
      "type": "MADD",
      "position": 2,
      "letter": "ا",
      "word": "ٱلرَّحۡمَـٰنِ",
      "madd_type": "madd_asli",
      "duration_expected": 0.5
    }
  ],
  "audio_url": "https://cdn.islamic.network/quran/audio/128/ar.alafasy/1_1.mp3"
}
```

### ✅ Validation
- Surah name is in Arabic
- All translations present
- Tajweed rules array populated
- Audio URL is valid

---

## 📚 Test 2: Get All Surahs (Works Immediately)

### Request
```bash
curl http://localhost:8000/api/surahs
```

### Expected Response
```json
{
  "success": true,
  "data": [
    {
      "number": 1,
      "name_arabic": "الفاتحة",
      "name_english": "Al-Fatiha",
      "total_ayahs": 7,
      "revelation": "Makkah"
    },
    {
      "number": 112,
      "name_arabic": "الإخلاص",
      "name_english": "Al-Ikhlas",
      "total_ayahs": 4,
      "revelation": "Makkah"
    },
    {
      "number": 113,
      "name_arabic": "الفلق",
      "name_english": "Al-Falaq",
      "total_ayahs": 5,
      "revelation": "Makkah"
    }
  ]
}
```

### ✅ Validation
- 3 surahs returned
- Each has number, Arabic name, English name, ayah count, revelation type

---

## 🎨 Test 3: Get Tajweed Highlights (Works Immediately)

### Request
```bash
curl http://localhost:8000/api/tajweed-highlight/1/1
```

### Expected Response
```json
{
  "success": true,
  "surah_number": 1,
  "surah_name": "الفاتحة",
  "ayah_number": 1,
  "arabic_text": "بِسۡمِ ٱللَّهِ ٱلرَّحۡمَـٰنِ ٱلرَّحِیمِ",
  "word_annotations": [
    {
      "position": 0,
      "word": "بِسۡمِ",
      "rules": [],
      "primary_color": "#94a3b8",
      "has_rule": false
    },
    {
      "position": 2,
      "word": "ٱلرَّحۡمَـٰنِ",
      "rules": [
        {
          "type": "MADD",
          "letter": "ا",
          "color": "#3b82f6",
          "label_en": "Madd Asli (2 harakaat)",
          "label_ur": "مد اصلی - 2 حرکت"
        }
      ],
      "primary_color": "#3b82f6",
      "has_rule": true
    }
  ],
  "total_rules": 2
}
```

### ✅ Validation
- Each word has position, text, color
- Words with Tajweed rules have `has_rule: true`
- Colors: Blue (#3b82f6) = Madd, Orange (#f97316) = Qalqalah, Green (#22c55e) = Ghunnah

---

## 🎤 Test 4: Transcribe Audio (Requires ML Models)

### Prepare Test Audio
Record Al-Fatiha, Ayah 1 as `test.wav` or use any WAV/MP3 file.

### Request
```bash
curl -X POST http://localhost:8000/api/transcribe \
  -F "audio=@test.wav" \
  -F "surah=1" \
  -F "ayah=1"
```

### Expected Response
```json
{
  "success": true,
  "transcription": "بسم الله الرحمن الرحيم",
  "confidence": 0.95,
  "arabic_text": "بِسۡمِ ٱللَّهِ ٱلرَّحۡمَـٰنِ ٱلرَّحِیمِ",
  "match_percentage": 98.5,
  "word_comparison": [
    {
      "position": 0,
      "reference": "بِسۡمِ",
      "recited": "بسم",
      "match": true,
      "similarity": 100.0
    }
  ]
}
```

### ✅ Validation
- Transcription is in Arabic
- Confidence between 0-1
- Match percentage shows accuracy
- Word comparison shows per-word analysis

---

## ✨ Test 5: Check Tajweed Rules (Requires ML Models)

### Request
```bash
curl -X POST http://localhost:8000/api/check-tajweed \
  -F "audio=@test.wav" \
  -F "surah=1" \
  -F "ayah=1"
```

### Expected Response (Perfect Recitation)
```json
{
  "success": true,
  "overall_accuracy": 95.0,
  "transcription_match": 98.5,
  "errors": [],
  "total_errors": 0,
  "feedback_summary_ur": "ماشاءاللہ! تجوید بالکل صحیح ہے",
  "feedback_summary_en": "MashaAllah! All Tajweed rules are correct."
}
```

### Expected Response (With Errors)
```json
{
  "success": true,
  "overall_accuracy": 75.0,
  "transcription_match": 95.0,
  "errors": [
    {
      "rule_type": "MADD",
      "word": "ٱلرَّحۡمَـٰنِ",
      "position": 2,
      "error_message_en": "Madd too short (0.3s, should be 0.5s)",
      "error_message_ur": "مد بہت چھوٹی ہے - 0.3 سیکنڈ، 0.5 ہونی چاہیے",
      "measured_value": 0.3,
      "expected_value": 0.5,
      "confidence": 0.85
    }
  ],
  "total_errors": 1,
  "feedback_summary_ur": "1 غلطیاں ملیں: MADD",
  "feedback_summary_en": "Found 1 error(s) in: MADD"
}
```

### ✅ Validation
- Overall accuracy percentage
- List of detected errors with bilingual messages
- Measured vs expected values

---

## 🎨 Test 6: Combined Evaluation + Highlights (Requires ML Models)

### Request
```bash
curl -X POST http://localhost:8000/api/check-tajweed-with-highlights \
  -F "audio=@test.wav" \
  -F "surah=1" \
  -F "ayah=1"
```

### Expected Response
```json
{
  "success": true,
  "surah_number": 1,
  "ayah_number": 1,
  "transcription": "بسم الله الرحمن الرحيم",
  "overall_accuracy": 95.0,
  "word_annotations": [
    {
      "position": 0,
      "word": "بِسۡمِ",
      "status": "no_rule",
      "primary_color": "#94a3b8"
    },
    {
      "position": 2,
      "word": "ٱلرَّحۡمَـٰنِ",
      "status": "correct",
      "primary_color": "#22c55e",
      "rules": [...]
    }
  ],
  "errors": [],
  "total_errors": 0
}
```

### ✅ Validation
- Each word has evaluation status: "correct" | "error" | "no_rule" | "not_checked"
- Colors: Green (#22c55e) = correct, Red (#ef4444) = error
- Full error details if mistakes found

---

## 🌐 Test 7: WebSocket Real-time (Advanced)

### Using WebSocket Client (Python)
```python
import asyncio
import websockets
import json

async def test_websocket():
    uri = "ws://localhost:8000/ws/recite"
    
    async with websockets.connect(uri) as ws:
        # Send start message
        await ws.send(json.dumps({
            "type": "start",
            "surah": 1,
            "ayah": 1
        }))
        
        # Receive ready message
        response = await ws.recv()
        print("Server:", response)
        
        # Send audio chunks (binary)
        with open("test.wav", "rb") as f:
            audio_data = f.read()
            await ws.send(audio_data)
        
        # Send done message
        await ws.send(json.dumps({"type": "done"}))
        
        # Receive final result
        result = await ws.recv()
        print("Result:", result)

asyncio.run(test_websocket())
```

---

## 🔧 Testing with Swagger UI (Easiest Method)

1. Start server: `python main.py`
2. Open browser: http://localhost:8000/docs
3. Click on any endpoint
4. Click "Try it out"
5. Fill in parameters
6. Click "Execute"
7. See response

### Swagger UI Features
- ✅ Interactive API testing
- ✅ Automatic request validation
- ✅ File upload for audio endpoints
- ✅ See response schemas
- ✅ Download response as JSON

---

## 📊 Available Test Data

### Surahs
- ✅ Surah 1 (Al-Fatiha) - Ayahs 1-7
- ✅ Surah 112 (Al-Ikhlas) - Ayahs 1-4
- ✅ Surah 113 (Al-Falaq) - Ayahs 1-5

### Test Combinations
```bash
# Al-Fatiha
/api/reference/1/1
/api/reference/1/2
...
/api/reference/1/7

# Al-Ikhlas  
/api/reference/112/1
/api/reference/112/2
/api/reference/112/3
/api/reference/112/4

# Al-Falaq
/api/reference/113/1
...
/api/reference/113/5
```

---

## ✅ Success Checklist

After testing, verify:

- [ ] Reference endpoint returns Arabic text + translations
- [ ] Surahs endpoint returns 3 surahs
- [ ] Visualizer returns color-coded words
- [ ] Transcription converts audio to text (if ML installed)
- [ ] Tajweed checker detects errors (if ML installed)
- [ ] Combined endpoint works (if ML installed)
- [ ] All responses match schema
- [ ] No 500 errors
- [ ] Swagger UI accessible at /docs

---

## 🐛 Troubleshooting

### Error: "Module not found: pydantic"
```bash
pip install pydantic fastapi uvicorn
```

### Error: "Module not found: faster-whisper"
```bash
pip install faster-whisper transformers torch
```

### Error: "Quran data not loaded"
- Check `data/quran_text.json` exists
- Verify JSON is valid

### Error: "Port 8000 already in use"
```bash
# Kill existing process
lsof -ti:8000 | xargs kill -9

# Or use different port
uvicorn main:app --port 8080
```

---

**Ready to test?** Start with the reference endpoints (no ML required) and work your way up! 🚀
