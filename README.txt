[전통 보드게임 웹 라운지 - 웹서버 배포 안내]

1. 압축 해제 후 폴더 구조
   - index.html        : 메인 게임 선택 포털 페이지 (고스톱 / 바둑 실행 런처)
   - games/gostop.htm  : 3인용 정통 고스톱 게임
   - games/baduk.htm   : 정통 바둑 (AI 및 2인 대국) 게임

2. 웹서버 업로드 방법
   - Apache, Nginx, IIS, GitHub Pages, Netlify, 카페24/가비아 웹호스팅 등 어떤 정적 웹서버든 루트(public_html 또는 www) 폴더에 위 파일 및 games 폴더를 그대로 업로드하시면 됩니다.
   - 별도의 데이터베이스나 백엔드 서버 설정이 필요하지 않습니다.
