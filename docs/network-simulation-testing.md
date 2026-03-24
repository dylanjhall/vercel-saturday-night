# Network Simulation in DevTools & E2E Tests

## Chrome DevTools

### 1. Throttle All Traffic (Network Conditions tab)

- Open **Network conditions** tab in DevTools
- Uncheck "Use browser default" under Network throttling
- Set custom values or use a preset:
  - **Download** (kb/s), **Upload** (kb/s), **Latency** (ms)
  - Example slow 3G: Download: 400, Upload: 400, Latency: 400

### 2. Block Specific Requests (Request Conditions tab)

1. Check **"Enable blocking and throttling"**
2. Click **+** to add a rule
3. Enter a URL pattern (supports wildcards): e.g. `*/api/slow-endpoint*`
4. Set action to **Block** or a specific HTTP status code (e.g. `503`)

### 3. Simulate Slow + 1 Blocked Simultaneously

Combine both tabs:
1. **Network conditions** → set custom throttle (e.g. 500ms latency)
2. **Request conditions** → block one specific endpoint

**Pro tip:** Right-click any request in the Network panel → "Block request URL" to auto-add it to Request conditions.

### DevTools Simulation Quick Reference

| Goal | Technique |
|---|---|
| Slow all requests | Network conditions custom throttle |
| Block one in a chain | Request conditions URL pattern block |
| Return error status | Request conditions → override with 500/503 |
| Test retry logic | Block then unblock mid-session |
| Simulate partial data | Block only secondary requests (analytics, images) |

---

## E2E Tests

### Playwright (Full Native Support)

#### Block a specific request
```typescript
await page.route('**/api/slow-endpoint**', route => route.abort());
```

#### Return an error status
```typescript
await page.route('**/api/items/42**', route =>
  route.fulfill({ status: 503, body: 'Service Unavailable' })
);
```

#### Throttle network via CDP
```typescript
const client = await page.context().newCDPSession(page);
await client.send('Network.emulateNetworkConditions', {
  offline: false,
  downloadThroughput: 50_000,  // bytes/sec (~400kb/s)
  uploadThroughput: 50_000,
  latency: 400                  // ms
});
```

#### Block 1-of-N in a multi-request async chain
```typescript
let callCount = 0;
await page.route('**/api/items/**', route => {
  callCount++;
  if (callCount === 2) {
    route.abort(); // block only the 2nd request
  } else {
    route.continue();
  }
});
```

---

### Jasmine (No Native Network Control)

Jasmine is a unit test runner with no browser/network control. Pair it with one of:

| Tool | What it adds |
|---|---|
| Karma + manual XHR mock | Intercept `fetch`/`XMLHttpRequest` in-process |
| MSW (Mock Service Worker) | Intercept at the service worker level |
| HttpClientTestingModule (Angular) | Mock HTTP at the Angular layer |

#### Angular + Jasmine example (HttpClientTestingModule)
```typescript
it('handles one failed request in parallel batch', () => {
  service.loadAll().subscribe();

  const req1 = httpMock.expectOne('/api/items/1');
  const req2 = httpMock.expectOne('/api/items/2');

  req1.flush({ data: 'ok' });
  req2.flush('error', { status: 503, statusText: 'Service Unavailable' });

  // assert error handling
});
```

> Note: This does not simulate real latency but tests the async error logic correctly.

---

## Recommendation

| Need | Use |
|---|---|
| Real browser + real network simulation | Playwright |
| Unit/integration logic for async error handling | Jasmine + HttpClientTestingModule |
| Both real network + Angular HTTP layer | Playwright for e2e, Jasmine for unit |
