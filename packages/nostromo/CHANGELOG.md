# @jarllyng/nostromo

## 3.16.4

### Patch Changes

- ae02282: Raise the minimum versions of the runtime dependencies to the releases the
  library is now tested against: `recharts` 3.11.3, `react-resizable-panels`
  4.27.2, `tailwind-merge` 3.7.3, and the Radix packages to their current patch
  releases (for example `@radix-ui/react-dialog` 1.3.4 and
  `@radix-ui/react-select` 2.4.4).

  Every range is a caret range, so a fresh install may already resolve to these
  releases. The floors now guarantee them, and the unit, smoke and browser suites
  ran against exactly these versions.

  The charts get recharts 3.11, which adds themes and patterns, a `data` prop on
  `Bar`, and a long list of fixes, among them tooltips that stay visible after a
  touch tap and arrow keys with Alt, Ctrl or Meta left to the browser. Recharts
  itself grew in this release, so `Charts` is about 13 kB larger in a bundle,
  minified and brotlied.

  For `Resizable`, panels can snap to sizes you choose, with `snapSizes` on a
  panel and `snapBehavior` on the group, and a separator behind an open popover
  can no longer be dragged. Panel sizes are now written as fractional `flex-grow`
  values, about 0.4 where it used to be 40, which matters only if you read or
  override that style yourself. `Resizable` is also somewhat larger in a bundle.

  From the Radix releases: tapping the overlay of a modal `Dialog` reliably closes
  it on iOS Safari, `Dialog.Title` and `Dialog.Description` keep their ARIA
  references when you give them an `id`, collision-flipped submenus of a
  `DropdownMenu` no longer close before a click lands in React 19, and nested
  `ContextMenu` triggers no longer all open on one long press.

## 3.16.3

### Patch Changes

- 2867e4e: Raise the minimum versions of the runtime dependencies to the releases the
  library is now tested against: the Radix packages to their current releases (for
  example `@radix-ui/react-dialog` 1.3.1 and `@radix-ui/react-select` 2.4.1), and
  `react-resizable-panels` to 4.19.1.

  If you installed recently you may already have them. Every range is a caret
  range, so a fresh install resolves to these releases. The floors now guarantee
  them, and the unit, smoke and browser suites ran against exactly these versions.

  The changes you may notice come from upstream. A non-modal `Popover` inside a
  modal `Dialog` is now usable, where the dialog's focus trap used to take focus
  back from it. `Select` no longer runs its own selection logic for a disabled
  `SelectItem`, and setting its value from code inside a `<form>` no longer fires a
  click on ancestor elements. `PopoverTrigger` no longer sets `aria-controls` while
  the popover is closed. Optional props accept an explicit `undefined`, which
  matters if you compile with `exactOptionalPropertyTypes`.

  For `Resizable`, a drag interrupted by switching windows now ends and keeps the
  layout instead of staying active. Separators follow the pointer under CSS `zoom`
  or a scale transform. When a small window forces a panel down to its minimum
  size, the layout you asked for comes back once there is room again. The newer
  `react-resizable-panels` also brings more code with it, so `Resizable` is somewhat
  larger in a bundle.

## 3.16.2

### Patch Changes

- 2e3bb4c: Calendar: when the selected date is disabled, focus now opens on a day in the
  month on screen.

  It fell back to today wherever today was. With a disabled selection in one month
  and today in another, focus went to a day that was not rendered, and the grid had
  no tab stop, so a keyboard user could not reach any date. When today was one of
  the next month's days shown at the edge of the grid, focus went there instead.

  The order is unchanged otherwise: the selected date, then today, then the first
  enabled day of the month on screen. Today is simply skipped when it is not in that
  month.

## 3.16.1

### Patch Changes

- eec97fd: Raise the minimum versions of two runtime dependencies to releases the library
  is tested against: `react-resizable-panels` to 4.13.3 and `tailwind-merge` to
  3.7.0.

  If you installed recently you may already have both. The old ranges were
  `^4.12.4` and `^3.6.0`, which resolve to these releases on a fresh install. The
  floor now guarantees them, and the test suites, including the browser tests for
  dragging, keyboard resizing, minimum sizes and the inline-height behaviour, ran
  against exactly these versions rather than the ones they replace.

  One change you may notice comes from `react-resizable-panels` 4.13.2: a
  `ResizableHandle` no longer keeps focus after it is dragged with a pointer.
  Keyboard resizing is unchanged, including the focus ring. The same range also
  fixes panels mapping to the wrong constraints after their keys are reordered,
  and restores a group's default layout when it starts hidden.

  `tailwind-merge` 3.7.0 is a set of fixes to how some classes are grouped when
  they conflict. None of the affected classes appear in this library's own
  components, and `cn()` uses the default configuration, so what the components
  render is unchanged. Your own `className` overrides go through the same `cn()`
  and get the fixes, for example `px-*` now correctly overriding `ps-*`.

## 3.16.0

### Minor Changes

- 1c434e0: Pricing: a real switch, working links, and honest yearly prices.

  The billing toggle was an empty `<button>`: no accessible name, no state, and
  `type` defaulting to `submit`, so it posted any form it sat inside. It was also
  rendered inside the header block, which meant it vanished unless you passed a
  `title` or a `subtitle`. It is now a `role="switch"` with `aria-checked`, a
  `billingToggleLabel` for its name, `type="button"`, and a place of its own that
  depends on `onToggleBilling` rather than on headings.

  `PricingPlan.cta.href` was declared and then ignored: every plan rendered a
  button, so "Get Started" went nowhere without JavaScript, and could not be
  opened in a new tab. A plan with an `href` now renders an anchor; one with only
  an `onClick` renders a `type="button"` button; one with both navigates and calls
  the handler.

  Yearly prices were picked with `showYearly && plan.price.yearly`, a truthiness
  test. A plan priced at `yearly: 0` fell through to its monthly figure and
  labelled it `/year`, and so did a plan with no yearly price at all. The check is
  now on `undefined`, and a plan without a yearly price keeps its own period.

  The "(Save 20%)" beside the toggle was hardcoded, unrelated to the prices on the
  page and wrong for most of them. It is now computed from the plans: the best
  saving, exact when they agree and "up to" when they differ, nothing at all when
  there is nothing to save. `showYearlyDiscount={false}` removes it and
  `yearlyDiscountLabel` rewords it.

  Closes #245, #246, #247.

### Patch Changes

