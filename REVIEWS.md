# Reviews

Every finding of the independent reviews, whether it was valid, and the fix.
Reviewers were fresh agents (Opus 5.5, effort xhigh) that got only the
task's Context and Requirements, the branch and the diff range. Full reports
were kept outside the repo.

## Feature review: key exchange (`a409ba9..e2cb3a0`)

No critical or major findings. The reviewer confirmed the version 1 exchange
against the 1.5.0 client (`key_exchange()`, common.rs:2157), version 0 for
1.4.x, no exchange on 21115/console/WebSocket, and both switches.

| # | Finding | Verdict | Fix |
|---|---|---|---|
| KX-1 | The offer is sent before the client speaks. The controlled side's short-lived plaintext connections (TCP punch `PunchHoleSent`, `LocalAddr`) close without reading it, so the close becomes a TCP reset; on packet loss, or on a server OS that drops unread data on a reset (Windows), the message can be lost. Proven: 100/100 such closes were resets with `SECURE_TCP=Y`, 0/100 with `N`. | Valid (minor) | `3b49556`: hbbs waits up to 100 ms for the client to speak first and only then offers the exchange. Test `speaking_first_gets_no_offer`. |
| KX-2 | Docs overstate `SECURE_TCP=N` ("restores the old behavior", but the 64 KiB frame limit stays), and with `-k <public key>` the switch has no effect without any hint. | Valid (minor, docs) | `3b49556`: docs corrected, warning logged at start. Test `without_a_private_key_nothing_is_offered`. |
| KX-3 | Test gaps: no test where the controlled side drops its socket right after sending; `LocalAddr` and `RelayResponse` to an encrypted controller untested; the test client's handshake is a hand-written copy that could drift. | Valid (minor) | `3b49556`: tests for drop-without-read on the TCP punch, `LocalAddr` and `RelayResponse` paths. The copy is checked against the real 1.5.0 client in the lab (WebRTC needs version 1). |

## Feature review: IPv6 (`e2cb3a0..1eebd55`)

| # | Finding | Verdict | Fix |
|---|---|---|---|
| IPV6-1 | 1.4.x controllers send `socket_addr_v6` even when they force a relay (`/r`, force-always-relay, proxy; 1.4.9 client.rs:451). hbbs forwarded it without `force_relay`, so the controlled side started IPv6 and the session could go direct, bypassing the relay. | Valid (major) | `b5207d7`: no v6 and no `udp_port` when `force_relay` is set. Test `controller_forced_relay_drops_v6_and_udp`. |
| IPV6-2 | The v6 address is chosen by the controller and the peer sends punch probes to it; non-global targets (`::1`, `fe80::`, `ff02::1`, ULA, NAT64, v4-mapped) and unlimited requests were forwarded. | Valid (major) | `b5207d7`: only global unicast (2000::/3) with a port, at most 60 per controller IP in a burst (1/s). Residual risk documented in `docs/modern-transports.md` §3.1a. Tests `only_global_v6_targets_are_forwarded`, `v6_forwards_are_limited_per_controller`. |
| IPV6-3 | A 1.4.x controller's IPv6 attempt (`punch_udp`, 20 s) holds up the relay fallback (`select_ok` waits for all attempts) when IPv6 does not work; the original server never forwarded v6, so relay came sooner. Verified in 1.4.9 client.rs:4309 and common.rs:2508. | Valid (minor) | `b5207d7`: controller v6 only forwarded from version 1.5.0 on (overflow-free version parsing). Test `v6_only_from_controllers_since_1_5_0`. |
| IPV6-4 | Test gaps: no `force_relay` case, no non-global targets, `drop(ws.next())` did nothing. | Valid (minor) | `b5207d7`: tests added, dead line removed. |

## Feature review: WebRTC (`1eebd55..d86ba5a`)

No critical or major findings. The reviewer confirmed offer/answer placement,
the session key derivation (DTLS fingerprint of the offer), ICE routing in
both directions, the kept controller connection and the same-intranet case
against the 1.5.0 client.

