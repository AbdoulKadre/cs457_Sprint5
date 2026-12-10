# Sprint 5 Report – Tic-Tac-Toe 

**Author:** Abdoul Kadre Tiemtore · **Video:** https://youtu.be/ns5z7oHCZIs

**Topology:** AT-R1 router · AT-H1 Client 1 (Gi0/1, 192.168.10.x) · AT-H2 Client 2 (Gi0/2, 192.168.11.x) · AT-H0 Game Server (Gi0/3, 192.168.20.100) · External Connector (Gi0/0, NAT)

---

## Part A – Impairment & Reconnection Testing

### A1. Link Condition
Applied to **AT-R1 Gi0/3 ↔ AT-H0**: **150 ms latency, 20 ms jitter, 10 % loss**.


### A2. Wireshark Analysis (`sprint_5_degraded_network.pcap`)

| Behavior | Filter | Finding |
|---|---|---|
| Retransmissions | `tcp.analysis.retransmission` | Lost game frames were resent by TCP after the timeout. 
| Duplicate ACKs | `tcp.analysis.duplicate_ack` | Few appear, because the game sends small messages one at a time |

### A3. Reconnection Logs
[WARNING] [DISCONNECT] Connection to 192.168.10.2:59436 lost abruptly: ConnectionResetError: [Errno 104] Connection reset by peer
04:58:04 [WARNING] [STATE PRESERVED] 'Kadre' is TEMPORARILY_DISCONNECTED (CLIENT_DISCONNECTED); holding board=['XX.', '.O.', '...'] scores={'Kadre': 0, 'Maddie': 0} turn=Maddie; grace timer 60s started
04:58:05 [INFO] FSM PLAYER_TURN -> WAITING_FOR_RECONNECT ('Kadre' dropped, waiting 60s)
04:58:05 [INFO] Closed connection 192.168.10.2:59436
04:59:05 [WARNING] [GRACE EXPIRED] 'Kadre' did not reconnect within 60s
04:59:05 [INFO] FSM WAITING_FOR_RECONNECT -> GAME_OVER ('Kadre' never returned; Maddie wins by forfeit)
04:59:05 [INFO] FSM GAME_OVER -> WAITING_FOR_PLAYERS (room cleared, ready for a new game)
04:59:05 [INFO] Closed connection 192.168.11.2:40308
05:00:30 [INFO] Accepted TCP connection from 192.168.10.2:55448
05:00:30 [INFO] <- 192.168.10.2:55448 CONNECT 
05:00:30 [INFO] Player 1 'Kadre' joined as X; waiting for Player 2
05:02:07 [INFO] Accepted TCP connection from 192.168.11.2:57420
05:02:07 [INFO] <- 192.168.11.2:57420 CONNECT 
05:02:07 [INFO] Player 2 'Maddie' joined as O
05:02:07 [INFO] FSM WAITING_FOR_PLAYERS -> GAME_START (two players connected, roles assigned)
05:02:07 [INFO] FSM GAME_START -> PLAYER_TURN (GAME_START sent, Kadre (X) to move)
05:02:30 [WARNING] 192.168.10.2:55448 timed out on their turn
05:02:30 [WARNING] [STATE PRESERVED] 'Kadre' is TEMPORARILY_DISCONNECTED (CLIENT_DISCONNECTED); holding board=['...', '...', '...'] scores={'Kadre': 0, 'Maddie': 0} turn=Kadre; grace timer 60s started
05:02:30 [INFO] FSM PLAYER_TURN -> WAITING_FOR_RECONNECT ('Kadre' dropped, waiting 60s)
05:02:30 [INFO] Closed connection 192.168.10.2:55448
^C05:02:48 [INFO] Ctrl+C received, shutting down server.

---

## Part B – Architecture & Retrospective

### B1. Concurrency: Threads
Each client gets its own thread. All game state lives in one `GameFSM`, protected by a single `threading.Lock`. The 60 s grace period is a `threading.Timer`.
**Why not selectors:** threads are simpler for a 2-player, turn-based game. The trade-off is one thread per client and the need for a lock. `selectors` would scale better but needs a more complex non-blocking design.

### B2. Libraries
| Library | Why |
|---|---|
| `socket` | TCP connections, DNS lookup, keepalive, RST on Ctrl+C |
| `threading` | Client threads, `Lock`, `Event`, grace `Timer` |
| `json` | Message envelope format |
| `argparse` | `-i`, `-p`, `-n` options |
| `logging` | Timestamped server logs |
| `struct` | Packs the `SO_LINGER` setting |

### B3. Retrospective
**Went right:** clear JSON protocol, an FSM design that made reconnect easy to add, and one router providing routing, DHCP, DNS and NAT. TCP hid packet loss from the game.
**Could improve:** 
