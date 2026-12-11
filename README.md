<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=16324F&height=200&section=header&text=STOCK%3AON&fontSize=65&fontColor=ffffff" width="100%"/>

### 전자결재 기반 스마트 재고·물류 관리 시스템

Smart Inventory & Logistics Management System with Electronic Approval

![Java](https://img.shields.io/badge/Java%2021-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-333333?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

</div>

<br>

## 📌 Project Overview

STOCK:ON은 중소 유통기업의 발주, 전자결재, 입고, 출고,
재고 관리 업무를 하나의 시스템에서 처리할 수 있도록 개발한
웹 기반 재고·물류 관리 시스템입니다.

부서별 업무 권한과 역할별 결재 체계를 기반으로 업무를 관리하며,
LOT 단위 재고 관리, FIFO/FEFO 기반 출고 처리,
재고 이동 이력 및 감사 로그를 통해 업무 데이터의 정합성과
추적 가능성을 확보하고자 하였습니다.

| 항목 | 내용 |
| :--- | :--- |
| 프로젝트명 | STOCK:ON |
| 개발 기간 | 2026.11.24 ~ 2026.12.10 |
| 개발 인원 | 4인 |
| 프로젝트 유형 | 웹 기반 재고·물류 업무 관리 시스템 |
| 개발 상태 | 개발, 통합, 검증 및 리팩터링 완료 |
| 담당 역할 | 인증·인가, 사원·부서 관리, 감사 로그, 시스템 통합 |
| 원본 저장소 | [STOCK-ON](https://github.com/twobbbin/STOCK-ON) |

<!--
<p align="center">
  <img src="./readme_assets/main-dashboard.png" width="100%"/>
</p>
-->

> 본 저장소는 4인 공동 개발 프로젝트의 최종 소스코드와
> 커밋 이력을 기반으로 구성한 개인 포트폴리오용 저장소입니다.

<br>

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| Backend | Java 21, Spring Boot 4.0.10 |
| Security | Spring Security, JWT (JJWT 0.12.6), BCrypt |
| Persistence | MyBatis 4.0.1, MyBatis Mapper XML |
| Database | MySQL 8.0 |
| Frontend | React 19, TypeScript 7, Vite 8, Tailwind CSS 4 |
| Communication | REST API, JSON |
| Build Tool | Gradle Wrapper 9.9.2, npm |
| Test | JUnit 5, Spring Boot Test, Spring Security Test, MyBatis Test |
| Version Control | Git, GitHub |
| IDE | Visual Studio Code |

<br>

## 💻 Key Features

### 01. Dashboard

- 전체 재고 및 주요 업무 현황 조회
- 발주·입고·출고 업무 현황 확인
- 안전재고 및 재고 관리 지표 시각화

<!--
<p align="center">
  <img src="./readme_assets/main-dashboard.png" width="100%"/>
</p>
-->

<br>

### 02. Item & Supplier Management

- 품목 등록, 조회, 수정 및 활성 상태 관리
- 품목별 담당 부서, 단가 및 안전재고 관리
- 거래처 정보 및 공급 품목 관리
- 거래처와 품목 간 매핑 관리

<!--
<p align="center">
  <img src="./readme_assets/item-management.gif" width="85%"/>
</p>
-->

<br>

### 03. Purchase Management

- 품목 및 거래처 기반 발주 기안
- 발주 수량 및 발주 정보 관리
- 발주 요청 상태 및 처리 이력 조회
- 발주 요청 취소

<!--
<p align="center">
  <img src="./readme_assets/purchase.gif" width="85%"/>
</p>
-->

<br>

### 04. Electronic Approval

- 사용자 역할 및 소속 부서 기반 결재
- 발주·출고 요청 승인 및 반려
- 비상대결 관리
- 결재 처리 이력 관리

<!--
<p align="center">
  <img src="./readme_assets/approval.gif" width="85%"/>
</p>
-->

<br>

### 05. Inbound Management

- 승인된 발주 요청 기반 입고 처리
- 발주 수량과 입고 수량의 일치 여부 검증
- LOT 단위 재고 생성 및 수량 증가
- 입고 및 재고 이동 이력 저장

<!--
<p align="center">
  <img src="./readme_assets/inbound.gif" width="85%"/>
</p>
-->

<br>

### 06. Outbound Management

- 품목별 출고 요청 및 전자결재
- 출고 승인 시 실제 LOT 재고 차감
- FIFO/FEFO 기반 출고 대상 LOT 선택
- 유통기한 및 재고 수량 검증
- LOT별 차감 상세 및 출고 이력 저장

<!--
<p align="center">
  <img src="./readme_assets/outbound.gif" width="85%"/>
</p>
-->

<br>

### 07. Inventory Management

- 품목별·LOT별 재고 현황 조회
- 안전재고 설정 및 재고 상태 확인
- LOT 단위 재고 실사 및 수량 조정
- 입고·출고·실사에 따른 재고 이동 이력 관리

<!--
<p align="center">
  <img src="./readme_assets/inventory.gif" width="85%"/>
</p>
-->

<br>

### 08. System Administration

- 사원 등록, 조회 및 수정
- 계정 활성화·비활성화 및 비밀번호 초기화
- 부서 정보 및 상태 관리
- 역할 기반 접근 권한 관리

<!--
<p align="center">
  <img src="./readme_assets/system-admin.gif" width="85%"/>
</p>
-->

<br>

### 09. Audit Log

- 로그인 성공 및 실패 이력 기록
- 사원·부서 정보 변경 이력 관리
- Before/After JSON 기반 변경 데이터 추적
- 감사 로그 필터링 및 페이지네이션

<!--
<p align="center">
  <img src="./readme_assets/audit-log.gif" width="85%"/>
</p>
-->

<br>

## 🏗️ System Architecture

<!--
<p align="center">
  <img src="./readme_assets/system-architecture.png" width="100%"/>
</p>
-->

| Layer | Description |
| :--- | :--- |
| Presentation | React, TypeScript 기반 웹 인터페이스 |
| Security | Spring Security 및 JWT 기반 인증·인가 |
| Controller | REST API 요청 처리 및 응답 반환 |
| Service | 도메인별 업무 로직 및 트랜잭션 처리 |
| Mapper | MyBatis 기반 SQL 실행 및 데이터 매핑 |
| Database | MySQL 기반 업무 데이터 및 이력 관리 |

백엔드는 도메인별 패키지를 기반으로 구성하였으며,
Controller-Service-Mapper 계층을 분리하여
API 요청 처리, 업무 로직 및 데이터 접근의 책임을 구분합니다.

<br>

## 🔄 Business Process

<!--
<p align="center">
  <img src="./readme_assets/business-process.png" width="100%"/>
</p>
-->

### Purchase & Inbound

```mermaid
flowchart LR
    A[발주 기안] --> B[전자결재]
    B -->|승인| C[입고 및 검수]
    B -->|반려| D[발주 반려]
    C --> E[LOT 재고 반영]
    E --> F[입고 이력 저장]
```

### Outbound

```mermaid
flowchart LR
    A[출고 기안] --> B[전자결재]
    B -->|승인| C[재고 검증]
    B -->|반려| D[출고 반려]
    C --> E[FIFO / FEFO]
    E --> F[실제 재고 차감]
    F --> G[출고 이력 저장]
```

### Business Rules

| Category | Policy |
| :--- | :--- |
| 입고 | 승인된 발주 건의 전량 입고 처리 |
| 부분 입고 | 미지원 |
| 출고 | 전자결재 승인 시 실제 재고 차감 |
| 재고 예약 | 사용하지 않음 |
| LOT 선택 | 유통기한 관리 여부에 따른 FIFO/FEFO 적용 |
| 부서 권한 | 소속 부서 기반 업무 처리 권한 관리 |
| 결재 권한 | 사용자 역할 및 결재 정책 기반 승인·반려 |
| 재고 이력 | 입고·출고·실사에 따른 변경 이력 기록 |

<br>

## ⚙️ Core Implementation

### 01. Layered Architecture

Controller, Service, Mapper 계층을 분리하고,
업무 도메인별 패키지를 구성하여 기능별 책임을 구분하였습니다.

MyBatis Mapper Interface와 XML Mapper,
SQL Annotation을 활용하여 데이터베이스 접근 로직을 관리합니다.

- [Backend Source](./backend/src/main/java/com/stockon)
- [MyBatis XML Mapper](./backend/src/main/resources/mapper)

### 02. Authentication & Authorization

JWT 기반 Stateless 인증 구조를 적용하고,
Spring Security를 통해 사용자 인증과 접근 권한을 관리합니다.

요청 시 사용자 정보를 다시 조회하여 현재 계정 상태와
역할을 확인하고, SecurityContext에 인증 정보를 등록합니다.

| Role | Description |
| :--- | :--- |
| ROLE_STAFF | 일반 사원 |
| ROLE_MANAGER | 부서 관리자 |
| ROLE_DIRECTOR | 총괄 책임자 |
| ROLE_SYS_ADMIN | 시스템 관리자 |

- [SecurityConfig.java](./backend/src/main/java/com/stockon/common/config/SecurityConfig.java)
- [JwtAuthenticationFilter.java](./backend/src/main/java/com/stockon/common/security/JwtAuthenticationFilter.java)
- [JwtTokenProvider.java](./backend/src/main/java/com/stockon/common/security/JwtTokenProvider.java)

### 03. Electronic Approval

요청자와 결재자의 역할 및 소속 부서를 기반으로
발주·출고 요청의 승인 가능 여부를 검증합니다.

일반 결재와 비상대결을 관리하고,
승인·반려에 대한 처리 이력을 저장합니다.

- [ApprovalService.java](./backend/src/main/java/com/stockon/approval/service/ApprovalService.java)
- [ApprovalMapper.xml](./backend/src/main/resources/mapper/ApprovalMapper.xml)

### 04. FIFO / FEFO

품목의 유통기한 관리 여부에 따라 출고 대상 LOT를 선택합니다.

| Strategy | Description |
| :--- | :--- |
| FIFO | 먼저 입고된 재고 우선 출고 |
| FEFO | 유통기한이 먼저 도래하는 재고 우선 출고 |

출고 대상 재고의 수량을 검증하고,
승인 시 실제 LOT 재고를 차감합니다.

- [OutboundStockService.java](./backend/src/main/java/com/stockon/outbound/service/OutboundStockService.java)
- [OutboundInventoryMapper.xml](./backend/src/main/resources/mapper/OutboundInventoryMapper.xml)

### 05. Concurrency Control & Transaction

재고 및 결재 상태 변경 과정에서 발생할 수 있는
동시 요청과 데이터 불일치를 방지하기 위해
행 잠금과 트랜잭션을 적용하였습니다.

- SELECT FOR UPDATE 기반 행 잠금
- 출고 승인 시 재고 수량 재검증
- 품목 ID 순서 기반 재고 처리
- @Transactional 기반 업무 단위 처리
- 예외 발생 시 트랜잭션 롤백

- [OutboundService.java](./backend/src/main/java/com/stockon/outbound/service/OutboundService.java)
- [InboundService.java](./backend/src/main/java/com/stockon/inbound/service/InboundService.java)
- [OutboundInventoryMapper.xml](./backend/src/main/resources/mapper/OutboundInventoryMapper.xml)

### 06. Audit Logging

로그인 성공·실패 및 주요 시스템 관리 기능의
데이터 변경 이력을 저장합니다.

변경 전후 데이터를 JSON 형태로 기록하며,
로그인 감사 로그는 REQUIRES_NEW를 적용한
별도의 트랜잭션에서 처리합니다.

- [AuditLogService.java](./backend/src/main/java/com/stockon/audit/service/AuditLogService.java)
- [LoginAuditService.java](./backend/src/main/java/com/stockon/audit/service/LoginAuditService.java)
- [AuditLogMapper.xml](./backend/src/main/resources/mapper/AuditLogMapper.xml)

### 07. Identifier Management

공통 식별번호 생성 서비스를 통해
업무 데이터의 식별번호 생성 규칙을 관리합니다.

식별번호 생성 시 행 잠금을 적용하여
동시 요청에 따른 번호 중복 가능성을 제어합니다.

- [IdentifierSequenceService.java](./backend/src/main/java/com/stockon/common/service/IdentifierSequenceService.java)

<br>

## 🗄️ ERD

<!--
<p align="center">
  <img src="./readme_assets/erd.png" width="100%"/>
</p>
-->

MySQL 기반 관계형 데이터베이스를 사용하며,
최종 데이터베이스 스키마는 총 18개 테이블로 구성됩니다.

| Domain | Tables |
| :--- | :--- |
| Organization | departments, users |
| Master Data | suppliers, items, supplier_items |
| Purchase | purchase_requests, purchase_request_items |
| Approval | approval_histories |
| Inbound | inbound_receipts, inbound_receipt_items |
| Outbound | outbound_requests, outbound_request_items, outbound_lot_details |
| Inventory | inventory_lots, inventory_movements, stocktakes |
| System | audit_logs, identifier_sequences |

- [Database Schema](./database/stockon_schema.sql)
- [Test Database Schema](./database/stockon_test_schema.sql)

<br>

## 🔌 API Specification

주요 업무 도메인별 REST API입니다.

### Authentication & System Administration

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| POST | `/api/auth/login` | 로그인 및 JWT 발급 |
| GET | `/api/auth/me` | 현재 사용자 정보 조회 |
| GET | `/api/users` | 사원 목록 조회 |
| POST | `/api/users` | 사원 등록 |
| PUT | `/api/users/{userId}` | 사원 정보 수정 |
| PATCH | `/api/users/{userId}/status` | 계정 상태 변경 |
| PATCH | `/api/users/{userId}/password` | 비밀번호 초기화 |
| GET | `/api/departments` | 부서 목록 조회 |
| PUT | `/api/departments/{departmentId}` | 부서 정보 수정 |
| PATCH | `/api/departments/{departmentId}/status` | 부서 상태 변경 |
| GET | `/api/audit-logs` | 감사 로그 목록 조회 |
| GET | `/api/audit-logs/{logId}` | 감사 로그 상세 조회 |

### Purchase & Approval

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/api/items` | 품목 목록 조회 |
| POST | `/api/items` | 품목 등록 |
| GET | `/api/suppliers` | 거래처 목록 조회 |
| POST | `/api/suppliers` | 거래처 등록 |
| GET | `/api/purchase-orders` | 발주 요청 목록 조회 |
| POST | `/api/purchase-orders` | 발주 기안 |
| PATCH | `/api/purchase-orders/{purchaseId}/cancel` | 발주 취소 |
| POST | `/api/approvals` | 승인·반려 처리 |
| GET | `/api/approvals/delegations` | 대결 설정 조회 |
| POST | `/api/approvals/delegations` | 대결 설정 등록 |

### Inventory & Logistics

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/api/inbounds/approved-purchases` | 입고 대상 승인 발주 조회 |
| POST | `/api/inbounds/purchases/{purchaseId}/complete` | 입고 완료 처리 |
| GET | `/api/outbound` | 출고 요청 목록 조회 |
| POST | `/api/outbound` | 출고 기안 |
| PATCH | `/api/outbound/{id}/cancel` | 출고 요청 취소 |
| GET | `/api/inventory` | 재고 현황 조회 |
| GET | `/api/inventory/summary` | 재고 요약 조회 |
| GET | `/api/inventory/movements` | 재고 이동 이력 조회 |
| PATCH | `/api/inventory/items/{itemId}/safety-stock` | 안전재고 설정 |
| GET | `/api/stocktakes/lots` | 실사 대상 LOT 조회 |
| POST | `/api/stocktakes/lots/{lotId}` | 재고 실사 처리 |
| GET | `/api/dashboard/summary` | 대시보드 현황 조회 |

<br>

## 🧪 Test & Validation

JUnit 및 Spring Boot 기반 테스트를 통해
인증, 권한, 전자결재, 재고 처리 및 데이터 정합성을 검증하였습니다.

<div align="center">

| Database Tables | Test Classes | @Test Declarations |
| :---: | :---: | :---: |
| 18 | 19 | 140 |

![Test](https://img.shields.io/badge/Test-All%20Passed-2EA44F?style=flat-square)

</div>

### Test Coverage Areas

| Category | Test Description |
| :--- | :--- |
| Authentication | JWT 생성 및 검증 |
| Authorization | 역할별 결재 권한 및 API 접근 검증 |
| Audit Log | 감사 로그 생성 및 조회 |
| Database | MyBatis Mapper 및 DB 연결 검증 |
| Inbound | 입고 처리 및 트랜잭션 롤백 검증 |
| Outbound | 출고 API, 승인 및 재고 차감 검증 |
| Concurrency | 동시 출고 요청 및 식별번호 생성 검증 |
| Transaction | 예외 발생 시 업무 데이터 롤백 검증 |

### Representative Tests

- JwtTokenProviderTest
- AuditLogServiceTest
- ApprovalRoutingTest
- ApprovalRollbackIntegrationTest
- InboundRollbackIntegrationTest
- OutboundHttpIntegrationTest
- OutboundConcurrencyIntegrationTest
- OutboundRollbackIntegrationTest
- IdentifierSequenceConcurrencyIntegrationTest

전체 테스트 실행 및 검증을 완료하였습니다.

테스트 선언 수는 최종 소스코드를 기준으로 집계한 수치이며,
코드 커버리지 비율을 의미하지 않습니다.

- [Test Source Code](./backend/src/test/java/com/stockon)
- [Test Database Schema](./database/stockon_test_schema.sql)

<!--
<p align="center">
  <img src="./readme_assets/test-results.png" width="100%"/>
</p>
-->

<br>

## 🤝 Team & Contribution

### Team Members

| Name | Responsibility | Feature Branch |
| :--- | :--- | :--- |
| **이효빈 (본인)** | 인증, 권한, 사원·부서 관리, 감사 로그 | feature/auth-admin |
| 최재하 | 발주, 전자결재, 거래처 관리 | feature/purchase |
| 이시현 | 품목, 입고, 재고, 재고 실사 | feature/inventory |
| 김상원 | 출고 요청, LOT 차감, FIFO/FEFO | feature/outbound |

### Git Collaboration

업무 도메인별 Feature Branch를 구성하여 기능을 개발하고,
integration/abcd 브랜치를 통해 전체 시스템을 통합하였습니다.

통합 이후 기능 검증, 권한 검증, 데이터 정합성 확인 및
코드 리팩터링을 진행하였습니다.

<!--
<p align="center">
  <img src="./readme_assets/git-workflow.png" width="100%"/>
</p>
-->

| Branch | Description |
| :--- | :--- |
| main | 최종 안정 버전 |
| develop | 개발 기능 통합 |
| feature/auth-admin | 인증 및 시스템 관리 |
| feature/purchase | 발주 및 전자결재 |
| feature/inventory | 입고 및 재고 관리 |
| feature/outbound | 출고 및 LOT 관리 |
| integration/abcd | 전체 도메인 통합 |

### My Contribution

| Category | Contribution | Source Code |
| :--- | :--- | :--- |
| Authentication | JWT 인증 및 Spring Security 연동 | [Auth](./backend/src/main/java/com/stockon/auth), [Security](./backend/src/main/java/com/stockon/common/security) |
| Authorization | RBAC, 계정 상태 및 접근 권한 검증 | [SecurityConfig.java](./backend/src/main/java/com/stockon/common/config/SecurityConfig.java) |
| Employee Management | 사원 정보, 계정 상태 및 비밀번호 관리 | [UserService.java](./backend/src/main/java/com/stockon/user/service/UserService.java) |
| Department Management | 부서 정보 및 활성 상태 관리 | [DepartmentService.java](./backend/src/main/java/com/stockon/department/service/DepartmentService.java) |
| Audit Logging | 로그인 이력 및 시스템 변경 이력 관리 | [Audit](./backend/src/main/java/com/stockon/audit) |
| System Integration | 도메인 통합 및 API 연동 검증 참여 | - |
| Test & Refactoring | 기능·권한·데이터 정합성 검증 및 리팩터링 참여 | - |

<br>

## 📂 Project Structure

```text
StockOn/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/stockon/
│   │   │   │   ├── approval/
│   │   │   │   ├── audit/
│   │   │   │   ├── auth/
│   │   │   │   ├── common/
│   │   │   │   ├── dashboard/
│   │   │   │   ├── department/
│   │   │   │   ├── inbound/
│   │   │   │   ├── inventory/
│   │   │   │   ├── item/
│   │   │   │   ├── outbound/
│   │   │   │   ├── purchase/
│   │   │   │   ├── stocktake/
│   │   │   │   ├── supplier/
│   │   │   │   ├── user/
│   │   │   │   └── BackendApplication.java
│   │   │   └── resources/
│   │   │       ├── mapper/
│   │   │       └── application.yaml
│   │   └── test/
│   ├── gradle/
│   ├── build.gradle
│   ├── gradlew
│   ├── gradlew.bat
│   └── .env.example
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   ├── types/
│   │   └── views/
│   ├── package.json
│   └── vite.config.ts
├── database/
│   ├── stockon_schema.sql
│   ├── stockon_test_schema.sql
│   └── migrate_*.sql
├── .gitignore
└── README.md
```

<br>

## 🚀 Quick Start

<details>
<summary><b>프로젝트 설치 및 실행 방법</b></summary>

### 01. Prerequisites

- Java JDK 21
- Node.js 22 (Vite 실행 지원 버전)
- MySQL 8.0.16+
- Git

별도의 Gradle 설치 없이 Gradle Wrapper를 사용합니다.

### 02. Clone Repository

```powershell
git clone https://github.com/twobbbin/StockOn.git
cd StockOn
```

### 03. Database Setup

신규 MySQL 환경에서 다음 SQL 파일을 실행합니다.

```text
database/stockon_schema.sql
```

stockon 데이터베이스와 18개 테이블을 생성합니다.

기존 데이터베이스가 존재하는 경우 스키마를 확인한 뒤
필요한 마이그레이션만 적용합니다.

### 04. Environment Variables

```powershell
cd backend
Copy-Item .env.example .env
```

backend/.env 파일에 로컬 환경 설정을 입력합니다.

```dotenv
DB_HOST=localhost
DB_PORT=3306
DB_NAME=stockon
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password

JWT_SECRET=your_secure_random_jwt_secret
JWT_ACCESS_EXPIRATION=3600000

ADMIN_INIT_ENABLED=true
ADMIN_LOGIN_ID=admin
ADMIN_PASSWORD=your_secure_admin_password
ADMIN_NAME=시스템관리자
ADMIN_EMPLOYEE_NO=ADMIN-001
```

- JWT Secret은 충분한 길이의 안전한 임의 값으로 설정합니다.
- 초기 관리자 비밀번호는 최소 12자 이상으로 설정합니다.
- 초기 관리자 생성이 완료되면 ADMIN_INIT_ENABLED를 false로 변경합니다.
- 실제 비밀번호 및 JWT Secret이 포함된 .env 파일은 커밋하지 않습니다.

### 05. Backend

```powershell
.\gradlew.bat bootRun
```

Backend: http://localhost:8080

### 06. Frontend

새 터미널에서 프로젝트 루트를 기준으로 실행합니다.

```powershell
cd frontend
npm ci
npm run dev
```

Frontend: http://localhost:3000

Vite Proxy를 통해 /api 요청을 Spring Boot 서버로 전달합니다.

### 07. Test

테스트 전용 MySQL 데이터베이스를 준비합니다.

```text
database/stockon_test_schema.sql
```

테스트 환경의 DB 접속 설정을 확인한 뒤 실행합니다.

```powershell
cd backend
.\gradlew.bat test
```

테스트 결과 리포트:

```text
backend/build/reports/tests/test/index.html
```

실제 업무 데이터가 저장된 DB가 아닌
별도의 테스트 환경에서 실행하는 것을 권장합니다.

</details>

<br>

---

<div align="center">

This repository is maintained for portfolio purposes.

[Original Team Repository](https://github.com/twobbbin/STOCK-ON)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=16324F&height=100&section=footer" width="100%"/>