| # | Finding | Verdict | Fix |
|---|---|---|---|
| WEBRTC-1 | The per-IP route limit compares full IPv6 addresses, so one host with a /64 could fill all 10,000 routes (WebRTC/UDP off for everyone, failing closed); the 120 s lifetime is per route, a new request opens a new one. | Valid (minor) | `5fcae81`: routes counted per /64 for IPv6. Docs state that a new request opens a new route. Unit test `route_limit_counts_an_ipv6_prefix_as_one_controller`. |
| WEBRTC-2 | A controlled 1.5.0 client without the server's key aborts before sending its answer (`secure_tcp_required(...)?`, rendezvous_mediator.rs:1172). With WebRTC on and TCP punch off on the controller (no fallback round), the connection fails where the original server relayed. Verified in the client code. | Valid (minor) | `5fcae81`: from the third re-sent request without any reply, the offer is dropped, so the peer answers with a plain punch and the controller can relay. Tests `unanswered_retries_lose_the_offer`, `answered_retries_keep_the_offer`. Documented that WebRTC needs the key on both sides. |
| WEBRTC-3 | The design doc claims a checked decoder for network addresses, but `PunchHoleSent`, `LocalAddr` and `RelayResponse` still used `AddrMangle::decode` (panics on overflow in debug builds; wraps in release). It also described `UDP_PUNCH` before it existed at that commit. | Valid (minor) | `5fcae81`: those three paths use the checked decoder. `UDP_PUNCH` was implemented in `88db509`. |
| WEBRTC-4 | Test gaps: no IPv6 controller (18-byte addresses), re-sent requests only unit-tested, no `IceCandidate` on the WebSocket port, no IPv6 route-limit case, no real-client run. | Valid (minor) | `5fcae81`: tests `ipv6_controller_gets_answer_and_ice`, `answered_retries_keep_the_offer`, `websocket_ice_candidate_closes_as_before`, the /64 unit test. Real clients: lab (see REPORT.md). |

## Feature review: UDP hole punching (`d86ba5a..88db509`)

No critical or major findings. The reviewer confirmed: UDP `TestNatResponse`
carries only the port (no `ConfigUpdate`, at most 7 bytes), `udp_port` is
passed through, three UDP `PunchHoleSent` copies yield exactly one
`PunchHoleResponse { is_udp }` over the controller's TCP connection, nothing
goes back over UDP, and the licence key gates every route.

| # | Finding | Verdict | Fix |
|---|---|---|---|
| UDP-1 | A full limiter table (65,536 sources, fillable from one IPv6 /48 without spoofing) makes every packet from a new source scan the whole table (355 µs vs 88 ns measured) in the single I/O loop. | Valid (minor) | `da09859`: the sweep runs at most once per refill time. Unit test checks that a second sweep within that time is skipped. |
| UDP-2 | One /64 could fill the route table (per-address limit), and each new route counted the whole table under the lock. | Valid (minor); the /64 part was already fixed by WEBRTC-1 | `da09859`: per-source counters instead of a scan, sweeps at most once per second. Remaining exhaustion needs thousands of open TCP connections from many /64s (documented in DECISIONS.md). |
| UDP-3 | A UDP `PunchHoleSent` from another host than the registration (NAT pool, multi-WAN) was dropped entirely, WebRTC answer included, while the TCP path accepts the same answer from any IP. A controller without a fallback round got no reply until its retries ran out. | Valid (minor) | `da09859`: answered without `is_udp`. Test `hole_sent_from_another_host_is_not_punched`. |
| UDP-4 | Docs claim "UDP works" for 1.4.9, but 1.4.1-1.4.9 may send a `udp_port` taken from STUN on another socket. | Valid (docs) | `da09859`: docs corrected; the unchanged fallback round covers it. |
| UDP-5 | The `.dockerignore` repair is hidden in the UDP commit, so reverting that commit would break the Docker build again. | Valid (hygiene) | Not rewritten: the branch history stays; the commit message names the change. Switching UDP off is done with `UDP_PUNCH=N`, not a revert. |
| UDP-6 | Test gaps: UDP + WebRTC in one round, licence key with `udp_port`, a 1.4.0 controlled side answering over TCP, limiter cost. | Valid (minor) | `da09859`: tests `udp_ipv6_and_webrtc_in_one_round`, `wrong_licence_key_opens_no_udp_route`, `old_controlled_side_answers_over_tcp`, sweep unit test. |

