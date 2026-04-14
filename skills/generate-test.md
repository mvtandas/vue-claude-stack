# /generate-test

Generate a Vitest test for a Vue component or composable.

## Usage
```
/generate-test components/UserProfile.vue
/generate-test composables/useAuth.ts
```

## Instructions

1. Create test file next to source: `UserProfile.vue` → `UserProfile.test.ts`

2. Component test template:
```ts
import { mount } from '@vue/test-utils'
import { describe, it, expect, vi } from 'vitest'
import Component from './Component.vue'

describe('Component', () => {
  it('renders correctly', () => {
    const wrapper = mount(Component, {
      props: { /* required props */ },
    })
    expect(wrapper.exists()).toBe(true)
  })

  it('emits event on action', async () => {
    const wrapper = mount(Component)
    await wrapper.find('button').trigger('click')
    expect(wrapper.emitted('eventName')).toHaveLength(1)
  })

  it('displays prop data', () => {
    const wrapper = mount(Component, {
      props: { title: 'Hello' },
    })
    expect(wrapper.text()).toContain('Hello')
  })
})
```

3. Composable test template:
```ts
import { describe, it, expect, vi } from 'vitest'
import { useComposable } from './useComposable'
import { withSetup } from '../test-utils'

describe('useComposable', () => {
  it('returns initial state', () => {
    const [result] = withSetup(() => useComposable())
    expect(result.data.value).toBeUndefined()
    expect(result.loading.value).toBe(false)
  })
})
```

4. Rules:
   - Use `mount()` not `shallowMount()`
   - Test behavior, not implementation
   - Mock external deps with `vi.mock()`
   - Use `await nextTick()` after state changes
   - Test edge cases: empty state, error state, loading state
