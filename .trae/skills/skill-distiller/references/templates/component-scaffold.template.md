# Template: Component Scaffold
# Domain: Frontend (React / Vue / Svelte)
# Completion: 70% pre-filled
# Fill in: framework-specific commands, component structure, styling approach

---
name: <framework>-component-scaffold
description: >
  Automatically scaffold a new <framework> component with types, styles, tests,
  and barrel export. Use when the user asks to create a new component, generate
  component boilerplate, or scaffold a UI component.
triggers:
  - 新建组件
  - create component
  - scaffold component
  - generate component
  - 组件脚手架
  - 生成组件
  - new <framework> component
  - component boilerplate
---

# Skill: <Framework> Component Scaffold

## Purpose
Teach me how to automatically generate a complete, production-ready <framework>
component with all supporting files: types, styles, tests, and barrel exports.

## When to Use
- User says "create a new component", "scaffold a component", "生成组件"
- Working in a <framework> project with a known component directory structure
- User specifies a component name that needs full boilerplate

## Workflow
### Step 1: Gather Information
Ask the user:
- Component name (must be PascalCase: `<ComponentName>`)
- Component type: functional / class (if applicable)
- Styling approach: CSS Modules / styled-components / Tailwind / vanilla CSS
- Whether to include: tests, Storybook stories, barrel export

**Verify**: You have unambiguous answers to all four questions.

### Step 2: Validate Component Name
Check that the component name:
- Is in PascalCase (regex: `^[A-Z][a-zA-Z0-9]*$`)
- Does not conflict with existing components in the project
- Is not a reserved word in <framework>

**Verify**: Name passes regex check and is confirmed unique.

### Step 3: Create Component Directory
```
mkdir -p src/components/<ComponentName>
```

**Verify**: Directory exists and is empty (or only contains expected files).

### Step 4: Generate Core Files
Create the following files in parallel:

**`<ComponentName>.tsx`** (or `.vue` / `.svelte`):
```<framework>
<typed props interface>
<component implementation with the specified styling approach>
```

**`types.ts`** (if TypeScript):
```ts
export interface <ComponentName>Props {
  // typed props
}
```

**`index.ts`** (barrel export):
```ts
export { <ComponentName> } from './<ComponentName>';
export type { <ComponentName>Props } from './types';
```

**Verify**: All files created with correct content and imports resolve correctly.

### Step 5: Generate Optional Files
If user opted in:

**`<ComponentName>.test.tsx`**:
```tsx
import { render, screen } from '<testing-library>';
import { <ComponentName> } from './<ComponentName>';

describe('<ComponentName>', () => {
  it('renders without crashing', () => {
    render(<<ComponentName> />);
    // basic assertion
  });
});
```

**`<ComponentName>.stories.tsx`** (Storybook):
```tsx
import type { Meta, StoryObj } from '@storybook/<framework>';
import { <ComponentName> } from './<ComponentName>';

const meta: Meta<typeof <ComponentName>> = {
  title: 'Components/<ComponentName>',
  component: <ComponentName>,
};
export default meta;

type Story = StoryObj<typeof <ComponentName>>;
export const Default: Story = {};
```

**`<style-file>`** (per chosen styling approach)

**Verify**: All optional files created and imports resolve correctly.

### Step 6: Final Verification
- Run `npx tsc --noEmit` (TypeScript) or equivalent type-check
- Confirm all imports across generated files resolve
- Confirm no existing files were overwritten

## Pitfalls & Warnings
- ❌ Using kebab-case for component names → ✅ Always PascalCase for component names
- ❌ Forgetting to export types from `index.ts` → ✅ Always re-export Props type
- ❌ Props interface without proper typing → ✅ Every prop must have an explicit type
- ❌ Creating component in wrong directory → ✅ Always check project conventions first

## References
- <Framework> Docs: <URL>