## Final review loop

### Round 1 (`873230e..1a5c571`)

No critical or major findings. Confirmed: key exchange v0/v1 against
1.5.0/1.4.9/1.4.0, session key derivation, field numbers, older clients skip
the extra `KeyExchange`, licence key on every new path, bounds, logging, no
`unwrap()` on network data.

| # | Finding | Verdict | Fix |
|---|---|---|---|
| FINAL-1-1 | The 100 ms offer delay is shorter than a retransmission of the controlled side's lost first segment (200 ms minimum RTO), so under packet loss the offer can still meet the closed socket and the reply is reset away. | Valid (minor) | `79080f9`: delay raised to 500 ms (documented cost: 500 ms for key-exchanging connections). |
| FINAL-1-2 | About 2000 spoofed `TestNatRequest`s per second keep the global budget empty, so genuine controllers get no answer and lose UDP punching (fail closed). Proven with 15,000 loopback sources. | Valid (minor) | `79080f9`: sources with an open TCP connection to hbbs (address proven) skip the global budget; global limit configurable (`UDP_TEST_NAT_LIMIT`). Test `connected_controllers_keep_their_nat_test` (fails without the fix). |
| FINAL-1-3 | The switches only turn off on `N`; `false`, `0`, `no`, `off` silently leave a feature on. | Valid (minor) | `79080f9`: those values turn it off, other values log a warning. Tests `switch_values_*`. |
| FINAL-1-4 | Docs claim clients that skip the exchange "send at once", but 1.5.0 controllers wait up to ~400 ms for their UDP NAT test and may see the offer first; no test covered that order. | Valid (docs/test) | `79080f9`: docs corrected, test `offer_after_half_a_second_then_plaintext`. |

### Round 2 (`873230e..a7de31a`, now including the lab)

No critical or major findings. Confirmed again: key exchange, IPv6, WebRTC,
UDP paths against 1.5.0/1.4.9/1.4.1/1.4.0; the differential test passes
against the original binary; licence key, logging, robustness, database and
key files unchanged.

| # | Finding | Verdict | Fix |
|---|---|---|---|
| FINAL-2-1 | (a) The limiter checks "table full" before `proven`, and spoofed sources get entries even when the global budget is empty, so a ~33k pps spoofed flood keeps the table full and refuses proven controllers too. Proven with a unit test. (b) The client starts its UDP NAT test before the TCP connect and waits only rtt/2 afterwards, so under a flood high-latency controllers are not rescued. | (a) Valid (minor); (b) valid, residual | `9c6f140`: unproven new sources only get an entry while the global budget has tokens (table can no longer be filled by spoofing); proven sources skip the full check. Unit tests `spoofed_sources_cannot_fill_the_test_nat_table`, `source_table_is_bounded`; test `nat_test_retry_after_the_connect_is_answered` in the client's order. (b) documented as residual risk (falls back to TCP/relay, the original behavior). |
| FINAL-2-2 | One licence holder with an IPv6 /48 can fill the global route table (157 /64s × 64 routes) and the IPv6-forward limiter table, so other users get no UDP/WebRTC/IPv6. Proven with a unit test. | Valid (minor) | `9c6f140`: a full route table evicts the oldest route of the source with clearly the most routes; the IPv6 forward limiter (licensed, non-spoofable sources) lets unknown sources pass when full. Unit test `a_full_table_takes_from_the_heaviest_source`. |
| FINAL-2-3 | 500 ms is not enough on high-latency lossy links: the first RTO after the handshake is about 3 × RTT, so for RTT above ~250 ms the offer can still win and reset the reply; the doc's timing argument was wrong. | Valid (minor) | `9c6f140`: delay = 4 × kernel-measured handshake RTT + 100 ms (500 ms to 3 s, `TCP_INFO`), docs corrected. Unit tests `kx_offer_delay_follows_the_round_trip`, `tcp_rtt_reads_the_handshake`. |
| FINAL-2-4 | The lab never runs a real 1.4.0 client, although 1.4.0 has its own code paths. | Valid (test gap) | `a9745e1`: lab cases `client-1.4.0`, `baseline-client-1.4.0`, `mixed-1.4.0-controller`, `mixed-1.4.0-controlled` (signed-in clients need an API server and are covered by the integration tests only). |

