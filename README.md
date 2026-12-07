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

`litmus-proto` is mounted as a Git submodule at `proto/` in both `mods` (`litmus-mods`) and `litmus-engine`:

```bash
git submodule update --init
```

For local cross-repo iteration against a single shared checkout, you can also clone this repository as a sibling directory next to `mods` and `litmus-engine` and override the path via `LITMUS_PROTO_DIR` (or `-PlitmusProtoDir=...` in Gradle):

```text
litmus/
├── litmus-proto/
├── litmus-engine/
└── mods/
```
