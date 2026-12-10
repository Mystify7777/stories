# Chapter 14: The Button That Was There but Could Not Be Seen

A password-recovery flow can be implemented correctly at the API layer and still be unusable. CyberShield's forgot-password page had a button for requesting the reset token, but its styling made the control effectively invisible against the page background. The result was a particularly unhelpful debugging experience: the recovery path appeared to have no way to request the email, even though the handler and endpoint were present.

The repository history confirms the root cause. On July 17, 2026, commit [09822ca](https://github.com/Mystify7777/CyberShield/commit/09822cabab7111e1f24f6e9bf704f6f83a66151b), titled “Fix: Updated invisible button in forgot password to display properly,” changed the request button's class from `btn w-full mb-3` to `btn btn-primary w-full mb-3`. The missing `btn-primary` class meant the button did not receive the intended visible primary styling.

This was not a missing password-reset endpoint, a broken email provider, or an OTP-generation failure. It was a presentation defect that concealed an existing action. The page already had a `requestToken` handler that validated the email and posted to `/auth/forgot-password`; the reset form separately accepted the emailed token and new password.

## Why this bug took longer to find than it should have

The symptom was misleading. When an action is visually indistinguishable from its background, a user naturally concludes that the action is absent. Debugging then drifts toward the backend or email delivery even though the failure is in a one-line CSS class.

The lesson is not merely “check button colors.” A critical account-recovery action should be verified as a complete user journey:

1. The action is visible and has sufficient contrast.
2. It is keyboard reachable and has a meaningful accessible name.
3. It invokes the expected request when activated.
4. Loading and disabled states remain distinguishable.
5. Success and failure feedback explain what happened.
6. The user can complete the reset using the delivered token.

A route test can prove that `POST /auth/forgot-password` behaves correctly. It cannot prove that a person can discover the button that calls it.

## What changed

The fix was deliberately small: restore the shared primary-button class. It did not require a backend change. The commit is useful evidence because it records both the observed symptom (“invisible button”) and the exact source-level correction.

**Engineering lesson:** functionality includes discoverability. A control that exists in the DOM but cannot be perceived is not meaningfully available to the user.

**Sources:** [Fix commit 09822ca](https://github.com/Mystify7777/CyberShield/commit/09822cabab7111e1f24f6e9bf704f6f83a66151b), [ForgotPassword.jsx](https://github.com/Mystify7777/CyberShield/blob/main/client/src/pages/auth/ForgotPassword.jsx), [initial password-recovery implementation](https://github.com/Mystify7777/CyberShield/commit/e37e1b3091bf69f874c4f018e6d2ed6321535058).
