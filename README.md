# ACP Spring Boot Autoconfiguration — moved into the ACP Java SDK

This project is now part of the [ACP Java SDK](https://github.com/agentclientprotocol/java-sdk), and this repository is
no longer maintained. Use the SDK's starter instead, with the SDK's current version (0.84.0 at the time of writing; the
latest is on [Maven Central](https://central.sonatype.com/artifact/com.agentclientprotocol/acp-spring-boot-starter)):

```xml
<dependency>
    <groupId>com.agentclientprotocol</groupId>
    <artifactId>acp-spring-boot-starter</artifactId>
    <version>0.84.0</version>
</dependency>
```

## Migrating from `org.springaicommunity:acp-spring-boot-starter`

- **Coordinates and packages.** `org.springaicommunity:acp-spring-boot-starter` becomes
  `com.agentclientprotocol:acp-spring-boot-starter`; drop any separate ACP SDK version pin. Imports move from
  `com.agentclientprotocol.autoconfigure.*` to `com.agentclientprotocol.sdk.spring.boot.autoconfigure.*`, and
  `AcpClientCustomizer` to `com.agentclientprotocol.sdk.integration`.
- **Properties.** The `spring.acp.*` keys are unchanged, except that the listener-only agent properties move under
  `spring.acp.agent.transport.http.listener.*` and `spring.acp.agent.transport.websocket.*` is removed.

## Links

- [Spring Boot guide](https://github.com/agentclientprotocol/java-sdk/blob/main/acp-spring-boot-autoconfigure/README.md),
  with every `spring.acp.*` property and the
  [full migration notes](https://github.com/agentclientprotocol/java-sdk/blob/main/acp-spring-boot-autoconfigure/README.md#migrating-from-orgspringaicommunityacp-spring-boot-starter-0120)
- [ACP Java SDK README](https://github.com/agentclientprotocol/java-sdk#readme)
- [ACP Java tutorial](https://github.com/markpollack/acp-java-tutorial)
- [Documentation](https://lab.pollack.ai/docs/acp-java-sdk)
