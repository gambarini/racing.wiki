# Game Design Document (GDD)

This page is the GDD's spine. Each section summarises intent and links to the detailed page. Keep this page short; detail belongs in the linked pages.

## 1. Overview
- **Concept:** wheel-to-wheel off-road racing on mixed surfaces with convincing vehicle physics. → [[Vision and Pillars]]
- **Engine / platform:** Godot 4, PC, single-player first. → [[ADR 001 Engine Choice]], [[Tech Architecture]]

## 2. Gameplay
- **Core loop:** pick event → race a heat/final vs AI pack → earn results/credits → upgrade or buy cars → next event. → [[Core Loop and Race Format]]
- **Race formats:** circuit heats + finals, with a "joker lap" alternative route (rallycross style). Timed stage mode is a *possible later* addition.
- **Rules & contact:** track limits, penalties for heavy contact and short-cutting. → [[Core Loop and Race Format]]

## 3. Driving
- **Vehicle model:** raycast wheels, slip-based tire model, suspension, weight transfer, drivetrain with differentials. → [[Vehicle Physics Design]]
- **Surfaces:** per-surface parameters, blended per wheel. → [[Surfaces]]
- **Assists:** ABS, traction control, stability assist, steering assist — all optional and visible. → [Vehicle Physics Design → Assists](Vehicle-Physics-Design#assists)
- **Input:** gamepad-first steering filter, keyboard, wheels later. → [[Controls and Input]]
- **Camera:** chase, bonnet, cockpit (later). → [[Camera]]

## 4. Opponents
- AI using the same physics, following racing lines with per-surface awareness, overtaking and defending, with personalities. → [[AI Opponents]]

## 5. World & content
- **Tracks:** 3–4 venues at vertical slice, each with layout variants. → [[Track Design]]
- **Cars:** classes (front-wheel drive hatch, rear-wheel drive classic, AWD supercar). → [[Cars and Progression]]
- **Progression:** career championship ladder, credits, car upgrades. → [[Cars and Progression]]

## 6. Presentation
- [[Art Direction]] — stylised-realistic, readable, weathered.
- [[Art Pipeline Blender]] — models and animation authored in Blender, exported as `.glb`.
- [[Audio Design]] — engine sound model, surface audio, co-competitor audio.
- [[UI and HUD]] — minimal HUD, fast menus.

## 7. Technical
- [[Tech Architecture]], [[Performance Budgets]], [[Physics Tuning and Telemetry]].

## 8. Production
- [[Roadmap]] — milestones M0–M6 and the GitHub Project.

## Changelog
- 2026-10-16 — Initial GDD skeleton.
