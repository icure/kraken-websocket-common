# Kraken WebSocket Common

![backend](https://img.shields.io/badge/backend-1f6feb)
![kraken](https://img.shields.io/badge/kraken-7c3aed)
![kotlin](https://img.shields.io/badge/kotlin-555555)

A small Kotlin library to create WebSocket endpoints in the Kraken, the backend of the [Cardinal SDK](https://github.com/icure/cardinal-sdk).

> [!NOTE]
> This is a shared library for Kraken developers. To run a Kraken, use [Kraken Lite](https://github.com/icure/kraken-lite).

## What it does

- **Annotations**: turn a Kotlin function into a WebSocket endpoint.
- **Parameters**: read them from the JSON message or from the path.
- **Responses**: send files, progress and errors to the client.
- **Error codes**: close the connection with 4000 + the HTTP status, for example `4403` for "access denied".

## Used by

- [kraken-common](https://github.com/icure/kraken-common)
- [kraken-lite](https://github.com/icure/kraken-lite)
- [kmehr-module](https://github.com/icure/kmehr-module), for example to generate a SUMEHR

## Create an endpoint

First, create an operation. It sends the responses to the client:

```kotlin
class FileOperation(webSocket: WebSocketSession, objectMapper: ObjectMapper) : BinaryOperation(webSocket, objectMapper) {
    // Called for each message after the first one
    override fun handle(message: String) {}
}
```

Then create the controller:

```kotlin
@Component
@WSRequestMapping("/ws/example")
class ExampleWsController : WsController {

    @WSRequestMapping("/hello")
    @WSOperation(adapterClass = FileOperation::class)
    fun hello(
        @WSParam("name") name: String,
        operation: FileOperation,
    ) = mono {
        try {
            val content = "Hello $name".toByteArray()
            operation.binaryResponse(flowOf(DefaultDataBufferFactory.sharedInstance.wrap(content)))
        } catch (e: Exception) {
            operation.errorResponse(e)
        }
    }
}
```

The client connects to `/ws/example/hello` and sends the parameters:

```json
{ "parameters": { "name": "Anna" } }
```

| Annotation | Purpose |
|---|---|
| `@WSRequestMapping` | The path of the controller or function |
| `@WSOperation` | The operation class that sends the responses |
| `@WSOperationFactory` | A custom way to create the operation (optional) |
| `@WSParam` | A value from `parameters` in the JSON message |
| `@WSMessage` | The complete message |

For a value from the path, use `@PathVariable` from Spring.

The application also needs a class that extends `WebSocketOperationHandler` and handles the connections. See [the one in kmehr-module](https://github.com/icure/kmehr-module/blob/main/standalone/src/main/kotlin/org/taktik/icure/services/external/http/KmehrWebSocketOperationHandler.kt).

## Development

You need Java 21.

```bash
git clone https://github.com/icure/kraken-websocket-common.git
cd kraken-websocket-common
./gradlew build
```

The Kraken projects take the version of this library from `libs.versions.toml` in `kraken-common`. After you publish a new version, update it there.

## Help

- [Cardinal documentation](https://docs.icure.com/)
- [Discord community](https://discord.gg/eJzV864ahA)
- Bugs: [open an issue](https://github.com/icure/kraken-websocket-common/issues)
- Other questions: [contact@icure.com](mailto:contact@icure.com)
