## Minimal Setup

The library requires two things at minimum:

1. `<PhotoMode />` placed inside a `<Canvas>` — this registers the WebGL renderer, scene, and camera into the internal store and sets up the post-processing pipeline.
2. `usePhotoMode()` called anywhere in the React tree — this returns the `takeScreenshot` function.

**Placing `<PhotoMode />` in the scene:**

```tsx
import { Canvas } from "@react-three/fiber";
import { PhotoMode } from "fiber-photo-mode";
 
export default function App() {
  return (
    <Canvas>
      <PhotoMode />
      {/* Your scene objects go here */}
    </Canvas>
  );
}
```

**Taking a screenshot:**

```tsx
import { usePhotoMode } from "fiber-photo-mode";
 
function CaptureButton() {
  const { takeScreenshot } = usePhotoMode();
 
  const handleClick = async () => {
    const url = await takeScreenshot();
    console.log("Screenshot ready:", url);
  };
 
  return <button onClick={handleClick}>Take Screenshot</button>;
}
```

`usePhotoMode()` can be used in any component in the React tree — it does not need to be inside `<Canvas>`.

---

## Optional Components

The two additional components are independent of each other and of the core `<PhotoMode />`:

- **`<AutoFocus />`** — Add inside `<Canvas>` alongside `<PhotoMode />` to enable depth-of-field autofocus. Requires `<PhotoMode />` to be mounted.
- **`<PhotoModeControls />`** — Add inside `<Canvas>` to enable orbit controls with photographic camera parameter mapping (focal length, aperture, roll). Can be used independently. 

```tsx
<Canvas>
  <PhotoMode />
  <AutoFocus />
  <PhotoModeControls />
  {/* scene */}
</Canvas>
```

For full prop references for each component, see [Components](/kvvasuu/fiber-photo-mode/2.1-components). For hook return values, see [Hooks](/kvvasuu/fiber-photo-mode/2.2-hooks).