### Round 3 (`873230e..d594b75`)

No critical or major findings.

| # | Finding | Verdict | Fix |
|---|---|---|---|
| FINAL-3-1 | `udp_port` was forwarded from 1.4.1 controllers. 1.4.1 has a single round (no parallel TCP fallback, verified: `_start_inner` appears only from 1.4.2), its UDP attempt (`punch_udp`, 20 s) ignores the connect timeout, and the controlled side does no TCP punch once it has a `udp_port`: a working TCP punch could turn into a relay after ~20 s. | Valid (minor) | `c163c9e`: `udp_port` (like IPv6) only from controllers 1.5.0 or newer; all 1.4.x controllers get the original behavior. Tests `udp_only_from_controllers_since_1_5_0` and the differential test `new_fields_from_1_4_controllers_match_the_original`. |
| FINAL-3-2 | A failed UDP `TestNatResponse` send stays queued in the framed socket (tokio-util `UdpFramed`) and makes every later UDP send fail until the socket is recreated; a spoofed source the kernel refuses could keep peer sends broken. Proven with a unit test. | Valid (minor) | `c163c9e`: the reply is written straight to the socket (`try_send_to`), outside the queue. Unit test `a_failed_udp_reply_does_not_block_the_socket` (with the framed send as control). The same pre-existing behavior of the unchanged `Data::Msg` path is noted in DECISIONS.md and REPORT.md. |

### Round 4 (`873230e..06adbbc`)

No critical or major findings.

| # | Finding | Verdict | Fix |
|---|---|---|---|
| FINAL-4-1 | Flaky test: a UDP NAT test sent right after the TCP connect can be handled before the server registers the connection as proven (2 of 4 runs failed for the reviewer). Real clients retry every 20-200 ms. | Valid (test) | `e58b5cf`: the host is counted on accept instead of in the spawned task; the tests retry or wait like the client. |
| FINAL-4-2 | The security design says forwarded IPv6 targets get probes only for 3 s because only 1.5.0 controllers are served; but the probes come from the controlled peer (20 s for 1.4.x) and the version is self-reported. | Valid (docs) | `e58b5cf`: §3.1a corrected (3 s or 20 s, the real bounds, the version check is a compatibility measure). |
| FINAL-4-3 | The comparison tests with the original hbbs pass silently ("skipped") in a plain `cargo test` without `HBBS_BASELINE_BIN`. | Valid (test gap) | `e58b5cf`, `7356f3f`: `#[ignore]` with a reason in a plain run, they fail when run without the binary; `run-all-tests.sh` runs them with `--ignored` and checks their output. |

### Round 5 (`873230e..f2113fc`)

No critical or major findings. The reviewer also fuzzed UDP and TCP (plaintext, v0, v1) against the debug build: no crash or panic.

