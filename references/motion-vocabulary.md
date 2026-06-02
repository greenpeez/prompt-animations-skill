# Motion Vocabulary Reference

Use these terms to turn rough motion language into precise animation prompts.
Primary source: https://animations.dev/vocabulary

## Animations.dev Vocabulary Categories

Use these names when they clarify the user's intent:

- **Entrances & Exits**: fade in/out, slide in, scale in, pop in, reveal, enter/exit.
- **Sequencing & Timing**: keyframes, interpolation/tween, stagger, orchestration, delay, duration, fill mode, stepped animation.
- **Movement & Transforms**: translate, scale, rotate, skew, 3D tilt/flip, perspective, transform origin, origin-aware animation.
- **Transitions Between States**: crossfade, continuity transition, morph, shared element transition, layout animation, accordion/collapse, direction-aware transition.
- **Scroll**: scroll reveal, scroll-driven animation, parallax, page transition, view transition.
- **Feedback & Interaction**: hover effect, press/tap feedback, drag/swipe/gesture-driven motion, loading/skeleton states.

## Triggers

- **Page-load animation**: plays once when the page or section loads.
- **Idle loop**: quiet repeating motion after the main animation settles.
- **Hover/focus animation**: local interaction state for cards, buttons, or controls.
- **Timed sequence**: autonomous sequence with defined duration.
- **Scroll-scrubbed animation**: animation progress is mapped to scroll progress.
- **Pinned scroll section**: section stays fixed while scroll advances the animation.
- **Reversible scroll state**: scrolling backward reverses the same animation state.

## Timeline

- **Keyframe**: important visual state in the animation.
- **Beat**: story step inside a sequence.
- **Hold**: deliberate pause where objects stay stable.
- **Settle**: final movement into rest.
- **Stagger**: related objects start with offsets.
- **Overlap**: one motion begins before another finishes.
- **Loop boundary**: point where repeated motion restarts.

## Motion Quality

- **Cadence**: perceived rhythm of the sequence.
- **Easing**: acceleration/deceleration curve.
- **Ease-out**: fast start, slow finish.
- **Ease-in-out**: slow start and finish, smoother middle.
- **Linear**: constant speed; useful for scrubbed scroll but often cold for autonomous motion.
- **Damping**: controlled settling without bounce.
- **Low-amplitude motion**: small movement range, usually more premium.
- **Object permanence**: objects remain understandable as they move or transform.

## Spatial Language

- **Path**: route an object follows.
- **Arc**: curved path.
- **Rail**: straight guided path.
- **Layering**: objects pass in front/behind each other.
- **Occlusion**: one object partly hides another.
- **Parallax**: layers move at different speeds.
- **Viewport-as-window**: objects enter and exit a small canvas to imply a larger world.

## Transformation

- **Morph**: one shape becomes another.
- **Split**: one object separates into multiple objects.
- **Merge**: multiple objects combine into one object.
- **Compress**: object subtly squeezes to imply processing.
- **Resolve**: unordered elements become organized.
- **Accumulate**: repeated objects build into a pile, stack, or balance.
- **Emit**: one object produces another visible output.

## Implementation Terms

- **Rive state machine**: interactive animation controlled by inputs.
- **Lottie timeline**: frame-based animation, good for linear sequences.
- **SVG/CSS animation**: code-native vector motion.
- **Canvas runtime**: drawn scene updated per frame.
- **Reduced motion**: alternate simplified state for motion-sensitive users.

## Acceptance Checks

- Animation communicates the intended metaphor without labels.
- Objects remain recognizable at target sizes.
- Scroll-scrubbed scenes are reversible.
- Pinned sections hold until the timeline completes.
- Idle loops are slow and unobtrusive.
- No unintended jitter, bounce, clipping, or layout shift.
