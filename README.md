
WaveSynth Studio Pro
A high-performance, client-side Dynamic Wave-Shifting Synthesizer and 4-step loop sequencer built entirely from scratch using vanilla JavaScript and the native Web Audio API.
Live Link: Launch WaveSynth Studio Pro (https://sonars22.github.io/WaveSynth_Studio/)
Source Code: GitHub Repository (https://github.com/sonars22/WaveSynth_Studio)

Project Vision
WaveSynth Studio Pro bridges the gap between abstract textbook signal processing concepts and functional software engineering. Developed as an Electronics and Communication Engineering (ECE) project, this web application moves away from static signal tools to provide a 100% serverless, real-time interactive laboratory for manipulating wave geometry, discrete frequencies, and hardware-emulated audio filters directly inside the browser.

Key Technical Architecture
The application is structured around three core digital signal pillars:
1. Dynamic Wave-Shifting Engine
Node Timeline Matrix: Powered by an optimized JavaScript step-interval timer executing precise state changes at a continuous 0.5s rate.
Per-Slot Control: Supports standalone customization for each timeline slot. Users can independently route Wave Geometry (Sine, Square, Triangle, or Mute) and Target Pitch Constants mapped to fundamental Indian classical scale frequencies (Sa, Ri, Ga, Pa).
2. Digital Signal Processing (DSP) FX Matrix
Spatial Reverb: A hardware-emulated convolution simulation utilizing a localized delay-feedback loop to introduce acoustic depth and reflection characteristics.
Biquad Lowpass Filter: An attenuation node locked at a 600 Hz cutoff frequency designed to filter out harsh high-frequency harmonics and simulate a physical room-dampening effect on the fly.

3. Native Client-Side 16-bit PCM WAV Encoder
Local Memory Compilation: Bypasses cloud servers entirely using a custom binary array builder.
Header Structure Mapping: Directly maps raw mixed floating-point signal arrays into standard 44-byte WAV header structures, allowing users to compile and download a clean 10-second ringtone loop instantly.
Tech Stack and System Design
Core Language: Vanilla JavaScript (ES6+)
Audio Engineering: Native Web Audio API (AudioContext, OscillatorNode, GainNode, BiquadFilterNode, DelayNode)
Interface Architecture: Semantic HTML5, responsive CSS3 Grid / Flexbox layout systems, Google Fonts (Syne, Space Mono)

Deployment Pipeline: GitHub Pages (Serverless compilation)

Engineering Outcomes and Insights
Building this synthesizer provided deep hands-on mastery over complex front-end engineering systems:
Audio Graph Scheduling: Implemented precise timing and sample-accurate parameter manipulation without blocking the main browser UI thread.

Binary Stream Manipulation: Gained direct low-level experience representing digital audio, working with byte offsets, and handling DataView structures to synthesize valid audio files locally in memory.

State Synchronization: Effectively bound real-time web audio runtime playback variables to responsive CSS keyframe visualizers.
