# Changelog

## [java/v0.12.2](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.12.2) - 2026-12-01

### Added
- Include LTX Video in the Java SDK BOM.

### Changed
- Include the image and video upscaling SDK in the RunAPI Java dependency BOM.


## [java/v0.12.1](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.12.1) - 2026-11-30

### Added
- Include LTX Video in the Java SDK BOM.

### Changed
- Include the image and video upscaling SDK in the RunAPI Java dependency BOM.


## [java/v0.12.0](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.12.0) - 2026-11-04

### Added
- Add Muse Video text-to-video and image-to-video requests to the Java SDK.

## [js/v0.5.4](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.5.4) - 2026-11-04

### Changed
- Refresh JavaScript and Python SDK dependency locks to versions without known high or critical advisories.

## [python/v0.12.0](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.12.0) - 2026-11-04

### Breaking
- Require Python 3.10 or newer across all Python SDK packages.
  Migration: Upgrade the Python runtime to 3.10 or newer before installing or upgrading RunAPI Python SDK packages.

### Changed
- Refresh JavaScript and Python SDK dependency locks to versions without known high or critical advisories.


## [java/v0.11.0](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.11.0) - 2026-10-29

### Added
- Add Muse Video text-to-video and image-to-video requests to the Java SDK.

## [js/v0.5.3](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.5.3) - 2026-10-29

### Changed
- Refresh JavaScript and Python SDK dependency locks to versions without known high or critical advisories.

## [python/v0.11.0](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.11.0) - 2026-10-29

### Breaking
- Require Python 3.10 or newer across all Python SDK packages.
  Migration: Upgrade the Python runtime to 3.10 or newer before installing or upgrading RunAPI Python SDK packages.

### Changed
- Refresh JavaScript and Python SDK dependency locks to versions without known high or critical advisories.


## [js/v0.5.2](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.5.2) - 2026-10-28

### Changed
- Update development test tooling to Vitest 4.1.11 with Vite 6.4.4.


## [java/v0.10.0](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.10.0) - 2026-10-22

### Added
- Manage the runapi-qwen-2.1 module version in the Java BOM.
- Add generated HeyGen Video input contract metadata.
- Expose the optional generated_images field in completed task usage.
- Add the Vidu SDK version constraint to the Java BOM.

## [python/v0.10.1](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.10.1) - 2026-10-22

### Added
- Add generated HeyGen Video input contract metadata.
- Expose the optional generated_images field in completed task usage.

## [js/v0.5.1](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.5.1), [ruby/v0.6.1](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.6.1), [go/v0.5.1](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.5.1) - 2026-10-22

### Added
- Expose the optional generated_images field in completed task usage.


## [js/v0.5.0](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.5.0) - 2026-09-30

### Changed
- Send request parameters to the service without local validation. Model ids and parameter values the service supports work without an SDK upgrade; static types and enum constants remain for completion.
  Migration: Invalid parameters now fail with the validation error built from the service's 400 response, including its status and message, instead of a validation error raised locally before the request. The error type is unchanged: `ValidationError` in JavaScript, Python, and Ruby, `ValidationException` in Java and PHP, and `ErrValidation` in Go.

### Removed
- Remove the `validateParams` export and the `ActionSchema` type.
  Migration: Send parameters directly; the service validates them.

## [ruby/v0.6.0](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.6.0) - 2026-09-30

### Changed
- Send request parameters to the service without local validation. Model ids and parameter values the service supports work without an SDK upgrade; static types and enum constants remain for completion.
  Migration: Invalid parameters now fail with the validation error built from the service's 400 response, including its status and message, instead of a validation error raised locally before the request. The error type is unchanged: `ValidationError` in JavaScript, Python, and Ruby, `ValidationException` in Java and PHP, and `ErrValidation` in Go.

## [go/v0.5.0](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.5.0) - 2026-09-30

### Changed
- Send request parameters to the service without local validation. Model ids and parameter values the service supports work without an SDK upgrade; static types and enum constants remain for completion.
  Migration: Invalid parameters now fail with the validation error built from the service's 400 response, including its status and message, instead of a validation error raised locally before the request. The error type is unchanged: `ValidationError` in JavaScript, Python, and Ruby, `ValidationException` in Java and PHP, and `ErrValidation` in Go.

