# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/JS (single index.html), as the lab guide prescribes. Deploy: GitHub + Vercel. Libraries via CDN: TensorFlow.js 1.3.1 and @teachablemachine/pose 0.8.

## Users

Primary: the instructor (Giancarlos Barboza N., SENATI, Seminario IA 502) evaluating Laboratorio #8, and the student (Tom) demoing it live. Secondary: an office worker sitting at a PC for hours who wants posture feedback.

## Product Purpose

Monitor de Ergonomía ML detects body posture in real time from the webcam, in the browser, with no video leaving the PC. It classifies three states (Postura Correcta, Mala Postura, Ausente) and gives traffic-light feedback, a skeleton overlay, per-class probabilities, a bad-posture alert counter, and spoken alerts.

## Positioning

Privacy by construction: the model (Teachable Machine PoseNet, exported to TF.js) runs entirely client-side.

## Operating Context

Chrome/Edge with webcam, served over Live Server locally or Vercel (HTTPS needed for camera). Model files: model.json, metadata.json, weights.bin in ./my_pose_model/. Classes: "Postura Correcta", "Mala Postura", "Ausente".

## Capabilities and Constraints

- Voice alerts via SpeechSynthesis (es): Ausente -> "PERSONA DESAPARECIDA"; Mala Postura -> "SIENTATE BIEN PE"; Correcta -> "POSTURA CORRECTA".
- Lab extra: alert only fires if bad posture lasts more than 3 continuous seconds.
- Reference mockup in the guide: light warm-grey layout, vertical traffic light, probability bars, alert counter, voice toggle, "Procesado en tu navegador" footer.
- Deliverable includes screenshots of the three states.

## Brand Commitments

Spanish UI (Peru). Slang voice lines are binding and go verbatim. Tone: playful with personality, clean interface.

## Evidence on Hand

Trained model files at the project root (model.json, metadata.json, weights.bin). No logos or external assets.

## Product Principles

1. Privacy visible: say it is processed in the browser.
2. State must be legible at a glance from a distance (traffic light first).
3. Avoid false alarms; confirm before alerting.
4. Voice feedback should help, not nag.

## Accessibility & Inclusion

Do not rely on color alone for state (labels and icons too); respect reduced motion; voice can be muted.