| # | Finding | Verdict | Fix |
|---|---|---|---|
| FINAL-5-1 | The IPv6 forward limit counts only per controller: several licensed controller IPs (or /64s) can all name the same victim address, and every forward makes a peer probe it (19 probes over 3 s for 1.5.0, up to 100 over 20 s for 1.4.x). Proven: 3 sources × 60 = 180 forwards in 0.09 s. | Valid (minor) | `e1d620e`: a second limiter per target /64 (burst 60, 1/s), refusing unknown targets when full. Test `v6_forwards_are_limited_per_target`. |
| FINAL-5-2 | The NAT-test budget is charged per datagram; a client's test costs 5-7 answers, so a few controllers behind one public IP (office, CGNAT) run out after ~3 attempts and silently lose UDP punching. Proven: answers per attempt [7, 7, 7, 5, 2]. | Valid (minor) | `e1d620e`: per-IP budget raised to burst 60, 30/s (still one small answer per request, global cap unchanged). |
| FINAL-5-3 | Proven sources are still inserted into a full NAT-test limiter table, so it can grow past 65,536 (bounded only by open TCP connections); the doc's "fail closed" and table size were inaccurate. | Valid (minor) | `e1d620e`: no insertion past the cap; a proven source is then held to the global budget. Unit test in `source_table_is_bounded`; docs corrected. |

### Round 6 (`873230e..b905940`)

No critical or major findings; one minor. The reviewer also fuzzed all new message types over UDP, plain TCP and encrypted TCP (v0/v1): no crash, no panic.

| # | Finding | Verdict | Fix |
|---|---|---|---|
| FINAL-6-1 | A 1.5.0 controller's `udp_port`/IPv6 reach a 1.4.1-1.4.9 controlled side, which then punches UDP only (no TCP punch) with probes 1.5.0 does not answer (`RDP?`/`RDP!` are new in 1.5.0): the round ends on the relay after ~3 s instead of the original TCP punch; the parallel TCP round usually wins, but not if TCP punching takes longer. Verified in the client code. | Valid (minor) | `8c1a1ff`: hbbs remembers (in memory) a peer whose reply from its registered host reports a version below 1.5.0 and then withholds `udp_port` and IPv6 from it. Test `legacy_controlled_side_gets_no_udp_port_after_its_reply`. Residual: the first contact after a server start (documented). |

### Round 7 (`873230e..2024e5a`)

The reviewer could not deliver its report (the environment refused the report file and its reply was withheld). Its throwaway tests in its own work directory (`tests/rv_backlog.rs`) showed what it probed; I verified the mechanism myself:

| # | Finding | Verdict | Fix |
|---|---|---|---|
| FINAL-7-1 | A WebRTC route keeps the controller's sink, and every reply for that controller address (forgeable `PunchHoleSent`/`RelayResponse`, anyone can send them) was sent to it; waiting for the sink had no time limit. With a controller that stops reading, forged replies pile up as spawned tasks (memory) and as blocked connections (file descriptors). Reproduced: a kept sink delivered 6 responses for 6 replies. | Valid (minor) | `cb39d26`: a kept sink serves one response, then only the route's ICE candidates; the 3 s timeout covers waiting for the sink. Test `a_kept_connection_serves_one_response` (failed before the fix). |
| — | The reviewer's third probe (UDP bytes sent to a never-answering peer per TCP request) shows about 1:1 bytes, no amplification. | Not a finding | — |

### Round 8 (`873230e..7ec6255`), last round

No critical or major findings; two minor ones, both proven by the reviewer. The safety cap of 8 rounds is reached, so the fixes for them were not reviewed independently again (they have regression tests and passed all three test levels).

| # | Finding | Verdict | Fix |
|---|---|---|---|
| FINAL-8-1 | Anyone can flip a peer's legacy mark with a forged reply: `note_peer_version` ran for replies over WebSocket (address from `X-Real-IP`) and for replies to no pending request, and `same_host` trusts a whole IPv4 address or /64. Effect: UDP and IPv6 to a 1.5.0 peer switched off (downgrade to the original behavior), or on for a 1.4.x peer. | Valid (minor) | `b02ce34`: learned only from replies to a waiting controller, over plain TCP or a claimed UDP route, never over WebSocket. Test `forged_replies_do_not_mark_a_peer_legacy`. Remaining: a sender on the peer's own public IP/64 who knows a waiting controller's address could still set it (downgrade only). |
| FINAL-8-2 | Candidates over the per-route budget (128 frames = 64 distinct candidates, sent twice) counted as misses; a host with more than ~72 candidates got the controller's signalling connection closed. | Valid (minor) | `b02ce34`: over-budget candidates are dropped quietly; only unmatched ones count as misses. Docs corrected. Test `over_budget_candidates_keep_the_connection`. |