### Removed
- Remove `core.ValidateParams`.
  Migration: Upgrade every RunAPI model module together with core; model modules released before this version do not compile against it.

## [python/v0.10.0](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.10.0) - 2026-09-30

### Changed
- Send request parameters to the service without local validation. Model ids and parameter values the service supports work without an SDK upgrade; static types and enum constants remain for completion.
  Migration: Invalid parameters now fail with the validation error built from the service's 400 response, including its status and message, instead of a validation error raised locally before the request. The error type is unchanged: `ValidationError` in JavaScript, Python, and Ruby, `ValidationException` in Java and PHP, and `ErrValidation` in Go.

### Removed
- Remove `runapi.core.CONTRACT` and the `Resource._validate_contract` and `Resource._validate_optional` hooks.
  Migration: Upgrade every installed RunAPI model package together with core; model packages released before this version call the removed hooks and fail with `AttributeError`.

## [java/v0.9.0](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.9.0) - 2026-09-30

### Changed
- Send request parameters to the service without local validation. Model ids and parameter values the service supports work without an SDK upgrade; static types and enum constants remain for completion.
  Migration: Invalid parameters now fail with the validation error built from the service's 400 response, including its status and message, instead of a validation error raised locally before the request. The error type is unchanged: `ValidationError` in JavaScript, Python, and Ruby, `ValidationException` in Java and PHP, and `ErrValidation` in Go.

### Removed
- Remove the `ai.runapi.core.contract` package, including `ContractGen` and `ContractValidator`.
  Migration: Upgrade every RunAPI model artifact together with core; model artifacts released before this version fail with `NoClassDefFoundError` or `NoSuchMethodError`.
- Remove the unused name argument from `ParamSupport.list` and `ParamSupport.maps`.
  Migration: Pass only the collection; copying, null handling, and immutability are unchanged.
- Remove the `ParamSupport` validation helpers `requireNonBlank`, `requireNonBlankTrim`, `validationInput`, `requiredStrings`, and `requiredList`.
  Migration: Send parameters directly; the service validates them.


## [java/v0.8.0](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.8.0) - 2026-09-29

### Changed
- Require output_resolution for Wan 2.5 and Kling 3.0 motion control, audio for Wan 2.6 Flash edit, and duration_seconds for sound effects, add the Kling 2.6 sound-mode and Hailuo 2.3 1080p duration rules, and record server defaults for optional media fields, in generated core contract metadata.
- Generated core contract metadata accepts only duration_seconds 5 or 10 for wan-2.5-image-to-video and wan-2.5-text-to-video.

### Fixed
- Contract rule validation messages list their conditions and narrowed enum fields in field-name order and write booleans as true/false, matching the other RunAPI SDKs.

## [python/v0.9.1](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.9.1) - 2026-09-29

### Changed
- Generated core contract metadata accepts only duration_seconds 5 or 10 for wan-2.5-image-to-video and wan-2.5-text-to-video.

### Fixed
- Contract rule validation messages list their conditions and narrowed enum fields in field-name order and write booleans as true/false, matching the other RunAPI SDKs.

## [js/v0.4.4](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.4.4), [ruby/v0.5.2](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.5.2) - 2026-09-29

### Fixed
- Contract rule validation messages list their conditions and narrowed enum fields in field-name order and write booleans as true/false, matching the other RunAPI SDKs.


## [python/v0.9.0](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.9.0), [java/v0.7.0](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.7.0) - 2026-09-28

### Added
- Add typesafe/system-one and jev-latest to generated core contract metadata.
- Return usage.cost as a float USD amount on completed async Task query and webhook envelopes.

### Changed
- Add remaster_audio variation_category and updated Live delegation descriptions to generated core contract metadata.

### Removed
- Remove the public Task billing object from Task envelopes.
  Migration: Read usage.cost on completed Task envelopes. Create, processing, and failed envelopes omit usage.

## [js/v0.4.3](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.4.3), [ruby/v0.5.1](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.5.1), [go/v0.4.1](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.4.1) - 2026-09-28

### Added
- Return usage.cost as a float USD amount on completed async Task query and webhook envelopes.

### Removed
- Remove the public Task billing object from Task envelopes.
  Migration: Read usage.cost on completed Task envelopes. Create, processing, and failed envelopes omit usage.


