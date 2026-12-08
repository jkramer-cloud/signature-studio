# Signature Studio — v1.0 (Batch 4)

A standalone, browser-based email signature editor and guided Gmail installation tool. Designed for PlayForge. No backend, login, subscription, build step or external JavaScript is required.

## Repository setup

- Repository name: `signature-studio`
- Description: Create professional school, staff and personal email signatures with customizable designs and a guided Gmail setup.
- Suggested GitHub Pages setting: Deploy from a branch → main → / (root).
- Upload the contents of the standalone repository ZIP to the repository root. Do not upload the ZIP itself and do not replace PlayForge's main index.html.
- Expected published URL: https://jkramer-cloud.github.io/signature-studio/

## Features retained

- Three editions (Student default; Educator & Staff; Personal & Business).
- 12 templates, 12 email-compatible font stacks, 22 preset colors and custom colors, photo, logo, divider, spacing and alignment controls.
- 160 humorous and 20 professional/positive customizable footers.
- Live light/dark and mobile preview, contrast and readiness checks.
- 30 named local design slots, explicit saves, editable JSON import/export, HTML and PNG export, rich and plain text copy, manual selection fallback.
- Six-stage Gmail wizard, 12 checklist tasks, profile-picture instructions, help center, troubleshooting and email etiquette exercise.
- Back to PlayForge link.

## Batch 4 improvements

- Three-step Design → Save & Copy → Install in Gmail workflow navigation.
- Skip link, larger touch targets, visible focus, reduced-motion support, wizard focus management, less repetitive readiness announcement, and small-screen layout refinements.
- Copy and manual selection require completed name and valid email; image-address edits invalidate any previously loaded photo/logo and pending load.
- Clear all local saves control with confirmation, and explicit guidance for shared computers and unencrypted backups.
- Version 1.0 metadata; backup format and local storage key unchanged.

## Before assigning to students

Pilot with a teacher-owned test account or approved fictional data on a district-managed Chromebook. Test copying from the hosted HTTPS app, creating a Gmail signature, choosing default signatures, saving, opening a fresh compose window, and sending a test email to an approved recipient. Confirm the recipient sees the district banner and profile image, or use Gmail's image insert control / omit the picture. Check appearance on mobile and Gmail dark mode. Check school email domain, district branding use, student privacy and optional PlayForge link approval. The installation checklist records user confirmations only; it cannot inspect Gmail or verify installation.

## Privacy and compatibility

Student Edition locks school contact information and provides no social media or personal phone input fields. Adult editions are not password protected. No student data is sent to a PlayForge backend; remote image loads contact the image host. Local saves and JSON/HTML/PNG exports may contain personal information and are not encrypted. Do not enter private phone numbers, addresses or share private profile images. The staff domain `@nvsd.org` is documented in the district directory; student-domain matching remains an advisory warning. The PlayForge signature link is optional/off by default. Real Gmail/managed Chromebook and remote image behavior are unverified. PNG uses browser canvas and may omit cross-origin images, replacing them with visible text. Some email formatting can change after pasting. See QA.md.

Official help: https://support.google.com/mail/answer/8395 and https://support.google.com/mail/answer/11468381 .
