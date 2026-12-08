# Vaultical CE Wiki

Vaultical은 Infisical 커뮤니티 에디션(MIT 영역) 위에 `ee/` 디렉터리를 참조하지 않는 **클린룸(Clean-Room)** 방식으로 엔터프라이즈 핵심 기능을 직접 구현한 프로젝트입니다.

## 문서 목록

- [[EE-Dependency-Audit-and-Removal-Plan|EE 의존성 분석 및 제거 로드맵]]

## CE 클린룸 구현 완료 현황 (1-6단계)

| 단계 | 기능 | API (v1 / v4) | UI (v3 / v4 + `ko`) | 검증 |
| --- | --- | --- | --- | --- |
| 1 | **Secret Versioning** | `/api/v1/ce`, `/api/v4/ce` | 완료 | 단위 테스트 35건 + Playwright E2E |
| 2 | **Access Controls** | `/api/v1/ce/access-control`, `/api/v4/ce/access-control` | 완료 | 단위 테스트 34건 + Playwright E2E |
| 3 | **OAuth 2.0 / OIDC SSO** | `/api/v1/ce/sso/oauth2`, `/api/v4/ce/sso/oauth2` | 완료 | 단위 테스트 12건 (+공통 SSO 4) + Keycloak 26 E2E |
| 4 | **SAML 2.0 SSO** | `/api/v1/ce/sso/saml`, `/api/v4/ce/sso/saml` | 완료 | 단위 테스트 9건 + Keycloak 26 E2E |
| 5 | **LDAP SSO** | `/api/v1/ce/sso/ldap`, `/api/v4/ce/sso/ldap` | 완료 | 단위 테스트 14건 + OpenLDAP 2.6 E2E |
| 6 | **SCIM 2.0** | `/api/v1/ce/scim`, `/api/v1/ce/scim/v2`, `/api/v4/ce/scim` | 완료 | 단위 테스트 12건 + Playwright E2E |
