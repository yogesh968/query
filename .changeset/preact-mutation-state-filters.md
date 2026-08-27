---
'@tanstack/preact-query': patch
---

fix(preact-query): recompute `useMutationState` when its `filters` or `select` change. The result was only rebuilt from inside the mutation cache subscription, so after a filter change the returned array kept showing the previous filters' matches until something unrelated touched the cache (#11272)
