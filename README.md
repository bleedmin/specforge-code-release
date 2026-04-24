# specforge-code-release

  SpecForge 독립 실행 바이너리 배포용 공개 저장소입니다.

  이 저장소는 `specforge update`가 참조하는 공개 릴리스 채널이며, 소스 개발 저장소와 분리되어 있습니다.

  ## 용도

  - 실제 소스 코드는 `bleedmin/specforge-code`에 있습니다
  - 이 저장소의 GitHub Releases는 standalone 설치본의 공개 업데이트 피드입니다
  - 릴리스 자산은 private 소스 저장소의 CI에서 자동으로 게시됩니다

  ## 배포 파일

  각 릴리스에는 다음 파일이 포함될 수 있습니다.

  - `specforge-v<version>-linux-x64.tar.gz`
  - `specforge-v<version>-windows-x64.zip`
  - `specforge-v<version>-windows-x64.msi`
  - `checksums.sha256`

  ## 참고

  - Docker 이미지는 별도로 GHCR에 배포됩니다
  - 이 저장소는 메인 개발 저장소가 아닙니다
  - 이슈와 PR은 `bleedmin/specforge-code` 저장소에 등록해 주세요