**Loop result:** 8 rounds. Valid findings per round: 4, 4, 2, 3, 3, 1, 1 (reconstructed), 2, all minor; no round was free of findings, so the loop ended at the cap, as specified.

## Extra full reviews (requested by the user)

After the loop, the user asked for two more independent full reviews of
`873230e..baf26f6`, with the same brief and the same rules as the loop
reviewers: one by GPT 6.1 Sol (reasoning effort xhigh), one by a fresh
Opus 5.5 (effort xhigh).

### GPT 6.1 Sol (`873230e..baf26f6`)

Two findings, both proven with integration tests against hbbs with a licence
key set. The four reproduction tests fail since the fix.

| # | Finding | Verdict | Fix |
|---|---|---|---|
| GPT-1 | Anyone who knows a waiting controller's TCP address and the target id could reply first. A UDP `PunchHoleSent` from any host used up the route (answered without `is_udp`, see UDP-3), and a TCP reply from any host, even plaintext and without the licence key, could carry the WebRTC answer to an encrypted controller. The peer's real reply was then dropped. | Valid; minor rather than major: the attacker needs the controller's ephemeral TCP address at the right moment, and the controller still checks the peer's signed key, so the result is one failed transport attempt | `0e0e0e3`: a UDP `PunchHoleSent` from another host than the peer's registration is ignored and leaves the route open (this reverses UDP-3, see DECISIONS.md). The WebRTC answer only passes from the peer's registered host, never over WebSocket. Tests `hole_sent_from_another_host_is_ignored`, `answer_only_from_the_peer_host`. Remaining, as with the original server: a TCP reply from anywhere still reaches the controller, without answer or IPv6 address, and uses up its one response. |
| GPT-2 | The peer's `socket_addr_v6` in `PunchHoleSent`, `LocalAddr` and `RelayResponse` went back to the controller with only the address check: also past `ALWAYS_USE_RELAY` (`PunchHoleSent`, `LocalAddr`), to 1.4.x controllers, and without the per-target limit. A modified peer could make controllers probe a chosen IPv6 host, or learn a relayed controller's IPv6 address. Proven: 80 replies naming one target forwarded to 1.4.9 controllers in under a second. | Valid (major: forced relay bypass) | `0e0e0e3`: the peer's IPv6 address goes back only where the controller's went to the peer (recorded in the route), only from the peer's registered host, and counts against the per-target limit. 1.4.9 and 1.5.0 peers only report one in that case, so genuine clients lose nothing. Tests `forced_relay_drops_v6`, `v6_reply_needs_the_controllers_v6_forwarded`, `v6_reply_only_from_the_peer_host`, `v6_replies_are_limited_per_target`. |

### Opus 5.5 (`873230e..baf26f6`)

No critical or major findings; four minor ones, three of them proven with
probe tests. The reviewer confirmed the key exchange, the offer delay,
WebSocket and port 21115 unchanged, WebRTC session binding and the one
response per kept connection, UDP without any UDP reply, the licence key on
every route, no panics on network data and no sensitive logging.

