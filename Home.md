# Niri with HDR and Dolby Vision support

**Warning: These codes are all vibe coded, use it at your own risk**
---

This branch supports HDR and Dolby Vision, and is optimized for gaming.

It must be used with [sukanka/smithay](https://github.com/sukanka/smithay); please place `niri` and `smithay` under the same directory before compiling.

## Extra options

### HDR and dolby vision

```
output "eDP-1" {
  hdr mode="on" {
        reference-luminance 200
        signal "ll-dv" // for dolby support
    }
}
```

### Gaming options

```
debug {
    wait-for-frame-completion-before-queueing 
    render-drm-device "/dev/dri/by-path/pci-0000:07:00.0-render" 
    render-on-output-device 
    scanout-post-blend-encode
}
```

1. **`wait-for-frame-completion-before-queueing`**

   Makes niri wait for GPU rendering to finish before submitting a composited frame to the display system. This helps diagnose synchronization and rendering problems, but can increase latency by blocking the compositor. It does not add this wait to direct-scanout frames.

2. **`render-drm-device`**

   Selects niri’s primary rendering GPU. Your active line selects the GPU at PCI address **`0000:07:00.0`**:

   ```kdl
   render-drm-device "/dev/dri/by-path/pci-0000:07:00.0-render"
   ```
   With `render-on-output-device` enabled, this primary GPU remains the default advertised to clients and the fallback for outputs without a usable rendering device. 

3. **`render-on-output-device`**

   Makes niri composite each monitor on the GPU driving that monitor. For example, an internal display can use the integrated GPU while an external display uses the discrete GPU.

   This can avoid transfers between GPUs when an application renders on the same GPU as its monitor. It does not change which GPU the application uses. **Restart niri after changing this option.**

4. **`scanout-post-blend-encode`**

   Enables an experimental optimization for HDR outputs, particularly on NVIDIA. It moves the final HDR PQ encoding to the display controller’s gamma lookup table, allowing eligible fullscreen windows to use **direct scanout**—displaying the application’s buffer without compositor rendering.

   A hardware cursor can remain visible, but a cursor rendered by the compositor prevents this path. Possible tradeoffs include banding in dark gradients and temporarily deferred night-light adjustments. HDR must be enabled separately; this flag does not enable it. 

## Inspiration

This fork is inspired by the `spicy-main` branch at [losnoco/niri](https://github.com/losnoco/niri/tree/spicy-main) and the `spicy-master` branch at [losnoco/smithay](https://github.com/losnoco/smithay/tree/spicy-master)