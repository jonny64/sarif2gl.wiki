`sarif2gl` is a tool designed to deliver [SAST](https://docs.gitlab.com/ee/user/application_security/sast) results to [gitlab](https://about.gitlab.com) [merge request](https://docs.gitlab.com/ee/user/project/merge_requests) discussions via [API](https://docs.gitlab.com/ee/api/rest/index.html#personalprojectgroup-access-tokens)

given a list of SAST results in multiple [sarif](https://docs.oasis-open.org/sarif/sarif/v2.1.0/errata01/os/sarif-v2.1.0-errata01-os-complete.html) files in a MR pipeline environment:
* if any non-suppressed finding is found, it will post a discussion thread
* if one already exists, it will edit the discussion thread's first note
* if all findings are cleared or [suppressed](https://docs.oasis-open.org/sarif/sarif/v2.1.0/errata01/os/sarif-v2.1.0-errata01-os-complete.html#_Toc141790911), the thread will be resolved

# Installation

[Node.js](https://nodejs.org) version 18 is required
```
$ npm i -g sarif2gl
$ sarif2gl *.sarif
$ sarif2gl *.sarif *.md
```

# Usage
* create `sdl_bot` user
* create `sdl_bot` access token: https://gitlab.local/admin/users/sdl_bot/impersonation_tokens: `SDL_BOT_TOKEN`, rights scope: `api`

in target project
* [define](https://docs.gitlab.com/ee/ci/variables/#define-a-cicd-variable-in-the-ui) `SDL_BOT_TOKEN` environment variable (this is NOT ci job token)
* [add](https://docs.gitlab.com/ee/user/project/members/#add-users-to-a-project) `sdl_bot` to project members as a `Reporter`
* add to `.gitlab-ci.yml`:
```

stages:
  - build

# ...

tool:
  # ...
  # use .pre stage to run before all stages
  stage: .pre
  script: ... -f sarif -o tool.sarif
  artifacts:
    paths:
      - ${CI_PROJECT_DIR}/*.sarif
    when: always

# ...build

sarif2gl:
  rules:
    - if: $CI_MERGE_REQUEST_IID
  interruptible: true
  variables:
    GIT_STRATEGY: none
  # use .post stage to run after all stages
  stage: .post
  tags:
    - docker
  # node:18-alpine with sarif2gl.js
  image: sdl.registry.company.local/sarif2gl:1.0.0
  script:
    - if [[ -z "$(ls -a ./*.sarif)" ]]; then exit 0; fi;
    - node sarif2gl.js *.sarif
```
* create MR: now `sdl_bot` will post a discussion thread if any non-suppressed warning is found in input `.sarif`
* update MR: now `sdl_bot` will edit the discussion thread's first note, or resolve the thread if no warnings found

following sections are parsed and merged across all input files in one discussion note:
* `runs.results` from `.sarif` files
* `invocations.toolExecutionNotifications` from `.sarif` files
* raw content from `.md` files (passed as-is)

## SARIF2GL_SKIP_UNCHANGED behavior

when `SARIF2GL_SKIP_UNCHANGED` is enabled, only findings in changed files are reported. this affects:
* SARIF findings: filtered by `t.src` (file path)
* markdown items: removed

`sarif2gl` exit code is always zero, unless there was some error during discussion `POST`

# Developing

| to | run
|--- |---
| run tests with coverage | `npm test`
| make coverage report | `NODE_V8_COVERAGE=./coverage node --test --experimental-test-coverage`<br>`npx -y c8 report --temp-directory ./coverage --reporter html`
| see coverage report for master branch | https://jonny64.github.io/sarif2gl