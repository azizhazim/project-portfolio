# Apex Vision AI

**Study software for Chrome, web, iOS, and Android**

A student looking at a diagram in a course page can lose the context of the question when copying it into a chat window. I built a Chrome extension that lets the student select the relevant part of the page and ask for an explanation alongside the coursework. The mobile app supports the same kind of question from a camera or an uploaded image.

![Apex Vision AI’s published mobile product preview showing the study app](../images/apex-vision.jpg)

## Engineering decisions

- **Keep the course page usable.** The extension uses content scripts for in-page interactions and a React interface for the study tools. Students can work with a selection while keeping the surrounding material in view.
- **Share the backend across clients.** A Python/Flask service handles tutor requests and subscription access. The iOS client uses SwiftUI, which gives the app its own camera-to-tutor flow.
- **Give an explanation a second use.** Students can return to the material through flashcards or practice exams. That connects help on one question to review for the next assessment.

[Product site](https://apexvision.ai/) · [Chrome Web Store](https://chromewebstore.google.com/detail/ai-homework-helper-apex-v/ncaknkaehhieldhnmimbjnfgneaiijbd) · [App Store](https://apps.apple.com/us/app/ai-homework-helper-apex-ai/id6755402245) · [Google Play](https://play.google.com/store/apps/details?id=com.apexvision.apexvisionai)

[All projects](../README.md)
