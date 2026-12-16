## puppeteer-core@25.19.0 → puppeteer-core@26.2.0

7 added, 0 removed, 4 changed — **breaking for the facade's users**.

- **changed** `Browser.installExtension`
  - before: `(path: string, options?: ExtensionInstallOptions | undefined) => Promise<string>`
  - after: `(path: string, options?: ExtensionInstallOptions | undefined) => Promise<Extension>`
- **changed** `Browser.uninstallExtension`
  - before: `(id: string) => Promise<void>`
  - after: `(extensionOrId: string | Extension) => Promise<void>`
- **added** `Browser.visualizeInput`: `(options: InputVisualizationOptions | null) => Promise<void>`
- **changed** `HTTPRequest.resourceType`
  - before: `() => "cspviolationreport" | "document" | "eventsource" | "fedcm" | "fetch" | "font" | "image" | "manifest" | "media" | "other" | "ping" | "prefetch" | "preflight" | "script" | "signedexchange" | "stylesheet" | "texttrack" | "websocket" | "xhr"`
  - after: `() => "cspviolationreport" | "document" | "emailverification" | "eventsource" | "fedcm" | "fetch" | "font" | "image" | "manifest" | "media" | "other" | "ping" | "prefetch" | "preflight" | "script" | "signedexchange" | "stylesheet" | "texttrack" | "websocket" | "xhr"`
- **added** `Page.visualizeInput`: `(options: InputVisualizationOptions | null) => Promise<void>`
- **changed** `Realm.extension`
  - before: `() => Promise<Extension | null>`
  - after: `() => Extension | null`
- **added** `Target.isUnloaded`: `() => boolean`
- **added** `Target.load`: `(options?: LoadTargetOptions | undefined) => Promise<Page>`
- **added** `Target.parent`: `() => Target | undefined`
- **added** `Target.subtype`: `() => string | undefined`
- **added** `WebMCPTool.outputSchema`: `object | undefined`
