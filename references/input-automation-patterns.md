# Input Automation Patterns

Use this when `element_input` cannot operate on the intended control.

## Detection Pattern

These signals usually mean the automation layer is hitting a wrapper component instead of a real native control:

- `page_getElements('.your-input-class')` returns a custom tag like `up-input`.
- `element_input(...)` fails with `element.input is not a function`.
- Nested queries inside the wrapper return `0` internal `input` elements.

## Preferred Fix

Expose a native `input` in the page template while preserving the existing row shell:

- Keep the `up-form-item`.
- Keep the label slot and right-arrow slot if they define the layout.
- Replace only the inner editable control with a native `input`.
- Normalize the native `@input` event back into the existing row model.

## Why This Fix Is Preferred

- It is easy for `weapp-dev-mcp` to discover with `page_getElements('input')`.
- `element_input` can target it directly.
- The surrounding layout remains stable, so the UI does not need a broader redesign.

## Verification Pattern

After the replacement:

1. Rebuild `dist/build/mp-weixin`.
2. Confirm `page_getElements('.family-history-edit-input')` reports tag `input`.
3. Confirm `page_getElements('input')` returns the same control.
4. Run `element_input('.family-history-edit-input', '测试值')`.
5. Read the element back and confirm `value` matches the input.
