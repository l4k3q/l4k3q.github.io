```
title: "### 异步 Server 的学习与简单实现"
tags:
  - python
date: 2026-12-02 11:30:00 +0800 # 可选：覆盖文件名里的日期
```

针对 Python asyncio 的学习，理解其 Coroutine、Event Loop、Futrure、Cocurrency 等核心设计思想，掌握 await、async、asyncio.queue、asyncio.Semaphore 等等基本使用。

```
# server.py

import asyncio
from contextlib import aclosing

class StreamBuffer:

    def __init__(self, capacity=1):
        self.queue = asyncio.Queue(
            maxsize=capacity + 1
        )

        self.slots = asyncio.Semaphore(capacity)

    async def put(self, token):
        await self.slots.acquire()

        self.queue.put_nowait(token)

    async def get(self):
        token = await self.queue.get()

        if token is not None:
            self.slots.release()

        return token

    def finish(self):
        self.queue.put_nowait(None)

class Server:

    def __init__(self, num_workers=2):
        self.queue = asyncio.Queue()
        self.num_workers = num_workers
        self.workers = []

    async def submit(self, request):
        loop = asyncio.get_running_loop()
        future = loop.create_future()

        await self.queue.put((request, future, None))

        return await future

    async def stream(self, request):
        loop = asyncio.get_running_loop()
        future = loop.create_future()
        output = StreamBuffer(capacity=1)

        try:
            await self.queue.put((request, future, output))

            while True:
                token = await output.get()

                if token is None:
                    break

                yield token

            await future

        finally:
            if not future.done():
                future.cancel()
            elif not future.cancelled():
                future.exception()

    async def handle(self, request):
        await asyncio.sleep(2)
        return f"Response to {request}"

    async def generate(self, request):
        for token in ["Response", " to ", str(request)]:
            await asyncio.sleep(0.5)
            yield token

    async def handle_stream(self, request, output):
        async for token in self.generate(request):
            await output.put(token)

    async def start(self):
        self.workers = [
            asyncio.create_task(self.worker(f"Worker {i + 1}"))
            for i in range(self.num_workers)
        ]

    async def shutdown(self):
        await self.queue.join()

        for task in self.workers:
            task.cancel()

        await asyncio.gather(
            *self.workers,
            return_exceptions = True
        )

    async def worker(self, name):
        while True:
            request, future, output = await self.queue.get()

            try:
                if future.cancelled():
                    print(f"{name} skipped: {request}")
                    continue

                print(f"{name} processing: {request}")

                if output is None:
                    handle_task = asyncio.create_task(
                        self.handle(request)
                    )
                else:
                    handle_task = asyncio.create_task(
                        self.handle_stream(request, output)
                    )

                def cancel_handle(f, task=handle_task):
                    if f.cancelled():
                        task.cancel()

                future.add_done_callback(cancel_handle)

                try:
                    result = await handle_task

                    if not future.done():
                        future.set_result(result)

                except asyncio.CancelledError:
                    if not future.done():
                        future.cancel()

                    if asyncio.current_task().cancelling():
                        raise

                    print(f"{name} cancelled: {request}")

                finally:
                    future.remove_done_callback(cancel_handle)

            except Exception as e:
                if not future.done():
                    future.set_exception(e)

            finally:
                if output is not None:
                    output.finish()
                self.queue.task_done()

async def client(server, request):
    print(f"Submitting: {request}")

    try:
        result = await asyncio.wait_for(
            server.submit(request),
            timeout=3
        )

        print(f"Received: {result}")

        return result

    except TimeoutError:
        print(f"Timeout: {request}")

async def stream_client(server, request):
    async with aclosing(server.stream(request)) as stream:
        async for token in stream:
            print(
                f"Client {request}: {token}",
                flush=True
            )

async def main():
    server = Server()

    await server.start()

    # await asyncio.gather(
    #     *(client(server, i) for i in range(6))
    # )
    #
    await asyncio.gather(
        stream_client(server, "A"),
        # stream_client(server, "B")
    )

    await server.shutdown()

if __name__ == "__main__":
    asyncio.run(main())


```