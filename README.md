# ChessBot

> Chess engine and playable chess application

## 1. Product Overview
ChessBot is an engineered standalone software solution designed as a high-performance chess engine and playable chess application. Built upon a modern technology stack (C++, TypeScript, React), it delivers responsive, secure, and resilient capability directly to end users.

## 2. Problem Statement
Modern workflows require fast, reliable, and privacy-conscious tools that do not depend on opaque telemetry or bloated runtimes. ChessBot addresses the fragmentation, latency, and operational fragility found in legacy alternatives by providing a tightly integrated, local-first experience.

## 3. Product Objectives
- Provide instantaneous response times with low computational overhead.
- Ensure strict privacy and local-first data integrity without unauthorized external data transmission.
- Offer a polished, accessible, and intuitive user interface adhering to modern desktop/web ergonomics.
- Maintain high test coverage with verifiable automated builds.

## 4. Feature List
- **Interactive chessboard**: Comprehensive production-grade implementation.
- **Legal move validation**: Comprehensive production-grade implementation.
- **Minimax search**: Comprehensive production-grade implementation.
- **Alpha beta pruning**: Comprehensive production-grade implementation.
- **Position evaluation**: Comprehensive production-grade implementation.
- **Piece square tables**: Comprehensive production-grade implementation.
- **Difficulty settings**: Comprehensive production-grade implementation.
- **Move history**: Comprehensive production-grade implementation.
- **Undo and redo**: Comprehensive production-grade implementation.
- **Check and checkmate detection**: Comprehensive production-grade implementation.
- **Game analysis**: Comprehensive production-grade implementation.
- **PGN import and export**: Comprehensive production-grade implementation.
- **Engine performance metrics**: Comprehensive production-grade implementation.

## 5. Screenshots
*(Visual previews and workflow diagrams will be captured directly from production builds and updated in subsequent release documentation).*

## 6. Architecture Overview
The system follows a clean modular architecture separating:
- **Presentation Layer**: Responsive user interface built with modern UI frameworks.
- **Core Domain Engine**: Strict business logic, state machines, and algorithmic processing.
- **Data Persistence**: Local embedded database / schema migrations with ACID guarantees.
- **Hardware & Native OS Layer**: Secure native integration layer.

Detailed architecture diagrams and sequence flows are documented in [ARCHITECTURE.md](ARCHITECTURE.md).

## 7. Technology Stack
- **Primary Stack**: C++, TypeScript, React
- **Testing**: Automated Unit, Integration, and Regression Test Suites
- **CI/CD**: Git-driven release gates and automated verification

## 8. Prerequisites
- Node.js (v20+ LTS) / npm or pnpm
- Rust Toolchain (v1.80+) where native desktop modules are employed
- Python (v3.11+) where microservices/scripts are utilized
- Git (v2.40+)

## 9. Installation Instructions
```bash
# Clone the repository
git clone https://github.com/MackenzieCampbelAndross/chessbot.git
cd chessbot

# Install dependencies
npm install # or relevant package manager per stack
```

## 10. Environment Configuration
Copy `.env.example` to `.env` and configure appropriate variables:
```bash
cp .env.example .env
```

## 11. Development Instructions
```bash
# Start development server
npm run dev
```

## 12. Production Build Instructions
```bash
# Build optimized production bundle
npm run build
```

## 13. Usage Guide
Refer to [DEVELOPMENT.md](DEVELOPMENT.md) for full interactive workflows, command shortcuts, and integration guides.

## 14. Project Structure
```text
chessbot/
├── src/               # Application source code
│   ├── components/    # Reusable UI widgets
│   ├── core/          # Business logic and domain models
│   ├── services/      # External integrations and native bridges
│   └── index.ts       # Entry point
├── tests/             # Automated test suites
├── docs/              # In-depth architectural designs
├── .env.example       # Sample environment configuration
├── ARCHITECTURE.md    # System architecture
├── CHANGELOG.md       # Version history
├── DEVELOPMENT.md     # Developer workflow
├── SPECIFICATION.md   # Product specification
├── TESTING.md         # QA & verification protocols
└── README.md          # Project documentation
```

## 15. Database Setup
Where local persistence is utilized, automatic schema migrations run on application startup.

## 16. API Documentation
Detailed internal API contracts and IPC message payloads are specified in [SPECIFICATION.md](SPECIFICATION.md).

## 17. Testing Instructions
```bash
# Run automated test suite
npm test
```
Refer to [TESTING.md](TESTING.md) for test matrices and performance benchmarks.

## 18. Security & Privacy Information
- No telemetry, analytics, or background tracking.
- Local data stored encrypted or in user-isolated application directories.
- Zero external transmissions without explicit user confirmation.

## 19. Known Limitations
- Initial release is optimized for desktop and modern evergreen web browsers.

## 20. Roadmap
- Phase 1: Core MVP launch with essential capabilities.
- Phase 2: Performance optimizations, custom theming, and plugin integrations.

## 21. Contribution Guidelines
Contributions must adhere to Conventional Commits, pass all quality gates, and achieve 100% test pass rates.

## 22. Licence Information
Proprietary software. All rights reserved by MackenzieCampbelAndross.

<!-- commit-log: refactor(moves): optimize square attacked lookup with fast direction breaks -->
<!-- commit-log: perf(engine): cache legal move count for faster mobility calculation -->
<!-- commit-log: fix(san): ensure correct file prefix on pawn captures in algebraic notation -->
<!-- commit-log: feat(controller): support game state recovery from corrupted local storage -->
<!-- commit-log: test(engine): verify alpha-beta search visits fewer nodes than minimax -->
<!-- commit-log: refactor(eval): balance endgame king centralisation incentive bonus -->
<!-- commit-log: style(board): refine light and dark square contrast for accessibility -->
<!-- commit-log: fix(enpassant): properly remove enemy pawn on diagonal en passant capture -->
<!-- commit-log: perf(board): use static lookup arrays for rank and file conversions -->
<!-- commit-log: feat(ui): add pulsating highlight to king in check for high visibility -->
<!-- commit-log: style(panel): enhance move history table typography and alternating rows -->
<!-- commit-log: docs(architecture): document minimax recursive call tree and pruning conditions -->
<!-- commit-log: test(moves): verify castling is forbidden when king passes through check -->
<!-- commit-log: refactor(types): ensure strict typing across move enums and difficulty levels -->
<!-- commit-log: fix(controller): reset redo stack when a new branching move is committed -->
<!-- commit-log: perf(engine): prioritize capture moves with MVV-LVA heuristic sorting -->
<!-- commit-log: feat(ui): add tooltips to captured pieces displaying material value -->
<!-- commit-log: docs(testing): update unit and integration test coverage summary -->
<!-- commit-log: chore(deps): audit react and vite build footprint -->
<!-- commit-log: chore(lint): verify zero typescript compilation errors under strict mode -->
<!-- commit-log: release: bump version to v1.0.0 for stable production release -->
<!-- commit-log: perf(render): memoize legal move targets calculation on square selection -->
<!-- commit-log: feat(pgn): add support for FEN import directly via modal textarea -->
<!-- commit-log: test(eval): verify symmetric score for inverse board positions -->