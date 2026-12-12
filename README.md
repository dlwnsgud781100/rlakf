# 기말고사 만점 플랜 (Vercel 배포용)

## 1. Vercel 웹 대시보드에서 바로 배포 (가장 쉬움)
1. 이 압축 파일을 해제합니다. (`index.html`, `vercel.json`, `package.json` 포함 폴더)
2. GitHub 새 저장소에 폴더 내용을 올린 뒤 [Vercel](https://vercel.com)에서 **Add New → Project**로 연결하거나,
3. 터미널에서 아래 명령어를 실행합니다.

```bash
npm i -g vercel
vercel --prod
```

- Framework Preset: **Other** (별도 빌드 설정 불필요, 정적 사이트로 자동 배포됩니다)
