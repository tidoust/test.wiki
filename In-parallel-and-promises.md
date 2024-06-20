Algorithms that run [in parallel](https://html.spec.whatwg.org/multipage/infrastructure.html#in-parallel) but fail to queue a task to resolve/reject a promise:

- DOM: [example](https://github.com/w3c/tpac-breakouts/issues/136) step 3.2 (but not 2.3.2 since it merely adds an algorithm that gets called with "queue a task")
- Federated Credential Management API: [attempt to disconnect](https://streams.spec.whatwg.org/#readablestream-close)
- Fetch: [Steps under 16](https://fetch.spec.whatwg.org/#http-network-fetch) of HTTP-network-or-cache fetch algorithm look suspicious as [close](https://streams.spec.whatwg.org/#readablestream-close) stream ends up rejecting a promise without queuing a task.
- Fullscreen: [requestFullscreen()](https://fullscreen.spec.whatwg.org/#dom-element-requestfullscreen) step 10.2 (and others)
- Topics API: [browsingTopics()](https://fullscreen.spec.whatwg.org/#dom-element-requestfullscreen). Why queue a global task in step 11.1? Step does not run in parallel
- Test Utils Standard: [gc()](https://testutils.spec.whatwg.org/#dom-testutils-gc)
- The Capture-Handle Actions Mechanism: [sendCaptureAction](https://w3c.github.io/mediacapture-handle/actions/#dom-mediastreamtrack-sendcaptureaction) in step 6.3
- Web NFC: [write()](https://w3c.github.io/web-nfc/#the-write-method) step 9. Same for other algorithms
- Web Bluetooth: [getDevices()](https://webbluetoothcg.github.io/web-bluetooth/#dom-bluetooth-getdevices) and other algorithms.
- Web Bluetooth Scanning: [requestLEScan(options)](https://webbluetoothcg.github.io/web-bluetooth/scanning.html#dom-bluetooth-requestlescan)
- Background Fetch: [create record objects](https://wicg.github.io/background-fetch/#create-record-objects) step 2.8.3
- Web Background Synchronization: [register(tag)](https://wicg.github.io/background-sync/spec/#dom-syncmanager-register)
- Content Index: [add()](https://wicg.github.io/content-index/spec/#content-index-add)
- Cookie Store API: [get(name)](https://wicg.github.io/cookie-store/#dom-cookiestore-get)
- Eye Dropper API: [open()](https://wicg.github.io/eyedropper-api/#dom-eyedropper-open)
- File System Access: [queryPermission()](https://wicg.github.io/file-system-access/#dom-filesystemhandle-querypermission)
- Get Installed Related Apps API: [getInstalledRelatedApps()](https://wicg.github.io/get-installed-related-apps/spec/#dom-navigator-getinstalledrelatedapps)
- Idle Detection API: [requestPermission()](https://wicg.github.io/idle-detection/#dom-idledetector-requestpermission)