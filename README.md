# Main Proxy

Main Proxy is a lightweight TCP relay and Layer 4 load balancer designed
to provide one public entry point for multiple downstream Minecraft
proxy instances.

It accepts a client TCP connection, selects a healthy configured
backend, and relays bytes in both directions. It does not implement the
Minecraft protocol and does not inspect player profiles, UUIDs, login
packets, or game state.

## Current prototype

-   Java 21 source code.
-   Configurable public listen address and port.
-   Multiple TCP backend endpoints.
-   `least-connections` backend selection.
-   Periodic TCP reachability checks.
-   Bidirectional TCP stream relay using Java virtual threads.
-   Standalone operation; Hybrid Core integration is not included.

> Compatibility note: Main Proxy is a generic TCP relay, so a downstream
> Velocity, BungeeCord, or Waterfall listener can be configured as a
> backend TCP endpoint. This does not mean that
> forwarding/authentication settings are automatically configured or
> that every forwarding mode has been validated. Configure and test the
> downstream proxy software separately.

## Requirements

-   Java 21 or newer.
-   A downstream proxy listening on each configured backend address and
    port.
-   Network/firewall rules that allow Main Proxy to reach the backend
    listeners.

## Build from source

The project uses Maven. From the project directory, run:

``` bash
mvn clean package
```

The executable JAR is expected under `target/` (the exact filename
follows the version in `pom.xml`).

If Maven is not installed, compile with a Java 21 JDK and package the
classes with a manifest whose main class is `dev.hybridgate.Main`. Maven
is the recommended repeatable build path.

## Configuration

Create `proxy.properties` in the working directory:

``` properties
main.host=0.0.0.0
main.port=25565

proxy-count=3
balancing=least-connections

connect-timeout-ms=1500
health-check-interval-ms=3000

proxy.1.name=Velocity-A
proxy.1.host=127.0.0.1
proxy.1.port=25566

proxy.2.name=Velocity-B
proxy.2.host=127.0.0.1
proxy.2.port=25567

proxy.3.name=Velocity-C
proxy.3.host=127.0.0.1
proxy.3.port=25568
```

  -----------------------------------------------------------------------
  Property                            Meaning
  ----------------------------------- -----------------------------------
  `main.host`                         Address on which Main Proxy
                                      listens.

  `main.port`                         Public TCP port for incoming
                                      clients.

  `proxy-count`                       Number of backend entries.

  `balancing`                         Backend selection strategy; the
                                      prototype uses `least-connections`.

  `connect-timeout-ms`                TCP connection timeout for backend
                                      connection attempts.

  `health-check-interval-ms`          Interval between backend TCP health
                                      checks.

  `proxy.N.name`                      Human-readable backend name.

  `proxy.N.host`                      Backend host/IP.

  `proxy.N.port`                      Backend TCP port.
  -----------------------------------------------------------------------

Backend numbering starts at `1` and continues up to `proxy-count`.

## Run

Place `proxy.properties` beside the JAR, then run:

``` bash
java -jar main-proxy.jar
```

Use the actual JAR filename if it differs. Clients connect to the
address and port configured by `main.host` and `main.port`.

## How balancing works

The current `least-connections` strategy selects a healthy backend with
the smallest number of active connections relayed by Main Proxy. If
multiple backends have the same count, selection rotates between tied
candidates.

These values are **active TCP relay connections**, not authoritative
Minecraft player counts queried from Velocity/BungeeCord/Waterfall. A
connection may not always correspond one-to-one with a fully logged-in
player.

## Health checks

Main Proxy periodically attempts a TCP connection to each backend
endpoint. A backend that cannot be reached is treated as unavailable for
selection until a later check succeeds.

A successful TCP connection only confirms that something accepts
connections on that port. It does not verify Minecraft login,
forwarding, plugin compatibility, or server health beyond TCP
reachability.

## Network and security guidance

-   Keep downstream proxy listener ports private. Prefer loopback
    (`127.0.0.1`) when Main Proxy and the downstream proxies run on the
    same machine.
-   If they run on different machines, firewall backend ports so only
    the Main Proxy host can reach them.
-   Do not expose backend proxy ports publicly as an alternative player
    entry point.
-   Configure the downstream proxy's forwarding mode and any required
    secret according to that proxy's own documentation. Main Proxy does
    not add or rewrite Minecraft player identity/forwarding data.
-   Test the complete login path before production use.

## Current limitations

-   This is an early prototype, not a production-certified load
    balancer.
-   It does not parse Minecraft packets or query downstream proxy player
    counts.
-   It does not automatically edit Velocity, BungeeCord, or Waterfall
    configuration files.
-   Forwarding/authentication compatibility must be configured and
    validated separately.
-   TCP health checks do not prove that a backend can complete a
    Minecraft login.
-   Load testing, long-running stability testing, and security review
    are still required.

## Hybrid Core

Main Proxy is intended to remain independently runnable. A future Hybrid
Core integration may automate its installation and configuration, but
this repository's standalone prototype does not require Hybrid Core and
does not modify Hybrid Core or its mobile app.

## License

Add the project's chosen license before public distribution.
