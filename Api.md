# API

`Api` provides high-level API to interact with a node in two different ways: using defined [RPC](Rpc)'s queries directly or accessing standard or user-defined [Pallet](Pallet) and its API.

## Create an Instance

`Api` requires an adjusted instance of `ProviderInterface` (follow [this link](Transport) to get more information about the [transport](Transport)).

```java
ProviderInterface wsProvider = WsProvider.builder()
        .setEndpoint("ws://127.0.0.1:9944")
        .build();
wsProvider.connect().join();

try (DefaultApi api = Api.with(wsProvider)) {
}
```

## Call an RPC Method

```java
CompletableFuture<BlockHash> finalized = api.rpc().chain().getFinalizedHead();
```

## Interact with a Pallet

```java
SystemPallet systemPallet = api.pallet(SystemPallet.class);
CompletableFuture<BlockHash> blockHash = systemPallet
        .blockHash()
        .get(0);
```