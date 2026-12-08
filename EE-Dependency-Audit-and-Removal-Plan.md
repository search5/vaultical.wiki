# EE 의존성 분석 및 제거 로드맵

- **작성일**: 2026-12-08
- **대상 저장소**: `search5/vaultical` (`main`)
- **조사 원칙**: `backend/src/ee` 내부 파일은 일체 열람하지 않고, 커뮤니티 영역 코드(`backend/src/`, `frontend/src/`)의 `@app/ee/` import 경로만 집계하여 영향 범위를 산정함.

---

## 1. 현황 요약

- 물리적 `ee` 디렉터리 위치: `backend/src/ee`
- 커뮤니티 코드의 `@app/ee` 직접 참조 파일 수:
  - `backend/src/` (커뮤니티 영역): **410개 파일**
  - `frontend/src/`: **5개 파일**
- 따라서 `backend/src/ee`를 단순 삭제하면 백엔드 TypeScript 컴파일(`tsc --noEmit`)과 서버 기동이 즉시 실패하며, 아래 분류에 따른 단계적 치환·정리가 선행되어야 한다.

---

## 2. 커뮤니티 코드의 `@app/ee/` 참조 기능 분류

### A. 이미 1-6단계 클린룸 CE로 구현 완료한 영역 (CE 대체 가능)

| `@app/ee/` 모듈 | 참조 건수 | 대체 가능한 CE 모듈 |
| --- | ---: | --- |
| `services/group` | 38 | 2단계 `access-control-ce` |
| `services/oidc` | 10 | 3단계 `oauth2-sso-ce` |
| `services/ldap-config` | 10 | 5단계 `ldap-sso-ce` |
| `services/saml-config` | 7 | 4단계 `saml-sso-ce` |
| `services/scim` | 6 | 6단계 `scim-ce` |

> 참고: 1단계 **Secret Versioning**은 이미 커뮤니티 `secret-v2-bridge` 모듈 위에 CE 확장 완료.

---

### B. 커뮤니티 전역 인프라가 강하게 의존하는 핵심 모듈 (`ee/` 제거 시 최우선 CE 이관 필수)

| `@app/ee/` 모듈 | 참조 건수 | 비고 |
| --- | ---: | --- |
| `services/audit-log` | **212** | 거의 모든 커뮤니티·CE 라우터가 `EventType` enum과 `auditLog.createAuditLog`를 참조. `ee/` 제거를 위해서는 감사 로그 타입/저장소를 CE로 독립 구현하거나 최소 인터페이스로 분리해야 함. |

---

### C. 기타 미구현 Enterprise 전용 제품군 (`ee/` 제거 시 라우트 비활성화 및 의존성 정리 대상)

#### 1) Gateway / Relay / Proxy
- `services/gateway-v2` (114), `services/gateway-pool` (86), `services/relay` (6), `services/proxied-service` (5)

#### 2) Secret Management EE 확장
- `services/secret-scanning-v2` (28), `services/secret-scanning` (7)
- `services/dynamic-secret` (26), `services/dynamic-secret-lease` (6)
- `services/secret-rotation-v2` (21)
- `services/secret-change-policy` (13), `services/secret-change-request` (11), `services/secret-approval-request` (1)
- `services/secret-sync` (8), `services/secret-read-activity` (5), `services/secret-replication` (3), `services/pit` (2)

#### 3) PKI / Certificate Manager EE
- `services/pki-discovery` (22)
- `services/microsoft-autoenrollment` (16) + `routes/microsoft-autoenrollment` (2)
- `services/pki-scep` (14) + `routes/scep` (1), `services/pki-acme` (14)
- `services/certificate-authority-cross-signed-cert` (9), `services/certificate-authority-crl` (9), `services/certificate-authority-ocsp` (8)
- `services/certificate-est` (2) + `routes/est` (1)

#### 4) PAM (Privileged Access Manager)
- `services/pam-session` (14), `services/pam-device-posture` (9), `services/pam-discovery` (6), `services/pam-access-request` (6), `services/pam` (6), `services/pam-project` (4), `services/pam-account` (4), `services/pam-session-recording` (3), `services/pam-folder` (3), `services/pam-account-template` (3), `services/pam-account-rotation` (3), `services/pam-account-heartbeat` (3), `services/pam-web-access` (2), `services/pam-session-activity` (2), `services/pam-membership` (2)

#### 5) Agent Vault
- `services/agent-vault-session` (11), `services/agent-vault-access-bundle` (7), `services/agent-vault-skill` (5), `services/agent-vault-session-log` (4), `services/agent-vault-proxy` (4), `services/agent-vault-personal-value` (4), `services/agent-vault` (4), `services/agent-vault-variable` (3), `services/agent-vault-member` (3), `services/agent-vault-hook` (3), `services/agent-vault-delegation` (3), `services/agent-proxy-ca` (3), `services/agent-vault-project` (2), `services/agent-vault-oauth` (2), `services/agent-vault-free-usage-notice` (2), `services/agent-vault-llm-usage` (1)

#### 6) 기타 보안·거버넌스·통합
- `services/email-domain` (21)
- `services/honey-token` (18), `services/honey-token-config` (3)
- `services/app-connections` (16)
- `services/identity-auth-template` (15)
- `services/kmip` (9), `services/kmip-server` (3)
- `services/project-events` (11), `services/resource-auth-method` (9), `services/event-bus` (7)
- `services/access-approval-request` (6), `services/access-approval-policy` (3)
- `services/audit-report` (5), `services/audit-log-stream` (5), `services/audit-log-stream-outbox` (4)
- `services/insights` (4), `services/trusted-ip` (3), `services/github-org-sync` (3)
- `services/sub-org` (2), `services/external-kms` (2), `services/assume-privilege` (2)
- `routes/v1`, `routes/v2`, `routes/v3` (EE 라우터 등록부)

---

## 3. 향후 `ee/` 완전 제거 및 재유입 방지 로드맵

1. **1단계 — 감사 로그(`audit-log`) 최소 CE 이관**:
   - 커뮤니티 및 1-6단계 CE 라우터가 사용하는 `EventType` enum과 `auditLogService` 인터페이스를 `backend/src/services/audit-log-ce/`로 분리하여 `@app/ee/services/audit-log` 의존성(212건)을 해소한다.
2. **2단계 — 1-6단계 CE 구현으로 기존 EE 참조 교체**:
   - `group`, `oidc`, `saml-config`, `ldap-config`, `scim` 참조를 이미 구현한 CE 서비스로 전환한다.
3. **3단계 — 미구현 EE 라우트·의존성 정리**:
   - `backend/src/server/routes/index.ts` 등에서 미구현 EE 라우트 등록을 제거하고, 커뮤니티 코드가 간접 참조하는 타입·서비스만 최소 no-op 스텁(`ce-compat`)으로 치환한다.
4. **4단계 — `backend/src/ee` 물리 삭제 및 재유입 영구 차단**:
   - `backend/src/ee` 삭제 후 `tsc --noEmit`, 전체 단위 테스트, 1-6단계 Playwright E2E 통과를 검증한다.
   - `.gitignore`에 `backend/src/ee/` 추가, `.husky/pre-commit` 훅 및 GitHub Actions CI에 `**/ee/**` 경로 추가·수정 차단 가드를 등록하여 업스트림 머지 시에도 `ee/`가 다시 유입되지 않도록 보장한다.
