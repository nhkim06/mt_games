# MT Games

MT 및 단체 행사에서 원활한 레크리에이션 진행을 돕기 위한 모바일 기반 멀티플레이어 게임 웹 서비스입니다.

팀 대항 라이어 게임과 마피아 게임을 제공하며, 참여자의 역할 배정, 투표, 게임 진행 및 팀별 점수 관리를 지원합니다.

## 서비스 링크

https://mt-games-ebon.vercel.app

## 주요 기능

- **게임방 관리**: 게임방 생성 및 입장, 참여 팀 설정
- **라이어 게임**: 역할 배정, 라이어 지목 및 제시어 추측
- **마피아 게임**: 역할별 행동, 낮·밤 전환 및 투표
- **점수 관리**: 게임 결과에 따른 팀별 점수 집계
- **관리자 페이지**: 게임 진행 제어, 참여자 및 점수 관리
- **반응형 UI**: 모바일 환경 중심의 사용자 인터페이스

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Frontend | Vue 3, TypeScript, Tailwind CSS |
| State Management | Pinia |
| Routing | Vue Router |
| Backend & Database | Supabase, PostgreSQL |
| Build Tool | Vite |
| Deployment | Vercel |

## 실행 방법

```bash
git clone https://github.com/nhkim06/mt_games.git
cd mt_games
npm install
npm run dev
```

실행 전 Supabase 연동을 위한 환경 변수 설정이 필요합니다.
