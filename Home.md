`sarif2gl` is a tool designed to deliver [SAST](https://docs.gitlab.com/ee/user/application_security/sast) results to [gitlab](https://about.gitlab.com) [merge requests](https://docs.gitlab.com/ee/user/project/merge_requests) discussions

## Installation

Due to the usage of `fetch`, [Node.js](https://nodejs.org) version 18 is currently required

## Usage

`.gitlab-ci.yml`:

```

stages:
  - build
  - sast
  - upload

# ...

tool:
  # ...
  stage: sast
  script: ... -f sarif -o tool.sarif
  artifacts:
    paths:
      - ${CI_PROJECT_DIR}/*.sarif
    when: always

# ...

sarif2gl:
  rules:
    - if: $CI_MERGE_REQUEST_IID
      when: always
    - when: never
  interruptible: true
  variables:
    GIT_STRATEGY: none
  stage: upload
  tags:
    - docker
  image: sdl.registry.company.org/sarif2gl:1.0
  script:
    - if [[ -z "$(ls -a ./*.sarif)" ]]; then exit 0; fi;
    - node sarif2gl.js *.sarif
```