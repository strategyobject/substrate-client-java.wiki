`Api` provides high-level API to interact with a node in two different ways: using defined [RPC](Rpc)'s queries directly or accessing standard or user-defined [Pallet](Pallet) and its API.

## Create an Instance

`Api` requires an adjusted instance of `ProviderInterface` (follow [this link](Transport) to get more information about the [transport](Transport)).

```java
Supplier<ProviderInterface> wsProvider = WsProvider.builder().setEndpoint("ws://127.0.0.1:9944");

try (Api api = Api.with(wsProvider).build().join()) {
}
```

## Call an RPC Method

```java
CompletableFuture<BlockHash> finalized = api.rpc(Chain.class).getFinalizedHead();
```

## Interact with a Pallet

```java
System system = api.pallet(System.class);
CompletableFuture<BlockHash> blockHash = system.blockHash().get(0);
```