## [java/v0.6.6](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.6.6) - 2026-09-16

### Added
- Add Suno V6 model variants to generated core SDK contract metadata.
- Add the validation contracts for the Suno persona, voice, style-expansion, timestamped-lyrics, audio-export, music-visualization, and music-from-sample capabilities.

### Changed
- Refresh generated shared contract metadata used by model SDK validation.

## [python/v0.8.3](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.8.3) - 2026-09-16

### Added
- Add Suno V6 model variants to generated core SDK contract metadata.
- Add the validation contracts for the Suno persona, voice, style-expansion, timestamped-lyrics, audio-export, music-visualization, and music-from-sample capabilities.


## [python/v0.8.2](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.8.2), [java/v0.6.5](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.6.5) - 2026-09-11

### Added
- Add GPT Image 2.5 Flare and Sunburst request contracts to shared SDK metadata.


## [java/v0.6.4](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.6.4) - 2026-09-09

### Changed
- Validate Nano Banana Pro requests with no more than eight reference images.

### Fixed
- Reject non-auto aspect ratios for Seedance 2.5 frame-guided video requests before submission.


## [python/v0.8.1](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.8.1) - 2026-09-07

### Added
- Add generated validation metadata for Gemini Omni Flash 1.1 video requests and frame controls.

## [java/v0.6.3](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.6.3) - 2026-09-07

### Added
- Add generated validation metadata for Gemini Omni Flash 1.1 video requests and frame controls.
- Include the optional full-body character reference field in generated Java contract metadata.

### Fixed
- Add optional prompt validation for Suno add samples requests.


## [python/v0.8.0](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.8.0) - 2026-09-04

### Breaking
- Refresh generated validation metadata for Image 2.0 direct edits using source_image_urls and aspect_ratio.
  Migration: Replace source_task_id and mask_indices with one to five source_image_urls and an aspect_ratio; prompt is optional.

### Added
- Add generated validation metadata for Grok Imagine Image 2.0 task requests.
- Add automatic Task polling, subscriptions, idempotency keys, opaque result locations, Retry-After handling, and content-type-aware terminal response decoding.

### Changed
- Refresh generated validation metadata for public image_url segment-map inputs and deprecated source_task_id compatibility.

### Fixed
- Restrict Topaz image upscale validation to the supported 1x, 2x, and 4x factors.

## [java/v0.6.2](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.6.2) - 2026-09-04

### Breaking
- Refresh generated validation metadata for Image 2.0 direct edits using source_image_urls and aspect_ratio.
  Migration: Replace source_task_id and mask_indices with one to five source_image_urls and an aspect_ratio; prompt is optional.

### Added
- Add generated validation metadata for Grok Imagine Image 2.0 task requests.
- Add typed Java Task polling for terminal and accepted Task Result responses, including idempotency and content-type decoding.

### Changed
- Refresh generated validation metadata for public image_url segment-map inputs and deprecated source_task_id compatibility.
- Refresh generated contract metadata for hybrid terminal and 202 Task API responses.
- Add length limits for prompt, lyrics, style, title and range limits for style_weight, weirdness_constraint, audio_weight across Suno endpoints.

### Fixed
- Restrict Topaz image upscale validation to the supported 1x, 2x, and 4x factors.

## [js/v0.4.2](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.4.2) - 2026-09-04

### Breaking
- Refresh generated validation metadata for Image 2.0 direct edits using source_image_urls and aspect_ratio.
  Migration: Replace source_task_id and mask_indices with one to five source_image_urls and an aspect_ratio; prompt is optional.

### Added
- Add automatic idempotency keys and a reusable hybrid Task lifecycle helper for terminal or accepted requests.

### Changed
- Refresh generated validation metadata for public image_url segment-map inputs and deprecated source_task_id compatibility.

## [ruby/v0.5.0](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.5.0) - 2026-09-04

### Breaking
- Refresh generated validation metadata for Image 2.0 direct edits using source_image_urls and aspect_ratio.
  Migration: Replace source_task_id and mask_indices with one to five source_image_urls and an aspect_ratio; prompt is optional.

### Added
- Add automatic Task polling, subscriptions, idempotency keys, opaque result locations, and content-type-aware response decoding.

