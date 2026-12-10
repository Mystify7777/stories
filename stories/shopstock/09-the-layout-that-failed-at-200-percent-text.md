# Chapter 9: The Layout That Failed at 200 Percent Text

A mobile action bar can look correct at ordinary text size and still make the application unusable for someone who enlarges text. ShopStock's Product Detail redesign exposed that problem during real browser testing.

The original design kept the stock-action bar fixed at the bottom of the mobile viewport. At a narrow 320-pixel width, short viewport height, and 200% text enlargement, the fixed navigation, action bar, and undo toast could consume roughly 404 pixels of a 760-pixel viewport. The remaining content area was too small, and controls began to compete with the user's ability to read and edit.

The important correction was not another spacing tweak. The fixed behavior itself became conditional.

## Measure the chrome, do not guess its height

The redesign introduced measured CSS variables for the bottom navigation and stock-action bar. Toast position, page bottom padding, and scroll padding derive from the measured heights. This replaced hard-coded assumptions with a layout contract.

The stacking order is explicit: bottom navigation, stock-action bar, then undo toast. The toast remains above the action bar, and page content reserves space based on actual measured chrome.

## Accessibility changed the layout rule

The stock-action bar remains fixed only when the viewport has sufficient height. At short heights or enlarged text, it falls back into normal document flow. When a form field is focused, the bar can temporarily move out of the fixed layout so it does not cover the field under virtual-keyboard-like conditions.

This is a deliberate exception to the visual design. Keeping the bar fixed at all costs would preserve the mockup while hiding content from the person using the application. The layout adapts instead.

## Browser testing found failures unit tests could not

The recorded R6 work fixed several concrete browser issues:

- a save tap could miss because re-fixing the bar on blur caused a layout shift;
- typing state could become stale when a focused field disappeared without a focusout event;
- the action bar reserved an incorrect width at 320 pixels;
- Remove Stock clipped at 200% text;
- fixed chrome consumed too much viewport height at 200%.

The text-enlargement test was strengthened to use Chromium's default font-size setting rather than a weak root-font-size approximation. The verification matrix included narrow mobile, tablet, desktop, enlarged text, and landscape dimensions.

The project notes report 2,276 frontend tests passing at the R6 checkpoint, with build and diff checks clean. They also explicitly state that real iOS Safari, Android devices, virtual keyboards, and screen readers were not available in that verification pass.

## The lesson

Responsive behavior is not proven by a screenshot at one viewport. Fixed UI must be tested under the conditions that change its actual footprint: enlarged text, short height, focus, keyboard appearance, and content length.

The correct result may be a conditional layout rather than a universal fixed component.

## Evidence trail

- [R6 Product Detail redesign commit](https://github.com/Mystify7777/shopstock/commit/4f065939601c0e0774b53082239144ccf13337fb)
- [Phase 7 R6 design and browser findings](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md)
- [Source repository at the reviewed revision](https://github.com/Mystify7777/shopstock/tree/6b271e1f40016d42eaa7e208b5c076e4a040f1c7)

## Verification boundary

The documented browser checks are recorded project results, not tests rerun for this book. They also do not substitute for real-device, screen-reader, or platform-specific virtual-keyboard testing.