| # | Finding | Verdict | Fix |
|---|---|---|---|
| OPUS-1 | A 1.4.x controlled peer whose replies leave from another IP than its registration (multi-WAN, NAT pool, v4/v6 mix) is never marked legacy, so 1.5.0 controllers keep sending it `udp_port` and IPv6; the docs said this only happens before its first reply. Proven with replies from 127.0.0.3. Suggested: set the mark from any host, clear it only from the registered one. | Valid (docs); the suggested fix not adopted | `ad34574`: docs and DECISIONS.md corrected. Setting the mark from any host would let any licensed client keep a 1.5.0 peer downgraded by forging replies to its own route, which FINAL-8-1 closed. The parallel TCP round still carries such connections; with TCP punching switched off on the controller, the original server does not TCP punch either. |
| OPUS-2 | Anyone with the licence key can use up the IPv6 per-target budget of a victim's /64 (60, then 1/s) and so switch its IPv6 P2P off. Proven: after 61 foreign requests the victim's request went without its address. | Valid (minor) | `69e5c8e`: a target in the sender's own /64 counts only against the sender's budget, so a controller that reaches hbbs over IPv6 keeps its IPv6 P2P. Unit test `ipv6_targets_are_limited_unless_they_are_the_senders_own`. The suggested per-pair limit was not adopted: it needs a larger per-target cap and would weaken FINAL-5-1. Remaining: a controller on IPv4 can still be hit (only IPv6 P2P is lost). |
| OPUS-3 | The docs say WebRTC needs the key on both sides, but with `udp_port` the 1.5.0 controlled side puts its answer into the UDP `PunchHoleSent` without a key exchange; the answer also crosses to hbbs in plaintext, which the security section did not mention. | Valid (docs) | `ad34574`: docs corrected, the plaintext UDP answer stated as a property of the client. |
| OPUS-4 | A `RequestRelay` of ~65.5 KB (within the 64 KiB frame limit, beyond the 65,507-byte datagram limit) fails with EMSGSIZE; the framed socket keeps the frame and the main loop has to rebuild the UDP socket, losing replies meanwhile. Pre-existing (873230e had no frame limit at all). Proven from the log. | Valid (minor, pre-existing) | `2c63b33`: every message forwarded to a peer is written straight to the socket, like the NAT-test answer. Unit test `an_oversized_forward_does_not_block_the_socket` (fails with the old path). |

While checking these fixes, one test failed once at its connect. The cause
was in the test harness: hbbs binds port - 1 and port + 2 besides its port,
but only the port itself was locked, so two tests starting at once could
share a port through SO_REUSEPORT. `6110463` picks ports in aligned blocks
of four. This is a likely cause of the one sporadic comparison test failure
seen earlier.

## Upstream PR review (rustdesk/rustdesk-server#734)

The PR carries the code of this branch without the lab and these notes. Bots
reviewed it after the rebase onto upstream `08cd442` and the hbb_common bump
to `fae47e0` (client 1.5.1); the fixes came back here with `cherry-pick -x`.

| # | Finding | Verdict | Fix |
|---|---|---|---|
| PR-1 (Greptile) | `write_sink` encrypted a frame before the sink had room. A write cancelled by `SINK_SEND_TIMEOUT` in between used up a nonce without sending the frame, so the controller could decrypt nothing after it. | Valid (major), reproduced | `8d8c7a4`: wait for room, then encrypt and queue the frame at once. Test `a_timed_out_write_keeps_later_frames_decryptable`. |
| PR-2 (CodeRabbit) | The docs said WebRTC needs the key on both sides without saying why for the controlled side; the ICE row and the untrusted-input list were vague. | Valid (docs) | `1f165c5`: the controlled side needs the key for its TCP answer and its own candidates; the ICE row lists every dropped frame; `punch::decode_addr` named as the checked decode. |
| PR-3 (CodeRabbit) | The compat transcript printed `pk` and `RequestRelay` without the signed key and `secure`, so a change there would not show. | Valid (tests) | `e17ae53`: the transcript compares the signed id and key, and `secure`. |
| PR-4 (CodeRabbit) | The compat slow client slept a fixed time before it sent, which depended on timing. | Valid (tests) | `45d21ce`, `48448e8`: it waits for the `KeyExchange` offer where the server sends one, and past the offer delay where it does not. |

### Review after the rebase onto `691a45e` (client 1.5.5)