### Changed
- Refresh generated validation metadata for public image_url segment-map inputs and deprecated source_task_id compatibility.

## [go/v0.4.0](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.4.0) - 2026-09-04

### Added
- Add response-aware hybrid Task creation, subscription, and run helpers with opaque Location, Retry-After, raw response decoding, and automatic Idempotency-Key handling.

### Changed
- Refresh generated validation metadata for public image_url segment-map inputs and deprecated source_task_id compatibility.


## [python/v0.7.1](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.7.1), [java/v0.6.1](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.6.1) - 2026-08-25

### Breaking
- Refresh generated validation metadata for Image 2.0 direct edits using source_image_urls and aspect_ratio.
  Migration: Replace source_task_id and mask_indices with one to five source_image_urls and an aspect_ratio; prompt is optional.

### Added
- Add generated validation metadata for Grok Imagine Image 2.0 task requests.

### Changed
- Refresh generated validation metadata for public image_url segment-map inputs and deprecated source_task_id compatibility.

### Fixed
- Restrict Topaz image upscale validation to the supported 1x, 2x, and 4x factors.

## [js/v0.4.1](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.4.1), [ruby/v0.4.1](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.4.1) - 2026-08-25

### Breaking
- Refresh generated validation metadata for Image 2.0 direct edits using source_image_urls and aspect_ratio.
  Migration: Replace source_task_id and mask_indices with one to five source_image_urls and an aspect_ratio; prompt is optional.

### Changed
- Refresh generated validation metadata for public image_url segment-map inputs and deprecated source_task_id compatibility.


## [python/v0.7.0](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.7.0), [java/v0.6.0](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.6.0) - 2026-08-21

### Added
- Add generated validation metadata for Grok Imagine Image 2.0 task requests.
- Accept 1080p output resolution for Seedance 2.5 video generation.
- Add shared contract metadata for Kling V3 Omni reference-image and source-video editing workflows.


## [python/v0.6.0](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.6.0) - 2026-08-18

### Added
- Publish reusable voice create, list, get, and text-to-speech input contract metadata.
- Create, list, retrieve, download, and delete persistent Files, and compose Files from multipart Uploads while preserving temporary file uploads.

## [java/v0.5.0](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.5.0) - 2026-08-18

### Added
- Publish reusable voice create, list, get, and text-to-speech input contract metadata.
- Create, list, retrieve, download, and delete persistent Files, and compose Files from multipart Uploads while preserving temporary file uploads.

### Fixed
- Reject Suno text-to-music auto_lyrics prompts longer than 3000 characters before creating a task.

## [js/v0.4.0](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.4.0), [ruby/v0.4.0](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.4.0), [go/v0.3.0](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.3.0) - 2026-08-18

### Added
- Create, list, retrieve, download, and delete persistent Files, and compose Files from multipart Uploads while preserving temporary file uploads.


## [java/v0.4.2](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.4.2) - 2026-08-14

### Fixed
- Accept enable_safety_checker for Hailuo 02 Pro image-to-video and Wan 2.7 video edit requests.


## [java/v0.4.1](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.4.1) - 2026-08-12

### Added
- Export the Seedream layer decomposition request contract for model SDK validation.
- Add shared contract constraints for Seedance 2.5 requests.

### Fixed
- Apply the shared Runway aspect_ratio and first_frame_image_url conditional rules in Java request validation.
- Use the Resource error summary while retaining field validation details, Structured Errors, and terminal Task failures.
- Reject enable_safety_checker for Hailuo 02 Pro image-to-video and Wan 2.7 video edit requests.

## [js/v0.3.5](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.3.5), [ruby/v0.3.5](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.3.5), [go/v0.2.20](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.20) - 2026-08-12

### Fixed
- Use the Resource error summary while retaining field validation details, Structured Errors, and terminal Task failures.

## [python/v0.5.1](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.5.1) - 2026-08-12

### Added
- Export the Seedream layer decomposition request contract for model SDK validation.
- Add shared contract constraints for Seedance 2.5 requests.

### Fixed
- Use the Resource error summary while retaining field validation details, Structured Errors, and terminal Task failures.


## [python/v0.5.0](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.5.0) - 2026-08-10

### Added
- Add shared contract constraints for Suno music inspiration requests.

