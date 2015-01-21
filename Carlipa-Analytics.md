## Quickstart

- Include the [library](https://raw.githubusercontent.com/carlipa/public/master/files/analytics.min.js) in your `index.html`. For iOS, you will also need to load [IndexedDBShim](https://raw.githubusercontent.com/axemclion/IndexedDBShim/master/dist/IndexedDBShim.min.js)

```html
<script src="scripts/libs/IndexedDBShim.min.js"></script> <!-- iOS only -->
<script src="scripts/libs/analytics.min.js"></script>
```
 
- Initialize the library with your given `CLIENT_ID` and `APP_ID`.

```js
analytics.initialize({
  endpoint: 'https://analytics.carlipa-online.com/{{ CLIENT_ID }}',
  exclude: /\.carlipa-online.com/,
  // debug: true, // be verbose, dev only
  trackingId: 'oa-{{ APP_ID }}-v1',
  query: true
});
```

- Start tracking events, durations in your application!

## Interface

- `analytics.identify(identity)` [optional]

  - `identity` - _Object_ - custom key-values that will be passed for each `track()` call.

- `analytics.track(name, options)`

  Defaults:
  - `{type: 'event', value: 1}`

  Reserved params:
  - `type` - _String_ - "event" or "timing"
  - `item` - _String_ - related ITEM_ID of the tracked object (eg. page-id for a "Page View" track). Will be used to split values into columns. 
  - `label` - _String_ - related LABEL of the tracked object (eg. page-name for a "Page View" track). Will be used as the column header for splitted values.
  - `payload` - _Object_ - optional payload of custom data to track

Querystring params (eg. `?foo=bar`) are tracked by default.


## Examples

  - Track the global runtime duration

```js
setInterval(function() {
  analytics.track('Run Time', {type: 'timing', value: 60 * 1000});
}, 60 * 1000);
```

  - Track the sessions

```js
// Someone clicked on a screensaver, track event + duration
analytics.track('Session Start');
var sessionStartTime = +new Date();
...
// Screensaver triggered due to inactivity, track dropout page
analytics.track('Session Stop', {item: '{{ PAGE_ID }}', label: '{{ PAGE_TITLE }}'});
analytics.track('Session Time', {type: 'timing', value: +new Date() - sessionStartTime});
```

  - Track some other custom events

```js
analytics.track('Page View', {item: '{{ PAGE_ID }}', label: '{{ PAGE_TITLE }}'});
analytics.track('Product View', {item: '{{ PRODUCT_ID }}', label: '{{ PRODUCT_NAME }}'});
analytics.track('Sensor Detection');
```