| # | Finding | Verdict | Fix |
|---|---|---|---|
| PR-5 (CodeRabbit) | An inherited alias such as `MAX-MESSAGE-KB=16` took precedence over the test's explicit `MAX_MESSAGE_KB=80`. | Valid, reproduced | `5fe76bb` removes inherited aliases of the test settings before applying overrides. |
| PR-6 (CodeRabbit) | A closed connection could pass the checks for a silent server. | Valid | `001d96d` requires the outer read timeout to expire and reuses the idle connection for the plaintext request. |
| PR-7 (CodeRabbit) | Any positive NAT port passed the compatibility comparison. | Valid | `fd9bd25` checks each reply against the requesting socket before recording the transcript. |
| PR-8 (CodeRabbit) | Forced relay and an invalid offer masked disabled transport switches. | Valid, verified by enabling each switch separately on one side | `6493ff5` uses an eligible request with the WebRTC test offer and checks forced relay separately. |

OPUS-4's workaround (`2c63b33`, own `send_udp`) is gone since `21e4580`:
hbb_common `fae47e0` includes rustdesk/hbb_common#628, so the framed socket
keeps no failed datagram and later sends are not blocked.

### CodeRabbit review of `6493ff5`

| # | Finding | Verdict | Fix |
|---|---|---|---|
| PR-9 | The compatibility client could skip an unsolicited key exchange when the switch was off. | Valid. The negative control with an unexpected offer now fails. | `24b193a` observes the socket directly over the maximum offer delay and reads the first reply without a filter. |
| PR-10 | Switching to relay-only mode left pending direct routes usable. | Valid. Existing peer-to-peer sessions are outside hbbs control. | `0ef48ef` serializes revocation with route creation. The console no longer treats the switch value as a relay host. |
| PR-11 | Overlapping forwarded WebSocket and native TCP addresses could share a sink entry. | Valid. | `878ccbf` reserves each address until its owner disconnects. The second connection cannot replace the sink or remove its route. |
| PR-12 | hbbs relied on the client to encrypt TCP signaling for WebRTC. | Valid. The UDP answer is a separate client protocol path. | `9063417` requires key exchange for offers, answers and candidates on TCP. |
| PR-13 | A rejected SDP answer or a cancelled write could consume the response slot. | Valid. The client leaves the punch loop on its first response, including a legitimate fallback without SDP. | `9063417` rejects unauthorized and oversized answers on active WebRTC routes. `bf3804e` reserves one response until enqueue and releases that reservation on earlier cancellation. Enqueue cannot prove receipt by the remote client. |
| PR-14 | Globally rejected UDP NAT requests spent per-source tokens. | Valid for an existing bucket. | `eacd2d5` checks global availability before debiting the shared local allowance. |
| PR-15 (Greptile) | A plaintext ICE keepalive closed the controller before the 30 s UDP route timeout. | Valid. The open-connection assertion reproduced the early disconnect at 20 s. | `f66ce29` uses key exchange v1, checks for EOF before and after the late reply and confirms that a fresh route works on the same connection. |

### CodeRabbit review of `f66ce29`

| # | Finding | Verdict | Fix |
|---|---|---|---|
| PR-16 | A reply approved before the peer lookup could be sent to a different connection that later acquired the same address. | Valid. The address identifies the waiting controller only at lookup time. | `0154d9e` captures the original sink and reserves its specific route before loading the peer key. The enqueue check rejects a replacement route even with identical addresses and grants. |
| PR-17 | A version hint for an unrelated peer behind the same NAT could change which transports the server offered. | Valid, including requests with no modern route. | `a5e2fe4` records the forwarded target and requires the named peer to match it. The shared-host regression test covers a legacy request. |
| PR-18 | A relay-only transition could leave an earlier UDP or IPv6 approval in flight during key lookup. | Valid. Removing the route alone missed pending work. | `0154d9e` checks the same live route after the sink becomes writable and serializes enqueue with revocation. Already queued frames cannot be recalled. |
| PR-19 | UDP admission consumed the answer even if the subsequent WebRTC write was cancelled before enqueue. | Valid. | `0154d9e` uses one reservation for TCP and UDP copies, released on cancellation or a failed enqueue. A successful enqueue still excludes duplicates. |
