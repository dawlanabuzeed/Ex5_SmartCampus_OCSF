# Smart Campus Parking - Exercise 5 Submission

## Team Details
* **Student 1:** Dawlan Abuzeed | 214049785
* **Student 2:** Mohamad Dabdoub | 214030090
* **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

## 3-Layer System Architecture
* **Layer 1 (`ocsf.*`) + Layer 2 (`braude-ocsf-plus`):** Standalone reusable communication framework (untouched). Provides `EnhancedServer` (Command Dispatcher), `ClientSessionManager` (Unicast / Group Push / Broadcast + automatic disconnect cleanup), `EnhancedClient` (`CompletableFuture` + `onPush`), and `MessageEnvelope` (compile-time `Serializable` enforcement).
* **Layer 3 (`parking-common`):** Pure immutable `Serializable` DTO records (`ParkingSpotDTO`, `ReserveSpotRequest`, `ReleaseSpotRequest`) and `MessageType`.
* **Layer 3 (`parking-server` + MySQL 8.0):** `SmartCampusServer` + `JdbcParkingSpotRepository` implementing `ParkingSpotRepository` (Dependency Inversion Principle) with atomic Optimistic Locking (`WHERE version = ?`).
* **Layer 3 (`parking-client`):** `ParkingClientService` + `ConsoleClientApp` (zero MySQL dependency).

## Build & Run Instructions
1. Execute `ex5/sql/schema.sql` on MySQL 8.0+ (port `3306`) to initialize `smart_campus_parking.parking_spots`.
2. Open `ex5/pom.xml` in IntelliJ IDEA Ultimate (BellSoft Liberica Full JDK 25) and reload Maven modules.
3. Run JUnit 5 suites: `OcsfPlusFrameworkTest`, `ParkingServerIntegrationTest` (`5/5`), and `ParkingClientServiceTest`.
4. Live demo (`Run -> Run...`): Start `1. SmartCampusServer (Port 5555)` followed by `2. ConsoleClient - Student 1` and `3. ConsoleClient - Student 2`.

## Concurrency & AI Verification Summary
* **Concurrency Fix (`TODO 4`):** Replaced the vulnerable `Check-Then-Act` sequence with a single atomic conditional `UPDATE` (`SET version = version + 1 WHERE spot_id = ? AND status = 'AVAILABLE' AND version = ?`) leveraging InnoDB primary-key row locks, verified against 10 concurrent clients in `test04`.
* **AI Workflows:** Used AI (Qwen2.5-Coder-7B via Continue in IntelliJ) for Concurrency Code Review (`TODO 4`) and to generate the negative authorization test `test05_unauthorizedStudentCannotReleaseOthersSpot` (`TODO 5`), verified empirically in JUnit 5.
  * Station 4: the AI correctly identified the Check-Then-Act / Lost Update bug, but its rewritten `UPDATE` only checked `version = ?` and omitted `AND status = 'AVAILABLE'`, so the manual's atomic `UPDATE` was applied instead and verified by `test04` (1 winner, 9 `CONFLICT`, version 1 -> 2).
  * Station 5: the AI-generated `test05` compiled and passed, but did not verify `reservedBy`; the assertion that `A-01` is still reserved by `S-1001` was added manually.

## Verification Checklist
- [x] `OcsfPlusFrameworkTest` (`braude-ocsf-plus`) - PASSED
- [x] `ParkingServerIntegrationTest` (`test01`..`test05`, including AI-generated authorization test) - PASSED
- [x] `ParkingClientServiceTest` (`parking-client`, no MySQL) - PASSED