### Changed
- Update generated Seedream 5 Lite output quality constraints.

## [java/v0.4.0](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.4.0) - 2026-08-10

### Breaking
- Reject OmniHuman audio-to-video prompts over 300 characters before sending the request.
  Migration: Upgrade the Java package and shorten OmniHuman audio-to-video prompts to 300 characters or fewer.

### Added
- Add shared contract constraints for Suno music inspiration requests.

### Changed
- Update generated Seedream 5 Lite output quality constraints.

## [js/v0.3.4](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.3.4), [ruby/v0.3.4](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.3.4) - 2026-08-10

### Changed
- Update generated Seedream 5 Lite output quality constraints.


## [java/v0.3.0](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.3.0) - 2026-08-07

### Added
- Validate the optional multi_shots field for supported WAN 2.6 video requests.
- Preserve repeated multipart form fields used by audio transcription requests.
- Add generated MiniMax H3 input contract metadata.
- Add shared request validation metadata for Qwen 3 image endpoints.
- Add Fish Audio s2.1-pro and MP3 or WAV output constraints to shared contract metadata.

### Changed
- Update generated Grok Imagine Preview resolution and reference image constraints.

### Fixed
- Validate the 10 to 360 second custom duration range and reject controls that the selected vocal mode or model cannot honor.

## [ruby/v0.3.3](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.3.3) - 2026-08-07

### Added
- Preserve repeated multipart form fields used by audio transcription requests.
- Add Fish Audio s2.1-pro and MP3 or WAV output constraints to shared contract metadata.

### Changed
- Update generated Grok Imagine Preview resolution and reference image constraints.

## [go/v0.2.19](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.19) - 2026-08-07

### Added
- Preserve repeated multipart form fields used by audio transcription requests.
- Add Fish Audio s2.1-pro and MP3 or WAV output constraints to shared contract metadata.

## [python/v0.4.0](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.4.0) - 2026-08-07

### Added
- Preserve repeated multipart form fields used by audio transcription requests.
- Add generated MiniMax H3 input contract metadata.
- Add shared request validation metadata for Qwen 3 image endpoints.
- Add Fish Audio s2.1-pro and MP3 or WAV output constraints to shared contract metadata.

### Changed
- Update generated Grok Imagine Preview resolution and reference image constraints.

## [js/v0.3.3](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.3.3) - 2026-08-07

### Added
- Add Fish Audio s2.1-pro and MP3 or WAV output constraints to shared contract metadata.

### Changed
- Update generated Grok Imagine Preview resolution and reference image constraints.


## [python/v0.3.6](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.3.6), [java/v0.2.12](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.12) - 2026-08-06

### Added
- Register the stitching, remastering, and sampling actions in shared contract metadata.

### Fixed
- Validate the optional PixVerse enable_audio field for text-to-video and image-to-video requests.

## [js/v0.3.2](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.3.2) - 2026-08-06

### Fixed
- Allow token Price Schedules to omit the flat unit price field.
- Validate the optional PixVerse enable_audio field for text-to-video and image-to-video requests.

## [ruby/v0.3.2](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.3.2), [go/v0.2.18](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.18) - 2026-08-06

### Fixed
- Validate the optional PixVerse enable_audio field for text-to-video and image-to-video requests.


## [python/v0.3.5](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.3.5), [java/v0.2.11](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.11) - 2026-08-04

### Added
- Register the five PixVerse V6 video actions in shared contract metadata.


## [python/v0.3.4](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.3.4), [java/v0.2.10](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.10) - 2026-07-31

### Added
- Expose generic cache-write prices separately from TTL-specific cache-write prices.

### Removed
- Remove seedance-v1-lite from shared Seedance contract metadata.
  Migration: Use seedance-v1-pro or another supported Seedance model.

## [js/v0.3.1](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.3.1), [ruby/v0.3.1](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.3.1), [go/v0.2.17](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.17) - 2026-07-31

### Added
- Expose generic cache-write prices separately from TTL-specific cache-write prices.


## [python/v0.3.3](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.3.3), [java/v0.2.9](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.9) - 2026-07-29

### Removed
- Remove seedance-v1-lite from shared Seedance contract metadata.
  Migration: Use seedance-v1-pro or another supported Seedance model.


