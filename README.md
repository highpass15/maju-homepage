# MAJU Render Static Site

MAJU Google Workspace 도메인 검증을 위해 준비한 최소 정적 사이트입니다.

## Render 배포

1. 이 저장소를 GitHub에 올립니다.
2. Render Dashboard에서 **New > Blueprint**를 선택합니다.
3. 이 저장소를 연결하면 `render.yaml` 기준으로 `maju-workspace-domain` Static Site가 생성됩니다.
4. 배포 후 Render가 제공하는 `*.onrender.com` 주소에서 사이트가 열리는지 확인합니다.

## Google Workspace용 도메인 연결

Render는 도메인 등록기관이 아닙니다. Google Workspace에는 직접 소유한 도메인이 필요하므로 `maju.kr`, `maju.co.kr`, `maju.social` 같은 도메인을 별도로 구매해야 합니다.

도메인을 산 뒤에는 아래 순서로 진행합니다.

1. Render Static Site의 **Settings > Custom Domains**에서 구매한 도메인을 추가합니다.
2. 도메인 DNS 제공업체에서 Render가 안내하는 `ANAME`, `ALIAS`, 또는 `CNAME` 레코드를 추가합니다.
3. Render에서 도메인을 Verify 합니다.
4. Google Admin에서 도메인 소유권 확인용 `TXT` 레코드를 DNS에 추가합니다.
5. Google Workspace 이메일을 쓰려면 Google이 안내하는 `MX`, `SPF`, `DKIM`, `DMARC` 레코드를 DNS에 추가합니다.

주의: `*.onrender.com` 서브도메인은 Google Workspace의 회사 도메인으로 쓰기 어렵습니다. 소유권 검증과 메일 DNS 설정을 직접 제어할 수 있는 커스텀 도메인을 사용하세요.
