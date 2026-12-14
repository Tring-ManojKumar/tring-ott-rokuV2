# T-008 and T-013: retry rules and status

This is a source-level status of the current working tree, including
uncommitted changes. It is not evidence of Roku device or visual acceptance.

## Current behavior

- `RequestStateController` observes a Task or ViewModel's request state and
  presents `ErrorStatePanel` for error, offline, and empty states. It emits
  `retryRequested`; it does not retain or execute the failed action.
- Home retries its playlist request; MenuDestination retries its playlist URL;
  Network Check reruns its connectivity request. Each screen owns its handler.
- `RootScene` hosts a separate `ErrorStatePanel` for startup failures. Its
  retry handler selects configuration or Home configuration and continues the
  startup flow. It is not a general retry mechanism for arbitrary screens.
- Detail and Player routes are not registered. No Player retry or playback
  recovery is implemented by the shared panel.

## Contract for future screens

These are integration requirements for future work, not claims that all
screens currently satisfy them.

1. Attach a `RequestStateController` to a Task or ViewModel exposing
   `requestState`, `errorMessage`, and `errorResult`. Observe
   `retryRequested` in the owning screen. The event signals a request; it
   does not itself rerun a Task or navigate.
2. Keep the failed operation and the parameters needed to repeat it in the
   flow that owns them. On Retry, rerun that operation using the same context,
   honoring its retryable flag. For an operation spanning screens, the
   navigation or flow owner must explicitly retain and restore that context;
   the root startup error panel does not do so.
3. Show loading while a retry is in progress, prevent duplicate submissions,
   and handle Task stop/run lifecycle as needed. On another failure, expose the
   error and applicable actions again; empty results are not errors. Provide
   an appropriate Back or exit path and restore meaningful focus for the
   screen's state.
4. On success, perform the original intended next action only if it is still
   relevant. Ignore or cancel stale results after Back, navigation, a newer
   request, or cleanup. Do not treat restored network connectivity alone as
   proof that the operation succeeded.
5. For a future Player, retain the content identifier, intended playback
   action, and applicable resume position and play/pause state. Retry the
   failed playback preparation or request. Only after it succeeds should the
   owning flow start or resume playback as appropriate; do not turn an
   already-paused session into playing merely because a retry succeeded.
   The exact player and entitlement behavior must be implemented with those
   future flows.

Use the existing Home `onRetryRequested` handler as an example of event
wiring. Player recovery requires additional operation-specific logic; copying
that handler alone will not implement playback.

## Ticket status and verification

**T-008 - shared UX rules: Partial.** The shared request-state presentation
and per-screen retry handlers exist, but loading, Back, focus, and retry
transitions are not uniformly enforced. Search and Favorites do not have
dedicated flows, and Detail and Player are absent. Apply and verify these
rules as those flows are implemented, including their return paths.

**T-013 - error visual and retry: Partial.** The current root-level
`ErrorStatePanel` provides startup error presentation and retry for
configuration and Home configuration; it is not a dedicated `ErrorScreen`
component and does not automatically retry in-app Player actions. Confirm
the approved design and intended failure destinations, and verify the
startup and in-app paths on device.

For both tickets, test initial and repeated failure, offline recovery,
non-retryable errors, empty results, loading, Back during retry, stale
responses, and focus after success and failure. When Player exists, verify
the original content, position, and play/pause intent after recovery and
after leaving the flow. Record the build, market, Roku model/OS, resolution,
expected and observed results, and visual evidence on HD and FHD devices.
