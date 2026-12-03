# Changelog

[English](CHANGELOG.md)

- G6: version 0.0.3가 릴리즈됐다.
- G7: `@soksak/plugin-api`는 `plugin.json`의 `maker` 필드를 받는 core v0.0.61의 release 파일에서 온다.
- G8: engine 범위는 `^0.0.61`이다. core 0.0.60은 table에 없는 member가 든 manifest를 거부하므로 `maker` 필드를 읽는 첫 core가 0.0.61이다.
- G6: version은 0.0.3이고, registry format 4 build가 목록에 오른 최신 version에서 읽는 `plugin.json`의 `maker` 필드를 release한다.
- G5: package.json의 repository 필드는 registry가 요구하는 https://github.com/soksak-app/plugin-git 형식이다.
- F1250-6: `plugin.json`이 `maker`를 `soksak`으로 선언한다. 배포 조직의 publisher다.
- G4: version은 0.0.2이며 release run이 G3를 게시한다.
- G3: `status.html` page가 system color scheme의 palette 대신 theme token `--fg`, `--edge`, `--fail`에서 글자, 선, 오류 색을 써서, dark window의 어두운 card 위에 밝게 그려진다.
- G2: Workflow `ci.yml`과 `release.yml`이 plugin을 test, 검사, release해요. version은 0.0.1이에요.
- G1: 저장소에 git section `git.status`, git과 xcode-select의 programs, command `git.install`, `git.init`, `git.check`, status `git.state`, section의 세 버튼, `ui/git-state.js`의 상태 규칙과 `test/git-state.test.mjs`, `test/manifest-shape.test.mjs`의 test가 있다. `git init`은 버튼으로만 실행된다. Plugin은 core 0.0.53(F1152)이 필요하다.
