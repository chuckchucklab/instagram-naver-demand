# 인스타에서 반응 좋은 제품, 네이버에서도 찾을까

브랜드 공식 인스타그램에서 반응 좋은 제품을 고르고, 사람들이 그 제품을 네이버에서도 찾는지 표로 정리하는 Claude 스킬입니다. Claude에 [Apify](https://apify.com)를 연결해서 씁니다.

설치한 뒤 이렇게 말하면 됩니다.

> ○○ 공식 인스타에서 반응 좋은 제품을 고르고, 네이버에서도 찾는지 봐 줘

## 설치

1. **[ZIP 파일 받기](https://github.com/chuckchucklab/instagram-naver-demand/releases/latest/download/instagram-naver-demand.zip)** (초록색 Code 버튼의 Download ZIP은 폴더 구조가 달라 올릴 때 오류가 날 수 있습니다.)
2. 스킬 넣기
   - **claude.ai:** Settings → Capabilities에서 코드 실행을 켭니다. 사이드바의 Plugins → Add → Upload plugin에서 ZIP 파일을 올립니다. 사이드바에 Customize가 보이면 Customize → Skills → + → Create skill → Upload a skill에서 올립니다.
   - **Claude Code:** ZIP을 풀어 나온 `instagram-naver-demand` 폴더를 `~/.claude/skills/`에 넣습니다. Windows는 `C:\Users\사용자이름\.claude\skills\`입니다.
3. Apify 연결하기
   - **claude.ai:** Customize → Connectors → Discover에서 "Apify"를 찾아 Plugin 표시가 있는 것을 추가하고, Connect를 눌러 로그인합니다. ([공식 안내](https://docs.apify.com/integrations/claude-ai))
   - **Claude Code:** 터미널에서 `claude mcp add --transport http -s user apify https://mcp.apify.com`을 실행합니다. Claude Code를 새로 열고 `/mcp`에서 `apify`를 골라 로그인합니다. ([공식 안내](https://github.com/apify/apify-mcp-server))

## 비용

브랜드 하나에 약 $0.05입니다(인스타 게시물 20개, 네이버 검색어 6개, 2026년 12월 단가). 요금은 본인 Apify 계정에서 나가고, 무료 요금제에는 매달 5달러가 들어 있습니다.

## 알아둘 것

- 네이버 [검색어](https://apify.com/lavendered_washhouse/naver-keyword-research)와 [쇼핑 순위](https://apify.com/lavendered_washhouse/naver-shopping-best)를 가져오는 두 도구는 이 스킬을 만든 사람이 운영하는 유료 도구입니다. 인스타그램 도구는 Apify가 만들었습니다.
- 인스타그램·네이버와 관계없는 비공식 방법입니다. 인스타그램은 허락 없는 자동 수집을 약관으로 제한합니다. 써도 되는지는 직접 확인하세요.
- 브랜드나 쇼핑몰의 공식 계정만 다룹니다. 개인이나 인플루언서 계정에는 쓰지 마세요.
- 월간 검색 횟수는 나오지 않습니다. 네이버 검색이 지난해 같은 기간의 몇 배인지 보여 줍니다.
