# Myology 3D Muscle Atlas

GitHub Pages용 분리형 버전입니다.

파일 구조:
- index.html
- assets/myology_model.glb

주의:
- GitHub 웹 업로드는 25MiB 제한이 있어서 assets/myology_model.glb는 웹에서 직접 업로드가 안 될 수 있습니다.
- 이 경우 Git 명령어로 push하세요. GLB가 100MiB 미만이면 일반 Git push로 가능합니다.
- Git LFS는 GitHub Pages 정적 사이트에서 쓰기 부적합할 수 있으므로 이 프로젝트에서는 일반 파일로 올리는 방식을 권장합니다.

업로드 예시:
```bash
git init
git add index.html assets/myology_model.glb
git commit -m "Add myology 3D atlas"
git branch -M main
git remote add origin https://github.com/USER/REPO.git
git push -u origin main
```

GitHub Pages:
Settings > Pages > Deploy from a branch > main / root
