---
'@aws-amplify/ui-react': patch
---

fix(react): ignore stale `getUrl` results in `useStorageURL`

The cleanup that marked a request as stale was returned from the `.catch()` callback instead of from the effect, so it never ran. A request that settled after the `key` changed could overwrite the URL of the newer request, and a request that settled after unmount still called `setURL` and `onStorageGetError`. Each request is now tracked by id, and only the latest request for a mounted hook updates state. A re-run of the effect caused by a new `options` object or callback, with the same `key`, still keeps the result of the request in flight.
