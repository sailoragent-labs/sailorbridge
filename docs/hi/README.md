# SailorBridge — फ़ोन से अपनी AI टीम संभालें

**ज़्यादा AI। ज़्यादा आज़ादी।**

Codex ने कोड ठीक किया। Claude Code को एक और गड़बड़ी मिली। अब एक चैट से दूसरी में सुझाव कॉपी करने का काम आपके हिस्से क्यों आए?

**एक AI एजेंट को बाकी एजेंटों की ज़िम्मेदारी दें।** टीम लीड काम बाँटता है और किसी दूसरे एजेंट से उसकी जाँच करवाता है। आप फ़ोन से प्रगति देखें और ज़रूरी फ़ैसले लें।

[बिना लॉगिन किए आज़माएँ](https://www.sailorbridge.com/?lang=hi&utm_source=github&utm_campaign=multi-agent-readme#coding) · [अपने कंप्यूटर से पहला जवाब पाएँ](AGENTS.md) · [मुफ़्त टेम्पलेट (अंग्रेज़ी में)](../../playbooks/README.md) · [व्यावहारिक गाइड (अंग्रेज़ी में)](https://www.sailorbridge.com/guides.html?utm_source=github&utm_medium=referral&utm_campaign=multi-agent-readme)

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (BR)](../pt-BR/README.md) · [Bahasa Indonesia](../id/README.md) · [हिन्दी](README.md)

## AI टीम के तीन डेमो आज़माएँ

- [**कोडिंग**](https://www.sailorbridge.com/?lang=hi&utm_source=github&utm_campaign=multi-agent-readme#coding) लॉगिन का एक टेस्ट फ़ेल हुआ। रिलीज़ से पहले समस्या ठीक करवाएँ और दोबारा टेस्ट चलवाएँ। **P** → **सुधारकर फिर जाँचें** → **T**
- [**फ़िल्म निर्माण**](https://www.sailorbridge.com/?lang=hi&utm_source=github&utm_campaign=multi-agent-readme#film) ट्रेलर आठ सेकंड ज़्यादा लंबा है। टीम उसे छोटा करती है, सबटाइटल मिलाती है और Codex Desktop के प्रीव्यू में YouTube का ड्राफ़्ट तैयार करती है।
- [**शेयर विश्लेषण**](https://www.sailorbridge.com/?lang=hi&utm_source=github&utm_campaign=multi-agent-readme#investing) बिक्री बढ़ी, पर नकदी प्रवाह घटा। नतीजे देखकर तय करें कि नज़र रखनी है या डेमो ऑर्डर देखना है।

तीनों डेमो ब्राउज़र में चलते हैं। कोई कोड तैनात नहीं होता, वीडियो प्रकाशित नहीं होता और कोई असली ऑर्डर नहीं जाता।

<p align="center"><a href="https://www.sailorbridge.com/?lang=hi&utm_source=github&utm_campaign=multi-agent-readme#coding"><img src="../images/gh-progress-hi.png" alt="Linux पर Codex की सिमुलेटेड चैट में 19/20 टेस्ट पास हैं और पुराने लिंक की गड़बड़ी ठीक करके दोबारा जाँचने का विकल्प है" width="316" /></a></p>

## रास्ते में फ़ोन से क्या कर सकते हैं?

[चैट में प्रगति पूछें](chat.md)। **लाइव टर्मिनल** में आउटपुट देखें और सीधे विंडो को कुंजियाँ भेजें। [जवाब दें और AI कीबोर्ड सेट करें · 28 सेकंड · अंग्रेज़ी](https://www.sailorbridge.com/landing/demo/away-preview.mp4)

Mac के Codex से पूछें कि क्या बदला। उसी चैट में `@` से Linux सर्वर की Claude Code विंडो चुनकर फ़ेल हुआ केस जाँचने को कहें। [कंप्यूटर जोड़ें](teams.md) · [मिलकर काम कराएँ · 28 सेकंड · अंग्रेज़ी](https://www.sailorbridge.com/landing/demo/together-preview.mp4)

[सब्सक्रिप्शन जाँचें](engine-accounts-and-pacing.md)। समर्थित हेडलेस खातों में बचा कोटा और रीसेट का समय देखें। कुछ कोटा अपने लिए बचाएँ। खातों का कोटा न जोड़ सकते हैं, न दूसरे खाते में भेज सकते हैं। [कोटा देखें · 28 सेकंड · अंग्रेज़ी](https://www.sailorbridge.com/landing/demo/quota-preview.mp4)

## एक कंप्यूटर से शुरुआत करें

[रजिस्टर करें](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=multi-agent-readme) · [फ़ोन पर इंस्टॉल करें](install-the-app.md) · [अगर अटक जाएँ](troubleshooting.md)

1. Mac या Linux पर [पेयरिंग कमांड](https://app.sailorbridge.com/hosts/pairing) चलाएँ। कोड डालें, कंप्यूटर जाँचें और मंज़ूरी दें।
2. **प्रोजेक्ट शुरू करें** चुनें।
   - वह tmux विंडो चुनें जिसके सक्रिय पैनल में Codex, Claude Code, Antigravity CLI, OpenCode या GitHub Copilot CLI चलता हो। SailorBridge मॉडल नहीं चुनता और कोटा नहीं जाँचता।
   - या स्थानीय Claude Code, Codex या Antigravity CLI (AGY) खाते में लॉगिन हो तो **फ़ोल्डर से शुरू करें** चुनें।
3. **चैट शुरू करें** दबाएँ। फ़ोन पर उसी खाते से **चैट** खोलें। भूमिकाएँ तय करना ज़रूरी नहीं।

कंप्यूटर को स्लीप मोड में न जाने दें। इंटरनेट कनेक्शन और `sail` चालू रखें।

इस रिपॉज़िटरी में SailorBridge की गाइड और सहायता मिलती है।

- [कनेक्शन जाँचें](machines.md) · [शॉर्टकट खोजें](commands.md) · [मोबाइल डेमो देखें](https://www.sailorbridge.com/?lang=hi&utm_source=github&utm_campaign=multi-agent-readme#videos)
- [फ़ैसला याद रखने को कहें](team-memory.md) · [सवाल भेजने का समय तय करें](flows-and-scheduled-events.md)
- [स्वतंत्र समीक्षा कराएँ](roles-and-rules.md) · [नतीजे देखें](jobs.md)
- [खाता सुरक्षित रखें](account-and-security.md) · [प्लान और बिल देखें](plans-and-billing.md) · [आधिकारिक इंस्टॉल पेज](https://www.sailorbridge.com/install?utm_source=github&utm_campaign=phone-control-readme)

[कीमतें](https://www.sailorbridge.com/?utm_source=github&utm_campaign=multi-agent-readme#pricing) · [सेवा की शर्तें](https://www.sailorbridge.com/terms.html) · [गोपनीयता नीति](https://www.sailorbridge.com/privacy.html) · [धनवापसी नीति](https://www.sailorbridge.com/refund.html)

[सुरक्षा समस्या की निजी तौर पर रिपोर्ट करें](../../SECURITY.md) · [खाते या भुगतान के लिए निजी तौर पर संपर्क करें](https://www.sailorbridge.com/contact)
