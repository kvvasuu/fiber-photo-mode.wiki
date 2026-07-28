## Selectors

`usePhotoMode`, `usePhotoModeCamera`, and `usePhotoModeEffects` all accept an optional selector function, similar to `useThree` from `@react-three/fiber`:

```tsx
const setFocalLength = usePhotoModeCamera((state) => state.setFocalLength);
const togglePhotoMode = usePhotoMode((state) => state.togglePhotoMode);
```

A component using a selector only re-renders when the *selected* value changes, instead of on every change to the underlying store. This matters most for action functions (setters, togglers) — they're referentially stable, so selecting one means the component effectively never re-renders because of that hook. Calling any of these hooks with no arguments still returns the full object described below, exactly as before.

---

## `usePhotoMode`

**Description:**  
Provides access to the photo mode toggle and screenshot capture. Can be called anywhere in the React tree — it does **not** need to be inside `<Canvas>`.

**Return Values:**

| Name            | Description                                                           |
|-----------------|-----------------------------------------------------------------------|
| photoModeOn      | `boolean` – Current state of photo mode. `true` when active.         |
| togglePhotoMode  | `(value?: boolean) => void` – Toggles photo mode on/off. If `value` is provided, sets state to that boolean. If omitted, flips the current state.                           |
| takeScreenshot   | `(options?: ScreenshotOptions) => Promise<string \| File \| Blob \| HTMLCanvasElement> ` - Captures a screenshot.  |

**ScreenshotOptions** (all optional):

| Field                | Type                                    | Default       | Description                                                                                   |
|----------------------|----------------------------------------|---------------|-----------------------------------------------------------------------------------------------|
| width                | `number`                               | renderer width | Output image width in pixels.                                                                |
| height               | `number`                               | renderer height | Output image height in pixels.                                                              |
| format               | `"jpeg" \| "png" \| "webp" \| "avif"`   | `"jpeg"`      | Image format.                                                                                 |
| quality              | `number`                               | 0.95          | Compression quality (0–1).                                                                   |
| returnType           | `"canvas" \| "blob" \| "file" \| "objectURL"` | `"objectURL"` | Determines the type of value returned by the promise.                                       |
| onBeforeScreenshot   | `(ctx: ScreenshotContext) => void`     | —             | Callback before screenshot. Can modify scene, camera, or composer.                            |
| onAfterScreenshot    | `(ctx: ScreenshotContext) => void`     | —             | Callback after screenshot. Can restore changes made in `onBeforeScreenshot`.                  |

**Usage Example:**

```tsx
const { photoModeOn, togglePhotoMode, takeScreenshot } = usePhotoMode();

// Toggle photo mode
togglePhotoMode();

// Capture a PNG blob
const blob = await takeScreenshot({ format: "png", returnType: "blob" });
```

---

## `usePhotoModeCamera`

**Description:**  
Provides read and write access to camera parameters. Drives `<CameraController>` (focal length, rotation) and `<AutoFocus>` (aperture, focus distance, DOF).

**Return Values:**

| Name           | Description                                           |
|----------------|-------------------------------------------------------|
| focalLength     | Current focal length (mm). Clamped between 4–300.   |
| aperture        | Current f-stop value (1–30).                        |
| focusDistance   | Focus plane distance in world units.                |
| rotation        | Camera roll in degrees (-180 to 180).                              |
| DOFEnabled      | Whether depth-of-field effect is active.            |
| autoFocus       | Whether automatic focus is enabled.                 |
| setFocalLength  | `(value: number) => void` – Updates focal length.   |
| setAperture     | `(value: number) => void` – Updates aperture.       |
| setFocusDistance| `(value: number) => void` – Updates focus distance. |
| setRotation     | `(value: number) => void` – Updates camera roll.    |
| toggleDOF       | `(value?: boolean) => void` – Toggles DOF effect. If `value` is provided, sets state to that boolean. If omitted, flips the current state.                 |
| toggleAutoFocus | `(value?: boolean) => void` – Toggles automatic focus. If `value` is provided, sets state to that boolean. If omitted, flips the current state.            |
| resetCamera     | `() => void` – Resets focalLength, aperture, and focusDistance to their initial values.                    |

**Usage Example:**

```tsx
const {
  focalLength, setFocalLength,
  aperture, setAperture,
  DOFEnabled, toggleDOF,
  autoFocus, toggleAutoFocus,
} = usePhotoModeCamera();

// Switch to a telephoto look
setFocalLength(135);

// Enable depth-of-field with a wide aperture
setAperture(2.8);
if (!DOFEnabled) toggleDOF();
```

---

## `usePhotoModeEffects`

**Description:**  
Provides read and write access to post-processing effect values. Effects return `undefined` if their pass is disabled.

**Return Values / Methods:**

| Field / Method  | Description |
|-----------------|-------------|
| hue             | Hue rotation (-1 to 1). |
| saturation      | Saturation shift (−1 to 1). |
| brightness      | Brightness offset (−1 to 1).  |
| contrast        | Contrast offset (−1 to 1).  |
| chromaticAberration | Lens fringe offset (0 to 1). |
| bloom           | Bloom intensity (0 to 1). |
| vignette        | Vignette darkness (0 to 1). |
| grain           | Film grain amount (0 to 1). |
| setEffect       | `(effectName: EffectKey, value: number) => void` – Updates a single effect. |
| resetEffects    | `() => void` – Resets all effects to 0 values. |

**Effect Enable Flags (Default):**

| Effect               | Enabled by default? |
|----------------------|------------------|
| brightnessContrast    | ✓                |
| hueSaturation         | ✓                |
| vignette              | ✓                |
| chromaticAberration   | ✓                |
| bloom                 | ✗                |
| grain                 | ✓                |

**Usage Example:**

```tsx
const { brightness, contrast, bloom, setEffect, resetEffects } = usePhotoModeEffects();

// Boost brightness
setEffect("brightness", 0.3);

// Enable bloom at moderate intensity
setEffect("bloom", 0.6);

// Reset all effects
resetEffects();
```