## [python/v0.3.2](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.3.2) - 2026-07-28

### Changed
- Describe and validate the documented Gemini Omni, Grok Imagine, and Topaz request fields.

### Fixed
- Carry supported Wan Flash image-to-video duration values in generated contract metadata; request defaults remain API-applied.

## [java/v0.2.8](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.8) - 2026-07-28

### Changed
- Describe and validate the documented Gemini Omni, Grok Imagine, and Topaz request fields.

### Fixed
- Validate required audio and music request fields before sending requests.
- Carry supported Wan Flash image-to-video duration values in generated contract metadata; request defaults remain API-applied.


## [java/v0.2.7](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.7) - 2026-07-28

### Added
- Expose live Price Schedule, Price Quote, and typed Task Billing Facts through every Provider Client.
- Add generated contract metadata required by Kling O1 reference-media validation.
- Expose whether an async create response reused an idempotent task.

### Changed
- Support generated Flux 2 Max request validation metadata used by Flux 2 SDK packages.

## [go/v0.2.16](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.16) - 2026-07-28

### Added
- Add public Pricing resources and persisted task billing facts.
- Expose whether an async create response reused an idempotent task.

## [js/v0.3.0](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.3.0), [ruby/v0.3.0](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.3.0) - 2026-07-28

### Added
- Add the universal Pricing Resource and typed Task Billing Facts to JavaScript and Ruby core SDKs.

## [python/v0.3.1](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.3.1) - 2026-07-28

### Added
- Add generated contract metadata required by Kling O1 reference-media validation.

### Changed
- Support generated Flux 2 Max request validation metadata used by Flux 2 SDK packages.


## [python/v0.3.0](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.3.0) - 2026-07-24

### Added
- Add shared Files, Account, and Pricing resources plus typed Task Billing Facts to every Python Provider Client.

## [ruby/v0.2.16](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.16) - 2026-07-24

### Added
- Add Client#close to release SDK-owned HTTP connections.

### Fixed
- Allow Ruby applications to keep connection_pool 3.x while retaining compatibility with connection_pool 2.x.


## [python/v0.2.5](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.2.5), [java/v0.2.6](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.6) - 2026-07-23

### Added
- Add generated Python and Java contract metadata required by Kling 2.6 motion-control validation.


## [java/v0.2.5](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.5) - 2026-07-23

### Added
- Add Kling V3 Omni text-to-video and image-to-video constraints to shared contract metadata.
- Add generated validation metadata for seven additional Producer FUZZ music generation versions.
- Add generated contract metadata required by the Kling video continuation resource.

### Fixed
- Restore the generated method boundary required for the Java core contract metadata to compile.
- Keep generated Java contract metadata aligned with the current aggregate API contract.
- Restore valid generated method partitioning after concurrent catalog merges.

## [js/v0.2.15](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.2.15), [ruby/v0.2.15](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.15) - 2026-07-23

### Added
- Add Kling V3 Omni text-to-video and image-to-video constraints to shared contract metadata.
- Add generated contract metadata required by the Kling video continuation resource.

## [python/v0.2.4](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.2.4) - 2026-07-23

### Added
- Add Kling V3 Omni text-to-video and image-to-video constraints to shared contract metadata.
- Add generated validation metadata for seven additional Producer FUZZ music generation versions.
- Add generated contract metadata required by the Kling video continuation resource.


## [python/v0.2.3](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.2.3) - 2026-07-22

### Added
- Add Kling 2.6 text-to-video and image-to-video constraints to shared contract metadata.
- Add generated validation metadata for Midjourney first-video extension requests.
- Add generated validation metadata for Flux text-to-image and remix-image requests.
- Publish Veo 3.1 Lite model and input constraints in aggregate contract metadata.
- Add shared request validation metadata for Qwen Image generation, remix, and edit endpoints.

## [java/v0.2.4](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.4) - 2026-07-22

### Added
- Add Kling 2.6 text-to-video and image-to-video constraints to shared contract metadata.
- Add generated validation metadata for Midjourney first-video extension requests.
- Add generated validation metadata for Flux text-to-image and remix-image requests.
- Publish Veo 3.1 Lite model and input constraints in aggregate contract metadata.
- Add shared request validation metadata for Qwen Image generation, remix, and edit endpoints.

