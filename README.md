# onginote.kr

온기노트 랜딩 페이지와 개인정보 처리방침·이용약관. GitHub Pages(main 브랜치, 루트)로 https://onginote.kr/ 에 올라가요.

- 원본은 비공개 저장소 `petcare-app`이에요. 거기서 고친 뒤 이 폴더로 복사해요.
  - 랜딩: `landing/` 폴더 → 이 폴더 루트
  - 처리방침·약관: 루트의 `privacy.html`, `terms.html`, `styles.css`, `assets/fonts/` → 같은 자리
  - 계정 확인 페이지: 루트의 `auth.html` → 같은 자리 (가입 확인·비밀번호 재설정 메일 링크가 여는 https://onginote.kr/auth.html)
- 이 저장소는 공개라서 비밀 키·토큰·개인 연락처를 넣지 않아요.
  - 예외: `supabase.config.js`에는 Supabase 주소와 **publishable 키**(`sb_publishable_…`)만 들어 있어요. 브라우저에 원래 보이는 값이라 괜찮아요. `sb_secret_…`이나 service_role 키는 절대 넣지 않아요.
  - 이 파일은 복사로 덮어쓰지 않아요. 키를 바꿀 때만 손으로 고쳐요.

복사 (PowerShell):

    robocopy D:\dev\petcare-app\landing D:\dev\onginote-site /E /XF CNAME .nojekyll README.md
    robocopy D:\dev\petcare-app D:\dev\onginote-site privacy.html terms.html auth.html styles.css
    robocopy D:\dev\petcare-app\assets\fonts D:\dev\onginote-site\assets\fonts
