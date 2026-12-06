# litmus-proto

Shared Protobuf schemas for the **Litmus** multi-agent stack (`litmus-mods`, `litmus-engine`, and future services).

## Layout

```text
litmus-proto/
└── litmus/
    └── server/
        └── v1/
            └── server.proto
```

## Usage

Clone this repository as a sibling directory next to `mods` and `litmus-engine`:

```text
litmus/
├── litmus-proto/
├── litmus-engine/
└── mods/
```

Alternatively, mount it as a Git submodule at `mods/litmus-server/proto`, or point consumers at a custom path via `LITMUS_PROTO_DIR` (or `-PlitmusProtoDir=...` in Gradle).