### Changed
- Maintenance release with no public API changes; refresh generated Java contract source partitioning.

## [go/v0.2.15](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.15) - 2026-07-22

### Fixed
- Apply generated numeric conditional rules consistently in Go request validation.


## [java/v0.2.3](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.3) - 2026-07-21

### Added
- Add the optional Fish Audio references field to shared Java contract metadata.
- Add generated validation metadata for lyrics generation and lyric blending requests.

### Changed
- Publish Seedance 1.5 Pro and V1 Pro Fast seed constraints in aggregate contract metadata.

## [python/v0.2.2](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.2.2) - 2026-07-21

### Added
- Add generated validation metadata for lyrics generation and lyric blending requests.


## [js/v0.2.14](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.2.14), [ruby/v0.2.14](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.14), [go/v0.2.14](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.14) - 2026-07-20

### Changed
- Validate array types and generated minimum and maximum item counts before sending requests.

## [python/v0.2.1](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.2.1), [java/v0.2.2](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.2) - 2026-07-20

### Added
- Publish shared Python and Java SDK contract metadata for the Producer text-to-music request schema.

### Changed
- Validate array types and generated minimum and maximum item counts before sending requests.


## [java/v0.2.1](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.1) - 2026-07-20

### Fixed
- Publish model-specific contract rules that reject `seed` for Wan 2.6 video requests.


## [python/v0.2.0](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.2.0) - 2026-07-20

### Added
- Add shared contract metadata for OpenAI TTS and Fish Audio clients.
- Add model-specific contract validation metadata for Gemini Omni Flash Preview text-to-video requests.
- Publish Gemini TTS model and input contract metadata for Provider Clients.
- Publish Seedream 5 Pro model and input contract metadata.

### Changed
- Publish shared Python and Java contract metadata for the Midjourney prompt shortening request schema.
- Publish Seedream 5-Lite output format contract metadata.
- Publish advanced stem separation mode, stem values, and conditional validation metadata.

### Fixed
- Preserve API-provided error codes, leave missing codes unset, and use SDK exception types for local failures.
- Recognize continuation request failures across HTTP 400, 409, 422, 429, and 503 responses.

## [java/v0.2.0](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.2.0) - 2026-07-20

### Breaking
- Replace Grok Imagine image-to-video `source_image_urls` contract metadata with scalar `source_image_url`.
  Migration: Validate and send the source image through `source_image_url`.

### Added
- Add shared contract metadata for OpenAI TTS and Fish Audio clients.
- Add OpenAI TTS and Fish Audio modules to the RunAPI BOM.
- Add model-specific contract validation metadata for Gemini Omni Flash Preview text-to-video requests.
- Publish Gemini TTS model and input contract metadata for Provider Clients.
- Publish Seedream 5 Pro model and input contract metadata.

### Changed
- Publish shared Python and Java contract metadata for the Midjourney prompt shortening request schema.
- Publish Seedream 5-Lite output format contract metadata.
- Publish advanced stem separation mode, stem values, and conditional validation metadata.

### Fixed
- Preserve API-provided error codes, leave missing codes unset, and use SDK exception types for local failures.
- Recognize continuation request failures across HTTP 400, 409, 422, 429, and 503 responses.

## [go/v0.2.13](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.13) - 2026-07-20

### Fixed
- Classify HTTP 413 responses as validation errors with a stable default message.
- Preserve API-provided error codes, leave missing codes unset, and use SDK exception types for local failures.
- Recognize continuation request failures across HTTP 400, 409, 422, 429, and 503 responses.

## [js/v0.2.13](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.2.13), [ruby/v0.2.13](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.13) - 2026-07-20

### Fixed
- Preserve API-provided error codes, leave missing codes unset, and use SDK exception types for local failures.
- Recognize continuation request failures across HTTP 400, 409, 422, 429, and 503 responses.


## [python/v0.1.6](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.1.6), [java/v0.1.7](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.1.7) - 2026-07-17

### Changed
- Publish shared Python and Java SDK contract metadata for Grok Imagine Video 1.5 Fast.

## [js/v0.2.12](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.2.12), [ruby/v0.2.12](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.12), [go/v0.2.12](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.12), [python/v0.1.5](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.1.5), [java/v0.1.6](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.1.6) - 2026-07-17

