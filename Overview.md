# Overview

This page describes what `fiber-photo-mode` is, what problem it solves, its key capabilities, and the high-level structure of its codebase. For step-by-step integration instructions, see [Getting Started](/kvvasuu/fiber-photo-mode/1.1-getting-started). For the full public API reference, see [Public API](/kvvasuu/fiber-photo-mode/2-public-api).

## What Is fiber-photo-mode?

`fiber-photo-mode` is a React Three Fiber library that adds photo mode and screenshot capture functionality to 3D scenes. It provides:

- **High-resolution screenshot capture** independent of canvas size and pixel ratio
- **Post-processing effects** (Bloom, Vignette, Chromatic Aberration, Grain, Hue/Saturation, Brightness/Contrast)
- **Real-world camera parameters** — aperture, focal length, focus distance — applied to the Three.js camera
- **Depth-of-field with autofocus** via depth picking