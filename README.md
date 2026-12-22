# 6–7 Meme Number Speller
A standalone migration of the educational Gemini Canvas app shared by Apostolos Kritsiniotis: https://gemini.google.com/share/db839cfca0b9.

Spell numbers 1 to 10 from letters (one random decoy per question), hear the words, and see the original SIX/SEVEN effects. Primary audio consists of locally generated single-voice Microsoft Edge TTS clips (en-GB-SoniaNeural), packed as one MP3 bank. No Google account, API key or remote synthesis is needed. OS speech synthesis is a fallback if the bundled audio cannot be played. Rapid taps are guarded during feedback to prevent double scoring; reduced-motion users get reduced animation. Original JSX is included unmodified in src/OriginalGemini.jsx in source.zip. 
Build: extract source.zip, run npm ci and npm run build. The generated index.html, app assets, number-voice.mp3 and .nojekyll are published at root. Audio generation/packing scripts are included; do not generate with learner data.
