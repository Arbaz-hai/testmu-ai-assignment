## Network Assertion

Using the DevTools network records, inspect all requests made during the test.
Verify that no request returned an HTTP status code from 500 through 599.

## Console Assertion

Using the DevTools console records, inspect all browser console entries.
Verify that no entry is classified as a browser console error.

## Expected Result
The test records zero 5xx network responses and zero browser console errors.
