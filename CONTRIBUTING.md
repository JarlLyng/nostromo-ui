# Contributing to Nostromo UI

Thank you for your interest in contributing to Nostromo UI! This document describes how you can contribute to the project.

## 📋 Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Code Standards](#code-standards)
- [Testing](#testing)
- [Documentation](#documentation)
- [Pull Request Process](#pull-request-process)
- [Release Process](#release-process)

## Code of Conduct

This project follows our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to abide by these guidelines.

## Getting Started

### Prerequisites

Building the library asks for more than using it does, and the two are worth
keeping apart. These are the workspace's requirements, from the root
`package.json`:

- **Node.js**: >= 22.22.1
- **pnpm**: 10.34.5, pinned by `packageManager` - run `corepack enable` and the
  right version is used automatically
- **Git**: Latest version

The published package asks only for Node >= 20 and React ^18.2 or ^19. A
consumer on Node 20 is supported; a contributor on Node 20 cannot install this
repository.

### Setup

```bash
# Fork and clone repository
git clone https://github.com/JarlLyng/nostromo-ui.git
cd nostromo-ui

# Install dependencies
pnpm install

# Start development server
pnpm dev
```

For detailed setup instructions, see [DEVELOPMENT.md](docs/guides/DEVELOPMENT.md#quick-start).

## Development Workflow

### Branching Strategy

Every change goes through a pull request against `main`, including small fixes
and documentation. `main` is protected, so nothing is pushed to it directly. See
[WORKFLOW.md](docs/guides/WORKFLOW.md) for the full workflow.

### 1. Create a Branch

```bash
git checkout -b fix/short-description
```

Use the prefix the commit will use: `feat/`, `fix/`, `docs/` or `chore/`.

### 2. Make Changes

- Implement your feature or fix
- Follow our [code standards](#code-standards)
- Write tests for your code
- Update documentation

### 3. Test Your Changes

```bash
# Run all tests
pnpm test

# Run linting
pnpm lint

# Check formatting (pnpm format fixes it)
pnpm format:check

# Run type checking
pnpm type-check

# Build packages
pnpm build
```

### 4. Create Changeset

```bash
pnpm changeset
```

### 5. Submit Pull Request

- Create a pull request against `main` branch
- Describe your changes clearly
- Link to relevant issues

### Issue Management

When creating or working with issues:

- **Assign issues** to `@JarlLyng` (project maintainer)
- **Add to project**: IAMJARL project
- **Set status**: Start with "Backlog", move to "In Progress" when working, "Done" when complete
- **Use labels**: Add appropriate labels (bug, enhancement, documentation, priority, etc.)

See [WORKFLOW.md](docs/guides/WORKFLOW.md#issue-management) for detailed issue management guidelines.

## Code Standards

### TypeScript

- **Strict mode**: Always use strict TypeScript
- **No any**: Avoid `any` types
- **Proper typing**: Define types for all props and functions

### Formatting

Prettier formats every file with its default settings. The pre-commit hook
formats what you commit, and CI fails when a file is not formatted. Run
`pnpm format` to fix it.

Commits that only reformat are listed in `.git-blame-ignore-revs`. GitHub's
blame view skips them; for `git blame` locally, run
`git config blame.ignoreRevsFile .git-blame-ignore-revs` once.

### React Components

```tsx
// ✅ Good
interface ButtonProps {
  variant?: "default" | "secondary" | "ghost" | "destructive";
  size?: "sm" | "md" | "lg";
  children: React.ReactNode;
}

export const Button = ({
  variant = "default",
  size = "md",
  children,
  ...props
}: ButtonProps) => {
  return (
    <button className={cn(buttonVariants({ variant, size }))} {...props}>
      {children}
    </button>
  );
};
```

### Accessibility

- **WCAG 2.1 AA**: All components must be accessible
- **ARIA attributes**: Use correct ARIA attributes
- **Keyboard navigation**: Support keyboard navigation
- **Screen readers**: Test with screen readers

### Performance

- **Tree shaking**: Components must be tree-shakeable
- **Bundle size**: Minimal bundle impact
- **SSR compatible**: No client-side dependencies

## Testing

### Unit Tests

```tsx
// src/components/Button.test.tsx
import { render, screen, fireEvent } from "@testing-library/react";
import { Button } from "./Button";

describe("Button", () => {
  it("renders with correct text", () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole("button")).toHaveTextContent("Click me");
  });

  it("handles click events", () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);

    fireEvent.click(screen.getByRole("button"));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

### Accessibility Tests

```tsx
// src/components/Button.a11y.test.tsx
import { render } from "@testing-library/react";
import { Button } from "./Button";

describe("Button Accessibility", () => {
  it("has no accessibility violations", async () => {
    const { container } = render(<Button>Click me</Button>);
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });
});
```

### Test Requirements

- **Coverage**: Minimum 80% code coverage
- **Accessibility**: All components must have a11y tests
- **Edge cases**: Test edge cases and error states

For detailed testing examples, see [DEVELOPMENT.md](docs/guides/DEVELOPMENT.md#testing) and [BEST_PRACTICES.md](docs/guides/BEST_PRACTICES.md#testing-strategies).

## Documentation

### Component Documentation

- **JSDoc**: Document all public APIs
- **Examples**: Include practical examples
- **Props table**: Auto-generated from TypeScript

### Documentation Pages

Every component has a page under `docs/content/components/`, and the sidebar
entry that puts it in order lives in `docs/content/components/_meta.ts`. Adding a
component means adding both.

Examples are written with `LiveCode`, which compiles the snippet in the browser
and renders the result directly under it, so the code on the page is the code
that ran:

```mdx
import LiveCode from "../../components/LiveCode";

# Button

## Live Examples

<LiveCode code={`
import { Button } from '@jarllyng/nostromo'

export default function ButtonVariants() {
  return (
    <div className="flex flex-wrap gap-3">
      <Button>Default</Button>
      <Button variant="secondary">Secondary</Button>
    </div>
  )
}
`} />
```

The snippet must declare a component and export it as `default` - `LiveCode`
falls back to the last top-level PascalCase declaration, but relying on that is
how several examples ended up throwing at runtime.

These pages are type-checked. `pnpm validate:docs-examples` compiles every
`<LiveCode>` snippet and every fenced block that imports from the package,
against the built `dist` types rather than against `src`, and it runs in CI. A
prop you imagined is a failing check with the page and line in the message.

A fenced block that is deliberately partial - a single JSX tag, an object
literal, a snippet continuing from an import shown earlier - carries `fragment`
on its fence:

````
```tsx fragment
<ResizablePanelGroup className="h-96">
```
````

That word is read by the validator, which then skips the block, and by the docs
build, which labels it "excerpt" on the page. One marker for both, so what the
check ignores and what the reader is warned about cannot drift apart. Use it
only when the block genuinely cannot stand alone; reaching for it to silence a
real error is how the drift it exists to prevent gets back in.

Open the page locally with `pnpm docs:dev` as well: the check compiles an
example, it does not look at it.

### README Updates

- Update README.md if you add new features
- Update installation instructions
- Update examples

## Pull Request Process

### PR Requirements

- [ ] All tests pass
- [ ] No linting errors
- [ ] TypeScript compilation succeeds
- [ ] Accessibility tests pass
- [ ] Documentation updated
- [ ] Changeset created
- [ ] Docs page and `_meta.ts` entry added (for new components)

### PR Template

Use the [PR template](.github/pull_request_template.md) when creating your pull request.

### Review Process

1. **Automated checks**: CI/CD pipeline runs automatically
2. **Code review**: The maintainer reviews pull requests before they merge
3. **Testing**: Manual testing of changes
4. **Documentation**: Verify documentation is updated

> 📖 **For reviewers**: See [Code Review Guide](docs/guides/CODE_REVIEW.md) for detailed instructions on how to review code in this project.

## Release Process

### Versioning

We follow [Semantic Versioning](https://semver.org/):

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

### Changesets

```bash
# Create changeset
pnpm changeset

# Follow prompts to describe changes
```

### Release Workflow

1. **Merge PR**: Changes merged to main
2. **Version bump**: Changesets creates version PR
3. **Publish**: Automated npm publish
4. **Documentation**: Auto-updated docs site

## Getting Help

### Resources

- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: General questions
- **Discord**: Real-time community support (coming soon)

### Questions?

If you have questions, feel free to:

- Open a GitHub issue
- Participate in GitHub discussions
- Contact maintainers directly

## Recognition

Thank you to all contributors! We acknowledge contributions in:

- Release notes
- Contributors list
- Special mentions for significant contributions

---

**Thank you for contributing to Nostromo UI!** 🚀