### Changed
- Add Midjourney request contract metadata across the JavaScript, Ruby, Go, Python, and Java SDKs.

## [js/v0.2.11](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.2.11), [ruby/v0.2.11](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.11), [go/v0.2.11](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.11), [python/v0.1.4](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.1.4), [java/v0.1.5](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.1.5) - 2026-07-16

### Changed
- Add Kling V3 Turbo text-to-video and image-to-video contract metadata to the Python and Java core SDKs.
- Include generated validation rules for the new Kling V3 Turbo variants.
- Publish shared SDK contract validation updates for rule ordering, functional action fallbacks, and stricter integer and length constraints.

## [js/v0.2.10](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.2.10), [ruby/v0.2.10](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.10), [go/v0.2.10](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.10), [python/v0.1.3](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.1.3), [java/v0.1.4](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.1.4) - 2026-07-08

### Changed
- Refresh shared SDK contract validation for updated model constraints.

## [js/v0.2.9](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.2.9), [ruby/v0.2.9](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.9), [go/v0.2.9](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.9), [python/v0.1.2](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.1.2), [java/v0.1.3](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.1.3) - 2026-07-07

### Changed
- Refresh RunAPI contract metadata for Nano Banana 2 Lite.
- Publish js/v0.2.9, ruby/v0.2.9, go/v0.2.9, python/v0.1.2, and java/v0.1.3.

## [js/v0.2.7](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.2.7), [js/v0.2.8](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.2.8), [ruby/v0.2.7](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.7), [ruby/v0.2.8](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.8), [go/v0.2.7](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.7), [go/v0.2.8](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.8), [python/v0.1.1](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.1.1), [java/v0.1.2](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.1.2) - 2026-07-02

### Changed
- Request validation is now generated from the RunAPI request contract, keeping client-side checks in sync with the API surface.

## [java/v0.1.1](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.1.1) - 2026-06-25

### Fixed
- Fixed Java retry handling for Retry-After response headers.
- Fixed Java contract validation for action-level conditional rules.
- Refreshed Java SDK metadata for v0.1.1.

## [java/v0.1.0](https://github.com/runapi-ai/core-sdk/releases/tag/java%2Fv0.1.0) - 2026-06-24

### Added
- Publish `ai.runapi:runapi-core` and `ai.runapi:runapi-bom` for Java SDK consumers.
- Include Java 8-compatible bytecode, sources, and Javadocs.

## [js/v0.2.6](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.2.6), [ruby/v0.2.6](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.6), [go/v0.2.6](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.6), [python/v0.1.0](https://github.com/runapi-ai/core-sdk/releases/tag/python%2Fv0.1.0) - 2026-06-18

### Highlights
- Per-method documentation across all resources (godoc, JSDoc, YARD)
- File upload and account available as universal client resources

## [js/v0.2.5](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.2.5), [ruby/v0.2.5](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.5), [go/v0.2.5](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.5) - 2026-06-01

### Changed
- Align SDK with upstream Input Contract and public API vocabulary changes
- Update endpoint definitions and field constraints

## [js/v0.2.4](https://github.com/runapi-ai/core-sdk/releases/tag/js%2Fv0.2.4), [ruby/v0.2.4](https://github.com/runapi-ai/core-sdk/releases/tag/ruby%2Fv0.2.4), [go/v0.2.4](https://github.com/runapi-ai/core-sdk/releases/tag/go%2Fv0.2.4) - 2026-05-22

### Changed
- Publish JavaScript, Ruby, and Go core SDK artifacts with per-language GitHub release tags.
- Refresh public README metadata and package metadata.

## [v0.2.3](https://github.com/runapi-ai/core-sdk/releases/tag/v0.2.3) - 2026-05-22

### Changed
- Publish core-sdk v0.2.3 with refreshed README header, package metadata, and current SDK source.

## [v0.2.2](https://github.com/runapi-ai/core-sdk/releases/tag/v0.2.2) - 2026-05-22

### Changed
- Publish core-sdk v0.2.2 with refreshed README header, package metadata, and current SDK source.

## [v0.2.1](https://github.com/runapi-ai/core-sdk/releases/tag/v0.2.1) - 2026-05-19

Initial release.
