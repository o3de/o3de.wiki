## Issue Reporting

When reporting a crash encountered, please indicate your GPU vendor (e.g. Nvidia, AMD, Intel, Apple, etc.), device name (e.g. RTX2080), and driver version. Next, indicate what RHI you were using (e.g. Vulkan, D3D12, Metal).

## Testing alternative devices/RHIs

For machines that have multiple GPUs, you can inform the runtime to prioritize one device over another with a CLI option. At the command line, pass `--forceAdapter="your_device"`. Here, `your_device` can be any case-insensitive partial match for the device you wish to select.

You can select a non-default RHI using the `--rhi` command line option. For example, `--rhi=vulkan` may be used to select the Vulkan RHI. Currently this only applies on Windows, where `D3D12` is the default selected backend.

## Enable Driver Validation

Pass one of the following values to the CLI option `--rhi-device-validation=` to enable RHI-level validation.

- `--rhi-device-validation="enable"`
- `--rhi-device-validation="verbose"`
- `--rhi-device-validation="gpu"`

## Aftermath

_TODO: Document_
