# MCP Ecosystem

FPGA/임베디드 개발 워크플로우 자동화 플랫폼

## 개요

MCP Ecosystem은 FPGA/임베디드 시스템 개발 팀을 위한 **지능형 개발 워크플로우 자동화 플랫폼**입니다. n8n 워크플로우 엔진을 핵심으로, AI 에이전트, DevOps 도구(Gitea/Redmine), 하드웨어 검증 인프라를 통합하여 개발 생산성을 향상시킵니다.

### 핵심 가치 제안

- **자동화된 파이프라인**: 이슈 등록부터 빌드 알림까지 완전 자동화
- **AI 기반 에러 분석**: Claude API를 활용한 빌드 에러 자동 분석
- **보안 우선 아키텍처**: Cloudflare Tunnel + Tailscale VPN
- **검증 중심 개발**: 모든 코드 변경에 대한 자동 빌드 트리거

## 아키텍처

```mermaid
graph TD
    subgraph "External"
        User["Developer"]
        Cloudflare["Cloudflare DNS/Tunnel"]
    end

    subgraph "Internal Network"
        Pi5["Raspberry Pi 5<br/>n8n Hub"]
        NAS["Synology NAS<br/>Gitea + Redmine"]
        GLM["ASUS GX10<br/>GLM 4.7B"]
    end

    subgraph "Hardware Layer"
        Jetson["Jetson Orin Nano"]
        FPGA["i.MX8MP + FPGA"]
        BuildPC["Build PCs"]
    end

    User --> Cloudflare
    Cloudflare --> Pi5
    Pi5 <--> NAS
    Pi5 <--> GLM
    Pi5 <--> Jetson
    Pi5 <--> FPGA
    Pi5 <--> BuildPC
```

## 현재 운영 상태

| 구성 요소 | 상태 | 접속 정보 |
|---------|------|----------|
| Raspberry Pi 5 | ✅ 운영 중 | n8n:5678 |
| Cloudflare Tunnel | ✅ 운영 중 | api.abyz-lab.work |
| Forms 시스템 | ✅ 운영 중 | forms.abyz-lab.work |
| Synology NAS (Gitea) | ✅ 운영 중 | 셀프 호스팅 |
| Synology NAS (Redmine) | ✅ 운영 중 | 셀프 호스팅 |
| Gmail SMTP | ✅ 연동 완료 | 자동 전달 |

## 서비스 목록

### 1. AI Integration Service (P1)
빌드 에러 자동 분석 및 수정 제안
- Claude API 연동
- 에러 로그 자동 추출 및 분석
- Gitea 이슈 코멘트 자동 등록

### 2. Hardware Verification Service (P1)
원격 하드웨어 테스트 자동화
- SSH 기반 원격 테스트 실행
- Jetson Orin Nano, i.MX8MP+FPGA 타겟 지원
- 테스트 결과 JSON 리포트 생성

### 3. Issue Registration Service (P1) ✅
외부 이슈 자동 등록 시스템
- 웹폼 기반 이슈 등록
- Redmine/Gitea 연동
- 이메일 확인 발송

### 4. Build Automation Service (P0)
자동 빌드 트리거 및 모니터링
- Gitea Webhook 연동
- 빌드 상태 실시간 업데이트
- 이메일 알림

### 5. MCP System Service
전체 시스템 통합 MCP 서버
- 다중 AI 에이전트 오케스트레이션
- 통합 API 제공

## 빠른 시작

### 사전 요구사항

- Raspberry Pi 5 (8GB+)
- Docker & Docker Compose
- Cloudflare 계정
- Gitea/Redmine (Synology NAS)
- Claude API Key

### 설치

1. **저장소 클론**
```bash
git clone https://github.com/your-org/mcp-ecosystem.git
cd mcp-ecosystem
```

2. **Docker Compose 실행**
```bash
cd src/agent-server
docker-compose up -d
```

3. **Cloudflare Tunnel 설정**
```bash
cloudflared tunnel --config config.yml run
```

4. **n8n 접속**
```
https://api.abyz-lab.work
```

## 개발 가이드

### 로컬 개발 환경 설정

```bash
# n8n 로컬 실행
npm install -g n8n
n8n start

# 워크플로우 테스트
npm test
```

### 워크플로우 추가 방법

1. n8n 대시보드 접속
2. **Workflow > New** 클릭
3. Webhook/HTTP Request 노드 추가
4. 테스트 후 **Active** 설정

### MoAI-ADK 통합

```bash
# SPEC 기반 개발
/moai plan "새로운 서비스 추가"
/moai run SPEC-XXX
/moai sync SPEC-XXX
```

## 배포

### Docker Compose로 배포

```bash
docker-compose -f docker-compose.prod.yml up -d
```

### Cloudflare Tunnel 설정

1. Cloudflare Dashboard 접속
2. **Zero Trust > Networks > Tunnels**
3. 새 터널 생성 및 Public Hostname 설정

## 문서

| 문서 | 설명 |
|:---|:---|
| [BUILD_PLAN.md](docs/BUILD_PLAN.md) | 구축 계획서 |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | 시스템 아키텍처 |
| [DEPLOYMENT_GUIDE.md](docs/DEPLOYMENT_GUIDE.md) | 배포 가이드 |
| [DEVOPS_INTEGRATION.md](docs/DEVOPS_INTEGRATION.md) | DevOps 연동 가이드 |

## 프로젝트 구조

```
mcp-ecosystem/
├── src/agent-server/     # MCP 에이전트 서버
├── docs/prd/             # 5개 MCP 서비스 PRD
├── mcp-system/           # 시스템 MCP
├── vibe-coding-mcp/      # MoAI-ADK
├── .moai/                # MoAI 설정
└── .claude/              # Claude 설정
```

## 라이선스

MIT License

## 연락처

- 이메일: drake.lee@abyzr.com
- 이슈: [Gitea Issues](https://git.abyz-lab.work)
