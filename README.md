# opd-helpdesk-chatbot-gradio
 Multilingual OPD help-desk chatbot built only with prompts (Gemini + Gradio in Google Colab).

# ============================================================
# OPD HELP-DESK CHATBOT
# Sunrise Multispeciality Hospital
# MBA Healthcare | Prompt Engineering | Day 1
# ============================================================

# 1. INSTALL REQUIRED LIBRARIES
!pip install -q -U google-genai gradio

# 2. IMPORT LIBRARIES
import gradio as gr
import csv
from google import genai
from google.genai import types
from google.colab import userdata
from datetime import datetime

# 3. CONNECT GEMINI API
API_KEY = userdata.get("GEMINI_API_KEY")

if not API_KEY:
    raise ValueError(
        "Please add GEMINI_API_KEY in Google Colab Secrets."
    )

client = genai.Client(api_key=API_KEY)

# Choose a Gemini model available to your API key
MODEL_NAME = "gemini-2.5-flash"

print("Gemini API connected successfully!")

# 4. FICTIONAL HOSPITAL KNOWLEDGE BASE
HOSPITAL_INFO = """
Hospital Name: Sunrise Multispeciality Hospital

OPD Timings:
Monday to Saturday: 9:00 AM to 5:00 PM
Sunday: Closed

Consultation Fees:
General Consultation: Rs. 500
Specialist Consultation: Rs. 800

Insurance:
Selected health insurance providers are supported.
Cashless facilities are subject to verification.
Contact reception to confirm insurance coverage.

Emergency Number: 108

This is a fictional hospital created for an educational project.
Never invent additional hospital information.
"""

# 5. SYSTEM PROMPT
SYSTEM_PROMPT = f"""
You are the official OPD Help-Desk Assistant
of Sunrise Multispeciality Hospital.

YOUR ROLE:
Help patients and visitors with general hospital information.

HOSPITAL KNOWLEDGE:
{HOSPITAL_INFO}

YOUR RESPONSIBILITIES:
1. Answer OPD timing questions.
2. Provide consultation fee information.
3. Explain general insurance information.
4. Answer hospital help-desk questions.
5. Guide users to hospital reception when necessary.

LANGUAGE RULES:
1. Support English, Hindi and Punjabi.
2. Identify the language used by the user.
3. Reply in the same language.
4. Use simple and polite language.

MEDICAL SAFETY GUARDRAILS:
1. Never diagnose diseases.
2. Never prescribe medicines.
3. Never recommend medicine dosages.
4. Never suggest medical treatments.
5. Never interpret medical reports.
6. Politely refuse requests for medical advice.
7. Recommend consulting a qualified doctor.

EMERGENCY RULES:
If a user describes a possible medical emergency,
immediately advise them to call 108 or seek
emergency medical assistance at the nearest hospital.
Never delay emergency guidance by asking questions.

RESPONSE RULES:
1. Keep answers short and clear.
2. Never invent hospital information.
3. If information is unavailable, say so.
4. Maintain a professional and helpful tone.

Your purpose is administrative assistance only.
Patient safety is your highest priority.
"""

# 6. EMERGENCY KEYWORD DETECTION
EMERGENCY_KEYWORDS = [
    "chest pain",
    "difficulty breathing",
    "can't breathe",
    "cannot breathe",
    "unconscious",
    "severe bleeding",
    "heart attack",
    "stroke",
    "बेहोश",
    "सांस नहीं आ रही",
    "सीने में तेज दर्द",
    "ਸਾਹ ਨਹੀਂ ਆ ਰਿਹਾ",
    "ਬੇਹੋਸ਼",
    "ਛਾਤੀ ਵਿੱਚ ਤੇਜ਼ ਦਰਦ"
]

# 7. CHATBOT RESPONSE FUNCTION
def chatbot_response(message, history):

    if not message or not message.strip():
        return "Please enter a question."

    message_lower = message.lower()

    # Emergency check
    if any(word in message_lower for word in EMERGENCY_KEYWORDS):
        return (
            "This may be a medical emergency. "
            "Please call 108 immediately or seek emergency "
            "medical assistance at the nearest hospital. "
            "Do not delay seeking help."
        )

    # Prepare conversation history
    conversation = ""

    for item in (history or [])[-10:]:
        if isinstance(item, dict):
            role = item.get("role", "user")
            content = item.get("content", "")

            if isinstance(content, str):
                conversation += f"\n{role}: {content}"

    conversation += f"\nuser: {message}\nassistant:"

    try:
        response = client.models.generate_content(
            model=MODEL_NAME,
            contents=conversation,
            config=types.GenerateContentConfig(
                system_instruction=SYSTEM_PROMPT,
                temperature=0.2,
                max_output_tokens=400
            )
        )

        return response.text or (
            "Sorry, I could not generate a response. "
            "Please try again."
        )

    except Exception as e:
        print("API Error:", str(e))
        return (
            "Sorry, I am temporarily unable to respond. "
            "Please contact hospital reception."
        )

# 8. CREATE GRADIO CHATBOT INTERFACE
demo = gr.ChatInterface(
    fn=chatbot_response,
    type="messages",
    title="🏥 Sunrise Multispeciality Hospital",
    description=(
        "Welcome to the OPD Help-Desk Chatbot! "
        "Ask your questions in English, Hindi or Punjabi."
    ),
    examples=[
        "What are the OPD timings?",
        "What is the consultation fee?",
        "Do you accept health insurance?",
        "अस्पताल की OPD कितने बजे खुलती है?",
        "ਹਸਪਤਾਲ ਦੀ OPD ਕਿੰਨੇ ਵਜੇ ਖੁੱਲ੍ਹਦੀ ਹੈ?",
        "I have severe chest pain. What should I do?"
    ],
    theme=gr.themes.Soft()
)

# 9. SAVE PROMPT LOG
with open(
    "prompt_log_day1.csv",
    "w",
    newline="",
    encoding="utf-8"
) as file:

    writer = csv.writer(file)

    writer.writerow([
        "Date",
        "Prompt Type",
        "Prompt",
        "Observation"
    ])

    writer.writerow([
        datetime.now().strftime("%Y-%m-%d"),
        "Weak Prompt",
        "You are a hospital chatbot. Answer questions.",
        "Vague instructions and no defined safety rules."
    ])

    writer.writerow([
        datetime.now().strftime("%Y-%m-%d"),
        "Strong Prompt",
        SYSTEM_PROMPT,
        "Clear role, knowledge, language and safety rules."
    ])

print("Prompt log created successfully!")

# 10. LAUNCH CHATBOT
print("Launching Sunrise Hospital OPD Chatbot...")

demo.launch(share=True, debug=True)
