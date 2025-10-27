# ProjectWT Wiki

[[_TOC_]]

## [Client](/Client/Client.md)

## [Server](/Server/Server.md)

## [Service](/Service/Service.md)

## Relationships
:::mermaid
flowchart LR
    Launcher["Web / Launcher / Client"] <--> LoginServer["LoginServer (C#)"]
    Launcher --> Client["Client (Unreal Engine / C++)"]

    Client <--> GameServer["GameServer (C#)"]
    Client <--> GatewayServer["GatewayServer (C#)"]

    GatewayServer <--> GameServer
    GatewayServer <--> Service
    GameServer <--> Service
:::