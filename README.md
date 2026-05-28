# ISA After-Tax Profit Simulator

This project is a static simulator that compares the **after-tax net profit** of an AI-managed (robo-advisor) ISA account versus a self-managed account over a **3-year holding period**.

<img width="1346" height="740" alt="image" src="https://github.com/user-attachments/assets/e62f4e51-94de-414a-83bd-397ad02c012f" />



## Key Features

- Compare final portfolio value between ISA and self-managed accounts
- Include trading commissions, robo-advisor management fees, and taxes
- Account for ISA-specific tax benefits
- Sensitivity analysis for different rebalancing frequencies
- Compare outcomes with and without tax-loss harvesting (TLH)
- Visualize results with charts and tables

## How to Use

1. Open `index.html` in a browser to run the simulator.
2. Change input values and results update in real time.
3. Compare scenarios by adjusting rebalancing frequency and TLH settings.

## Core Assumptions

- Holding period: 3 years
- ISA tax treatment: partial tax exemption on net profit after 3-year hold, taxed above cap
- Robo-advisor fee: 0.7% by default
- Trading commission: applied per trade as a percentage
- Self-managed account: includes dividend tax and capital gains tax assumptions


-----------------------------------------------------------------------------------------------------------------



# ISA After-Tax Profit Simulator (Korean ver.)

이 프로젝트는 **3년 보유 기준**으로 AI(로보어드바이저) 관리 ISA 계좌와 직접 운용 계좌의 **세후 순이익**을 비교하는 정적 시뮬레이터입니다.

## 주요 기능

- ISA 계좌와 일반 계좌의 최종 평가금액 비교
- 매매 수수료, 로보어드바이저 운용 보수, 세금 반영
- ISA의 세제 혜택 반영
- 리밸런싱 빈도별 민감도 분석
- Tax-loss harvesting(TLH) 적용 여부 비교
- 차트와 표를 통한 결과 시각화

## 사용 방법

1. `index.html` 파일을 브라우저에서 열면 바로 실행됩니다.
2. 입력값을 바꾸면 결과가 실시간으로 업데이트됩니다.
3. 리밸런싱 빈도와 TLH 여부를 바꿔가며 시나리오를 비교할 수 있습니다.

## 기본 가정

- 투자 기간: 3년
- ISA 세제 혜택: 3년 보유 후 순이익 일부 비과세, 초과분 별도세율 적용
- 로보어드바이저 수수료: 기본값 0.7%
- 매매 수수료: 거래당 비율로 반영
- 일반 계좌: 배당소득세와 자본차익 과세 가정 포함

## 프로젝트 구조

```bash
isa-simulator-github/
├── index.html
└── README.md
```

## GitHub Pages 배포 방법

1. GitHub에서 새 저장소를 생성합니다.
2. 이 폴더의 파일을 저장소 루트에 업로드합니다.
3. `index.html`이 저장소 루트에 있는지 확인합니다.
4. **Settings → Pages**로 이동합니다.
5. **Source**를 `main` 브랜치와 `/ (root)`로 설정합니다.
6. 저장 후 잠시 기다리면 배포가 완료됩니다.

## 참고

- 저장소를 개인 페이지로 사용하려면 저장소 이름을 `본인계정.github.io` 형식으로 만들 수 있습니다.
- 정적 사이트이므로 별도 서버가 필요하지 않습니다.
- 세금 계산은 실제 신고용이 아니라 비교용 시뮬레이션입니다.


