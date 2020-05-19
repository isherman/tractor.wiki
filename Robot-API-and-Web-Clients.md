Links and topics for discussion.


### API Structure
- HTTP / REST
- Websocket

### Service Definitions
- Protocol Buffers
  - https://google.aip.dev/
    - https://github.com/googleapis/gapic-showcase
  - https://github.com/twitchtv/twirp
  - https://github.com/googleapis/gapic-generator-typescript

### Data Model Definitions
- Protocol Buffers
- Keep serialization models (protobufs) separate from internal models

### Application Server
- Tornado
  - https://github.com/jro619/tornado-todo-list

### Server-side rendering vs. Client-side rendering

### Persistence
- SQLite
- PostgreSQL
- Custom

### Data Validation
- https://github.com/envoyproxy/protoc-gen-validate
  - In Alpha. Supports validation annotations and generated validators for go, c++, java, python.

### Authentication + Authorization

### SSL

### Frontend Toolchain
- yarn, eslint, prettier, babel, webpack, ES10, node 12.x
- React
- Typescript
- Vanilla JS

### Frontend 3D
- Three.js
- Entity Component System
- https://github.com/react-spring/react-three-fiber
- https://aframe.io/

### Frontend Geospatial
- Mapbox

## Candidate Approach to Shared Client/Server Models
```
schema/
  models/
    Waypoint.proto
    Geometry.proto
    ...
  services/
    Mission.proto
    RC.proto
    ...
```

```

schema/**/*.proto -> protoc -> tractor/genproto/*.py
schema/**/*.proto -> protoc-gen-validate -> tractor/genproto/validators/*.py
schema/**/*.proto -> pbjs / pbts -> frontend/genproto/*.{js, d.ts}

// At compile-time
1. TS enforces type-safety in client code creating requests and handling responses.

// At run-time
2. JS client constructs a request in memory (via generated code)
3. JS client serializes request to JSON, sends to server
4. Python server parses JSON
5. Python server validates request (via https://github.com/envoyproxy/protoc-gen-validate)
6. Python server performs some business logic
7. Python server constructs a response in memory (via generated code)
8. Python server serializes response to JSON, returns to client
9. JS client parses JSON into response object in memory (via generated code)
```