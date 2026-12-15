<p align="center">
  <img src="./OpenSteer.png" width="144" height="144" alt="OpenSteer app icon">
</p>

<h1 align="center">OpenSteer</h1>

<p align="center"><strong>Control your Mac by voice. See where your agent will click.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/status-Work%20in%20Progress-FFBE55?style=flat" alt="Status — Work in Progress">
  <img src="https://img.shields.io/badge/platform-macOS-22252B?style=flat&amp;logo=apple&amp;logoColor=white" alt="Platform — macOS">
</p>

OpenSteer is a macOS app in development. The goal is to let you speak a command, watch a second cursor point to the right control, and interrupt before it acts. Your own pointer stays where you left it.

## First milestone

Imagine Finder is open and you say **“Click Search.”** OpenSteer highlights the search field, gives it focus, and checks that it’s ready for typing. If two controls match, you can say **“the second one”** to choose. Say **“stop”** to cancel a pending action.

The first prototype will focus on one command at a time, with on-device speech recognition and macOS Accessibility. Spoken replies and multi-step tasks are planned for later.

## Project status

The project is in the design stage. There’s no installable build yet. Read the [architecture proposal](https://github.com/kar1hk/opensteer/blob/feature/ARCHITECTURE.md) for the planned interaction, permissions, and privacy choices.
