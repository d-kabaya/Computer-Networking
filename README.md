# Computer Networking: Simple Lessons with Quizzes

Short, beginner-friendly lessons covering the **Basics**, **Internet**, **Data Link Errors**, **Data Link Flow** and **Routing** lecture decks. Each lesson explains one topic in plain language, with diagrams, worked examples and a quiz at the end.

> **How the quizzes work:** each answer is hidden inside a collapsible box. Try the question first, then click **"Show answer"** to check yourself.

## Lessons

Work through them in order. Each one builds on the last.

| # | Lesson | What you'll learn |
|---|---|---|
| 1 | [Network performance and delays](lessons/01-delays.md) | Bandwidth, transmission delay, propagation delay, RTT, bandwidth-delay product |
| 2 | [Switching and multiplexing](lessons/02-switching.md) | Circuit vs packet switching, datagram vs virtual circuit, store-and-forward, pipelining, statistical multiplexing |
| 3 | [Layers and encapsulation](lessons/03-layers.md) | OSI (7 layers), TCP/IP (4 layers), SDU / PCI / PDU |
| 4 | [Transport: UDP and TCP](lessons/04-transport.md) | Ports, UDP, TCP, MSS, the windows |
| 5 | [TCP congestion control](lessons/05-tcp-congestion.md) | Slow start, threshold, linear growth, timeouts, throughput |
| 6 | [IPv4 addressing](lessons/06-ipv4-addressing.md) | Binary, classes, special addresses, DNS / ARP, who assigns addresses |
| 7 | [Netmasks, subnetting and CIDR](lessons/07-subnetting.md) | ANDing, the 5-step method, broadcast, valid hosts, counting hosts and subnets |
| 8 | [Exam revision](lessons/08-exam-revision.md) | Every formula on one page, common traps, and a mixed final quiz |
| 9 | [Physical layer and bit errors](lessons/09-physical-layer-bit-errors.md) | Noise, transmission modes, FDM / TDM / statistical multiplexing, frame error probability |
| 10 | [Error detection and correction](lessons/10-error-detection-correction.md) | Repeating frames, single and 2-D parity, Hamming distance, the Hamming code |
| 11 | [CRC and framing](lessons/11-crc-and-framing.md) | Cyclic Redundancy Check, generator polynomials, flags, bit stuffing |
| 12 | [Naming, DNS, ARP and MAC addresses](lessons/12-naming-dns-arp.md) | Host names, DNS hierarchy, ARP cache and queries, proxy ARP, RARP |
| 13 | [Headers, layers revisited and IPv6](lessons/13-headers-layers-ipv6.md) | Why best effort, TCP header and window example, logical communication, fragmentation, IPv6 |
| 14 | [Exam revision quiz 2](lessons/14-exam-revision-quiz-2.md) | 52 mixed exam-style questions from the course tests, plus new variants |
| 15 | [Flow control, error control and ARQ](lessons/15-flow-error-control-arq.md) | ACK/NAK, T_F and a, Stop-and-Wait, sliding window, Go-back-n, Selective repeat |
| 16 | [Stop-and-Wait performance](lessons/16-stop-and-wait-performance.md) | Efficiency formulas, optimal timeout, worked Problem Set Stop and Wait |
| 17 | [Quiz practice: data link errors and flow control](lessons/17-quiz-practice-data-link-flow.md) | Hamming, CRC, path error, the size of the link a, and 24 true/false statements from the November quizzes |
| 18 | [Go-back-N and Selective Repeat](lessons/18-go-back-n-selective-repeat.md) | In-order vs stored frames, NAK k, Go-back-N efficiency, comparing all three ARQ schemes |
| 19 | [HDLC, LLC, Ethernet and Token Ring](lessons/19-hdlc-llc-multi-access.md) | HDLC frames and Go-back-7, LLC vs MAC, CSMA/CD, minimum frame size, Ethernet frame, token passing |
| 20 | [Wi-Fi (802.11) and the data link summary](lessons/20-wifi-802-11.md) | BSS, SSID, AP, ESS, ACKing every frame, DCF/PCF/HCF, hidden and exposed nodes |
| 21 | [Routing basics and distance-vector](lessons/21-routing-distance-vector.md) | Broadcast vs point-to-point, routers, least-cost routing, the Bellman-Ford update rules, count-to-infinity |
| 22 | [Link-state routing and Dijkstra](lessons/22-routing-link-state.md) | Link costs, link-state packets and flooding, the database, Dijkstra step by step, routing tables, OSPF |
| 23 | [Bridges, repeaters and the module summary](lessons/23-bridges-repeaters.md) | Repeater vs bridge vs router, transparent (learning) bridges, FDB, spanning tree, source routing |