- 13cbfb9: Gallery: the lightbox is a real modal now, not one that said so.

  It carried `aria-modal="true"` and implemented none of it (#244). Opening it left
  focus on the gallery item behind the overlay, so `document.activeElement` was
  still "View image 1"; Escape and the arrow keys were bound to the overlay, which
  never had focus, so pressing Escape did nothing; and everything behind the overlay
  stayed reachable by Tab.

  It is a Radix Dialog now, which brings initial focus, focus containment, Escape,
  scroll locking and aria-hiding the rest of the page in one piece. Hand-rolling
  those is how the original came to claim all of them and do none.

  Focus returns to the gallery item that opened the lightbox. That part is explicit
  rather than left to the primitive: Radix restores focus to whatever was focused
  when the dialog mounted, and in this tree it came back to `document.body` instead,
  measured rather than assumed.

  The dialog is also named per instance, from the image's `title` falling back to
  its `alt`. It used to point at a fixed `lightbox-title` id, which collided as soon
  as a page had two galleries.

## 3.15.1

### Patch Changes

- 7a57fb7: Button: `disabled` and `loading` now actually disable an `asChild` link.

  `disabled` is a form-control attribute, and `asChild` usually renders an anchor,
  which ignores it. So this navigated, ran the caller's `onClick` and ran the
  anchor's own `onClick`, while `aria-disabled` announced a disabled state that
  nothing implemented (#243):

      <Button asChild disabled onClick={parentHandler}>
        <a href="/checkout" onClick={childHandler}>Continue</a>
      </Button>

  Clicks and the Enter and Space keys are now cancelled in the capture phase, so
  neither handler runs and the navigation does not happen. The phase matters:
  measured rather than assumed, Radix Slot merges its props with the child's by
  running the child's handler first and does not check `defaultPrevented`, so the
  order is child capture, parent capture, child onClick, parent onClick. A bubble
  handler would have arrived after both onClicks had already fired.

  Two smaller things came with it. The meaningless `disabled=""` no longer goes onto
  elements that cannot use it, while a slotted `<button>` still gets the real
  attribute. And the disabled styling is keyed on `aria-disabled` as well as
  `:disabled`, which never matches an anchor, so a disabled link now looks disabled.

  It stays focusable on purpose. A disabled control removed from the tab order
  cannot be found by someone navigating by keyboard, so the aria-disabled convention
  keeps it reachable and blocks the activation instead.

  One documented limit: a capture handler on the child element itself runs before
  the guard. Regular handlers on either side are blocked.

## 3.15.0

### Minor Changes

- 39b7f3e: Calendar: dates under the right weekday, focus that can always move, and a locale
  that reaches everything.

  Three findings from the 2026-09-12 audit, all of which 20 existing tests passed
  straight through.

  **Hiding the outside days moved every date one column left (#240).** The leading
  cells were only added when the neighbouring months' dates were shown, so with
  `showOutsideDays={false}` the 1st started in the first column whatever weekday it
  was. September 2026 begins on a Tuesday and rendered under Monday, and so did the
  rest of the month. The cells are always there now; with outside days hidden they
  are empty spacers, `aria-hidden` and not controls.

  **Roving focus could leave the grid with no tab stop (#241).** Arrow keys stepped
  one day without checking whether that day was disabled. The cell they landed on
  got the grid's only `tabIndex=0` while being a disabled button, which cannot take
  focus - so a calendar with Tuesdays disabled had no reachable date and ArrowRight
  could not get past Monday. Movement now continues in the same direction until it
  finds a date that can hold focus, and stops looking rather than searching forever
  when nothing is enabled.

  Three related fixes came with it. Opening a calendar with a value now shows that
  value's month, where `value={new Date(2020, 0, 15)}` used to open the current one.
  Focus starts on the selected date, or today, or the first enabled day on screen,
  rather than unconditionally on today, which could itself be disabled. The month
  buttons bring focus with them instead of leaving it on a date no longer rendered.
  And a month step is clamped to the target month's length: Page Down from 31 March
  is 30 April, not 1 May.

  **`locale` only reached the month heading (#242).** The selected value and the
  weekday headings were English whatever it was set to, because the formatter
  ignored the argument and the weekday names were a hardcoded array. Both go through
  `Intl` now, so `locale="da-DK"` gives `14. sep. 2026` over `søn. man. tirs.` with
  nothing to import.

  A locale cannot translate "Today", so there is a new `labels` prop for the words
  the calendar says on its own behalf: the trigger's accessible name, the
  placeholder, the month buttons, Today, the range hint, and the count in multiple
  mode. Anything left out keeps its English default, and the `placeholder` prop
  still wins over `labels.placeholder`. `CalendarLabels` is exported.

## 3.14.0

### Minor Changes

- d049e42: DataTable: sorting emits once, server-supplied rows are left alone, and filters
  keep their types.

  Three findings from the 2026-09-12 audit, all of which 21 existing tests passed
  straight through.

  **Controlled sorting fired twice with the wrong values (#236).** The two
  controlled setters each emitted `onSortChange` on their own, and each read the
  other value from the render it was created in. Clicking Age on a table sorted by
  name descending produced `("age", "desc")` and then `("name", "asc")`: two
  requests, the second restoring the old column. A consumer writing both values back
  from the callback, which is what the docs show, ended up where it started. It also
  never fired for a controlled table that started unsorted.

  One click now emits one call carrying both new values.

  **New `manualSearch`, `manualFiltering` and `manualSorting` (#237).** Passing
  `searchTerm`, `columnFilters` or `sortColumn` made DataTable controlled but it
  kept processing the rows anyway. For a server-backed table that is wrong: a server
  searching without accent distinctions returns `{ name: "José" }` for `jose`, and
  the local substring filter then dropped the row while `totalItems` still counted
  it. Controlled sorting reordered the page the server had already ordered.

  Controlled state and processing ownership are separate now. Set these when the
  rows arriving in `data` are already searched, filtered or sorted; the callbacks
  still fire. Nothing changes for client-side use, controlled or not. Pagination
  already worked this way under a different name: it is manual when `currentPage`
  and `totalItems` are both given.

  **Boolean and numeric filters could not express false, zero or empty (#238).** A
  `boolean` filter rendered a text input, and `Boolean("false")` is `true`, so
  asking for the false records returned the true ones. It is a three-state select
  now: all, yes, no.

  A `number` filter that was emptied applied `Number("") === 0` and left only the
  zero-valued rows. An empty box is no filter now, and an explicitly entered `0`
  still filters for zero. Both controls also stop blanking legitimate `0` and
  `false` values, which `String(value || "")` did.

## 3.13.1

### Patch Changes

- 0153355: Table: selection no longer picks the wrong records, includes disabled ones, or
  erases the rest of the selection.

  Three defects from the 2026-09-12 audit (#239), all of which 33 existing tests
  passed straight through. DataTable consumers using `selection` get the same fixes.

  **A key of zero became another record's key.** `record[rowKey] || index` read
  `id: 0` as absent and used the row's position instead, so a zero-keyed record at
  index 1 reported itself as key `1`. The fallback is nullish now, so `0` and `""`
  are kept.

  **Select-all compared the wrong two numbers.** It tested `selectedRowKeys.length`
  against the number of visible rows, so two rows selected on another page made
  select-all read as checked with nothing on screen selected. Checked and
  indeterminate are now derived from the selectable rows on this page.

  **Select-all replaced the selection.** It emitted every visible key, or an empty
  array, so pressing it on page two discarded page one, and it selected rows the
  consumer had disabled through `getCheckboxProps`. It now adds or removes this
  page's selectable rows and leaves every other key alone. A disabled row is also
  ignored when its own checkbox is clicked.

  One behaviour is now documented rather than changed: `onChange` passes the
  complete key list, but the records array only contains rows present in `data`,
  because the component is never given the others. Paginating server-side means
  keeping your own key-to-record map.

## 3.13.0

### Minor Changes

- c7383a6: Toast: notifications stack, dismissals actually dismiss, and a screen reader
  hears them.

  Three issues from the 2026-09-12 audit, all in the same component.

  **They covered each other and ran off the screen (#248).** Every toast positioned
  itself with `fixed right-4` plus `w-full`, and stacked by
  `translateY(index * 8px)`. Measured in a 1200px window that gave two boxes 1200px
  wide starting at `x=-16`, 94px tall, 8px apart: the second hid all but 8 pixels of
  the first, and both hung off the left edge.

  `ToastProvider` now renders one bounded column per position - `w-[calc(100vw-2rem)]
max-w-sm` - and stacks its children in normal flow with a gap. Columns at the
  bottom stack upwards so the newest is nearest the edge. A standalone
  `<Toast position>` still positions itself, now with the same width bound.

  **Dismissing left the notification in state (#249).** The toast unmounted itself
  and never told the provider, so `toasts.length` counted notifications nobody could
  see, and a persistent toast dismissed ten times left ten invisible entries behind.
  There were also two timers per toast, and the provider's could remove one before
  its own exit finished.

  Every route now goes through one path: the close button, the timeout,
  `dismiss(id)` and `clear()` all start the exit, and the entry leaves `toasts` when
  the animation ends. `onClose` fires exactly once per notification however many
  times the button is clicked. One timer per toast: the provider's inside a
  provider, the toast's own when standalone.

  **Nothing was announced (#250).** There was no `role` and no `aria-live` anywhere,
  so a message that appeared on its own was never read out. A toast is now
  `role="status"` with `aria-live="polite"`, or `role="alert"` with
  `aria-live="assertive"` for the error variant, and `aria-atomic` so the title and
  description are read as one message. Both are overridable per toast. Focus is
  deliberately not moved.

  Also: ids come from a counter rather than `Math.random()`, which would have
  differed between a server render and the client that hydrates it. `ToastPosition`
  is exported.

## 3.12.2

### Patch Changes

- ca10cd8: No change to the published package. Adding a changeset only because the browser
  test suite found two things worth writing down, and neither is visible from the
  package itself.

  Both were races against animations, not defects:

  - Reading a computed colour straight after a theme switch catches the transition
    mid-flight. Nostromo's dark card is `0 0% 15%`, about `rgb(38,38,38)`, and it
    read back as `rgb(241,241,241)`. Waiting for the value to stop changing was not
    enough either: a slow transition hands out two identical samples while still
    moving, which passed on macOS and failed on Linux WebKit.
  - Grabbing a Drawer while it is still sliding in makes vaul measure the drag from
    a moving origin. That looked like a WebKit bug - the same drag dismissed the
    drawer in Chromium and not in WebKit - and was a race in the test.

  Everything the components claim held up: the four themes all switch at runtime and
  switch back exactly, `sr-only` clips as documented, `animate-caret-blink` runs and
  stops under `prefers-reduced-motion`, the sidebar tokens resolve, and Resizable's
  documented no-op - a height class on the group losing to the inline style - is
  real in a browser cascade too.

## 3.12.1

### Patch Changes

- d21d3cc: Dropped `engines.pnpm` from the published package.

  It said `>=9.0.0`, which is a claim about _your_ environment: install this with
  pnpm 9 and pnpm would have had grounds to complain, for a library that has no pnpm
  requirement of any kind. `engines.node` stays, because that one is real.

  This came out of moving the workspace itself to pnpm 10 and changesets 3, which is
  otherwise invisible from the outside: no dependency of the published package
  changed, and the tarball is byte-for-byte the same shape.

## 3.12.0

### Minor Changes

- cbdc0e2: Two components: Command and Drawer. That closes the shadcn gap apart from
  Sidebar.

  **Command** wraps [cmdk](https://cmdk.paco.me/): a searchable list of things to
  do, as a panel or as a `CommandDialog` palette.

  It is deliberately not a filtered `DropdownMenu`. A menu is `role="menu"` with
  items you activate and no typing; this is a combobox over a listbox, which is what
  a screen reader needs in order to describe a list that narrows as you type.
  Filtering a menu leaves a screen reader announcing a menu whose contents change
  underneath it.

  Two things about it are worth knowing before you use it. Filtering is a fuzzy
  score, not a substring match, so `nf` finds "New file" and the best match sorts
  first; and `shouldFilter={false}` is what you want when the results arrive from a
  server already filtered, or they get filtered twice.

  `CommandSeparator` is `aria-hidden`. A `listbox` may only contain `option` and
  `group` children, and cmdk gives its separator `role="separator"`, which makes the
  _list_ an `aria-required-children` violation - so the axe failure points at the
  wrong element. `role` cannot be overridden, because cmdk writes it after the prop
  spread. The line is decoration anyway; the group headings convey the split.

  **Drawer** wraps [vaul](https://vaul.emilkowal.ski/): a panel that slides in from
  an edge and can be dragged shut, with snap points and a grabber.

  `Sheet` already existed and looks the same, so the docs page leads with the
  choice. `Sheet` is a dialog anchored to an edge and nothing more, which is the
  right thing on a desktop-first surface. `Drawer` adds the touch model, and costs
  the dependency. If you would not use the drag, use `Sheet`.

  The grabber is vaul's own `Handle`, not a decorative div: it carries a hit area
  larger than the bar you see, and it is `aria-hidden` because dragging is not the
  only way out. It is drawn for a drawer from the top or bottom and hidden for one
  from the side, where a horizontal bar would suggest the wrong direction.

  One difference from `Sheet` worth stating: vaul does not set `aria-modal`. It
  aria-hides the rest of the page instead, which confines a screen reader the same
  way. Both are valid, and a test pins it so it cannot become neither.

  `DialogContent` takes a new `showCloseButton` prop, default `true`, so nothing
  changes unless you pass it. `CommandDialog` needs it: the corner close button is
  absolutely positioned at the top right, which is exactly where a command palette
  puts its search field.

- a2fa2f6: Sidebar, and with it the shadcn gap is closed.

  An application sidebar: a collapsible navigation column with 23 parts. Mostly
  layout, and three things in it are worth knowing.

  **The phone form is a different tree, not different classes.** Below 768px a
  `Sidebar` is a `Sheet` - a modal panel over the page. Above it, a fixed column
  beside the page. Different elements with different semantics, so the branch is in
  JS. Two consequences: `SidebarTrigger` has to go in the inset rather than in the
  sidebar, because on a phone the sidebar is a closed dialog and everything in it is
  unrendered; and the open state is two states, `open` for the column and
  `openMobile` for the sheet, with `toggleSidebar` picking the one that applies.

  **The state cookie only works if your server reads it back.** Collapsing writes
  `sidebar_state`, which is what stops the sidebar flashing open on every navigation
  in a server-rendered app - but only when the server passes it in as `defaultOpen`.
  Nothing in the component can do that for you, so the docs page shows the Next.js
  layout that does. A test asserts the cookie is written, because if it stopped being
  written nothing else would fail.

  **Sidebar colours are a new token family**: `--nostromo-color-sidebar` and its
  `-foreground`, `-border`, `-accent`, `-accent-foreground` and `-ring`, bridged to
  `bg-sidebar`, `text-sidebar-foreground`, `border-sidebar-border`,
  `bg-sidebar-accent` and `ring-sidebar-ring`. A sidebar can now be a different
  surface from a card.

  Every theme's defaults are that theme's own card, accent, border and ring values,
  copied per colour scheme, so nothing looks different until you override
  something - and the defaults are pairs the contrast tests have already seen rather
  than colours invented for this release.

  Three deliberate differences from shadcn's version:

  - `SidebarMenuSkeleton` derives its bar width from `useId` rather than
    `Math.random()`. Random renders one width on the server and another on the
    client, which is a hydration mismatch. There is also a `width` prop.
  - `SidebarMenuButton` sets `aria-current="page"` alongside `data-active`.
    Highlighting the current item is not the same as telling a screen reader which
    one it is.
  - The classes stay within Tailwind 4.0 syntax - `w-[var(--sidebar-width)]` rather
    than the 4.1 shorthand `w-(--sidebar-width)`, and literal lengths rather than
    `--spacing()`. The package declares `tailwindcss ^4.0.0`, and a consumer on 4.0
    would otherwise get a sidebar with no width.

  Also new and exported: `useIsMobile` and `MOBILE_BREAKPOINT`, the hook `Sidebar`
  branches on, so a layout of your own can use the same breakpoint rather than
  picking its own number. It reads `matchMedia` through `useSyncExternalStore`, so
  the first render already has the right answer instead of rendering desktop and
  correcting.

## 3.11.0

### Minor Changes

- b14c016: Three components: Carousel, InputOTP and Resizable.

  **Carousel** wraps [Embla](https://www.embla-carousel.com/). Slides that snap, a
  previous and a next button, horizontal or vertical. `orientation` is the only
  axis control - `opts.axis` is overwritten, because the padding on `CarouselItem`
  and the placement of the buttons have to agree with it. Anything past next and
  previous, so dots, autoplay or a slide counter, reads state Embla owns and gets
  it through `setApi`.

  The region is a tab stop. Without one the arrow-key handler is unreachable: it
  sits on the container, which cannot hold focus, so it only ever fires for a key
  pressed on something inside it and a keyboard user gets the two buttons and no
  way to reach the slides. Arrow keys inside a text field are left alone, so an
  input on a slide still moves its own caret. Vertical carousels use up and down
  rather than left and right.

  **InputOTP** wraps [input-otp](https://github.com/guilhermerodz/input-otp). One
  real `<input>`, invisible and stretched across the row, with the boxes as divs
  that read their character from context. That is what keeps paste, autofill,
  `autocomplete="one-time-code"`, backspace, password managers and mobile keyboards
  working. The boxes are `aria-hidden`, because everything a screen reader needs is
  already on the input. A slot index outside `maxLength` throws instead of
  rendering a box that stays empty forever.

  **Resizable** wraps
  [react-resizable-panels](https://github.com/bvaughn/react-resizable-panels) v4,
  whose primitives are `Group`, `Panel` and `Separator`. Two things about it shape
  the wrapper, and both are documented and pinned by tests:

  - The group writes `display`, `flex-direction`, `width` and `height` as inline
    styles, which beat classes. `className="h-96"` on the group is a silent no-op.
    Size the parent, or pass `style`, which merges. The component adds no layout
    classes of its own for the same reason - they would be dead CSS.
  - `aria-orientation` on the divider is the divider's own axis, not the group's. A
    horizontal group has a vertical divider. Every `aria-[orientation=horizontal]`
    style in the component depends on reading it that way round.

  A new `animate-caret-blink` utility in the stylesheet, for the drawn caret in
  InputOTP. It stops blinking under `prefers-reduced-motion`.

  Also in this release, and not caused by the new components: the documentation
  overview page was missing 17 of the components it is meant to list, including
  Popover, DropdownMenu, Sheet, Slider and Form. Every component in the sidebar now
  has a card on it. The component and test counts in both READMEs and on that page
  were several releases out of date and have been remeasured.

## 3.10.0

### Minor Changes

- d55555b: Add `Form`, tying `react-hook-form` to this library's `Label`, `HelperText` and
  `ErrorMessage`.

  Those three have always existed separately, and connecting them was left to the
  caller: an id on the input, a matching `htmlFor`, an `aria-describedby` listing
  the description and the error, and `aria-invalid` toggled by hand. Four things per
  field, and the failure is silent - a form that looks correct and tells a screen
  reader nothing. `FormField` generates one id per field and `FormControl` applies
  the wiring to whatever it wraps.

  `react-hook-form` is an **optional peer dependency**, and `Form` is **not
  exported from the package barrel**. It is around 25kB and most consumers of a
  component library do not want it forced on them. A bundler has to resolve every
  import in a module before it can tree-shake anything, so a barrel that
  re-exported this would fail to build for anyone without the peer installed, even
  if all they wanted was `Button`. Import it from its own entry point:

  ```tsx
  import { Form, FormField } from "@jarllyng/nostromo/components/core/form";
  ```

  The `react-compat` CI job asserts `Form` stays out of the barrel, in a project
  that installs only react, react-dom and the tarball. That turns the guarantee
  from a property the job happened to have into one it checks.

  `aria-describedby` lists the description **and** the message, because a field can
  have guidance and an error at once. `FormMessage` renders nothing when there is
  no error rather than an empty element that still occupies space. Nested names like
  `address.city` find their error by walking the error object. `useFormField` throws
  outside a `FormField`, because the quiet alternative is a label whose `htmlFor`
  points at nothing.

  Two things this surfaced, both fixed here.

  **Every documented subpath import was wrong.** Thirty-six component pages tell you
  `import { Button } from "@jarllyng/nostromo/button"`, and that path did not exist:
  the only real one was `@jarllyng/nostromo/components/core/button`. A reader copying
  the documented line got a module-not-found error. The short form is the nicer API
  and the one the docs have promised all along, so it exists now - 52 aliases added,
  and the long paths keep working.

  **`RadioGroupItem` was only in the barrel.** `radio-group.tsx` exported
  `RadioItem`, and the barrel aliased it, so `@jarllyng/nostromo` and
  `@jarllyng/nostromo/radio-group` disagreed about the name of the same component
  and the documented subpath import did not resolve. Both names are exported from
  the file now.

  Both were found by making the docs-import guard resolve each name against the
  module it is imported from, rather than checking everything against the barrel.
  `validate:exports` could not see either one: it checks that component files have
  entries in the exports map, not that the paths the documentation advertises exist.

## 3.9.0

### Minor Changes

- 5a26f33: Add `Slider`, `Menubar` and `NavigationMenu`.

  **`Slider`** picks a value by dragging: volume, price, opacity. One thumb is
  rendered per entry in `value`, so a range slider is the same component with two
  numbers rather than a separate one. `thumbLabel` takes a string or an array, so a
  range announces "Minimum" and "Maximum" instead of "slider" twice.

  **`Menubar`** is the application menu bar. Its own component rather than a row of
  `DropdownMenu`s, because the bar behaves as one control: once a menu is open,
  moving the pointer to a neighbouring trigger switches to it without a click, and
  the arrow keys move between menus as well as within them. It is the third
  component reading from the shared menu styling, after `DropdownMenu` and
  `ContextMenu`, so all three cannot drift apart.

  **`NavigationMenu`** is site navigation with panels. Not a menu despite the name:
  a `DropdownMenu` runs commands and uses menu roles, while this is a `<nav>` full
  of links and Radix keeps it that way. A screen reader user gets a navigation
  landmark and a list of links rather than a menu they are expected to act on, and
  a test asserts there is no `menu` role in it.

## 3.8.0

### Minor Changes

- 9e38e69: Add `ContextMenu`, `HoverCard` and `ScrollArea`.

  **`ContextMenu`** is the right-click menu. A separate component from
  `DropdownMenu` rather than a prop on it, because the two are genuinely different:
  this one has no visible trigger, opens at the pointer, and on touch opens on
  long-press. They now share their class strings through an internal
  `menu-styles` module, so the two cannot drift apart the first time someone
  adjusts a focus colour in one file and not the other.

  A context menu should never be the only way to reach an action. Nothing on screen
  says it is there, it is awkward on touch, and a keyboard user reaches it only
  through the context-menu key. The docs page says so.

  **`HoverCard`** is a preview on hover: a user card behind a mention, a repository
  summary behind a link. Not a `Tooltip`, which labels in a few words and is
  announced as a description. It opens on hover and on keyboard focus, but never on
  touch, and Radix marks the content `aria-hidden` so a screen reader will not see
  it. Everything inside one has to exist elsewhere too.

  **`ScrollArea`** gives a region scrollbars that look the same everywhere. Native
  scrollbars differ per platform and, with macOS overlay scrollbars on, are
  invisible until you scroll, which inside a panel reads as "there is nothing more
  here". Radix keeps native scrolling and native keyboard behaviour and replaces
  only the appearance, so wheel, trackpad, touch, Page Up and Home all still work.
  `orientation` takes `vertical`, `horizontal` or `both`.

## 3.7.0

### Minor Changes

- 48cf6ff: Add `AlertDialog`, `Toggle`, `ToggleGroup` and `AspectRatio`.

  **`AlertDialog`** interrupts to confirm something consequential. Not a `Dialog`
  variant: it is announced as `role="alertdialog"`, clicking outside does nothing
  so a confirmation cannot be lost by missing the button, and focus starts on
  Cancel so a reflexive Enter cancels rather than deletes. Escape does close it,
  which is correct rather than a gap, since a modal a keyboard user cannot leave is
  a trap and cancelling is the safe outcome. `AlertDialogAction` defaults to the
  destructive button, because most confirmations are.

  **`Toggle`** is a button that stays pressed: bold in a toolbar, a filter chip, a
  view mode. Distinct from `Switch`, which is a form control that belongs next to a
  label. A toggle announces `aria-pressed` and lives in a toolbar.

  **`ToggleGroup`** takes `type="single"` or `type="multiple"`. Its `variant` and
  `size` reach items through context rather than by cloning children, so an item
  keeps the group's styling when it is wrapped in your own markup, and can still
  override either.

  **`AspectRatio`** holds a box at a fixed ratio. It sets the CSS `aspect-ratio`
  property and takes **no dependency**: `@radix-ui/react-aspect-ratio` exists for
  the padding-bottom trick browsers needed before that property, and every browser
  this library supports has had it for years. `Gallery` already relies on it
  through Tailwind's `aspect-[3/4]`.

## 3.6.0

### Minor Changes

- 5760772: Add `DropdownMenu` and `Sheet`.

  **`DropdownMenu`** — the menu that hangs off a button: row actions, account
  menus, overflow. Items, checkbox items, radio groups, labels, separators,
  shortcuts and submenus. `destructive` and `inset` on `DropdownMenuItem`. Radix
  owns roving focus, typeahead, submenu timing and pointer-versus-keyboard intent.

  `Select` is the neighbouring component and a different thing: it edits a form
  value and has a selected state. A dropdown menu runs commands.

  Portalled by default, because an un-portalled menu is clipped by any ancestor
  with `overflow: hidden` — in practice every card and table it gets used in.

  **`Sheet`** — a dialog anchored to an edge, for mobile navigation, filter drawers
  and detail panes. `side` takes `top`, `right`, `bottom` or `left`; right is the
  default.

  Built on `@radix-ui/react-dialog` rather than on this package's own `Dialog`.
  They are the same primitive underneath, but ours is hand-rolled around a centred
  box, and bending it into an edge-anchored panel would mean two layout modes in
  one component and a `variant` that quietly changes what every other prop means.

  `SheetTitle` is the dialog's accessible name and is not decorative — without one,
  Radix warns and axe reports `aria-dialog-name`. When the design has no room for a
  heading, `<SheetTitle srOnly>` keeps the name for assistive technology and
  removes it visually.

  Both ship with the enter and exit animations added in 3.5.0, so they actually
  animate rather than carrying inert class names.

## 3.5.0

### Minor Changes

- fe789fb: Add `Popover` and `Collapsible`, and make the enter/exit animations exist at all.

  **The animations were never real.** `Dialog`, `Calendar` and `Toast` have carried
  `animate-in`, `fade-in-0`, `zoom-in-95` and `slide-in-from-*` in their class lists
  since they were written, and none of those utilities was ever defined:
  `tailwindcss-animate` is a Tailwind v3 plugin, this package is CSS-first on v4
  with no plugin to register, and nothing in the stylesheets declared them. They
  were inert strings, so those three components have never animated in or out.

  `styles/animations.css` defines them, written out rather than pulled from
  `tw-animate-css` so the published stylesheet stays self-contained — a consumer
  imports our CSS from their project, and a bare `@import "tw-animate-css"` would
  have to resolve from their bundler against our node_modules. Duration comes from a
  new `--nostromo-animate-duration` token, declared in all four themes, and every
  animation is disabled under `prefers-reduced-motion`.

  **`Popover`** — `@radix-ui/react-popover` was already a dependency, because
  Calendar mounts its month grid in one, but was never exposed: a consumer wanting a
  popover had to add the package a second time and theme it themselves. Portalled by
  default, so it is not clipped by a card's `overflow: hidden`.

  `PopoverContent` **requires** `aria-label` or `aria-labelledby` at the type level.
  Radix gives it `role="dialog"`, and a nameless dialog is an `aria-dialog-name`
  violation — a screen reader announces "dialog" and nothing else. A generic default
  label would be worse than useless, so the type asks for one instead, turning an
  audit finding into a compile error.

  **`Collapsible`** — the single-region case `Accordion` does not cover. The height
  transition needs `--radix-collapsible-content-height`, which exists only on the
  content element, so the animation is built into `CollapsibleContent` rather than
  left for each caller to rediscover.

  The consumer CSS contract test now asserts every animation utility produces real
  CSS and is backed by real keyframes, so this cannot quietly become decorative
  again.

## 3.4.0

### Minor Changes

- f565a10: Add a composable chart API alongside `Chart`, and fix multi-line imports in the
  documentation previews.

  `<Chart type="..." />` renders one series type from a `dataKeys` array. That shape
  cannot express a stacked bar, a bar and a line together, a second axis, or a
  reference line - and no additional `type` string fixes it, because the limitation
  is that the chart is one prop rather than a tree.

  ```tsx
  <ChartContainer data={data} height={320} ariaLabel="Visitors against target">
    <ChartGrid />
    <ChartXAxis dataKey="month" />
    <ChartYAxis />
    <ChartTooltip />
    <ChartLegend />
    <ChartBar dataKey="desktop" stackId="devices" />
    <ChartBar dataKey="mobile" stackId="devices" />
    <ChartLine dataKey="target" />
  </ChartContainer>
  ```

  New exports: `ChartContainer`, `ChartGrid`, `ChartXAxis`, `ChartYAxis`,
  `ChartTooltip`, `ChartLegend`, `ChartBar`, `ChartLine`, `ChartArea`,
  `ChartReferenceLine`, and `chartPalette`. Also available as
  `@jarllyng/nostromo/components/core/chart-composable`.

  **`Chart` is unchanged and stays supported.** This is additive, which is why it is
  a minor rather than the breaking rewrite it was originally scoped as.

  Each series takes its colour from the container's palette in tree order, keyed by
  `dataKey` rather than by a render counter - so adding a series does not recolour
  the ones already there, and StrictMode's double invoke cannot shuffle them. Pass
  `color` on a series or `colors` on the container to override.

  Also fixes a transform bug this surfaced: `LiveCode` stripped import _lines_
  rather than import _statements_, so an example whose import wrapped across lines
  left `ChartContainer,` and `} from '@jarllyng/nostromo'` behind as loose tokens
  and the preview threw a SyntaxError. Any documentation example with a wrapped
  import was affected, not only the new ones.

## 3.3.1

### Patch Changes

- a0cde99: Make `Tooltip`'s `content` optional, and stop the composed form rendering a
  second, empty bubble.

  `TooltipTrigger` and `TooltipContent` are both exported, and composing them is
  the form the documentation shows:

  ```tsx
  <Tooltip>
    <TooltipTrigger>Hover me</TooltipTrigger>
    <TooltipContent>Tip text</TooltipContent>
  </Tooltip>
  ```

  That did not type-check. `content` was a required prop, so every composed usage
  was a `TS2741`. Worse, it did not work properly either: opening the tooltip also
  rendered the shorthand slot with `undefined` inside it, so a second, empty bubble
  appeared next to the real one.

  `content` is now optional and the shorthand slot only renders when it is actually
  given, which makes the two forms mutually exclusive - as they always looked from
  the outside. Passing `content` still behaves exactly as before, so nothing that
  compiled before stops compiling.

  Found by the new docs-example type-checker rather than by reading the code.

## 3.3.0

### Minor Changes

- 1f5dd42: Fix four components that threw as soon as you followed their own documentation.

  - **`RadioGroupItem` was never exported.** The component exists as `RadioItem`,
    but every example - and shadcn's convention - uses `RadioGroupItem`, so the
    RadioGroup page threw a ReferenceError. Exported under both names.
  - **`useToast` was never re-exported.** It existed in `toast.tsx`; `index.ts`
    exported `useToastNotification` and not the hook the docs called for.
  - **`DialogTrigger` did not exist at all.** `Dialog` was controlled-only and
    returned `null` while closed, so a trigger nested inside it was unmounted
    exactly when you needed to click it. `Dialog` now holds the open state on
    context and always renders its children; the overlay moved to `DialogContent`,
    which is the part that knows it is being shown. Works controlled (`open` +
    `onOpenChange`) as before, or uncontrolled via `defaultOpen` and a trigger.
  - **`Breadcrumb` required an `items` array.** The sub-components
    (`BreadcrumbList`, `BreadcrumbItem`, `BreadcrumbLink`, …) were exported from the
    start but unused by `Breadcrumb` itself, so the composable form every example
    showed threw on `items.map`. `items` is optional now and children render when it
    is absent; the data-driven form is unchanged.

  `DialogContent` also gained `role="dialog"`, `aria-modal` and an `aria-labelledby`
  wired to `DialogTitle`. Adding the role surfaced that the dialog had no accessible
  name - axe's `aria-dialog-name` rule caught it immediately, which is why the role
  is worth having.

### Patch Changes

- a9626fb: Stop `Calendar` flickering when a date is picked, and make multi-series charts
  distinguishable.

  `Calendar`'s trigger had both `onClick` and `onFocus` opening the popover. Radix
  returns focus to the trigger when the popover closes, so selecting a date closed it
  and the focus handler reopened it immediately - the flicker. Opening on focus also
  popped the calendar open when tabbing past the field, so it is gone; the click
  handler covers mouse and keyboard alike.

  Picking a day outside the current month also deferred the selection with
  `setTimeout(..., 0)`, which rendered the new month in one frame and the selection in
  the next. Both updates are applied together now.

  `Chart`'s default palette opened with `brand-500` followed by `brand-600` - two
  neighbouring shades of the same purple - so a two-series chart drew two nearly
  identical lines. Reordered so distinct hues come first and brand variants last.
  Bars also get rounded tops.

- 1f5dd42: Fix components that ignored the theme and rendered raw Tailwind palette colours.

  `Table`, `Icon` and `Toast` carried hardcoded `gray-*` and `blue-*` classes, so
  they did not follow the active theme, did not respond to the dark-mode switch, and
  looked off-brand next to the components that did. Measured in the browser: table
  rows rendered `border-gray-200 hover:bg-gray-50` rather than any token.

  - **`Icon`'s `color` prop was wrong at the API level.** `color="primary"` produced
    Tailwind blue instead of the brand colour, `success` produced Tailwind green
    rather than the theme's, and so on. All seven now map to semantic tokens.
  - **`Table`'s `striped` variant did nothing.** It was doubly broken: `TableRow`
    never accepted a variant, and the `even:bg-muted/50` modifier sat on the _cell_
    variant - where `even:` selects the even cell within a row, so it would have
    striped columns rather than rows. There is a row-level variant now, and rows are
    themed.
  - `Table`'s sort indicators, selection checkbox, loading spinner, empty state and
    pagination buttons all used fixed greys and blues; they use tokens now.
  - `Toast`'s focus ring and close-button hover were fixed blue and grey.

  Left alone deliberately: `Progress`'s `energy`, `health` and `alien` variants are
  two-colour decorative gradients that no single token can express, and
  `Testimonials`' gold rating stars are a convention rather than a theme colour.

- 0f95811: Fix a permanently visible tooltip, an invisible vertical separator, and a skeleton
  you could not see in light mode.

  - **`Tooltip` was always showing.** `TooltipContent` never read the open state -
    `data-open` was written on the wrapper and nothing acted on it, no CSS, no
    conditional render. So every tooltip rendered on page load, sitting on top of its
    own trigger. It now binds to the context's open state through opacity, which is
    what the `transition-opacity` in the variants was always for, and sets
    `data-state` plus `aria-hidden`. Reading the context is optional, so
    `TooltipContent` still works rendered on its own.
  - **`Separator orientation="vertical"` rendered nothing.** It was `h-full w-[1px]`,
    and `height: 100%` against an auto-height flex row resolves to nothing - with the
    usual `items-center` the item does not stretch either, so it came out 1px wide
    and 0px tall. It stretches along the cross axis now.
  - **`Skeleton` was invisible in light mode.** `bg-muted` is 96% lightness against a
    98% background: two points apart. It uses `neutral-200`, which is 90% in light and
    25% in dark, so it reads against both.
  - **`Checkbox`** had no surface of its own, so the box inherited whatever was behind
    it and the border disappeared on muted backgrounds. It has an explicit
    `bg-background` and uses the form-control border token.

- c2a44a3: Add `code`, `terminal`, `palette` and `accessibility` to the icon map, plus `home`
  as an alias for `house`.

  `Icon` resolves its `name` through a lookup and only `console.warn`s on a miss, so
  an unknown name renders nothing and the page simply looks empty. The Features
  example asked for code, accessibility and palette - none of which existed - and the
  Icon documentation page itself shipped `<Icon name="home" />` against a map that
  only had `house`. `home` is the name people reach for first, so it is an alias
  rather than a correction.

## 3.2.0

### Minor Changes

- bcae0a5: Ship `"use client"` directives, so the package can be imported from a React
  Server Component.

  Until now it could not be used in the Next.js App Router at all. Server
  Components are the default there, and importing any component that uses hooks
  failed the consumer's build outright:

  ```
  You're importing a module that depends on `useState` into a React Server
  Component module. This API is only available in Client Components.
  ```

  The directive is added by a post-build step rather than written into the source
  files, because neither of the obvious placements survives: esbuild strips
  top-level directives from source, and tsup's `banner` option is removed by the
  minifier - both confirmed by building and inspecting `dist`. It is applied to
  every emitted module including the shared chunks, since the per-component entry
  files are thin re-exports and marking only those would leave the actual component
  code unmarked.

  A consumer-side test now asserts the contract against the built package, so the
  directive cannot go missing without a test failing.

  One consequence worth knowing: this marks the whole bundle as a client boundary,
  so `cn` from `./themes/utils` is client-bound too and cannot be called from a
  server component. A dedicated server-safe entry point for the utilities would be
  a separate change.

### Patch Changes

- be5be89: Fix dark mode inverting twice, so `base.css` no longer produces light backgrounds
  with light text.

  The theme files already flip the neutral scale for dark mode - `neutral-50` is 98%
  in light and 9% in dark, `neutral-900` is 9% in light and 95% in dark. So
  `background: neutral-50; color: neutral-900` is correct in both modes with no
  extra rules. `base.css` nevertheless carried two blocks,
  `@media (prefers-color-scheme: dark)` and `[data-color-scheme="dark"]`, that
  swapped which token was used - inverting an already-inverted scale and landing
  back on light. In dark mode `body` came out with a 95% background and 9% text.

  Both blocks are removed. The `@media` one was doubly wrong: it keyed off the OS
  preference while the tokens key off `data-color-scheme`, so toggling the theme
  without changing the OS setting produced a mismatch of its own.

  Also derives the internal `onInput` handler type in `Textarea` from the prop
  instead of naming `React.FormEvent` outright. `@types/react` 18 declares that
  handler as `FormEvent` and 19 as `InputEvent`, so the hardcoded name failed the
  declaration build against React 19's types.

- b32d914: Fix three of the four themes producing no colour at all, and bring every
  theme/scheme combination up to WCAG AA.

  `mother`, `lv-426` and `sulaco` declared their semantic tokens as
  `--nostromo-color-card: hsl(var(--nostromo-color-neutral-50))`, but `tokens.css`
  wraps them again - `hsl(var(--nostromo-color-card))`. The result is
  `hsl(hsl(0 0% 95%))`, which is invalid, so the declaration was dropped and the
  colour computed to `rgba(0, 0, 0, 0)`. 138 declarations were affected across the
  three themes: background, foreground, card, popover, primary, secondary, border,
  input, destructive and the status colours. Only `nostromo` used bare channels,
  which is why the default theme worked and the other three had gone unnoticed. The
  tokens now hold channels, as the convention requires, and alpha modifiers such as
  `bg-card/50` work with them again.

  Fixing that revealed contrast problems the invalid CSS had been masking. All are
  resolved, and no brand hue changed:

  - `nostromo` dark mode had light surfaces: `card` and `popover` at 85% and
    `secondary` at 75% against a 9% background, so a card was a light grey panel
    carrying 95% text at 1.26:1. Now 15%, 15% and 20%.
  - `nostromo` `primary-foreground` was dark on a mid purple (3.41:1), now light.
  - `destructive` was too light for its own light text in every theme, and moves one
    step darker - keeping white on red rather than switching to dark text.
  - `mother`, `lv-426` and `sulaco` used white text on bright cyan, orange and blue
    primaries, as low as 2.12:1. Those carry dark text now; `sulaco` also moves to
    `brand-600`, because `brand-500` failed against both light and dark text.
  - `mother` dark mode had a 38% muted foreground on a 15% surface (1.39:1),
    now 65%.
  - The status foregrounds referenced the neutral scale, which inverts between
    schemes - while `success-500` and friends do not. Light text therefore landed on
    light yellow in dark mode at 1.91:1. They are fixed values now, dark on
    green/yellow/blue and light on red.
  - `--color-error` maps to `error-600` rather than `error-500`, because a saturated
    red at 50% lightness clears 4.5:1 against neither black nor white. `error-500`
    remains available for borders and tints.

  Also removes an `@media (prefers-color-scheme: dark)` block in `nostromo` that had
  the same specificity as the base rule but came later in the file, so on a dark-OS
  machine it overrode an explicit `data-color-scheme="light"` and the light scheme
  could not be selected at all. OS preference still applies as a default, now
  guarded by `:not([data-color-scheme])`.

  The contrast test used to check one theme - with a comment calling `mother` the
  default, which it is not - and resolved tokens with an extractor that fell back to
  hardcoded values, so an unreadable token was silently compared against the
  fallback instead. It now covers all four themes in both schemes across the twelve
  pairs components actually render together: 96 assertions, up from 6. Resolution is
  shared with `pnpm validate:theme-contrasts` instead of duplicated, since the
  duplication is why both copies carried the same bug, and it throws rather than
  guessing.

## 3.1.1

### Patch Changes

- 221a680: Declare a license, and add the metadata npm needs

  The published package had no `license` field, so npm showed **License: none** on
  the package page. That is not cosmetic: compliance tooling blocks dependencies
  without a declared license, so the library was effectively unusable inside any
  company that checks. `LICENSE` existed in the repository root but npm only
  auto-includes it from the package directory, so it never shipped either - it is
  now copied into the package and appears in the tarball.

  Also adds `repository` (with `directory`, so the monorepo path resolves),
  `homepage`, `bugs`, `author` and `keywords` - the npm page had no link back to
  the source or the docs, and the package was invisible in npm search.

  The description said "A Tailwind CSS plugin and React component library". The
  plugin was removed in the Tailwind v4 migration; theming is CSS-first now.

## 3.1.0

### Minor Changes

- 9ed10a1: Refresh dependency resolutions and remove `useBundleSize`

  All in-range dependency resolutions updated (Radix, recharts, date-fns and the
  rest), clearing the bulk of the open security advisories - including `next`
  16.2.12 for the docs site.

  `useBundleSize` is removed. It did not measure anything: it counted script tags
  containing "nostromo" and multiplied by 10000. An API that returns fabricated
  data is worse than no API. Nothing has been published yet, so no consumer can be
  depending on it. Real bundle numbers live in the size-limit budgets enforced in
  CI.

- 1b7870f: Support React 19, and stop blocking React 18.3

  `peerDependencies` shipped as an exact pin - `react: "18.2.0"` - so `npm install`
  failed outright with `ERESOLVE` for anyone not on that precise version. That
  included React 18.3.1 and all of React 19, i.e. most of the ecosystem:

  ```
  npm error Found: react@19.2.8
  npm error Could not resolve dependency:
  npm error peer react@"18.2.0" from @jarllyng/nostromo@3.0.0
  ```

  The range is now `^18.2.0 || ^19.0.0`. Nothing in the code needed changing - the
  Radix primitives underneath already support React 16.8 through 19, so the
  restriction was entirely self-imposed.

  Verified by installing the packed tarball into a clean project on React 18.2.0,
  18.3.1 and 19.2.8 and server-rendering a cross-section of components: 11/11 render
  on all three. That check now runs in CI, because the workspace pins React 18.2.0
  via pnpm overrides and therefore cannot notice this class of problem on its own.

## 3.0.0

### Major Changes

- 11226a5: Migrate theming to Tailwind v4 (CSS-first)

  The package declared `tailwindcss: ^4` as a peer dependency but shipped a v3
  setup, so none of the semantic colour utilities were ever generated. Theming is
  now registered in CSS:

  ```css
  @import "@jarllyng/nostromo/tailwind.css";
  @import "@jarllyng/nostromo/themes/nostromo.css";
  ```

  **Breaking changes**
  - `base.css` is no longer the entry point - import `tailwind.css`, which pulls in
    Tailwind, the token bridge and the base layer in the right order. `base.css`
    is still exported for anyone composing the layers by hand.
  - The `./preset` and `./plugin` exports are gone, along with the
    `nostromoPreset` / `nostromoPlugin` named exports. Tailwind v4 reads neither;
    there is nothing to register and no `tailwind.config.js` to keep.
  - Theme tokens moved to a private `--nostromo-*` namespace. Custom themes need
    renaming: `--color-primary` becomes `--nostromo-color-primary`. The values are
    unchanged - still bare HSL channels.
  - Named spacing utilities (`p-md`, `gap-lg`, …) are no longer generated. On v4 a
    named spacing key doubles as a width key and shadowed `--container-*`, which
    turned `max-w-2xl` into 48px. The `--nostromo-spacing-*` tokens remain
    available via `var()`.

  Also fixes `<Button asChild>`, which threw `React.Children.only` unconditionally,
  and drops the phantom `./plugin.css` export that pointed at a file the build
  never produced.

### Patch Changes

- 99cd141: Drop 34 unused runtime dependencies

  Only five Radix packages were ever imported - `popover`, `select`, `slot`,
  `switch` and `tabs`. The remaining 29, plus three `@floating-ui/*` packages, were
  declared but never referenced, and npm installs declared dependencies whether or
  not they are imported.

  Bundle size is unchanged, because tree-shaking already excluded them. What
  changes is install size: the dependency closure drops from 123 packages to 100.

  No API change - nothing imported these, so nothing can break by their absence.

- 088dc73: Fix shadow, colour and border tokens that resolved to nothing

  Several components referenced tokens that no theme defined, so the classes were
  silently no-ops:
  - `shadow-badge`, `shadow-avatar`, `shadow-toast` and their `-hover` variants
    (36 uses across Badge, Avatar and Toast) now use the generic shadow scale,
    which is theme-controlled and already carries the same values
  - Select used `shadow-input-hover`, which does not exist; it now matches Input's
    `shadow-sm` / `shadow-md` pair
  - Progress used `bg-primary-400`, but `primary` has no scale - every sibling
    variant uses the `-400` step of a real scale, so this is `bg-brand-400`
  - Calendar used `hover:border-border-medium`; there is no such token, so this is
    `hover:border-primary`, matching the outline button

  **Badge, Avatar, Toast and Select therefore look slightly different**: the
  shadows those classes were meant to draw were never drawn before.

  Found by a new consumer smoke test that compiles the published stylesheet and
  asserts that every token-backed class the components reference actually produces
  CSS. The library's own suite could not see any of this - it runs against source
  in jsdom and never compiles CSS.
