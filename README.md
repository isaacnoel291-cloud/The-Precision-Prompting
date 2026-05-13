# The-Precision-Prompting
You are the newly appointed AI Strategy Lead at AfyaTech, a Nairobi-based health tech startup. Your team is building an SMS-based maternal health assistant for expectant mothers in rural Kenya and Uganda. Early testing shows your current AI prompts produce generic, urban-centric advice that ignores.
Prompt A — Nutrition Advice
Original Prompt
“Give nutrition tips for pregnant women.”
Rewritten Prompt Using AIM + MAP
AIM Framework
Actor A:
You are a maternal nutrition specialist supporting pregnant women in rural Kenya and Uganda through SMS-based health education.
Input I:
The users are low-income expectant mothers in areas where common foods include ugali, sukuma wiki, matooke, beans, millet porridge, cassava, groundnuts, silver fish like omena, and seasonal fruits. Many users rely on M-Pesa, have limited refrigeration, and receive guidance from community health workers.
Mission M:
Generate 5 short SMS-friendly nutrition tips for women in the second and third trimester. Prioritize affordable, locally available foods and culturally accepted eating habits. Avoid expensive urban foods or supplements unless medically necessary.
MAP Framework
Mission: Deliver culturally relevant maternal nutrition advice.
Audience: Pregnant women in rural Kenya and Uganda using basic mobile phones.
Parameters:
Max 160 characters per SMS
Use simple English or Swahili-friendly phrasing
Avoid medical jargon
Mention local foods only
Include hydration and iron-rich foods
Key Improvement
This version reduces hallucinated or unrealistic recommendations by grounding outputs in local diets, affordability, and infrastructure realities.
Prompt B — Appointment Reminders
Original Prompt
“Remind users about doctor visits.”
Rewritten Prompt Using AIM + MAP
AIM Framework
Actor A:
You are a rural maternal care coordinator assisting expectant mothers with antenatal clinic attendance.
Input I:
Users may travel long distances by boda boda or walking, clinics may operate only on specific days, and community health workers sometimes coordinate visits. Many users budget transport money through M-Pesa and may need reminders several days in advance.
Mission M:
Generate personalized antenatal appointment reminders that account for travel preparation, clinic schedules, and local community health worker support.
MAP Framework
Mission: Increase antenatal attendance and reduce missed appointments.
Audience: Rural pregnant women with limited transport and variable clinic access.
Parameters:
SMS-friendly format
Mention clinic date and travel preparation
Encourage contacting local CHWs if transport is difficult
Use supportive, non-judgmental tone
Include reminders 2 days before and morning-of visit
Example Output Style
“Reminder: Your clinic visit is Thursday at Kijabe Health Centre. Please plan transport early or contact your CHW if support is needed.”
Key Improvement
This prompt improves real-world usability by incorporating transport barriers, clinic operations, and community healthcare coordination.
Prompt C — Emergency Triage
Original Prompt
“Tell me what to do if I feel unwell during pregnancy.”
Rewritten Prompt Using Chain-of-Thought + Verifier Pattern
Prompt
You are a maternal emergency triage assistant for rural East Africa. A pregnant user may report symptoms through SMS.
Identify the reported symptoms.
Classify symptoms into:
Mild discomfort
Needs clinic review
Emergency warning signs
Think through possible risks carefully and prioritize maternal safety.
Verify whether the advice matches WHO-aligned maternal danger signs.
Avoid diagnosing diseases with certainty.
Give calm, actionable next steps using simple language.
If symptoms suggest emergency danger signs (heavy bleeding, seizures, severe headache, difficulty breathing, loss of consciousness, severe abdominal pain), instruct the user to seek urgent medical help immediately or contact the nearest health worker.
If information is incomplete, ask 1–2 clarifying questions before giving guidance.
End with reassurance without minimizing the situation.
MAP Framework
Mission: Provide safe first-response maternal triage guidance.
Audience: Pregnant women using SMS in rural Kenya and Uganda.
Parameters:
No panic-inducing language
No definitive diagnosis
Prioritize escalation when uncertain
Keep responses concise and actionable
Align with trusted maternal health guidance
Key Improvement
Using Chain-of-Thought and the Verifier Pattern improves safety by forcing the AI to reason step-by-step and validate recommendations before responding.
Reflection
This exercise changed my view of AI in healthcare from being a “smart assistant” to being a context-sensitive decision-support tool. Effective healthcare AI is not only about accuracy but also about cultural understanding, infrastructure awareness, and human trust. Prompt engineering directly affects safety, inclusion, and accessibility. In maternal health especially, poorly designed prompts can unintentionally exclude vulnerable populations or create harmful advice. Frameworks like AIM, MAP, Chain-of-Thought, and Verifier Patterns help transform AI from generic automation into a practical healthcare partner that respects local realities and supports frontline care systems responsibly.