## Study tips

1. **One lesson at a time.** Don't move on until the quiz feels easy.
2. **Write the working out.** Most marks come from method: tables for TCP, the 5 steps for subnetting.
3. **Redo the quizzes** a few days later without looking at the answers.
4. **Check the units:** bits vs bytes, ms vs µs. This is the most common way to lose marks.

## About

Explanations are based on the course lecture slides ("2025-1 Basics", "2023-2 Internet", "2023-3 Data Link Errors", "2023-4 DataLink Flow" and "2024-5 Routing") and the course quiz and test solutions. Anything that goes beyond the slides is marked **Beyond the notes**.

## Printable resources

| File | What it is |
|---|---|
| [Networking_Cheat_Sheet.pdf](resources/Networking_Cheat_Sheet.pdf) | 6-page cheat sheet: formulas and definitions for Basics and Internet (pages 1–2), Data Link (3–4), and ARQ, LANs and routing (5–6) |
| [Network_Basics_Questions.pdf](resources/Network_Basics_Questions.pdf) | 24 exam-style questions, one of every Network Basics calculation type, with an answer key |
| [Internet_Questions.pdf](resources/Internet_Questions.pdf) | 21 exam-style questions, one of every Internet (addressing and subnetting) type, with an answer key |
| [Physical_DataLink_Questions.pdf](resources/Physical_DataLink_Questions.pdf) | 29 exam-style questions, one of every Physical and Data Link (errors) type, with an answer key |
| [Flow_Error_Control_Questions.pdf](resources/Flow_Error_Control_Questions.pdf) | 25 exam-style questions, one of every Data Link Flow and Error Control type (Stop-and-Wait, Go-back-N, Selective Repeat, Ethernet, HDLC), with an answer key |
| [Networking_Practice_Set.pdf](resources/Networking_Practice_Set.pdf) | 18 mixed practice questions with an answer key |
| [IP_Addressing_Practice.pdf](resources/IP_Addressing_Practice.pdf) | 25 addressing and subnetting questions with an answer key |
| [Hops_and_Pipelining.pdf](resources/Hops_and_Pipelining.pdf) | Store-and-forward and pipelining, with diagrams |
| [Valid_Host_Q14.pdf](resources/Valid_Host_Q14.pdf) | How to tell a valid host from a subnet or broadcast address |
| [Errors_1_Worked_Solutions.pdf](resources/Errors_1_Worked_Solutions.pdf) | Problem Set Errors 1: frame and packet error probability |
| [Errors_2_Worked_Solutions.pdf](resources/Errors_2_Worked_Solutions.pdf) | Problem Set Errors 2: Hamming distance, CRC, bit stuffing, Hamming code |
| [Stop_and_Wait_Worked_Solutions.pdf](resources/Stop_and_Wait_Worked_Solutions.pdf) | Problem Set Stop and Wait: efficiency and maximum BER |
| [ARQ_Ethernet_Broadcast_Worked_Solutions.pdf](resources/ARQ_Ethernet_Broadcast_Worked_Solutions.pdf) | Problem Set ARQ, Ethernet and Broadcast: Go-back-N, HDLC S-frames, contention, minimum Ethernet frame, CRC check, slotted collisions |
| [Routing_Solutions.pdf](resources/Routing_Solutions.pdf) | Problem Set Routing: topologies, bridges and FDBs, OSI layers, least-cost, distance-vector vs link-state, table updates |
| [Dijkstra_Practice.pdf](resources/Dijkstra_Practice.pdf) | Two link-state networks to run Dijkstra on, with step tables, trees and routing tables in the answer key |
| [Distance_Vector_Practice.pdf](resources/Distance_Vector_Practice.pdf) | Three distance-vector table updates, including two updates in a row, with a row-by-row answer key |
| [Link_State_Practice.pdf](resources/Link_State_Practice.pdf) | Three link-state questions: link-state packets, Dijkstra from a diagram and from a database only, and a link failure |
| [Network_Topologies.pdf](resources/Network_Topologies.pdf) | Star, mesh, ring, bus, tree, intersecting rings and irregular topologies with diagrams: message paths, failures, link counts and a full comparison |
| [Data_Link_Practice_Set.pdf](resources/Data_Link_Practice_Set.pdf) | 32 new data link and errors questions (frame errors, parity, Hamming, CRC, bit stuffing, Stop-and-Wait) with an answer key |
| [Full_Practice_Test.pdf](resources/Full_Practice_Test.pdf) | 43 hard calculation questions across every topic, from delays to Stop-and-Wait, with an answer key |
