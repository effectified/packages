## bullmq@6.7.10 → bullmq@6.9.2

1 added, 0 removed, 5 changed — **breaking for the facade's users**.

- **changed** `export Job`
  - before: `class <DataType = any, ReturnType = any, NameType extends string = string, ProgressType extends JobProgress = JobProgress>(queue: JobQueue, name: NameType, data: DataType, opts?: JobsOptions | undefined, id?: string | undefined) => Job<DataType, ReturnType, NameType, ProgressType>; static addJobLog(`
  - after: `class <DataType = any, ReturnType = any, NameType extends string = string, ProgressType extends JobProgress = JobProgress>(queue: JobQueue, name: NameType, data: DataType, opts?: JobsOptions | undefined, id?: string | undefined) => Job<DataType, ReturnType, NameType, ProgressType>; static addJobLog(`
- **added** `export createRedisBackendFactory`: `function (options?: RedisConnectionFactoryOptions | undefined) => BackendFactory<RedisQueueBackend> | <B extends RedisQueueBackend>(options: RedisBackendFactoryOptions<B>) => BackendFactory<B>`
- **changed** `IQueueBackend.addJobs`
  - before: `(entries: { job: JobJson; jobId: string; parentKeyOpts?: ParentKeyOpts | undefined; }[]) => Promise<string[]>`
  - after: `(entries: { job: JobJson; jobId: string; parentKeyOpts?: ParentKeyOpts | undefined; }[], onJobAdded?: ((index: number, id: string) => void) | undefined) => Promise<string[]>`
- **changed** `LockManager.untrackJob`
  - before: `(jobId: string) => void`
  - after: `(jobId: string, token?: string | undefined) => void`
- **changed** `PostgresQueueBackend.addJobs`
  - before: `(entries: { job: JobJson; jobId: string; parentKeyOpts?: ParentKeyOpts | undefined; }[]) => Promise<string[]>`
  - after: `(entries: { job: JobJson; jobId: string; parentKeyOpts?: ParentKeyOpts | undefined; }[], onJobAdded?: ((index: number, id: string) => void) | undefined) => Promise<string[]>`
- **changed** `RedisQueueBackend.addJobs`
  - before: `(entries: { job: JobJson; jobId: string; parentKeyOpts?: ParentKeyOpts | undefined; }[]) => Promise<string[]>`
  - after: `(entries: { job: JobJson; jobId: string; parentKeyOpts?: ParentKeyOpts | undefined; }[], onJobAdded?: ((index: number, id: string) => void) | undefined) => Promise<string[]>`
