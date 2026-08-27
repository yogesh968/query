---
id: NotifyManager
title: NotifyManager
---

The `notifyManager` handles scheduling and batching callbacks in TanStack Query.

It exposes the following methods:

- [batch](#notifymanager-batch)
- [batchCalls](#notifymanager-batchcalls)
- [schedule](#notifymanager-schedule)
- [setNotifyFunction](#notifymanager-setnotifyfunction)
- [setBatchNotifyFunction](#notifymanager-setbatchnotifyfunction)
- [setScheduler](#notifymanager-setscheduler)

## `notifyManager.batch`

`batch` can be used to batch all updates scheduled inside the passed callback.
This is mainly used internally to optimize queryClient updating.

```ts
function batch<T>(callback: () => T): T
```

## `notifyManager.batchCalls`

`batchCalls` is a higher-order function that takes a callback and wraps it.
All calls to the wrapped function schedule the callback to be run on the next batch.

```ts
type BatchCallsCallback<T extends Array<unknown>> = (...args: T) => void

function batchCalls<T extends Array<unknown>>(
  callback: BatchCallsCallback<T>,
): BatchCallsCallback<T>
```

## `notifyManager.schedule`

`schedule` schedules a function to be run on the next batch. By default, the batch is run
with a setTimeout, but this can be configured.

```ts
function schedule(callback: () => void): void
```

## `notifyManager.setNotifyFunction`

`setNotifyFunction` overrides the notify function. This function is passed the
callback when it should be executed. The default notifyFunction just calls it.

This can be used to for example wrap notifications with `React.act` while running tests:

```ts
import { notifyManager } from '@tanstack/react-query'
import { act } from 'react-dom/test-utils'

notifyManager.setNotifyFunction(act)
```

## `notifyManager.setBatchNotifyFunction`

`setBatchNotifyFunction` sets the function to use for batched updates

If your framework supports a custom batching function, you can let TanStack Query know about it by calling notifyManager.setBatchNotifyFunction.

For example, this is how the batch function is set in solid-query:

```ts
import { notifyManager } from '@tanstack/query-core'
import { batch } from 'solid-js'

notifyManager.setBatchNotifyFunction(batch)
```

## `notifyManager.setScheduler`

`setScheduler` configures a custom callback that should schedules when the next
batch runs. The default behaviour is `setTimeout(callback, 0)`.

```ts
import { notifyManager } from '@tanstack/react-query'

// Schedule batches in the next microtask
notifyManager.setScheduler(queueMicrotask)

// Schedule batches before the next frame is rendered
notifyManager.setScheduler(requestAnimationFrame)

// Schedule batches some time in the future
notifyManager.setScheduler((cb) => setTimeout(cb, 10))
```

### Choosing a scheduler

The default `setTimeout(callback, 0)` runs the batch in a later macrotask. Anything the browser does in between, including a repaint, happens before observers see the new state.

That gap shows up most clearly with optimistic updates. `onMutate` writes to the cache with `setQueryData`, but the components reading that query are not notified until the batch runs, so state you set synchronously right after calling `mutate` renders against the old data first. In a UI that swaps an editing control for the value it just wrote, that reads as a one frame flicker of the previous value.

Scheduling batches in a microtask closes the gap, since the batch then runs before the browser gets a chance to paint:

```ts
notifyManager.setScheduler(queueMicrotask)
```

The trade off is batch size. A macrotask collects updates from timers and network callbacks that land in the same tick, so more of them are flushed together and fewer renders happen. With `queueMicrotask` the queue is flushed sooner and more often, which costs extra renders in update-heavy screens. Reach for it when the timing is visible to users, and measure if your app updates the cache frequently.

The scheduler is global, so set it once during startup rather than per component.
