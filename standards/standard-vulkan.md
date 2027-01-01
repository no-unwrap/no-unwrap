# Vulkan

## Style guide

- Use descriptive resource names that distinguish ownership, lifetime, and image or buffer usage.
  Keep setup, submission, synchronization, and destruction visibly separate.
- Document descriptor layouts, feature requirements, queue ownership, and memory dependencies beside
  their use. Keep source layout at 100 columns and follow the host formatter.
- Save as UTF-8 with LF endings, no trailing whitespace, and one final newline.

## Assurance discipline

- Handle every relevant result status explicitly, including retry, out-of-date, and device-loss
  paths. Never treat every non-negative `VkResult` as interchangeable success.
- Validate capabilities, extensions, limits, and formats before use. Exhaustively handle
  application-owned resource states and reject unknown input states.
- Prove resource lifetime through completion, including failed submission. Define image transitions,
  barriers, host visibility, and queue ownership transfers explicitly.
- Fail tests on validation and synchronization diagnostics. Test resize, resource exhaustion,
  cancellation, and recovery paths on the supported device matrix.

Checks must propagate failures and treat diagnostics as failures. Any unavoidable exception names
its exact scope and reason; broad suppressions are not permitted.

## Validation status

Not yet validated with a Vulkan application or device.

## Tooling and checks

- **Tools:** the Vulkan SDK, validation layers, synchronization validation, and SPIRV-Tools. Pin the
  SDK and the supported Vulkan target for each project.
- **Host code:** use explicit ownership for instance, device, queue, buffer, and image lifetimes.
  Every `VkResult` is handled; every validation message fails the test.
- **Silencing a rule means:** filtering a validation message by its identifier, ignoring a status
  result, or assuming a feature is available without querying it.

Enable `VK_LAYER_KHRONOS_validation` and synchronization validation in the test configuration. Route
messages to the test runner so a diagnostic fails the test. Validate SPIR-V against the same target
environment used to compile it.

Run device tests on each supported device class. A machine without a suitable GPU cannot establish
that device execution passed; keep that limitation in the test results.
